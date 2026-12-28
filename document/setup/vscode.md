# VS Code 설치 매뉴얼 (초안)

- 대상: 교육생, 강사
- 기준 운영체제: Windows 10 22H2 / Windows 11 (x86-64). Mac은 10절, Ubuntu Linux는 11절에서 설명합니다.
- 함께 보는 문서: [Miniconda 기반 Python 가상 환경 구축 매뉴얼](miniconda-python.md), [Git과 GitHub 기본 사용 매뉴얼](git-github.md), [Docker Desktop 설치 매뉴얼](docker-desktop.md)
- 작성일: 2026-12-27 (초안)

---

## 1. 이 매뉴얼에서 하는 일

이 매뉴얼을 마치면 다음이 준비됩니다.

1. VS Code(Visual Studio Code) 설치
2. 교재에서 쓰는 확장(extension) 설치
3. 폴더 열기, 터미널, 명령 팔레트 같은 기본 사용법
4. 원격 개발(WSL, SSH, 컨테이너) 확장의 준비

VS Code는 무료 코드 편집기입니다. 이 과정에서는 Python, C++, 웹(HTML·JavaScript·React) 코드를 모두 VS Code에서 편집하고 실행합니다. ESP32 펌웨어(npu-esp32)는 VS Code가 아니라 **Arduino IDE 2**를 씁니다.

### 교재별로 필요한 확장

| 교재 | 확장 | 확장 ID |
|---|---|---|
| C++ (npu-cpp) | WSL | `ms-vscode-remote.remote-wsl` |
| | C/C++ (Microsoft) | `ms-vscode.cpptools` |
| | Dev Containers (Mac·Linux 학습자) | `ms-vscode-remote.remote-containers` |
| Python (npu-python) | Python (Microsoft) | `ms-python.python` |
| 머신러닝, 딥러닝, 데이터베이스, LLM, 모델 경량화 (npu-ml, npu-dl, npu-db, npu-llm, npu-quant) | Python, Jupyter (Microsoft) | `ms-python.python`, `ms-toolsai.jupyter` |
| 온디바이스 AI (npu-deepx) | Python, Jupyter, Remote - SSH | 위 둘과 `ms-vscode-remote.remote-ssh` |
| 엣지 웹 서비스 (npu-web) | Python (백엔드) | `ms-python.python` |

확장을 언제 설치하는지는 각 교재의 첫 장(npu-cpp 1.2, npu-python 1.2, npu-deepx 2장 등)이 안내합니다. 이 매뉴얼의 6절에서 미리 한꺼번에 설치해도 됩니다.

> Python 확장을 설치하면 **Pylance**(자동 완성)와 **Python Debugger**가 함께 설치됩니다. 따로 찾지 않아도 됩니다.

---

## 2. 설치 전에 확인할 것

| 항목 | 기준 |
|---|---|
| 운영체제 | Windows 10 22H2 이상 또는 Windows 11, 64비트(x86-64) |
| 디스크 여유 공간 | VS Code 약 500MB, 확장까지 약 1GB |
| 관리자 권한 | 필요 없음(User Installer) |
| 인터넷 | 설치와 확장 내려받기에 필요 |

### User Installer와 System Installer

Windows용 설치 파일은 두 가지입니다.

| 종류 | 설치 위치 | 관리자 권한 | 권장 |
|---|---|---|---|
| **User Installer** | `C:\Users\<이름>\AppData\Local\Programs\Microsoft VS Code` | 필요 없음 | **교육생 개인 PC** |
| System Installer | `C:\Program Files\Microsoft VS Code` | 필요 | 여러 사용자가 쓰는 교육장 PC(강사가 설치) |

공식 다운로드 페이지의 큰 **Download for Windows** 단추는 User Installer입니다.

---

## 3. Windows에 VS Code 설치하기

### 3.1 설치 파일 내려받기

1. <https://code.visualstudio.com/>을 엽니다.
2. **Download for Windows**를 누릅니다(`VSCodeUserSetup-x64-1.xxx.x.exe`).

> 비슷한 이름의 **Visual Studio**(보라색 아이콘, 용량이 큰 통합 개발 환경)와 다른 프로그램입니다. 파란색 아이콘의 **Visual Studio Code**를 받습니다.

### 3.2 설치 프로그램 실행

| 화면 | 선택 | 이유 |
|---|---|---|
| 사용권 계약 | **동의합니다** | |
| 설치 위치 | 기본값 | |
| 시작 메뉴 폴더 | 기본값 | |
| 추가 작업 선택 | 아래 표대로 | |
| 설치 완료 | **Visual Studio Code 실행** 체크 후 **마침** | |

추가 작업 선택:

| 항목 | 선택 | 이유 |
|---|---|---|
| 바탕 화면에 바로 가기 만들기 | 원하는 대로 | |
| **"Code(으)로 열기" 작업을 Windows 탐색기 파일의 상황에 맞는 메뉴에 추가** | 켬 | 파일을 마우스 오른쪽 단추로 눌러 VS Code로 엽니다 |
| **"Code(으)로 열기" 작업을 Windows 탐색기 디렉터리의 상황에 맞는 메뉴에 추가** | **켬** | 실습 폴더를 바로 VS Code로 엽니다. 자주 씁니다 |
| 지원되는 파일 형식에 대한 편집기로 Code 등록 | 켬 | |
| **PATH에 추가** | **켬**(기본값) | 터미널에서 `code .` 명령을 씁니다(npu-cpp 1.2). Miniconda의 PATH 옵션과는 별개입니다 |

> **확인 필요(초안 메모)**: 설치 화면의 문구는 VS Code 판과 Windows 언어에 따라 다릅니다(영어 Windows에서는 영어로 나옴). 배포 전에 최신 설치 파일로 다시 확인하고 캡처를 넣습니다.

### 3.3 설치 확인

**새로 연** PowerShell에서 입력합니다.

```console
code --version
```

```text
1.xxx.x
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
x64
```

세 줄이 나오면 됩니다(판 번호, 커밋, CPU 종류).

---

## 4. 첫 실행과 화면 구성

### 4.1 첫 실행

1. VS Code를 실행하면 **Welcome** 탭과 테마 고르기 화면이 나옵니다. 테마는 원하는 대로 고르고, 나머지는 닫아도 됩니다.
2. 오른쪽 아래에 **"한국어 언어 팩을 설치하시겠습니까?"(Install language pack...)** 알림이 나올 수 있습니다.

> **화면 언어는 영어로 두기를 권합니다.** 이 과정의 매뉴얼과 교재는 VS Code 메뉴와 명령 이름을 영어로 적습니다(예: **File > Open Folder**, **Python: Select Interpreter**). 한국어 언어 팩을 설치하면 메뉴가 한국어로 바뀌어 교재와 맞추기 어렵습니다. 이미 바꿨다면 명령 팔레트(5.3)에서 **Configure Display Language** → `en`으로 되돌리고 VS Code를 다시 시작합니다.

3. **Settings Sync**(설정 동기화)나 GitHub·Microsoft 계정 로그인을 권하는 화면은 건너뛰어도 됩니다. 교육장 공용 PC에서는 로그인하지 않습니다.

### 4.2 화면 구성

```text
┌──┬──────────────┬──────────────────────────────────────┐
│A │ B 사이드바     │ C 편집기 (탭으로 파일 여러 개)         │
│c │ (탐색기 등)    │                                      │
│t │              ├──────────────────────────────────────┤
│i │              │ D 패널 (TERMINAL, PROBLEMS, OUTPUT)   │
│v │              │                                      │
├──┴──────────────┴──────────────────────────────────────┤
│ E 상태 표시줄 (Python 환경, 브랜치, 원격 연결, 줄 번호)        │
└────────────────────────────────────────────────────────┘
```

| 이름 | 하는 일 | 여는 단축키 |
|---|---|---|
| A 작업 막대(Activity Bar) | 사이드바에 보일 것을 고릅니다: 탐색기, 검색, 소스 제어, 실행, 확장 | |
| B 탐색기(Explorer) | 열린 폴더의 파일 목록 | `Ctrl+Shift+E` |
| C 편집기 | 파일 내용 | |
| D 터미널 | 명령을 실행하는 곳 | ``Ctrl+` `` |
| E 상태 표시줄 | 선택한 Python 환경, Git 브랜치, 원격 연결(WSL·SSH) 표시 | |

---

## 5. 기본 사용법

### 5.1 파일이 아니라 **폴더**를 엽니다

1. 실습 폴더를 만듭니다. 경로에 **한글·공백이 없는 곳**을 권합니다(예: `C:\npu\python-lab`).
2. **File > Open Folder...**(`Ctrl+K` 다음 `Ctrl+O`)로 그 폴더를 엽니다. 또는 파일 탐색기에서 폴더를 마우스 오른쪽 단추로 눌러 **Code(으)로 열기**를 고릅니다(Windows 11은 **추가 옵션 표시** 안에 있을 수 있음).
3. **"Do you trust the authors of the files in this folder?"** 창이 나오면, 내가 만든 폴더나 강사가 준 실습 폴더는 **Yes, I trust the authors**를 누릅니다. 출처를 모르는 폴더는 **No**(제한 모드)로 엽니다. 제한 모드에서는 확장과 코드 실행이 막힙니다.

파일 하나만 열면 Python 환경 고르기, 터미널의 시작 폴더, 상대 경로가 교재와 다르게 동작할 수 있습니다. **교재 실습은 항상 폴더를 엽니다.**

### 5.2 터미널

- **Terminal > New Terminal**(``Ctrl+Shift+` ``)로 엽니다. 열린 폴더에서 시작합니다.
- Windows의 기본 터미널은 **PowerShell**입니다. 오른쪽 위 `+` 옆의 `∨`에서 Command Prompt, Git Bash, WSL(Ubuntu)로 바꿀 수 있습니다.
- VS Code 터미널에서 `conda` 명령을 쓰는 방법은 Miniconda 매뉴얼 5.4를 봅니다.
- 휴지통 아이콘이 터미널을 **닫습니다**. `×`(패널 닫기)는 숨기기만 하고 실행 중인 프로그램은 계속 돕니다. 서버를 끌 때는 그 터미널에서 `Ctrl+C`를 누릅니다.

### 5.3 명령 팔레트

`Ctrl+Shift+P`(또는 `F1`)로 엽니다. VS Code의 거의 모든 기능을 이름으로 찾아 실행합니다. 교재가 "명령 팔레트에서 **Python: Select Interpreter**"라고 하면 이 창에 `select interpreter`처럼 일부만 입력하고 고르면 됩니다.

### 5.4 저장

- 저장: `Ctrl+S`. 탭 이름 옆의 **●**는 저장하지 않은 파일 표시입니다.
- 저장을 자주 잊는다면 **File > Auto Save**를 켭니다. 실행 버튼은 저장되지 않은 내용으로 실행하지 않을 수 있으므로, 결과가 이상하면 먼저 저장했는지 봅니다.

---

## 6. 확장 설치하기

### 6.1 화면에서 설치

1. 왼쪽 작업 막대의 **Extensions**(`Ctrl+Shift+X`)를 누릅니다.
2. 검색 칸에 이름(예: `Python`)을 입력합니다.
3. **게시자가 Microsoft인지 확인**하고 **Install**을 누릅니다. 이름이 비슷한 다른 게시자의 확장이 많습니다. 게시자 이름 옆의 파란 확인 표시를 봅니다.

### 6.2 명령으로 한꺼번에 설치 (강사·교육장 PC)

PowerShell에서 확장 ID로 설치합니다. 필요한 것만 고릅니다(1절 표).

```console
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
code --install-extension ms-vscode-remote.remote-wsl
code --install-extension ms-vscode.cpptools
code --install-extension ms-vscode-remote.remote-ssh
```

설치된 확장 목록 확인:

```console
code --list-extensions
```

> 확장은 자동으로 업데이트됩니다. 수업 중에 확장의 화면이나 메뉴 이름이 교재와 조금 다를 수 있습니다. 교재는 이런 곳에 "버전에 따라 다를 수 있다"고 적어 둡니다.

---

## 7. 권장 설정

**File > Preferences > Settings**(`Ctrl+,`)에서 검색해 바꿉니다.

| 설정 | 권장 값 | 이유 |
|---|---|---|
| `files.encoding` | `utf8`(기본값) | 교재의 모든 파일은 UTF-8입니다. 바꾸지 않습니다 |
| `files.autoGuessEncoding` | 끔(기본값) | |
| `editor.fontSize` | 원하는 크기 | 화면 공유·프로젝터 수업에서는 크게 |
| `terminal.integrated.fontSize` | 원하는 크기 | |
| `files.autoSave` | `afterDelay`(선택) | 5.4 |

> 한글이 깨져 보이면 상태 표시줄 오른쪽의 인코딩 표시(`UTF-8`)를 확인합니다. 다른 인코딩(예: `EUC-KR`)으로 저장된 파일이면 그 표시를 눌러 **Reopen with Encoding**으로 열어 보고, 교재 파일은 **Save with Encoding > UTF-8**로 저장합니다.

---

## 8. Python 실행 확인 (Miniconda 매뉴얼을 마친 뒤)

1. 실습 폴더를 열고 `hello.py`를 만듭니다.
   ```python
   print("Hello, VS Code!")
   ```
2. `Ctrl+Shift+P` → **Python: Select Interpreter** → 교재 환경(예: `npu-python-312`)을 고릅니다.
3. 편집기 오른쪽 위의 실행 버튼(▷ **Run Python File**)을 누릅니다.
4. 아래 터미널에 `Hello, VS Code!`가 나오면 됩니다.

노트북(`.ipynb`)은 오른쪽 위 **Select Kernel**에서 환경을 고릅니다(Miniconda 매뉴얼 5.3).

---

## 9. 원격 개발 확장

VS Code 창은 내 PC에 있고, 파일과 프로그램은 다른 곳(WSL, 장비, 컨테이너)에 있는 방식입니다. 연결되면 **왼쪽 아래 상태 표시줄**에 연결된 곳이 표시됩니다(예: `WSL: Ubuntu-24.04`, `SSH: <장비 주소>`).

| 확장 | 연결하는 곳 | 쓰는 교재 | 자세한 안내 |
|---|---|---|---|
| WSL | Windows 안의 Ubuntu(WSL2) | npu-cpp | npu-cpp 1.2. Ubuntu 터미널에서 실습 폴더로 가서 `code .` |
| Remote - SSH | DX-M1 장비(SSH) | npu-deepx | npu-deepx 2장 "원격 편집: VS Code Remote - SSH" |
| Dev Containers | Docker 컨테이너 | npu-cpp(Mac·Linux 학습자) | npu-cpp 1.2, [Docker Desktop 설치 매뉴얼](docker-desktop.md) |

- 원격에 처음 연결하면 VS Code가 그쪽에 **VS Code Server**를 내려받아 설치합니다. 1~2분 걸리고 원격 쪽에 인터넷이 필요합니다.
- 원격에 연결된 창에서는 **확장도 원격 쪽에 따로 설치**합니다. 예를 들어 WSL 창에서 C/C++ 확장을 쓰려면 확장 화면의 **Install in WSL: Ubuntu-24.04**를 누릅니다.
- 원격 연결을 끝내려면 왼쪽 아래 표시를 누르고 **Close Remote Connection**을 고릅니다.

---

## 10. Mac에서 설치하기

### 10.1 설치

1. <https://code.visualstudio.com/>에서 **Download for macOS**를 누릅니다(Apple 칩·Intel 공통인 Universal 판, `.zip`).
2. 내려받은 파일을 풀면 나오는 **Visual Studio Code.app**을 **응용 프로그램(Applications)** 폴더로 끌어 놓습니다. 다운로드 폴더에서 바로 실행하면 업데이트가 되지 않을 수 있습니다.
3. 응용 프로그램에서 실행합니다. "인터넷에서 다운로드한 앱입니다" 창이 나오면 **열기**를 누릅니다.

### 10.2 터미널에서 `code` 명령 쓰기

Mac은 설치만으로는 `code` 명령이 생기지 않습니다.

1. VS Code에서 `Cmd+Shift+P` → **Shell Command: Install 'code' command in PATH**를 고릅니다.
2. 터미널을 새로 열고 `code --version`으로 확인합니다.

### 10.3 Mac에서 다른 점

이 매뉴얼의 단축키에서 **`Ctrl`을 대부분 `Cmd`로** 바꿉니다.

| 하는 일 | Windows·Ubuntu | Mac |
|---|---|---|
| 명령 팔레트 | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| 확장 | `Ctrl+Shift+X` | `Cmd+Shift+X` |
| 탐색기 | `Ctrl+Shift+E` | `Cmd+Shift+E` |
| 설정 | `Ctrl+,` | `Cmd+,` |
| 저장 | `Ctrl+S` | `Cmd+S` |
| 폴더 열기 | `Ctrl+K` `Ctrl+O` | `Cmd+O` |
| 터미널 열기·닫기 | ``Ctrl+` `` | ``Ctrl+` ``(Mac도 `Ctrl`) |
| 실행 중인 프로그램 멈추기 | `Ctrl+C` | `Ctrl+C`(Mac도 `Ctrl`) |
| 설정 메뉴 위치 | File > Preferences > Settings | Code > Settings... |

- 기본 터미널은 **zsh**입니다.
- WSL 확장은 Mac에서 쓰지 않습니다. npu-cpp는 Dev Containers 확장을 씁니다.

---

## 11. Ubuntu Linux에서 설치하기

Ubuntu 22.04·24.04(x86-64) 데스크톱 기준입니다.

### 11.1 설치 (.deb 패키지, 권장)

1. <https://code.visualstudio.com/>에서 **.deb**(Debian, Ubuntu)를 내려받습니다.
2. 터미널에서 내려받은 폴더로 가서 설치합니다.

```bash
cd ~/Downloads
sudo apt install ./code_*.deb
```

설치 중 **Microsoft 저장소를 추가할지** 물으면 **Yes**를 고릅니다. 이후 `sudo apt upgrade`로 VS Code도 함께 업데이트됩니다.

3. 확인합니다.

```bash
code --version
```

> **Snap으로 설치**(`sudo snap install code --classic`)해도 됩니다. 다만 Snap판은 일부 확장이나 터미널 동작이 다를 수 있으므로, 교재 기준은 .deb판으로 합니다. Ubuntu **App Center(소프트웨어)**에 보이는 비공식 판(`code-oss` 등)은 쓰지 않습니다.

> **확인 필요(초안 메모)**: 설치 명령과 저장소 추가 물음은 공식 문서(<https://code.visualstudio.com/docs/setup/linux>)의 최신 내용과 맞춥니다.

### 11.2 Ubuntu에서 다른 점

- 단축키는 Windows와 같습니다(`Ctrl` 기준).
- 기본 터미널은 **bash**입니다.
- 화면이 없는 서버나 DX-M1 장비에는 VS Code를 설치하지 않습니다. **노트북의 VS Code에서 Remote - SSH로 연결**합니다(9절).
- 한글 입력: Ubuntu에서 한글 입력기(fcitx5, ibus 등)로 VS Code에 한글이 입력되지 않으면 VS Code를 다시 시작하고, 그래도 안 되면 강사에게 알립니다.

---

## 12. 문제 해결

| 증상 | 원인과 해결 |
|---|---|
| 터미널에서 `code`를 찾을 수 없다 | Windows: 설치 전에 열어 둔 창입니다. 터미널을 모두 닫고 다시 엽니다. 그래도 안 되면 3.2의 "PATH에 추가"를 켜고 다시 설치합니다. Mac: 10.2를 합니다 |
| 메뉴가 한국어로 나와 교재와 다르다 | 4.1의 **Configure Display Language** → `en` |
| 확장 설치가 끝나지 않거나 실패한다 | 교육장 네트워크(프록시·방화벽) 문제일 수 있습니다. 강사에게 알립니다 |
| Python 파일에 실행 버튼(▷)이 없다 | Python 확장이 없거나, 폴더가 제한 모드입니다. 6절로 설치하고, 5.1의 신뢰 창에서 **Trust**를 고릅니다(명령 팔레트 **Workspaces: Manage Workspace Trust**) |
| Select Interpreter 목록에 교재 환경이 없다 | Miniconda 매뉴얼 9절의 해당 항목을 봅니다 |
| 실행하면 `No such file or directory`가 난다 | 파일 하나만 열었거나 다른 폴더를 열었습니다. 5.1대로 실습 폴더를 엽니다 |
| 한글이 깨져 보인다 | 7절의 인코딩 확인 |
| 터미널에서 서버가 꺼지지 않는다 | 그 터미널을 누른 뒤 `Ctrl+C`. `×`로 패널을 닫은 것은 끈 것이 아닙니다(5.2) |
| WSL·SSH 연결이 "Setting up remote server"에서 멈춘다 | 원격 쪽 인터넷 연결을 확인합니다. 왼쪽 아래 표시 → **Close Remote Connection** 후 다시 연결합니다 |
| VS Code가 매우 느리다 | 큰 폴더(홈 폴더 전체, 데이터 폴더)를 열지 않았는지 봅니다. 실습 폴더만 엽니다 |

---

## 13. 단축키 모음 (Windows 기준)

| 하는 일 | 단축키 |
|---|---|
| 명령 팔레트 | `Ctrl+Shift+P` 또는 `F1` |
| 파일 이름으로 빨리 열기 | `Ctrl+P` |
| 터미널 열기·닫기 | ``Ctrl+` `` |
| 새 터미널 | ``Ctrl+Shift+` `` |
| 저장 | `Ctrl+S` |
| 찾기 / 바꾸기 | `Ctrl+F` / `Ctrl+H` |
| 폴더 전체에서 찾기 | `Ctrl+Shift+F` |
| 줄 주석 켜기·끄기 | `Ctrl+/` |
| 코드 정리(포맷) | `Shift+Alt+F` |
| 정의로 이동 | `F12` |
| 이름 한꺼번에 바꾸기 | `F2` |

---

## 14. 강사용 점검표

- [ ] 모든 PC에서 `code --version`이 나온다
- [ ] 화면 언어가 영어다(교재의 메뉴 이름과 같다)
- [ ] 교재에 필요한 확장이 Microsoft 게시자 판으로 설치되어 있다(`code --list-extensions`)
- [ ] 실습 폴더를 **폴더로** 열고 신뢰 창에서 Trust를 골랐다
- [ ] (Python 교재) 교재 환경을 인터프리터로 골라 `hello.py`를 실행했다
- [ ] (npu-cpp) Ubuntu 터미널에서 `code .`로 열었을 때 왼쪽 아래에 `WSL: Ubuntu-24.04`가 보인다
- [ ] (npu-deepx) Remote - SSH로 장비에 연결했다
- [ ] (공용 PC) Settings Sync와 계정 로그인을 하지 않았다

---

## 초안 메모 (배포 전 정리)

1. 3.2: 최신 VS Code 설치 파일로 설치 화면 문구를 다시 확인하고 캡처를 넣는다(한국어·영어 Windows 모두).
2. 4.1: VS Code 메뉴 이름은 영어로 맞추기로 했다(2026-12-27). npu-cpp 1장·8장 본문도 영어로 고쳤다(2026-12-27).
3. 1절: npu-web에서 ESLint 등 웹 개발 확장을 안내할지 정한다(스타일 가이드에는 VS Code 확장이 적혀 있지 않음).
4. 교육장 PC를 User Installer로 둘지 System Installer로 둘지 정한다.
5. 11.1: Ubuntu 설치 명령을 공식 문서의 최신 내용과 맞춘다.
6. 13절의 단축키를 한국어 키보드 배열에서 확인한다(특히 ``Ctrl+` ``, `Ctrl+/`).
