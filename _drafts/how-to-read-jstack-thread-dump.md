---
title: "멈춘 서버가 남긴 유언장 읽기 — jstack 스레드 덤프 읽는 법"
date: 2026-12-20 18:00:00 +0900
categories: [장애 일지]
tags: [jstack, thread-dump, java, tomcat, deadlock, cpu, connection-pool, 장애대응, linux]
description: 재시작 전에 떠 둔 jstack 스레드 덤프에서 커넥션 풀 대기, 데드락, CPU 폭주를 구분해 읽는 방법을 재현 예제로 정리한 기록
---

> 이 글의 코드와 덤프는 모두 직접 만든 재현용 예제에서 뜬 것입니다. 실제 서비스의 클래스명·서버 정보는 담지 않았습니다. 덤프는 JDK 21에서 떴고, 주소값과 줄 번호는 환경마다 다릅니다.

## 상황

[지난 글](../mybatis-null-parameter-504-thread-exhaustion/)에서 504 장애의 원인을 찾은 결정적 단서는 재시작 전에 떠 둔 **스레드 덤프**였다. 그런데 솔직히 말하면 처음 덤프 파일을 열었을 때는 이런 상태였다.

- 파일 하나에 스레드가 200개 넘게 있고, 줄 수는 수천 줄이다.
- `WAITING`, `TIMED_WAITING`, `BLOCKED`, `RUNNABLE`이 섞여 있는데, 무엇이 "나쁜" 상태인지 모르겠다.
- 그래서 결국 덤프를 통째로 AI에게 붙여 넣고 "뭐가 문제야?"라고 물었다.

운 좋게 답은 나왔지만, 다음 장애 때도 같은 방식으로 버틸 수는 없다. 운영 서버의 덤프를 외부로 통째로 옮기는 것도 부담이다. 그래서 이번에는 **장애 유형을 일부러 재현해 덤프를 뜨고, 유형별로 덤프가 어떻게 생겼는지** 직접 정리해 보기로 했다.

## 가설과 추적

### 0. 재현용 예제

서버가 "멈췄다"고 느껴지는 흔한 유형 세 가지에, 비교용으로 한가한 스레드 하나를 더해 한 프로그램에 넣었다.

```java
import java.util.concurrent.*;

public class ThreadDumpLab {
    static final Object ORDER_LOCK = new Object();
    static final Object MEMBER_LOCK = new Object();
    static final BlockingQueue<Object> POOL = new ArrayBlockingQueue<>(1); // 비어 있는 "커넥션 풀"

    public static void main(String[] args) throws Exception {
        // 1) 데드락: 두 스레드가 락을 반대 순서로 잡는다
        new Thread(() -> {
            synchronized (ORDER_LOCK) { sleep(100); synchronized (MEMBER_LOCK) { } }
        }, "order-worker").start();
        new Thread(() -> {
            synchronized (MEMBER_LOCK) { sleep(100); synchronized (ORDER_LOCK) { } }
        }, "member-worker").start();

        // 2) CPU 폭주: 끝나지 않는 루프
        new Thread(() -> { long n = 0; while (true) { n++; if (n < 0) System.out.println(n); } },
                "batch-spin").start();

        // 3) 풀 대기: 빈 풀에서 자원을 무한정 기다리는 요청 스레드
        for (int i = 1; i <= 3; i++) {
            new Thread(() -> {
                try { POOL.take(); } catch (InterruptedException e) { }
            }, "http-nio-8080-exec-" + i).start();
        }

        // 4) 비교용: 그냥 자고 있는 스레드
        new Thread(() -> sleep(Long.MAX_VALUE), "scheduler-idle").start();

        Thread.sleep(Long.MAX_VALUE);
    }

    static void sleep(long ms) { try { Thread.sleep(ms); } catch (InterruptedException e) { } }
}
```

```bash
javac ThreadDumpLab.java
java ThreadDumpLab &

# 덤프 뜨기 (-l: 락 정보까지 포함)
jstack -l <PID> > dump_$(date +%H%M%S).txt
```

> `jstack`은 **대상 JVM을 띄운 계정과 같은 사용자**로 실행해야 한다. 운영 서버에서 Tomcat이 전용 계정으로 떠 있다면 `sudo -u <tomcat계정> jstack -l <PID>`처럼 실행한다. 계정이 다르면 attach에 실패한다.

### 1. 스레드 한 개의 헤더부터 읽는다

덤프는 스레드 블록의 반복이다. 블록 하나의 첫 두 줄만 읽을 줄 알아도 절반은 끝난다.

```text
"http-nio-8080-exec-1" #21 [647] prio=5 os_prio=0 cpu=1.07ms elapsed=3.33s tid=0x00007fc81864f920 nid=647 waiting on condition  [0x00007fc81cb22000]
   java.lang.Thread.State: WAITING (parking)
```

| 항목 | 의미 | 볼 때 포인트 |
|------|------|--------------|
| `"http-nio-8080-exec-1"` | 스레드 이름 | Tomcat 요청 스레드는 보통 `http-nio-<포트>-exec-N`. 이름으로 "누구 스레드인지" 먼저 거른다 |
| `cpu=1.07ms` | 지금까지 쓴 CPU 시간 | 덤프를 여러 번 떴을 때 이 값이 계속 크게 늘면 CPU를 먹는 스레드 |
| `nid=647` | OS 스레드 ID | `top -H` 결과와 연결하는 열쇠. **JDK 8은 `nid=0x287`처럼 16진수**, 최신 JDK는 10진수로 찍힌다 |
| `Thread.State` | JVM이 보는 상태 | 아래 표 참고 |

상태는 다섯 가지만 구분하면 된다.

| 상태 | 뜻 | 대표적인 원인 |
|------|----|---------------|
| `RUNNABLE` | 실행 중이거나 실행 가능 | 계산 중, 혹은 소켓 읽기 같은 네이티브 I/O 대기 |
| `BLOCKED (on object monitor)` | `synchronized` 락을 얻으려고 대기 | 락 경합, 데드락 |
| `WAITING (parking)` / `(on object monitor)` | 깨워 줄 때까지 **기한 없이** 대기 | 풀에서 자원 대기, `wait()`, `join()` |
| `TIMED_WAITING` | 기한이 있는 대기 | `sleep()`, 타임아웃이 있는 대기 |
| `NEW` / `TERMINATED` | 시작 전 / 종료 | 덤프에서 거의 볼 일이 없다 |

중요한 건 **상태 자체가 나쁜 건 아니라는 점**이다. 한가한 Tomcat 스레드도 `WAITING`이다. 문제는 "**많은 스레드가 같은 곳에서 같은 상태로 오래 머무는 것**"이다.

### 2. 유형 A — 풀 대기: 다 같이 같은 줄에서 `WAITING`

```text
"http-nio-8080-exec-1" #21 [647] ... nid=647 waiting on condition
   java.lang.Thread.State: WAITING (parking)
	at jdk.internal.misc.Unsafe.park(java.base@21.0.13.1/Native Method)
	- parking to wait for  <0x00000000a8719b08> (a java.util.concurrent.locks.AbstractQueuedSynchronizer$ConditionObject)
	at java.util.concurrent.locks.LockSupport.park(...)
	...
	at java.util.concurrent.ArrayBlockingQueue.take(java.base@21.0.13.1/ArrayBlockingQueue.java:420)
	at ThreadDumpLab.lambda$main$3(ThreadDumpLab.java:23)
```

스택은 **위가 가장 최근 호출**이다. 그래서 위에서부터 읽되, JDK 내부(`jdk.internal`, `java.util.concurrent`)는 건너뛰고 **처음 나오는 "내 코드 또는 라이브러리" 줄**을 찾는다. 여기서는 `ArrayBlockingQueue.take` → `ThreadDumpLab.java:23`, 즉 "빈 풀에서 꺼내려고 기다리는 중"이다.

실제 서비스라면 이 자리에 커넥션 풀의 `borrowObject`나 `getConnection`이 보인다. 이런 스레드 **한두 개**는 정상이다. 하지만 요청 스레드 **대부분**이 이 줄에 모여 있다면 풀이 고갈된 것이고, 다음 질문은 "**빌려 간 쪽은 어디서 뭘 하고 있나**"가 된다. 지난 504 장애가 정확히 이 모양이었다.

### 3. 유형 B — 데드락: `BLOCKED` 두 개가 서로를 가리킨다

```text
"order-worker" #18 [644] ... nid=644 waiting for monitor entry
   java.lang.Thread.State: BLOCKED (on object monitor)
	at ThreadDumpLab.lambda$main$0(ThreadDumpLab.java:11)
	- waiting to lock <0x00000000a8719820> (a java.lang.Object)
	- locked <0x00000000a8719810> (a java.lang.Object)

"member-worker" #19 [645] ... nid=645 waiting for monitor entry
   java.lang.Thread.State: BLOCKED (on object monitor)
	at ThreadDumpLab.lambda$main$1(ThreadDumpLab.java:14)
	- waiting to lock <0x00000000a8719810> (a java.lang.Object)
	- locked <0x00000000a8719820> (a java.lang.Object)
```

`locked <A>`와 `waiting to lock <B>`의 **주소를 짝지어 보면** 된다. `order-worker`는 `...810`을 쥐고 `...820`을 기다리고, `member-worker`는 정확히 반대다. 서로가 서로를 기다리니 영원히 안 풀린다.

반가운 점은 `synchronized`로 생긴 데드락은 **jstack이 직접 찾아 준다**는 것이다. 덤프 맨 아래에 이런 문단이 붙는다.

```text
Found one Java-level deadlock:
=============================
"order-worker":
  waiting to lock monitor 0x00007fc784049660 (object 0x00000000a8719820, a java.lang.Object),
  which is held by "member-worker"

"member-worker":
  waiting to lock monitor 0x00007fc7800015b0 (object 0x00000000a8719810, a java.lang.Object),
  which is held by "order-worker"

Found 1 deadlock.
```

그래서 덤프를 열면 **가장 먼저 `deadlock`으로 검색**한다. 없다면 다음 유형으로 넘어간다.

> 반대로 `BLOCKED` 스레드는 많은데 deadlock 문단이 없다면? 한 스레드가 락을 쥔 채 오래 걸리는 일(느린 쿼리, 외부 API 호출 등)을 하고 있을 가능성이 크다. `locked <주소>`로 그 락을 쥔 스레드를 찾아 그 스레드의 스택을 읽는다.

### 4. 유형 C — CPU 폭주: `top -H`로 먼저 범인을 찍고 덤프에서 찾는다

CPU가 100%에 붙어 있다면 덤프만 봐서는 안 된다. `RUNNABLE` 스레드는 평소에도 많기 때문이다. **OS에서 CPU를 먹는 스레드를 먼저 찾고**, 그 ID로 덤프를 검색한다.

```bash
# 프로세스 안의 스레드별 CPU 사용률
top -H -b -n1 -p <PID> | head -15
```

```text
  PID USER   PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  646 app    20   0 4147188  41664  23180 R  99.9   0.5   0:03.56 batch-spin
  625 app    20   0 4147188  41664  23180 S   0.0   0.5   0:00.00 java
  ...
```

여기서 `PID` 열의 646이 스레드 ID다. 이걸 덤프에서 찾는다.

```bash
grep -A5 'nid=646 ' dump_*.txt            # 최신 JDK(10진수)
grep -A5 "nid=0x$(printf '%x' 646) " dump_*.txt   # JDK 8(16진수, 646 → 0x286)
```

```text
"batch-spin" #20 [646] prio=5 os_prio=0 cpu=3330.28ms elapsed=3.34s ... nid=646 runnable
   java.lang.Thread.State: RUNNABLE
	at ThreadDumpLab.lambda$main$2(ThreadDumpLab.java:18)
```

`elapsed=3.34s`인데 `cpu=3330ms`. 살아 있는 내내 CPU를 쉬지 않고 썼다는 뜻이다. 몇 초 간격으로 다시 떠도 **같은 줄(18번)**에 있으면 무한 루프 또는 아주 무거운 반복을 의심한다.

> 운영 서버에서 처음 이 방법을 쓸 때 JDK 8의 16진수 `nid`를 몰라서 10진수로 검색하다 "없다"고 한참 헤맸다. 버전부터 확인하자.

### 5. 비교용 — 이건 정상이다

```text
"scheduler-idle" #24 [650] ... nid=650 waiting on condition
   java.lang.Thread.State: TIMED_WAITING (sleeping)
	at java.lang.Thread.sleep0(java.base@21.0.13.1/Native Method)
	at java.lang.Thread.sleep(java.base@21.0.13.1/Thread.java:509)
```

스케줄러, 커넥션 풀의 관리 스레드, GC 스레드처럼 **원래 쉬고 있는 스레드**가 덤프의 절반 이상이다. 이것들을 하나하나 읽으려다 지치는 게 초보 시절의 나였다.

## 원인

정리하면, 처음 덤프를 못 읽었던 이유는 덤프가 어려워서가 아니라 **읽는 순서가 없었기 때문**이었다.

- 모든 스레드를 위에서부터 같은 무게로 읽었다.
- "WAITING = 문제"라고 오해했다.
- 덤프를 한 번만 떠서 "잠깐 거기 있던 것"과 "계속 거기 있는 것"을 구분할 수 없었다.
- CPU 문제를 덤프만으로 찾으려 했다.

## 해결

장애 때 바로 꺼내 쓰려고 **읽는 순서**를 체크리스트로 만들었다.

1. **증상 확인**: CPU가 높은가, 낮은가? (`top`)
   - 높다 → `top -H`로 스레드 ID 확보 → 유형 C
   - 낮은데 응답이 없다 → 무언가를 기다리는 중 → 유형 A 또는 B
2. **덤프 2~3회**: 5~10초 간격으로 뜬다.
3. **`deadlock` 검색**: 있으면 끝. 유형 B.
4. **상태별 개수 세기**: 전체 그림부터 본다.
5. **요청 스레드만 거르기**: `http-nio-*-exec-*`의 스택에서 "내 코드 첫 줄"을 모아 가장 많이 겹치는 줄을 찾는다.
6. **덤프끼리 비교**: 같은 스레드가 여러 덤프에서 같은 줄에 있으면 그곳이 병목이다.

4번과 5번은 명령 몇 줄이면 된다.

```bash
# 상태별 스레드 수
grep 'java.lang.Thread.State' dump.txt | sort | uniq -c | sort -rn

# 요청 스레드가 어디서 멈춰 있는지: 스레드마다 첫 번째 "at" 줄만 모아 집계
awk '/^"http-nio-/{t=1; next} t && /^\tat /{print; t=0}' dump.txt | sort | uniq -c | sort -rn | head
```

예제 덤프에서 첫 번째 명령을 돌리면 이렇게 나온다. (JVM 내부 스레드 포함)

```text
      9    java.lang.Thread.State: RUNNABLE
      3    java.lang.Thread.State: WAITING (parking)
      2    java.lang.Thread.State: TIMED_WAITING (sleeping)
      2    java.lang.Thread.State: BLOCKED (on object monitor)
      1    java.lang.Thread.State: WAITING (on object monitor)
      1    java.lang.Thread.State: TIMED_WAITING (parking)
```

`RUNNABLE` 9개 중 대부분은 JVM 내부 스레드(시그널 처리, JIT 컴파일러 등)다. 그래서 숫자만 보지 말고 5번처럼 요청 스레드만 걸러 봐야 한다.

실제 장애 때는 이 숫자가 극단적으로 나온다. 지난 504 장애에서는 요청 스레드 거의 전부가 `WAITING (parking)`이었고, 두 번째 명령의 1등이 커넥션 풀의 대기 메서드였다. 이 두 줄만으로 "풀 고갈"이라는 방향이 잡혔다.

> 첫 `at` 줄은 `Unsafe.park`처럼 JDK 내부 메서드로 모일 때가 많다. 실제로 예제에서 두 번째 명령은 `3 at jdk.internal.misc.Unsafe.park(...)`만 보여 줬다. 이럴 땐 JDK 줄(`java.base`)을 건너뛰고 처음 나오는 줄을 집계한다. (JDK 8 덤프에는 `java.base`가 없으니 `sun.misc|java.util.concurrent` 같은 패턴으로 바꾼다.)
>
> ```bash
> awk '/^"http-nio-/{t=1; next} t && /^\tat / && !/java.base/{print; t=0}' dump.txt | sort | uniq -c | sort -rn | head
> # →  3  at ThreadDumpLab.lambda$main$3(ThreadDumpLab.java:23)
> ```

## 재발 방지

- **"재시작 전 덤프" 스크립트를 서버에 미리 둔다.** 장애 중에 명령을 기억해 내는 건 생각보다 어렵다.

  ```bash
  #!/bin/bash
  # usage: ./dump.sh <PID>
  PID=$1
  OUT=/var/tmp/threaddump/$(date +%Y%m%d_%H%M%S)
  mkdir -p "$OUT"
  top -H -b -n1 -p "$PID" > "$OUT/top.txt"
  for i in 1 2 3; do
    jstack -l "$PID" > "$OUT/jstack_$i.txt"
    sleep 5
  done
  echo "saved: $OUT"
  ```

- **`jstack`이 안 통할 때의 대안**도 알아 둔다. 프로세스가 응답이 없어 attach가 실패하면 `kill -3 <PID>`로 덤프를 표준 출력(Tomcat이라면 보통 `catalina.out`)에 남길 수 있다. 프로세스는 죽지 않는다. (`kill -9`와 헷갈리지 말 것.)
- **스레드 이름을 지어 준다.** 직접 만드는 스레드 풀·배치 스레드에 이름이 없으면 덤프에서 `pool-3-thread-7`처럼 나와 주인을 찾기 어렵다. 예제처럼 이름만 붙여도 읽는 속도가 확 달라진다.
- **락 순서를 정한다.** 데드락은 대부분 "두 자원을 반대 순서로 잡는" 코드에서 나온다. 여러 락을 잡아야 한다면 항상 같은 순서로 잡도록 규칙을 둔다.

## AI 활용 메모

- **도움 된 방식**: 덤프 전체 대신 `uniq -c`로 뽑은 **상태별 개수 + 가장 많이 겹친 스택 한 덩어리**를 주고 "이 패턴이 뜻하는 것"을 물었을 때 답이 가장 정확했다. 붙여 넣는 양이 줄어드니 회사 클래스명·패키지명이 섞여 나갈 위험도 같이 줄었다.
- **도움 된 부분**: 이번 글의 재현 예제 뼈대(데드락·스핀·풀 대기를 한 프로그램에 넣기)를 같이 짜면서, 유형별로 "덤프에서 어디를 봐야 하는지"를 빠르게 비교할 수 있었다.
- **확인이 필요했던 부분**: `nid` 표기처럼 **JDK 버전에 따라 달라지는 출력 형식**은 AI 답만 믿지 않고 직접 떠 본 덤프로 확인했다. 예시 출력은 버전이 섞여 있을 수 있다.
- **주의**: 덤프에는 스레드 이름, 패키지명, 때로는 SQL 일부나 URL이 들어 있다. 운영 덤프를 그대로 외부 도구에 붙이지 말고, 필요한 줄만 일반화해서 쓴다.

## 배운 점

스레드 덤프는 멈춘 서버가 남긴 유언장 같다. 처음엔 수천 줄이라 막막했지만, 결국 읽는 법은 단순했다. **많은 스레드가, 같은 곳에서, 같은 상태로, 오래** 머무는 지점을 찾는 것. 그리고 그 지점이 어떤 유형인지(풀 대기, 락, CPU)에 따라 다음에 볼 곳이 정해진다.

무엇보다 "재시작하면 낫는다"는 말이 나왔을 때 손이 먼저 `dump.sh`로 가도록 만들어 둔 것이, 이번 정리에서 얻은 가장 실용적인 결과다.
