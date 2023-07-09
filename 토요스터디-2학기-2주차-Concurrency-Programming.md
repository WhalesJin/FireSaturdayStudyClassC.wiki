# 230708 불타는 토요스터디 🔥

---
 
[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## ✏️ 주제: Concurrency Programming 
<br>

## 동시성 프로그래밍

- 멀티 스레드, 논리적으로 동시에 실행
- 코어 하나가 여러 개의 스레드를 이용해 여러 일을 동시에 처리한다.(실제로는 여러 일을 번갈아가며 처리하지만 빠르기 때문에 동시에 하는 것처럼 보인다.)
- 동시성(Concurrent) vs 직렬성(Serial)은 다중 스레드인가 단일 스레드인가의 구분이다.
- 여러 개의 스레드를 이용해 효율적인 작업 처리 가능하다. → 사용성, 반응성이 좋아진다.

### 동기(Synchronous) / 비동기(Asynchronous)

동기

- 메인 스레드가 동기 작업이 끝날 때까지 기다린다.
- 실행 종료 시점을 알 수 있다.

비동기

- 메인 스레드가 비동기 작업이 끝나는 것을 기다리지 않는다.
- 실행 종료 시점을 알 수 없다.

<br>

## DispatchQueue

- GCD를 사용하기 위한 대기열이다.
- 단일 스레드(Serial), 다중 스레드(Concurrent) 중 무엇을 사용할지 동기(sync), 비동기(async) 중 무엇을 사용할지 정해야 한다.

DispatchQueue.main

- Serial 큐 / main 스레드
- 앱이 실행되는 동안 메모리에 존재한다.
- 전역적으로 사용 가능하다.
- 메인 스레드에서 필요한 만큼의 스레드가 파생된다.

DispatchQueue.global()

- Concurrent 큐
- main 스레드 외에 작업 처리를 위해 발생한 스레드들이다.
- 호출되면 메모리에 올라왔다 작업 끝나고 해제된다.

main.async

- DispatchQueue에 던졌다 다시 메인 스레드로 돌아온다.
- 단일 스레드이기 때문에 동시 작업이 불가능하다.

global().async

- 다른 스레드를 만들어 비동기적으로 수행한다.
- 어떤 코드가 먼저 실행될지 예측 불가능하다.

global().sync

- 다른 스레드를 만들지만 동기적으로 수행한다.

main.sync

- deadlock
- 메인 스레드는 sync 코드 블록이 끝나기를 기다린다. ↔ sync 코드 블록도 멈춘다.(메인 스레드에서 실행 되는 코드이기 때문에 메인 스레드의 Block-wait 기다린다.)
- global().async에서 main.sync를 부르면 데드락이 걸리지는 않는다.

<br>

### 각자의 코드

|Whales 🐳|Dasan 🏞️|Moon 🌙|Kobe 🏀|
|:--:|:--:|:--:|:--:|
|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/whales)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/dasan/2_week2_Concurrency/Concurrency.playground)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/moon/trimster2_week2_ConcurrencyProgramming)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/kobe)|
<br>
