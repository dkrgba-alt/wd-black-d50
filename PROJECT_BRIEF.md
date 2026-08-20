# WD_BLACK D50 팬 제어 프로젝트 — 인수인계 브리핑

> 이 문서를 프로젝트 디렉토리에 `CLAUDE.md` 또는 `PROJECT_BRIEF.md`로 저장한 뒤
> Claude Code 세션을 시작하면 컨텍스트가 이어집니다.

---

## 1. 목표

**맥북(M1 Pro, macOS)에서 WD_BLACK D50 Game Dock을 데일리 사용할 때,
사용자가 지정한 적당한 온도에서 내장 팬이 작동하도록 만든다.**

- 실용성보다 학습이 우선. 오래 걸려도 무방.
- 최종 산출물 후보: macOS 백그라운드 데몬 (온도 폴링 → 임계값 판단 → 벤더 명령 전송)

---

## 2. 확인된 사실

| 항목 | 내용 |
|---|---|
| 기기 | WD_BLACK D50 Game Dock (Thunderbolt 3, 내장 NVMe, RGB) |
| 팬 | 약 40~50mm 소형 블로워, 3핀 JST PH2.0 추정 커넥터 |
| 증상 | 다수 리뷰에서 77~80°C 도달에도 팬 미작동 확인 (StorageReview, HEXUS, Legit Reviews) |
| 팬 상태 | 물리적으로 정상 (손으로 돌리면 자유롭게 회전) |
| 공식 문서 | 매뉴얼에 "Intelligent Fan: 액티브 쿨링용"으로 명시 |
| 제어 앱 | WD_BLACK Dashboard — **Windows 전용**. RGB 13종 패턴 제어 가능, 팬 설정 없음 |
| 하위 호환 | 썬더볼트 전용. USB 3.x로는 아예 동작하지 않음 |

## 3. 사용자 보유 환경

- **Mac**: M1 Pro 16GB — 메인 머신, 독 연결 대상, 최종 배포 타겟
- **Windows 노트북**: i5-10210U / 8GB — **썬더볼트 없음** (독 연결 불가)
- **스팀덱**: USB 3.2 Gen 2만 지원, 썬더볼트/USB4 없음 (독 연결 불가)
- 외장 2TB HDD, 납땜 워크스페이스 세팅 중

---

## 4. 핵심 가설

> **팬 제어 로직이 독 펌웨어가 아니라 호스트(Windows) 측에 있다.**

근거: OS에 따라 동작이 다르다면 독 내부 로직만으로는 설명되지 않음.
RGB가 호스트 명령으로 제어된다는 사실 = 호스트→독 명령 채널이 실재함.

추정 구조:
```
[Windows] Dashboard/서비스 → SSD 온도 폴링 → 임계값 판단 → 독에 팬 명령 전송
[macOS]   (아무것도 없음)  → 팬 영원히 정지
```

**대립 가설 (반드시 함께 검증할 것):**
- (a) Windows 임계값도 85°C 이상이라 리뷰어들이 못 넘긴 것뿐
- (b) Dashboard가 실행 중일 때만 팬 제어가 동작
- (c) 순수 하드웨어 서미스터 회로 — 이 경우 소프트웨어 경로 전무

---

## 5. Step 0 — 최우선 실행 (5분, 위험 0)

**전제조건: 독이 Mac에 썬더볼트로 연결되어 있고, 전원이 켜져 있을 것.**

```bash
# 1) USB 장치 트리 전체
system_profiler SPUSBDataType

# 2) 썬더볼트 장치 정보 (NVM 버전 포함)
system_profiler SPThunderboltDataType

# 3) WD 벤더 ID(0x1058) 관련 항목 탐색
ioreg -p IOUSB -l -w 0 | grep -i -B2 -A20 "1058\|Western\|WD_BLACK"

# 4) HID 장치 목록
ioreg -c IOHIDDevice -r -l | grep -i "VendorID\|ProductID\|Product\b"
```

sudo 불필요. 출력 전체를 파일로 저장해둘 것:

```bash
mkdir -p ~/d50-fan/logs
system_profiler SPUSBDataType > ~/d50-fan/logs/usb.txt
system_profiler SPThunderboltDataType > ~/d50-fan/logs/tb.txt
ioreg -p IOUSB -l -w 0 > ~/d50-fan/logs/ioreg_usb.txt
```

### 판정 기준

찾는 것: **저장장치·이더넷·오디오·USB허브 어느 쪽에도 해당하지 않는 정체불명 인터페이스.**
HID 또는 vendor-class 인터페이스가 하나 나오면 그것이 제어 채널.

| 결과 | 다음 행동 |
|---|---|
| 벤더 인터페이스 **발견** ✅ | 호스트 명령 가설 성립 → Step 1 진행 |
| **미발견** ❌ | 제어가 PCIe/TB 설정공간 경유 → 난이도 급상승, 물리 대안 검토 |

---

## 6. 이후 단계 (Step 0 통과 시)

### Step 1 — 온도 계측 하네스
- 독 내장 NVMe의 SMART 온도를 읽는 경로 확보 (smartctl / ioreg 시도)
- 지속 부하 + 온도 초단위 로깅 + 그래프
- **팬 작동 탐지법: 소리가 아니라 dT/dt 급락으로 판정**

### Step 2 — 전제 검증 (Mac 위 Windows VM)
- Parallels/UTM으로 Windows 11 ARM 구성
- 독의 USB 인터페이스를 VM에 패스스루
- WD_BLACK Dashboard 설치
- **Dashboard 실행/미실행 상태로 각각 부하 실험 → 가설 (b) 검증**

### Step 3 — 프로토콜 확보 (둘 중 하나 또는 병행)
- **정적 분석**: Dashboard 바이너리 디컴파일 (.NET이면 ILSpy, 네이티브면 Ghidra)
  - 검색 키워드: `fan`, `thermal`, `rpm`, `temperature`, `SetFan`, opcode 상수 테이블
  - **독 연결 불필요 → 윈도우 노트북에서 가능**
- **동적 캡처**: VM 내부에서 USBPcap + Wireshark로 RGB 조작 캡처, 바이트 diff

### Step 4 — macOS 데몬 구현
```
launchd 데몬
 ├─ N초마다 온도 읽기
 ├─ temp > threshold  → "팬 ON" 벤더 명령
 ├─ temp < threshold - hysteresis → "팬 OFF"
 └─ 로그 기록
```
- libusb 또는 IOKit HID 사용
- 임계값은 설정 파일로 외부화

---

## 7. 안전 가드레일 (반드시 준수)

- ❌ **펌웨어(NVM) 쓰기 금지.** 이 프로젝트의 타겟이 아님. 브릭 위험만 있음
- ❌ **미지 opcode 무작위 퍼징 금지.** OpenRGB 개발 중 실제 하드웨어 브릭 사례 존재
- ✅ 쓰기 성격 명령은 사람이 개별 승인. 화이트리스트 방식
- ✅ 부하 테스트는 무인 방치 금지 (SSD 85°C 스로틀링)
- ⚠️ **LLM은 프로토콜 세부를 자신 있게 환각함.** 실제 캡처/덤프로 검증되지 않은 것은
  전부 "가설"로 명시할 것. 검증된 사실과 추론을 반드시 구분해 기록

---

## 8. 병렬 진행: 물리 대안 (목표 달성 보장선)

소프트웨어 경로 성공 확률은 대략 10~15%. 데일리 사용이 목적이므로 아래를 병행 권장.

- 5V 온도 자동제어 모듈 + 서미스터를 SSD 히트싱크에 부착
- 팬 전원은 독 자체 USB-A 포트에서 취득 → 독 전원과 자동 연동
- 임계값은 가변저항으로 직접 조정
- 보유 부품 재활용: JST PH2.0 커넥터, 속도조절기 달린 USB 팬 케이블

---

## 9. 진행 로그

작업할 때마다 아래에 추가할 것. 날짜 / 시도한 것 / 결과 / 다음 액션.

| 날짜 | 시도 | 결과 | 다음 |
|---|---|---|---|
| 2026-08-20 | Step 0 장치 열거 (읽기 전용) | **통과 ✅** 벤더 인터페이스 발견. `1058:2650`(HID, OUTPUT 4개 + 4바이트 INPUT), `1058:2664`(벤더클래스 0xFF + HID 64바이트 양방향 파이프). 상세 `FINDINGS.md` | Step 3 정적분석 (독 불필요) 또는 Step 2 VM 검증 |
| 2026-08-20 | Step 1 온도 경로 확보 | **완료 ✅** smartctl로 `/dev/disk6` sudo 없이 읽힘. **Sensor 1이 composite보다 18°C 높음** → 주 지표로 채택. 하네스 `bin/temp-log.sh` 작성·검증 | 부하 테스트 (유인 관찰) |
| 2026-08-20 | SMART 이력 확인 | **과열 이력 실측.** 84°C 초과 누적 59분, 88°C 초과 누적 39분 / Power On 1,245h. 리뷰 이야기가 아니라 이 기기의 실제 기록 | — |

| 2026-08-20 | Step 3 정적 분석 (Dashboard 5.2.2.3) | **핵심 가설 반증.** 서명 검증 통과 후 해제·파싱. D50 = 코드네임 `loki`, RGB HAL은 ENE Technology `IAacLedDeviceHal.dll`(WinUSB, LED 전용). 장치②는 ASUS Aura 프로토콜(65B/0xEC) 일치. 설정 키 50개·익스포트 361개에 **팬 0건**(LED 8건 대조군 유효) | 물리 대안(§8) 주 경로로 승격 검토 |

| 2026-08-20 | Step 4 텔레메트리 관측 (읽기 전용) | 독이 **1Hz 능동 송신** 중. Report ID 7의 b2·b3 = **독 자체 서미스터 온도 확정** (`b2 = 0.618×composite + 18.8`). 부하로 SSD 핫스팟 93°C 도달했으나 **b0/b1은 `00 00` 고정, 냉각 개입 무관측** (계측·청각 2계통). 핵심: **독 센서가 SSD 핫스팟보다 30°C 낮음** → 팬 임계 도달 불가 가설 | Feature 읽기 시도 |
| 2026-08-20 | Step 4-2 Feature 리포트 읽기 | **장치가 ID 1~7 전부 STALL로 거부** (`kUSBHostReturnPipeStalled`). 크기 4종 재시도 동일. 디스크립터가 능력을 과장하고 있으며 실제 구현은 **INPUT 리포트 7 단방향뿐**. → 쓰기 없이 OUTPUT 토글의 무용성까지 추론 | **소프트웨어 경로 종결** |

### 상세 기록
- `FINDINGS.md` — Step 0/1 결과. 검증된 사실 / 추론 엄격 구분
- `STEP3_STATIC.md` — Step 3 정적 분석 전체. 방법론 무효 구간까지 명시
- `STEP4_TELEMETRY.md` — Step 4 텔레메트리 관측. 실험 조건·한계 명시
- `bin/hidwatch.c` — HID 수동 수신기 (IOKit). 기본 쓰기 없음
- `bin/correlate.sh` — HID↔온도 상관 관측 + 자동 중단
- `logs/` — system_profiler · ioreg 원본 덤프
- `static/` — Dashboard 취득물 및 해제 결과 (바이너리 미실행)
- `bin/temp-log.sh` — 온도 로거 (읽기 전용, sudo 불필요)
