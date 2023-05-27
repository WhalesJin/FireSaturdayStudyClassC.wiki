# 230527 불타는 토요스터디 🔥

---

[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## 주제: UML ✏️

### 🎯 실험 목표
- UML을 바탕으로 코드를 작성할 수 있다.

---
### 📜 실험 1: 작성된 UML을 바탕으로 한 코드를 작성해봅시다.

#### 🔎 제공된 클래스 다이어그램 을 해석해 타입간의 관계를 파악해봅시다.
- 아래 각자의 코드 참고
- 학습 내용
    - 클래스 다이어그램은 시스템의 클래스, 해당 특성, 작업(또는 메서드) 및 개체 간의 관계를 보여줌으로써 시스템의 구조를 설명하는 일종의 정적 구조 다이어그램이다.
![](https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/86751964/5389b01a-4b4f-4d6c-bb26-7a617b1d8416)
    - 화살표 방향에 따라 “내가 저 클래스를 상속 받고 있다.” 이런 식으로 생각한다.
    - Association(연관)
        > 가장 상위의 개념
        > 프로퍼티는 보통 연관으로 표현
    - Dependency(의존)
        > 주체가 어떤 행위를 하는데에 대상이 필요
        > 주로 파라미터에 사용될 때 표현
    - Generalization(일반화)
        > 상속 관계를 표현
    - 프로퍼티나 메서드에 밑줄로 static을 표현할 수 있다.


#### 🔎 파악한 내용을 바탕으로 타입을 코드로 작성해봅시다.

- 아래 각자의 코드 참고

#### 🔎 제공된 시퀀스 다이어그램 을 해석해 객체간의 소통 방식을 확인해봅시다.

- 아래 각자의 코드 참고
- 학습 내용
    - 시퀀스 다이어그램은 소프트웨어 엔지니어링에서 시간 순서로 정렬된 프로세스 상호 작용을 보여준다. 관련된 프로세스와 개체, 기능을 수행하는 데 필요한 프로세스와 개체 간에 교환되는 메시지 시퀀스를 설명한다.
    - Lifelines
        > 네모 상자 안에 클래스 이름과 상속 관계를 표현한다.
        > 점선으로 시간의 경과를 나타낸다.
<br>![](https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/86751964/3d1d6682-3d1f-4dc4-ae88-12b228276dc2)<br>
    - Activation
        > 인스턴스가 다른 인스턴스와 상호 작용 하며 활성화 중을 나타낸다.
        > 직사각형 막대로 표현한다.
<br>![](https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/86751964/3a4e9865-174f-4da6-8c67-bdb38f573f59)<br>

    - Message
        >인스턴스간 주고 받는 데이터를 나타낸다.

        | 이름 | 내용 |
        | --- | --- |
        | Sync message | 요청을 보낸 후 반환이 올 때까지 대기 |
        | Async message | 요청을 보낸 다음 반환을 기다리지 않고 다른 작업 수행 |
        | Self message | 자기 자신에게 요청 보냄 |
        | Reply/Return message | 요청에 대해 메시지 반환 |

    - Sync message
<br>![](https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/86751964/2ad57bc0-64f7-4acd-ac5a-29c932bfae51)<br>
    - Async message
<br>![](https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/86751964/f8bfb3dc-ce01-461a-85cd-6921099909e2)<br>
    - Self message
<br>![](https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/86751964/b7fb5f67-60f2-4311-a8da-a76a49cf0ed3)<br>
    - Reply/Return message
<br>![](https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/86751964/33743867-8908-438b-9c05-de5416473e92)<br>


#### 🔎 파악한 내용을 바탕으로, 타입의 인스턴스를 생성하고, 메서드를 호출해봅시다.

- 아래 각자의 코드 참고
> 


---

### 🔗 프로젝트 링크

- [Kobe 🏀](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/kobe/230527_Study)
- [Moon 🌙](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/moon/week5_UML)
- [Whales 🐳]() - 추후 추가<br>
- [Dasan 🏞️](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/dasan/week5_UML)

---

### 📚 참고문서
- [WIKIPEDIA - Class diagram](https://en.wikipedia.org/wiki/Class_diagram)
- [nextree - UML: 클래스 다이어그램과 소스코드 매핑](https://www.nextree.co.kr/p6753/)
- [WIKIPEDIA - Sequence diagram](https://en.wikipedia.org/wiki/Sequence_diagram)
- [IBM Developer - Sequence diagram](https://developer.ibm.com/articles/the-sequence-diagram/)
- [블로그 - [UML] 시퀀스 다이어그램 (Sequence Diagram)](https://brownbears.tistory.com/511)