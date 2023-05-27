###### tags: `study`

# 230520 불타는 토요스터디 🔥

[2주차 토요스터디[9기] C반](https://github.com/WhalesJin/FireSaturdayStudyClassC/wiki/%ED%86%A0%EC%9A%94%EC%8A%A4%ED%84%B0%EB%94%94-2%EC%A3%BC%EC%B0%A8---Type#2%EC%A3%BC%EC%B0%A8-%ED%86%A0%EC%9A%94%EC%8A%A4%ED%84%B0%EB%94%949%EA%B8%B0-c%EB%B0%98)
[참여자](https://github.com/WhalesJin/FireSaturdayStudyClassC/wiki/%ED%86%A0%EC%9A%94%EC%8A%A4%ED%84%B0%EB%94%94-2%EC%A3%BC%EC%B0%A8---Type#%EC%B0%B8%EC%97%AC%EC%9E%90)
[실험 주제](https://github.com/WhalesJin/FireSaturdayStudyClassC/wiki/%ED%86%A0%EC%9A%94%EC%8A%A4%ED%84%B0%EB%94%94-2%EC%A3%BC%EC%B0%A8---Type#%EC%8B%A4%ED%97%98-%EC%A3%BC%EC%A0%9C)
[실험내용](https://github.com/WhalesJin/FireSaturdayStudyClassC/wiki/%ED%86%A0%EC%9A%94%EC%8A%A4%ED%84%B0%EB%94%94-2%EC%A3%BC%EC%B0%A8---Type#%EC%8B%A4%ED%97%98%EB%82%B4%EC%9A%A9)
[타입별 코드](https://github.com/WhalesJin/FireSaturdayStudyClassC/wiki/%ED%86%A0%EC%9A%94%EC%8A%A4%ED%84%B0%EB%94%94-2%EC%A3%BC%EC%B0%A8---Type#%ED%83%80%EC%9E%85%EB%B3%84-%EC%BD%94%EB%93%9C)

---
## 참여자
[Whales 🐳](https://github.com/WhalesJin) - 추후 추가
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## 실험주제 : Singleton Pattern / View Life Cycle

### 🎯 실험 목표
- View Life Cycle과 관련된 메서드가 언제, 어떤 상황에서 호출되는지 알 수 있다. 🙋‍♂️
- Singleton Pattern을 활용해 다수의 View Controller가 정보를 공유하도록 할 수 있다. 🙋‍♂️

---
## 실험내용

### 📜 실험 1: ViewController 전환 시 호출되는 Life Cycle 관련 메서드를 확인해봅시다.

#### 🔎 View Life Cycle을 담당하는 메서드들을 재정의해 호출되는 시점을 파악해봅시다.

- 아래 각자의 코드 참고
> loadView()는 super 키워드를 쓰면 안된다고 한다. 그 이유에 대한 고찰은 추가 실험 키워드에서 계속됩니다.

#### 🔎 화면 전환 시 View Life Cycle과 관련한 메서드가 어떤 순서로 호출되는지 확인합시다.

<img src= "https://github.com/DasanKim/study/blob/main/week4/image/lifeCycle.jpg?raw=true" width="800">

- `Same As Destination(or Automatic)`인 경우, 두번째 뷰가 첫번째 뷰 위에 나타나지만 Life Cycle을 통하여 첫번째 뷰가 사라지지 않고 두번째 뷰 뒤에 있음을 알 수 있습니다.
- `Full Screen`인 경우, Life Cycle을 통하여 두번째 뷰가 첫번째 뷰를 다 덮기 때문에 MainViewController의 뷰가 사라졌다가 나타나는 것을 볼 수 있습니다.

---

### 📜 실험 2: Singleton Pattern을 활용해 다수의 ViewController에서 하나의 정보를 공유해봅시다.

- 아래와 같이 PointManager을 Singleton class으로 만든 후, 서로 다른 ViewController에서 point에 접근할 수 있도록 하였습니다.

```swift
class PointManager {
   static let shared = PointManager()
   var point: Int = 50

   private init() {}
}
```

---

### 📜 추가 실험 키워드

#### 🔎 Delegation Pattern

- [공식 문서](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/#Delegation) 읽고 코드로 연습해보았습니다.

#### 🔎 super 키워드의 역할
> iOS에서 ‘**super**’ 키워드는 부모 클래스의 메서드, 프로퍼티 및 초기화를 호출하고 부모 클래스에 대한 접근을 제공하는 역할을 합니다.

1. **부모 클래스의 메서드 호출**
    
    ‘**super**’를 사용하여 부모 클래스의 메서드를 호출할 수 있습니다.
    
    이는 자식 클래스에서부모 클래스의 동작을 재사용하거나 확장할 때 유용합니다.
    
    예를 들어, 부모 클래스에 구현된 메서드를 호출하고, 추가적인 로직을 수행하거나 결과를 조작하는 등의 작업을 할 수 있습니다.
    
    ```swift
    class ParentClass {
    	func someMethod() {
    		// 부모 클래스의 메서드 구현
    	}
    }
    
    class ChildClass: ParentClass {
    	override func someMethod() {
    		super.method() // 부모 클래스의 메서드 호출
    		// 추가적인 로직 수행
    	}
    }
    ```
    
2. **부모 클래스의 프로퍼티 접근**
    
    ‘**super**’를 사용하여 부모 클래스의 프로퍼티에 접근할 수 있습니다.
    
    자식 클래스에서 부모 클래스의 프로퍼티를 읽거나 쓰는 작업을 할 때 사용합니다.
    
    ```swift
    class ParentClass {
    	var someProperty: Int = 0
    }
    
    class ChildClass: ParentClass {
    	override init() {
    		super.init()
    		super.someProperty = 10 // 부모 클래스의 프로퍼티에 접근 및 수정
    	}
    }
    ```
    
3. **부모 클래스의 초기화 호출**
    
    초기화 과정에서 ‘**super**’를 사용하여 부모 클래스의 초기화 메서드를 호출해야 합니다.
    
    이를 통해 상속 계층 구조에서 초기화가 올바르게 이루어집니다.
    
    ```swift
    class ParentClass {
    	init() {
    		// 부모 클래스의 초기화 작업
    	}
    }
    
    class ChildClass: ParentClass {
    	override init() {
    		super.init() // 부모 클래스의 초기화 호출
    			// 자식 클래스의 초기화 작업
    	}
    }
    ```
    
    위의 예시에서 ‘**super**’ 키워드는 부모 클래스와 자식 클래스 간에 관계를 형성하고 상호작용할 수 있도록 도와줍니다.
    
    부모 클래스의 메서드, 프로퍼티, 초기화에 접근하여 코드의 재사용성과 확장성을 높이는 데 사용됩니다.
   
#### 🔎 super.loadView()를 사용하면 안되는 이유

iOS의 ‘**loadView()**’ 메서드에서 ‘**super.loadView()**’를 호출해서는 안 되는 이유는 ‘**loadView()**’ 메서드가 뷰 컨트롤러의 뷰를 생성하고 설정하는 역할을 수행하기 때문입니다.

‘**loadView()**’ 메서드는 UIVIewController 클래스의 메서드로, 해당 뷰 컨트롤러의 뷰를 생성하고 초기화하는 역할을 합니다.

기본적으로 ‘**loadView()**’ 메서드는 뷰를 생성하여 ‘**view**’ 프로퍼티에 할당합니다.

만약 ‘**super.loadView()**’를 호출하면 부모 클래스인 UIVIewController의 ‘**loadView()**’ 메서드가 실행되어 기본 동작인 빈 뷰를 생성하고 ‘**view**’ 프로퍼티에 할당합니다.

일반적으로 뷰 컨트롤러에서 ‘**loadView()**’ 메서드를 오버라이드하여 직접 커스텀 뷰를 생성하고 설정하거나, 스토리보드 또는 nib 파일과 연결된 뷰를 로드하고 설정하는 작업을 수행합니다.

따라서 ‘**super.loadView()**’를 호출하면 뷰 컨트롤러의 ‘**loadView()**’ 메서드가 기본 동작을 수행하여 뷰를 생성하고 ‘**view**’ 프로퍼티에 할당하므로, 커스텀 뷰나 스토리보드 뷰가 덮어씌워지게 됩니다.

따라서 ‘**loadView()**’ 메서드를 오버라이드하고 사용할 때는 ‘**super.loadView()**’를 호출하지 않고 직접 뷰를 생성하고 설정해야 합니다.

예를 들어, 커스텀 뷰를 생성하여 ‘**view**’ 프로퍼티에 할당하는 코드를 작성할 수 있습니다.

```swift
class CustomViewController: UIViewController {
	override func loadView() {
		let customView = CustomView() // 커스텀 뷰 생성
		view = customView // 뷰 프로퍼티에 할당
	}
}
```

이렇게 하면 ‘**super.loadView()**’를 호출하지 않고, 뷰 컨트롤러의 ‘**loadView()**’ 메서드에서 직접 커스텀 뷰를 생성하고 설정할 수 있습니다.


---

### 🔗 프로젝트 링크

- [Kobe 🏀](https://github.com/DasanKim/study/tree/main/week4/kobe)
- [Moon 🌙](https://github.com/DasanKim/study/tree/main/week4/moon)
- [Whales 🐳]() - 추후 추가<br>
- [Dasan 🏞️](https://github.com/DasanKim/study/tree/main/week4/dasan)

---

### 📚 참고문서
- [🍎Apple Doc - loadview](https://developer.apple.com/documentation/uikit/uiviewcontroller/1621454-loadview)
- [🍎Apple Doc - inheritance](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/inheritance/)
- [🍎Apple Doc - Delegation](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/#Delegation)