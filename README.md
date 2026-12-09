# 출동 보고서 (안드로이드 앱)

현장 출동 보고서를 휴대폰에서 바로 작성하고, 약도와 서명까지 넣어 이미지로 저장하는 안드로이드 앱입니다.
미니앱 "출동 보고서"를 그대로 담아 설치형 앱(APK)으로 빌드했습니다.

## 다운로드

**[출동보고서 APK 내려받기 (최신 버전)](https://github.com/phj2722-jpg/dispatch-report/releases/latest/download/dispatch-report-v1.0.apk)**

- 파일 이름: `dispatch-report-v1.0.apk` (설치하면 앱 이름은 **출동 보고서**)
- 버전 1.0 · 안드로이드 7.0(API 24) 이상
- 파일 크기 약 125 KB (128,233 바이트)
- 지난 버전 보기: [Releases](https://github.com/phj2722-jpg/dispatch-report/releases)

## 설치 방법

1. 위 링크를 휴대폰에서 엽니다. (PC에서 받았다면 휴대폰으로 파일을 옮깁니다.)
2. 내려받은 `dispatch-report-v1.0.apk`를 실행합니다.
3. "출처를 알 수 없는 앱" 설치 허용을 묻는 화면이 나오면, 설정에서 **Chrome(또는 파일 앱)** 의 허용을 켜고 다시 실행합니다.
4. 설치 후 홈 화면의 **출동 보고서** 아이콘으로 실행합니다.

> 이전 버전이 설치되어 있다면 앱을 지우지 말고 그대로 덮어 설치하세요. 앱에 저장해 둔 입력값이 유지됩니다.
> (같은 서명 키로 빌드되어 있습니다.)

## 주요 기능

- 출동 보고서 작성: 접수 정보, 출동 내용, 서명 입력
- 약도에 갤러리 사진 넣기
- 작성 결과를 이미지로 저장 — 갤러리의 `Pictures/출동보고서` 폴더에 저장됩니다
- 입력값은 앱 안에 저장되어 앱을 다시 열어도 남아 있습니다

## 만든 방식

- 패키지 `com.phj.dispatchreport` · minSdk 24 / targetSdk 34 / compileSdk 34
- 화면은 WebView 하나로 전체 화면 표시, 내용은 `app/src/main/assets/index.html`
- 라이브러리 의존성 없음(AndroidX 미사용) → 가볍고 빠릅니다
- 이미지 저장은 WebView 네이티브 브리지(`AndroidBridge.saveImage`)로 갤러리에 직접 저장하며,
  큰 이미지는 나눠서 보내 저장 실패를 막습니다.
