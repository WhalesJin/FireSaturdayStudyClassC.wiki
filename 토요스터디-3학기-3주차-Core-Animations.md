# 230916 불타는 토요스터디 🔥

---

[Whales 🐳](https://github.com/WhalesJin)<br>
[Kobe 🏀](https://github.com/devKobe24)<br>
▶︎ [Dasan 🏞️](https://github.com/DasanKim)<br>
[Moon 🌙](https://github.com/hojun-jo)

---

## 주제: Core Animations ✏️

## 🎯 실험 목표
- Layer를 활용해 원하는 형태의 View를 만들어보기
- Layer를 통해 기초적인 애니메이션을 만들어보기

<br>

## 📜 실험 1: Layer Based Drawing 해보기

### 🔎 CALayer
- 간단히 **그리기**만 한다면 UIBezierPath만 써도되지만, 애니메이션을 적용하고 싶다면 CALayer를 이용해야 합니다.
    - **UIBezierPath**: custom view에서 렌더링할 수 있는 직선 및 곡선 세그먼트로 구성된 path
    - **CAShapeLayer**: CALayer를 상속받고 있는 객체로 좌표 공간에 큐빅 Bezier spline을 그리는 레이어
        - CA는 Core Animation의 약자로 CALayer는 이미지 기반의 콘텐츠를 관리하고 해당 콘텐츠에 `애니메이션`을 적용할 수 있는 객체
- `UIBezierPath`의 cgPath을 `CALayer`의 Path에 할당하고 Layer를 설정해줍니다.
    1. UIBezierPath 를 생성해 원하는 모양의 path 를 생성
    2. 레이어의 path 프로퍼티에 UIBezierPath를 할당
    3. 레이어의 세부 사항(strokeColor, lineWidth 등)을 결정

    ```swift
    final class CustomView: UIView {
        private let cupBorderLayer = CAShapeLayer()

        private func drawCupBorder() {
            let path = UIBezierPath()
            path.move(to: CGPoint(x: 55, y: 95))
            path.addLine(to: CGPoint(x: 65, y: 305))
            path.addCurve(to: CGPoint(x: 180, y: 305), controlPoint1: CGPoint(x: 65, y: 330), controlPoint2: CGPoint(x: 180, y: 330))
            path.addLine(to: CGPoint(x: 190, y: 95))

            cupBorderLayer.frame = self.bounds
            cupBorderLayer.path = path.cgPath
            cupBorderLayer.lineWidth = 10
            cupBorderLayer.strokeColor = UIColor.lightGray.cgColor
            cupBorderLayer.fillColor = .none
        } 
        ...
    }
    ```

<br>

## 📜 실험 2: Layer-Based Animation 생성하기
- CALayerBasicAnimation 객체를 통한 animation 생성
    ```swift 
    func animateCoffee(_ isTapped: Bool) {
        let newPath =  UIBezierPath(rect: CGRect(x: 55, y: 330, width: 135, height: 0))

        let animation = CABasicAnimation()
        animation.keyPath = "path"
        animation.duration = 1
        animation.fillMode = .forwards
        animation.isRemovedOnCompletion = false

        if isTapped {
            animation.fromValue = newPath.cgPath
            animation.toValue = customView.beverageLayer.path
        } else {
            animation.fromValue = customView.beverageLayer.path
            animation.toValue = newPath.cgPath
        }

        customView.beverageLayer.add(animation, forKey: nil)
    }
    ```
### 🔎 fillMode와 isRemovedOnCompletion
이 두 가지 속성을 설정함으로써 애니메이션의 마지막 상태를 유지할 수 있습니다.
- fillMode
    - 활성 기간이 완료되면 receiver의 presentation을 frozen할지 remove할지 결정합니다.
    - Constants
        - removed: 애니메이션이 완료되면 receiver가 프레젠테이션에서 제거됨
        - forwards: 애니메이션이 완료되면 receiver가 final state로 표시됨
        - backwards: 애니메이션이 완료되면 0 이전의 값을 0으로 고정함
        - both: 오브젝트의 time space의 양쪽 끝에 값을 고정함
- isRemovedOnCompletion
    - 완료 시 대상 레이어의 애니메이션에서 애니메이션을 제거할지 여부를 결정함
- 참고: [Blog: CABasicAnimation 튜토리얼](https://yungsoyu.medium.com/core-animation%EC%9D%98-%EA%B8%B0%EB%B3%B8-cabasicanimation-%ED%8A%9C%ED%86%A0%EB%A6%AC%EC%96%BC-b9f8a3b41cf7)

<br>
    
## 📜 실험 3: 빨대 회전시키기
- Layer의 position과 anchorPoint 설정을 통한 빨대 회전
    - **position**: `부모 뷰`에서 해당 layer의 anchorPoint를 위치시킬 곳을 의미
    - **anchorPoint**: 해당 layer의 축이 될 곳을 가리키는 좌표값(0~1사이의 값을 가진다)
    - 지정된 anchorPoint를 지정된 position 좌표에 위치 시킨다.
        - position의 디폴트 값: 부모 뷰의 center 좌표
        - anchorPoint의 디폴트 값: (0.5, 0.5)

    ```swift
    func animateStraw(_ isTapped: Bool) {
        let animation = CABasicAnimation(keyPath: "transform.rotation.z")
        animation.duration = 1
        animation.fillMode = .forwards
        animation.isRemovedOnCompletion = false

        customView.strawLayer.position = .init(x: 172, y: 94)
        customView.strawLayer.anchorPoint = .init(x: 0.717, y: 0.269)

        if isTapped {
            animation.fromValue = 0
            animation.toValue = Double.pi / 40
        } else {
            animation.fromValue = Double.pi / 40
            animation.toValue = 0
        }

        customView.strawLayer.add(animation, forKey: nil)
    }
    ``` 

---

### 👉 각자의 코드

|Whales 🐳|Dasan 🏞️|Moon 🌙|Kobe 🏀|
|:--:|:--:|:--:|:--:|
|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/whales)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/dasan)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/moon)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/kobe)|

### 📚 참고문서
- [Apple docs: CAShapeLayer](https://developer.apple.com/documentation/quartzcore/cashapelayer)
- [Apple docs: UIBezierPath](https://developer.apple.com/documentation/uikit/uibezierpath)
- [Apple docs: fillMode](https://developer.apple.com/documentation/quartzcore/camediatiming/1427656-fillmode)
- [Apple docs: API Collection Fill Modes](https://developer.apple.com/documentation/quartzcore/camediatiming/fill_modes)
- [Apple docs: isRemovedOnCompletion](https://developer.apple.com/documentation/quartzcore/caanimation/1412458-isremovedoncompletion)
- [Blog: CALayer의 anchorPoint, position](https://skytitan.tistory.com/413)
