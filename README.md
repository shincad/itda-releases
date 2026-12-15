# itda 원격지원 — 배포

이 저장소는 **itda 원격지원** 프로그램의 배포 파일만 둡니다 (소스 없음).

## 받기

[최신 버전 받기 (Releases)](https://github.com/shincad/itda-releases/releases/latest) 에서 `itda_YYYYMMDD.zip` 을 받아 원하는 폴더에 풀고 `itda.exe` 를 실행하세요.
사용법은 같은 페이지의 `itda_manual.html` 을 여세요.

## 자동 업데이트

설치된 itda 는 이 저장소의 최신 Release 에 있는 `manifest.json` 을 확인합니다.
manifest 는 배포자의 개인키로 서명돼 있고, 프로그램은 서명과 파일 SHA-256 이 맞을 때만 설치합니다.

- 항상 원격지원 받기(서비스): 자동으로 업데이트하고 다시 시작합니다.
- itda 창: 메인 화면에 "지금 업데이트" 알림이 뜹니다.
- 끄기: `itda.config.json` 에 `"AutoUpdate": false`
