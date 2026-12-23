# Stream Goat 한국어판 (비공식)

> **비공식 한국어 번역판입니다.** 원본 개발자(Syed Ali Hamza)의 공식 빌드가 아닙니다.
> 원본: https://github.com/sherazi5110/stream-goat

## 앱 기능

CloudStream 확장과 Stremio 애드온을 실행하는 미디어 플레이어입니다. 영화·시리즈·애니메이션·라이브TV를 볼 수 있고, M3U/Xtream 라이브TV와 편성표, TMDB 메타데이터, ExoPlayer/VLC 두 플레이어와 자막, 다운로드, 프로필, 테마, 동기화/백업을 지원합니다. 소스는 직접 추가해야 하며 기본 제공되지 않습니다.

## 한국어 번역판 안내

- UI 문자열 364개를 한국어로 번역했습니다.
- Android TV용 armeabi-v7a APK입니다.
- 설정 → 화면 → 언어에서 한국어를 선택하세요.
- 서명이 원본과 달라 기존 공식 앱을 삭제한 뒤 설치해야 합니다.
- 실기 테스트는 아직 하지 않았습니다.

## 소스 공개

원본은 GPL-3.0 라이선스입니다. 이 저장소에는 한국어 번역에 사용한 변경분 소스를 함께 공개합니다.

- `android/app/src/main/assets/i18n/ko.json` — 한국어 번역 파일 (신규)
- `android/app/src/main/java/io/github/sherazi5110/cloudstream/I18n.kt` — 언어 목록에 한국어(`ko`) 추가
- `I18n.kt.patch` — 원본 대비 변경 패치
- `LICENSE` — GPL-3.0 라이선스 원문

소스에서는 인도네시아어를 그대로 두고 한국어를 추가했습니다. 다만 현재 릴리스 APK는 공식 APK에 한국어 파일을 넣어 재서명한 빌드라, 앱 안에서는 인도네시아어 자리에 한국어가 표시됩니다.

## 다운로드

https://github.com/evegorilla/stream-goat-ko/releases/tag/v14.0.3-ko
