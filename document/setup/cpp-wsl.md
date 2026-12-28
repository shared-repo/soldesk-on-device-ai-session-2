# C++ 개발 환경 구축 매뉴얼: WSL2 + C++20 + VS Code (초안)

- 대상: 교육생, 강사
- 기준 운영체제: Windows 10 22H2 / Windows 11 (x86-64). Mac은 11절, Ubuntu Linux는 12절에서 설명합니다.
- 쓰는 교재: C++ (npu-cpp)
- 함께 보는 문서: [VS Code 설치 매뉴얼](vscode.md), [Docker Desktop 설치 매뉴얼](docker-desktop.md) (Mac·Linux의 컨테이너 방식)
- 작성일: 2026-12-27 (초안)

---

## 1. 이 매뉴얼에서 하는 일

이 매뉴얼을 마치면 Windows 노트북에서 다음을 할 수 있습니다.

1. WSL2에 Ubuntu 24.04 설치
2. C++ 컴파일러(g++ 13), CMake, gdb 설치
3. VS Code를 WSL에 연결하고 C/C++ 확장을 C++20으로 설정
4. C++20 프로그램을 VS Code에서 **작성 → 컴파일 → 실행 → 디버그**

### 교재 기준 환경

| 구성 요소 | 역할 | 교재 기준 |
|---|---|---|
| WSL2 | Windows 안에서 Linux를 실행하는 기능 | WSL 버전 2 |
| Ubuntu 24.04 LTS | WSL에 설치하는 Linux 배포판 | 배포판 이름 **`Ubuntu-24.04`**, x86_64 |
| g++ | C++ 컴파일러 | **13.x**, 표준 **C++20**(`-std=c++20`) |
| CMake | 여러 파일로 된 프로젝트의 빌드 도구 | 3.28 (npu-cpp 7장) |
| gdb | 디버거 | Ubuntu 24.04 기본 패키지 (npu-cpp 8장) |
| VS Code | 편집기 | Windows에 설치. **WSL** 확장, **C/C++**(Microsoft) 확장 |

### 어떻게 연결되는가

```text
Windows                                   WSL2 (Ubuntu-24.04)
┌───────────────────────┐                 ┌──────────────────────────────────┐
│ VS Code (화면)         │ ── WSL 확장 ──▶ │ VS Code Server                   │
│                       │                 │   C/C++ 확장 (IntelliSense, gdb)  │
│                       │                 │ g++ 13, CMake, gdb               │
│                       │                 │ ~/cpp-basics/  ← 실습 파일은 여기 │
└───────────────────────┘                 └──────────────────────────────────┘
```

VS Code 창은 Windows에 보이지만, 파일과 컴파일러와 확장은 **WSL 안**에 있습니다. 그래서 C/C++ 확장은 WSL 쪽에 설치하고, 실습 파일은 WSL의 홈 폴더(`~`)에 둡니다.

> **교육장 PC에는 이 환경이 미리 설치되어 있습니다**(npu-cpp 1.2). 이 매뉴얼은 자기 PC에 직접 설치하는 교육생과 교육장 PC를 준비하는 강사를 위한 것입니다. 교육장 PC를 쓰면 5절(확인)부터 합니다.

---

## 2. 설치 전에 확인할 것

| 항목 | 기준 |
|---|---|
| 운영체제 | Windows 10 22H2(빌드 19045) 이상 또는 Windows 11, 64비트(x86-64). `Win + R` → `winver` |
| CPU 가상화 | 켜져 있어야 함. 작업 관리자 → 성능 → CPU의 **가상화: 사용**. 꺼져 있으면 Docker Desktop 매뉴얼 2.1 |
| 디스크 여유 공간 | Ubuntu와 도구 약 3GB. **10GB 이상** 권장 |
| 메모리 | 8GB 이상 |
| 관리자 권한 | WSL 설치에 필요 |
| 인터넷 | Ubuntu와 패키지 내려받기에 필요 |

---

## 3. WSL2와 Ubuntu 24.04 설치

### 3.1 이미 설치되어 있는지 확인

PowerShell(관리자 권한은 아직 필요 없음)에서 입력합니다.

```powershell
wsl -l -v
```

| 결과 | 할 일 |
|---|---|
| 목록에 `Ubuntu-24.04`가 있고 `VERSION`이 `2` | 3.4로 갑니다 |
| 목록에 `Ubuntu`(버전 숫자 없음)만 있다 | 그 Ubuntu가 24.04가 아닐 수 있습니다. 3.2로 `Ubuntu-24.04`를 따로 설치합니다(기존 것은 지우지 않아도 됨) |
| `VERSION`이 `1` | 3.5 |
| WSL이 설치되어 있지 않다는 안내, 또는 명령을 찾을 수 없음 | 3.2 |

### 3.2 설치

**관리자 권한으로** PowerShell을 엽니다(시작 메뉴에서 PowerShell을 마우스 오른쪽 단추로 누르고 **관리자 권한으로 실행**).

```powershell
wsl --install -d Ubuntu-24.04
```

- WSL을 처음 설치하는 PC는 설치가 끝난 뒤 **PC를 다시 시작**하라고 나옵니다. 다시 시작합니다.
- `-d Ubuntu-24.04`를 빼면 그때의 기본 Ubuntu가 설치되어 24.04가 아닐 수 있습니다. **배포판 이름을 꼭 적습니다.**
- 설치할 수 있는 이름은 `wsl --list --online`으로 볼 수 있습니다.

### 3.3 Linux 사용자 만들기

설치가 끝나거나 다시 시작한 뒤 Ubuntu 창이 열리고 사용자를 만들라고 합니다.

```text
Enter new UNIX username: kim
New password:
Retype new password:
```

- **사용자 이름**: 영문 소문자로 시작하고 영문 소문자·숫자만 씁니다(예: `kim`, `hong01`). Windows 사용자 이름과 같지 않아도 됩니다.
- **비밀번호**: 입력해도 화면에 아무것도 나오지 않습니다(정상). `sudo` 명령을 쓸 때마다 묻습니다. **잊지 않게 적어 둡니다.**

`kim@PC이름:~$`처럼 프롬프트가 나오면 Ubuntu에 들어온 것입니다.

> 창이 저절로 열리지 않으면 PowerShell에서 `wsl -d Ubuntu-24.04`를 실행합니다.

### 3.4 기본 배포판으로 정하기와 WSL 업데이트

PowerShell에서 실행합니다.

```powershell
wsl --set-default Ubuntu-24.04
wsl --update
wsl -l -v
```

`Ubuntu-24.04` 앞에 `*`가 있고 `VERSION`이 `2`면 됩니다. 기본 배포판으로 정해 두면 `wsl`만 입력해도 Ubuntu 24.04가 열립니다.

### 3.5 VERSION이 1일 때

```powershell
wsl --set-version Ubuntu-24.04 2
```

수 분이 걸립니다. 끝나면 `wsl -l -v`로 다시 확인합니다.

---

## 4. 컴파일러와 도구 설치 (Ubuntu 안에서)

이 절의 명령은 **Ubuntu 터미널**에서 실행합니다. PowerShell에서 `wsl -d Ubuntu-24.04`를 실행하거나, 시작 메뉴에서 **Ubuntu 24.04 LTS**를 엽니다.

### 4.1 패키지 목록 갱신

```bash
sudo apt update
sudo apt upgrade -y
```

`[sudo] password for kim:`이 나오면 3.3에서 정한 비밀번호를 입력합니다.

### 4.2 g++, CMake, gdb 설치

```bash
sudo apt install -y build-essential cmake gdb
```

- `build-essential`: g++, make 등 C/C++ 컴파일에 필요한 기본 도구 묶음입니다. Ubuntu 24.04에서는 **g++ 13**이 설치됩니다.
- `cmake`: npu-cpp 7장에서 씁니다.
- `gdb`: npu-cpp 8장에서 VS Code 디버거가 씁니다.

---

## 5. 설치 확인

Ubuntu 터미널에서 실행합니다.

```bash
cat /etc/os-release | grep VERSION=
g++ -dumpfullversion
cmake --version
gdb --version
```

```text
VERSION="24.04.x LTS (Noble Numbat)"
13.3.0
cmake version 3.28.3
...
GNU gdb (Ubuntu 15.x-...) 15.x
...
```

| 항목 | 맞는 결과 |
|---|---|
| Ubuntu | `24.04`로 시작 |
| g++ | 앞자리가 `13` (업데이트 상태에 따라 `13.2.0` 또는 `13.3.0`) |
| CMake | `3.28`로 시작 |
| gdb | 버전 줄이 나옴 |

`command not found`가 나오면 4.2를 다시 실행합니다.

---

## 6. VS Code를 WSL에 연결하기

### 6.1 Windows 쪽 준비

1. **VS Code는 Windows에 설치합니다**([VS Code 설치 매뉴얼](vscode.md) 3절). Ubuntu 안에 따로 설치하지 않습니다.
2. VS Code의 확장(`Ctrl+Shift+X`)에서 **WSL**(Microsoft, `ms-vscode-remote.remote-wsl`)을 설치합니다.

### 6.2 실습 폴더를 만들고 VS Code로 열기

Ubuntu 터미널에서 실행합니다.

```bash
mkdir -p ~/cpp-basics/ch01
cd ~/cpp-basics/ch01
code .
```

- 처음 실행하면 WSL 안에 **VS Code Server**를 내려받아 설치합니다(1~2분).
- VS Code 창이 열리고 **왼쪽 아래 상태 표시줄에 `WSL: Ubuntu-24.04`**가 보이면 연결된 것입니다.
- 폴더를 신뢰하는지 물으면 **Yes, I trust the authors**를 누릅니다.

> **실습 파일은 WSL의 홈 폴더(`~/cpp-basics`)에 둡니다.** Windows 폴더(`/mnt/c/Users/...`)에 두고 컴파일하면 훨씬 느리고, 파일 권한 때문에 실행이 안 되는 일이 생깁니다. Windows 탐색기에서 WSL 파일을 보려면 Ubuntu 터미널에서 `explorer.exe .`를 실행합니다(주소는 `\\wsl$\Ubuntu-24.04\home\<사용자 이름>\...`).

### 6.3 C/C++ 확장을 WSL 쪽에 설치

1. WSL에 연결된 VS Code 창에서 확장(`Ctrl+Shift+X`)을 엽니다.
2. **C/C++**(게시자 Microsoft, `ms-vscode.cpptools`)를 찾습니다.
3. **Install in WSL: Ubuntu-24.04** 단추를 누릅니다. Windows 쪽에만 설치되어 있으면 흐리게 보이고 이 단추가 나옵니다.
4. 확장 목록의 **WSL: UBUNTU-24.04 - INSTALLED** 아래에 C/C++가 보이면 됩니다.

> **C/C++ Extension Pack**이나 다른 게시자의 C++ 확장은 설치하지 않아도 됩니다. 교재는 C/C++(Microsoft) 하나를 기준으로 합니다.

### 6.4 IntelliSense를 C++20으로 맞추기

IntelliSense는 입력하는 동안 자동 완성을 보여 주고 틀린 곳에 빨간 밑줄을 긋는 기능입니다. 기본 설정에서는 C++20 문법에 밑줄이 그어질 수 있으므로 표준을 맞춥니다.

**방법 A: 모든 폴더에 한 번에 (권장)**

1. `F1` → **Preferences: Open Remote Settings (JSON) (WSL: Ubuntu-24.04)**를 고릅니다.
2. 다음을 넣고 저장합니다. 이미 `{ }` 안에 다른 설정이 있으면 그 안에 줄을 더합니다.

```json
{
  "C_Cpp.default.cppStandard": "c++20",
  "C_Cpp.default.compilerPath": "/usr/bin/g++",
  "C_Cpp.default.intelliSenseMode": "linux-gcc-x64"
}
```

**방법 B: 이 폴더에만 (npu-cpp 1.2의 방법)**

`F1` → **C/C++: Edit Configurations (UI)** → **C++ standard**를 `c++20`으로 고릅니다. 폴더 안에 `.vscode/c_cpp_properties.json`이 생기고 `"cppStandard": "c++20"`이 들어갑니다.

> **이 설정은 IntelliSense(밑줄과 자동 완성)만 바꿉니다.** 실제 컴파일 표준은 g++ 명령의 `-std=c++20`이 정합니다. 그래서 7·8절의 명령과 빌드 설정에도 `-std=c++20`을 적습니다.

---

## 7. 작성 → 컴파일 → 실행 (터미널)

교재의 기본 방법입니다.

### 7.1 확인용 프로그램 작성

VS Code 탐색기에서 `ch01` 폴더에 `env_check.cpp`를 만들고 입력합니다. 컴파일러가 어느 표준으로 컴파일했는지 `__cplusplus` 값으로 확인하고, C++20에서 표준이 된 문법(지정 초기화)도 한 번 써 봅니다.

```cpp
// env_check.cpp
#include <iostream>

struct Reading {
    int sensorId;
    double value;
};

int main() {
    Reading r{.sensorId = 7, .value = 23.5};  // C++20 지정 초기화
    std::cout << "__cplusplus = " << __cplusplus << '\n';
    std::cout << "sensor " << r.sensorId << ": " << r.value << '\n';
    return 0;
}
```

### 7.2 컴파일과 실행

VS Code 메뉴 **Terminal > New Terminal**(``Ctrl+Shift+` ``)을 엽니다. WSL에 연결된 창이므로 터미널도 Ubuntu의 bash입니다.

```bash
g++ -std=c++20 -Wall -Wextra -o env_check env_check.cpp
./env_check
```

```text
__cplusplus = 202002
sensor 7: 23.5
```

| 부분 | 뜻 |
|---|---|
| `-std=c++20` | C++20 표준으로 컴파일 |
| `-Wall -Wextra` | 실수일 가능성이 높은 코드에 경고를 켬 |
| `-o env_check` | 실행 파일 이름 |
| `./env_check` | 현재 폴더의 실행 파일을 실행 |

`__cplusplus = 202002`가 나오면 C++20으로 컴파일된 것입니다. 아무 경고 없이 위 두 줄이 나오면 **작성·컴파일·실행 환경이 준비된 것입니다.**

> **표준은 `__cplusplus` 값으로 확인합니다.** `-std=c++20`을 빼고 컴파일해도 이 프로그램은 경고 없이 컴파일되고 `sensor 7: 23.5`도 그대로 나옵니다. g++가 지정 초기화를 C++17 모드에서도 GNU 확장으로 받아 주기 때문입니다. 달라지는 것은 첫 줄뿐이며 `__cplusplus = 201703`(C++17)이 나옵니다.

> 이 프로그램과 두 출력(`-std=c++20`이 있을 때와 없을 때)은 교재 검증 환경(컨테이너 `npu-cpp-check:24.04`, g++ 13.3.0)에서 실행해 확인했습니다(2026-12-27).

---

## 8. VS Code에서 빌드 단축키와 디버거 쓰기 (선택, npu-cpp 8장)

### 8.1 빌드 설정 파일 `tasks.json`

VS Code의 C/C++ 확장이 빌드할 때 쓰는 명령을 정하는 파일입니다. 기본으로 만들어지는 설정에는 `-std=c++20`이 없을 수 있으므로, 직접 만들어 둡니다.

1. 실습 폴더(예: `~/cpp-basics`)에 `.vscode` 폴더를 만들고 그 안에 `tasks.json`을 만듭니다.
2. 다음 내용을 넣고 저장합니다.

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "cppbuild",
      "label": "C/C++: g++ build active file",
      "command": "/usr/bin/g++",
      "args": [
        "-std=c++20",
        "-Wall",
        "-Wextra",
        "-g",
        "${file}",
        "-o",
        "${fileDirname}/${fileBasenameNoExtension}"
      ],
      "options": { "cwd": "${fileDirname}" },
      "problemMatcher": ["$gcc"],
      "group": { "kind": "build", "isDefault": true }
    }
  ]
}
```

- `Ctrl+Shift+B`를 누르면 **지금 열린 파일 하나**를 이 명령으로 빌드합니다. 실행은 터미널에서 `./파일이름`으로 합니다.
- `-g`는 디버거가 소스 줄을 알 수 있게 정보를 넣는 옵션입니다.
- 오류가 나면 **Problems**(`Ctrl+Shift+M`) 창에 목록이 나오고, 누르면 그 줄로 갑니다.

> `.vscode/tasks.json`은 VS Code에서 연 **폴더 맨 위**의 `.vscode`에 있어야 합니다. 장마다 다른 폴더를 열면 그 폴더에 복사합니다. 교육장에서는 강사가 나눠 주는 파일을 씁니다.

### 8.2 디버거로 실행

1. 편집기 오른쪽 위 실행 단추(▷) 옆의 `∨`를 누르고 **Debug C/C++ File**을 고릅니다.
2. 목록이 나오면 **C/C++: g++ build active file**(8.1에서 만든 이름)을 고릅니다.
3. 파일을 빌드한 뒤 gdb로 실행합니다. 중단점(`F9`), 한 줄씩 실행(`F10`), 함수 안으로(`F11`), 계속(`F5`), 멈춤(`Shift+F5`)의 사용법은 npu-cpp 8장에서 배웁니다.

> **확인 필요(초안 메모)**: C/C++ 확장의 판에 따라 **Debug C/C++ File**이 8.1의 작업을 그대로 쓰는지, 같은 이름의 작업을 새로 만드는지가 다를 수 있습니다. 최신 확장으로 확인하고, 다르면 이 절을 고칩니다.

### 8.3 CMake (npu-cpp 7장)

여러 파일로 된 프로젝트는 7장에서 CMake로 빌드합니다. 이 매뉴얼에서는 5절의 `cmake --version` 확인까지만 합니다. CMake용 VS Code 확장(CMake Tools)은 교재 기준에 없으므로 설치하지 않아도 됩니다.

---

## 9. WSL 사용 팁

| 하는 일 | 방법 |
|---|---|
| Ubuntu 터미널 열기 | 시작 메뉴 **Ubuntu 24.04 LTS**, 또는 PowerShell에서 `wsl` |
| WSL 홈 폴더를 Windows 탐색기로 보기 | Ubuntu 터미널에서 `explorer.exe .` |
| Windows의 C 드라이브를 WSL에서 보기 | `/mnt/c/` (예: `/mnt/c/Users/<이름>/Downloads`) |
| 받은 파일을 실습 폴더로 복사 | `cp /mnt/c/Users/<이름>/Downloads/파일 ~/cpp-basics/ch01/` |
| WSL 끄기(메모리 돌려받기) | PowerShell에서 `wsl --shutdown` |
| WSL 메모리 제한 | `%UserProfile%\.wslconfig` (Docker Desktop 매뉴얼 6.1) |
| WSL 비밀번호를 잊었을 때 | PowerShell에서 `wsl -d Ubuntu-24.04 -u root` → `passwd <사용자 이름>` |
| 백업 | PowerShell에서 `wsl --export Ubuntu-24.04 D:\backup\ubuntu2404.tar` |

> 파일 이름과 폴더 이름은 **영문**으로 짓습니다. WSL과 Windows를 오갈 때 한글 이름은 깨지거나 다르게 보일 수 있습니다.

---

## 10. 문제 해결

| 증상 | 원인과 해결 |
|---|---|
| `wsl --install`에서 `0x80370102` 또는 가상화 관련 오류 | BIOS/UEFI에서 CPU 가상화를 켭니다(Docker Desktop 매뉴얼 2.1) |
| `0x8007019e` 또는 "Windows Subsystem for Linux 선택적 구성 요소가 설치되지 않았습니다" | 관리자 PowerShell에서 `wsl --install`(배포판 없이)을 먼저 실행하고 다시 시작한 뒤 3.2를 다시 합니다 |
| `wsl -l -v`에 `Ubuntu`만 있고 `Ubuntu-24.04`가 없다 | 버전 없는 `Ubuntu`는 24.04가 아닐 수 있습니다. 3.2로 `Ubuntu-24.04`를 설치합니다 |
| Ubuntu 터미널에서 `code .`이 `command not found` | Windows에 VS Code를 설치할 때 **PATH에 추가**를 켰는지 확인합니다(VS Code 매뉴얼 3.2). 설치 뒤 `wsl --shutdown`으로 WSL을 다시 시작합니다 |
| VS Code 왼쪽 아래에 `WSL: Ubuntu-24.04`가 없다 | Windows 폴더를 열었습니다. Ubuntu 터미널에서 `cd ~/cpp-basics/ch01` 후 `code .`로 엽니다. 또는 `F1` → **WSL: Connect to WSL using Distro...** → `Ubuntu-24.04` |
| C++20 코드에 빨간 밑줄이 그어진다(컴파일은 됨) | IntelliSense 표준이 C++20이 아닙니다(6.4) |
| `#include errors detected` / `iostream`을 찾지 못한다는 밑줄 | C/C++ 확장이 WSL 쪽에 없거나(6.3), `compilerPath`가 `/usr/bin/g++`가 아닙니다(6.4) |
| `g++: command not found` | 4.2를 실행합니다 |
| `__cplusplus`가 `201703`으로 나온다 | 컴파일 명령에서 `-std=c++20`을 빠뜨렸습니다(g++ 13의 기본은 C++17). 8.1의 `tasks.json`도 확인합니다 |
| `./env_check: Permission denied` | Windows 폴더(`/mnt/c/...`)에서 작업했을 수 있습니다. WSL 홈 폴더로 옮깁니다(6.2) |
| 컴파일이 매우 느리다 | Windows 폴더에서 작업 중입니다. WSL 홈 폴더로 옮깁니다 |
| `sudo apt update`가 실패한다(`Temporary failure resolving`) | 인터넷 연결이나 교육장 네트워크(프록시) 문제입니다. `wsl --shutdown` 뒤 다시 해 보고, 안 되면 강사에게 알립니다 |
| 디버거가 시작되지 않는다(`Unable to start debugging`, gdb 없음) | `sudo apt install -y gdb` |

---

## 11. Mac에서 준비하기

Mac에는 WSL이 없습니다. 교재 기준(Ubuntu 24.04, g++ 13)과 같은 환경을 쓰려면 **컨테이너 방식**을 권합니다(npu-cpp 1.2 "macOS·Linux를 쓰는 학습자").

### 11.1 방법 A: Dev Containers (권장)

1. [Docker Desktop 설치 매뉴얼](docker-desktop.md) 8절로 Docker Desktop을 설치합니다.
2. VS Code에 **Dev Containers**(Microsoft, `ms-vscode-remote.remote-containers`) 확장을 설치합니다.
3. 강사에게 받은 컨테이너 설정 파일(`.devcontainer/` 폴더)을 실습 폴더 맨 위에 둡니다.
4. VS Code에서 실습 폴더를 열고 `Cmd+Shift+P` → **Dev Containers: Reopen in Container**를 고릅니다.
5. 처음에는 이미지를 만드느라 수 분 걸립니다. 왼쪽 아래에 `Dev Container: ...`가 보이면 연결된 것입니다.
6. 컨테이너 안의 터미널에서 5절의 확인과 7절의 컴파일·실행을 그대로 합니다. C/C++ 확장은 컨테이너 쪽에 설치합니다(6.3과 같은 방식).

> 컨테이너는 교재 검증 환경과 같은 x86_64(`linux/amd64`)로 돌아갑니다. **Apple 칩 Mac에서는 에뮬레이션이라 느릴 수 있습니다.**

> **확인 필요(초안 메모)**: 교육생에게 나눠 줄 `.devcontainer/devcontainer.json`(교재 검증용 `courses/npu-cpp/env/Dockerfile`과 같은 구성: Ubuntu 24.04, g++, cmake, make, gdb, `linux/amd64`)을 만들지, 어디에 둘지 정합니다.

### 11.2 방법 B: Homebrew로 g++ 13 설치

```bash
brew install gcc@13
g++-13 --version
```

명령 이름이 `g++`가 아니라 **`g++-13`**입니다. 교재의 `g++ ...` 명령을 `g++-13 ...`으로 바꿔 씁니다. VS Code 설정(6.4)의 `compilerPath`도 `g++-13`의 위치로 바꿉니다(`which g++-13`으로 확인).

> **Mac의 `g++` 명령은 GCC가 아닙니다.** Xcode Command Line Tools가 만든 `g++`는 Apple Clang입니다. `g++ --version`에 `Apple clang`이 보이면 교재 기준과 다른 컴파일러이므로 경고·오류 문구와 일부 결과가 교재와 다를 수 있습니다. 디버거도 gdb 대신 lldb를 쓰게 되어 8장과 화면이 다릅니다.

### 11.3 Mac에서 다른 점

| 항목 | Windows(WSL) | Mac |
|---|---|---|
| 명령 팔레트 | `Ctrl+Shift+P` / `F1` | `Cmd+Shift+P` / `F1` |
| 빌드 단축키 | `Ctrl+Shift+B` | `Cmd+Shift+B` |
| 원격 표시(왼쪽 아래) | `WSL: Ubuntu-24.04` | `Dev Container: ...` (방법 A) |
| 실습 폴더 | `~/cpp-basics` (WSL 안) | `~/cpp-basics` |

---

## 12. Ubuntu Linux에서 준비하기

Linux PC에는 WSL이 필요 없습니다. VS Code와 컴파일러를 같은 PC에 바로 설치합니다.

### 12.1 Ubuntu 24.04

4절의 명령을 그대로 실행하면 g++ 13, CMake 3.28, gdb가 설치됩니다.

```bash
sudo apt update
sudo apt install -y build-essential cmake gdb
```

VS Code는 [VS Code 설치 매뉴얼](vscode.md) 11절대로 설치하고, **C/C++**(Microsoft) 확장만 설치합니다(WSL 확장은 필요 없음). 6.4의 설정은 **Preferences: Open User Settings (JSON)**에 넣습니다.

### 12.2 Ubuntu 22.04 등 다른 판

Ubuntu 22.04의 기본 g++는 **11**이라 교재 기준(13)과 다릅니다. 둘 중 하나를 씁니다.

- **컨테이너 방식**: 11.1과 같이 Docker Engine(Docker Desktop 매뉴얼 9절)과 Dev Containers 확장을 씁니다. 교재 기준과 똑같은 환경이 됩니다(권장).
- **g++ 13 직접 설치**: 배포판 저장소나 추가 저장소에서 g++ 13을 설치하고, `g++-13 -dumpfullversion`의 앞자리가 `13`인지 확인합니다. 명령 이름은 `g++-13`이 됩니다.

> **확인 필요(초안 메모)**: Ubuntu 22.04에서 g++ 13을 설치하는 방법(추가 저장소 이름과 명령)을 정해 적을지 결정합니다. 지금은 컨테이너 방식을 권장으로 둡니다.

---

## 13. 강사용 점검표 (npu-cpp 첫날)

- [ ] `wsl -l -v`에 `Ubuntu-24.04`, `VERSION 2`가 있고 기본 배포판(`*`)이다
- [ ] 교육생이 Linux 사용자 비밀번호를 알고 있다(`sudo` 사용)
- [ ] `g++ -dumpfullversion`의 앞자리가 `13`, `cmake --version`이 `3.28`, `gdb --version`이 나온다
- [ ] Ubuntu 터미널에서 `code .`로 열었을 때 왼쪽 아래에 `WSL: Ubuntu-24.04`가 보인다
- [ ] C/C++ 확장이 **WSL 쪽**에 설치되어 있다
- [ ] IntelliSense 표준이 `c++20`이다
- [ ] 7절의 `env_check.cpp`가 `__cplusplus = 202002`를 출력한다
- [ ] (8장 전) `tasks.json`에 `-std=c++20`과 `-g`가 있고, **Debug C/C++ File**로 중단점에서 멈춘다
- [ ] 실습 파일을 WSL 홈 폴더에 두도록 안내했다

---

## 초안 메모 (배포 전 정리)

1. 7.1: `env_check.cpp`는 교재 검증 환경(g++ 13.3.0)에서 실행해 확인했다(2026-12-27). 교육장 PC의 WSL에서도 같은 출력이 나오는지 확인한다.
2. 8.2: 최신 C/C++ 확장에서 **Debug C/C++ File**이 8.1의 `tasks.json` 작업을 쓰는지 확인한다.
3. 11.1: Mac·Linux 학습자에게 나눠 줄 `.devcontainer` 설정을 만들지, 어디에 둘지 정한다(npu-cpp 1.2는 "강사에게 받는다"고 적음).
4. 12.2: Ubuntu 22.04에서 g++ 13 설치 방법을 적을지 정한다.
5. 3.2: 최신 Windows에서 `wsl --install -d Ubuntu-24.04`의 화면과 다시 시작 여부를 확인하고 캡처를 넣는다.
6. 메뉴 이름 표기: VS Code 메뉴와 명령은 영어 이름으로 적기로 했다(2026-12-27, VS Code 매뉴얼 4.1과 같음). npu-cpp 1장·8장 본문도 영어로 고쳤다(2026-12-27).
