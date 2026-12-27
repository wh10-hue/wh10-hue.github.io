---
title: "GROUP BY로는 안 되던 쿼리 — Oracle 윈도 함수와 PARTITION BY, 그리고 ORA-00905"
date: 2026-12-27 18:00:00 +0900
categories: [SQL·Oracle 노트]
tags: [oracle, sql, window-function, partition-by, group-by, row_number, ora-00905, ora-30483, left-outer-join]
description: 행을 줄이는 GROUP BY와 행을 그대로 두는 PARTITION BY의 차이를 재현 예제로 정리하고, 윈도 함수 결과를 LEFT OUTER JOIN하다 만난 ORA-00905를 해결한 기록
---

> 이 글의 테이블, 데이터, 쿼리는 모두 이 글을 위해 새로 만든 예제입니다. 실제 서비스의 테이블·컬럼·쿼리는 담지 않았습니다. 결과 표는 아래 예제 데이터로 계산한 값입니다.

## 문제: "회원 목록에 최근 주문 한 건만 붙여 주세요"

운영을 하다 보면 이런 요청이 자주 온다.

- 회원 목록을 보여 주되, **회원마다 가장 최근 주문 1건**의 날짜와 금액을 옆에 붙여 달라.
- 주문이 없는 회원도 목록에서 빠지면 안 된다.
- 덤으로 각 주문이 그 회원 전체 주문 금액에서 몇 %인지도 보고 싶다.

처음에는 늘 하던 대로 `GROUP BY`로 풀려고 했다. 그런데 `MAX(order_date)`로 최근 날짜는 구해도, **그 날짜의 금액과 주문번호**를 같이 꺼내려면 다시 원본 테이블과 조인해야 했다. 같은 날짜에 주문이 두 건이면 행이 두 개로 불어났다.

결국 윈도 함수(`ROW_NUMBER() OVER (PARTITION BY ...)`)로 바꿨는데, 이번에는 쿼리를 옮겨 적는 과정에서 `ORA-00905: missing keyword`가 났다. 이 글은 그 두 가지를 정리한 기록이다.

## 과정

### 0. 예제 데이터

```sql
CREATE TABLE member (
    member_id   NUMBER PRIMARY KEY,
    member_name VARCHAR2(50)
);

CREATE TABLE orders (
    order_id   NUMBER PRIMARY KEY,
    member_id  NUMBER REFERENCES member(member_id),
    order_date DATE,
    amount     NUMBER
);

INSERT INTO member VALUES (1, 'kim');
INSERT INTO member VALUES (2, 'lee');
INSERT INTO member VALUES (3, 'park');   -- 주문이 없는 회원

INSERT INTO orders VALUES (101, 1, DATE '2026-12-01', 30000);
INSERT INTO orders VALUES (102, 1, DATE '2026-12-03', 12000);
INSERT INTO orders VALUES (103, 1, DATE '2026-12-03',  8000);  -- 같은 날 두 번째 주문
INSERT INTO orders VALUES (104, 2, DATE '2026-12-02', 50000);
INSERT INTO orders VALUES (105, 2, DATE '2026-12-05', 20000);
COMMIT;
```

회원 1은 12월 3일에 주문이 두 건 있다. 이 "같은 날 두 건"이 뒤에서 계속 문제를 만든다.

### 1. GROUP BY는 행을 접는다

```sql
SELECT member_id,
       COUNT(*)    AS cnt,
       SUM(amount) AS total
  FROM orders
 GROUP BY member_id
 ORDER BY member_id;
```

| MEMBER_ID | CNT | TOTAL |
| --- | --- | --- |
| 1 | 3 | 50000 |
| 2 | 2 | 70000 |

주문 5건이 회원 2줄로 **접혔다**. 접힌 뒤에는 개별 주문의 `order_id`, `amount`를 SELECT에 그냥 쓸 수 없다. 쓰면 그 유명한 `ORA-00979: not a GROUP BY expression`이 난다.

"회원별 합계"만 필요하면 이걸로 끝이다. 하지만 이번 요청은 **개별 주문 행을 살린 채로** 회원 단위 값을 옆에 붙이는 것이었다.

### 2. PARTITION BY는 행을 그대로 두고 옆에 붙인다

```sql
SELECT order_id,
       member_id,
       amount,
       COUNT(*)    OVER (PARTITION BY member_id) AS cnt,
       SUM(amount) OVER (PARTITION BY member_id) AS total,
       ROUND(amount * 100 / SUM(amount) OVER (PARTITION BY member_id), 1) AS pct
  FROM orders
 ORDER BY member_id, order_id;
```

| ORDER_ID | MEMBER_ID | AMOUNT | CNT | TOTAL | PCT |
| --- | --- | --- | --- | --- | --- |
| 101 | 1 | 30000 | 3 | 50000 | 60 |
| 102 | 1 | 12000 | 3 | 50000 | 24 |
| 103 | 1 | 8000 | 3 | 50000 | 16 |
| 104 | 2 | 50000 | 2 | 70000 | 71.4 |
| 105 | 2 | 20000 | 2 | 70000 | 28.6 |

5건이 **5건 그대로** 나오고, 회원 단위 집계값이 각 행 옆에 붙었다. 내가 정리한 한 줄 요약은 이렇다.

| | GROUP BY | PARTITION BY (윈도 함수) |
| --- | --- | --- |
| 결과 행 수 | 그룹 수만큼 줄어든다 | 원래 행 수 그대로 |
| 개별 컬럼 사용 | 그룹 키·집계 함수만 가능 | 아무 컬럼이나 같이 SELECT 가능 |
| 쓰는 위치 | `GROUP BY` 절 | 함수 뒤 `OVER (...)` 안 |
| 대표 용도 | 회원별 합계, 일별 건수 | 그룹 내 비율, 순위, 누적합, 그룹별 최신 1건 |

### 3. 그룹별 최신 1건: ROW_NUMBER

"회원별 최근 주문 1건"은 윈도 함수의 대표 용도다. 회원마다 최신순으로 번호를 매기고 1번만 고르면 된다.

여기서 처음 두 번 연속으로 틀렸다.

```sql
-- 시도 1: WHERE에 윈도 함수를 직접 씀
SELECT order_id, member_id, order_date, amount
  FROM orders
 WHERE ROW_NUMBER() OVER (PARTITION BY member_id ORDER BY order_date DESC) = 1;
-- ORA-30483: window functions are not allowed here

-- 시도 2: SELECT에서 만든 별칭을 WHERE에서 씀
SELECT order_id, member_id, order_date, amount,
       ROW_NUMBER() OVER (PARTITION BY member_id ORDER BY order_date DESC) AS rn
  FROM orders
 WHERE rn = 1;
-- ORA-00904: "RN": invalid identifier
```

이유는 SQL의 **논리적 실행 순서**에 있다. `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY` 순서로 처리되는데, 윈도 함수는 `SELECT` 단계에서 계산된다. `WHERE` 시점에는 `rn`이 아직 존재하지 않는다. 그래서 **인라인 뷰로 한 번 감싸고 바깥에서 거른다.**

```sql
SELECT order_id, member_id, order_date, amount
  FROM (
        SELECT o.*,
               ROW_NUMBER() OVER (PARTITION BY member_id
                                  ORDER BY order_date DESC, order_id DESC) AS rn
          FROM orders o
       )
 WHERE rn = 1;
```

`ORDER BY`에 `order_id DESC`를 하나 더 넣은 게 중요하다. 회원 1의 12월 3일 주문은 두 건이라, 날짜만으로 정렬하면 **둘 중 어느 쪽이 1번이 될지 보장되지 않는다.** 실행할 때마다 다른 행이 나올 수 있다는 뜻이다. 정렬 키는 반드시 유일해질 때까지 붙인다.

참고로 같은 날 두 건을 **둘 다** 1등으로 보고 싶으면 `RANK()`나 `DENSE_RANK()`를 쓴다. "정확히 한 건"이 필요할 때는 `ROW_NUMBER()`다.

### 4. 주문 없는 회원까지: LEFT OUTER JOIN에서 만난 ORA-00905

이제 회원 목록에 붙일 차례. 주문이 없는 회원(park)도 나와야 하니 `LEFT OUTER JOIN`이다. 기존 쿼리의 `WHERE` 조건을 옮겨 붙이다가 이렇게 썼다.

```sql
SELECT m.member_id, m.member_name, o.order_id, o.order_date, o.amount
  FROM member m
  LEFT OUTER JOIN (
        SELECT o.*,
               ROW_NUMBER() OVER (PARTITION BY member_id
                                  ORDER BY order_date DESC, order_id DESC) AS rn
          FROM orders o
       ) o
 WHERE o.member_id = m.member_id
   AND o.rn = 1;
-- ORA-00905: missing keyword
```

`missing keyword`는 메시지가 막연해서 처음엔 윈도 함수 문법을 의심했다. `OVER` 괄호를 다시 세고, `PARTITION BY`와 `ORDER BY` 순서도 확인했다. 전부 멀쩡했다.

진짜 원인은 **`JOIN` 뒤에 `ON`이 없다**는 것이었다. ANSI 조인 문법에서 `LEFT OUTER JOIN ... 별칭` 다음에는 `ON`(또는 `USING`)이 와야 하는데, 그 자리에 `WHERE`가 와 버렸다. Oracle 입장에서는 "와야 할 키워드가 안 왔다"이니 `missing keyword`가 맞는 말이다.

예전 Oracle 조인 문법(`FROM a, b WHERE a.id = b.id(+)`)으로 짠 쿼리를 ANSI 문법으로 바꾸면서 조건을 `WHERE`에 그대로 남겨 둔 게 화근이었다.

```sql
SELECT m.member_id, m.member_name, o.order_id, o.order_date, o.amount
  FROM member m
  LEFT OUTER JOIN (
        SELECT o.*,
               ROW_NUMBER() OVER (PARTITION BY member_id
                                  ORDER BY order_date DESC, order_id DESC) AS rn
          FROM orders o
       ) o
    ON o.member_id = m.member_id
   AND o.rn = 1
 ORDER BY m.member_id;
```

| MEMBER_ID | MEMBER_NAME | ORDER_ID | ORDER_DATE | AMOUNT |
| --- | --- | --- | --- | --- |
| 1 | kim | 103 | 2026-12-03 | 8000 |
| 2 | lee | 105 | 2026-12-05 | 20000 |
| 3 | park | (null) | (null) | (null) |

여기에 함정이 하나 더 있다. `o.rn = 1`을 **`ON`이 아니라 `WHERE`에 두면** 문법 에러는 안 나지만 결과가 달라진다.

```sql
  LEFT OUTER JOIN (...) o
    ON o.member_id = m.member_id
 WHERE o.rn = 1;   -- park이 사라진다
```

park은 조인된 주문이 없어 `o.rn`이 `NULL`이고, `NULL = 1`은 참이 아니라서 `WHERE`에서 걸러진다. LEFT JOIN을 써 놓고 **사실상 INNER JOIN**이 된 셈이다. 바깥 조인 대상 테이블에 거는 조건은 `ON`에 둔다.

### 5. 덤: 누적합과 RANGE vs ROWS

윈도 함수에 `ORDER BY`를 넣으면 "처음부터 현재 행까지"의 누적 집계가 된다. 그런데 기본 범위가 `ROWS`가 아니라 `RANGE`라서, **정렬 값이 같은 행은 한 덩어리로 묶인다.**

```sql
SELECT order_id, member_id, order_date, amount,
       SUM(amount) OVER (PARTITION BY member_id ORDER BY order_date) AS range_sum,
       SUM(amount) OVER (PARTITION BY member_id ORDER BY order_date, order_id
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS rows_sum
  FROM orders
 ORDER BY member_id, order_date, order_id;
```

| ORDER_ID | MEMBER_ID | ORDER_DATE | AMOUNT | RANGE_SUM | ROWS_SUM |
| --- | --- | --- | --- | --- | --- |
| 101 | 1 | 2026-12-01 | 30000 | 30000 | 30000 |
| 102 | 1 | 2026-12-03 | 12000 | **50000** | **42000** |
| 103 | 1 | 2026-12-03 | 8000 | 50000 | 50000 |
| 104 | 2 | 2026-12-02 | 50000 | 50000 | 50000 |
| 105 | 2 | 2026-12-05 | 20000 | 70000 | 70000 |

102번 행에서 `range_sum`은 같은 날짜의 103번까지 미리 더해 50000이 된다. "한 건씩 쌓이는 누적합"을 원했다면 `ROWS`를 명시하고 정렬 키를 유일하게 만들어야 한다.

## 결론

- **행을 줄이고 싶으면 `GROUP BY`, 행을 살리고 옆에 붙이고 싶으면 `PARTITION BY`.** "개별 행 + 그룹 단위 값"이 동시에 필요하면 윈도 함수다.
- 윈도 함수 결과로 거르려면 **인라인 뷰로 감싸고 바깥 `WHERE`에서** 거른다. (`ORA-30483`, `ORA-00904`)
- `ROW_NUMBER()`의 `ORDER BY`는 **유일해질 때까지** 키를 붙인다. 아니면 결과가 실행마다 달라질 수 있다.
- `ORA-00905: missing keyword`는 의외로 단순한 원인이 많다. 이번엔 **`JOIN` 뒤의 `ON` 누락**이었다.
- 바깥 조인 대상에 거는 조건은 `ON`에. `WHERE`에 두면 LEFT JOIN이 INNER JOIN처럼 동작한다.

### ORA-00905를 만나면 보는 체크리스트

다음에 또 만나면 이 순서로 본다.

1. `JOIN` 뒤에 `ON`/`USING`이 있는가?
2. `CASE WHEN ... THEN ...`이 `END`로 닫혀 있는가?
3. PL/SQL에서 쓰던 `SELECT ... INTO`를 일반 SQL로 그대로 실행하지 않았는가?
4. 동적으로 조립하는 쿼리(MyBatis `<if>` 등)라면, **실제로 만들어진 SQL**을 로그로 뽑아 봤는가?

4번은 레거시 운영에서 특히 중요하다. 매퍼 XML만 보면 멀쩡한데, 특정 조건 조합에서만 `ON`이 빠지거나 `AND`가 앞에 붙는 SQL이 만들어지는 경우가 있다.

## AI 활용 메모

- **도움 된 질문**: "PARTITION BY가 뭐야?" 대신 **같은 데이터에 `GROUP BY`와 `PARTITION BY`를 각각 걸었을 때 결과 행이 어떻게 다른지 표로 보여 달라**고 했다. 개념 설명보다 결과 표 두 개를 나란히 보는 쪽이 훨씬 빨리 이해됐다.
- **도움 된 답**: `ORA-00905`가 난 쿼리를 붙였을 때, 윈도 함수가 아니라 `JOIN ... ) o WHERE` 부분을 바로 짚어 줬다. 메시지가 막연한 에러일수록 사람은 "어려워 보이는 부분"을 의심하는데, AI는 문법 순서대로 기계적으로 봐서 오히려 빨랐다.
- **그대로 믿으면 안 됐던 답**: 처음 받은 "최근 1건" 쿼리는 `ORDER BY order_date DESC` 하나만 있었다. 문법은 맞지만 같은 날 주문이 두 건인 경우를 고려하지 않았다. **데이터의 동점(tie) 케이스는 내가 알려 주지 않으면 AI도 모른다.**
- **주의한 점**: 실제 쿼리를 그대로 붙이지 않고, 테이블·컬럼명을 `member`, `orders` 같은 일반 이름으로 바꾼 최소 재현 쿼리로 물었다. 쿼리를 줄이는 과정에서 원인이 먼저 보이기도 했다.

## 배운 점

`GROUP BY`는 손에 익은 도구라 모든 집계 문제를 그걸로 풀려고 했다. 그런데 요구사항이 "행은 살리고, 그룹 정보는 옆에"라면 처음부터 윈도 함수를 떠올렸어야 했다. 도구를 하나 더 알게 된 것보다, **"결과 행 수가 원본과 같아야 하는가?"**라는 질문 하나로 둘 중 무엇을 쓸지 고를 수 있게 된 게 이번 수확이다.

그리고 `missing keyword`처럼 막연한 에러는 어려운 문법부터 의심하지 말고, **키워드가 와야 할 자리를 순서대로** 확인하는 게 빠르다.

다음 글에서는 협업 쪽 이야기로, EGit 머지 한 번에 충돌 파일 38개를 만나고 그 뒤에 남은 중복 클래스가 `ConflictingBeanDefinitionException`을 일으킨 일을 정리해 보려 한다.
