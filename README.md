# itda 원격지원

**번호 하나로 다른 PC를 도와주고, 도움을 받는 Windows 원격지원 프로그램입니다.**

[설치 파일 받기](https://github.com/shincad/itda-releases/releases/latest) · [itda.exe 바로 받기](https://github.com/shincad/itda-releases/releases/latest/download/itda.exe) · [사용설명서 받기](https://github.com/shincad/itda-releases/releases/latest/download/itda_manual.html)

![itda 메인 화면](images/main.png)

## 이런 것을 할 수 있습니다

| 기능 | 설명 |
|---|---|
| 간단한 연결 | 6자리 번호와 비밀번호로 접속합니다. 상대방이 PC 앞에 있으면 비밀번호 없이 **허용**만 눌러도 됩니다. |
| 원격 화면 | 화면을 보면서 마우스와 키보드로 조작합니다. 여러 모니터, 원래 크기(1:1), 전체 화면을 지원합니다. |
| 복사·붙여넣기 | 글자와 파일을 탐색기에서 하던 대로 Ctrl+C, Ctrl+V로 주고받습니다. |
| 항상 원격지원 받기 | 사람이 없는 PC도 재부팅 뒤나 로그인 화면에서 접속할 수 있습니다. |
| 작업일지 | 도와준 시각과 화면을 남기고 엑셀로 내보냅니다. |
| 암호화 | 화면과 입력 내용을 두 PC 사이에서 암호화합니다(양쪽 모두 2.10 이상). |

## 시작하기

1. [최신 버전](https://github.com/shincad/itda-releases/releases/latest)에서 `itda_setup_버전.exe`를 받아 설치합니다. 설치 없이 쓰려면 `itda.exe`만 받아 실행합니다.
2. **도움을 받는 분**은 화면에 보이는 **내 번호**를 도와주는 분에게 알려 줍니다.
3. **도와주는 분**은 그 번호를 넣고 **연결하기**를 누릅니다.
4. 도움을 받는 분이 접속 요청 창에서 **허용**을 누르면 연결됩니다.

<img src="images/approve.png" alt="원격 접속 요청 창" width="480">

> 지금 통화 중이거나 아는 분의 요청이 아니면 **거절**하세요.

## 필요한 환경

- Windows 10 또는 11
- .NET Framework 4.8 (최신 Windows 10·11에는 들어 있습니다. 없으면 [오프라인 설치 파일](https://go.microsoft.com/fwlink/?linkid=2088631))
- 인터넷 연결

처음 실행할 때 "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누릅니다. 코드 서명 인증서가 없어서 나오는 안내입니다.

## 업데이트

새 버전이 나오면 itda 메인 화면에 **지금 업데이트**가 나타납니다. 번호와 설정은 그대로 유지됩니다. "항상 원격지원 받기"를 켠 PC는 자동으로 업데이트됩니다.

업데이트 파일은 배포자의 서명과 파일 해시(SHA-256)가 맞을 때만 설치됩니다.

---

이 저장소에는 배포 파일만 있고 소스는 없습니다. · DNPSYSTEM
