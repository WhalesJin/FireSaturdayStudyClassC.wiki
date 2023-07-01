# 230701 불타는 토요스터디 🔥

---
 
[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## ✏️ 주제: TableView 
<br>

## 🎯 실험 목표
- TableView를 생성할 수 있다.
- TableView의 Section과 Row의 개념을 이해하고, 원하는 정보를 Cell 에 표현할 수 있다.
<br>

---

## 📜 실험 1: tableView과 CustomCell 만들기

### 각자의 코드

|Whales 🐳|Dasan 🏞️|Moon 🌙|Kobe 🏀|
|:--:|:--:|:--:|:--:|
|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/whales)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/dasan)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/moon)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/kobe)|
<br>

---
## 📜 실험 2: 원하는 정보를 Section에 맞게 tableView에 표시하기

```swift
func numberOfSections(in tableView: UITableView) -> Int {}
    
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {}
    
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {}
    
func tableView(_ tableView: UITableView, titleForHeaderInSection section: Int) -> String? {}
```

<br>

### 🔎 각 메서드는 언제, 어떤 상황에서 호출될까요?
테이블 뷰는 세로로 스크롤되는 콘텐츠 row(행)를 단일 column(열)에 display합니다.

#### 1️⃣ Provide the numbers of rows and sections
- 테이블 뷰가 **화면에 표시되기 전**에, 총 `rows` 및 `sections` 수를 지정하라는 메시지가 표시됩니다. `data source` object는 다음 두 가지 방법을 사용하여 이 정보를 제공합니다.

   ```swift
   func numberOfSections(in tableView: UITableView) -> Int  // Optional 
   func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int
   ```
- numberOfSections(in:)
    > Asks the data source to return the number of sections in the table view 
    - 테이블 뷰는 `data source`에 테이블 뷰 `sections` 수를 반환하도록 요청
    - 이 메서드를 구현하지 않으면, 테이블은 하나의 section으로 테이블을 구성

- tableView(_ :numberOfRowsInSection:)
    > Tells the data source to return the number of rows in a given section of a table view.
    - 테이블 뷰는 테이블 뷰의 지정된 `section`에 있는 `row` 수를 반환하도록 `data source`에 지시)

#### 2️⃣ Create and configure cells for each row
- 테이블 뷰가 **화면에 표시되기 전**에, `data source` object에 테이블의 표시된 부분 또는 그 근처에 있는 `row`에 대한 `cell`을 제공하도록 요청합니다. `data source` object의 `tableView(_:cellForRowAt:)` 메서드는 신속하게 응답해야 합니다.

- tableView(_ :cellForRowAt:)
    > Asks the data source for a cell to insert in a particular location of the table view.
    - 테이블 뷰의 특정 위치에 **삽입할** `cell`을 `data source`에 요청
      
#### 3️⃣ Adding headers and footers to table sections
- 테이블 뷰가 **화면에 표시되기 전**에, `data source` object에 지정된 `section`의 `머리글 및 바닥글` 제목을 요청합니다.

- tableView(_ :titleForHeaderInSection:)
    > Asks the data source for the title of the header of the specified section of the table view.
    - 테이블 뷰에서 지정된 섹션의 `머리글` **제목**을 `data source`에 요청
<br>

### 🔎 우리는 메서드를 정의할 뿐, 직접 호출해주고 있지 않습니다. 누가 호출해주고 있는 것일까요?

- 위 메서드들은 위의 설명에서 알 수 있듯이 `테이블 뷰`가 호출을 한다.

- 하지만 메소드를 가지고 직접 일을 하는 것은 `data source` object(이 프로젝트에선 `viewController`)이다.

<br>

### 🔎 SOLID와 TableView
(Thanks to Moon)

#### 1️⃣ OCP (Open/closed principle)
> 소프트웨어 요소는 확장에는 열려 있으나 변경에는 닫혀 있어야 한다.
- `TableViewDataSource`를 수정하지 않더라도(변경에 닫힘) `TableViewDataSource` 채택한 애는 뭐든 들어올 수 있다.(확장에 열림)

#### 2️⃣ ISP (Interface segregation principle)
> 특정 클라이언트를 위한 인터페이스 여러 개가 범용 인터페이스 하나보다 낫다.
- `TableViewDataSource`, `TableViewDelegate`(TableView를 위한 인터페이스)

#### 3️⃣ DIP (Dependency inversion principle)
> 프로그래머는 “추상화에 의존해야지, 구체화에 의존하면 안된다.” 의존성 주입은 이 원칙을 따르는 방법 중 하나다.
- `TableView`(구체적), `ViewController`(구체적) 모두 `TableViewDataSource`(추상적)에 의존한다.

<br>

---

### 📚 참고문서
- <Img src = "https://github.com/WhalesJin/ios-juice-maker-yagom/assets/124643545/959208cb-b8d4-4b43-adcd-e15609c75d65" width="20"/> [Docs - Filling a table with data](https://developer.apple.com/documentation/uikit/views_and_controls/table_views/filling_a_table_with_data) 
- <Img src = "https://github.com/WhalesJin/ios-juice-maker-yagom/assets/124643545/959208cb-b8d4-4b43-adcd-e15609c75d65" width="20"/> [Docs - Adding headers and footers to table sections](https://developer.apple.com/documentation/uikit/views_and_controls/table_views/adding_headers_and_footers_to_table_sections)