# INKChat 한글채팅 모드

INKChat은 인크서버가 만든 Minecraft Java Edition용 한글채팅 모드입니다. INKMod에서 INKChat을 선택해 설치하거나, 사용 중인 모드팩에 맞는 JAR 하나를 직접 추가할 수 있습니다.

[Windows용 INKMod (.exe)](https://github.com/tn9945/INKMod/releases/latest/download/INKMod_Installer.exe) · [macOS용 INKMod (.zip)](https://github.com/tn9945/INKMod/releases/latest/download/INKMod_Installer_macOS.zip) · [INKChat 수동 설치용 ZIP](https://github.com/tn9945/INKChat/releases/latest/download/INKChat_Mods.zip) · [INKFont](https://github.com/tn9945/INKMod/releases/latest/download/INKFont.zip)

위 주소에서 항상 최신 정식 배포 파일을 받을 수 있습니다.

## Windows에서 설치

1. Minecraft Java Edition을 한 번 실행한 후 게임과 런처를 종료하세요.
2. Windows x64용 INKMod를 실행하고 평소 사용하는 런처, 게임 버전과 프로필을 선택하세요.
3. **INKChat 한글채팅**을 체크하고 **한 번에 설치**를 누르세요. 런처에서 설치기가 안내한 프로필을 실행하세요.

## macOS에서 설치

1. 공식 Minecraft Launcher로 설치할 버전의 Java Edition을 한 번 실행한 뒤 게임과 런처를 완전히 종료하세요. M1 MacBook Air를 포함한 Apple Silicon Mac과 Intel Mac은 같은 설치기를 사용합니다. 설치기 자체의 최소 요구 사항은 macOS 12입니다.
2. macOS용 ZIP을 더블 클릭해 압축을 풀고 **INKMod.app**을 여세요. 공식 배포본을 받았는데 개발자 확인 메시지로 열리지 않으면 다운로드 확인 안내를 참고하세요. [다운로드 파일 확인](https://github.com/tn9945/INKMod/blob/main/docs/code-signing.md)
3. **Minecraft Launcher → 게임 버전 → fabric**을 선택하세요. Forge를 사용한다면 해당 게임 버전의 Forge 클라이언트를 먼저 설치하고 **forge**를 선택하세요. [Fabric macOS 안내](https://docs.fabricmc.net/players/installing-fabric/macos) · [Minecraft Forge](https://files.minecraftforge.net/)
4. **INKChat 한글채팅과 INKFont**를 체크하고 **선택 항목 설치**를 누르세요. 공식 런처의 **설치 설정**에서 `INKMod 26.3 · fabric`처럼 표시된 프로필로 실행하세요. 프로필이 보이지 않으면 설치 설정에서 모드가 적용된 프로필 표시를 켜세요.
5. 공식 런처의 INKMod 프로필은 전용 게임 폴더를 사용합니다. 기존 월드는 원래 프로필에서 열 수 있습니다. 인크서버에는 **멀티플레이 → 서버 추가**에서 `inksv.kr`을 입력하세요.

Mac 공식 런처 기본 폴더는 `~/Library/Application Support/minecraft`입니다. Finder에서 **⌘⇧G**를 누르면 경로를 입력할 수 있습니다. Prism이나 CurseForge 사용자는 해당 런처에서 인스턴스를 한 번 실행한 뒤 게임과 런처를 닫고, INKMod에서 런처와 인스턴스 폴더를 선택하세요.

## 한글 입력

기본 대화 키는 **Enter**(Mac은 **Return**)입니다. 직접 지정한 대화 키는 그대로 사용할 수 있습니다. Windows에서는 한/영 키로, macOS에서는 입력 소스를 **한국어 · 두벌식**으로 바꿔 입력하세요. 게임에서 한글 조합이 잘 되지 않으면 **영문 입력 소스**(Mac은 **ABC**)로 전환한 뒤 채팅창에서 **F6**을 누르세요. 내장 두벌식으로 바뀌며 다시 누르면 해제됩니다. Mac 기능 키 설정에 따라 **fn + F6**을 사용하세요.

## 모드팩에 직접 추가

INKChat 수동 설치용 ZIP을 푼 뒤 자기 게임 버전 폴더에서 **Fabric 또는 Forge JAR 하나**를 골라 해당 프로필의 `mods` 폴더에 넣으세요. 인크서버 전용 글꼴 INKFont를 함께 사용하려면 `INKFont.zip`을 압축 상태로 같은 프로필의 `resourcepacks`에 넣고 게임의 **설정 → 리소스 팩**에서 활성화하세요.

## 게임 버전과 모드 로더

Minecraft Java Edition 정식 버전 기준입니다. 표의 각 게임 버전과 로더에 맞는 파일을 제공합니다.

| Minecraft | INKChat · Fabric | INKChat · Forge | 한글 초성 아이템 찾기 · INKBends | 게임용 Java |
| --- | --- | --- | --- | --- |
| 1.20.1~1.20.4 | 지원 | 지원 | — | 17 |
| 1.20.5 | 지원 | — | — | 21 |
| 1.20.6 | 지원 | 지원 | — | 21 |
| 1.21, 1.21.1 | 지원 | 지원 | — | 21 |
| 1.21.2 | 지원 | — | — | 21 |
| 1.21.3~1.21.11 | 지원 | 지원 | — | 21 |
| 26.1, 26.1.1, 26.1.2, 26.2 | 지원 | 지원 | — | 25 |
| 26.3 | 지원 | 지원 | Fabric 전용 | 25 |

INKChat은 Fabric Loader 0.16.0 이상, 26.3의 초성 찾기와 INKBends는 0.19.5 이상을 사용하세요. Forge에서는 같은 게임 버전용 Minecraft Forge가 필요합니다. NeoForge, Quilt 및 Bedrock Edition은 지원 대상에서 제외됩니다.

## 런처별 설치 방법

| 런처·클라이언트 | Windows | macOS |
| --- | --- | --- |
| 공식 Minecraft Launcher | 설치기에서 게임 버전과 Fabric 또는 Forge 선택 | Fabric은 전용 프로필 생성. Forge는 같은 버전의 Forge 클라이언트를 먼저 설치 |
| Prism Launcher | 설치기에서 Fabric·Forge 인스턴스 선택 | 설치기에서 `mmc-pack.json`이 있는 인스턴스 폴더 선택 |
| CurseForge | 설치기에서 수정 가능한 프로필 선택 | 설치기에서 수정 가능한 프로필 폴더 선택 |
| Modrinth App | 설치기에서 감지된 프로필 선택 | 해당 인스턴스 폴더를 열고 `mods`에 JAR 추가 |
| Lunar Client | 사용자 모드를 허용하는 Fabric 프로필 선택 | 해당 버전의 Lunar Fabric 모드 관리 화면에서 JAR 직접 추가 |
| Feather Client | 감지된 호환 프로필 선택 또는 사용자 모드 직접 추가 | Apple Silicon용 Feather에서 지원하는 버전에 사용자 모드 직접 추가 |

런처에서 제공하는 게임 버전과 사용자 모드 허용 여부를 먼저 확인하세요. 특히 Lunar와 Feather에서는 클라이언트가 제공하는 버전과 모드 로더가 위 표와 일치해야 합니다. [Lunar 사용자 모드](https://www.lunarclient.com/news/how-to-add-your-own-mods-to-lunar-client) · [Prism 모드 관리](https://prismlauncher.org/wiki/help-pages/loader-mods/) · [CurseForge 프로필 설정](https://support.curseforge.com/support/solutions/articles/9000197148-customizing-modpacks) · [Modrinth 폴더](https://support.modrinth.com/en/articles/8797641-modrinth-app-storage-folder-location) · [Feather 다운로드](https://feathermc.com/a/)

Windows 26.3 Fabric에서는 게임 내 한글 입력과 모드 동작을 확인했습니다. Apple Silicon과 Intel의 macOS 15에서는 같은 설치기로 44개 게임 버전·로더 조합의 파일 설치, 선택 제거와 되돌리기를 자동 검사했습니다. Mac 공식 런처의 실제 로그인, 게임 내 한글 입력과 인크서버 플레이는 실기 확인 전입니다.

[INKMod 통합 모드 간편설치기](https://github.com/tn9945/INKMod) · [개인정보 안내](docs/code-signing.md) · [인크서버 카페](https://cafe.naver.com/inkmcpc) · [인크서버 디스코드](https://discord.gg/PtSkvmb)
