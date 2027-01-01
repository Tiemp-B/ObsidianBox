---
tags:
  - 컴퓨터구조
  - CPU
cssclasses: cornell-note
---

# Summary

CPU의 구조(ALU·CU·레지스터)와 동작 단계(Fetch·Decode·Execute, 파이프라인), 명령어 구조(RISC/CISC, ARM 32bit), 실행 바이너리 생성 과정, 그리고 CPU 동작에 필요한 주변 하드웨어(전원 레귤레이터·클럭·버스)를 다룬다.

---

<div class="cues-header">Cues</div>

# Notes

<aside>1.1 CPU의 구조 및 동작</aside>

**1.1.1 구조 및 기능** — CPU = `ALU` + `CU` + `REGISTER`

![[cpu-structure.svg]]

- **CU (Control Unit)** : 주변 유닛을 제어하여 기계어 명령을 해석·실행
- **ALU (Arithmetic Logic Unit)** : 산술·논리 연산 담당. 1~2개의 피연산자(Operand) → 1개의 출력
- **REGISTER**
    - *일반 목적 레지스터* : 데이터 임시 저장, 인수·변수·결과 등 저장
    - *특수 목적 레지스터*

| 레지스터 | 역할 |
|---|---|
| PC (Program Counter) | 다음 실행할 명령어의 메모리 주소. 인출(Fetch) 후 자동으로 다음 명령어를 가리킴 |
| IR (Instruction Register) | PC 주소에서 읽어온 명령어 저장. CU가 IR의 명령어를 해석·수행 |
| LR (Link Register) | 함수 수행 후 복귀할 주소 저장 |
| PSR (Program Status Register) | 연산 결과 등 CPU 상태 정보 기록 (아래 플래그) |
| MAR (Memory Address Register) | 메모리/IO 읽기·쓰기가 수행될 주소 저장 |
| MBR (Memory Buffer Register) | 메모리/IO에서 읽거나 쓸 데이터가 임시 저장 |
| SP (Stack Pointer) | 스택의 현재 위치 주소 저장 |

- **PSR 플래그** : N(Negative/less than) · Z(Zero) · C(Carry, MSB 자리올림) · V(Overflow) · I(IRQ Disable) · F(FIQ Disable) · P(Parity, 1의 개수가 짝수면 1)

**1.1.2 CPU의 동작 단계**

1. **Fetch (인출)** : PC가 가리키는 메모리 주소에서 명령어 인출 → IR에 저장, PC는 다음 명령어 주소를 가리킴
2. **Decode (분석)** : 미리 정의된 명령어 구조(CISC/RISC 등)에 맞게 해석·실행 준비
3. **Execute (실행)** : 해석한 명령을 레지스터·ALU로 실행

- **파이프라인 동작** : Fetch는 버스를, Decode/Execute는 독립 하드웨어(디코더·ALU)를 쓰므로 병렬 진행 가능

![[cpu-pipeline.svg]]

<aside>1.2 명령어 구조와 실행 파일</aside>

**1.2.1 RISC / CISC**

- 명령(Instruction)은 동작 내용이 아닌 **명령 번호인 이진 코드**. 들어온 이진코드로 사전에 약속된 동작 수행
- 명령어 구조에 따라 CISC(Complex Instruction Set Computer) / RISC(Reduced Instruction Set Computer)로 구분

| 항목 | CISC | RISC |
|---|---|---|
| 명령어 수 | 많음 | 적음 |
| 명령어 길이 | 가변 (1~15 byte) | 고정 (32bit, 16/32bit) |
| 메모리 접근 | 연산 명령어가 직접 접근 | Load/Store 명령어로만 |
| 레지스터 수 | 상대적 적음 (8→16) | 많음 |
| 디코더 | 복잡 (마이크로코드) | 단순 (하드와이어) |
| 파이프라인 구현 | 어려움 | 쉬움 |
| 코드 크기 | 작음 | 큼 |
| 전력 효율 | 낮음 | 높음 |
| 주 사용처 | PC·서버 (x86, x64) | 모바일·임베디드, Apple M 시리즈 |

- x86도 내부적으로 마이크로 연산(μop)으로 변환해 RISC처럼 동작 → 경계가 모호해지는 중

**ARM 32bit 명령어 구조** (데이터 처리 명령, 총 32bit)

| 필드 | 비트 | 설명 |
|---|---|---|
| Cond | 4 | 실행 조건 |
| 00 | 2 | 명령어 타입 (00: 데이터 처리) |
| I | 1 | 피연산자가 즉시값(1)/레지스터(0)인지 명시 |
| OpCode | 4 | 어떤 연산을 수행할지 |
| S (Set Flag) | 1 | 상태 플래그 갱신 여부 |
| Rn | 4 | 첫 번째 소스 레지스터 |
| Rd | 4 | 목적지 레지스터 |
| Operand2 | 12 | 두 번째 피연산자 |

- 예시) `ADD R0, R1, R2` (R1+R2 → R0)

    ```
    Cond  타입  I  OpCode  S  Rn    Rd    Operand2
    1110   00  0   0100   0  0001  0000  0000 0000 0010
    → 0xE0810002
    ```
    (Cond=1110 항상실행 / OpCode=0100 ADD / I=0 레지스터 / S=0 플래그 미갱신 / Rn=R1 / Rd=R0 / Operand2=R2)

**1.2.2 실행 바이너리 파일**

- 언어 계층 : 기계어 ─ 어셈블리어 ─ C·C++·Java  (← 저급 / 고급 →)
- 기계어는 명령어 구조·CPU 기종마다 다름 → 고급 언어로 작성 후 컴파일러→어셈블리어, 어셈블러·링커→기계어로 변환
- 단점 : 컴파일러 종류·설정에 따라 결과물이 달라질 수 있음

![[build-flow.svg]]

<aside>1.3 CPU 동작용 주변 하드웨어</aside>

![[cpu-peripherals.svg]]

**1.3.1 전원 레귤레이터** — 정확한 직류 전압을 공급하는 정전압원

- 교류 고전압 → 직류 저전압 : 트랜스포머 or SMPS
- 직류 고전압 → 직류 저전압 : 리니어 레귤레이터 or 스위칭 레귤레이터(강압=벅 / 승압=부스트)

*i) 리니어 레귤레이터*

![[linear-regulator.svg]]

- 동작 : 내부 트랜지스터·FET로 높은 전압을 강압해 원하는 정전압 유지
- 소자 : ST 78XX 등 (입력 0.33µF, 출력 0.3µF 커패시터)
- 장점 : ① 스위칭 노이즈 없음 → 정밀 ② 주변 커패시터 적음 ③ 응답속도 빠름
- 단점 : (Vin−Vout)×I 만큼 열 소비(Dropout) → 낮은 효율, 보통 2V 이상 차이 필요, 방열판 필요할 수 있음
- **LDO (Low DropOut)** : 입출력 전압차가 0.1V만 돼도 출력 가능 (소자 특성)

*ii) 스위칭 레귤레이터 (SMPS)*
- 목표 전압과 비교하여 PWM 방식으로 전원 공급
- 장점 : 필요한 만큼만 공급 → 효율 높음, 발열 적음
- 단점 : 스위칭으로 인한 고주파 리플이 노이즈 → EMI 방사 노이즈, 주변 소자에 영향
- **벅/부스트 컨버터** : 인덕터 이용 DC/DC 컨버터 — 벅(스텝다운 Vi>Vo), 부스트(스텝업 Vi<Vo)

**1.3.2 클럭** — 일정 주기의 구형파(사각파)

*i) 오실레이터 종류*
- **RC 발진기** : R·C 시정수·위상특성으로 신호 제어, 1MHz 이하, 정현파·구형파 / 단점: 낮은 정밀성, 주변 환경에 취약
- **크리스탈 발진기** : 전력 공급 시 압전 효과로 진동 발생 → 주변 소자까지 패키지화한 것이 크리스탈 오실레이터

*ii) 피어스 오실레이터*

![[pierce-oscillator.svg]]

- 인버터를 크리스탈 양 끝 사이에 두고 피드백 회로로 클럭 발생
- 주파수 : 크리스탈 특성 + C 미세조정으로 제어
- RF : 초기 진동 조건 / R_EXT : 전류 제한

*iii) 클럭 분배 예시*

![[clock-distribution.svg]]

- **PLL (Phase Locked Loop)** : 안정적 클럭을 위한 위상 보정, 클럭 주파수 체배(증폭) → 펌웨어로 조절 가능
- **PreScaler (전치 분주기)** : 디바이스마다 필요 주파수가 다름 → 연결 디바이스에 맞게 주파수를 1/N 분주

<aside>핵심 정리</aside>

- CPU = ALU(연산) + CU(제어) + 레지스터(PC·IR·LR·PSR·MAR·MBR·SP)
- 동작 = Fetch→Decode→Execute, 파이프라인으로 병렬화
- CISC(가변·복잡·PC/서버) vs RISC(고정·단순·모바일/임베디드)
- 주변 HW = 전원(리니어/LDO vs SMPS/벅·부스트) + 클럭(크리스탈·피어스, PLL·PreScaler)

<aside>관련 노트</aside>

- [[CPU]] · [[레지스터]] · [[RISC]] · [[CISC]]
