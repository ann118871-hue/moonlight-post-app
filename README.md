# 달빛 우체국 앱

잠자리 인터랙티브 동화 앱 "달빛 우체국"의 코드입니다.

## 구성
- `www/index.html`: 1화 "어둠 괴물의 비밀" 동작 프로토타입 (HTML·CSS·JavaScript 한 파일)
  - 홈, 장면 1~5 재생(자막·읽어 주기), 장면 4 세 갈래 터치 놀이, 스티커 앨범, 부모 확인 뒤 부모님 화면, 잠자리 모드
  - 아이 화면에는 광고와 결제가 없습니다

## 기술 스택 (계획)
- 웹 코드 한 벌 → Capacitor로 iOS·안드로이드 앱 포장
- 구독 결제: RevenueCat
- 그림: 종이 오리기풍 SVG + CSS 애니메이션
- 목소리: AI 음성으로 만든 MP3 (프로토타입은 기기 음성)

## 확인하는 법
`www/index.html`을 브라우저로 열면 됩니다.

## 앱으로 실행하기 (Capacitor)
- 앱 ID: `com.moonlightpost.app` (스토어 등록 뒤에는 바꿀 수 없음), 앱 이름: 달빛 우체국
- 필요한 것: Node.js 24 이상, 안드로이드는 Android Studio, 아이폰은 Mac과 Xcode
- 순서
  1. `npm install`
  2. `www/`를 고친 뒤 `npm run sync` (앱 폴더에 반영)
  3. `npm run open:android` 또는 `npm run open:ios`로 열어 에뮬레이터나 휴대폰에서 실행
- `android/`, `ios/` 폴더는 Capacitor가 만든 앱 껍데기입니다

## 목표
- 첫 출시: 2027년 6월 11일
