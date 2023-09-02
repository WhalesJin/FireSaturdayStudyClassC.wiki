###### tags: `study`

# 230902 불타는 토요스터디 🔥

---
 
- [Whales 🐳](https://github.com/WhalesJin)
- [Dasan 🏞️](https://github.com/DasanKim)
- [Moon 🌙](https://github.com/hojun-jo)
- [Kobe 🏀](https://github.com/devKobe24)

---

## ✏️ 주제: UIView Animations

### 🎯 실험 목표
- UIView의 animate 메서드를 활용하여 ImageView를 좌우로 움직이는 애니매이션을 만들어봅니다.
- animateKeyframes를 활용해봅니다.

### 📜 실험 1: 이모티콘 만들기 - 에러를 만난 코비

#### 📋 Todo

- UIView의 `animate` 메서드를 활용하여 `에러를 만난 코비` 이모티콘을 만들어봅시다!

<img src = "https://github.com/devKobe24/images/blob/main/%E1%84%8B%E1%85%A6%E1%84%85%E1%85%A5%E1%84%85%E1%85%B3%E1%86%AF%E1%84%86%E1%85%A1%E1%86%AB%E1%84%82%E1%85%A1%E1%86%AB%E1%84%8F%E1%85%A9%E1%84%87%E1%85%B5.gif?raw=true" alt="GIF" loop="infinite" width = 300>

```swift!
import UIKit

class ViewController: UIViewController {
    
    @IBOutlet weak var mainImageView: UIImageView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
    }
    
    @IBAction func didTapFindErrorButton(_ sender: Any) {
        // MARK: - Animate
        
        firstMove()
    }
    
    func firstMove() {
        UIView.animate(
            withDuration: 0.02,
            delay: 0,
            options: [.curveEaseInOut]) {
                self.mainImageView.frame.origin.x = self.mainImageView.frame.origin.x + 10
            } completion: {_ in
                print("finished_1")
                self.moveRight()
            }
    }
    
    func moveRight() {
        UIView.animate(
            withDuration: 0.02,
            delay: 0,
            options: [.curveEaseInOut]) {
                self.mainImageView.frame.origin.x = self.mainImageView.frame.origin.x + 10
            } completion: { _ in
                print("finished_2")
                self.moveCenter()
            }
    }
    
    func moveCenter() {
        UIView.animate(
            withDuration: 0.02,
            delay: 0,
            options: [.curveEaseInOut]) {
                self.mainImageView.frame.origin.x = self.mainImageView.frame.origin.x - 10
            } completion: { _ in
                print("finished_3")
                self.moveLeft()
            }
    }
    
    func moveLeft() {
        UIView.animate(
            withDuration: 0.02,
            delay: 0,
            options: [.curveEaseInOut]) {
                self.mainImageView.frame.origin.x = self.mainImageView.frame.origin.x - 10
            } completion: { _ in
                print("finished_4")
                self.firstMove()
            }
    }
}
```
---

### 📜 실험 2: 이모티콘 만들기 - 새 맥북을 구매한 코비

#### 📋 Todo
- `animateKeyframes` 을 활용하여 아래와 같은 `새 맥북을 구매한 코비` 이모티콘을 만들어봅시다.

<img src = "https://github.com/devKobe24/images/blob/main/%E1%84%89%E1%85%A2%E1%84%86%E1%85%A2%E1%86%A8%E1%84%87%E1%85%AE%E1%86%A8%E1%84%8B%E1%85%B3%E1%86%AF%E1%84%89%E1%85%A1%E1%86%AB%E1%84%8F%E1%85%A9%E1%84%87%E1%85%B5.gif?raw=true" alt="GIF" loop="infinite" width = 300>

```swift!
import UIKit

class ViewController: UIViewController {
    
    @IBOutlet weak var mainImageView: UIImageView!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
    }
    
    @IBAction func didTapBuyNewMacbook(_ sender: Any) {
        UIView.animateKeyframes(
            withDuration: 0.5,
            delay: 0,
            options: [.repeat]
        ) {
               UIView.addKeyframe(
                   withRelativeStartTime: 0,
                   relativeDuration: 1/3.0
               ) { [self] in
                   mainImageView.transform = CGAffineTransform(
                       scaleX: 0.5,
                       y: 1.5
                   )
               }

               UIView.addKeyframe(
                   withRelativeStartTime: 1/4.0,
                   relativeDuration: 7/8.0
               ) { [self] in
                   mainImageView.transform = CGAffineTransform(
                       scaleX: 1.2,
                       y: 0.8
                   )
               }

               UIView.addKeyframe(
                   withRelativeStartTime: 7/8.0,
                   relativeDuration: 1
               ) { [self] in
                   mainImageView.transform = CGAffineTransform(
                       scaleX: 1,
                       y: 1
                 )
            }
        }
    }
}
```

---

### 📚 참고문서
- [Apple Docs: animate(withDuration:delay:options:animations:completion:)](https://developer.apple.com/documentation/uikit/uiview/1622451-animate)
- [Apple Docs: animateKeyframes(withDuration:delay:options:animations:completion:)](https://developer.apple.com/documentation/uikit/uiview/1622552-animatekeyframes)
- [Basic UIView Animation Tutorial: Getting Started](https://www.kodeco.com/5255-basic-uiview-animation-tutorial-getting-started)

---
