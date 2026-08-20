# Step 0 결과 — 장치 열거 (2026-08-20)

가드레일 §7에 따라 **검증된 사실**과 **추론**을 엄격히 구분한다.
아래 "사실" 항목은 전부 이 맥에서 실제 명령 출력으로 확인됨. 원본 로그는 `logs/`.

---

## A. 검증된 사실

### A-1. 독 연결 상태
```
Thunderbolt Bus 0 / Receptacle 1
WD_BLACK D50 Game Dock — Western Digital Technologies
Mode: Thunderbolt 3, Speed: 40 Gb/s
Firmware Version: 61.61
Link Controller Firmware Version: 1.43.0
Device ID 0x4, Vendor ID 0x000B, UID 0x000B1227BC810500
```

### A-2. 독 USB 트리 전체 (VID:PID)

| 장치 | VID:PID | class | 정체 |
|---|---|---|---|
| Game Dock USB3.1 PD Hub | 1058:263F | 9 | 허브 |
| Game Dock USB3.1 Hub | 1058:2641 | 9 | 허브 |
| Game Dock USB2.0 PD Hub | 1058:263E | 9 | 허브 |
| Game Dock USB2.0 Hub | 1058:2640 | 9 | 허브 |
| USB 10/100/1000 LAN | 0BDA:8153 | 0 | Realtek 이더넷 |
| USB Audio | 0BDA:48F0 | 0 | Realtek 오디오 |
| **WD_BLACK D50** | **1058:2650** | **0** | **정체불명 ①** |
| **WD_BLACK D50** | **1058:2664** | **0** | **정체불명 ②** |

독 외 사용자 주변기기(참고): ASMT105x 174C:55AA(외장 HDD 브릿지),
Razer Naga V2 1532:00B4, Telink 수신기 248A:8073, USB2.0 허브 05E3:0608.

### A-3. 저장장치는 셋 다 위 두 장치가 아님

| 볼륨 | 프로토콜 | 노드 | 실체 |
|---|---|---|---|
| `sn740` 2.05TB | PCI-Express | `/dev/disk6` | **독 내장 NVMe** (WD PC SN740 SDDPTQE-2T00) |
| `BLUE 2TB HDD` | USB | — | 외장 HDD (ASMT105x 브릿지) |
| `APPLE SSD AP1024R` | Apple Fabric | `/dev/disk0` | 맥 내장 |

독 내장 SSD는 PCIe 경유이므로 **USB 트리에 존재하지 않는다.**
따라서 `1058:2650` / `1058:2664`는 저장장치일 수 없다.

보강 근거: 두 장치 모두 `USBSpeed=1`, `UsbLinkSpeed=12000000`
= **12 Mbps 풀스피드(USB 1.1)**. 저장장치가 붙을 수 없는 대역폭이다.

### A-4. 정체불명 장치 ① — `1058:2650`

```
USB Product Name: "WD_BLACK D50",  bcdDevice 0x1070,  시리얼 없음
Composite Device, bNumConfigurations 1
  IF0: bInterfaceClass=3 (HID), SubClass=0, Protocol=0, bNumEndpoints=2
```
SubClass/Protocol 0 = 부트 키보드·마우스 아님. IN+OUT 엔드포인트 보유.

HID 리포트 디스크립터 (원본):
```
06FF00 0901 A101
  8501 0901 150025017508 9501 B182   8501 0901 9182
  8502 0902 150025017508 9501 B182   8502 0902 9182
  8503 0903 150025017508 9501 B182   8503 0903 9182
  8504 0904 150025017508 9501 B182   8504 0904 9182
  8505 0905 1500250175018182  0905 7501 B182  7507 8183  8505 7507 B183
  8506 0906 1500250175018182  0906 7501 B182  7507 8183  8506 7507 B183
  8507 0907 150026FF00 7508 9504 8182   8507 0907 B182
C0
```
디코딩:
```
Usage Page (Vendor-Defined 0xFF00), Collection (Application)
  Report ID 1,2,3,4 : 1바이트, 논리 0~1, Feature(볼라타일) + OUTPUT
  Report ID 5,6     : 1비트 INPUT + Feature, 7비트 패딩
  Report ID 7       : 4바이트, 논리 0~255, INPUT + Feature
```
크기 확인: MaxOutputReportSize=2, MaxInputReportSize=5, MaxFeatureReportSize=5 (전부 정합)

### A-5. 정체불명 장치 ② — `1058:2664`

```
USB Product Name: "WD_BLACK D50",  bcdDevice 0x0100,  시리얼 "9876543210"
Composite Device
  IF0: bInterfaceClass=255 (0xFF 벤더 클래스), SubClass=255, Protocol=255, bNumEndpoints=0
  IF1: bInterfaceClass=3 (HID), bNumEndpoints=1
```

HID 리포트 디스크립터 (원본):
```
0672FF 09A1 A101 85EC 0910 150026FF00 7508 9540 8102
                       0911 150026FF00 7508 9540 9102 C0
```
디코딩:
```
Usage Page (Vendor-Defined 0xFF72), Collection (Application)
  Report ID 0xEC : 64바이트 INPUT + 64바이트 OUTPUT
```
MaxInputReportSize=65, MaxOutputReportSize=65 (리포트 ID 1 + 페이로드 64, 정합)

### A-6. 온도 계측 경로 확보 — **sudo 불필요**

`smartctl 7.5` (`/opt/homebrew/bin/smartctl`)로 `/dev/disk6` 직접 읽기 성공:
```
Model Number:                    WD PC SN740 SDDPTQE-2T00
NVMe Version:                    1.4
Warning  Comp. Temp. Threshold:  84 Celsius
Critical Comp. Temp. Threshold:  88 Celsius

Temperature:                     50 Celsius   ← composite
Temperature Sensor 1:            68 Celsius   ← 별도 센서, 18도 높음
Temperature Sensor 2:            50 Celsius

Warning  Comp. Temperature Time:  59   (분, 누적)
Critical Comp. Temperature Time:  39   (분, 누적)
Power On Hours:                 1,245
Percentage Used:                   0%
Media and Data Integrity Errors:   0
```

**A-6-a. 이 드라이브는 이미 실사용 중 과열한 이력이 있다.**
84°C 초과 누적 59분, 88°C 초과 누적 39분. 리뷰어 이야기가 아니라 이 기기의 실측 이력이다.

**A-6-b. Composite 온도는 실제 핫스팟을 ~18°C 과소평가한다.**
아이들 상태에서 composite 50°C인데 Sensor 1은 68°C.
계측 하네스와 데몬 임계값은 **Sensor 1 기준**으로 잡아야 한다.

---

## B. 추론 (미검증 — 반드시 실험으로 확인할 것)

- **B-1.** `1058:2664`의 64바이트 파이프(0xFF72/0xEC)가 RGB 13종 패턴 제어 채널일 것이다.
  → 근거: 풍부한 페이로드 크기가 패턴·색상 제어에 적합. **캡처로 검증 필요.**
- **B-2.** `1058:2650`의 OUTPUT 리포트 4개(ID 1~4)는 각각 독립적인 on/off 토글일 것이다.
  → 논리 최대값이 1인 1바이트 OUTPUT이라는 점에서. **의미는 전혀 미상.**
  → 팬일 수도, 포트 전원일 수도, LED 뱅크일 수도, 무관한 것일 수도 있다.
- **B-3.** `1058:2650`의 Report ID 7 (4바이트 INPUT)은 상태 텔레메트리일 것이다.
  → 온도/RPM/전압 등 후보. **바이트 의미 전부 미상.**
- **B-4.** 시리얼 `9876543210`은 실제 시리얼이 아니라 MCU 기본값으로 보인다.

## C. 가설 판정 갱신

| 가설 | 상태 |
|---|---|
| 핵심 가설: 호스트→독 명령 채널 실재 | **강하게 지지됨** — HID 2개 + 벤더 클래스 1개 확인 |
| (c) 순수 하드웨어 서미스터 회로 | **약화** — 다만 채널 존재가 팬 제어를 증명하진 않음 (RGB만일 수 있음) |
| (a) Windows 임계값도 85°C 이상 | 미검증 — Step 2 필요 |
| (b) Dashboard 실행 중일 때만 동작 | 미검증 — Step 2 필요 |

## D. 주의사항

- **USB Overdrive**(`com.usboverdrive.dext`)가 시스템에 설치되어 HID 장치를 가로챈다.
  로그상 `USB Audio` HID에 이미 붙어 있음. `1058:2650`/`2664` 오픈 시 충돌 가능.
- 쓰기(OUTPUT/SET_FEATURE)는 가드레일 §7에 따라 **건별 사람 승인 후에만.**
  현재까지 수행한 동작은 전부 읽기 전용이다.
