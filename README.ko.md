<p align="center">
  <a href="README.md">English</a> · <strong>한국어</strong>
</p>

# 온아름 (Onarum)

**내 PC에서 실제로 일을 해 주는 로컬 AI 도우미.** 대화, 문서 요약, Word·Excel·PowerPoint 파일 만들기,
회의 받아쓰기, 코딩까지, 내 파일은 컴퓨터 밖으로 나가지 않습니다. 온아름은 자체 추론 엔진으로 공개
모델을 돌리며, 평범한 그래픽카드에서도 큰 모델이 빠르게 돌도록 만들었습니다.

<p align="center">
  <a href="https://github.com/BlueskyISK/onarum/releases/latest">내려받기</a> ·
  <a href="#설치">설치</a> ·
  <a href="#온아름의-장점">장점</a> ·
  <a href="https://github.com/BlueskyISK/onarum/issues">문제 알리기</a>
</p>

## 설치

| 운영체제 | 방법 | 상태 |
|---|---|---|
| **Windows** 10/11 (64비트) | [Releases](https://github.com/BlueskyISK/onarum/releases/latest)의 설치 파일(`OnarumSetup-<버전>.exe`) 또는 아래 한 줄 명령 | 기본 지원: 데스크톱 앱, 트레이 아이콘, 앱 안에서 업데이트 |
| **macOS** (Apple Silicon, 13.3 이상) | 아래 한 줄 명령 | 베타: 명령줄 + 브라우저 화면, 앱 창은 아직 없음 |
| **Linux** (x86-64) | 아래 한 줄 명령 | 베타: 명령줄 + 브라우저 화면, 앱 창은 아직 없음 |

### Windows

[Releases](https://github.com/BlueskyISK/onarum/releases/latest)에서 `OnarumSetup-<버전>.exe`를 받아 실행하세요.
관리자 권한은 필요 없고, 새 버전이 나오면 앱이 알려 줍니다.

명령 프롬프트에서 설치하려면:

```bat
curl -fsSL -o "%TEMP%\onarum-install.ps1" https://github.com/BlueskyISK/onarum/releases/latest/download/install.ps1 && powershell -NoProfile -ExecutionPolicy Bypass -File "%TEMP%\onarum-install.ps1"
```

서명하지 않은 베타라서 직접 설치할 때 "Windows의 PC 보호" 창이 나올 수 있습니다(**추가 정보 → 실행**).
앱 안의 업데이트에서는 나오지 않습니다.

### macOS · Linux

```sh
curl -fsSL https://github.com/BlueskyISK/onarum/releases/latest/download/install.sh | sh
```

설치 뒤 `onarum open`으로 브라우저에서 대화 화면을 엽니다. 지우려면 `... | sh -s -- --uninstall`.

### 처음 쓸 때

```sh
onarum check              # 이 PC가 돌릴 수 있는 모델을 재서 알려 줌
onarum list --all         # 받을 수 있는 모델
onarum run <모델>         # 모델을 받아 대화
onarum open               # 앱 열기
```

## 온아름의 장점

- **평범한 그래픽카드에서 큰 모델을.** 온아름 엔진은 그래픽 메모리, RAM, SSD를 하나로 관리하며 모델의
  각 부분을 *내 PC*에서 가장 빠른 곳에 둡니다. 6GB GTX 1660 Ti 노트북에서 30B MoE 모델(파일 18.6GB)이
  초당 28.5토큰을 씁니다. 같은 파일로 ollama는 14.4토큰입니다. [1]
- **긴 문서 대화가 바로 이어집니다.** 27,000토큰 문서로 나눈 대화를 상태째 저장해서, 다시 켠 뒤에도
  문서를 몇 분씩 다시 읽지 않고 약 2초 만에 다음 답을 시작합니다. [1]
- **대화만이 아니라 일을 하는 에이전트.** 목표를 주면 단계를 세우고, 내 파일과 웹을 읽고, 출처가 달린
  Word·Excel·PowerPoint 파일로 저장합니다. 덮어쓰기, 삭제, 보내기, 설치는 언제나 먼저 묻고, 보고서
  끝에는 실제로 읽고 만든 파일의 기록이 붙습니다.
- **내 PC에 맞는 모델을 골라 줍니다.** 하드웨어를 재서 대화, 문서, 코딩, 가벼운 일마다 모델을 이유와
  함께 추천하고, 오래된 모델은 미리 알려 줍니다.
- **한국어 문서도.** PDF, Word, Excel, PowerPoint에 더해 HWP·HWPX를 읽고, 한국어를 잘하는 모델을
  따로 보여 줍니다.
- **글자 너머까지.** 받아쓰기, 읽어 주기, 그림 만들기도 PC 안에서 돌아갑니다(영상 만들기는 미리 보기).
- **기본은 개인 정보 보호.** 대화와 파일은 내 컴퓨터에 남습니다. 웹 검색은 켜기 전까지 꺼져 있고, 켜도
  검색어와 읽을 페이지 주소만 내 검색 키로 나갑니다.
- **다른 도구와 함께.** `http://127.0.0.1:11500`에서 ollama 방식 API(`/api/*`)와 OpenAI 방식
  API(`/v1/*`)를 씁니다.

[1] 2026년 12월, i7-9750H·RAM 24GB·GTX 1660 Ti Max-Q 6GB 노트북에서 같은 모델 파일로 ollama 0.40.21과
비교한 값(그때의 엔진). 이 노트북에서 비교한 전체 항목은 온아름이 빠름 130, 비슷함 54, 느림 4였습니다.
모델이 그래픽 메모리에 다 들어가는 경우(예: RTX 4090)는 ollama와 비슷한 속도이며, 지금 개선하고
있습니다.

## 필요 사양

- Windows 10 또는 11, 64비트. NVIDIA 그래픽카드에서 가장 빠르고, 다른 그래픽카드(Vulkan)와 CPU만 있는
  PC에서도 돌아갑니다.
- RAM 8GB 이상(16GB 이상 권장), 모델을 둘 디스크 공간(모델마다 2~20GB).
- macOS: Apple Silicon(M1 이상). Linux: x86-64, 그래픽카드를 쓰려면 Vulkan 드라이버.

## 바다(BADA)를 쓰던 분께

바다가 온아름으로 이름을 바꿨습니다. 앱에서 업데이트를 받으면 대화, 설정, 받은 모델, 문서\BADA 폴더의
파일이 그대로 남습니다. `bada` 명령도 `onarum`과 함께 계속 됩니다.

## 사용권

개인 사용은 무료입니다. 온아름을 팔거나 빌려주는 것, 이를 바탕으로 한 유료 서비스, 재배포는 할 수
없습니다. 온아름으로 만든 결과물(글, 그림 등)은 쓴 모델의 라이선스 안에서 팔 수 있습니다. 전체 사용권은
앱과 함께 들어 있습니다(`LICENSE.txt`, 한국어가 우선). 모델 파일은 들어 있지 않으며, 모델마다 자기
라이선스가 있고 받기 전에 보여 드립니다.

## 의견 보내기

[Issues](https://github.com/BlueskyISK/onarum/issues)에 남겨 주세요. 이 저장소에는 설치 파일만 올리며 소스
코드는 공개하지 않습니다.
