# Windows에서 Linux 컴퓨터로 SSH 접속하기 (초안)

- 대상: 교육생, 강사
- 접속하는 쪽(클라이언트): Windows 10 22H2 / Windows 11 (x86-64)의 PowerShell. Mac과 Ubuntu Linux에서 접속하는 방법은 10절에서 설명합니다.
- 접속받는 쪽(서버): Ubuntu 24.04 같은 Linux 컴퓨터(실습 서버, 장비 등)
- 함께 보는 문서: [VS Code 설치와 기본 사용 매뉴얼](vscode.md) 9절(Remote - SSH)
- 작성일: 2026-12-28 (초안)

---

## 1. 이 매뉴얼에서 하는 일

이 매뉴얼을 마치면 다음을 할 수 있습니다.

1. Windows의 SSH 프로그램과 Linux 컴퓨터의 SSH 서버 확인하기
2. 비밀번호로 처음 접속하기
3. `ssh-keygen`으로 SSH 키를 만들기
4. 공개 키를 Linux 컴퓨터에 복사해 비밀번호 없이 접속하기
5. `.ssh/config`에 원격 컴퓨터의 별칭을 적어 `ssh <별칭>` 한 줄로 접속하기
6. 파일 옮기기(`scp`)와 VS Code Remote - SSH 연결

### 전체 흐름

```text
[Windows 노트북]                                  [Linux 컴퓨터]
 PowerShell                                       SSH 서버(sshd)
  1) ssh 사용자@주소  ── 비밀번호 ──────────────▶  접속 확인
  2) ssh-keygen      → 개인 키 + 공개 키 생성
  3) 공개 키 복사    ──────────────────────────▶  ~/.ssh/authorized_keys 에 등록
  4) .ssh/config 에 별칭 작성
  5) ssh 별칭        ── 키로 로그인 ─────────────▶  접속
```

---

## 2. 용어

| 용어 | 뜻 |
|---|---|
| SSH | 다른 컴퓨터에 네트워크로 접속해 명령을 실행하는 방법(원격 접속). 주고받는 내용은 암호화됩니다 |
| 클라이언트 / 서버 | 접속하는 쪽(Windows 노트북) / 접속받는 쪽(Linux 컴퓨터). 서버에서는 `sshd`라는 프로그램이 접속을 기다립니다 |
| 호스트 키 | 서버가 "내가 그 컴퓨터가 맞다"고 증명하는 키. 처음 접속할 때 노트북의 `known_hosts` 파일에 저장됩니다 |
| SSH 키(키 쌍) | 짝을 이루는 파일 두 개. **개인 키**(`id_ed25519`)는 노트북에만 두고, **공개 키**(`id_ed25519.pub`)만 서버에 등록합니다 |
| `authorized_keys` | 서버 쪽 `~/.ssh/authorized_keys`. 이 계정에 로그인해도 되는 공개 키 목록입니다 |
| 암호 구문(passphrase) | 개인 키 파일을 한 번 더 잠그는 비밀번호. 비워 둘 수도 있습니다 |
| 별칭(`Host`) | `.ssh/config`에 적어 두는 접속 이름. 주소·계정·키를 한 이름으로 묶습니다 |

> 개인 키는 비밀번호와 같습니다. 메일·메신저로 보내거나 저장소에 올리지 않습니다. 서버에 복사하는 것은 언제나 **공개 키(`.pub`)** 입니다.

---

## 3. 준비하기

### 3.1 Windows: SSH 프로그램 확인

Windows 10(1809 이후)과 Windows 11에는 OpenSSH 클라이언트가 기본으로 들어 있습니다. PowerShell을 열고 확인합니다.

```powershell
ssh -V
```

다음과 비슷하게 나오면 됩니다.

```text
OpenSSH_for_Windows_9.5p2, LibreSSL 3.8.2
```

`ssh` 명령을 찾을 수 없다고 나오면 OpenSSH 클라이언트를 켭니다.

1. **설정 > 시스템 > 선택적 기능**(Windows 10은 **설정 > 앱 > 선택적 기능**)을 엽니다.
2. **기능 보기**(기능 추가)에서 **OpenSSH 클라이언트**를 찾아 설치합니다.
3. PowerShell을 새로 열고 `ssh -V`를 다시 실행합니다.

> **Git을 설치한 PC**: Git for Windows도 자기 `ssh`를 함께 설치합니다. PowerShell에서 `ssh`를 치면 Windows의 것이 실행되고, Git의 것은 Git Bash 창과 `git` 명령(push, pull)이 씁니다. 두 프로그램은 같은 `C:\Users\<이름>\.ssh` 폴더의 키, `config` 별칭, `known_hosts`를 함께 쓰므로 어느 쪽으로 만들고 등록해도 됩니다. 다만 암호 구문을 기억해 두는 ssh-agent는 따로 돌기 때문에, 암호 구문을 넣은 키는 Git Bash에서 다시 물을 수 있습니다. 이 매뉴얼은 PowerShell을 기준으로 합니다.

### 3.2 Linux 컴퓨터: SSH 서버 확인

Linux 컴퓨터의 터미널에서 합니다. 실습 서버나 장비처럼 강사가 준비한 컴퓨터라면 이 절은 이미 되어 있으므로 건너뛰고, 강사에게 **주소**와 **사용자 이름**만 받습니다.

1. SSH 서버를 설치하고 켭니다. `sudo`는 관리자 권한으로 실행한다는 뜻이며, 비밀번호를 칠 때 화면에 아무것도 나오지 않는 것이 정상입니다.

   ```bash
   sudo apt update
   sudo apt install openssh-server
   sudo systemctl enable --now ssh
   ```

2. 서버가 접속을 기다리는지 확인합니다. `active`가 보이면 됩니다(`q`로 빠져나옵니다).

   ```bash
   systemctl status ssh
   ```

3. 이 컴퓨터의 주소와 사용자 이름을 확인해 적어 둡니다.

   ```bash
   hostname -I
   whoami
   ```

   `hostname -I`가 여러 주소를 보여 주면 노트북과 같은 네트워크의 주소(예: `192.168.0.10`)를 씁니다.

4. 방화벽(`ufw`)을 켜 두었다면 SSH를 허용합니다. `sudo ufw status`가 `inactive`이면 할 필요 없습니다.

   ```bash
   sudo ufw allow OpenSSH
   ```

이 매뉴얼의 예에서는 Linux 컴퓨터의 주소를 `192.168.0.10`, 사용자 이름을 `student`로 씁니다. 실제로는 3번에서 확인한 값으로 바꿉니다.

---

## 4. 비밀번호로 처음 접속하기

Windows의 PowerShell에서 `ssh 사용자@주소` 형식으로 접속합니다.

```powershell
ssh student@192.168.0.10
```

처음 접속하면 서버의 호스트 키를 믿을지 묻습니다.

```text
The authenticity of host '192.168.0.10 (192.168.0.10)' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

1. 강사가 알려 준 컴퓨터가 맞으면 `yes`를 입력합니다. `y`만 입력하면 다시 묻습니다. 호스트 키는 `C:\Users\<이름>\.ssh\known_hosts`에 저장되고, 다음부터는 묻지 않습니다.
2. Linux 사용자의 비밀번호를 입력합니다. 화면에 아무것도 나오지 않는 것이 정상입니다.
3. 프롬프트가 `student@<컴퓨터 이름>:~$`처럼 바뀌면 Linux 컴퓨터에 들어온 것입니다. 이제부터 입력하는 명령은 Linux 컴퓨터에서 실행됩니다.
4. `exit`를 입력해 노트북으로 돌아옵니다.

> 지금 명령을 어느 컴퓨터에 치고 있는지 늘 프롬프트로 확인합니다. PowerShell은 `PS C:\Users\<이름>>`, Linux는 `사용자@컴퓨터:~$` 모양입니다.

---

## 5. SSH 키 만들기 (`ssh-keygen`)

비밀번호 대신 키로 로그인하면 매번 비밀번호를 치지 않아도 되고, VS Code Remote - SSH도 편해집니다. **노트북(PowerShell)** 에서 실행합니다.

```powershell
ssh-keygen -t ed25519 -C "npu-laptop"
```

- `-t ed25519`: 키의 종류입니다. 짧고 안전한 Ed25519를 씁니다.
- `-C "npu-laptop"`: 키에 붙이는 메모입니다. 서버의 `authorized_keys`에서 어느 노트북의 키인지 알아보는 데 씁니다. 원하는 이름으로 바꿉니다.

실행하면 세 가지를 묻습니다.

```text
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\<이름>/.ssh/id_ed25519):
Enter passphrase for "C:\Users\<이름>/.ssh/id_ed25519" (empty for no passphrase):
Enter same passphrase again:
```

1. 저장 위치는 **Enter**를 눌러 기본값으로 둡니다.
   - `already exists. Overwrite (y/n)?`가 나오면 이미 키가 있는 것입니다. **`n`** 을 입력하고 있던 키를 씁니다. 덮어쓰면 그 키를 등록해 둔 다른 서버에 들어갈 수 없게 됩니다.
2. 암호 구문을 두 번 입력합니다. 비워 두려면 Enter를 두 번 누릅니다.
   - 개인 PC: 암호 구문을 넣기를 권합니다. 접속할 때 암호 구문을 묻습니다.
   - 교육장 공용 PC: 강사의 안내를 따릅니다. 수업이 끝나면 키를 지웁니다(11절).

만들어진 파일을 확인합니다.

```powershell
dir $env:USERPROFILE\.ssh
```

`id_ed25519`(개인 키)와 `id_ed25519.pub`(공개 키)가 보이면 됩니다. 공개 키의 내용은 한 줄입니다.

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub
```

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... npu-laptop
```

---

## 6. 공개 키를 Linux 컴퓨터에 복사하기

Mac·Linux에는 공개 키를 한 번에 등록하는 `ssh-copy-id` 명령이 있지만, Windows에는 없습니다. 아래 두 방법 가운데 하나를 씁니다. 어느 쪽이든 이 단계에서는 아직 **비밀번호**를 한 번 입력합니다.

### 6.1 방법 A: 한 줄로 등록하기 (권장)

**노트북(PowerShell)** 에서 실행합니다. 공개 키 내용을 SSH로 보내, 서버의 `~/.ssh/authorized_keys` 끝에 덧붙입니다.

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh student@192.168.0.10 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

- `mkdir -p ~/.ssh`: 서버에 `.ssh` 폴더가 없으면 만듭니다.
- `cat >> ~/.ssh/authorized_keys`: 받은 공개 키를 파일 **끝에 덧붙입니다**. `>`로 쓰면 이미 등록된 다른 키가 지워지므로 반드시 `>>`를 씁니다.
- `chmod 700`, `chmod 600`: 주인만 읽고 쓰게 합니다. 다른 사람이 쓸 수 있는 키 파일은 SSH 서버가 믿지 않습니다.

비밀번호를 입력하고 아무 메시지 없이 PowerShell로 돌아오면 끝난 것입니다.

### 6.2 방법 B: 파일로 복사한 뒤 등록하기

방법 A가 잘 되지 않을 때 씁니다. 먼저 **노트북(PowerShell)** 에서 공개 키 파일을 서버의 홈 폴더로 보냅니다. 끝의 `:`는 "서버의 홈 폴더"라는 뜻이므로 빠뜨리지 않습니다.

```powershell
scp $env:USERPROFILE\.ssh\id_ed25519.pub student@192.168.0.10:
```

이어서 서버에 접속해 등록하고, 보낸 파일은 지웁니다.

```powershell
ssh student@192.168.0.10
```

```bash
mkdir -p ~/.ssh
cat ~/id_ed25519.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
rm ~/id_ed25519.pub
exit
```

### 6.3 키로 접속되는지 확인하기

```powershell
ssh student@192.168.0.10
```

- 비밀번호를 묻지 않고 바로 들어가면 등록된 것입니다.
- 암호 구문을 넣었다면 `Enter passphrase for key ...`가 나옵니다. 이것은 Linux 비밀번호가 아니라 5절에서 정한 **암호 구문**입니다.
- 여전히 `student@192.168.0.10's password:`가 나오면 키가 등록되지 않은 것입니다. 9절 표를 봅니다.

---

## 7. `.ssh/config`에 별칭 적기

`ssh student@192.168.0.10`처럼 주소와 계정을 매번 치는 대신, 설정 파일에 **별칭**을 적어 두면 `ssh lab-server` 한 줄로 접속합니다. 같은 별칭을 `scp`와 VS Code Remote - SSH도 함께 씁니다.

### 7.1 설정 파일 만들기

설정 파일은 `C:\Users\<이름>\.ssh\config`입니다. **확장자가 없습니다.** 메모장으로 저장하면 이름이 `config.txt`가 되기 쉬우므로 VS Code로 엽니다.

```powershell
code $env:USERPROFILE\.ssh\config
```

파일이 없으면 VS Code가 빈 파일을 엽니다. 저장하면 만들어집니다.

> VS Code에 Remote - SSH 확장이 있으면, `F1` → **Remote-SSH: Open SSH Configuration File...** → `C:\Users\<이름>\.ssh\config`를 골라도 같은 파일이 열립니다.

### 7.2 별칭 적기

아래처럼 적고 저장합니다. 값은 3.2에서 확인한 것으로 바꿉니다.

```text
Host lab-server
    HostName 192.168.0.10
    User student
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

| 항목 | 뜻 | 적지 않으면 |
|---|---|---|
| `Host` | 별칭. `ssh` 뒤에 칠 이름입니다. 빈칸 없이 영어·숫자·`-`로 짓습니다 | (꼭 적습니다) |
| `HostName` | 실제 주소(IP 주소나 도메인 이름) | 별칭을 주소로 씁니다 |
| `User` | Linux 사용자 이름 | Windows 사용자 이름으로 접속을 시도합니다 |
| `Port` | SSH 서버의 포트 번호 | 22 |
| `IdentityFile` | 쓸 개인 키 파일. `~`는 `C:\Users\<이름>`입니다 | 기본 이름의 키(`id_ed25519` 등)를 차례로 씁니다 |

`Host` 아래 줄은 들여쓰기(빈칸 4개)로 그 별칭에 속한다는 것을 알아보기 쉽게 합니다.

### 7.3 별칭으로 접속하기

```powershell
ssh lab-server
```

비밀번호(또는 암호 구문) 없이 들어가면 끝입니다. 별칭은 다른 명령에서도 그대로 씁니다.

```powershell
scp .\report.csv lab-server:~/
ssh lab-server "hostname; uptime"
```

### 7.4 여러 컴퓨터 적기

컴퓨터마다 `Host` 블록을 하나씩 적습니다. 블록 사이에는 빈 줄을 둡니다.

```text
Host lab-server
    HostName 192.168.0.10
    User student

Host dx-m1
    HostName <장비 주소>
    User <장비 사용자>

Host dx-compile
    HostName <서버 주소>
    User <서버 사용자>
```

`dx-m1`과 `dx-compile`은 온디바이스 AI 교재(npu-deepx) 2장에서 쓰는 별칭입니다. 공개 키는 컴퓨터마다 6절로 한 번씩 등록합니다. 키는 하나를 여러 컴퓨터에 등록해도 됩니다.

### 7.5 (선택) 연결이 자주 끊길 때

한동안 입력이 없으면 공유기나 서버가 연결을 끊을 수 있습니다. 블록에 다음 줄을 더하면 60초마다 신호를 보내 연결을 유지합니다.

```text
    ServerAliveInterval 60
```

---

## 8. 파일 옮기기와 VS Code로 연결하기

### 8.1 `scp`로 파일 옮기기

`scp <보낼 것> <받을 곳>` 형식입니다. 원격 쪽은 `별칭:경로`로 씁니다.

| 하고 싶은 일 | 명령 (노트북 PowerShell) |
|---|---|
| 노트북 → 서버 홈 폴더 | `scp .\data.csv lab-server:~/` |
| 서버 → 노트북 현재 폴더 | `scp lab-server:~/result.txt .` |
| 폴더째 보내기 | `scp -r .\project lab-server:~/` |

### 8.2 VS Code Remote - SSH

1. VS Code에 **Remote - SSH** 확장을 설치합니다([VS Code 매뉴얼](vscode.md) 9절).
2. `F1` → **Remote-SSH: Connect to Host...** 를 고르면 7절의 별칭(`lab-server` 등)이 목록에 나옵니다.
3. 별칭을 고르고, 원격 운영체제를 물으면 **Linux**를 고릅니다.
4. 처음에는 서버에 VS Code Server를 설치하느라 1~2분 걸립니다. 왼쪽 아래에 `SSH: lab-server`가 보이면 연결된 것입니다.
5. **File > Open Folder...** 로 서버의 폴더를 엽니다.

---

## 9. 막혔을 때

| 메시지 | 원인 | 해결 |
|---|---|---|
| `ssh: connect to host ... port 22: Connection timed out` | 주소가 틀렸거나, 노트북과 서버가 다른 네트워크에 있거나, 방화벽이 막음 | `ping 192.168.0.10`으로 닿는지 봅니다. 주소를 3.2의 `hostname -I`로 다시 확인하고, 같은 공유기(와이파이)에 있는지 봅니다. 서버의 `ufw`를 확인합니다 |
| `Connection refused` | 서버에 SSH 서버가 없거나 꺼져 있음, 또는 포트가 다름 | 서버에서 `systemctl status ssh`를 봅니다(3.2). 포트를 바꿨다면 `-p <포트>`나 `Port`를 씁니다 |
| `Could not resolve hostname lab-server` | 별칭이 config에 없거나 파일 이름이 틀림 | 파일이 `config.txt`가 아닌지 `dir $env:USERPROFILE\.ssh`로 봅니다. `Host` 철자를 확인합니다 |
| `Permission denied (publickey,password)` | 사용자 이름이나 비밀번호가 틀림 | `User`(또는 `사용자@`)를 3.2의 `whoami` 결과와 맞춥니다. 한글 입력 상태인지 봅니다 |
| 키를 등록했는데 계속 비밀번호를 물음 | `authorized_keys`에 키가 없거나 권한이 넓음 | 서버에서 `cat ~/.ssh/authorized_keys`로 `ssh-ed25519 ...` 줄이 있는지 보고, `chmod 700 ~/.ssh`, `chmod 600 ~/.ssh/authorized_keys`를 다시 실행합니다. 홈 폴더를 다른 사람이 쓸 수 있으면(`chmod 755 ~`로 고침) 키를 믿지 않습니다 |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` | 서버의 운영체제를 다시 설치했거나, 같은 주소를 다른 컴퓨터가 받음 | 이유를 알 때만 노트북에서 `ssh-keygen -R 192.168.0.10`으로 옛 기록을 지우고 다시 접속합니다. 이유를 모르면 접속하지 말고 강사에게 알립니다 |
| `Bad owner or permissions on .../.ssh/config` | config 파일의 Windows 권한에 다른 사용자가 들어 있음(다른 곳에서 복사한 파일 등) | 파일을 지우고 7.1처럼 VS Code에서 새로 만듭니다 |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | 개인 키 파일을 다른 사용자도 읽을 수 있음(USB 등에서 복사) | 개인 키는 복사해 오지 말고 5절로 이 PC에서 새로 만들어 등록합니다 |
| `scp`가 `No such file or directory` | 경로에 빈칸·한글이 있거나, 끝의 `:`를 빠뜨림 | 경로를 영어로 바꾸고, `lab-server:~/`처럼 `:`를 붙입니다 |

자세한 과정을 보려면 `-v`를 붙여 실행합니다(`ssh -v lab-server`). 어느 키를 썼는지, 어디서 막혔는지 보입니다. 강사에게 물을 때 이 출력을 함께 보여 줍니다.

---

## 10. Mac과 Ubuntu Linux에서 접속하기

Mac의 **터미널**과 Ubuntu의 터미널에는 `ssh`, `scp`, `ssh-keygen`이 기본으로 들어 있습니다. 명령은 Windows와 같고, 다른 점은 다음뿐입니다.

| | Windows (PowerShell) | Mac / Ubuntu |
|---|---|---|
| 설정·키 폴더 | `C:\Users\<이름>\.ssh` | `~/.ssh` (`/Users/<이름>/.ssh`, `/home/<이름>/.ssh`) |
| 키 만들기 | `ssh-keygen -t ed25519 -C "npu-laptop"` | 같음 |
| 공개 키 복사 | 6절 방법 A 또는 B | `ssh-copy-id -i ~/.ssh/id_ed25519.pub student@192.168.0.10` |
| config 열기 | `code $env:USERPROFILE\.ssh\config` | `code ~/.ssh/config` (또는 `nano ~/.ssh/config`) |
| config 권한 | 따로 할 일 없음 | `chmod 600 ~/.ssh/config` |

- Ubuntu에 `ssh` 명령이 없으면 `sudo apt install openssh-client`로 설치합니다.
- Mac에서 암호 구문을 매번 묻지 않게 하려면 config 블록에 `UseKeychain yes`와 `AddKeysToAgent yes`를 더합니다(Mac 전용 항목입니다).

---

## 11. 안전하게 쓰기

- **개인 키(`id_ed25519`)는 밖으로 내보내지 않습니다.** 다른 PC가 필요하면 그 PC에서 키를 새로 만들어 등록합니다.
- **공용 PC는 수업이 끝나면 키를 지웁니다.** 노트북에서 `C:\Users\<이름>\.ssh`의 `id_ed25519`, `id_ed25519.pub`을 지우고, 서버의 `~/.ssh/authorized_keys`에서 그 키의 줄(5절의 `-C` 메모로 알아봅니다)을 지웁니다.
- **호스트 키 경고를 그냥 넘기지 않습니다.** 9절의 `REMOTE HOST IDENTIFICATION HAS CHANGED!`는 이유를 알 때만 지웁니다.
- **(서버 관리자, 선택) 비밀번호 로그인 끄기**: 키 로그인을 확인한 뒤에만 합니다. 서버에서 `/etc/ssh/sshd_config.d/` 안에 설정 파일을 만들어 `PasswordAuthentication no`를 적고 `sudo systemctl restart ssh`로 다시 시작합니다. **지금 접속한 창은 닫지 말고**, 새 창에서 키로 접속되는지 확인한 뒤 닫습니다. 키가 잘못되면 서버에 들어갈 수 없게 됩니다.

---

## 12. 자주 쓰는 명령 모음

| 하는 일 | 명령 (노트북) |
|---|---|
| SSH 버전 확인 | `ssh -V` |
| 비밀번호로 접속 | `ssh student@192.168.0.10` |
| 키 만들기 | `ssh-keygen -t ed25519 -C "npu-laptop"` |
| 공개 키 등록 (Windows) | `type $env:USERPROFILE\.ssh\id_ed25519.pub \| ssh student@192.168.0.10 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"` |
| 공개 키 등록 (Mac·Linux) | `ssh-copy-id student@192.168.0.10` |
| config 열기 | `code $env:USERPROFILE\.ssh\config` |
| 별칭으로 접속 | `ssh lab-server` |
| 명령 하나만 실행 | `ssh lab-server "명령"` |
| 파일 보내기 / 받기 | `scp 파일 lab-server:~/` / `scp lab-server:~/파일 .` |
| 옛 호스트 키 지우기 | `ssh-keygen -R 192.168.0.10` |
| 접속 과정 자세히 보기 | `ssh -v lab-server` |

| 하는 일 | 명령 (Linux 컴퓨터) |
|---|---|
| SSH 서버 설치·켜기 | `sudo apt install openssh-server`, `sudo systemctl enable --now ssh` |
| 상태 확인 | `systemctl status ssh` |
| 주소·사용자 확인 | `hostname -I`, `whoami` |
| 등록된 키 보기 | `cat ~/.ssh/authorized_keys` |

---

## 13. 강사용 점검표

- [ ] 모든 교육생이 PowerShell에서 `ssh -V`를 출력했다
- [ ] 교육생에게 서버 주소와 사용자 이름을 나눠 주었고, 같은 네트워크에서 `ssh 사용자@주소`로 비밀번호 접속이 된다
- [ ] `C:\Users\<이름>\.ssh`에 `id_ed25519`와 `id_ed25519.pub`이 있다
- [ ] 공개 키를 등록해 비밀번호 없이 접속된다
- [ ] `.ssh\config`(확장자 없음)에 별칭을 적어 `ssh <별칭>`으로 접속된다
- [ ] (VS Code를 쓰는 교재) Remote - SSH의 **Connect to Host...** 목록에 별칭이 나오고 연결된다
- [ ] (공용 PC) 수업이 끝날 때 키를 지우도록 안내했다

---

## 초안 메모 (배포 전 정리)

1. 이 매뉴얼의 "Linux 컴퓨터"가 무엇인지(교육장 실습 서버, npu-deepx의 DX-M1 장비·컴파일 서버, 교육생 개인 Linux PC) 정하고, 1절과 7.4의 예를 맞춘다. npu-deepx 2장 5단계는 방법 B(`scp` 뒤 등록)와 별칭 `dx-m1`·`dx-compile`을 쓴다.
2. Windows PowerShell에서 키 생성(5절)·키 복사(6.1 방법 A)·별칭 등록(7절)을 직접 확인함(2026-12-28). 6.2 방법 B와 교육장 PC의 Windows 판에서는 아직 확인하지 않았다.
3. 3.1의 선택적 기능 메뉴 이름과 5절 `ssh-keygen` 질문 문구를 교육장 PC의 Windows 판과 OpenSSH 판(이 작업 PC는 `OpenSSH_for_Windows_9.5p2`)으로 확인한다. Windows의 ssh와 Git의 ssh(`OpenSSH_9.9p2`)가 같은 config·known_hosts·키를 쓰고 둘 다 키로 접속되는 것은 확인함(2026-12-28).
4. 3.2의 `systemctl enable --now ssh`와 `systemctl status ssh`를 Ubuntu 24.04에서 확인한다(24.04는 `ssh.socket`으로 시작할 수 있다).
5. 8.2 Remote - SSH 명령 이름과 원격 운영체제 선택 화면을 최신 확장으로 확인한다.
6. 교육장 PC가 공용이면 11절의 키 지우기를 수업 마감 절차에 넣을지 정한다.
7. setup/README.md 의 교재별 표에 이 매뉴얼을 더할지(어느 교재가 쓰는지)는 1번과 함께 정한다. 매뉴얼 목록에는 더함.
