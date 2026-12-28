# Docker Desktop 설치 매뉴얼 (초안)

- 대상: 교육생, 강사
- 기준 운영체제: Windows 10 22H2 / Windows 11 (x86-64). Mac은 8절, Ubuntu Linux는 9절에서 설명합니다.
- 함께 보는 문서: [Git과 GitHub 기본 사용 매뉴얼](git-github.md), [Miniconda 기반 Python 가상 환경 구축 매뉴얼](miniconda-python.md)
- 작성일: 2026-12-27 (초안)

---

## 1. 이 매뉴얼에서 하는 일

이 매뉴얼을 마치면 다음이 준비됩니다.

1. WSL2 설치 또는 업데이트(Windows)
2. Docker Desktop 설치와 첫 실행
3. 시험 컨테이너(`hello-world`)로 설치 확인
4. 메모리·디스크 설정과 매일 켜고 끄는 순서

컨테이너를 만들고 쓰는 방법(이미지, 컨테이너, 볼륨)은 각 교재에서 배웁니다. 이 매뉴얼은 **설치와 점검**까지만 다룹니다.

### 이 과정에서 Docker를 쓰는 곳

| 교재 | 쓰는 것 | 자세한 안내 |
|---|---|---|
| 데이터베이스 (npu-db) | Oracle Database 21c XE 컨테이너 `oracle-xe`, 볼륨 `oracle_xe_data` | npu-db 1.2 |
| 엣지 웹 서비스 (npu-web) | npu-db와 같은 `oracle-xe` 컨테이너(백엔드 서버의 데이터베이스) | npu-web 스타일 가이드, 5장 |
| C++ (npu-cpp) | Mac·Linux 학습자가 쓰는 Ubuntu 24.04 개발 컨테이너(VS Code Dev Containers). Windows 학습자는 WSL2 Ubuntu를 쓰므로 Docker가 필요 없음 | npu-cpp 1.2 |

> **교육장 PC에는 Docker Desktop과 Oracle 이미지가 미리 준비되어 있습니다**(npu-db "시작하기 전에"). 이 매뉴얼은 자기 PC에 직접 설치하는 교육생과 교육장 PC를 준비하는 강사를 위한 것입니다.

---

## 2. 설치 전에 확인할 것

| 항목 | 기준 |
|---|---|
| 운영체제 | Windows 10 22H2(빌드 19045) 이상 또는 Windows 11 23H2 이상, 64비트(x86-64). 버전은 `Win + R` → `winver`로 확인 |
| Windows 에디션 | Pro, Enterprise, Education. Home은 3절의 메모를 봅니다 |
| 메모리 | 최소 8GB, **권장 16GB**(Oracle 컨테이너 + VS Code + 브라우저를 함께 켜기 때문) |
| 디스크 여유 공간 | Docker Desktop 약 3GB + Oracle 이미지 약 15GB + 볼륨 약 5GB. **30GB 이상** 권장 |
| CPU 가상화 | 켜져 있어야 함(2.1) |
| 관리자 권한 | 설치할 때 필요 |
| 인터넷 | 설치와 이미지 내려받기에 필요(이미지 파일을 강사에게 받으면 내려받기는 없음) |

> **확인 필요(초안 메모)**: npu-db 1.2는 "Home은 공식 문서의 조건 목록에 없으므로 강사에게 묻는다"고 적었습니다. Docker 공식 문서의 Windows 조건(WSL 2 방식)에서 Home이 지금 어떻게 적혀 있는지 배포 전에 확인하고, npu-db 1.2와 이 매뉴얼을 같은 기준으로 맞춥니다.

### 2.1 CPU 가상화가 켜져 있는지 확인

1. `Ctrl + Shift + Esc`로 **작업 관리자**를 엽니다.
2. **성능** 탭 → **CPU**를 누릅니다.
3. 오른쪽 아래 **가상화: 사용**이면 됩니다.

**사용 안 함**이면 PC를 다시 시작하면서 BIOS/UEFI 설정 화면에 들어가 가상화를 켭니다. 항목 이름은 제조사마다 다릅니다(Intel: `Intel Virtualization Technology`, `VT-x` / AMD: `SVM Mode`, `AMD-V`). 설정 화면에 들어가는 키(F2, Del, F10 등)도 제조사마다 다르므로, 모르겠으면 강사에게 묻습니다.

---

## 3. WSL2 준비하기

Docker Desktop은 Windows에서 **WSL2**(Windows Subsystem for Linux 2) 위에서 컨테이너를 실행합니다. npu-cpp에서 WSL2 Ubuntu를 이미 설치했다면 업데이트만 합니다.

### 3.1 WSL이 이미 있는지 확인

**관리자 권한으로** PowerShell을 엽니다(시작 메뉴에서 PowerShell을 마우스 오른쪽 단추로 누르고 **관리자 권한으로 실행**).

```console
wsl --status
```

- 기본 버전이 `2`로 나오면 3.3으로 갑니다.
- 명령을 찾지 못하거나 WSL이 설치되지 않았다고 나오면 3.2로 갑니다.

### 3.2 WSL 설치 (처음인 PC)

```console
wsl --install
```

끝나면 **PC를 다시 시작합니다.** 다시 시작한 뒤 Ubuntu 설치 창이 뜨면 Linux 사용자 이름과 비밀번호를 정합니다(npu-cpp에서도 씀). Docker Desktop만 쓸 때는 이 창을 닫아도 됩니다.

### 3.3 WSL 업데이트

```console
wsl --update
wsl --status
```

> **메모(Windows Home)**: Home에는 Hyper-V가 없으므로 WSL2 방식으로만 설치할 수 있습니다. 이 과정의 설치 방법은 원래 WSL2 방식이므로 순서는 같습니다. 다만 2절의 확인 필요 항목이 정리될 때까지 Home PC는 강사와 먼저 확인합니다.

---

## 4. Windows에 Docker Desktop 설치하기

### 4.1 설치 파일 내려받기

1. Docker 공식 문서의 Windows 설치 페이지(<https://docs.docker.com/desktop/setup/install/windows-install/>)를 엽니다.
2. **Docker Desktop for Windows - x86_64**를 내려받습니다(`Docker Desktop Installer.exe`).

### 4.2 설치 프로그램 실행

1. `Docker Desktop Installer.exe`를 두 번 클릭합니다. 사용자 계정 컨트롤 창이 뜨면 **예**를 누릅니다.
2. Configuration 화면에서 다음과 같이 고릅니다.

| 옵션 | 선택 | 이유 |
|---|---|---|
| Use WSL 2 instead of Hyper-V (recommended) | **켬** | 이 과정의 기준 방식입니다. Home에는 이 방식만 있어 이 옵션이 보이지 않을 수 있습니다 |
| Add shortcut to desktop | 원하는 대로 | |

3. 설치가 끝나면 **Close and log out** 또는 **Close and restart**가 나옵니다. 누르면 로그아웃이나 다시 시작을 하므로, **열려 있는 파일을 먼저 저장합니다.**

> **확인 필요(초안 메모)**: 설치 화면의 옵션 이름은 Docker Desktop 판마다 바뀝니다. 배포 전에 최신 설치 파일로 다시 확인하고 캡처를 넣습니다.

### 4.3 첫 실행

1. 시작 메뉴에서 **Docker Desktop**을 실행합니다.
2. **Docker Subscription Service Agreement**가 나오면 읽고 **Accept**를 누릅니다.
   - Docker Desktop은 개인 사용, 교육, 비상업 오픈 소스, 작은 회사(직원 250명 미만이고 연 매출 1,000만 달러 미만)에서 무료입니다. 그보다 큰 기업과 정부 기관의 업무에는 유료 구독이 필요합니다.
3. 로그인(Sign in)이나 설문 화면이 나오면 **Skip** 또는 **Continue without signing in**으로 건너뛰어도 됩니다. 이 과정은 Docker 계정 없이 씁니다.
4. 왼쪽 아래(또는 아래쪽 상태 표시줄)에 **Engine running**(초록색)이 나올 때까지 기다립니다. 처음에는 1~2분 걸릴 수 있습니다.

> **확인 필요(교육 기관)**: 교육 기관이 위의 무료 조건(교육 목적, 또는 회사 규모)에 해당하는지 확인합니다. 해당하지 않으면 유료 구독을 준비하거나, 교육장 PC에서는 다른 방법을 정해야 합니다.

---

## 5. 설치 확인

**새로 연** PowerShell(관리자 권한은 필요 없음)에서 실행합니다. npu-db의 Docker 명령은 모두 PowerShell에서 실행합니다. WSL의 Ubuntu 터미널이 아닙니다.

### 5.1 버전 확인

```console
docker version
```

```text
Client:
 Version:           2x.x.x
 ...
Server: Docker Desktop 4.x.x (xxxxxx)
 Engine:
  Version:          2x.x.x
 ...
```

**`Client`와 `Server` 두 부분이 모두 나오면** Docker Desktop이 실행 중이고 명령이 연결된 것입니다. `Server` 부분에 오류가 나오면 Docker Desktop이 아직 시작 중이거나 꺼져 있는 것입니다(10절).

### 5.2 시험 컨테이너 실행

```console
docker run --rm hello-world
```

```text
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
...
Hello from Docker!
This message shows that your installation appears to be working correctly.
...
```

`Hello from Docker!`가 나오면 설치가 끝났습니다. `--rm`은 실행이 끝난 컨테이너를 바로 지우는 옵션입니다. 인터넷이 막힌 교육장이라면 이 단계는 강사가 안내하는 이미지로 대신합니다.

### 5.3 교재 이미지 준비 (npu-db, npu-web)

Oracle 이미지 준비와 컨테이너 만들기는 **npu-db 1.2를 따릅니다.** 강사에게 이미지 파일을 받았으면 `docker load`, 아니면 `docker pull`(약 3.75GB 내려받기)을 씁니다. 여기서는 명령만 적습니다.

```console
docker load -i C:\npu-db\oracle-xe.tar
```

```console
docker pull container-registry.oracle.com/database/express:21.3.0-xe
```

둘 중 하나만 실행합니다.

---

## 6. 설정 (권장)

Docker Desktop 오른쪽 위의 톱니바퀴(**Settings**)에서 바꿉니다. 바꾼 뒤 **Apply & restart**를 누릅니다.

| 위치 | 항목 | 권장 | 이유 |
|---|---|---|---|
| General | Start Docker Desktop when you sign in to your computer | **끔** | 켜 두면 수업이 없는 날에도 메모리를 씁니다. 수업 때만 켭니다 |
| General | Use the WSL 2 based engine | 켬(기본값) | |
| Resources > Advanced | Disk image location | C 드라이브가 부족하면 다른 드라이브로 옮김 | 이미지와 볼륨이 모두 이 안에 저장됩니다 |

### 6.1 메모리 사용량 제한 (메모리 8GB PC)

WSL2 방식에서는 Docker Desktop 화면에서 메모리를 정하지 않고, WSL 설정 파일로 정합니다. 메모리가 8GB인 PC에서 컨테이너를 켜면 PC 전체가 느려질 때 씁니다.

1. 파일 탐색기 주소 창에 `%UserProfile%`을 입력해 사용자 폴더를 엽니다.
2. 그 폴더에 `.wslconfig` 파일을 만들고 다음 내용을 넣어 저장합니다(메모장에서 "파일 형식: 모든 파일"로 저장해 `.txt`가 붙지 않게 합니다).

```ini
[wsl2]
memory=4GB
```

3. PowerShell에서 `wsl --shutdown`을 실행하고 Docker Desktop을 다시 켭니다.

> Oracle 21c XE는 메모리를 2GB까지 쓰므로 4GB보다 작게 정하지 않습니다. 메모리가 16GB 이상이면 이 설정은 하지 않아도 됩니다.

---

## 7. 매일 쓰는 순서

**PC를 켜도 컨테이너는 자동으로 켜지지 않습니다**(6절에서 자동 시작을 껐을 때).

| 언제 | 할 일 | 명령 |
|---|---|---|
| 시작할 때 | Docker Desktop을 실행하고 **Engine running**을 기다립니다 | 시작 메뉴 |
| | 교재 컨테이너를 켭니다 | `docker start oracle-xe` |
| | 상태를 확인합니다 | `docker ps` |
| 끝낼 때 | 컨테이너를 중지합니다 | `docker stop -t 60 oracle-xe` |
| | Docker Desktop을 끝냅니다 | 작업 표시줄 오른쪽의 고래 아이콘 → **Quit Docker Desktop** |

창의 X 단추를 눌러도 Docker Desktop은 뒤에서 계속 실행됩니다. 메모리를 돌려받으려면 **Quit Docker Desktop**으로 끝냅니다.

### 7.1 자주 쓰는 명령

| 하는 일 | 명령 |
|---|---|
| 이미지 목록 | `docker images` |
| 실행 중인 컨테이너 / 모든 컨테이너 | `docker ps` / `docker ps -a` |
| 컨테이너 켜기 / 끄기 | `docker start <이름>` / `docker stop <이름>` |
| 컨테이너 로그 | `docker logs <이름>` |
| 볼륨 목록 | `docker volume ls` |
| 디스크 사용량 | `docker system df` |

> **지우는 명령은 교재의 안내가 있을 때만 씁니다.** `docker rm`(컨테이너), `docker volume rm`(볼륨, **데이터가 사라짐**), `docker system prune`(쓰지 않는 것 일괄 삭제)은 되돌릴 수 없습니다. 무엇이 지워지는지는 npu-db 1.2 단계 5에서 배웁니다.

---

## 8. Mac에서 설치하기

### 8.1 칩 종류 확인

 메뉴 → **이 Mac에 관하여**에서 칩을 확인합니다.

- **Apple 칩(M1~M4 등)**: Docker Desktop for Mac **Apple Silicon**
- **Intel**: Docker Desktop for Mac **Intel chip**

### 8.2 설치

1. Docker 공식 문서의 Mac 설치 페이지(<https://docs.docker.com/desktop/setup/install/mac-install/>)에서 칩에 맞는 `Docker.dmg`를 내려받습니다.
2. `Docker.dmg`를 열고 **Docker** 아이콘을 **Applications** 폴더로 끌어 놓습니다.
3. **응용 프로그램**에서 **Docker**를 실행합니다. 권한을 묻는 창이 나오면 Mac 로그인 비밀번호를 입력합니다.
4. 이후 4.3(약관, 로그인 건너뛰기)과 5절(설치 확인)은 **터미널**에서 같은 명령으로 합니다.

WSL2와 `.wslconfig`는 Mac에 없습니다. 메모리와 디스크는 Docker Desktop **Settings > Resources**에서 바로 정합니다.

### 8.3 Mac에서 주의할 점

| 항목 | 내용 |
|---|---|
| Apple 칩 + x86 이미지 | 이 과정의 이미지는 x86-64(`linux/amd64`) 기준입니다. Apple 칩 Mac은 에뮬레이션(Rosetta)으로 실행하므로 느리고, 실행되지 않는 이미지도 있습니다. 처음 물으면 Rosetta 설치를 허용합니다 |
| Oracle 21c XE (npu-db, npu-web) | Oracle 21c XE 이미지는 x86-64용입니다. **Apple 칩 Mac에서는 실행을 보장할 수 없으므로** 수업 전에 강사와 확인합니다(교육장 PC나 예비 PC 사용) |
| npu-cpp 개발 컨테이너 | `--platform linux/amd64`로 실행하는 x86-64 컨테이너입니다(npu-cpp 스타일 가이드). Apple 칩에서는 느릴 수 있습니다 |
| 명령을 실행하는 곳 | 터미널(zsh). 경로 예: `~/npu-db/oracle-xe.tar` |

> **확인 필요(초안 메모)**: Apple 칩 Mac에서 `container-registry.oracle.com/database/express:21.3.0-xe`가 Rosetta로 실행되는지 시험하지 않았습니다. 시험 결과에 따라 위 표를 고칩니다. Oracle의 후속 제품(AI Database Free)에는 ARM용 이미지가 있으나, 교재 기준은 21c XE입니다(npu-db 1.5).

---

## 9. Ubuntu Linux에서 설치하기

Linux에서는 컨테이너가 운영체제 위에서 바로 돌기 때문에, Docker Desktop 대신 **Docker Engine**을 설치하는 것을 권합니다. 명령(`docker run`, `docker ps` 등)은 Windows·Mac과 같습니다. Ubuntu 22.04·24.04(x86-64) 기준입니다.

> Docker Desktop for Linux도 있지만, 가상 머신 안에서 실행되어 메모리를 더 쓰고 KVM 가상화가 필요합니다. 화면(GUI)이 꼭 필요할 때만 씁니다.

### 9.1 Docker Engine 설치 (Docker 공식 apt 저장소)

Ubuntu 기본 저장소의 `docker.io` 패키지가 아니라 Docker의 공식 저장소를 씁니다. 터미널에서 한 줄씩 실행합니다.

```bash
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

> **확인 필요(초안 메모)**: Docker 공식 문서의 Ubuntu 설치 명령은 바뀔 수 있습니다(<https://docs.docker.com/engine/install/ubuntu/>). 배포 전에 문서의 최신 명령과 맞춥니다.

### 9.2 sudo 없이 쓰기

```bash
sudo usermod -aG docker $USER
```

**로그아웃했다가 다시 로그인**한 뒤 `docker run --rm hello-world`로 확인합니다(5.2와 같은 결과).

> `docker` 그룹에 든 사용자는 사실상 관리자(root) 권한을 가집니다. 개인 PC에서만 이렇게 하고, **교육장 공용 서버나 장비에서는 하지 않습니다.**

### 9.3 Ubuntu에서 다른 점

- Docker Engine은 PC를 켜면 자동으로 시작됩니다. 끄려면 `sudo systemctl disable --now docker docker.socket`, 다시 켜려면 `sudo systemctl enable --now docker`.
- 메모리 제한은 WSL 설정이 아니라 컨테이너마다 정합니다(예: `docker run --memory 4g ...`). 교재에서 따로 안내하지 않으면 정하지 않습니다.
- WSL2 Ubuntu 안에는 Docker Engine을 따로 설치하지 않습니다. Windows의 Docker Desktop이 WSL 안에서도 `docker` 명령을 쓸 수 있게 해 줍니다(Settings > Resources > WSL integration).
- DX-M1 장비와 교육장 컴파일 서버(npu-deepx)에는 교육생이 Docker를 설치하지 않습니다.

---

## 10. 문제 해결

| 증상 | 원인과 해결 |
|---|---|
| 설치 중이나 시작할 때 "WSL 2 installation is incomplete", "WSL update required" | 3.3의 `wsl --update`를 관리자 PowerShell에서 실행하고 PC를 다시 시작합니다 |
| "Virtualization support not detected" / 가상화가 필요하다는 오류 | 2.1대로 BIOS/UEFI에서 가상화를 켭니다 |
| Docker Desktop이 **Starting...**에서 오래 멈춘다 | 고래 아이콘 → **Quit**, PowerShell에서 `wsl --shutdown`, Docker Desktop을 다시 켭니다. 그래도 안 되면 PC를 다시 시작합니다 |
| `docker`를 찾을 수 없다(`'docker' is not recognized...`) | 설치 전에 열어 둔 창입니다. PowerShell과 VS Code를 닫고 다시 엽니다. 설치 직후라면 로그아웃·다시 시작을 했는지 확인합니다 |
| `docker version`의 Server 부분에 `error during connect` / `cannot find the file specified` | Docker Desktop이 꺼져 있거나 시작 중입니다. **Engine running**을 확인한 뒤 다시 실행합니다 |
| `docker run`에서 `port is already allocated` / `bind: address already in use` | 같은 포트(예: 1521)를 다른 컨테이너나 프로그램이 쓰고 있습니다. `docker ps -a`로 같은 포트의 컨테이너가 있는지 보고, 있으면 그것을 씁니다. 없으면 강사에게 알립니다 |
| `docker run`에서 이름 충돌(`The container name "/oracle-xe" is already in use`) | 이미 만든 컨테이너입니다. `docker run`은 처음 한 번만, 다음부터는 `docker start oracle-xe`(npu-db 1.2 단계 4) |
| 이미지 내려받기(`pull`)가 시간 초과·인증서 오류 | 교육장 네트워크(프록시·방화벽) 문제일 수 있습니다. 강사에게 이미지 파일을 받아 `docker load`로 씁니다 |
| C 드라이브가 가득 찼다 | `docker system df`로 크기를 보고 강사와 정리할 것을 정합니다. 6절의 Disk image location으로 다른 드라이브로 옮길 수 있습니다 |
| 컨테이너를 켜면 PC가 매우 느려진다 | 6.1의 메모리 제한을 쓰고, 쓰지 않는 프로그램과 브라우저 탭을 닫습니다 |
| (Ubuntu) `permission denied while trying to connect to the Docker daemon socket` | 9.2의 그룹 추가 후 **다시 로그인**하지 않았습니다 |

막히면 오래 붙잡지 말고 강사에게 **예비 PC**를 요청합니다. 교재의 목표는 설치가 아니라 그 다음의 실습입니다.

---

## 11. 지우기 (수업이 끝난 뒤)

1. 남길 데이터가 있으면 먼저 강사의 안내로 백업합니다. 볼륨의 데이터는 Docker Desktop을 지우면 함께 사라집니다.
2. Windows **설정 > 앱 > 설치된 앱**에서 **Docker Desktop**을 제거합니다.
3. WSL의 Ubuntu는 npu-cpp에서 쓰므로 함께 지우지 않습니다.

Mac은 Docker Desktop의 **Troubleshoot(벌레 아이콘) > Uninstall**, Ubuntu는 `sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin` 후 `/var/lib/docker`를 지웁니다.

---

## 12. 강사용 점검표

- [ ] 교육 기관이 Docker Desktop 무료 조건에 해당하는지 확인했다(4.3)
- [ ] 모든 PC에서 작업 관리자의 **가상화: 사용**을 확인했다
- [ ] `wsl --status`의 기본 버전이 2다
- [ ] `docker version`에 Client와 Server가 모두 나온다
- [ ] `docker run --rm hello-world`가 `Hello from Docker!`를 출력했다(또는 교육장 이미지로 대신 확인)
- [ ] `docker images`에 `container-registry.oracle.com/database/express:21.3.0-xe`가 있다(npu-db, npu-web)
- [ ] 메모리 8GB PC에는 `.wslconfig`의 메모리 제한을 넣었다
- [ ] 자동 시작을 껐고, 교육생에게 **Quit Docker Desktop**으로 끝내는 법을 안내했다
- [ ] 예비 PC를 준비했다

---

## 초안 메모 (배포 전 정리)

1. 2절·3.3: Docker 공식 문서에서 Windows Home 지원 여부를 확인하고, npu-db 1.2의 "자기 PC에 설치하는 경우" 표와 같은 기준으로 맞춘다(npu-db를 고치면 /write-chapter).
2. 4.2: 최신 Docker Desktop 설치 파일로 설치 화면과 옵션 이름을 다시 확인하고 캡처를 넣는다.
3. 4.3: 교육 기관이 Docker Desktop의 무료 사용 조건에 해당하는지 확인한다.
4. 8.3: Apple 칩 Mac에서 Oracle 21c XE 이미지가 실행되는지 시험한다.
5. 9.1: Docker 공식 문서의 Ubuntu 설치 명령과 맞춘다.
6. 5.2: 교육장 네트워크에서 Docker Hub(`hello-world`)와 Oracle Container Registry에 접속할 수 있는지 확인한다.
