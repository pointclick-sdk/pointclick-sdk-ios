# PointClick iOS SDK

PointClick 서비스를 앱에 통합하는 iOS SDK 입니다.
바이너리(XCFramework)로 배포되며, Swift 및 Objective-C 프로젝트 모두에서 사용할 수 있습니다.

## Requirements

- iOS 15.0+
- Swift 5.9+
- Xcode 16.0+

## Installation

Swift Package Manager 로 설치한다. 이 SDK 는 **광고 SDK 를 번들하지 않는다.**
리워드 비디오 미디에이션에 필요한 AdWhale / AdMob 어댑터는 **매체 앱이 직접 SPM 으로 추가**한다.

기기 정보 / WebView 라이브러리(FSNDeviceInfo, FSNWebView)는 SDK 바이너리에 정적으로 포함되어
있어 매체가 별도로 추가하지 않는다.

**1. PointClick SDK**

```swift
dependencies: [
    .package(url: "https://github.com/pointclick-sdk/pointclick-sdk-ios.git", from: "1.0.11")
]
```

**2. 매체가 직접 추가하는 광고 SDK / 어댑터**

- AdWhale SDK — `https://github.com/adwhale-sdk/adwhale-sdk-ios`
  - products: `AdWhaleSDK`(필수), `AdWhaleAdMobAdapter`(필수), `AdWhaleCaulyAdapter`(Cauly 사용 시)
- AdMob 미디에이션 네트워크 어댑터 8종 (각각 별도 패키지):
  - `googleads-mobile-ios-mediation-applovin` → `AppLovinAdapterTarget`
  - `googleads-mobile-ios-mediation-dtexchange` → `DTExchangeAdapterTarget`
  - `googleads-mobile-ios-mediation-inmobi` → `InMobiAdapterTarget`
  - `googleads-mobile-ios-mediation-liftoffmonetize` → `LiftoffMonetizeAdapterTarget`
  - `googleads-mobile-ios-mediation-mintegral` → `MintegralAdapterTarget`
  - `googleads-mobile-ios-mediation-moloco` → `MolocoAdapterTarget`
  - `googleads-mobile-ios-mediation-pangle` → `PangleAdapterTarget`
  - `googleads-mobile-ios-mediation-unity` → `UnityAdapterTarget`
- AdFit SDK (선택) — `https://github.com/adfit/adfit-spm.git` → product `AdFitSDK`. 오퍼월/미디어 WebView 내 AdFit 배너를 네이티브 렌더링할 때만 추가. SDK 가 런타임 호출로만 쓰므로 없으면 해당 렌더링만 건너뛰고 빌드/동작 영향 없음.

**3. 앱 타깃 Other Linker Flags 에 `-ObjC` 추가 필수** - 누락 시 AdMob 어댑터 미등록으로 리워드 비디오 미동작.

**4. `Info.plist` 에 `GADApplicationIdentifier` 추가 필수** - 누락 시 앱 실행 직후 크래시된다.
(`PUBLISHER_UID` 등 게시자 식별자는 오퍼월 로드 시 웹 런타임에서 주입되므로 앱 설정 불필요.)

## API Overview

| 클래스 | 역할 |
|--------|------|
| `PointClick` | 싱글톤. SDK 초기화 (`initialize`), 사용자 설정 (`setUser`), Shortcut 브릿지 등록 (`registerWebView` / `unregisterWebView`) |
| `PointClickView` | SwiftUI View (`UIViewControllerRepresentable`) |
| `PointClickUI` | UIKit UI 진입점 (`show`, `createViewController`) |
| `PointClickUserGender` | 성별 enum (`.male`, `.female`) |
| `PointClickError` | 에러 타입 (`.notInitialized`, `.networkError`, `.invalidConfig`) |

## ATT (App Tracking Transparency)

SDK 는 내부적으로 IDFA 를 수집합니다. ATT 권한 요청 완료 후 SDK 를 초기화해야 합니다.

### 필수 설정

1. `Info.plist` 에 `NSUserTrackingUsageDescription` 추가
2. `ATTrackingManager.requestTrackingAuthorization` 호출 후 SDK 초기화

**Swift:**
```swift
import AppTrackingTransparency
import PointClickSdk

ATTrackingManager.requestTrackingAuthorization { status in
    DispatchQueue.main.async {
        PointClick.shared.initialize(appId: "APP_ID", userId: "USER_ID")
    }
}
```

**Objective-C:**
```objc
@import AppTrackingTransparency;
@import PointClickSdk;

[ATTrackingManager requestTrackingAuthorizationWithCompletionHandler:^(ATTrackingManagerAuthorizationStatus status) {
    dispatch_async(dispatch_get_main_queue(), ^{
        [[PCPointClick shared] initializeWithAppId:@"APP_ID" userId:@"USER_ID"];
    });
}];
```

> ATT 권한이 거부되면 오퍼월 광고가 표시되지 않습니다. 리워드 광고 제공을 위해 광고 추적 허용이 필요합니다.

## Usage

### 1. 초기화

`PointClick.shared.initialize()` 를 앱 시작 시 호출합니다. 다른 SDK 기능을 사용하기 전에 반드시 호출해야 합니다.

`initialize` 는 내부적으로 디바이스 정보(IDFA, IP 등)를 비동기로 수집하며,
수집이 끝나면 결과를 `completion` 에 전달합니다. 성공 시 `.success`, 실패 시 `.failure(error)` 로
메인 스레드에서 호출됩니다. (디바이스 정보 수집에 실패하면 오퍼월 광고를 제공할 수 없어 초기화 실패로 처리됩니다.)

> **주의**: `initialize` 는 비동기 동작입니다. `completion` 이 호출되기 전에
> `show` 로 오퍼월을 열면 디바이스 정보(IDFA 등)가 수집되지 않은 상태이므로
> 400 Bad Request 에러 및 광고 노출 차단이 발생할 수 있습니다.
> 오퍼월 표시는 반드시 `completion` 의 `.success` 분기 안에서(또는 그 이후에) 진행해야 합니다.
> (`setUser` 와 Shortcut 브릿지 등록 `registerWebView` 는 `initialize` 를 호출한 뒤라면 `completion` 을 기다리지 않고 호출할 수 있습니다.)

> **1.0.3 에서 변경된 내용**: `completion` 이 결과(`Result`)를 전달하도록 변경되었습니다.
> 인자 없이 `initialize(...) { ... }` 로 호출하던 코드는 `initialize(...) { result in switch result { ... } }` 형태로 수정해야 합니다.
> (Objective-C 는 `completion:^{ ... }` → `completion:^(NSError * _Nullable error) { ... }`)

**Swift:**
```swift
import PointClickSdk

// Case 1: 로그인 필수 앱 - userId 를 함께 전달
PointClick.shared.initialize(appId: "APP_ID", userId: "USER_ID") { result in
    switch result {
    case .success:
        // 초기화 완료 - 이제 show 등 사용 가능
        break
    case .failure(let error):
        // 초기화 실패 - IDFA 등 수집 실패로 오퍼월 표시 불가
        print("PointClick init failed: \(error)")
    }
}

// Case 2: 비로그인 앱 - userId 없이 초기화, 로그인 후 setUser 호출
PointClick.shared.initialize(appId: "APP_ID") { result in
    switch result {
    case .success:
        // 초기화 완료 - userId 가 설정되지 않았으므로 광고 표시 불가
        // 로그인 완료 후 setUser() 호출 필요
        break
    case .failure(let error):
        // 초기화 실패 - IDFA 등 수집 실패로 오퍼월 표시 불가
        print("PointClick init failed: \(error)")
    }
}

// 선택 파라미터 포함
PointClick.shared.initialize(
    appId: "APP_ID",
    userId: "USER_ID",
    gender: .male,
    birthYear: 1990
) { result in
    switch result {
    case .success:
        // 초기화 완료 - 이제 SDK 사용 가능
        break
    case .failure(let error):
        // 초기화 실패 - IDFA 등 수집 실패로 오퍼월 표시 불가
        print("PointClick init failed: \(error)")
    }
}
```

**Objective-C:**
```objc
@import PointClickSdk;

// Case 1: 로그인 필수 앱
[[PCPointClick shared] initializeWithAppId:@"APP_ID"
                                    userId:@"USER_ID"
                                completion:^(NSError * _Nullable error) {
    if (error == nil) {
        // 초기화 완료
    } else {
        // 초기화 실패 - 오퍼월 표시 불가
    }
}];

// Case 2: 비로그인 앱
[[PCPointClick shared] initializeWithAppId:@"APP_ID"
                                completion:^(NSError * _Nullable error) {
    if (error == nil) {
        // 초기화 완료 - 로그인 후 setUser 호출 필요
    } else {
        // 초기화 실패 - 오퍼월 표시 불가
    }
}];

// 선택 파라미터 포함
[[PCPointClick shared] initializeWithAppId:@"APP_ID"
                                    userId:@"USER_ID"
                                    gender:PCUserGenderMale
                                 birthYear:1990
                                completion:^(NSError * _Nullable error) {
    if (error == nil) {
        // 초기화 완료 - 이제 SDK 사용 가능
    } else {
        // 초기화 실패 - 오퍼월 표시 불가
    }
}];
```

#### 파라미터

| 구분 | 파라미터 | 타입 | 설명 |
|------|---------|------|------|
| 필수 | `appId` | `String` | 앱 고유 식별자 |
| 선택* | `userId` | `String` | 사용자 고유 식별자. `initialize` 시에는 생략 가능하나, **오퍼월과 Shortcut 사용 전에는 반드시 설정되어 있어야 합니다.** 비로그인 앱은 생략 후 로그인 시 `setUser` 로 설정 |
| 선택 | `gender` | `PointClickUserGender` | `.male` 또는 `.female` |
| 선택 | `birthYear` | `Int` | 출생 연도 (YYYY) |
| 선택 | `isTest` | `Bool` | 테스트 서버 사용 여부. `true` 면 오퍼월을 테스트 서버에서 엽니다. 생략 시 운영 서버 |
| 선택 | `completion` | `(Result<Void, Error>) -> Void` | 초기화 결과 콜백. 성공 시 .success, 실패 시 .failure(error). 항상 메인 스레드에서 호출 |

`*` `userId` 는 초기화 시 생략할 수 있으나, 오퍼월과 Shortcut 을 사용하려면 `initialize` 또는 `setUser` 로 반드시 설정되어 있어야 합니다. 미설정 시 오퍼월/Shortcut 은 에러 로그와 함께 동작하지 않습니다.

#### 테스트 서버로 연결 (isTest)

연동 테스트를 테스트 서버에서 진행해야 하는 경우 `initialize` 에 `isTest: true` 를 전달합니다. (Android SDK 의 `PointClickAd.init(placementUid, userId, isTest)` 와 같습니다.)
`isTest` 가 `true` 면 오퍼월을 테스트 서버(`test-ad.pointclick.co.kr`)에서 열고, 생략하거나 `false` 면 운영 서버에서 엽니다.

**Swift:**
```swift
PointClick.shared.initialize(appId: "YOUR_TEST_APP_ID", userId: "USER_ID", isTest: true) { result in
    switch result {
    case .success:
        // 초기화 완료 - 오퍼월이 테스트 서버에서 열립니다
        break
    case .failure(let error):
        print("PointClick init failed: \(error)")
    }
}
```

**Objective-C:**
```objc
[[PCPointClick shared] initializeWithAppId:@"YOUR_TEST_APP_ID"
                                    userId:@"USER_ID"
                                    isTest:YES
                                completion:^(NSError * _Nullable error) {
    if (error == nil) {
        // 초기화 완료 - 오퍼월이 테스트 서버에서 열립니다
    }
}];
```

> - 테스트 서버에서는 테스트 서버용으로 발급받은 `appId` 를 사용해야 합니다.
> - **출시 빌드에서는 `isTest` 를 반드시 `false` 로 두거나 생략해야 합니다.** (예: `#if DEBUG` 로 분기)
> - `isTest` 는 처음 초기화할 때 정해집니다. 이미 초기화된 뒤 `initialize` 를 다시 호출해도 바뀌지 않습니다.
> - Shortcut 광고는 매체 페이지에 넣은 Web SDK 스크립트(운영용/테스트용)에 따라 서버가 정해지며, `isTest` 의 영향을 받지 않습니다.

### 2. 사용자 설정 (setUser)

비로그인 상태에서 SDK 를 초기화한 앱은, 로그인 완료 후 `setUser` 를 호출하여 사용자를 설정합니다.

> `setUser` 는 `initialize` 를 호출한 뒤라면 언제든 호출할 수 있습니다. `completion` 콜백을 기다리지 않아도 됩니다.
> `initialize` 를 호출하기 전에 부르면 무시됩니다.
> 이미 `registerWebView` 로 브릿지가 등록된 경우, 다시 등록하거나 WebView 를 reload 할 필요가 없습니다.
> 브릿지는 호출 시점의 사용자를 읽습니다. 화면의 Shortcut 광고는 Web SDK 가 다시 스캔할 때 새 사용자로 그려지므로,
> `setUser` 를 호출한 뒤 재스캔을 일으켜 주세요 (아래 "Shortcut 브릿지 > 로그인·로그아웃·계정 전환" 참고).

**Swift:**
```swift
// 로그인 완료 시 (initialize 를 호출한 뒤라면 완료를 기다리지 않아도 됩니다)
PointClick.shared.setUser(userId: "USER_ID")

// 프로필 정보도 함께 설정
PointClick.shared.setUser(userId: "USER_ID", gender: .female, birthYear: 1995)
```

**Objective-C:**
```objc
// 로그인 완료 시 (initialize 를 호출한 뒤라면 완료를 기다리지 않아도 됩니다)
[[PCPointClick shared] setUserWithUserId:@"USER_ID"];

// 프로필 정보도 함께 설정
[[PCPointClick shared] setUserWithUserId:@"USER_ID" gender:PCUserGenderFemale birthYear:1995];
```

**로그아웃 (clearUser)**

로그아웃 시 `clearUser` 를 호출하여 사용자 정보를 초기화합니다. 이후 `userId` 가 없어 오퍼월과 Shortcut 은 차단됩니다.

```swift
// Swift
PointClick.shared.clearUser()
```

```objc
// Objective-C
[[PCPointClick shared] clearUser];
```

> 이미 `registerWebView` 로 브릿지를 등록한 매체 WebView 는 그대로 두어도 됩니다. `clearUser` 뒤에는 Shortcut 의 페이지 열기가 차단되고, Web SDK 가 다시 스캔할 때 화면의 Shortcut 광고가 지워집니다. `clearUser` 를 호출한 뒤 재스캔을 일으켜 주세요 (아래 "Shortcut 브릿지 > 로그인·로그아웃·계정 전환" 참고).

### 3. UI 표시

**SwiftUI:**
```swift
import SwiftUI
import PointClickSdk

struct ContentView: View {
    var body: some View {
        PointClickView()
    }
}
```

**UIKit (Swift):**
```swift
let pointClickUI = PointClickUI()

// 전체 화면으로 표시
pointClickUI.show(on: viewController)

// 또는 ViewController 를 생성하여 직접 임베드
if let vc = pointClickUI.createViewController() {
    addChild(vc)
    view.addSubview(vc.view)
    vc.view.frame = view.bounds
    vc.view.autoresizingMask = [.flexibleWidth, .flexibleHeight]
    vc.didMove(toParent: self)
}
```

**Objective-C:**
```objc
PCPointClickUI *ui = [[PCPointClickUI alloc] init];
[ui showOn:viewController];
```

### 4. Shortcut 브릿지 (매체 WebView 연동)

앱이 소유한 WKWebView 에서 PointClick Web SDK(`pointclick-web-sdk.js`)의 Shortcut 광고를 표시할 수 있습니다.

> `registerWebView` 는 `initialize` 를 호출한 뒤라면 언제든 부를 수 있습니다.
> - `completion` 콜백을 기다리지 않아도 됩니다. 초기화 중에 온 Web SDK 의 요청에는 초기화가 끝난 뒤 응답합니다.
> - `userId` 가 없어도 등록됩니다. 로그인 전에 만든 WebView 에도 **한 번만** 등록하면 되고, 로그인 후에는 `setUser` 만 호출합니다.
> - `initialize` 를 호출하기 **전에** 부르면 등록되지 않습니다. `initialize` 를 ATT 권한 요청 콜백 안에서 호출한다면, `registerWebView` 와 페이지 로드도 그 뒤에 실행되도록 해 주세요.
> - 매체가 WebView 에 넣은 유저 스크립트와 메시지 핸들러는 건드리지 않습니다. 등록·해제 순서를 신경 쓰지 않아도 됩니다.
>
> 웹 페이지 쪽 연동(스크립트·광고 태그)은 [오퍼월 숏컷 WEB SDK 가이드](https://cauly.atlassian.net/wiki/spaces/PCPublic/pages/1536065538/WEB+SDK) 를 참고하세요.

**Swift (UIKit):**
```swift
import PointClickSdk
import WebKit

class MyViewController: UIViewController {
    var webView: WKWebView!

    override func viewDidLoad() {
        super.viewDidLoad()

        webView = WKWebView(frame: view.bounds)
        view.addSubview(webView)

        // 1. 브릿지 등록 (URL 로드 전에 호출)
        PointClick.shared.registerWebView(webView)

        // 2. Web SDK 가 포함된 매체 웹페이지 로드
        let url = URL(string: "https://www.example.com/mypage")!
        webView.load(URLRequest(url: url))
    }

    deinit {
        // 3. 해제 (메모리 누수 방지)
        PointClick.shared.unregisterWebView(webView)
    }
}
```

**Objective-C:**
```objc
@import PointClickSdk;
@import WebKit;

@interface MyViewController ()
@property (nonatomic, strong) WKWebView *webView;
@end

@implementation MyViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    self.webView = [[WKWebView alloc] initWithFrame:self.view.bounds];
    [self.view addSubview:self.webView];

    // 1. 브릿지 등록
    [[PCPointClick shared] registerWebView:self.webView];

    // 2. 매체 웹페이지 로드
    NSURL *url = [NSURL URLWithString:@"https://www.example.com/mypage"];
    [self.webView loadRequest:[NSURLRequest requestWithURL:url]];
}

- (void)dealloc {
    // 3. 해제
    [[PCPointClick shared] unregisterWebView:self.webView];
}

@end
```

> `registerWebView` 는 반드시 `initialize` 호출 후, URL 로드 전에 호출해야 합니다.
> `unregisterWebView` 는 ViewController 의 `deinit`(또는 `dealloc`)에서 호출합니다.

#### 로그인·로그아웃·계정 전환

브릿지는 등록할 때가 아니라 호출되는 순간의 사용자를 사용합니다. WebView 를 만들 때 한 번만 등록하고, 이후에는 `setUser` / `clearUser` 만 호출하면 됩니다. 다시 등록하거나 WebView 를 reload 하지 않습니다.

- 사용자가 없는 동안(로그인 전, `clearUser` 뒤)에는 Shortcut 광고가 노출되지 않고 페이지 열기도 차단됩니다.
- `setUser` / `clearUser` 를 호출한 **뒤에** Web SDK 가 다시 스캔하도록 해 주세요. 그때 Shortcut 광고가 새 사용자로 그려지거나 지워집니다.

```swift
// 로그인 완료 시 (계정 전환도 동일)
PointClick.shared.setUser(userId: "user123")
webView.evaluateJavaScript("window.dispatchEvent(new Event('focus'))")

// 로그아웃 시
PointClick.shared.clearUser()
webView.evaluateJavaScript("window.dispatchEvent(new Event('focus'))")
```

> 재스캔은 웹 페이지에서 직접 `window.dispatchEvent(new Event('focus'))` 를 호출해도 됩니다. 반드시 네이티브의 `setUser` / `clearUser` 가 끝난 뒤에 호출해야 합니다.
> 앱이 백그라운드에서 돌아올 때 등 Web SDK 가 스스로 재스캔하는 시점에도 반영됩니다.

## Important

- `initialize()` 가 완료되기 전(또는 호출하지 않고) UI 를 표시하려 하면, 예외를 던지지 않고 에러 로그만 출력되며 오퍼월이 표시되지 않습니다.
- `PointClick.shared.isInitialized` 로 초기화 완료 여부를 확인할 수 있습니다.
- 이 SDK 는 바이너리로만 배포됩니다. 소스 코드는 제공되지 않습니다.
