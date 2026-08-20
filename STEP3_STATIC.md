# Step 3 결과 — Dashboard 정적 분석 (2026-08-20)

가드레일 §7 준수. **바이너리를 단 한 번도 실행하지 않았다.** 해제·파싱·디스어셈블만 수행.
검증된 사실과 추론을 구분해 기록한다.

---

## A. 확보 경위

### A-1. 배포처 조사 결과
- 레거시 `wddashboarddownloads.wdc.com` 인증서 **만료**
  (Amazon 발급, CN 일치, `notAfter=2025-11-27` → 진짜 WD 호스트이나 EOL 후 방치)
- 그러나 해당 CDN과 `sddashboarddownloads.sandisk.com`이 **바이트 동일 파일**을 서빙:
  - `content-length` 완전 일치 (3,212,488 / 116,096,200)
  - 첫 1MB SHA-256 일치: `456d28e870f23052434343b127284475f04bca9477a7d0ee1667a37a889037ab`
  - 별도 레거시 빌드는 전부 HTTP 403 (부재)
- → 검증 꺼진 전송을 쓸 이유가 없어져 **유효 인증서 호스트에서만** 취득

### A-2. 취득물
```
파일: DashboardSetupSA.exe   116,096,200 bytes
SHA-256: 37ee0535ba997b6590152bcf1e87f7f64a90bf012763a3f45b9d0331caa658e7
출처: https://sddashboarddownloads.sandisk.com/wdDashboard/DashboardSetupSA.exe
```

### A-3. Authenticode 서명 검증 — **통과**
```
Signer : CN=Sandisk Technologies, Inc  (EV: businessCategory=Private Organization,
         jurisdictionST=Delaware, serialNumber=2960740)
Issuer : DigiCert Trusted G4 Code Signing RSA4096 SHA384 2021 CA1
Timestamp: 2026-03-02 06:07:54 GMT (DigiCert G4 TimeStamping)
Current message digest == Calculated message digest   → 변조 없음
Signature CRL verification: ok
Signature verification: ok  →  Succeeded
```
전송 계층 신뢰와 무관하게 바이너리 진위 확립.

### A-4. 해제 경로
```
DashboardSetupSA.exe  (.NET "DashboardBootstrapper", PE32)
 └ .text 섹션에 ZIP 2개 연접 (EOCD 파싱으로 경계 역산)
    ├ zip1  2,156,696 B → DashboardNotificationManager.exe 외
    └ zip2 112,883,112 B → 앱 본체 (Qt5 기반 네이티브 C++)
         ├ Dashboard.exe            15,008,456 B
         ├ pcie_dll.dll                472,776 B
         ├ loki_hal_setup.exe        1,914,816 B  (WiX Burn 번들)
         │   └ WixAttachedContainer → AacSetup.msi
         │        └ HAL_DLL_X64 / HAL_DLL_X86 / AsusInstallVerifier.exe
         ├ azeroth_hal_setup.exe    1,878,840 B
         └ enable\*.bkp             (JSON 장치 지원 테이블)
```
버전: `#define DASHBOARD_VERSION "5.2.2.3"`

---

## B. 검증된 사실

### B-1. 우리 장치 ①의 정체가 WD 자체 설정으로 확정됨

`enable\model.bkp` 는 VID/PID **십진 키** 장치 테이블 (엔트리 136개).
`vid4184pid9808` = `0x1058:0x2650` = **우리가 Step 0에서 찾은 장치 ①**:

```json
{
  "criteria": "vid4184pid9808",
  "friendly_name": "WD_BLACK D50 Game Dock",
  "is_gaming": true,
  "hub": true,
  "image_name": "loki_icon.png",
  "features": { "temperature": true, "smart": true, "trim": true,
                "firmware_update": true, ... 총 19개 },
  "third_party_rgb_enables": {
    "aura_rgb": true, "fusion_rgb": true, "mystic_rgb": true, "razer_rgb": true
  }
}
```
→ 내부 코드네임 **`loki`**. 따라서 `loki_hal_setup.exe`가 이 독의 HAL.
→ 장치 ② `0x1058:0x2664`(=pid 9828)는 이 테이블에 **없음**.

### B-2. 설정 어휘 전체에 팬 키가 존재하지 않음

`enable\*.bkp` 전체를 파싱해 수집한 고유 키 **50개**:
```
additional_software, application_update, asmedia_bridge_reset, aura_rgb, brand,
capacity, carnage_rgb, criteria, directstorage, disable_but_display_gaming_mode,
drive_details, erase_drive, expected_interface, features, ffu_activate_immediate,
firmware_header, firmware_update, firmware_update_usb, friendly_name,
frozen_format, frozen_sanitize, fusion_rgb, gaming_mode_disabled, hub, image_name,
image_type, intelligent_gaming_mode_disabled, interface_speed, is_gaming,
life_remaining, mystic_rgb, no_gaming_two_lang, performance, performance_chart,
quirks, razer_rgb, reboot_after_ffu, rgb_type, self_test, smart, sub,
switch_power_mng_fw, system_details, temperature, third_party_rgb_enables, trim,
use_ffu_granularity, volumes, vuc_impl, write_caching
```
팬/냉각 관련 키: **0개**. `temperature`는 SMART 온도 *표시* 기능 플래그.

### B-3. D50의 RGB HAL은 ENE Technology 제품

`loki_hal_setup.exe` → WiX Burn 매니페스트:
```
Log Prefix   : ENE_QSI_Loki_HAL
DisplayName  : ENE_QSI_Loki_HAL   Version 1.0.3.0
Publisher    : ENE TECHNOLOGY INC.
```
내부 `AacSetup.msi` 메타데이터:
```
Subject : "Ene QSI Loki RGB LED ctrl"
Author  : ENE TECHNOLOGY INC.
Comments: ENE_QSI_Loki_HAL ver:1.0.3.0 Copyright 2017 ENE TECHNOLOGY INC.
내용물  : AsusInstallVerifier.exe, HAL_DLL_X64, HAL_DLL_X86
```

HAL DLL PE 파싱 결과:
```
내부 DLL명 : IAacLedDeviceHal.dll
익스포트   : DllCanUnloadNow, DllGetClassObject, DllInstall,
             DllRegisterServer, DllUnregisterServer   (COM 인프로세스 서버)
임포트     : SETUPAPI, KERNEL32, ADVAPI32, ole32, OLEAUT32, WINUSB.DLL
```
→ **WinUSB** 사용 = 벤더 클래스 인터페이스에 바인딩.
  이는 장치 ② `0x1058:0x2664`의 IF0(class 0xFF, 엔드포인트 0)와 정확히 일치.
→ HAL의 이름과 MSI Subject 모두 **LED 전용**임을 명시.

### B-4. 장치 ②는 ASUS Aura USB 프로토콜과 규격 일치

OpenRGB 위키의 Aura USB 규격 대 우리 실측:

| 항목 | Aura USB 규격 | `1058:2664` 실측 |
|---|---|---|
| 메시지 길이 | 65바이트 고정, 0 패딩 | MaxInput/OutputReportSize = **65** |
| 전 명령 선두 바이트 | **0xEC** | Report ID **0xEC** |

문서화된 opcode (byte 0x01 위치):
```
0x82  펌웨어 식별 문자열 요청       0x02  그 응답 (예: "AUTA0-S072-0101")
0xB0  설정 테이블 조회             0x30  그 응답 (60바이트)
0x36  색상 설정                    0x35  펌웨어 업데이트 개시
```
→ 이 opcode 집합에 **팬 관련 명령은 없음.**

### B-5. Dashboard 본체는 HID/WinUSB를 직접 쓰지 않음

`Dashboard.exe` 임포트 DLL 전량(29개) 파싱 결과, 장치 접근 관련은 **`SETUPAPI.dll` 하나뿐**.
`hid.dll` 없음, `winusb.dll` 없음. `CFGMGR32`(구성 관리자), `ole32`/`OLEAUT32`(COM) 존재.
→ 본체는 장치를 **열거·식별**만 하고, RGB는 COM으로 ENE HAL에 위임하는 구조.
→ 장치 ①의 OUTPUT 리포트 4개를 HID API로 건드리는 코드가 Dashboard 본체에 없음.

### B-6. `pcie_dll.dll` 익스포트 361개 — 팬 0건 (대조군 유효)

C++ 맹글링 심볼이 전부 보존된 상태에서 정규식 검색:

| 분류 | 건수 | 예시 |
|---|---|---|
| 팬/냉각 (`fan\|cool\|rpm\|tach\|pwm\|blower`) | **0** | — |
| LED/RGB | **8** | `Asmt_Bridge_ControlLed`, `LED_Para_Read/Write`, `Set_Led_Setting_5012`, `Vuc_DAS_Light_Idle_Control` |
| 온도 | 1 | `Set_Virtual_Temp_5012` (펌웨어 테스트용 가상온도 주입) |

**대조군 성립**: 동일 방법이 LED 심볼 8개를 정확히 찾아냈으므로,
팬 0건은 방법 실패가 아니라 **실제 부재**를 가리킨다.

> 방법론 주의: Step 3 초반 `strings` 기반 검사는 대조군(RGB 문자열)도 0건이 나와
> **무효**였다. `loki_hal_setup.exe`는 엔트로피 7.65(압축), `Dashboard.exe`는 Qt 리소스
> 압축 탓. 그 단계의 "팬 0건"은 증거로 쓰지 않았다. 익스포트 테이블 검사만이 유효하다.

---

## C. 가설 판정 갱신

| 가설 | 이전 | 현재 | 근거 |
|---|---|---|---|
| **핵심: 팬 제어 로직이 호스트(Dashboard)에 있다** | 강하게 지지 | **반증됨** | B-2, B-5, B-6 |
| (c) 순수 하드웨어 서미스터 / 독 펌웨어 자체 로직 | 약화 | **가장 유력** | 소프트웨어 경로에 팬 흔적 전무 |
| (b) Dashboard 실행 중일 때만 팬 동작 | 미검증 | **가능성 낮음** | 팬 코드 자체가 없음 |
| (a) Windows 임계값도 85°C 이상 | 미검증 | 미검증 | Step 2로만 확인 가능 |

**Step 0에서 "호스트→독 명령 채널 실재"는 여전히 사실이다.**
다만 그 채널의 용도가 정적 분석 결과 **RGB 전용**으로 밝혀졌다.
채널의 존재가 팬 제어를 함의하지 않는다는 Step 0 당시의 유보가 옳았다.

---

## D. 남은 미해결 (추론 — 미검증)

- **D-1.** 장치 ① `1058:2650`의 OUTPUT 리포트 4개(ID 1~4, 논리 0~1)의 용도는 **여전히 미상**.
  Dashboard 스택 어디에서도 이를 구동하지 않는다. 가능성:
  (i) 독 펌웨어 내부용, (ii) 미발견 별도 컴포넌트, (iii) 사용되지 않는 잔재.
- **D-2.** 장치 ①의 Report ID 7(4바이트 INPUT), ID 5·6(상태 비트)의 의미 미상.
  → **2026-08-20 관측 착수. `STEP4_TELEMETRY.md` 참조.**
- **D-3.** `azeroth_hal_setup.exe`는 미분석 (다른 제품군 HAL로 추정).
- **D-4.** 서드파티 RGB 연동(Razer/Aura/Fusion/Mystic) 경로는 미분석.
  단 B-4에 따라 Aura 프로토콜이므로 팬 명령이 있을 자리가 아님.

---

## E. 프로젝트 전망에 대한 함의

브리핑 §8은 소프트웨어 경로 성공 확률을 10~15%로 잡았다.
**Dashboard 기반 경로에 한정하면 이 값은 실질적으로 0에 가깝다** — 제어할 코드가 없다.

남은 소프트웨어 가능성은 두 갈래뿐이다.
1. 독 펌웨어가 자체 임계값으로 팬을 돌리는데 그 값이 너무 높다
   → 호스트 소프트웨어로는 손댈 수 없음 (펌웨어 쓰기는 §7 금지)
2. 장치 ①의 미상 OUTPUT 토글 중 하나가 팬 전원
   → 근거 없는 추측. 검증하려면 §7이 금지한 미지 opcode 쓰기가 필요

따라서 **브리핑 §8의 물리 대안이 목표 달성의 주 경로로 승격되어야 한다.**
A-6-a의 과열 실측 이력(84°C 초과 59분, 88°C 초과 39분)을 고려하면 더욱 그렇다.
