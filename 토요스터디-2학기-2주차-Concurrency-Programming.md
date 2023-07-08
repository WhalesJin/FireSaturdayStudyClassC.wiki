# 230708 불타는 토요스터디 🔥

---
 
[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## ✏️ 주제: Concurrency Programming 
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

### 각자의 코드

|Whales 🐳|Dasan 🏞️|Moon 🌙|Kobe 🏀|
|:--:|:--:|:--:|:--:|
|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/whales)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/dasan/2_week2_Concurrency/Concurrency.playground)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/moon/trimster2_week2_ConcurrencyProgramming)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/kobe)|
<br>
