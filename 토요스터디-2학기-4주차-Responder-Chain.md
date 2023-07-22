# 230722 불타는 토요스터디 🔥

---
 
- [Whales 🐳](https://github.com/WhalesJin)</br>
- [Dasan 🏞️](https://github.com/DasanKim)</br>
- [Moon 🌙](https://github.com/hojun-jo)</br>
- [Kobe 🏀](https://github.com/devKobe24)</br>

---

## ✏️ 주제: Responder Chain

### 📜 실험 1: UIKit이 가장 끝 View를 찾아내는 방법

```swift
class MainView: UIView {
	override func hitTest(_ point: CGPoint, with event: UIEvent?) -> UIView? {
		if !isUserInteractionEnabled || isHidden || alpha <= 0.01 {
			return nil
	 
		}
		
		if self.point(inside: point, with: event) {
			print("MAIN VIEW")
			for subview in subviews.reversed() {
				let convertedPoint = subview.convert(point, from: self)
				if let hitTestView = subview.hitTest(convertedPoint, with: event) {
					
					return hitTestView
				}
			}
			return self
		}
		return nil
	}
}

class BlueView: UIView {
	override func hitTest(_ point: CGPoint, with event: UIEvent?) -> UIView? {
		if !isUserInteractionEnabled || isHidden || alpha <= 0.01 {
			return nil
	 
		}
	 
		if self.point(inside: point, with: event) {
			print("BLUE VIEW")
			for subview in subviews.reversed() {
				let convertedPoint = subview.convert(point, from: self)
				if let hitTestView = subview.hitTest(convertedPoint, with: event) {
					
					return hitTestView
				}
			}
			return self
		}
		return nil
	}
}

class PurpleView: UIView {
	override func hitTest(_ point: CGPoint, with event: UIEvent?) -> UIView? {
		if !isUserInteractionEnabled || isHidden || alpha <= 0.01 {
			return nil
	 
		}
	 
		if self.point(inside: point, with: event) {
			print("PURPLE VIEW")
			for subview in subviews.reversed() {
				let convertedPoint = subview.convert(point, from: self)
				if let hitTestView = subview.hitTest(convertedPoint, with: event) {
					
					return hitTestView
				}
			}
			return self
		}
		return nil
	}
}
```

---
### 📜 실험 2: ResponderChain 활용해보기</br>

#### 방법 1</br>

```swift
class ViewController: UIViewController {
	@IBOutlet weak var greenView: GreenView!
	@IBOutlet weak var orangeView: OrangeView!
	@IBOutlet weak var purpleView: PurpleView!
	@IBOutlet weak var blueView: BlueView!
	@IBOutlet var mainView: UIView!
	
	
	override func viewDidLoad() {
		super.viewDidLoad()
		self.greenView.backgroundColor = .green
		
		let tap = UITapGestureRecognizer(target: self, action: #selector(tapGestureRecognized(_:)))
		
		self.greenView.addGestureRecognizer(tap)
	}
	
	@objc private func tapGestureRecognized(_ gesture: UITapGestureRecognizer) {
		if greenView.backgroundColor == .green {
			greenView.backgroundColor = .black
		} else if greenView.backgroundColor == .black {
			greenView.backgroundColor = .green
		}
	}
}
```

#### 방법 2</br>

```swift
class OrangeView: UIView {
	override func hitTest(_ point: CGPoint, with event: UIEvent?) -> UIView? {
		return nil
	}
}

class GreenView: UIView {
	var isBackgroundChanged = false
	
	override func hitTest(_ point: CGPoint, with event: UIEvent?) -> UIView? {
		if !isUserInteractionEnabled || isHidden || alpha <= 0.01 {
			return nil
	 
		}
	 
		if self.point(inside: point, with: event) {
			print("GREEN VIEW")
			for subview in subviews.reversed() {
				let convertedPoint = subview.convert(point, from: self)
				if let hitTestView = subview.hitTest(convertedPoint, with: event) {
					return hitTestView
				}
			}
			(isBackgroundChanged == false) ? changeBackground() : (isBackgroundChanged.toggle())
			return self
		}
		return nil
	}
	func changeBackground() {
		if self.backgroundColor == .green {
			self.backgroundColor = .black
		} else if self.backgroundColor == .black {
			self.backgroundColor = .green
		}
		isBackgroundChanged = true
	}
}

class ViewController: UIViewController {
	@IBOutlet weak var greenView: GreenView!
	@IBOutlet weak var orangeView: OrangeView!
	@IBOutlet weak var purpleView: PurpleView!
	@IBOutlet weak var blueView: BlueView!
	@IBOutlet var mainView: UIView!
	
	
	override func viewDidLoad() {
		super.viewDidLoad()
		self.greenView.backgroundColor = .green
		
		let tap = UITapGestureRecognizer(target: self, action: #selector(tapGestureRecognized(_:)))
		
//		self.greenView.addGestureRecognizer(tap)
	}
	
	@objc private func tapGestureRecognized(_ gesture: UITapGestureRecognizer) {
		if greenView.backgroundColor == .green {
			greenView.backgroundColor = .black
		} else if greenView.backgroundColor == .black {
			greenView.backgroundColor = .green
		}
	}
}
```
---

### 📚 참고문서
- [Using responders and the responder chain to handle events](https://developer.apple.com/documentation/uikit/touches_presses_and_gestures/using_responders_and_the_responder_chain_to_handle_events)
- [hitTest(_:with:)](https://developer.apple.com/documentation/uikit/uiview/1622469-hittest)
- [zeddiOS-hitTest](https://zeddios.tistory.com/536)