# 온아름 Onarum

내 컴퓨터 안에서 돌아가는 AI 비서입니다. 문서 요약, 보고서와 표 만들기,
회의 받아쓰기, 코딩을 인터넷에 내용을 보내지 않고 내 PC에서 처리합니다.

## 설치

- Windows 10/11 (64비트): 아래 Releases에서 OnarumSetup-<버전>.exe 를 받아 실행하세요.
  관리자 권한 없이 설치되고, 새 버전이 나오면 앱이 알려 드립니다.
- 명령 프롬프트 한 줄 설치 (Windows):

  ```bat
  curl -fsSL -o "%TEMP%\onarum-install.ps1" https://github.com/BlueskyISK/onarum/releases/latest/download/install.ps1 && powershell -NoProfile -ExecutionPolicy Bypass -File "%TEMP%\onarum-install.ps1"
  ```
- macOS (Apple Silicon), Linux (x86-64):

  ```sh
  curl -fsSL https://github.com/BlueskyISK/onarum/releases/latest/download/install.sh | sh
  ```

NVIDIA 그래픽카드에서 가장 빠르고, 다른 그래픽카드와 CPU만 있는 PC에서도 동작합니다.
처음 켜면 이 PC에 맞는 모델을 추천해 드립니다.

## 바다(BADA)를 쓰셨다면

바다는 온아름으로 이름이 바뀌었습니다. 앱 안의 업데이트로 그대로 넘어오고,
대화, 설정, 받은 모델은 그대로 남습니다.

## 사용권

개인 사용은 무료입니다. 온아름을 팔거나 빌려주는 것, 온아름으로 만든 유료 서비스와
다시 배포하는 것은 허용하지 않습니다. 온아름으로 만든 글과 그림은 판매할 수 있습니다
(사용한 모델의 사용권을 따릅니다). 자세한 내용은 앱에 들어 있는 LICENSE를 보세요.

## 문의와 의견

이 저장소의 Issues에 남겨 주세요.

---

# Onarum (온아름)

An AI assistant that runs on your own computer. It summarizes documents, writes
reports and tables, transcribes meetings and writes code on your PC, without
sending your content to the internet.

## Install

- Windows 10/11 (64-bit): download OnarumSetup-<version>.exe from Releases and run it.
  No administrator rights needed; the app tells you when a new version is out.
- One-line install from Command Prompt (Windows):

  ```bat
  curl -fsSL -o "%TEMP%\onarum-install.ps1" https://github.com/BlueskyISK/onarum/releases/latest/download/install.ps1 && powershell -NoProfile -ExecutionPolicy Bypass -File "%TEMP%\onarum-install.ps1"
  ```
- macOS (Apple Silicon), Linux (x86-64):

  ```sh
  curl -fsSL https://github.com/BlueskyISK/onarum/releases/latest/download/install.sh | sh
  ```

Fastest on NVIDIA graphics cards; it also runs on other GPUs and on CPU-only PCs.
On first start it recommends models that fit your PC.

## Coming from BADA

BADA is now Onarum. The in-app update moves you over, and your chats, settings
and downloaded models stay.

## License

Free for personal use. Selling or renting Onarum, paid services built on it and
redistribution are not allowed. You may sell text and pictures you make with it,
subject to the license of the model you used. See LICENSE in the app (the Korean
text prevails).

## Questions and feedback

Please open an issue in this repository.
