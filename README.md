# Karma

싫은 감정은 상대에게 던지지 말고, 리추얼로 떼어내 태워 버리는 감정 해소 앱입니다.
한국어 · English · 日本語 · 中文을 지원하며 홈 화면에 설치해 앱처럼 쓸 수 있는 PWA입니다.

- 주소: https://jeune-kim.github.io/karma/
- 저장소: https://github.com/jeune-kim/karma

## 홈 화면에 추가하기

### 아이폰 (Safari)
1. Safari에서 https://jeune-kim.github.io/karma/ 를 엽니다.
2. 아래쪽 **공유** 버튼(□↑)을 누릅니다.
3. **홈 화면에 추가**를 고르고 **추가**를 누릅니다.

### 안드로이드 (Chrome)
1. Chrome에서 https://jeune-kim.github.io/karma/ 를 엽니다.
2. 오른쪽 위 메뉴(⋮)에서 **앱 설치** 또는 **홈 화면에 추가**를 고르고 **설치**를 누릅니다.

## 기록은 어디에 저장되나요?

모든 기록과 PIN은 **지금 쓰는 기기의 브라우저(`localStorage`)에만** 저장됩니다.
서버로 보내지 않으며, 로그인도 없습니다. 브라우저 데이터를 지우거나 기기를 바꾸면 기록은 남지 않습니다.

## 언어

- 상단 **🌐** 버튼에서 한국어 · English · 日本語 · 中文을 고를 수 있습니다.
- 처음에는 기기 언어를 보고 자동으로 고르고, 직접 고른 언어는 이 기기에 기억됩니다.
- 언어를 바꾸면 새로고침 없이 화면 전체가 바로 바뀝니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 앱 본체 (화면 · 리추얼 · 기록함 · PIN · 언어 전환) |
| `manifest.webmanifest` | 앱 이름 · 아이콘 · 테마 색상 |
| `sw.js` | 오프라인 캐시용 Service Worker |
| `fonts/NanumPenScript-Regular.woff2` | 손글씨 폰트 (한국어 · 영문) |
| `icons/` | 홈 화면 아이콘 (192 · 512 · apple-touch) |
