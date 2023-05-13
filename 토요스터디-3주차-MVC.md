###### tags: `study`

# 230513 불타는 토요스터디 🔥

---

[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## 주제: MVC ✏️
### 실험 목표
- 하나의 앱을 구성하고 MVC 구조를 이해하기 🙋‍♂️
- Notification Center를 활용해 이벤트를 처리하기 🙋‍♂️

---

### ViewController 파일 내부에서 View와 Controller를 나누어 봅시다.
```swift!
import UIKit
// Controller
class ViewController: UIViewController {
    // View
    @IBOutlet weak var nameTextField: UITextField!
    @IBOutlet weak var phoneNumberTextField: UITextField!
    @IBOutlet weak var nameLabel: UILabel!
    @IBOutlet weak var phoneNumberLabel: UILabel!
    
	// Model
    var registrantList: [Registrant] = []
    
    override func viewDidLoad() {
        super.viewDidLoad()
    }
	
	var name: String?
	var phoneNumber: String?
	
	// Controller
    @IBAction func hitRegisterButton(_ sender: Any) {
		guard let name = self.nameTextField.text else { return }
		guard let phoneNumber = self.phoneNumberTextField.text else { return }
		
		self.name = name
		self.phoneNumber = phoneNumber
		
		register()
    }
    
	// Controller
    @IBAction func hitCheckButton(_ sender: Any) {
		print("hitCheckButton")
		guard let name = name else { return }
		guard let phoneNumber = phoneNumber else { return }
		let registrant = Registrant(name: name, phoneNumber: phoneNumber)
    }
}
```

---

### 왜 Cocoa MVC 패턴은 View와 Controller를 분리하기 어려운 것인지, 설명해봅시다.

> Cocoa의 MVC 패턴에서 View와 Controller를 분리하는 데 어려움이 있는 것은 주로 패턴과 Cocoa 프레임워크가 디자인된 방식 때문입니다. 주된 이유는 다음과 같습니다.
> 

1. **디자인에 의한 긴밀한 결합**
Cocoa에서 구현된 MVC 패턴은 종종 보기와 컨트롤러 사이의 긴밀한 결합을 포함합니다. 
Controller는 View를 관리하고 View와의 사용자 상호 작용을 처리하므로 긴밀하게 통신해야 합니다.
이 디자인은 둘을 완전히 분리하는 것을 어렵게 만들 수 있습니다.

2. **이벤트 처리**
사용자 상호 작용 이벤트는 일반적으로 MVC 패턴에서 컨트롤러에 의해 처리됩니다.
사용자가 보기와 상호 작용하면(예: 버튼 클릭) 해당 이벤트는 처리를 위해 컨트롤러로 전송됩니다.
그런 다음 컨트롤러는 필요한 경우 모델을 업데이트하고 모델의 변경 사항에 따라 보기를 업데이트합니다.
이 상호 작용 흐름은 또한 보기와 컨트롤러를 하나로 묶습니다.

3. **View Lifecycle Management**
iOS 개발에서 View Controller는 View의 생명 주기 관리를 담당합니다.
여기에는 뷰 로드, 뷰 표시 및 사라짐 처리, 메모리 관리 및 방향 변경이 포함됩니다.
이 책임은 자연스럽게 View와 Controller를 함께 묶어 분리하기 어렵게 만듭니다.

4. **데이터 바인딩**
MVC에서 컨트롤러는 종종 모델과 보기 간의 데이터 바인딩을 위한 중개자 역할을 합니다.
컨트롤러는 모델이 변경될 때 뷰를 업데이트하고 사용자가 뷰와 상호 작용할 때 모델을 업데이트합니다. Controller의 이 역할은 또한 View와 Controller 사이의 연결을 생성합니다.

---

### StoryBoard는 MVC 패턴의 관점에서 View라고 볼 수 있을까요?

---

#### [Whales 🐳]

Cocoa MVC 패턴에서는 View와 Controller를 명확하게 구분짓기 어려워 ViewController로 간다고 배웠는데
StoryBoard를 다시 MVC 패턴의 관점으로 생각을 해보아야 한다는 부분이 혼란스럽습니다.

보여주는 부분을 가지고 있어서 겉보기엔 View 같은데 connect로 또 연결해서 뭔가를 하기도 해서 Controller의 특성도 가지고 있는 것 같다고 생각합니다. 음 그러면 ViewController 일까요?

---
#### [Dasan 🏞️]
View라고만 보기 어려울 것 같습니다.
- View의 역할을 하면서, View와 Medel을 연결하는 내용을 갖고 있기 때문에 Controller의 역할도 하고 있다고 생각합니다.
- [UIStoryBoard](https://developer.apple.com/documentation/uikit/uistoryboard)에서 설명하는 바와 같이, StroyBoard는 ViewController의 컨텐츠를 시각적으로 구성하고 있습니다.


---
#### [Moon 🌙]
그렇다고 볼 수도 있고, 아닐 수도 있을 것같습니다.

스토리보드에서 버튼을 눌러 IBAction으로 함수를 실행하는 것을 뷰가 사용자의 액션을 컨트롤러에 전달하는 것이라고 할 수도 있을 것같고, 버튼이 직접 기능을 수행하는 것이라고 할 수도 있을 것같습니다.


---
#### [Kobe 🏀]
🔐 볼 수 없다고 생각합니다.

사용자에게 UI를 보여주는 관점에서 보면 View라고 볼 수 있으나, 뷰와 모델 사이에서의 중개자 역할도 하기 때문에 Controller의 역할도 한다고 생각합니다.

예를 들어 사용자의 이름 데이터를 입력 받아 버튼을 눌렀을 때 버튼 누름과 동시에 모델의 데이터가 바뀌게 되면서 화면의 UILabel에 이름이 나타나게 되는데 그 때 중개자의 역할을 한다고 생각합니다.

UITextField나 UIButton이 화면에 나타나는 관점에서 보면 뷰의 역할도 한다고 생각합니다.

즉, View와 Controller의 역할 두 가지 모두 한다고 생각하기 때문에 볼 수 없다고 생각합니다.

---

### Notification Center를 활용해 변화를 감지해봅시다!!

[Kobe 🏀](https://github.com/devKobe24/230513_Study_Class_C/tree/main/Kobe)
[Moon 🌙](https://github.com/devKobe24/230513_Study_Class_C/tree/main/Moon)
[Whales 🐳](https://github.com/devKobe24/230513_Study_Class_C/tree/main/Whales)
[Dasan 🏞️](https://github.com/devKobe24/230513_Study_Class_C/tree/main/Dasan)

---

### Observer pattern
![](https://github.com/devKobe24/230513_Study_Class_C/blob/main/Observer/%EB%AC%B4%EC%A0%9C.001.jpeg?raw=true)

[Observer pattern code 😎](https://github.com/devKobe24/230513_Study_Class_C/tree/main/Observer)

---

### 참고문서
[Property-Observers](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/properties/#Property-Observers)