# Git과 GitHub 기본 사용 매뉴얼 (초안)

- 대상: 교육생, 강사
- 기준 운영체제: Windows 10 22H2 / Windows 11 (x86-64). Mac과 Ubuntu Linux는 11·12절에서 설명합니다.
- 함께 보는 문서: [Miniconda 기반 Python 가상 환경 구축 매뉴얼](miniconda-python.md) (VS Code 설치는 그 문서의 5.1)
- 작성일: 2026-12-27 (초안)

---

## 1. 이 매뉴얼에서 하는 일

이 매뉴얼을 마치면 다음을 할 수 있습니다.

1. Git 설치와 처음 한 번 하는 설정
2. GitHub 계정 만들기와 내 컴퓨터에서 로그인
3. 내 실습 폴더를 Git으로 관리하기(커밋)
4. GitHub에 올리고(push) 내려받기(clone, pull)
5. 브랜치와 풀 리퀘스트(Pull Request)로 팀 프로젝트 하기
6. 실수를 되돌리기
7. GitHub Organization으로 과정·팀 저장소를 한곳에서 관리하기

### Git과 GitHub는 다릅니다

| | Git | GitHub |
|---|---|---|
| 무엇인가 | 내 컴퓨터에서 도는 **버전 관리 프로그램** | Git 저장소를 인터넷에 올려 두는 **웹 서비스** |
| 하는 일 | 파일이 바뀐 기록(커밋)을 남기고, 예전 상태로 돌아가게 해 줌 | 저장소 보관, 다른 사람과 공유, 코드 검토(풀 리퀘스트) |
| 인터넷 | 필요 없음 | 필요함 |

Git만으로도 내 컴퓨터에서 기록을 남길 수 있습니다. GitHub는 그 기록을 다른 컴퓨터나 팀원과 나눌 때 씁니다.

### 이 과정에서 Git을 쓰는 곳

- 각 교재 실습 폴더의 기록 관리(선택, 권장)
- 프로젝트 1~3의 팀 작업(브랜치, 풀 리퀘스트)
- 공개 저장소의 코드 받기(예: npu-deepx 2장의 DEEPX `dx-runtime` 저장소 `git clone`)

> **확인 필요(초안 메모)**: 프로젝트 1~3에서 GitHub를 팀 작업의 기본 도구로 쓸지, 교육 기관이 정한 다른 서비스(GitLab 등)를 쓸지 정해지면 5·6절을 맞춥니다.

---

## 2. 용어

| 용어 | 뜻 |
|---|---|
| 저장소(repository, repo) | Git이 기록을 관리하는 폴더. 안에 숨김 폴더 `.git`이 있습니다 |
| 커밋(commit) | 어느 시점의 파일 상태를 설명과 함께 남긴 기록 |
| 스테이징(staging) | 다음 커밋에 넣을 변경을 고르는 일(`git add`) |
| 브랜치(branch) | 기록을 갈라서 따로 작업하는 줄기. 기본 브랜치 이름은 `main` |
| 원격 저장소(remote) | GitHub처럼 다른 곳에 있는 저장소. 기본 이름은 `origin` |
| push / pull | 내 커밋을 원격에 올리기 / 원격의 커밋을 내려받아 합치기 |
| clone | 원격 저장소를 통째로 내 컴퓨터에 복사하기 |
| 풀 리퀘스트(PR) | "내 브랜치를 `main`에 합쳐 주세요"라고 GitHub에서 요청하고 검토받는 기능 |

---

## 3. Windows에 Git 설치하기

### 3.1 설치 파일 내려받기

1. <https://git-scm.com/downloads/win>을 엽니다.
2. **64-bit Git for Windows Setup**을 내려받습니다(`Git-2.xx.x-64-bit.exe` 꼴).

### 3.2 설치 프로그램 실행

화면이 많지만 대부분 기본값으로 둡니다. 아래 표에 적은 화면만 확인합니다.

| 화면 | 선택 | 이유 |
|---|---|---|
| Select Components | 기본값 | |
| Choosing the default editor used by Git | **Use Visual Studio Code as Git's default editor** (VS Code를 먼저 설치했을 때). 아니면 기본값 | 커밋 메시지를 쓸 편집기. 기본값(Vim)은 처음 쓰기 어렵습니다 |
| Adjusting the name of the initial branch | **Override the default branch name** → `main` | GitHub의 기본 브랜치 이름과 맞춥니다 |
| Adjusting your PATH environment | **Git from the command line and also from 3rd-party software** (기본값) | PowerShell, VS Code에서 `git`을 씁니다 |
| Choosing the SSH executable | 기본값(Use bundled OpenSSH) | |
| Choosing HTTPS transport backend | 기본값 | |
| Configuring the line ending conversions | 기본값(Checkout Windows-style, commit Unix-style line endings) | 4.3 참고 |
| Configuring the terminal emulator | 기본값(MinTTY) | |
| Choose the default behavior of `git pull` | 기본값(Fast-forward or merge) | |
| Choose a credential helper | **Git Credential Manager** (기본값) | GitHub 로그인을 브라우저로 하고 저장해 둡니다(5.2) |

> **확인 필요(초안 메모)**: 화면 이름과 순서는 Git for Windows 판에 따라 바뀝니다. 배포 전에 최신 설치 파일로 다시 확인하고 캡처를 넣습니다.

### 3.3 설치 확인

**새로 연** PowerShell(또는 VS Code 터미널)에서 입력합니다. 설치 전에 열어 둔 창에서는 `git`을 찾지 못하므로 창을 새로 엽니다.

```console
git --version
```

```text
git version 2.xx.x.windows.1
```

> Git 설치에는 **Git Bash**(시작 메뉴)도 함께 들어 있습니다. 이 매뉴얼의 `git` 명령은 PowerShell, Git Bash, VS Code 터미널 어디서나 똑같이 동작합니다. 폴더 이동 같은 다른 명령만 셸마다 다를 수 있으며, 이 매뉴얼은 PowerShell 기준으로 적습니다.

---

## 4. 처음 한 번 하는 설정

### 4.1 이름과 이메일

커밋마다 "누가 만들었는지"가 기록됩니다. 처음 한 번 설정합니다.

```console
git config --global user.name "Hong Gildong"
git config --global user.email "12345678+gildong@users.noreply.github.com"
```

- 이름은 팀원이 알아볼 수 있게 적습니다(영문 권장).
- 이메일은 **GitHub가 주는 noreply 주소**를 권합니다. 공개 저장소에 올린 커밋의 이메일은 누구나 볼 수 있기 때문입니다. 주소는 GitHub **Settings > Emails**의 "Keep my email addresses private"를 켜면 나옵니다(5.1을 먼저 합니다).

### 4.2 기본 브랜치 이름

설치할 때 `main`으로 정하지 않았다면 설정합니다.

```console
git config --global init.defaultBranch main
```

### 4.3 줄바꿈 문자

Windows와 Mac·Linux는 줄바꿈 문자가 다릅니다(Windows는 CRLF, Mac·Linux는 LF). 설치 기본값을 골랐다면 Windows에서는 다음 값이 이미 들어 있습니다.

```console
git config --global core.autocrlf true
```

Mac·Ubuntu에서는 `input`으로 둡니다.

```bash
git config --global core.autocrlf input
```

> 팀 저장소에는 `.gitattributes` 파일로 줄바꿈 규칙을 정해 두면 운영체제가 섞여도 문제가 적습니다(예: `* text=auto eol=lf`). 프로젝트를 시작할 때 강사가 안내합니다.

### 4.4 설정 확인

```console
git config --global --list
```

---

## 5. GitHub 계정과 로그인

### 5.1 계정 만들기

1. <https://github.com/>에서 **Sign up**으로 계정을 만듭니다.
2. 사용자 이름(username)은 저장소 주소에 들어갑니다(`https://github.com/<사용자 이름>/<저장소>`). 영문 소문자와 `-`로 짓기를 권합니다.
3. **2단계 인증(2FA)**을 켭니다(**Settings > Password and authentication**). GitHub는 코드를 올리는 계정에 2단계 인증을 요구하며, 휴대폰 인증 앱(Google Authenticator, Microsoft Authenticator 등)을 쓰면 됩니다. 복구 코드(recovery codes)는 꼭 내려받아 보관합니다.
4. **Settings > Emails**에서 "Keep my email addresses private"를 켜고 noreply 주소를 4.1에 씁니다.

### 5.2 내 컴퓨터에서 로그인 (HTTPS + Git Credential Manager)

GitHub는 git 명령에서 **계정 비밀번호를 받지 않습니다.** Windows에서는 설치할 때 고른 Git Credential Manager가 처음 push할 때 브라우저 창을 띄워 로그인을 대신 처리합니다.

1. 처음 `git push`(7.2)나 비공개 저장소의 `git clone`을 하면 **Connect to GitHub** 창이 뜹니다.
2. **Sign in with your browser**를 누르고, 브라우저에서 GitHub 로그인과 승인을 합니다.
3. 이후에는 Windows 자격 증명 관리자에 저장되어 다시 묻지 않습니다.

> 교육장 공용 PC를 쓴다면 수업이 끝날 때 로그인 정보를 지웁니다: **제어판 > 자격 증명 관리자 > Windows 자격 증명**에서 `git:https://github.com` 항목을 제거합니다.

### 5.3 (선택) GitHub CLI

GitHub CLI(`gh`)를 쓰면 터미널에서 로그인, 저장소 만들기, 풀 리퀘스트를 할 수 있습니다. 이 과정에서는 필수가 아닙니다.

```console
winget install --id GitHub.cli
gh auth login
```

---

## 6. 내 컴퓨터에서 Git 쓰기

### 6.1 기록의 흐름

```text
작업 폴더 ──git add──▶ 스테이징 ──git commit──▶ 저장소(.git) ──git push──▶ GitHub
   ▲                                                  │
   └───────────────────── git pull ◀──────────────────┘
```

### 6.2 저장소 만들기

실습 폴더(예: `C:\npu\python-lab`)를 저장소로 만듭니다. 경로에 한글·공백이 없는 곳을 권합니다.

```powershell
cd C:\npu\python-lab
git init
```

```text
Initialized empty Git repository in C:/npu/python-lab/.git/
```

> 이미 다른 저장소 안에 있는 폴더에서 `git init`을 하지 않습니다. 홈 폴더(`C:\Users\<이름>`)나 바탕 화면 전체를 저장소로 만들지도 않습니다.

### 6.3 올리지 않을 파일 정하기: `.gitignore`

**커밋하기 전에** 저장소 맨 위에 `.gitignore` 파일을 만듭니다. 이 과정의 Python 실습에 맞춘 예입니다.

```gitignore
# Python
__pycache__/
*.pyc
.ipynb_checkpoints/

# 비밀 정보 (절대 올리지 않음)
.env
*.key

# 큰 파일: 모델 가중치, 데이터
*.pt
*.pth
*.onnx
*.dxnn
*.safetensors
data/

# 운영체제·편집기
.DS_Store
Thumbs.db
.vscode/
```

> **API 키, 비밀번호는 절대 커밋하지 않습니다.** npu-llm의 OpenAI API 키, npu-db·npu-web의 데이터베이스 비밀번호가 여기에 해당합니다. 교재는 이런 값을 환경 변수로 넣습니다. 실수로 올렸다면 커밋을 지우는 것만으로는 부족합니다. **그 키를 바로 폐기하고 새로 발급받은 뒤** 강사에게 알립니다(공개 저장소의 키는 몇 분 안에 수집될 수 있습니다).

> **큰 파일**: GitHub는 파일 하나가 100MB를 넘으면 push를 거부하고, 50MB부터 경고합니다. 모델 가중치와 데이터는 저장소에 넣지 말고 교재가 안내하는 곳에서 받습니다.

#### `.gitignore` 자동으로 만들기

언어, 운영체제, 편집기마다 넣어야 할 줄을 모두 외울 필요는 없습니다. 많이 쓰는 목록을 만들어 주는 곳이 있습니다.

| 곳 | 주소 | 쓰는 법 |
|---|---|---|
| gitignore.io (Toptal) | https://www.toptal.com/developers/gitignore | 검색 칸에 `Python`, `VisualStudioCode`, `Windows`, `macOS`처럼 쓰는 것을 모두 넣고 **Create**를 누르면 합친 목록이 나옵니다. 내용을 복사해 `.gitignore`에 붙입니다 |
| GitHub 공식 템플릿 모음 | https://github.com/github/gitignore | 언어별 파일(`Python.gitignore`, `Node.gitignore`, `C++.gitignore` 등)과 `Global/` 폴더의 운영체제·편집기 파일이 있습니다. 필요한 파일을 열어 내용을 복사합니다 |
| GitHub 새 저장소 화면 | 7.1의 **Add .gitignore** | 위 공식 템플릿 중 하나를 골라 저장소를 만들 때 함께 넣습니다. GitHub에서 저장소를 먼저 만들고 clone할 때만 씁니다(내 컴퓨터에서 이미 만든 저장소를 올릴 때는 고르지 않습니다) |

gitignore.io는 명령으로도 받을 수 있습니다. 쉼표로 이어 쓴 이름의 목록을 `.gitignore` 파일로 저장합니다.

```console
curl.exe -L "https://www.toptal.com/developers/gitignore/api/python,visualstudiocode,windows,macos" -o .gitignore
```

PowerShell에서는 `curl`이 다른 명령을 가리키므로 `curl.exe`로 씁니다. Mac·Ubuntu에서는 `curl`을 그대로 씁니다. 이미 `.gitignore`가 있으면 덮어쓰므로, 처음 만들 때만 씁니다.

> **만든 목록에 과정의 큰 파일을 더합니다.** 자동으로 만든 목록은 일반적인 파일만 다룹니다. 이 과정의 모델 가중치(`*.pt`, `*.onnx`, `*.dxnn`, `*.safetensors`)와 `data/` 같은 줄은 들어 있지 않으므로, 위 예의 "큰 파일" 부분을 맨 아래에 붙입니다. `.env`가 들어 있는지도 꼭 확인합니다.

> 자동 목록은 위 예와 조금 다를 수 있습니다. 예를 들어 `VisualStudioCode` 목록은 `.vscode/` 폴더 전체를 빼지 않고, 함께 쓸 설정 파일(`settings.json`, `extensions.json` 등)은 올리도록 남깁니다. 어느 쪽이든 괜찮지만, 팀 저장소에서는 팀원끼리 맞춥니다.

### 6.4 상태 보기, 고르기, 커밋하기

```console
git status
```

새 파일과 바뀐 파일이 보입니다. 커밋에 넣을 파일을 고릅니다.

```console
git add hello.py .gitignore
```

폴더 안의 바뀐 파일을 모두 고를 때는 `git add .`을 씁니다. 이때 `.gitignore`에 적은 파일은 빠집니다. 고른 뒤 다시 `git status`로 의도한 파일만 들어갔는지 확인합니다.

```console
git commit -m "hello.py 첫 프로그램 추가"
```

**커밋 메시지는 무엇을 왜 바꿨는지 한 줄로** 씁니다. "수정", "asdf" 같은 메시지는 나중에 기록을 찾을 때 쓸모가 없습니다.

### 6.5 기록 보기

| 하는 일 | 명령 |
|---|---|
| 커밋 목록 | `git log --oneline` |
| 아직 고르지 않은 변경 | `git diff` |
| 고른(스테이징한) 변경 | `git diff --staged` |
| 커밋 하나의 내용 | `git show <커밋 해시>` |

`git log`나 `git diff` 화면이 길면 아래로 스크롤되는 화면이 열립니다. `q`를 누르면 나옵니다.

---

## 7. GitHub와 연결하기

### 7.1 GitHub에 빈 저장소 만들기

1. GitHub 오른쪽 위 **+ > New repository**
2. Repository name에 이름(예: `python-lab`)을 적습니다.
3. **Public / Private**를 고릅니다. 과제나 비밀번호가 들어갈 수 있는 실습은 **Private**를 권합니다.
4. 6절에서 이미 만든 저장소를 올릴 것이므로 **Add a README file, .gitignore, license는 모두 고르지 않습니다.**
5. **Create repository**

### 7.2 내 저장소를 올리기(push)

만든 저장소 화면에 나오는 주소(`https://github.com/<사용자 이름>/python-lab.git`)를 씁니다.

```console
git remote add origin https://github.com/<사용자 이름>/python-lab.git
git push -u origin main
```

- `remote add origin`: GitHub 저장소를 `origin`이라는 이름으로 등록합니다(처음 한 번).
- `-u origin main`: 지금 브랜치를 `origin`의 `main`에 연결합니다. 다음부터는 `git push`만 쓰면 됩니다.
- 처음 push할 때 5.2의 로그인 창이 뜹니다.

GitHub 저장소 화면을 새로 고치면 파일이 보입니다.

### 7.3 다른 컴퓨터에서 받기(clone)

```console
cd C:\npu
git clone https://github.com/<사용자 이름>/python-lab.git
```

`C:\npu\python-lab` 폴더가 생기고, 기록 전체와 `origin` 연결이 함께 들어옵니다.

### 7.4 매일의 순서

```console
git pull          # 1. 작업 시작 전: 원격의 최신 커밋 받기
# ... 작업 ...
git status        # 2. 바뀐 파일 확인
git add <파일>    # 3. 고르기
git commit -m "무엇을 왜 바꿨는지"   # 4. 커밋
git push          # 5. 올리기
```

> 교육장 PC와 집 노트북을 함께 쓴다면 **시작할 때 pull, 끝날 때 push**를 습관으로 합니다. 이 순서를 지키면 8.3의 충돌이 크게 줄어듭니다.

---

## 8. 브랜치와 팀 작업

### 8.1 브랜치 만들고 바꾸기

```console
git switch -c feature/camera-view    # 새 브랜치를 만들고 옮겨 감
git branch                           # 브랜치 목록, * 가 지금 브랜치
git switch main                      # main 으로 돌아감
```

브랜치 이름은 하는 일을 알 수 있게 짓습니다(예: `feature/login`, `fix/csv-encoding`).

### 8.2 풀 리퀘스트로 합치기 (팀 프로젝트의 기본 흐름)

1. 최신 `main`에서 브랜치를 만듭니다.
   ```console
   git switch main
   git pull
   git switch -c feature/login
   ```
2. 작업하고 커밋합니다(6.4).
3. 브랜치를 올립니다.
   ```console
   git push -u origin feature/login
   ```
4. GitHub 저장소 화면에 뜨는 **Compare & pull request**를 누릅니다.
5. 제목과 설명(무엇을 왜 바꿨는지, 어떻게 확인했는지)을 쓰고 **Create pull request**를 누릅니다.
6. 팀원이 **Files changed** 탭에서 검토하고 의견을 남깁니다. 고칠 것이 있으면 같은 브랜치에 커밋하고 push하면 PR에 이어 붙습니다.
7. 승인되면 **Merge pull request**로 합칩니다. 합친 뒤 내 컴퓨터에서:
   ```console
   git switch main
   git pull
   git branch -d feature/login
   ```

> 팀 저장소는 한 사람이 만들고 **Settings > Collaborators**에서 팀원을 초대합니다. 팀원은 메일이나 GitHub 알림에서 초대를 수락해야 push할 수 있습니다.

> **`main`에 바로 push하지 않는 것**을 팀 규칙으로 정하기를 권합니다. GitHub **Settings > Branches**의 규칙(branch protection, 또는 rulesets)으로 "PR 없이 main에 push 금지"를 걸 수 있습니다. 무료 요금제에서는 **공개 저장소에만** 걸 수 있고, 비공개 저장소에는 유료 요금제가 필요합니다(8.4).

### 8.3 충돌(conflict) 해결

두 사람이 같은 파일의 같은 곳을 다르게 고치면, `git pull`이나 PR 합치기에서 충돌이 납니다.

```text
CONFLICT (content): Merge conflict in app.py
Automatic merge failed; fix conflicts and then commit the result.
```

파일을 열면 이렇게 표시되어 있습니다.

```text
<<<<<<< HEAD
THRESHOLD = 30
=======
THRESHOLD = 35
>>>>>>> origin/main
```

1. 두 내용 중 맞는 것을 남기거나 합쳐서 고치고, `<<<<<<<`, `=======`, `>>>>>>>` 줄을 모두 지웁니다. VS Code는 충돌 부분 위에 **Accept Current / Accept Incoming / Accept Both** 단추를 보여 줍니다.
2. 저장한 뒤 해결했다고 알리고 커밋합니다.
   ```console
   git add app.py
   git commit
   ```
   (편집기가 열리면 메시지를 그대로 두고 저장한 뒤 닫습니다.)
3. 어떻게 해야 할지 모르겠으면 `git merge --abort`로 합치기 전 상태로 돌아가고 팀원과 상의합니다.

### 8.4 GitHub Organization: 과정과 팀의 저장소를 한곳에 모으기

지금까지의 저장소는 `https://github.com/<사용자 이름>/<저장소>`처럼 개인 계정에 속합니다. 저장소를 만든 사람이 떠나거나 계정을 지우면 저장소도 함께 영향을 받고, 팀원을 저장소마다 따로 초대해야 합니다.

**Organization**(조직)은 여러 사람이 함께 쓰는 공용 계정입니다. 저장소가 `https://github.com/<조직 이름>/<저장소>`에 모이고, 사람을 조직에 한 번 초대한 뒤 **팀(Team)** 단위로 저장소 권한을 줍니다. 조직 자체에는 로그인하지 않으며, 각자 자기 개인 계정으로 들어가 조직의 저장소를 씁니다.

| | 개인 계정 저장소 | Organization 저장소 |
|---|---|---|
| 주소 | `github.com/<사용자 이름>/...` | `github.com/<조직 이름>/...` |
| 주인 | 만든 사람 한 명 | 조직(관리자 Owner가 여럿일 수 있음) |
| 사람 추가 | 저장소마다 Collaborators로 초대 | 조직에 한 번 초대 → 팀에 넣어 여러 저장소 권한을 한꺼번에 |
| 권한 | 주인과 협업자(쓰기)뿐 | 읽기·쓰기·관리 등 단계별(아래 표) |

**이 과정에서 쓰는 곳**

- **강사**: 과정마다(또는 기수마다) 조직을 하나 만들고, 교육생용 교재 저장소를 비공개로 두어 교육생에게 읽기 권한만 줍니다.
- **팀 프로젝트**: 조마다 팀을 만들고 팀 저장소를 조직 안에 둡니다. 과정이 끝나도 저장소가 강사의 조직에 남아 평가와 보관이 쉽습니다.

#### 조직 만들기 (강사)

1. GitHub 오른쪽 위 프로필 사진 > **Settings** > 왼쪽 **Organizations** > **New organization**
2. 요금제는 **Free**를 고릅니다. 무료 요금제에서도 비공개 저장소와 팀원 수에 제한이 없습니다.
3. 조직 이름(주소에 들어가므로 영문, 예: `npu-edge-2027`)과 연락 이메일을 적고, 소속은 **My personal account**(개인) 또는 기관을 고릅니다.
4. 다음 화면에서 바로 사람을 초대하거나 건너뛰고 나중에 초대합니다.

#### 사람 초대하고 팀 만들기 (강사)

1. 조직 화면 > **People** > **Invite member**에서 교육생의 GitHub 사용자 이름이나 이메일을 넣습니다. 역할은 **Member**로 둡니다(**Owner**는 조직 전체를 지울 수 있으므로 강사만).
2. 교육생은 메일이나 `https://github.com/<조직 이름>` 화면에서 초대를 **수락**해야 합니다. 수락 전에는 비공개 저장소가 보이지 않습니다.
3. **Teams** > **New team**으로 팀을 만들고(예: `students`, `team-1`) 사람을 넣습니다.
4. 저장소의 **Settings > Collaborators and teams** > **Add teams**에서 팀과 권한을 고릅니다.

| 권한 | 할 수 있는 일 | 이 과정에서 주는 대상 |
|---|---|---|
| Read | 보기, 내려받기(clone), 이슈 쓰기 | 교재 저장소의 교육생 |
| Triage | Read + 이슈·PR 정리 | (보통 쓰지 않음) |
| Write | Read + push, PR 합치기 | 자기 조의 팀 저장소 |
| Maintain | Write + 저장소 설정 일부 | 조장(선택) |
| Admin | 저장소의 모든 설정, 지우기 | 강사 |

> **기본 권한(Base permissions)을 먼저 확인합니다.** 조직 **Settings > Member privileges > Base permissions**는 조직 구성원 모두가 조직의 **모든** 저장소에 갖는 권한입니다. **No permission** 또는 **Read**로 두고, 쓰기 권한은 팀으로만 줍니다. Write로 두면 모든 교육생이 다른 조의 저장소와 교재 저장소에 push할 수 있습니다.

> 같은 화면에서 구성원이 저장소를 만들 수 있는지(**Repository creation**)도 정합니다. 팀 저장소를 강사가 만들어 줄 때는 끕니다.

#### 조직에 저장소 만들기

7.1과 같지만 **Owner**에서 내 사용자 이름 대신 조직 이름을 고릅니다. 이미 개인 계정에 있는 저장소는 그 저장소의 **Settings > General** 맨 아래 **Transfer ownership**으로 조직에 옮길 수 있습니다(옛 주소는 새 주소로 넘겨 줍니다).

조직 저장소를 내려받고 올리는 명령은 주소만 다르고 7절과 같습니다.

```console
git clone https://github.com/<조직 이름>/<저장소>.git
```

> **무료 요금제에서 안 되는 것**: 비공개 저장소의 브랜치 보호(8.2의 "PR 없이 main에 push 금지")와 필수 검토자 지정은 유료 요금제(Team)가 필요합니다. 무료로 쓸 때는 팀 규칙으로 정하고, 강사가 PR 기록으로 확인합니다. 교육 기관은 GitHub Education으로 유료 기능을 무료로 신청할 수 있는지 확인해 볼 수 있습니다.

> 과정이 끝나면 조직에서 교육생을 지우지 말고 권한을 Read로 낮추거나 저장소를 **Archive**(읽기 전용)로 바꾸면, 교육생이 자기 결과물을 계속 볼 수 있습니다.

---

## 9. 되돌리기

| 상황 | 명령 | 주의 |
|---|---|---|
| 파일의 고친 내용을 버리고 마지막 커밋 상태로 | `git restore <파일>` | 고친 내용은 **되찾을 수 없습니다** |
| `git add`한 것을 취소(고친 내용은 남김) | `git restore --staged <파일>` | |
| 마지막 커밋 메시지를 고치거나 빠진 파일 넣기 | `git add <파일>` 후 `git commit --amend` | **push하기 전에만** 씁니다 |
| 이미 push한 커밋을 되돌리기 | `git revert <커밋 해시>` | 되돌리는 커밋을 새로 만듭니다. 팀 저장소에서 안전한 방법 |

> `git reset --hard`, `git push --force`는 기록을 지웁니다. 팀 저장소에서는 쓰지 않고, 필요해 보이면 강사에게 먼저 묻습니다.

---

## 10. VS Code에서 Git 쓰기

VS Code는 Git이 설치되어 있으면 따로 확장 없이 Git을 씁니다.

- 왼쪽 **Source Control**(`Ctrl+Shift+G`): 바뀐 파일 목록. 파일 옆 **+**가 `git add`, 위쪽 메시지 칸에 쓰고 **Commit**이 `git commit`입니다.
- **Sync Changes**(또는 아래 상태 표시줄의 동기화 아이콘): `git pull` 후 `git push`
- 왼쪽 아래 상태 표시줄의 브랜치 이름을 누르면 브랜치를 바꾸거나 만듭니다.
- 파일을 누르면 바뀐 내용을 양쪽으로 비교해 보여 줍니다.
- 처음 GitHub에 올릴 때 **Publish to GitHub**를 누르면 7.1~7.2를 한 번에 합니다(브라우저 로그인).

> 화면 단추와 명령은 같은 일을 합니다. 단추로 하다가 막히면 터미널에서 `git status`로 상태를 확인합니다.

---

## 11. Mac에서 설치와 설정

### 11.1 설치

Mac은 **터미널**에서 합니다. 먼저 이미 있는지 확인합니다.

```bash
git --version
```

- 버전이 나오면 설치되어 있습니다(Apple이 넣어 준 판).
- "명령어 라인 개발자 도구를 설치하겠습니까?" 창이 뜨면 **설치**를 누릅니다(Xcode Command Line Tools). 끝나면 다시 `git --version`을 실행합니다.
- 최신 판을 쓰고 싶으면 Homebrew를 쓰는 사람은 `brew install git`으로 설치합니다.

### 11.2 로그인

Mac의 Git은 macOS 키체인(`osxkeychain`)에 로그인 정보를 저장합니다. 비밀번호 대신 **GitHub CLI**로 로그인하는 것이 가장 쉽습니다.

```bash
brew install gh
gh auth login
```

물음에는 `GitHub.com` → `HTTPS` → `Yes`(Git에 이 로그인을 씀) → `Login with a web browser`를 고르고, 화면의 코드를 브라우저에 입력합니다. Homebrew가 없다면 11.3의 SSH 방식을 쓰거나 <https://cli.github.com/>의 설치 파일을 씁니다.

### 11.3 Mac에서 다른 점

| 항목 | Windows | Mac |
|---|---|---|
| 명령을 실행하는 곳 | PowerShell, Git Bash, VS Code 터미널 | 터미널(zsh), VS Code 터미널 |
| 줄바꿈 설정 | `core.autocrlf true` | `core.autocrlf input` |
| GitHub 로그인 | Git Credential Manager(설치 때 선택) | `gh auth login` 또는 SSH 키 |
| 실습 폴더 예 | `C:\npu\python-lab` | `~/npu/python-lab` |
| VS Code Source Control 단축키 | `Ctrl+Shift+G` | `Ctrl+Shift+G` (Mac도 `Cmd`가 아니라 `Ctrl`) |
| `.gitignore`에 넣을 것 | `Thumbs.db` | `.DS_Store`(Finder가 만드는 파일) |

> **확인 필요(초안 메모)**: 위 표의 Mac VS Code Source Control 단축키는 배포 전에 실제 화면으로 확인합니다.

---

## 12. Ubuntu Linux에서 설치와 설정

### 12.1 설치

```bash
sudo apt update
sudo apt install git
git --version
```

### 12.2 로그인: GitHub CLI 또는 SSH 키

**방법 A: GitHub CLI** (Ubuntu 기본 저장소의 `gh`는 오래된 판일 수 있어 GitHub의 공식 apt 저장소를 권합니다. 설치 방법은 <https://github.com/cli/cli/blob/trunk/docs/install_linux.md>)

```bash
gh auth login
```

**방법 B: SSH 키** (화면이 없는 서버나 장비에서 편합니다)

```bash
ssh-keygen -t ed25519 -C "github"
cat ~/.ssh/id_ed25519.pub
```

1. 첫 줄에서 저장 위치는 Enter(기본값), 암호(passphrase)는 정해서 입력합니다.
2. 둘째 줄이 출력한 **공개 키**(`ssh-ed25519 ...`로 시작) 한 줄을 복사합니다.
3. GitHub **Settings > SSH and GPG keys > New SSH key**에 붙여 넣습니다.
4. 연결을 확인합니다.
   ```bash
   ssh -T git@github.com
   ```
   `Hi <사용자 이름>! You've successfully authenticated`가 나오면 됩니다.
5. 이후 저장소 주소는 HTTPS 대신 SSH 주소(`git@github.com:<사용자 이름>/python-lab.git`)를 씁니다.

> `~/.ssh/id_ed25519`(`.pub`가 없는 쪽)는 **개인 키**입니다. 누구에게도 보내지 말고 저장소에 넣지 않습니다.

### 12.3 Ubuntu에서 다른 점

- 줄바꿈 설정은 `core.autocrlf input`(4.3).
- 공유 장비(예: npu-deepx의 DX-M1 장비, 교육장 컴파일 서버)에서는 **개인 GitHub 로그인 정보를 남기지 않습니다.** 공개 저장소의 `git clone`은 로그인 없이 됩니다. 꼭 push해야 하면 강사의 안내를 따릅니다.
- WSL2 Ubuntu(npu-cpp)에서도 이 절대로 설치합니다. Windows 쪽 Git과 WSL 쪽 Git은 설정이 따로이므로 4절의 설정을 WSL에서도 한 번 합니다.

---

## 13. 문제 해결

| 증상 | 원인과 해결 |
|---|---|
| `git`을 찾을 수 없다(`'git' is not recognized...`) | 설치 전에 열어 둔 창입니다. 터미널과 VS Code를 닫고 다시 엽니다. 그래도 안 되면 3.2의 PATH 화면에서 기본값을 골랐는지 확인하고 다시 설치합니다 |
| `Author identity unknown` / `Please tell me who you are` | 4.1의 이름과 이메일을 설정하지 않았습니다 |
| `fatal: not a git repository` | 저장소가 아닌 폴더에 있습니다. `cd`로 저장소 폴더에 가거나 `git init`/`git clone`을 합니다 |
| push에서 `Password authentication is not supported` | 계정 비밀번호는 쓸 수 없습니다. Windows는 5.2, Mac·Ubuntu는 `gh auth login`이나 SSH 키를 씁니다 |
| push에서 `rejected ... (fetch first)` 또는 `non-fast-forward` | 원격에 내가 받지 않은 커밋이 있습니다. `git pull` 후 다시 `git push`합니다. 충돌이 나면 8.3 |
| push에서 `Permission denied` / `403` | 그 저장소에 쓸 권한이 없습니다. 팀 저장소의 초대를 수락했는지(8.2), 다른 계정으로 로그인되어 있지 않은지 확인합니다(5.2 자격 증명 관리자) |
| 조직의 비공개 저장소가 보이지 않는다(`Repository not found`) | 조직 초대를 아직 수락하지 않았거나, 그 저장소에 권한이 있는 팀에 들어 있지 않습니다(8.4). 초대 메일이나 `https://github.com/<조직 이름>`에서 수락합니다 |
| push에서 `File ... exceeds GitHub's file size limit of 100.00 MB` | 큰 파일을 커밋했습니다. `.gitignore`에 넣는 것만으로는 이미 만든 커밋에서 빠지지 않습니다. push하기 전이라면 강사에게 알려 커밋에서 빼는 방법을 안내받습니다 |
| `git commit`을 했더니 이상한 화면(Vim)이 열렸다 | `Esc`를 누르고 `:q!` 입력 후 Enter로 나온 뒤, `git commit -m "메시지"`로 다시 하거나 3.2에서 편집기를 VS Code로 바꿉니다(`git config --global core.editor "code --wait"`) |
| 파일 전체가 바뀐 것으로 나온다(내용은 그대로) | 줄바꿈 문자 차이입니다. 4.3 설정을 확인합니다 |
| 한글 파일 이름이 `\355\225\234...`처럼 보인다 | `git config --global core.quotepath false`를 설정합니다. 파일 이름은 영문으로 짓기를 권합니다 |

---

## 14. 명령 모음

| 하는 일 | 명령 |
|---|---|
| 저장소 만들기 / 받기 | `git init` / `git clone <주소>` |
| 상태 보기 | `git status` |
| 고르기 / 고른 것 취소 | `git add <파일>` / `git restore --staged <파일>` |
| 커밋 | `git commit -m "메시지"` |
| 기록 보기 | `git log --oneline`, `git diff`, `git show <해시>` |
| 원격 등록 / 확인 | `git remote add origin <주소>` / `git remote -v` |
| 올리기 / 받기 | `git push` / `git pull` |
| 브랜치 만들기·옮기기 | `git switch -c <이름>` / `git switch <이름>` |
| 브랜치 목록 / 지우기 | `git branch` / `git branch -d <이름>` |
| 합치기 / 합치기 취소 | `git merge <브랜치>` / `git merge --abort` |
| push한 커밋 되돌리기 | `git revert <해시>` |

---

## 15. 강사용 점검표 (Git을 처음 쓰는 날)

- [ ] 모든 교육생이 `git --version`을 출력했다
- [ ] `git config --global --list`에 이름, 이메일(noreply 권장), `init.defaultbranch=main`이 있다
- [ ] GitHub 계정에 2단계 인증을 켰고 복구 코드를 보관했다
- [ ] 연습 저장소를 만들어 커밋 2개 이상을 GitHub에 push했다
- [ ] `.gitignore`에 `.env`와 모델 가중치가 들어 있다
- [ ] (팀 프로젝트) 팀 저장소에 초대를 수락했고, 브랜치를 만들어 PR을 하나 열고 합쳤다
- [ ] (조직을 쓸 때) 모든 교육생이 조직 초대를 수락했고, 조직의 기본 권한이 No permission 또는 Read다
- [ ] (공용 PC) 수업이 끝날 때 GitHub 로그인 정보를 지우도록 안내했다

---

## 초안 메모 (배포 전 정리)

1. 3.2 Git for Windows 설치 화면은 최신 설치 파일로 다시 확인하고 캡처를 넣는다.
2. 프로젝트 1~3에서 GitHub를 쓸지(또는 교육 기관이 정한 다른 서비스) 정하고, 팀 규칙(브랜치 이름, PR 검토자 수, main 보호)을 정한다.
3. 교육장 PC가 공용이면 로그인 정보 지우기(5.2)를 수업 마감 절차에 넣을지 정한다.
4. 11.3 표의 Mac VS Code 단축키를 실제 화면으로 확인한다.
5. 교재 본문에는 Git을 가르치는 장이 없다(npu-deepx 2장의 `git clone`만 있음). 이 매뉴얼을 언제(교과목 1 시작, 프로젝트 1 시작 등) 쓰는지 정한다.
6. 8.4의 GitHub 화면 이름(New organization, People, Teams, Member privileges > Base permissions, Collaborators and teams)과 무료 요금제의 제한(비공개 저장소 브랜치 보호)을 실제 화면과 GitHub 요금제 문서로 다시 확인한다. 조직 이름과 기수별로 나눌지, GitHub Education(또는 GitHub Classroom)을 쓸지 정한다.
7. 6.3의 gitignore.io 주소와 명령(`/developers/gitignore/api/...`)이 교육장 네트워크에서 열리는지 확인한다.
