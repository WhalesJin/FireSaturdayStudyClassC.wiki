###### tags: `study`

# week2. Type
tag : `토요스터디` `제출용` `type`

## 2주차 토요스터디[9기] C반

### 참여자
- DasanKim🍟, EtialMoon🎧, Kobe🏀, Whales🐋

### 실험 주제
- Type

### 실험내용

| 구매 | 품절 | 두 번 구매 |
| :--------: | :--------: | :--------: |
| ![studyWeek2_구매완료](https://user-images.githubusercontent.com/124643545/236645531-e2180c5d-d04a-4778-804e-8c177ae58e1f.gif) | ![studyWeek2_품절](https://user-images.githubusercontent.com/124643545/236645550-ee96b1eb-b3a0-41cc-af22-b1ed5d382eb5.gif) | ![studyWeek2_두번 구매](https://user-images.githubusercontent.com/124643545/236645564-db350377-49cd-4e6d-abbc-b8125c3ebbb7.gif) |



### 타입별 코드
- <details close>
  <summary>main</summary>
    
    ```swift
    var kobe: ShopManager = ShopManager(name: "Korea", price: 1000)
    var moon: ShopManager = ShopManager(name: "America", price: 500)

    var dasan: Camper = Camper()

    try dasan.buy(from: kobe)
    try dasan.buy(from: kobe)
    try dasan.buy(from: moon)
    ```
    </details>

- <details close>
  <summary>OrderError</summary>

    ```swift
    enum OrderError: Error {
        case wrongInput
        case outOfStock
    }
    ```
    </details>

- <details close>
  <summary>Shop</summary>

    ```swift
    class Shop {
        private(set) var name: String
        private(set) var price: Int
        var productsList: [String?] = ["볼펜", "텀블러", "다이어리", "에코백", "머그컵", "후드집업"]

        init(name: String, price: Int) {
            self.name = name
            self.price = price
        }

        func showProductsList() {
            print("어서오세요! \(name)입니다!")
            for (index, product) in productsList.enumerated() {
                if let product {
                    print("\(index)번 상품은 \(product)입니다.")
                } else {
                    print("\(index)번 상품은 품절입니다.")
                }
            }
            print()
        }
    }
    ```
    </details>

- <details close>
  <summary>ShopManager</summary>

    ```swift
    class ShopManager: Shop {

        private func takeOrder() throws -> Int {
            showProductsList()
            print("구매할 상품 번호를 말씀해주세요 :", terminator: " ")

            guard let input = readLine(), let productNumber = Int(input),
                  0...5 ~= productNumber
            else {
                throw orderError.wrongInput
            }

            return productNumber
        }

        func checkOrder() throws -> Bool {
            var selectedProduct: String = String()
            var selectedProductNumber: Int = Int()

            do {
                selectedProductNumber = try takeOrder()
                selectedProduct = try checkStock(of: selectedProductNumber)
                notifyOrderResult(product: selectedProduct, selectedProductNumber)
                return true
            } catch orderError.wrongInput {
                print("잘못된 입력입니다.")
                return false
            } catch orderError.outOfStock {
                print("\(selectedProductNumber)번 상품은 품절입니다.\n")
                return false
            }
        }

        private func checkStock(of productNumber: Int) throws -> String {
            guard let product = productsList[productNumber] else {
                throw orderError.outOfStock
            }
            productsList[productNumber] = nil

            return product
        }

        private func notifyOrderResult(product: String, _ productNumber: Int) {
            print("\(productNumber)번 상품 \(product) 구매가 완료되었습니다.")
        }
    }
    ```
    </details>

- <details close>
  <summary>Camper</summary>

    ```swift
    struct Camper {
        private var budget: Int = 2000

        mutating func buy(from shopManager: ShopManager) throws {

            if budget >= shopManager.price {
                if try shopManager.checkOrder() {
                    budget -= shopManager.price
                    print("잔액이 \(budget)원입니다.\n")
                }
            } else {
                print("잔액이 부족합니다. 현재 잔액은 \(budget)원 입니다.")
            }
        }
    }
    ```
    </details>



