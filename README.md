# ShareNet

휴대폰(안드로이드)의 인터넷을 **Wi-Fi Direct**로 PC와 함께 쓰는 앱입니다. 폰이 `DIRECT-…` Wi-Fi를 만들고 프록시를 열면, PC는 그 Wi-Fi에 접속해 폰을 거쳐 인터넷을 씁니다. USB 케이블이나 USB 디버깅(adb)은 필요 없습니다.

이 저장소는 **내려받기 전용**입니다. 소스 코드는 올리지 않습니다.

## 내려받기

| 파일 | 내용 | 받기 |
|---|---|---|
| `ShareNet.apk` | 안드로이드 앱 | [최신 버전 받기](https://github.com/Hosung91/ShareNet/releases/latest/download/ShareNet.apk) |
| `ShareNetClient.zip` | Windows PC 트레이 앱 + 전체 트래픽 모드용 `tun2socks.exe`·`wintun.dll` | [최신 버전 받기](https://github.com/Hosung91/ShareNet/releases/latest/download/ShareNetClient.zip) |

예전 버전과 변경 내용은 [Releases](https://github.com/Hosung91/ShareNet/releases)에 있습니다.

## 설치

### 폰

1. `ShareNet.apk`를 받아 파일을 눌러 설치합니다. 처음 한 번은 "출처를 알 수 없는 앱" 설치를 허용해야 합니다.
2. 앱에서 [시작]을 누르면 Wi-Fi 이름(기본 `DIRECT-SN-ShareNet`)과 비밀번호가 나옵니다.
   - 이름과 비밀번호는 앱이 중지된 상태에서 **Wi-Fi 설정** 카드에서 바꿀 수 있습니다. `DIRECT-`와 그 뒤 두 글자(영문·숫자)는 안드로이드 규칙이라 고정이고, 그 뒤는 자유입니다(예: `DIRECT-ab-내방`).

> **받을 때 경고가 뜨면**: Chrome 같은 브라우저는 APK를 받을 때 "유해할 수 있는 파일" 경고를 띄울 수 있습니다. 이 페이지에서 받은 파일이면 [다운로드]를 누르면 됩니다. 설치할 때 Play 프로텍트가 "확인되지 않은 앱"이라고 하면 [세부정보] → [무시하고 설치]를 누릅니다(앱 스토어에 올리지 않은 앱이라 뜨는 안내입니다). 버튼 이름은 기기·브라우저마다 조금 다를 수 있습니다.

### PC (Windows)

1. `ShareNetClient.zip`을 풀고 `ShareNetClient.exe`를 실행합니다. UAC 창이 뜨면 [예]를 누릅니다(전체 트래픽 모드가 네트워크 경로를 바꾸기 때문에 관리자 권한이 필요합니다).
   - `ShareNetClient.exe`에는 코드 서명이 없어서, 처음 실행할 때 **"Windows의 PC 보호"** 창이 뜰 수 있습니다. [추가 정보] → [실행]을 누르면 됩니다. 브라우저가 zip 다운로드를 막으면 다운로드 목록에서 [유지]를 고릅니다.
2. 처음 한 번은 Windows Wi-Fi 목록에서 폰 앱에 보이는 `DIRECT-…` Wi-Fi에 직접 접속해 비밀번호를 저장합니다. Windows가 "인터넷 없음"으로 표시하는 것은 정상입니다. 트레이 앱은 이 Wi-Fi를 기억해서 다음부터 자동으로 접속합니다(폰에서 이름을 바꾸면 새 이름으로 한 번 다시 직접 접속).
3. 작업 표시줄 트레이 아이콘을 눌러 연결 방식을 고릅니다.
   - **전체 트래픽으로 연결**: 게임·음성 채팅·DNS까지 PC의 모든 트래픽을 폰으로 보냅니다.
   - **프록시로만 연결**: 브라우저처럼 Windows 프록시 설정을 따르는 프로그램만 폰을 거칩니다.
   - 다 쓰면 **연결 해제**를 누릅니다.

트레이 앱 없이 브라우저만 쓸 때는 Windows 설정 → 네트워크 및 인터넷 → 프록시 → "설정 스크립트 사용"에 `http://192.168.49.1:8282/proxy.pac`를 넣으면 됩니다. 폰과 연결됐는지는 브라우저에서 `http://192.168.49.1:8282/_sharenet/status`를 열어 확인합니다.

## 참고

- 0.3.2부터 정식 서명 키로 서명합니다. **0.3.1(디버그 서명)에서 올릴 때는 한 번만** 기존 앱을 지우고 새로 설치해야 합니다(서명이 달라 덮어 설치가 안 됩니다). 앱 설정이 초기화되니 Wi-Fi 이름·비밀번호를 적어 두었다가 똑같이 다시 넣으세요. 그다음 버전부터는 덮어 설치하면 됩니다.
- 통신사 요금제에 따라 테더링·데이터 공유 조건이 다를 수 있습니다. 쓰는 요금제의 이용 조건을 확인하고 쓰세요.

## 함께 배포하는 파일

`ShareNetClient.zip`에는 아래 오픈소스 파일이 그대로(수정 없이) 들어 있습니다.

| 파일 | 버전 | 라이선스 | 출처 |
|---|---|---|---|
| `tun2socks.exe` | v2.7.0 | GPL-3.0 | 소스: https://github.com/xjasonlyu/tun2socks (태그 v2.7.0) |
| `wintun.dll` | 0.14.1 (amd64) | Wintun Prebuilt Binaries License (`wintun-LICENSE.txt` 동봉) | https://www.wintun.net |
