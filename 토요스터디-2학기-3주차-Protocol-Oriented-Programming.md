# 230715 불타는 토요스터디 🔥

---
 
[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## ✏️ 주제: Protocol Oriented Programming

### 📜 실험 1: 기능을 위해 필요한 Protocol 타입을 설계하기

```swift
typealias WattPerHour = Int
typealias Watt = Int

protocol Chargeable {
    var maximumWattPerHour: WattPerHour { get }
    
    func convert(chargeableWattPerHour: WattPerHour) -> WattPerHour
}

extension Chargeable {
    func convert(chargeableWattPerHour: WattPerHour) -> WattPerHour {
        if chargeableWattPerHour < maximumWattPerHour {
            return chargeableWattPerHour
        } else {
            return maximumWattPerHour
        }
    }
}
```

---
### 📜 실험 2: Branch를 나누어 구현한 뒤 합치기

```swift
import Foundation

struct MacBook: Portable {
    let allowableChargeWattPerHour: WattPerHour
    let currentBattery: WattPerHour
    let maxBattery: WattPerHour = 100

    func chargeBattery(charger: Chargeable) {
        let chargeWattPerHour = charger.convert(chargeableWattPerHour: allowableChargeWattPerHour)

        let fullChargeTime = Double(maxBattery - currentBattery) / Double(chargeWattPerHour)

        print(String(format: "충전에 걸린 시간은 %.1f 시간입니다.", fullChargeTime))
    }
}
```
```swift
struct Charger: Chargeable, Portable {
    var maximumWattPerHour: WattPerHour
}

let appleWatchCharger = Charger(maximumWattPerHour: 5)
let iPhoneCharger = Charger(maximumWattPerHour: 18)
let iPadCharger = Charger(maximumWattPerHour: 30)
let macBookCharger96 = Charger(maximumWattPerHour: 96)
let macBookCharger106 = Charger(maximumWattPerHour: 106)

var whaleMacBook = MacBook(permittedChargeWattPerHour: 75, currentBattery: 20)

whaleMacBook.chargeBattery(charger: iPadCharger)

```

---

### 📜 실험 3: Protocol을 통해 가방에 넣기

```swift
protocol Portable { }

struct Bag {
    private var items: [Portable] = []

    mutating func put(item: Portable) {
        items.append(item)
    }

    func showItems() {
        for item in items {
            print("\(item)")
        }
    }
}
```
```swift
var dasanBag = Bag()
dasanBag.put(item: whaleMacBook)
dasanBag.put(item: macBookCharger96)
print(dasanBag.showItems())

```

---

### 📚 참고문서
- <Img src = "https://github.com/WhalesJin/ios-juice-maker-yagom/assets/124643545/959208cb-b8d4-4b43-adcd-e15609c75d65" width="20"/> [Docs - Protocols](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/) <br/>
- <Img src = "https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/124643545/b70dcc99-8763-4f13-932f-41686d73cc05" width="20"/>  [Github - Protocol & Extensions](https://kyungminleedev.github.io/notes/a-swift-tour-6-protocols-and-extensions/) <br/>
- <Img src = "https://hackmd.io/_uploads/ByTEsGUv3.png" width="20"/> [블로그 - .gitignore](https://kotlinworld.com/269)