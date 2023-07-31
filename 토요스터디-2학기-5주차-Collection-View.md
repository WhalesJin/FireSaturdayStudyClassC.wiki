###### tags: `study`

# 230729 불타는 토요스터디 🔥

---
 
[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## 주제: CollectionView ✏️

## 🎯 실험 목표
- CollectionView를 생성하기 위해 필요한 구성요소를 이해할 수 있다.
- CollectionView의 scroll 방향을 바꾸어 가로 스크롤을 구현할 수 있다.

---

## 📜 실험 1: CollectionView 그리기




### 🔎UICollectionFlowLayout 인스턴스
> A layout object that organizes items into a grid with optional header and footer views for each section.
> 각 섹션에 대한 header 및 footer view 옵션이 있는 그리드로 항목을 구성하는 레이아웃 객체이다.

> 레이아웃 객체는 해당 위치를 정의하지만 **실제로 해당 정보를 해당 뷰에 적용하지는 않는다.** cell 및 supplementary view를 만들려면 컬렉션 뷰와 데이터 소스 개체 간의 조정이 필요하기 때문에 **컬렉션 뷰는 해당 레이아웃 정보를 적용**한다.


```swift
    let flowLayout = UICollectionViewFlowLayout()
    flowLayout.itemSize = CGSize(width: width, height: 200)
    flowLayout.minimumLineSpacing = 10
    flowLayout.minimumInteritemSpacing = 10
    flowLayout.scrollDirection = .horizontal

    collectionView.collectionViewLayout = flowLayout // 애니메이션 없음
   //collectionView.setCollectionViewLayout(flowLayout, animated: true) // 애니메이션 있음
        
```

### 🔎UICollectionViewDataSource 프로토콜
> The methods adopted by the object you use to manage data and provide cells for a collection view.
> 데이터를 관리하고 컬렉션 뷰에 **셀**을 제공하는 데 사용하는 개체에서 채택한 메서드

```swift
extension ViewController: UICollectionViewDataSource {
    func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return emojies.count
    }
    
    func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        guard let cell = collectionView.dequeueReusableCell(withReuseIdentifier: "cell", for: indexPath) as? CustomCell else {
            return CustomCell()
        }
        
        let data = emojies[indexPath.item]
        cell.update(data: data)
        
        return cell
    }
}
```

### 🔎UICollectionViewDelegateFlowLayout 프로토콜
> The methods that let you coordinate with a flow layout object to implement a grid-based layout.
> 그리드 기반 레이아웃을 구현하기 위해 **flowlayout** 객체를 조정할 수 있는 메서드

```swift
extension ViewController: UICollectionViewDelegateFlowLayout {
    // MARK: - 위 아래 간격
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumLineSpacingForSectionAt section: Int) -> CGFloat {
        return 10
    }

    // MARK: - 옆 간격
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumInteritemSpacingForSectionAt section: Int) -> CGFloat {
        return 10
    }

    // MARK: - 셀 사이즈
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {
        let width = collectionView.frame.width
        let height = collectionView.frame.height
        let size = CGSize(width: width, height: height)
        return size
    }
}
```

---
## 📜 실험 2: 가로 스크롤 적용해보기
아래 코드와 같이 레이아웃의 `scrollDirection` 값을 `.horizontal`로 설정

### 🔎 가로 스크롤 적용

```swift
    let flowLayout = UICollectionViewFlowLayout()
    
    flowLayout.scrollDirection = .horizontal

    collectionView.collectionViewLayout = flowLayout
        
```

### 🔎 심화
(Thanks to Mary)
```swift
extension ViewController: UICollectionViewDelegate {
    func scrollViewWillEndDragging(_ scrollView: UIScrollView, withVelocity velocity: CGPoint, targetContentOffset: UnsafeMutablePointer<CGPoint>) {
        // layout.minimumLineSpacing = 10
        let cellWidthIncludingSpacing = scrollView.frame.width + 10
        var offset = targetContentOffset.pointee
        let index = (offset.x + scrollView.contentInset.left) / cellWidthIncludingSpacing

        // var roundedIndex = round(index) 또는
        if scrollView.contentOffset.x > targetContentOffset.pointee.x {
            roundedIndex = floor(index)
        } else {
            roundedIndex = ceil(index)
        }

        offset = CGPoint(x: roundedIndex * cellWidthIncludingSpacing - scrollView.contentInset.left, y: -scrollView.contentInset.top)
        targetContentOffset.pointee = offset
    }
}
```

### 🔎 UICollectionViewDelegate vs. UICollectionViewDelegateFlowLayout
#### UICollectionViewDelegate
- item 선택, 강조 표시 및 해당 item에 대한 작업 수행을 포함하여 컬렉션뷰의 콘텐츠에 대한 사용자 상호 작용을 관리한다. 
- 따라서 Layout를 설정하려면 UICollectionViewFlowLayout 인스턴스와 같은 Layout 객체를 따로 만들어줘서 컬렉션뷰의 collectionViewLayout에 할당해줘야한다.

<details>
<summary> UICollectionViewDelegate + UICollectionViewFlowLayout 인스턴스 </summary>

```swift
class ViewController: UIViewController {
    (...)    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        collectionView.delegate = self
        collectionView.dataSource = self
        
        guard let width = collectionView.superview?.frame.width else { return }

        let flowLayout = UICollectionViewFlowLayout()
        flowLayout.itemSize = CGSize(width: width, height: 200)
        flowLayout.minimumLineSpacing = 10
        flowLayout.minimumInteritemSpacing = 10
        flowLayout.scrollDirection = .horizontal

        collectionView.collectionViewLayout = flowLayout // 애니메이션 없음
        
        collectionView.isPagingEnabled = false
        collectionView.decelerationRate = .fast
    }
}

extension ViewController: UICollectionViewDataSource { ... }

extension ViewController: UICollectionViewDelegate {
    func scrollViewWillEndDragging(_ scrollView: UIScrollView, withVelocity velocity: CGPoint, targetContentOffset: UnsafeMutablePointer CGPoint) {        
        (...)
    }
}
```
    
</details>

#### UICollectionViewDelegateFlowLayout
- 그리드 기반 레이아웃을 구현하기 위해 **flowlayout** 객체를 조정할 수 있는 메서드이다.
- UICollectionViewDelegate와 다르게 UICollectionViewFlowLayout 인스턴스와 같은 Layout 객체를 만들어주지 않아도 된다. 
- 또한 UICollectionViewDelegateFlowLayout는 **UICollectionViewDelegate를 상속받는** 프로토콜이다. 만약 item에 대한 작업 수행 및 사용자 상호 작용과 함께 레이아웃을 설정하고 싶다면 UICollectionViewDelegateFlowLayout만 채택해도 된다.

<details>
<summary> UICollectionViewDelegateFlowLayout</summary>

(scrollDirection 설정을 위해서 UICollectionViewFlowLayout 인스턴스도 필요합니다)

```swift
class ViewController: UIViewController {
    (...)
    override func viewDidLoad() {
        super.viewDidLoad()
        
        collectionView.delegate = self
        collectionView.dataSource = self
        
        let flowLayout = UICollectionViewFlowLayout()
        flowLayout.scrollDirection = .horizontal

        collectionView.collectionViewLayout = flowLayout // 애니메이션 없음
        //collectionView.setCollectionViewLayout(flowLayout, animated: true) // 애니메이션 있음
    
        collectionView.isPagingEnabled = false
        collectionView.decelerationRate = .fast
    }
}

extension ViewController: UICollectionViewDataSource {...}

extension ViewController: UICollectionViewDelegateFlowLayout {
    func scrollViewWillEndDragging(_ scrollView: UIScrollView, withVelocity velocity: CGPoint, targetContentOffset: UnsafeMutablePointer CGPoint) {
        (...)
    }
    
    // MARK: - 위 아래 간격
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumLineSpacingForSectionAt section: Int) -> CGFloat {
        return 10
    }

    // MARK: - 옆 간격
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumInteritemSpacingForSectionAt section: Int) -> CGFloat {
        return 10
    }

    // MARK: - 셀 사이즈
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {
        (...)
        return size
    }
}

```
    
</details>

#### 결론
(Thanks to 로웬)
- UICollectionViewDelegateFlowLayout -> 레이아웃 객체 따로 안만듦
- UICollectionView -> 레이아웃 객체 따로 만들어서 할당

---

### 📚 참고문서
- [Apple docs: UICollectionViewDelegateFlowLayout](https://developer.apple.com/documentation/uikit/uicollectionviewdelegateflowlayout)
- [Apple docs: UICollectionViewFlowLayout](https://developer.apple.com/documentation/uikit/uicollectionviewflowlayout)
- [Apple docs: UICollectionViewDelegate](https://developer.apple.com/documentation/uikit/uicollectionviewdelegate)
- [Apple docs: UICollectionViewDataSource](https://developer.apple.com/documentation/uikit/uicollectionviewdatasource)
- [Apple docs: UICollectionView](https://developer.apple.com/documentation/uikit/uicollectionview)
- [Apple docs: scrollViewWillEndDragging](https://developer.apple.com/documentation/uikit/uiscrollviewdelegate/1619385-scrollviewwillenddragging)

---

### 각자의 코드

|Whales 🐳|Dasan 🏞️|Moon 🌙|Kobe 🏀|
|:--:|:--:|:--:|:--:|
|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/whales)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/dasan)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/moon)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/kobe)|
