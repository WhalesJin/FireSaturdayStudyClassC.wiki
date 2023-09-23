# 230923 불타는 토요스터디 🔥

---

[Whales 🐳](https://github.com/WhalesJin)<br>
[Kobe 🏀](https://github.com/devKobe24)<br>
[Dasan 🏞️](https://github.com/DasanKim)<br>
▶︎ [Moon 🌙](https://github.com/hojun-jo)

---

## 주제: OAuth

## 🎯 실험 목표
- OAuth를 활용한 소셜 로그 구현 방식 이해
- Kakao Developers 공식 문서를 활용해, 소셜 로그인 기능을 구현

<br>

## 📜 실험 1: 유저가 느끼는 소셜 로그인 과정
<img width="600" alt="oauth kakao" src="https://github.com/WhalesJin/FireSaturdayStudyClassC/assets/86751964/a5a7a55b-b70c-4d3e-a57f-bb592e408b96">

<br>

## 📜 실험 2: 카카오 소셜 로그인 구현
[카카오 로그인 문서](https://developers.kakao.com/docs/latest/ko/kakaologin/ios#login-through-kakaotalk)
위 문서의 순서대로 카카오 디벨로퍼의 내 애플리케이션 설정 후 기능을 구현합니다.

- AppDelegate에서 KakaoSDK 초기화
```swift
class AppDelegate: UIResponder, UIApplicationDelegate {
    ...
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        KakaoSDK.initSDK(appKey: Bundle.kakaoAPIKey)
        
        return true
    }
    ...
```

- SceneDelegate에서 로그인 처리
> 카카오톡으로 로그인은 서비스 앱에서 카카오톡으로 이동한 후, 사용자가 [동의하고 계속하기] 버튼 또는 로그인 취소 버튼을 누르면 다시 카카오톡에서 서비스 앱으로 이동하는 과정을 거칩니다. 카카오톡에서 서비스 앱으로 돌아왔을 때 카카오 로그인 처리를 정상적으로 완료하기 위해 SceneDelegate.swift 파일에 handleOpenUrl()을 추가합니다.
```swift
class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    ...
    func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
        if let url = URLContexts.first?.url {
            if (AuthApi.isKakaoTalkLoginUrl(url)) {
                _ = AuthController.handleOpenUrl(url: url)
            }
        }
    }
    ...
}
```

- ViewController에서 로그인 기능 구현
> [사전 설정](https://developers.kakao.com/docs/latest/ko/kakaologin/ios#before-you-begin) 후, UserApi의 loginWithKakaoTalk()를 호출합니다. isKakaoTalkLoginAvailable()로 카카오톡 실행 가능 여부를 확인할 수 있습니다.
loginWithKakaoTalk() 호출 시 iOS SDK는 카카오톡을 실행해 사용자에게 앱 이용 관련 동의를 구하는 동의 화면을 출력합니다. API 호출 시 결과 처리를 클로저(Closure) 객체로 정의하여 전달해야 합니다.
```swift
    @IBAction func tappedKakaoLogin(_ sender: Any) {
        // 카카오톡 실행 가능 여부 확인
        if (UserApi.isKakaoTalkLoginAvailable()) {
            UserApi.shared.loginWithKakaoTalk {(oauthToken, error) in
                if let error = error {
                    print(error)
                }
                else {
                    print("loginWithKakaoTalk() success.")

                    //do something
                    _ = oauthToken
                    
                    self.transformKakaoProfile()
                }
            }
        }
    }
```

- ViewController에서 사용자 정보 가져오기 기능 구현
> 사용자 정보 응답은 KakaoSDKUser에 정의되어 있는 User 클래스 객체로 전달됩니다. 카카오계정 프로필 정보들은 user.kakaoAccount.profile로 접근할 수 있습니다.
```swift
    private func transformKakaoProfile() {
        UserApi.shared.me() {(user, error) in
            if let error = error {
                print(error)
            }
            else {
                print("me() success.")
                
                //do something
                let userProfile = user?.kakaoAccount?.profile
                
                self.nicknameLabel.text = userProfile?.nickname

                DispatchQueue.global().async {
                    guard let profileImageUrl = userProfile?.profileImageUrl,
                          let imageData = try? Data(contentsOf: profileImageUrl)
                    else {
                        return
                    }
                    
                    DispatchQueue.main.async {
                        self.profileImageView.image = UIImage(data: imageData)
                    }
                }
            }
        }
    }
```

### API Key 은닉을 위한 방법
[.xcconfig로 API Key 은닉](https://etialmoon.notion.site/xcconfig-API-Key-742e8f07dafc4dabb6bde4f711e09728?pvs=4)

---

### 👉 각자의 코드

|Whales 🐳|Dasan 🏞️|Moon 🌙|Kobe 🏀|
|:--:|:--:|:--:|:--:|
|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/whales)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/dasan)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/moon)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/kobe)|

### 📚 참고문서
- [wikipedia: OAuth](https://ko.wikipedia.org/wiki/OAuth)
- [Kakao developers: 카카오 로그인](https://developers.kakao.com/docs/latest/ko/kakaologin/common)

