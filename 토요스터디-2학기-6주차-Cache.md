###### tags: `study`

# 230805 불타는 토요스터디 🔥

---
 
[Whales 🐳](https://github.com/WhalesJin)
[Dasan 🏞️](https://github.com/DasanKim)
[Moon 🌙](https://github.com/hojun-jo)
[Kobe 🏀](https://github.com/devKobe24)

---

## 주제: Cache

## 🎯 실험 목표
- NSCache와 URLCache를 사용하여 이미지 불러오기

## 🔎 NSCache

NSCache 객체를 사용하여 생성 비용이 많이 드는 임시 데이터가 있는 객체를 임시로 저장한다.

- 해당 값을 다시 계산할 필요가 없기 때문에 성능상 이점.
- 객체가 응용 프로그램에 중요하지 않으며 메모리가 부족한 경우 삭제할 수 있음.
- 삭제된 경우 해당 값은 필요할 때 다시 계산해야 함.


```swift
func fetchImage(imageNum: Int, imageView: UIImageView) {
    // 캐시가 있을 경우 캐시에서 이미지를 받아옴
    if let image = imageCache.object(forKey: NSString(string: "\(imageNum)")) {
        imageView.image = image
        print("캐시된 데이터가 있습니다.")
    } else {
        // 캐시가 없을 경우 네트워크 통신을 통해 이미지를 받아온 후 캐시에 저장
        let url = URL(string: Image.init(rawValue: imageNum)!.urlString)!
        
        let task = URLSession.shared.dataTask(with: url) { data, response, error in
            if let error = error {
                print("error 오류!", error.localizedDescription)
                return
            }
            
            guard let httpResponse = response as? HTTPURLResponse,
                  (200...299).contains(httpResponse.statusCode) else {
                print("httpResponse 오류!")
                return
            }

            guard let data = data, let image = UIImage(data: data) else {
                print("이미지 변환 실패!")
                return
            }

            // 캐시에 이미지 저장
            self.imageCache.setObject(image, forKey: NSString(string: "\(imageNum)"))
                
            DispatchQueue.main.async {
                imageView.image = image
                print("새로운 이미지를 받아왔습니다.")
            }
        }

        task.resume()
    }
}
```


## 🔎 URLCache

[NSURLRequest](https://developer.apple.com/documentation/foundation/nsurlrequest) 개체를 [CachedURLResponse](https://developer.apple.com/documentation/foundation/cachedurlresponse) 개체에 매핑하여 URL 로드 요청에 대한 응답 캐싱을 구현한다.

- 인 메모리, 온 디스크 캐시 제공 및 크기 조작 가능.
- 캐시 데이터가 지속적으로 저장되는 경로 제어 가능.
- iOS에서는 시스템의 디스크 공간이 부족할 때 온디스크 캐시가 제거될 수 있지만 앱이 실행되고 있지 않을 때만 가능.


```swift
func fetchImage(imageNum: Int, imageView: UIImageView) {
    // 캐시가 있을 경우 캐시에서 이미지를 받아옴
    if let request = (imageNum == 0 ? firstRequest : secondRequest),
       let cachedResponse = config.urlCache?.cachedResponse(for: request) {
        let image = UIImage(data: cachedResponse.data)

        imageView.image = image
        print("캐시된 데이터가 있습니다.")
    } else {
        // 캐시가 없을 경우 네트워크 통신을 통해 이미지를 받아온 후 캐시에 저장
        let url = URL(string: Image.init(rawValue: imageNum)!.urlString)!
        let request = URLRequest(url: url)
        
        if imageNum == 0 {
            firstRequest = request
        } else if imageNum == 1 {
            secondRequest = request
        }
        
        let task = session.dataTask(with: url) { data, response, error in
            if let error = error {
                print("error 오류!", error.localizedDescription)
                return
            }
            
            guard let response,
                  let httpResponse = response as? HTTPURLResponse,
                  (200...299).contains(httpResponse.statusCode) else {
                print("httpResponse 오류!")
                return
            }
            
            guard let data = data, let image = UIImage(data: data) else {
                print("이미지 변환 실패!")
                return
            }
            
            // URLCache는 자동으로 되지만 명시적으로 구현 가능
            self.config.urlCache?.storeCachedResponse(CachedURLResponse(response: response, data: data), for: request)
            
            DispatchQueue.main.async {
                imageView.image = image
                print("새로운 이미지를 받아왔습니다.")
            }
        }
        
        task.resume()
    }
}
```


## 🔎 NSCache vs URLCache



[NSCache](https://www.notion.so/NSCache-2f6409d7d88d4977bc07546c3ac6497b?pvs=21) | [URLCache](https://www.notion.so/URLCache-0ad2f70a4132475fb9277e69cc2a7262?pvs=21)
-- | --
in-memory | in-memory, on-disk
자동 제거 정책 | URL 로드 요청에 대한 응답 캐싱
다른 스레드에서 캐시 항목 추가/제거/쿼리 가능 | 메모리, 디스크 캐시의 크기 제어 가능
캐시에 저장된 키 객체 복사 안 함 | Thread Safe


URLCache의 인 메모리에만 저장하는 정책을 사용할 경우 캐시 기본 용량이 작기 때문에 4K 이미지 등 용량이 크면 저장 불가.



### 📚 참고문서
- [Apple docs: NSCache](https://developer.apple.com/documentation/foundation/nscache)
- [Apple docs: URLCache](https://developer.apple.com/documentation/foundation/urlcache)
- [Apple docs: Accessing Cached Data](https://developer.apple.com/documentation/foundation/url_loading_system/accessing_cached_data)
- [Blog: NSCache vs URLCache](https://green1229.tistory.com/268)

---

### 각자의 코드

|Whales 🐳|Dasan 🏞️|Moon 🌙|Kobe 🏀|
|:--:|:--:|:--:|:--:|
|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/whales)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/dasan)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/moon)|[코드 보러가기](https://github.com/WhalesJin/FireSaturdayStudyClassC/tree/kobe)|