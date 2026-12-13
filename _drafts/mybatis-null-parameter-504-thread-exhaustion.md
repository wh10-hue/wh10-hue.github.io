---
title: "null 하나가 서버를 멈췄다 — MyBatis null 파라미터로 Tomcat 스레드와 DBCP가 고갈된 504 장애 추적기"
date: 2026-12-13 18:00:00 +0900
categories: [장애 일지]
tags: [mybatis, ojdbc6, oracle, tomcat, dbcp, connection-pool, jstack, 504, spring-mvc, 장애대응]
description: MyBatis에 jdbcType 없이 넘어간 null 파라미터가 ojdbc6에서 예외를 내고, 반납되지 않은 커넥션이 쌓여 Tomcat 스레드까지 고갈된 504 장애를 추적한 기록
---

> 이 글의 코드, 쿼리, 설정 값은 모두 같은 현상을 재현하려고 새로 만든 예제입니다. 실제 서비스의 테이블·도메인·서버 정보는 담지 않았습니다.

## 상황

어느 평일 오후, 웹사이트 일부 화면이 하얗게 멈추더니 잠시 뒤 **504 Gateway Timeout**이 뜨기 시작했다.

- 처음에는 특정 화면(회원 정보로 조회하는 목록)만 느렸다.
- 10~20분이 지나자 **정적 페이지를 뺀 거의 모든 화면**이 504를 냈다.
- 서버 CPU와 메모리는 한가했다. 프로세스도 살아 있었다.
- Tomcat을 재시작하면 바로 정상으로 돌아왔다가, 몇 시간 뒤 같은 증상이 다시 나타났다.

"재시작하면 낫는다"는 건 무언가가 **쌓이다가 바닥난다**는 신호다. 다음에 재시작하기 전에 증거부터 남기기로 했다.

구성은 흔한 레거시 조합이다.

```text
[브라우저] → [웹 서버/프록시] → [Tomcat (Spring MVC)] → [DBCP 커넥션 풀] → [Oracle]
                                                  └ MyBatis + ojdbc6
```

## 가설과 추적

### 가설 1. 트래픽이 몰렸다 → 기각

접근 로그의 요청 수는 평소와 비슷했다. 그리고 트래픽 폭주라면 CPU가 놀고 있을 리 없다.

### 가설 2. DB가 느리다 → 반만 맞음

DB 쪽 세션과 대기 이벤트를 봤지만 무거운 쿼리나 락은 없었다. DB는 한가했다. 그런데 **애플리케이션이 잡고 있는 세션 수는 커넥션 풀 최대치에 붙어 있었다.** 커넥션은 다 빌려 갔는데, 그 커넥션으로 일을 하고 있지는 않았다.

### 가설 3. 스레드가 무언가를 기다리며 멈춰 있다 → 스레드 덤프로 확인

재시작 전에 `jstack`으로 스레드 덤프를 떴다. (간격을 두고 2~3번 떠야 "계속 같은 곳에 멈춰 있는지" 비교할 수 있다.)

```bash
# Tomcat PID 확인
ps -ef | grep [c]atalina

# 5초 간격으로 3번 덤프
for i in 1 2 3; do
  jstack -l <PID> > /tmp/threaddump_$(date +%H%M%S).txt
  sleep 5
done
```

덤프 안의 요청 처리 스레드(`http-nio-8080-exec-*`)는 거의 전부 이런 모양이었다.

```text
"http-nio-8080-exec-187" #212 daemon prio=5 os_prio=0 tid=... nid=... waiting on condition
   java.lang.Thread.State: WAITING (parking)
        at sun.misc.Unsafe.park(Native Method)
        ...
        at org.apache.commons.pool.impl.GenericObjectPool.borrowObject(GenericObjectPool.java:...)
        at org.apache.commons.dbcp.PoolingDataSource.getConnection(PoolingDataSource.java:...)
        ...
        at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(...)
```

`borrowObject`에서 `WAITING`. **풀에서 커넥션을 빌리려고 무한정 기다리는 중**이었다. 이 스레드들이 Tomcat의 `maxThreads`를 모두 채우자 새 요청은 받아 줄 스레드가 없어 대기열에 쌓였고, 앞단 프록시가 기다리다 504를 낸 것이다.

남은 질문은 하나였다. **커넥션은 누가 빌려 가서 안 돌려줬나?**

### 단서: 로그에 묻혀 있던 ORA-17004

에러 로그를 장애 시작 시각부터 거슬러 올라가자, 504보다 먼저 이런 예외가 반복되고 있었다.

```text
org.apache.ibatis.type.TypeException: Error setting null for parameter #2 with JdbcType OTHER .
Try setting a different JdbcType for this parameter or a different jdbcTypeForNull configuration property.
Cause: java.sql.SQLException: 부적합한 열 유형: 1111
```

`1111`은 `java.sql.Types.OTHER`다. 그리고 이 예외가 난 곳은 처음 느려졌던 그 목록 화면의 조회였다.

## 원인

원인은 두 개가 겹친 결과였다.

### 1) MyBatis가 null을 `JdbcType.OTHER`로 넘기고, ojdbc6가 이를 거부한다

MyBatis는 파라미터 값이 `null`이면 타입을 알 수 없어서 `PreparedStatement.setNull(index, jdbcType)`을 호출한다. 이때 매퍼에 `jdbcType`을 적지 않으면 전역 설정 `jdbcTypeForNull`의 기본값인 **`OTHER`(1111)** 가 쓰인다.

Oracle JDBC 드라이버(ojdbc6)는 `setNull(…, Types.OTHER)`를 지원하지 않아 `ORA-17004: 부적합한 열 유형`을 던진다. 평소에는 값이 항상 들어오던 파라미터였는데, 특정 조건(선택 입력값을 비워 둔 검색)에서 `null`이 넘어가면서 이 경로가 열렸다.

재현용 매퍼는 이렇다.

```xml
<!-- 문제의 매퍼: grade가 null이면 setNull(2, Types.OTHER) → ORA-17004 -->
<select id="findOrders" resultType="OrderDto">
  SELECT o.order_id, o.order_amount, m.member_name
    FROM orders o
    JOIN member m ON m.member_id = o.member_id
   WHERE o.member_id = #{memberId}
     AND (m.grade = #{grade} OR #{grade} IS NULL)
</select>
```

### 2) 예외 경로에서 커넥션이 반납되지 않았다

예외 하나로는 서버가 멈추지 않는다. 정상적인 구조라면 예외가 나도 커넥션은 풀로 돌아간다. 문제는 이 기능의 코드가 **커넥션을 직접 다루는 오래된 방식**이었다는 점이다. 재현 코드로 단순화하면 이렇다.

```java
// 재현용: 예외가 나면 close()에 도달하지 못한다
public List<OrderDto> findOrders(Long memberId, String grade) {
    SqlSession session = sqlSessionFactory.openSession();
    Map<String, Object> param = new HashMap<>();
    param.put("memberId", memberId);
    param.put("grade", grade);            // 선택 입력값 → null 가능

    List<OrderDto> list = session.selectList("OrderMapper.findOrders", param);
    session.close();                      // 예외 시 실행되지 않음 → 커넥션 누수
    return list;
}
```

여기에 커넥션 풀 설정이 불을 붙였다.

```xml
<!-- 재현용: maxWait 미설정(-1) = 커넥션이 날 때까지 무한 대기 -->
<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
  <property name="driverClassName" value="oracle.jdbc.OracleDriver"/>
  <property name="url" value="jdbc:oracle:thin:@//localhost:1521/XEPDB1"/>
  <property name="maxActive" value="20"/>
  <!-- maxWait 없음 -->
</bean>
```

정리하면 이런 연쇄다.

```text
선택값 비운 검색 → null 파라미터 → setNull(OTHER) → ORA-17004
 → 예외 경로에서 커넥션 미반납 → 풀이 한 개씩 줄어듦
 → 풀 고갈(maxActive 도달) → 다음 요청들은 borrowObject에서 무한 대기(maxWait=-1)
 → Tomcat 요청 스레드 전부 WAITING → 새 요청 처리 불가 → 프록시 504
```

"한 화면에서 시작해 사이트 전체로 번진" 이유도 여기서 설명된다. 커넥션 풀과 Tomcat 스레드는 모든 화면이 **같이 쓰는 자원**이다.

## 해결

### 당장의 조치

1. 스레드 덤프와 에러 로그를 확보한 뒤 Tomcat 재시작(서비스 복구 우선).
2. 문제 화면의 검색 조건이 비어 있으면 서버에서 기본값을 넣도록 임시 처리.

### 근본 조치 1. null이 될 수 있는 파라미터에 `jdbcType` 명시

```xml
AND (m.grade = #{grade, jdbcType=VARCHAR} OR #{grade, jdbcType=VARCHAR} IS NULL)
```

또는 MyBatis 전역 설정을 바꾸는 방법도 있다.

```xml
<!-- mybatis-config.xml -->
<settings>
  <setting name="jdbcTypeForNull" value="NULL"/>
</settings>
```

전역 설정은 한 번에 막아 주지만 영향 범위가 넓으니, 레거시에서는 **매퍼 단위 명시 + 전역 설정**을 같이 적용하고 회귀 테스트를 돌리는 쪽을 택했다.

> 동적 SQL로 조건 자체를 빼는 것도 좋은 방법이다.
> `<if test="grade != null"> AND m.grade = #{grade} </if>`

### 근본 조치 2. 커넥션은 반드시 반납되게

직접 `openSession()`을 쓰는 코드를 Spring이 관리하는 `SqlSessionTemplate`(매퍼 인터페이스 주입)으로 바꿨다. 당장 바꾸기 어려운 곳은 최소한 try-with-resources로 감쌌다.

```java
try (SqlSession session = sqlSessionFactory.openSession()) {
    return session.selectList("OrderMapper.findOrders", param);
}
```

### 근본 조치 3. "무한 대기"를 없앤다

```xml
<property name="maxWait" value="3000"/>                 <!-- 3초 안에 못 빌리면 예외 -->
<property name="validationQuery" value="SELECT 1 FROM DUAL"/>
<property name="testOnBorrow" value="true"/>
<property name="removeAbandoned" value="true"/>          <!-- 오래 안 돌아온 커넥션 회수 -->
<property name="removeAbandonedTimeout" value="60"/>
<property name="logAbandoned" value="true"/>             <!-- 누가 빌려 갔는지 스택 기록 -->
```

`maxWait`가 있으면 풀이 바닥나도 **요청이 빨리 실패**한다. 사용자는 에러를 보겠지만, 스레드가 무한정 묶여 사이트 전체가 멈추는 일은 막을 수 있다. `logAbandoned`는 다음 누수의 범인을 바로 알려 준다.

## 재발 방지

- **매퍼 규칙**: `null`이 될 수 있는 `#{}`에는 `jdbcType`을 적는다. 코드 리뷰 체크리스트에 추가.
- **커넥션 규칙**: `openSession()` 직접 호출 금지. 신규 코드는 매퍼 인터페이스만 사용.
- **풀 설정**: `maxWait`, `removeAbandoned`, `logAbandoned`를 기본값으로.
- **장애 대응 순서**: 재시작 전에 `jstack` 2~3회, 에러 로그 시각 확보. (재시작하면 증거가 사라진다.)
- **모니터링**: 풀의 active 커넥션 수와 Tomcat busy 스레드 수를 같이 본다. 둘이 동시에 최대치에 붙으면 이번 같은 유형이다.

## AI 활용 메모

- **도움 된 질문**: 덤프를 통째로 붙이는 대신, `borrowObject`에서 `WAITING`인 스레드 스택 하나와 스레드 상태별 개수를 정리해 "이 패턴이 뜻하는 것"을 물었다. 커넥션 풀 고갈 → 요청 스레드 고갈이라는 연쇄를 빠르게 짚어 줬다.
- **도움 된 답**: `부적합한 열 유형: 1111` 메시지에서 `Types.OTHER`와 MyBatis `jdbcTypeForNull` 기본값을 바로 연결해 줬다. 혼자 찾았으면 한참 걸렸을 부분이다.
- **그대로 믿으면 안 됐던 답**: 처음에는 "DBCP `maxActive`를 늘리라"는 제안이 먼저 나왔다. 누수가 있는 상태에서 풀만 키우면 **고갈되는 시점이 늦춰질 뿐**이다. "예외가 나도 커넥션이 반납되는가?"는 결국 코드를 직접 읽고 확인해야 했다.
- **배운 점**: AI에게는 원본 로그 대신 **현상을 요약한 사실 + 핵심 스택 몇 줄**을 주는 편이 답이 정확했다. 덤으로 회사 정보가 섞여 들어갈 위험도 줄어든다.

## 배운 점

에러는 한 화면에서 났지만 장애는 사이트 전체였다. 레거시에서 진짜 무서운 건 예외 자체보다 **공유 자원(커넥션 풀, 스레드 풀)을 붙잡은 채 사라지는 예외**였다. 그리고 "재시작하면 낫는다"는 말이 나오면, 재시작 전에 스레드 덤프부터 뜨는 습관이 이번 추적의 절반을 해 줬다.

다음 글에서는 이번에 쓴 `jstack` 스레드 덤프를 어떻게 읽는지, 상태별로 무엇을 봐야 하는지 따로 정리해 보려 한다.
