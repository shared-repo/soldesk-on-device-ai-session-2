# Arduino IDE 2 설치 매뉴얼 (초안)

- 대상: 교육생, 강사
- 기준 운영체제: Windows 10 22H2 / Windows 11 (x86-64). Mac은 9절, Ubuntu Linux는 10절에서 설명합니다.
- 기준 보드: DOIT ESP32 DEVKIT V1 (실습 키트)
- 쓰는 교재: ESP32 IoT MCU (npu-esp32)와 기존 교재 "ESP32로 만드는 IoT월드 with 아두이노 IDE 2"
- 작성일: 2026-12-27 (초안)

---

## 1. 이 매뉴얼에서 하는 일

이 매뉴얼을 마치면 다음이 준비됩니다.

1. Arduino IDE 2 설치
2. USB 드라이버 확인과 보드 연결(COM 포트)
3. ESP32 보드 패키지 설치(교재 기준 버전 **3.3.13**)
4. 교재 라이브러리 설치(교재 기준 버전)
5. 시험 스케치를 보드에 올리고 시리얼 모니터로 확인

ESP32 펌웨어(스케치)는 VS Code가 아니라 **Arduino IDE 2**에서 편집하고 보드에 올립니다. Python에서 ESP32와 통신하는 실습(npu-python 8~10장)은 VS Code를 씁니다.

### 교재 기준 버전

| 항목 | 기준 버전 | 설치하는 곳 |
|---|---|---|
| Arduino IDE | 2.x | 공식 사이트 |
| esp32 by Espressif Systems (보드 패키지) | **3.3.13** | 보드 매니저 |
| 보드 선택 | DOIT ESP32 DEVKIT V1 | 도구 → 보드 |
| PubSubClient (Nick O'Leary) | 2.8 | 라이브러리 매니저 |
| ArduinoJson (Benoit Blanchon) | **6.21.6** (v7 아님) | 라이브러리 매니저 |
| DHT sensor library (Adafruit) | 1.4.7 | 라이브러리 매니저 |
| Adafruit Unified Sensor | 1.1.15 | 라이브러리 매니저 |
| Adafruit SSD1306 | 2.5.18 | 라이브러리 매니저 |
| Adafruit GFX Library | **1.13.0** (2.x 아님) | 라이브러리 매니저 |

> **최신판을 고르지 않습니다.** 보드 매니저와 라이브러리 매니저는 늘 최신판을 먼저 보여 줍니다. 위 표에 굵게 적은 세 가지(esp32 4.x, ArduinoJson 7.x, Adafruit GFX 2.x)는 최신판을 고르면 교재 코드가 컴파일되지 않거나 경고가 납니다. 이유는 npu-esp32 스타일 가이드와 3장에 있습니다.

---

## 2. 설치 전에 확인할 것

| 항목 | 기준 |
|---|---|
| 운영체제 | Windows 10 22H2 이상 또는 Windows 11, 64비트(x86-64) |
| 디스크 여유 공간 | Arduino IDE 약 600MB + ESP32 보드 패키지 약 1~2GB. **3GB 이상** 권장 |
| 관리자 권한 | 설치 방식에 따라 필요(3.2). USB 드라이버 설치에 필요할 수 있음 |
| 인터넷 | 보드 패키지와 라이브러리 내려받기에 필요 |
| USB 케이블 | **데이터 통신이 되는 케이블**. 충전 전용 케이블로는 보드가 PC에 보이지 않습니다 |

### Windows 사용자 이름에 한글이나 공백이 있는지 확인

Arduino IDE는 보드 패키지와 스케치를 사용자 폴더(`C:\Users\<사용자 이름>\...`) 아래에 둡니다. 사용자 이름에 **한글이나 공백**이 있으면 컴파일 오류가 날 수 있습니다. 확인 방법은 Miniconda 매뉴얼 2절과 같습니다(`echo %USERPROFILE%`). 해당하면 7.1에서 스케치북 위치를 바꾸고, 그래도 오류가 나면 강사에게 알립니다.

---

## 3. Windows에 Arduino IDE 2 설치하기

### 3.1 설치 파일 내려받기

1. <https://www.arduino.cc/en/software>를 엽니다.
2. **Arduino IDE 2.x**의 **Windows** 내려받기에서 **Win 10 and newer, 64 bits**(설치 프로그램, `.exe`)를 고릅니다.
3. 기부(Contribute) 화면이 나오면 **Just Download**를 눌러도 됩니다.

> **Arduino IDE 1.8.x**(옛 판)가 아니라 **2.x**를 받습니다. 교재의 화면과 메뉴는 2.x 기준입니다. Microsoft Store판도 있지만, 교재 기준은 공식 사이트의 설치 프로그램입니다.

### 3.2 설치 프로그램 실행

| 화면 | 선택 | 이유 |
|---|---|---|
| 사용권 계약 | **I Agree** | |
| 설치 방식 | **Only for me**(이 사용자만) | 관리자 권한 없이 설치됩니다. 교육장 공용 PC는 강사가 **Anyone who uses this computer**로 설치 |
| 설치 위치 | 기본값 | |
| 완료 | **Run Arduino IDE** 체크 후 **Finish** | |

처음 실행할 때 Windows 방화벽 창이 나오면 **허용**을 누릅니다. 설치 도중이나 첫 실행 때 **USB 드라이버**(Arduino, Adafruit 등)를 설치할지 묻는 창이 여러 번 나올 수 있습니다. **설치**를 누릅니다.

> **확인 필요(초안 메모)**: 설치 화면의 문구는 판마다 바뀝니다. 배포 전에 최신 설치 파일로 다시 확인하고 캡처를 넣습니다.

### 3.3 화면 언어

Arduino IDE 2는 Windows의 언어를 따라 **한국어**로 나옵니다. 교재(npu-esp32, 기존 교재)는 **한국어 메뉴 이름**을 씁니다(예: **도구 → 시리얼 모니터**). 영어로 나오면 **File → Preferences**(파일 → 기본 설정)의 **Language**에서 **한국어**를 고르고 IDE를 다시 시작합니다.

> VS Code는 매뉴얼과 교재가 영어 메뉴 이름을 기준으로 하므로 영어로 두지만(VS Code 매뉴얼 4.1), Arduino IDE는 교재가 한국어 메뉴 이름을 쓰므로 한국어로 둡니다.

---

## 4. 보드를 PC에 연결하고 포트 확인하기

### 4.1 연결

1. 데이터 통신이 되는 USB 케이블로 ESP32 보드를 PC에 연결합니다.
2. 보드의 빨간 전원 LED가 켜지는지 봅니다.

### 4.2 장치 관리자에서 COM 포트 확인

1. 시작 단추를 마우스 오른쪽 단추로 눌러 **장치 관리자**를 엽니다.
2. **포트(COM & LPT)**를 펼칩니다.
3. 다음과 비슷한 항목이 보이면 됩니다. 괄호 안의 COM 번호를 적어 둡니다.
   - `Silicon Labs CP210x USB to UART Bridge (COM3)`
   - 또는 `USB-SERIAL CH340 (COM4)`

DOIT ESP32 DEVKIT V1은 보드에 붙은 USB 변환 칩이 **CP2102**인 것이 많지만, 같은 이름의 호환 보드에는 **CH340**이 붙은 것도 있습니다. 보드의 USB 단자 옆에 있는 작은 칩의 글자로 알 수 있습니다.

### 4.3 포트가 보이지 않을 때: 드라이버 설치

| 증상 | 할 일 |
|---|---|
| 보드를 꽂아도 장치 관리자에 아무 변화가 없다 | 케이블이 충전 전용일 수 있습니다. 다른 케이블로 바꿉니다. PC의 다른 USB 단자에도 꽂아 봅니다 |
| **기타 장치**에 `CP2102 USB to UART Bridge Controller`가 노란 느낌표와 함께 보인다 | Silicon Labs의 **CP210x VCP 드라이버**를 설치합니다(<https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers>). Windows용 zip을 풀고 `CP210xVCPInstaller_x64.exe`를 실행합니다 |
| **기타 장치**에 `USB2.0-Serial`이 노란 느낌표와 함께 보인다 | CH340 칩입니다. 제조사(WCH)의 **CH341SER** 드라이버를 설치합니다 |

드라이버를 설치한 뒤 보드를 뽑았다가 다시 꽂고 4.2를 다시 합니다.

> 대부분의 Windows 10·11 PC는 보드를 꽂으면 Windows 업데이트가 드라이버를 저절로 설치합니다. 위 단계는 자동 설치가 되지 않을 때만 합니다.

> **확인 필요(강사)**: 실습 키트 보드의 USB 변환 칩 종류를 확인하고, 교육장 PC에 드라이버를 미리 설치해 둡니다.

---

## 5. ESP32 보드 패키지 설치 (3.3.13)

### 5.1 보드 패키지 주소 추가

1. **파일 → 기본 설정**(File → Preferences)을 엽니다(`Ctrl+,`).
2. **추가 보드 관리자 URL**(Additional boards manager URLs) 칸에 다음 주소를 넣고 **확인**을 누릅니다.

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

이미 다른 주소가 있으면 칸 오른쪽의 단추를 눌러 새 줄에 넣습니다.

> **확인 필요(초안 메모)**: Arduino IDE 2의 기본 목록에도 `esp32 by Espressif Systems`가 들어 있어 주소를 넣지 않아도 보일 수 있습니다. 기본 목록에 3.3.13이 있는지 확인하고, 있으면 이 단계를 "선택"으로 바꿉니다.

### 5.2 보드 패키지 설치

1. 왼쪽 막대의 **보드 매니저**(두 번째 아이콘, `Ctrl+Shift+B`)를 누릅니다.
2. 검색 칸에 `esp32`를 입력합니다.
3. **esp32 by Espressif Systems**를 찾습니다. **Arduino ESP32 Boards**(by Arduino)는 다른 패키지이므로 고르지 않습니다.
4. 버전 목록에서 **3.3.13**을 고르고 **설치**를 누릅니다. 최신판(4.x)이 기본으로 선택되어 있으므로 **꼭 바꿉니다.**
5. 내려받는 양이 많아 수 분 이상 걸립니다. 아래쪽 **출력**(Output) 창에 설치 완료가 나올 때까지 기다립니다.

설치가 끝나면 보드 매니저의 esp32 항목에 `3.3.13 installed`가 보입니다.

> **업데이트 알림을 누르지 않습니다.** IDE 오른쪽 아래에 "업데이트할 보드/라이브러리가 있습니다" 알림이 나와도 **나중에**를 누릅니다. 업데이트하면 교재 기준 버전이 바뀝니다. 실수로 업데이트했으면 보드 매니저에서 다시 3.3.13을 골라 설치합니다.

### 5.3 보드와 포트 고르기

1. **도구 → 보드 → esp32 → DOIT ESP32 DEVKIT V1**을 고릅니다. 목록이 길면 위쪽 보드 선택 상자에 `DOIT`를 입력해 찾습니다.
2. **도구 → 포트**에서 4.2에서 적어 둔 COM 번호를 고릅니다.
3. IDE 위쪽의 보드 선택 상자에 `DOIT ESP32 DEVKIT V1`과 COM 번호가 함께 보이면 됩니다.

---

## 6. 라이브러리 설치

npu-esp32 3장(기존 교재 6장의 MQTT, 12장의 JSON 포함)에서 씁니다. 처음 수업 날 미리 설치해 두어도 됩니다.

1. 왼쪽 막대의 **라이브러리 매니저**(세 번째 아이콘, `Ctrl+Shift+I`)를 누릅니다.
2. 1절 표의 라이브러리를 하나씩 검색합니다. **이름과 만든 사람(by ...)이 표와 같은 것**을 고릅니다.
3. 버전 목록에서 **표의 버전**을 고르고 **설치**를 누릅니다.
4. "필요한 라이브러리(dependencies)도 함께 설치할까요?" 창이 나오면:
   - **DHT sensor library**: **모두 설치**(Install all). Adafruit Unified Sensor가 함께 설치됩니다. 함께 설치된 판이 1.1.15가 아니면 Adafruit Unified Sensor를 검색해 1.1.15로 바꿉니다.
   - **Adafruit SSD1306**: **모두 설치**를 누르면 Adafruit GFX의 **최신판(2.x)**이 함께 설치될 수 있습니다. 설치 뒤 **Adafruit GFX Library**를 검색해 **1.13.0**으로 바꿉니다. 또는 Adafruit GFX Library 1.13.0을 **먼저** 설치하고 SSD1306을 설치하면서 **설치하지 않고 계속**(Install without dependencies)을 고르는 방법도 있습니다. 이때 SSD1306에 필요한 Adafruit BusIO도 따로 설치해야 하는지 확인합니다.

> **ArduinoJson은 6.21.6**을 고릅니다. 기본값은 v7입니다. v7이 설치된 채 교재 코드를 컴파일하면 `StaticJsonDocument`에서 "deprecated" 경고가 납니다(npu-esp32 3장 문제 해결).

> **확인 필요(초안 메모)**: Adafruit SSD1306 2.5.18이 함께 설치하는 라이브러리(Adafruit GFX, Adafruit BusIO)의 판과 순서를 실제 IDE에서 확인하고 4번의 안내를 하나로 정리합니다.

설치한 라이브러리와 판은 라이브러리 매니저 검색 칸 위의 **유형: 설치됨**(Type: Installed)으로 모아 볼 수 있습니다.

---

## 7. 설정 (권장)

**파일 → 기본 설정**에서 바꿉니다.

| 항목 | 권장 | 이유 |
|---|---|---|
| 스케치북 위치 | 사용자 이름에 한글·공백이 있으면 `C:\npu\arduino`처럼 영문 경로로 바꿈 | 2절 참고. 라이브러리도 이 폴더의 `libraries` 아래에 설치됩니다 |
| 컴파일 중 자세한 출력 보이기 / 업로드 | 둘 다 켬 | 오류가 났을 때 원인을 찾기 쉽습니다. 강사에게 물을 때 이 출력을 보여 줍니다 |
| 컴파일러 경고 | 기본값 | |
| 편집기 글꼴 크기 | 원하는 크기 | 프로젝터 수업에서는 크게 |

> 스케치북 위치를 바꾸면 이미 설치한 라이브러리가 안 보일 수 있습니다. **라이브러리 설치(6절) 전에** 바꿉니다.

---

## 8. 시험 스케치로 확인하기

보드의 파란 LED(GPIO 2에 연결된 보드 LED)를 깜빡이고, 시리얼 모니터에 글자를 보내는 짧은 스케치입니다. **부품을 아직 연결하지 않은 보드**로 합니다.

1. **파일 → 새 스케치**를 엽니다.
2. 내용을 모두 지우고 다음을 입력합니다.

```arduino
// setup_check.ino
const int LED_PIN = 2;  // DOIT ESP32 DEVKIT V1의 보드 LED

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  Serial.println("LED on");
  delay(1000);
  digitalWrite(LED_PIN, LOW);
  Serial.println("LED off");
  delay(1000);
}
```

3. `Ctrl+S`로 저장합니다. 이름은 `setup_check`로 합니다(영문).
4. 위쪽 **확인**(✓, `Ctrl+R`) 단추로 컴파일합니다. 처음에는 1~3분 걸립니다. 아래 출력 창에 메모리 사용량이 나오면 성공입니다.
5. **업로드**(→, `Ctrl+U`) 단추로 보드에 올립니다. 출력 창에 `Connecting...`이 나오고 `Hard resetting via RTS pin...`으로 끝나면 성공입니다.
6. **도구 → 시리얼 모니터**(`Ctrl+Shift+M`)를 엽니다. 오른쪽의 통신 속도를 **115200 baud**로 맞춥니다.
7. 보드의 파란 LED가 1초마다 깜빡이고, 시리얼 모니터에 다음이 1초마다 나오면 준비가 끝났습니다.

```text
LED on
LED off
LED on
LED off
```

> `Connecting......` 뒤에 점만 계속 찍히다 실패하면, 업로드 중 `Connecting...`이 보일 때 보드의 **BOOT** 단추를 누르고 있다가 `Writing at ...`이 나오면 뗍니다(11절).

> 시리얼 모니터에 알 수 없는 글자가 나오면 통신 속도가 115200이 아닌 것입니다. 보드를 리셋할 때(**EN** 단추) 처음에 깨진 글자가 조금 나오는 것은 정상입니다.

---

## 9. Mac에서 설치하기

### 9.1 설치

1. <https://www.arduino.cc/en/software>에서 **macOS** 내려받기를 고릅니다. **Apple Silicon**(M1~M4 등)과 **Intel** 판이 따로 있습니다. 칩은  메뉴 → **이 Mac에 관하여**에서 확인합니다.
2. `.dmg`를 열고 **Arduino IDE**를 **응용 프로그램** 폴더로 끌어 놓습니다.
3. 응용 프로그램에서 실행합니다. "인터넷에서 다운로드한 앱" 창이 나오면 **열기**를 누릅니다.

### 9.2 포트 확인

보드를 연결하고 **도구 → 포트**를 봅니다. 다음과 비슷한 이름이 보이면 됩니다.

- `/dev/cu.SLAB_USBtoUART` 또는 `/dev/cu.usbserial-0001` (CP2102)
- `/dev/cu.wchusbserial...` 또는 `/dev/cu.usbserial-...` (CH340)

`/dev/tty.`로 시작하는 이름이 함께 보이면 **`/dev/cu.`**로 시작하는 쪽을 고릅니다.

보이지 않으면 Silicon Labs의 CP210x 드라이버(macOS용) 또는 WCH의 CH34x 드라이버를 설치하고, **시스템 설정 → 개인정보 보호 및 보안**에서 드라이버(시스템 확장)를 **허용**한 뒤 Mac을 다시 시작합니다.

> **확인 필요(초안 메모)**: 최신 macOS에서 CP2102·CH340 보드가 드라이버 설치 없이 인식되는지 실습 키트 보드로 확인합니다.

### 9.3 Mac에서 다른 점

| 항목 | Windows | Mac |
|---|---|---|
| 기본 설정 | 파일 → 기본 설정 (`Ctrl+,`) | Arduino IDE → 기본 설정 (`Cmd+,`) |
| 확인 / 업로드 | `Ctrl+R` / `Ctrl+U` | `Cmd+R` / `Cmd+U` |
| 시리얼 모니터 | `Ctrl+Shift+M` | `Cmd+Shift+M` |
| 포트 이름 | `COM3` 등 | `/dev/cu.usbserial-...` 등 |
| 스케치북 기본 위치 | `문서\Arduino` | `~/Documents/Arduino` |

---

## 10. Ubuntu Linux에서 설치하기

Ubuntu 22.04·24.04(x86-64) 데스크톱 기준입니다.

### 10.1 설치 (AppImage)

1. <https://www.arduino.cc/en/software>에서 **Linux AppImage 64 bits (X86-64)**를 내려받습니다.
2. AppImage를 실행하는 데 필요한 패키지를 설치합니다.

```bash
# Ubuntu 22.04
sudo apt install libfuse2
# Ubuntu 24.04
sudo apt install libfuse2t64
```

3. 실행 권한을 주고 실행합니다.

```bash
cd ~/Downloads
chmod +x arduino-ide_*_Linux_64bit.AppImage
./arduino-ide_*_Linux_64bit.AppImage
```

> **Ubuntu 24.04에서 실행되지 않을 때**: AppImage가 바로 꺼지거나 `The SUID sandbox helper binary was found, but is not configured correctly` 같은 오류가 나면 `--no-sandbox`를 붙여 실행합니다. **확인 필요(초안 메모)**: 이 문제와 해결 방법은 Ubuntu와 Arduino IDE 판에 따라 다르므로 배포 전에 확인합니다.

> Ubuntu의 `apt install arduino`나 App Center의 Arduino는 옛 판(1.8.x)일 수 있습니다. 공식 사이트의 2.x를 씁니다.

### 10.2 USB 포트 권한

Ubuntu에서는 일반 사용자가 USB 시리얼 포트(`/dev/ttyUSB0`)에 바로 쓸 수 없어 업로드가 `Permission denied`로 실패합니다. 처음 한 번 사용자를 `dialout` 그룹에 넣습니다.

```bash
sudo usermod -aG dialout $USER
```

**로그아웃했다가 다시 로그인**한 뒤 업로드합니다.

### 10.3 CH340 보드가 잠깐 보였다 사라질 때

Ubuntu 22.04 이후에서 CH340 보드의 포트가 보였다가 바로 사라지면, 점자 단말기용 프로그램 `brltty`가 포트를 가져간 것일 수 있습니다. 점자 단말기를 쓰지 않는다면 지웁니다.

```bash
sudo apt remove brltty
```

보드를 뽑았다가 다시 꽂고 `ls /dev/ttyUSB*`로 포트가 남아 있는지 봅니다.

### 10.4 Ubuntu에서 다른 점

- 포트 이름: `/dev/ttyUSB0`(CP2102·CH340)
- 단축키는 Windows와 같습니다(`Ctrl` 기준).
- 스케치북 기본 위치: `~/Arduino`

---

## 11. 문제 해결

| 증상 | 원인과 해결 |
|---|---|
| **도구 → 포트**가 회색이거나 비어 있다 | 4.3을 봅니다(케이블, 드라이버). Ubuntu는 10.2·10.3 |
| 보드 목록에 `DOIT ESP32 DEVKIT V1`이 없다 | 5.2의 보드 패키지 설치가 끝나지 않았습니다. 보드 매니저에서 `3.3.13 installed`인지 확인합니다 |
| 업로드에서 `Failed to connect to ESP32: No serial data received` / `Wrong boot mode detected` | 업로드 중 `Connecting...`이 나올 때 **BOOT** 단추를 누르고 있다가 쓰기가 시작되면 뗍니다. 부품(특히 GPIO 2, 12, 15 같은 스트래핑 핀의 부품)이 연결되어 있으면 빼고 다시 해 봅니다(npu-esp32 2장) |
| 업로드에서 `could not open port 'COM3'` / `Access is denied` / `Port is busy` | 다른 프로그램이 포트를 쓰고 있습니다. 시리얼 모니터를 연 **다른 IDE 창**, Python 프로그램(npu-python의 시리얼 실습), 다른 터미널을 닫고 다시 업로드합니다 |
| 업로드가 중간에 실패한다(`A fatal error occurred: ... timed out`) | 케이블이나 USB 허브 문제일 수 있습니다. PC 본체의 USB 단자에 직접 꽂습니다. **도구 → Upload Speed**를 `115200`으로 낮춰 봅니다 |
| `timerBegin`, `timerAlarmWrite`에서 컴파일 오류 | 보드 패키지 2.x용 코드입니다. 교재는 3.x 함수를 씁니다(npu-esp32 1.5) |
| 컴파일 오류가 보드 패키지 4.x에서 난다 | 보드 매니저에서 esp32를 **3.3.13**으로 바꿉니다(5.2) |
| `StaticJsonDocument`에서 "deprecated" 경고 | ArduinoJson v7입니다. **6.21.6**으로 바꿉니다(6절) |
| `Adafruit_GFX.h` 관련 컴파일 오류 | Adafruit GFX 2.x가 설치되었을 수 있습니다. **1.13.0**으로 바꿉니다(6절) |
| `exec: "python": executable file not found` 또는 경로에 한글이 보이는 오류 | 사용자 이름이나 스케치 경로에 한글·공백이 있는지 봅니다(2절, 7절) |
| 시리얼 모니터에 깨진 글자만 나온다 | 통신 속도를 115200으로 맞춥니다. 스케치의 `Serial.begin(115200)`과 같아야 합니다 |
| 보드 패키지 설치가 매우 느리거나 실패한다 | 교육장 네트워크 문제일 수 있습니다. 강사에게 알립니다 |

막히면 오래 붙잡지 말고 **컴파일·업로드 출력 전체**를 복사해 강사에게 보여 줍니다(7절의 "자세한 출력" 설정).

---

## 12. 강사용 점검표 (ESP32 수업 첫날)

- [ ] 모든 PC에 Arduino IDE **2.x**가 설치되어 있고 화면 언어가 한국어다
- [ ] 실습 키트 보드의 USB 변환 칩(CP2102 / CH340)을 확인했고, 장치 관리자에 COM 포트가 보인다
- [ ] 보드 매니저의 esp32가 **3.3.13**이다(4.x 아님)
- [ ] 라이브러리 6개가 1절 표의 판이다. 특히 ArduinoJson **6.21.6**, Adafruit GFX **1.13.0**
- [ ] 8절의 시험 스케치를 올려 LED가 깜빡이고 시리얼 모니터에 글자가 나온다
- [ ] 데이터 통신이 되는 여분의 USB 케이블을 준비했다
- [ ] 보드 패키지와 라이브러리를 업데이트하지 말라고 안내했다

---

## 초안 메모 (배포 전 정리)

1. 3.2: 최신 Arduino IDE 2 설치 파일로 설치 화면을 다시 확인하고 캡처를 넣는다.
2. 4.3: 실습 키트 보드의 USB 변환 칩을 확인하고, 교육장 PC에 드라이버를 미리 설치할지 정한다.
3. 5.1: Arduino IDE 2의 기본 보드 목록에 esp32 3.3.13이 있는지 확인하고, 있으면 URL 추가를 선택 단계로 바꾼다.
4. 6절: Adafruit SSD1306 2.5.18이 함께 설치하는 라이브러리(GFX, BusIO)의 판과 순서를 실제로 확인해 안내를 정리한다. 스타일 가이드의 표에 Adafruit BusIO가 없으므로, 기준 버전에 넣을지 정한다(넣으면 npu-esp32 스타일 가이드 변경).
5. 9.2: 최신 macOS에서 드라이버 없이 인식되는지 확인한다.
6. 10.1: Ubuntu 24.04에서 AppImage 실행 문제(`libfuse2t64`, `--no-sandbox`)를 확인한다.
7. 교육장 인터넷이 느리면 보드 패키지와 라이브러리를 미리 설치해 둔 PC 이미지나 오프라인 설치 방법을 준비할지 정한다.
8. npu-esp32 스타일 가이드는 "위 버전 조합은 하네스가 컴파일해 보지 않았다"고 적었다. 8절의 시험 스케치와 교재 코드를 강사가 실습 키트로 확인한다.
