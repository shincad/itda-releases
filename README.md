# itda 원격지원

**번호 하나로 다른 PC를 도와주고, 도움을 받는 Windows 원격지원 프로그램입니다.**

[**설치 파일 받기**](https://github.com/shincad/itda-releases/releases/latest) · [itda.exe 바로 받기](https://github.com/shincad/itda-releases/releases/latest/download/itda.exe) · [**사용설명서 보기**](MANUAL.md)

![itda 메인 화면](images/main.png)

## 시작하기

1. [최신 버전](https://github.com/shincad/itda-releases/releases/latest)에서 `itda_setup_버전.exe`를 받아 설치합니다. 설치 없이 쓰려면 `itda.exe`만 받아 실행합니다.
2. **도움을 받는 분**은 화면에 보이는 **내 번호**를 도와주는 분에게 알려 줍니다.
3. **도와주는 분**은 그 번호를 넣고 **연결하기**를 누릅니다.
4. 도움을 받는 분이 접속 요청 창에서 **허용**을 누르면 연결됩니다.

<img src="images/approve.png" alt="원격 접속 요청 창" width="480">

> 지금 통화 중이거나 아는 분의 요청이 아니면 **거절**하세요.

## 상대 PC를 보면서 조작합니다

마우스와 키보드를 그대로 쓰고, 글자와 파일은 Ctrl+C, Ctrl+V로 주고받습니다. 위쪽 도구 막대에서 모니터 선택, 화면 캡처, 파일 전송, 전체 화면을 씁니다.

<img src="images/remote.png" alt="원격 화면과 도구 막대 (예시 화면)" width="900">

자세히: [원격 화면 사용하기](MANUAL.md#remote) · [복사·붙여넣기](MANUAL.md#clip)

## AI가 문제의 원인을 찾아 줍니다

접속한 상태에서 증상을 적으면 AI(Claude)가 상대 PC의 오류 기록, 서비스, 프린터, 네트워크 등을 직접 조회해 원인과 조치 방법을 알려 줍니다.

<img src="images/ai.png" alt="AI 진단 창 (예시 답변)" width="520">

- AI는 **읽기만** 합니다. 상대 PC의 설정을 바꾸지 않고, 조치는 사람이 합니다.
- 상대 PC에는 따로 설치할 것이 없습니다. 도와주는 PC의 **설정** → **AI 진단에 쓸 AI** → **고르기** → **설치**를 누르고 로그인하면 됩니다. Claude **유료 구독**이 필요합니다.
- 조회한 내용은 이름·비밀번호 등을 가린 뒤 AI 회사로 보냅니다. 모두 걸러지지는 않을 수 있으니, 기관·고객사 PC는 승인을 받고 쓰세요.
- 양쪽 모두 2.14 이상이어야 합니다.

자세히: [AI 진단](MANUAL.md#ai)

## 그 밖의 기능

| 기능 | 설명 | 설명서 |
|---|---|---|
| 항상 원격지원 받기 | 사람이 없는 PC도 재부팅 뒤나 로그인 화면에서 접속할 수 있습니다. | [보기](MANUAL.md#service) |
| 작업일지 | 도와준 시각과 화면을 남기고 엑셀로 내보냅니다. | [보기](MANUAL.md#worklog) |
| 이 PC 진단 저장 | PC의 오류 기록과 상태를 파일 하나로 모읍니다. 인터넷이 없어도 됩니다. | [보기](MANUAL.md#diag) |
| 화면 밝기·글자 크기 | 밝은 화면과 어두운 화면, 글자 크기 세 단계를 고릅니다. | [보기](MANUAL.md#settings) |
| 암호화 | 화면과 입력 내용을 두 PC 사이에서 암호화합니다(양쪽 모두 2.10 이상). | |
| 자동 업데이트 | 새 버전이 나오면 메인 화면에 **지금 업데이트**가 나타납니다. 번호와 설정은 그대로입니다. | [보기](MANUAL.md#update) |

## 필요한 환경

- Windows 10 또는 11 (Windows Server는 [항상 원격지원 받기](MANUAL.md#service)로 설치)
- .NET Framework 4.8 (최신 Windows 10·11에는 들어 있습니다. 없으면 [오프라인 설치 파일](https://go.microsoft.com/fwlink/?linkid=2088631))
- 인터넷 연결

처음 실행할 때 "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누릅니다. 코드 서명 인증서가 없어서 나오는 안내입니다.

업데이트 파일은 배포자의 서명과 파일 해시(SHA-256)가 맞을 때만 설치됩니다.

잘 안 되면 [문제 해결](MANUAL.md#faq)을 보세요.

---

이 저장소에는 배포 파일만 있고 소스는 없습니다. · DNPSYSTEM
