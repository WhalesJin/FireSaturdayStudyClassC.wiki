###### tags: `study`

# 230812 불타는 토요스터디 🔥

---
 
[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## ✏️ 주제: Keychain

### 🎯 실험 목표
- UserDefaults를 활용해 가벼운 정보를 저장할 수 있다.
- KeyChain을 활용해 민감한 정보를 저장할 수 있다.
- KeyChainItem 속 Attribute의 종류와 쓰임새를 이해할 수 있다.

### 📜 실험 2: KeyChain을 활용해 비밀번호를 저장하고, 검증하기

#### 📋 Todo

- KeyChain에 Data를 저장하기 위해 필요한 요소에는 무엇이 있는지 확인해봅시다.

    - Data, Attribute, KeychainItem은 서로 어떤 관계일까요? </br>

        <img src = "https://hackmd.io/_uploads/H13Loq8n3.png" width = "600"> </br>
        - 암호화한 Data와 Attributes를 함께 래핑하여 item을 만듭니다.
        - Attributes를 통해 item의 접근성을 제어하고 item을 검색할 수 있습니다.
    - 우리가 메인 화면에서 비밀번호를 만들어, Data로 저장하고 싶다면, 어떤 과정을 거쳐야 할까요?
        1. 비밀번호를 받아 Data 타입으로 만듭니다.
        2. 비밀번호를 저장하기 위한 쿼리를 만듭니다.
        3. 쿼리를 통해 Keychain에 비밀번호를 저장합니다.
            - 키체인에 아이템은 추가하기 위해 딕셔너리 형태의 쿼리 생성.
            - SecItemAdd 함수를 사용하여 키체인에 아이템을 저장
        4. 저장이 정상적으로 이루어졌는지 상태 코드를 확인합니다.
        
    - kSecClass 로는 kSecClassGenericPassword 를 활용합니다.
        - **kSecClassKey**
            - The value that indicates a cryptographic key item
        - **kSecClassGenericPassword**
            - The value that indicates a generic password item
    - 필요한 KeychainItem의 각 Attribute가 어떤 의미를 가지는지 이해해봅시다.
        - **kSecReturnAttributes**
            - A key whose value is a Boolean indicating whether or not to return `item attributes`
        - **kSecReturnData**
            - A key whose value is a Boolean indicating whether or not to return `item data`
        - **kSecValueData**
            - A key whose value is the item's data
   

- KeyChain에 저장된 Data를 꺼내오는 방법을 확인해봅시다.

    - SecItemCopyMatching 메서드의 두 매개변수를 확인해봅시다.
    ```swift
    func SecItemCopyMatching(
        _ query: CFDictionary,
        _ result: UnsafeMutablePointer<CFTypeRef?>?
    ) -> OSStatus
    ```
    - query는 무엇에 활용될까요?
        - 어떤 종류의 데이터를 저장할 것인지, 어떤 데이터를 저장하는지를 나타냅니다.
        - 결론적으로, Keychain 쿼리는 Keychain 데이터베이스와 상호작용하는 데 필요한 다양한 조건과 명령을 전달하는 매개체의 역할을 합니다. 이를 통해 개발자는 Keychain에 저장된 보안 정보를 효율적으로 관리하고 활용할 수 있습니다.
            1. **아이템 검색**: `SecItemCopyMatching` 함수를 사용하여 특정 조건에 일치하는 Keychain 아이템을 검색할 수 있습니다. 예를 들어, 특정 서비스나 계정에 대한 비밀번호를 검색하려면 `kSecAttrService` 및 `kSecAttrAccount` 속성을 사용한 쿼리를 생성합니다.
            2. **아이템 추가**: `SecItemAdd` 함수를 사용하여 Keychain에 새로운 아이템을 추가할 수 있습니다. 쿼리는 추가할 아이템의 속성 및 데이터를 포함합니다.
            3. **아이템 업데이트**: `SecItemUpdate` 함수를 사용하여 기존 Keychain 아이템을 업데이트합니다. 여기서 쿼리는 업데이트할 아이템의 식별 조건과 업데이트될 새로운 데이터 또는 속성을 모두 포함합니다.
            4. **아이템 삭제**: `SecItemDelete` 함수를 사용하여 Keychain 아이템을 삭제할 수 있습니다. 쿼리는 삭제할 아이템의 식별 조건을 포함합니다.
            5. **복수 아이템 검색**: `kSecMatchLimit` 속성을 `kSecMatchLimitAll`로 설정하여 여러 아이템을 한 번에 검색할 수 있습니다.
            6. **특정 형태의 반환 데이터 지정**: `kSecReturnData`, `kSecReturnAttributes`, `kSecReturnRef` 등의 속성을 사용하여 검색된 아이템의 반환 형태를 지정합니다.
            7. **동기화 설정**: `kSecAttrSynchronizable` 속성을 통해 iCloud Keychain 동기화 여부를 지정할 수 있습니다.
    - query 를 구성하는 요소들에는 무엇이 있을까요?
        - The item's class.
            - kSecClassGenericPassword: 일반 비밀번호.
            - kSecClassInternetPassword: 인터넷 비밀번호.
            - kSecClassCertificate: 인증서.
            - kSecClassKey: 암호화 키.
            - kSecClassIdentity: 개인 키와 관련된 인증서.
        - Attributes.
            - kSecAttrService: 서비스의 이름.
            - kSecAttrAccount: 계정 이름.
            - kSecAttrLabel: 사용자 정의 라벨.
            - kSecAttrAccessGroup: 액세스 그룹 (여러 앱 간의 공유를 위함).
            - kSecAttrSynchronizable: iCloud와의 동기화 여부.
            - … 그 외 다양한 속성들.
        - Search parameters.
            - kSecAttrAccessible: 특정 접근성을 가진 아이템을 검색하기 위해 사용됩니다.
            - kSecMatchItemList: 특정 아이템들만 검색하도록 지정된 리스트.
            - kSecMatchSearchList: 검색을 수행할 Keychain을 지정.
        - One or more return types.
    - result는 무엇에 활용될까요?
        - 꺼내온 데이터를 저장하기 위한 변수로 사용됩니다.
        - 검색한 항목에 대한 참조를 반환합니다.
        - 이 매개변수를 통해 item의 데이터와 속성을 반환하는데, 해당 query dictionary에서 item result key를 사용하여 result의 형식을 지정할 수 있습니다.



---

### 📚 참고문서
- [Apple Docs: Item Class Keys and Values](https://developer.apple.com/documentation/security/keychain_services/keychain_items/item_class_keys_and_values)
- [Apple Docs: Item Return Result Keys](https://developer.apple.com/documentation/security/keychain_services/keychain_items/item_return_result_keys)
- [Apple Docs: Item Attribute Keys and Values](https://developer.apple.com/documentation/security/keychain_services/keychain_items/item_attribute_keys_and_values)
- [Apple Docs: SecItemCopyMatching( _ : _ :)](https://developer.apple.com/documentation/security/1398306-secitemcopymatching)


---

### 각자의 코드

|Whales 🐳|Dasan 🏞️|Moon 🌙|Kobe 🏀|
|:--:|:--:|:--:|:--:|
|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/whales)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/dasan)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/moon)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/kobe)|
