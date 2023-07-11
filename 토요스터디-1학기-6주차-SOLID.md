# 230603 불타는 토요스터디 🔥

---
 
[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## 주제: SOLID ✏️

### 🎯 실험 목표
- SOLID 원칙을 준수하도록, 작성했던 코드를 리팩토링할 수 있다.
---

### 📜 실험 1: 사전과제를 SOLID를 준수하도록 리팩토링 해봅시다.

#### 🔎 Todo
- 1시간동안, 자신의 사전과제가 SOLID를 준수하도록 리팩토링 하는 시간을 갖습니다.
---
### 📜 실험 2: 돌아가면서 서로의 코드에 대해 이야기하는 시간을 갖습니다.

#### 🔎 Todo
- 상호 리뷰를 하는 시간을 갖습니다.
- 자신의 코드를 리뷰 받을 때에는, 다른 사람들이 이야기하는 내용을 정리하도록 합니다.
- 모두 한번씩 리뷰가 끝나면 SOLID에 대해 다시 한 번 정리하는 시간을 갖습니다

---

### 각자의 코드

#### Whales 🐳
𖤐 클래스와 메서드가 여러 기능들이 섞여 있어서 **Single Responsibility Principle(단일 책임의 원칙)** 에 어긋난다고 생각이 들어 기능분리 부분을 신경써서 수정했습니다.
- 파일구조
    <details>
    <summary>Before</summary>

    ```
    ├── main
    └── ExtensionMenu
    ```

    </details>

    ✅ After

    ```
    ├── main
    ├── ContactsError
    ├── Contacts
    └── ContactsList
    ```
- 수정코드
    <details>
    <summary>Before</summary>

    ```swift
    mutating func searchContact() throws {
        var nameList: [String] = []

        for person in contactsList {
            let name = person.components(separatedBy: " / ")[0]
            nameList.append(name)
        }

        print("연락처에서 찾을 이름을 입력해주세요 :", terminator: " ")

        if let searchName: String = readLine() {
            if nameList.contains(searchName) {
                for person in contactsList {
                    if person.hasPrefix(searchName) {
                        print("- \(person)")
                    }
                }
            } else {
                noName = searchName
                throw ContactsError.noNameError
            }
        }
    }
    ```
    </details>

    ✅ After

    ```swift
    private mutating func searchContact() throws {
        print("연락처에서 찾을 이름을 입력해주세요 :", terminator: " ")

        guard let searchName: String = readLine() else {
            return
        }

        if contactsList.nameList.contains(searchName) {
            printContacts(of: searchName)
        } else {
            noName = searchName
            throw ContactsError.noNameError
        }
    }

    // 해당 이름의 연락처 출력
    private func printContacts(of name: String) {
        for person in contactsList.list {
            if person.hasPrefix(name) {
                print("- \(person)")
            }
        }
    }
    ```
    </details>

<br/>

#### Dasan 🏞️
⚠️ **기존 코드**
기존 코드는 함수의 기능 분리만 되어있을 뿐, 파일 분리도 되지 않은 채 `main.swift` 파일에 **모든 코드가** 작성되어 있어 SOLID 원칙이 지켜지지 않았습니다.

<details>
    <summary>Before</summary>

```swift
// main.swift
enum InputError: Error {...}
class ContactInfo {...}

var inputs = [String]()
var contactInfoArray = [ContactInfo]()
    
func inputMenu() throws {...}
func selectMenu(selectedMenu: String) throws {...}
func addContactInfo() throws {...}
func printSortedContactList() {...}
func searchContactList() throws {...}
func receiveInputs() throws -> [String] {...}
func trimInputs(inputs: [String]) -> [String] {...}
func validateInputs(inputs: [String]) throws -> Bool {...}

try inputMenu()
    
```

</details>
<br>

✅ **수정 코드**

1. 제일 먼저 파일 분리를 진행하였습니다. 각 타입에게 한 가지 책임을 가질 수 있도록 파일 분리의 기준을 잡아 **Single Responsibility Principle(단일 책임의 원칙)** 의 기초가 되게 하였습니다.

    ✅ 수정한 파일 구조

    ```
    ├── main
    ├── ContactInfo
    ├── Contacts
    ├── ContactManager
    ├── InputsHandler
    └── InputError
    ```


<br>

2. `Addable`, `Searchalbe`이라는 Protocol를 통해 인터페이스들을 작은 단위로 분리시킴으로써 **Interface segregation principle(인터페이스 분리 원칙)** 을 지켜보고자하였습니다.
3. `Contacts` 내에서 사용되는 `ContactInfo` 타입을 주입함으로써, **Dependency inversion principle(의존관계 역전 원칙)** 을 지켜보려고 하였습니다.

    ✅ After

    ```swift
    protocol Addable {
        mutating func add(_ inputs: [String])
    }

    protocol Searchable {
        mutating func search()
    }

    struct Contacts: Addable, Searchable {
        private var contacts: [ContactInfo]

        init(contacts: [ContactInfo] = [ContactInfo]()) {
            self.contacts = contacts
        }

        internal mutating func add(_ inputs: [String]) {
            let contactInfo = ContactInfo()

            contactInfo.name = inputs[0]
            contactInfo.age = inputs[1]
            contactInfo.phoneNumber = inputs[2]

            print("입력한 정보는 \(contactInfo.age)세 \(contactInfo.name)(\(contactInfo.phoneNumber))입니다.")

            contacts.append(contactInfo)
        }

        internal func search() {
            print("연락처에서 찾을 이름을 입력해주세요", terminator: " : ")

            guard let optionalBinding = readLine() else {
                return
            }
            let nameToSearch = optionalBinding.trimmingCharacters(in: .whitespaces)

            var matchCounter = 0
            for contactInfo in contacts {
                if contactInfo.name == nameToSearch {
                    print("- \(contactInfo.name) / \(contactInfo.age) / \(contactInfo.phoneNumber)")
                    matchCounter += 1
                }
            }
            if matchCounter == 0 {
                print("연락처에 \(nameToSearch) 이(가) 없습니다.")
            }
        }

        private mutating func sort() {...}

        mutating func printSortedList() {...}
    }
    ```

<br/>

#### Moon 🌙
⚠️ **기존 코드**

기존 코드는 기능을 수행하는 객체도 없이 `main.swift`에서 바로 실행되는 코드와 함수들이 존재했습니다. 파일 분리도 기준이 명확하지 않은 상태였습니다.
<details>
<summary>Before</summary>

```swift
// main.swift
import Foundation

var stopLoop = Menu.addInformation
while stopLoop != Menu.quit {
    ...
}

func compare(a: ContactInformation, b: ContactInformation) -> Bool {...}

func readList() {...}

func changeInformationToString(information: ContactInformation) -> String {...}

func searchInfo() {...}
```
```swift
// addInfo.swift
import Foundation

func checkName(name: String) -> String {...}

func checkAge(age: String) -> Int {...}

func checkPhoneNumber(number: String) -> String {...}

func addInformation() {...}
```
```swift
// data.swift
import Foundation

enum Menu: String {...}

var contactInformationArray: [ContactInformation] = []

struct ContactInformation {...}
```

</details>
<br/>

✅ **수정 코드**

수정에는 **Single Responsibility Principle(단일 책임의 원칙)** 을 중심으로 생각하여 하나의 객체가 하나의 책임만 가질 수 있도록 수정하였습니다.

✅ After

```swift
// main.swift
var contactInformationList = ContactInformationList()
contactInformationList.start()
```
```swift
// Menu.swift
enum Menu: String {...}
```
```swift
// ContactInformation.swift
struct ContactInformation {
    let name: String
    let age: Int
    let phoneNumber: String
    
    func toString() -> String {...}
}
```
```swift
// ContactInformationList.swift
import Foundation

struct ContactInformationList {
    private var contactInformationArray: [ContactInformation] = []
    
    mutating func start() {...}

    private mutating func addInformation() {...}
    
    private mutating func readInformation() {...}

    private func searchInfomation() {...}
}
```
```swift
// ContactInformationValidator.swift
struct ContactInformationValidator {
    func checkName(name: String) -> String {...}

    func checkAge(age: String) -> Int {...}

    func checkPhoneNumber(number: String) -> String {...}
}
```

<br/>

#### Kobe 🏀
✅ **수정 코드**
✅ After

```swift!
protocol WriteUserMenuProtocol {
	func writeUserMenu(inputUserContact: (() -> Void)? ,lookAtContactList: (() -> Void)?, searchContactList: (() -> Void)?)
}

class SelectMenu: WriteUserMenuProtocol {
	let userInfoInput: UserInfoInput
	
	init(userInfoInput: UserInfoInput) {
		self.userInfoInput = userInfoInput
	}
	var isEnd: String?
	var lookAtContactList: (() ->Void)?
	
	func writeUserMenu(inputUserContact: (() -> Void)? ,lookAtContactList: (() -> Void)?, searchContactList: (() -> Void)?) {
		repeat {
			print("1) 연락처 추가 2) 연락처 목록보기 3) 연락처 검색 x) 종료")
			print("메뉴를 선택해주세요:", terminator: " ")
			
			let input = readLine()
			
			switch input {
			case "1":
				inputUserContact?()
				print()
			case "2":
				lookAtContactList?()
				print()
			case "3":
				searchContactList?()
				print()
			case "x":
				isEnd = "x"
				print()
				print("[프로그램 종료]", terminator: "\n")
				break
			default:
				print("선택이 잘못되었습니다 확인 후 다시 입력해주세요.")
				print()
			}
		} while isEnd != "x"
	}
}   
```

<br/>


---

### 📚 참고문서
<Img src = "https://github.com/WhalesJin/ios-juice-maker-yagom/assets/124643545/959208cb-b8d4-4b43-adcd-e15609c75d65" width="20"/> [Docs - Protocols](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/) <br/>
<Img src = "https://github.com/WhalesJin/ios-juice-maker-yagom/assets/124643545/959208cb-b8d4-4b43-adcd-e15609c75d65" width="20"/> [Docs - Inheritance](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/inheritance/) <br/>
<Img src = "https://github.com/WhalesJin/ios-juice-maker-yagom/assets/124643545/959208cb-b8d4-4b43-adcd-e15609c75d65" width="20"/> [Docs - Generics](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/generics/) <br/>
[🏀 노션 - SOLID](https://morgan-kang.notion.site/230520-TIL-SOLID-d77c52091c874ef4848376d248ee1eae) <br/>
<Img src = "https://github.com/WhalesJin/ios-juice-maker-yagom/assets/124643545/ad865807-d3a4-4345-9c55-d7a2c23761d5" width="20"/> [블로그 - swift SOLID](https://betterprogramming.pub/swift-s-o-l-i-d-21203ba3a226) <br/>
<Img src = "https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/124643545/b70dcc99-8763-4f13-932f-41686d73cc05" width="20"/>  [Github - Protocol & Extensions](https://kyungminleedev.github.io/notes/a-swift-tour-6-protocols-and-extensions/) <br/>