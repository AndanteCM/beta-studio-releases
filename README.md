# Beta Studio

AI와 대화하면서 유튜브 쇼츠·가로 영상을 만드는 데스크톱 앱입니다. 영상은 코드로 그려지고, 사람은 아이디어를 말하고 컷을 보며 "좋아 / 고쳐줘"만 합니다.

## 받기

**[받으러 가기 → Releases](https://github.com/AndanteCM/beta-studio-releases/releases)**

| 컴퓨터 | 받을 파일 |
|---|---|
| 맥 (M1 이후, 애플 칩) | `BetaStudio-…-mac-arm64.dmg` |
| 맥 (인텔) | `BetaStudio-…-mac-x64.dmg` |
| Windows 10 · 11 (시험 중 — [2.2.2](https://github.com/AndanteCM/beta-studio-releases/releases/tag/v2.2.2)) | `BetaStudio-Setup-…-windows.exe` |
| Windows — 위 파일이 막힐 때 | `BetaStudio-…-windows-zip.zip` |

## 설치

**맥** — dmg 를 열고 Beta Studio 를 응용 프로그램 폴더로 끌어 놓습니다. Apple 공증을 받은 앱이라 그대로 열립니다. 새 버전이 나오면 앱이 알려 줍니다 (2.2.4 부터).

**Windows** — exe 를 두 번 누릅니다.
"Windows의 PC 보호" 파란 창이 뜨면: **추가 정보** → **실행**.

**Windows 에서 "스마트 앱 컨트롤이 차단했습니다"가 뜰 때** — 서명이 없는 앱이라 Windows 11 의 보호 기능이 막은 것입니다. 보호를 끄지 말고 ZIP 을 쓰세요:
`…-windows-zip.zip` 을 받아 오른쪽 클릭 → **압축 풀기** → 폴더 안의 **시작하기.bat** 을 두 번 누릅니다. 같은 제작 화면이 브라우저에 뜹니다.

## 처음 켜면

1. **준비 화면**이 뜹니다. 필요한 것(Python · Node.js · FFmpeg · 영상 엔진)을 받습니다 — 처음 한 번, 5~10분.
2. **제작 화면**이 뜨면 **AI 연결하기**를 누릅니다. Claude 또는 ChatGPT(Codex) 계정이 필요합니다.
3. 만들 영상의 종류 · 모양 · 언어를 고르고, 어떤 영상인지 적으면 시작됩니다.

만든 영상과 설정은 홈 폴더의 `BetaStudio` 에 쌓입니다.

## 알아 둘 것

- 설치 후 약 1.5GB 를 씁니다 (영상을 찍는 브라우저 포함).
- Windows 에 설치 도구(winget)가 없으면 준비 화면이 Microsoft 의 "앱 설치 관리자" 페이지를 안내합니다.
- 영상 엔진은 HyperFrames(Apache 2.0), 글꼴은 Noto Sans KR · Archivo Black · Gaegu(SIL OFL)입니다.
- 받은 파일이 맞는지는 `SHA256.txt` 의 값과 비교해 확인할 수 있습니다.
