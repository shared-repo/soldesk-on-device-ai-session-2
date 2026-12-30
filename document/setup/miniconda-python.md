# Miniconda 기반 Python 가상 환경 구축 매뉴얼 (초안)

- 대상: 교육생, 강사
- 기준 운영체제: Windows 10 22H2 / Windows 11 (x86-64). Mac, Ubuntu Linux는 각 단계의 "Mac·Ubuntu" 상자와 7·8절에서 설명합니다.
- 기준 버전: Python 3.12 (모든 교재 공통)
- 작성일: 2026-12-27 (초안)

---

## 1. 이 매뉴얼에서 하는 일

이 과정의 Python 교재는 모두 **Miniconda**로 만든 **conda 가상 환경**에서 실행합니다. 이 매뉴얼을 마치면 다음이 준비됩니다.

1. Miniconda 설치
2. 교재 전용 conda 환경 만들기와 활성화
3. 교재 기준 버전으로 패키지 설치
4. VS Code에서 그 환경으로 `.py` 파일과 노트북(`.ipynb`) 실행

### 가상 환경을 쓰는 이유

가상 환경은 Python 인터프리터와 패키지를 따로 담아 두는 독립된 공간입니다. 교재마다 필요한 패키지와 버전이 다르므로(예: npu-dl은 OpenCV 4.x, npu-deepx는 OpenCV 5.x) **교재마다 환경을 따로 만듭니다.** 한 환경에서 패키지를 바꿔도 다른 교재의 환경에는 영향이 없습니다.

### 교재별 환경 이름

환경 이름은 `<과정 id>-<Python 버전>` 규칙으로 짓습니다. 설치할 패키지 목록은 각 교재의 첫 장에서 안내합니다.

| 교재 | 환경 이름 | 패키지 설치를 안내하는 곳 |
|---|---|---|
| Python (npu-python) | `npu-python-312` | 1.2 |
| 데이터 전처리·머신러닝 (npu-ml) | `npu-ml-312` | 1장 |
| 딥러닝 (npu-dl) | `npu-dl-312` | 1.1 |
| 데이터베이스 (npu-db) | `npu-ml-312`을 이어 씀 (`oracledb`만 추가) | 10장 |
| LLM API·RAG (npu-llm) | `npu-llm-312` | 1.2 |
| 모델 경량화 (npu-quant) | `npu-quant-312` | 1장 |
| 온디바이스 AI (npu-deepx) | `npu-deepx-312` (노트북에만) | 1장 |
| 엣지 웹 서비스 (npu-web) | `npu-web-312` | 4장 |

> DX-M1 장비와 컴파일 서버에는 Miniconda를 설치하지 않습니다. 장비의 Python 환경은 DEEPX 설치 스크립트가 만드는 venv를 쓰며 npu-deepx 2장에서 따로 다룹니다.

---

## 2. 설치 전에 확인할 것

| 항목 | 기준 |
|---|---|
| 운영체제 | Windows 10 22H2 이상 또는 Windows 11, 64비트(x86-64) |
| 디스크 여유 공간 | Miniconda만 약 1GB. 교재 환경까지 넣으면 **20GB 이상** 권장(PyTorch가 들어가는 환경 하나가 수 GB) |
| 관리자 권한 | 필요 없음("Just Me" 설치) |
| 인터넷 | 설치와 패키지 내려받기에 필요 |
| 이미 설치된 Python | 지우지 않아도 됩니다. 다만 Anaconda/Miniconda가 이미 있으면 강사에게 알립니다(10절) |

### Windows 사용자 이름에 한글이나 공백이 있는지 확인

Miniconda는 기본으로 `C:\Users\<사용자 이름>\miniconda3`에 설치됩니다. 사용자 이름에 **한글이나 공백**이 있으면 일부 패키지 설치나 실행에서 오류가 날 수 있습니다.

1. `Win + R` → `cmd` 입력 → 확인
2. `echo %USERPROFILE%` 입력

결과가 `C:\Users\홍길동`이나 `C:\Users\Gil Dong`처럼 한글·공백을 포함하면, 3.2의 5단계에서 설치 경로를 `C:\miniconda3`처럼 **영문·공백 없는 경로**로 바꿉니다.

---

## 3. Windows에 Miniconda 설치하기

### 3.1 설치 파일 내려받기

1. 브라우저에서 Anaconda 공식 내려받기 페이지(<https://www.anaconda.com/download/success>)를 엽니다.
2. **Miniconda Installers** 쪽의 **Windows 64-Bit Graphical Installer**를 내려받습니다. 파일 이름은 `Miniconda3-latest-Windows-x86_64.exe` 꼴입니다.

> Anaconda Distribution(용량이 큰 쪽)이 아니라 **Miniconda**를 받습니다. 이 과정은 필요한 패키지만 환경마다 설치합니다.

> **여러 명이 동시에 내려받으면 거절될 수 있습니다.** 교육장처럼 같은 네트워크에서 많은 사람이 한꺼번에 설치 파일을 요청하면, Anaconda 서버가 요청을 거절해 내려받기가 실패할 수 있습니다. PC 고장이 아닙니다.
>
> - 계속 다시 누르지 말고 몇 분 기다렸다가 다시 시도합니다.
> - 강사의 안내에 따라 몇 명씩 차례로 내려받습니다.
> - 그래도 안 되면 강사가 미리 받아 둔 설치 파일을 씁니다.

### 3.2 설치 프로그램 실행

내려받은 `.exe`를 두 번 클릭하고 다음과 같이 진행합니다.

| 단계 | 화면 | 선택 |
|---|---|---|
| 1 | Welcome | **Next** |
| 2 | License Agreement | 내용을 확인하고 **I Agree** |
| 3 | Select Installation Type | **Just Me (recommended)** |
| 4 | Choose Install Location | 기본 경로 그대로. 2절에서 사용자 이름에 한글·공백이 있었다면 `C:\miniconda3`로 바꿈 |
| 5 | Advanced Installation Options | 아래 표대로 |
| 6 | 설치 진행 | 끝날 때까지 기다림(수 분) |
| 7 | 완료 | **Finish** |

5단계 Advanced Installation Options:

| 옵션 | 선택 | 이유 |
|---|---|---|
| Create shortcuts | 켬 | 시작 메뉴에 **Anaconda Prompt**가 생깁니다 |
| Add Miniconda3 to my PATH environment variable | **끔** | 설치 프로그램도 권하지 않는 옵션입니다. 다른 프로그램과 충돌할 수 있습니다. 필요한 경로만 3.4에서 직접 등록합니다 |
| Register Miniconda3 as my default Python | 켬(기본값) | VS Code 등이 Miniconda를 찾기 쉬워집니다 |
| Clear the package cache upon completion | 켬 | 설치 뒤 남는 파일을 지워 공간을 아낍니다 |

> **확인 필요(초안 메모)**: 설치 화면의 옵션 이름과 기본값은 Miniconda 판에 따라 조금씩 바뀝니다. 배포 전에 최신 설치 파일로 화면을 다시 확인하고 캡처를 넣습니다.

### 3.3 설치 확인

1. 시작 메뉴에서 **Anaconda Prompt (miniconda3)**를 엽니다.
2. 프롬프트 앞에 `(base)`가 보이는지 확인합니다. `base`는 Miniconda를 설치하면 만들어지는 기본 환경입니다.
3. 다음을 입력합니다.

```console
conda --version
python --version
```

```text
conda 25.x.x
Python 3.1x.x
```

숫자는 설치 시점에 따라 다릅니다. **두 줄 모두 버전이 나오면 설치된 것입니다.** `base`의 Python 버전은 교재 기준(3.12)과 달라도 괜찮습니다. 교재 코드는 `base`가 아니라 4절에서 만드는 교재 전용 환경에서 실행합니다.

> **`base` 환경에는 패키지를 설치하지 않습니다.** conda 문서도 `base`에 pip로 패키지를 넣지 말라고 권합니다. `base`가 망가지면 conda 자체가 동작하지 않을 수 있습니다.

### 3.4 환경 변수 설정: 다른 터미널에서도 conda 쓰기

Anaconda Prompt가 아닌 명령 프롬프트(cmd)나 PowerShell에서 `conda`를 실행하면 "'conda'은(는) 내부 또는 외부 명령…이 아닙니다" 같은 오류가 납니다. 3.2에서 PATH 옵션을 껐으므로 Windows가 conda의 위치를 모르기 때문입니다. 다음과 같이 환경 변수를 등록합니다.

1. **설치 경로를 확인합니다.** Anaconda Prompt에서 `conda info --base`를 입력하면 나옵니다(예: `C:\Users\<사용자 이름>\miniconda3`).
2. `Win + R` → `sysdm.cpl` 입력 → **고급** 탭 → **환경 변수**를 누릅니다.
3. 위쪽 **사용자 변수**에서 **새로 만들기**를 누르고 다음을 입력합니다.

   | 항목 | 값 |
   |---|---|
   | 변수 이름 | `MINICONDA_HOME` |
   | 변수 값 | 1단계에서 확인한 설치 경로 |

4. 사용자 변수의 **Path**를 골라 **편집** → **새로 만들기**를 누르고 다음을 추가합니다. 이미 있는 항목은 지우지 않습니다.

   ```text
   %MINICONDA_HOME%\Scripts
   ```

5. **확인**을 눌러 창을 모두 닫습니다.
6. 열려 있던 터미널과 VS Code를 모두 닫고 **새로 연** 다음 `conda --version`을 입력합니다. 버전이 나오면 됩니다.

> **`conda activate`에는 설정이 하나 더 필요합니다.** 위 설정으로 `conda --version`, `conda create` 같은 명령은 실행되지만, `conda activate`는 "Run 'conda init' before 'conda activate'" 오류를 낼 수 있습니다. PowerShell은 `conda init powershell`, cmd는 `conda init cmd.exe`를 한 번 실행하고 터미널을 다시 엽니다(5.4). Anaconda Prompt에서는 이 설정 없이 바로 됩니다.

---

## 4. 교재 전용 환경 만들기

이 절은 npu-python 교재의 환경 `npu-python-312`을 예로 듭니다. 다른 교재는 1절 표의 환경 이름과 각 교재 첫 장의 패키지 목록으로 바꿔 같은 순서로 진행합니다.

### 4.1 환경 만들기

Anaconda Prompt에서 입력합니다.

```console
conda create --name npu-python-312 python=3.12 pip -c conda-forge --override-channels
```

- `--name npu-python-312`: 환경 이름(`-n`으로 줄여 쓸 수 있습니다)
- `python=3.12`: 이 환경에 Python 3.12를 설치
- `pip`: 패키지 설치 도구 pip도 함께 설치
- `-c conda-forge`: `conda-forge` 채널(패키지 저장소)에서 내려받음
- `--override-channels`: 기본 채널(Anaconda 저장소)은 쓰지 않고 `-c`로 지정한 채널만 씀

> **뒤의 두 옵션을 빼지 않습니다.** 옵션 없이 실행하면 기본 채널에서 패키지를 받는데, 여러 명이 동시에 실행하면 3.1의 설치 파일처럼 서버가 요청을 거절해 환경 만들기가 실패할 수 있습니다.

설치할 패키지 목록이 나오고 `Proceed ([y]/n)?`라고 물으면 `y`를 입력합니다.

### 4.2 기본 채널을 쓸 때만: 채널 이용 약관 동의

4.1의 명령은 기본 채널을 쓰지 않으므로 **보통은 이 단계를 건너뜁니다.** `--override-channels` 없이 conda 명령을 처음 실행하면 기본 채널(Anaconda 저장소)의 이용 약관(Terms of Service)에 동의하는지 물을 수 있습니다.

- `v`: 약관 내용 보기
- `a`: 수락 (수락해야 기본 채널로 환경을 만들 수 있습니다)
- `r`: 거부

교육장에서는 강사의 안내에 따라 `a`를 입력합니다. 질문 없이 미리 수락해 두려면 다음을 실행합니다.

```console
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/msys2
```

`msys2` 채널은 Windows에만 있습니다. Mac·Ubuntu에서는 앞의 두 줄만 실행합니다.

> **확인 필요(강사·교육 기관)**: Anaconda 기본 채널은 조직 규모와 용도에 따라 유료 라이선스 조건이 붙을 수 있습니다. 4.1처럼 `conda-forge` 채널만 쓰면 기본 채널에서 패키지를 받지 않습니다. 기본 채널을 쓰거나 Miniconda 설치 파일을 배포하기 전에는 교육 기관이 이 조건에 해당하는지 확인합니다. 이 과정은 Python 자체만 conda로 설치하고 나머지 패키지는 pip(PyPI)로 설치하므로, 채널을 바꿔도 교재 내용은 달라지지 않습니다.

### 4.3 환경 활성화와 버전 확인

```console
conda activate npu-python-312
python --version
```

```text
Python 3.12.12
```

- 프롬프트 앞이 `(base)`에서 `(npu-python-312)`로 바뀌었는지 확인합니다.
- 마지막 숫자(패치 버전)는 설치 시점에 따라 다를 수 있습니다. `Python 3.12`로 시작하면 됩니다.
- `conda activate`는 **지금 열린 창에만** 적용됩니다. 새 창을 열면 다시 활성화합니다.

### 4.4 패키지를 버전을 고정해 설치

환경이 활성화된 상태에서 pip로 설치합니다. `==` 뒤에 버전을 적어 모든 교육생이 같은 버전을 쓰게 합니다.

```console
pip install requests==2.34.2 paho-mqtt==2.2.0
```

설치가 끝나면 버전을 확인합니다.

```console
python -c "import requests; print(requests.__version__)"
python -c "import paho.mqtt; print(paho.mqtt.__version__)"
```

```text
2.34.2
2.2.0
```

> **conda와 pip의 역할**: 이 과정에서 conda는 **Python 버전과 환경**을 만드는 데만 쓰고, 패키지는 **pip**로 설치합니다. 한 환경에서 `conda install`과 `pip install`을 섞으면 같은 패키지가 두 번 설치되어 충돌할 수 있으므로, 교재가 따로 안내하지 않는 한 `conda install`은 쓰지 않습니다.

### 4.5 노트북(.ipynb)을 쓰는 교재

npu-ml, npu-dl, npu-llm, npu-quant, npu-deepx 등 VS Code 노트북을 쓰는 교재는 패키지 목록에 `ipykernel`이 들어 있습니다. 이 패키지가 있어야 VS Code가 그 환경을 노트북 **커널**로 고를 수 있습니다. 교재 첫 장의 설치 명령을 그대로 실행하면 함께 설치됩니다.

---

## 5. VS Code에서 환경 쓰기

### 5.1 VS Code와 확장 설치

1. <https://code.visualstudio.com/>에서 Windows용 VS Code를 내려받아 설치합니다. 설치 중 **"PATH에 추가"** 옵션은 켜 둡니다(VS Code의 `code` 명령용이며 Miniconda의 PATH와는 별개입니다).
2. VS Code 왼쪽 **Extensions**(`Ctrl+Shift+X`)에서 다음을 설치합니다.
   - **Python** (Microsoft)
   - **Jupyter** (Microsoft) — 노트북을 쓰는 교재

### 5.2 `.py` 파일: 인터프리터 고르기

1. 실습 폴더를 만듭니다. 경로에 **한글·공백이 없는 곳**을 권합니다(예: `C:\npu\python-lab`).
2. VS Code에서 **File > Open Folder**로 그 폴더를 엽니다.
3. `Ctrl+Shift+P` → **Python: Select Interpreter** → `npu-python-312`의 Python 3.12를 고릅니다.
4. 오른쪽 아래 상태 표시줄에 고른 환경이 보이면 됩니다.

### 5.3 노트북: 커널 고르기

1. `.ipynb` 파일을 엽니다.
2. 오른쪽 위 **Select Kernel** → **Python Environments** → 교재 환경(예: `npu-ml-312`)을 고릅니다.

> **터미널의 환경과 노트북의 커널은 따로입니다.** 터미널에서 `conda activate`를 해도 노트북 커널은 바뀌지 않습니다. 노트북에서 `ModuleNotFoundError`가 나면 먼저 커널을 확인합니다. 셀에서 다음을 실행하면 어느 환경으로 실행 중인지 알 수 있습니다.
>
> ```python
> import sys
> print(sys.executable)
> ```

### 5.4 (선택) VS Code 터미널에서 conda 쓰기

VS Code의 기본 터미널(PowerShell)에서 `conda`를 찾지 못하면 먼저 3.4의 환경 변수를 설정합니다. `conda activate`까지 쓰려면 두 방법 중 하나를 씁니다.

- **방법 A (기본)**: conda 명령은 Anaconda Prompt에서 실행하고, VS Code에서는 실행 버튼으로 실행합니다.
- **방법 B**: Anaconda Prompt에서 아래를 한 번 실행하고, 열린 터미널과 VS Code를 모두 닫았다가 다시 엽니다.

  ```console
  conda init powershell
  ```

  그 뒤 PowerShell에서 "이 시스템에서 스크립트를 실행할 수 없으므로…" 오류가 나면 PowerShell에서 다음을 실행합니다.

  ```powershell
  Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
  ```

> 교육장 PC 정책에 따라 방법 B가 막혀 있을 수 있습니다. 강사의 안내에 따릅니다.

---

## 6. 환경 관리 명령 모음

| 하는 일 | 명령 |
|---|---|
| 환경 목록 보기 | `conda env list` |
| 환경 활성화 | `conda activate <환경 이름>` |
| 환경 비활성화 | `conda deactivate` |
| 설치된 패키지 보기 | `pip list` (환경을 활성화한 뒤) |
| 패키지 목록 저장 | `pip freeze > requirements.txt` |
| 저장한 목록으로 설치 | `pip install -r requirements.txt` |
| 환경 지우기 | `conda remove -n <환경 이름> --all` (먼저 `conda deactivate`) |
| 내려받은 설치 파일 정리 | `conda clean --all` |
| conda 업데이트 | `conda update -n base conda` (강사가 안내할 때만) |

환경이 꼬였다면 고치려 애쓰기보다 **지우고 다시 만드는 것**이 빠릅니다. 교재 첫 장의 설치 명령이 버전을 모두 고정하므로 다시 만들어도 같은 환경이 됩니다. 실습 파일은 환경이 아니라 실습 폴더에 있으므로 환경을 지워도 남습니다.

---

## 7. Mac에서 설치하기

Mac은 **터미널**에서 설치하고 씁니다. Anaconda Prompt는 없으며, 이 매뉴얼에서 "Anaconda Prompt에서 실행"이라고 한 곳은 모두 **터미널**에서 실행합니다.

### 7.1 칩 종류 확인

 메뉴 → **이 Mac에 관하여**에서 칩을 확인합니다.

- **Apple 칩(M1~M4 등)**: `arm64` 설치 파일
- **Intel**: `x86_64` 설치 파일

### 7.2 설치

그래픽 설치 파일(`.pkg`)도 있지만, 경로 문제가 적은 명령줄 설치를 권합니다. 터미널에서 실행합니다(Apple 칩 기준).

```bash
mkdir -p ~/miniconda3
curl -o ~/miniconda3/miniconda.sh https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh
```

Intel Mac은 둘째 줄의 파일 이름을 `Miniconda3-latest-MacOSX-x86_64.sh`로 바꿉니다.

### 7.3 셸에 conda 연결

```bash
source ~/miniconda3/bin/activate
conda init --all
```

터미널을 닫았다가 다시 열면 프롬프트 앞에 `(base)`가 보입니다. 이후 3.3의 확인부터 Windows와 같은 명령을 씁니다.

### 7.4 Mac에서 다른 점

| 항목 | Windows | Mac |
|---|---|---|
| 명령을 실행하는 곳 | Anaconda Prompt | 터미널(zsh) |
| 4.2 약관 동의(기본 채널을 쓸 때만) | `main`, `r`, `msys2` | `main`, `r` |
| VS Code 명령 팔레트 | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| VS Code 터미널에서 conda | 5.4 설정 필요 | 7.3 뒤 바로 됨 |
| 실습 폴더 예 | `C:\npu\python-lab` | `~/npu/python-lab` |

> PyTorch는 Mac에서 CPU와 Apple GPU(MPS)를 씁니다. 교재 기준은 CPU이며, 결과 숫자가 Windows와 조금 다를 수 있는 곳은 교재 본문에서 밝힙니다.

---

## 8. Ubuntu Linux에서 설치하기

Ubuntu 22.04·24.04(x86-64) 기준입니다. 데스크톱이면 **터미널**(`Ctrl+Alt+T`)에서, 서버면 SSH 접속한 셸에서 실행합니다.

### 8.1 설치

```bash
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh
```

ARM 컴퓨터(`uname -m`의 결과가 `aarch64`)는 파일 이름을 `Miniconda3-latest-Linux-aarch64.sh`로 바꿉니다.

### 8.2 셸에 conda 연결

```bash
source ~/miniconda3/bin/activate
conda init --all
```

터미널을 다시 열면 `(base)`가 보입니다. 이후 3.3의 확인부터 같은 명령을 씁니다.

### 8.3 Ubuntu에서 다른 점

- `sudo`는 쓰지 않습니다. Miniconda는 홈 폴더에 설치하므로 관리자 권한이 필요 없고, `sudo pip install`은 시스템 Python을 망가뜨릴 수 있습니다.
- Ubuntu에 기본으로 있는 `python3`(시스템 Python)는 지우거나 바꾸지 않습니다. 운영체제 도구가 씁니다.
- **PyTorch를 쓰는 교재(npu-dl, npu-llm, npu-quant, npu-deepx)**: Linux용 기본 PyTorch는 GPU(CUDA)용 파일까지 함께 받아 수 GB가 더 듭니다. 교재 기준은 CPU이므로 PyTorch의 CPU판 저장소를 지정해 설치합니다. 정확한 명령은 각 교재 첫 장의 Linux 안내를 따릅니다.

  ```bash
  pip install torch==2.15.0 torchvision==0.29.2 --index-url https://download.pytorch.org/whl/cpu
  ```

---

## 9. 문제 해결

| 증상 | 원인과 해결 |
|---|---|
| PowerShell이나 VS Code 터미널에서 `conda`를 찾을 수 없다 | conda 경로가 등록되지 않았습니다. 3.4대로 `MINICONDA_HOME`과 Path를 설정하고 터미널을 새로 엽니다. 급하면 Anaconda Prompt에서 실행합니다 |
| Miniconda 설치 파일 내려받기가 거절되거나 실패한다 | 여러 명이 동시에 요청했기 때문일 수 있습니다. 3.1의 안내대로 기다렸다가 차례로 받거나 강사가 준비한 파일을 씁니다 |
| `conda create`가 `CondaHTTPError` 등 내려받기 오류로 실패한다 | 기본 채널 서버가 동시 요청을 거절했을 수 있습니다. 4.1처럼 `-c conda-forge --override-channels`를 붙여 다시 실행합니다 |
| `conda activate`가 "CondaError: Run 'conda init' before 'conda activate'"를 낸다 | 그 셸에 conda가 연결되지 않았습니다. Windows는 Anaconda Prompt를 쓰거나 5.4의 방법 B(cmd는 `conda init cmd.exe`)를 실행하고, Mac·Ubuntu는 7.3·8.2를 실행합니다 |
| 첫 `conda create`가 약관 질문에서 멈추거나 `CondaToSNonInteractiveError`가 난다 | 기본 채널을 쓰고 있습니다. 4.1처럼 `-c conda-forge --override-channels`를 붙여 실행하거나, 기본 채널을 써야 하면 4.2대로 약관을 수락합니다 |
| `python --version`이 3.12가 아니다 | 교재 환경이 활성화되지 않았습니다. 프롬프트 앞의 이름을 확인하고 `conda activate <환경 이름>`을 실행합니다 |
| `pip install`이 `SSL`, `ProxyError`, 시간 초과를 낸다 | 교육장 네트워크(프록시·방화벽) 문제일 수 있습니다. 강사에게 알립니다 |
| 패키지 설치 중 경로·인코딩 오류(`UnicodeDecodeError` 등)가 난다 | 설치 경로나 실습 폴더 경로에 한글·공백이 있는지 확인합니다(2절). Miniconda를 지우고 `C:\miniconda3`에 다시 설치합니다 |
| VS Code의 인터프리터·커널 목록에 환경이 없다 | 목록의 새로고침 버튼을 누르거나 VS Code를 다시 시작합니다. 그래도 없으면 설정 `python.condaPath`에 conda 위치(예: `C:\Users\<이름>\miniconda3\Scripts\conda.exe`)를 적습니다 |
| 패키지를 설치했는데 노트북에서 `ModuleNotFoundError`가 난다 | 노트북 커널이 다른 환경입니다. 5.3대로 커널을 고르고 `sys.executable`로 확인합니다 |
| 디스크가 부족하다 | `conda clean --all`로 내려받은 파일을 지우고, 끝난 교재의 환경을 `conda remove -n <환경 이름> --all`로 지웁니다 |

---

## 10. 이미 Anaconda나 Miniconda가 있을 때

- 이미 있는 conda로 4절부터 진행해도 됩니다. `conda --version`이 너무 오래된 판이면(예: 23 이하) 강사의 안내에 따라 `conda update -n base conda`를 실행하거나 새로 설치합니다.
- Anaconda와 Miniconda를 **둘 다** 설치하지 않습니다. 어느 conda가 실행되는지 헷갈립니다.
- 지우고 새로 설치할 때는 Windows **설정 > 앱**에서 Miniconda3(또는 Anaconda3)를 제거한 뒤, 남은 설치 폴더와 `C:\Users\<이름>\.conda`, `.condarc`를 지웁니다.

---

## 11. 강사용 점검표 (수업 첫날)

- [ ] 모든 교육생이 Anaconda Prompt(Mac·Ubuntu는 터미널)에서 `conda --version`을 출력했다
- [ ] Miniconda 설치 파일을 미리 받아 두었거나, 차례로 내려받을 순서를 정했다
- [ ] Windows에서 `MINICONDA_HOME`과 Path를 설정했고(3.4), 새 터미널에서 `conda --version`이 실행된다
- [ ] `conda create`에 `-c conda-forge --override-channels`를 붙였다. 기본 채널을 쓴다면 라이선스 조건을 확인하고 약관을 수락했다(4.2)
- [ ] 교재 환경을 만들고 `python --version`이 `Python 3.12.x`다
- [ ] 교재 첫 장의 버전 확인 명령이 교재 기준 버전을 출력했다
- [ ] VS Code에서 `.py` 파일을 실행했고, 노트북 교재는 커널을 골라 셀을 실행했다
- [ ] 사용자 이름·실습 폴더 경로에 한글·공백이 있는 교육생을 따로 확인했다

---

## 초안 메모 (배포 전 정리)

1. 3.2 설치 화면은 최신 Miniconda 설치 파일로 다시 확인하고 화면 캡처를 넣는다.
2. 4.2 Anaconda 기본 채널의 라이선스 조건이 교육 기관에 해당하는지 확인한다. 4.1은 conda-forge만 쓰도록 바꿨으므로, 남은 확인은 Miniconda 설치 파일 자체의 조건이다(해당하면 Miniforge 검토).
3. 교육장 PC에 Miniconda·VS Code를 미리 설치해 두는지(npu-python 1.2는 "미리 설치되어 있다고 가정") 정하고, 미리 설치한다면 이 매뉴얼은 개인 노트북·복습용으로 위치를 정한다.
4. 1절의 교재별 안내 위치(장 번호)는 각 교재 본문과 다시 맞춘다.
