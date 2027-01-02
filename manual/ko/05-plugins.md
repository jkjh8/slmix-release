# 5. 이펙트와 플러그인

[← 버스 · 매트릭스 · 메인](04-buses-main.md) · [차례](README.md) · [다음: 모니터 · 토크백 · 듣기 →](06-monitor.md)

입력 · 버스 · 매트릭스 · 메인마다 인서트가 8칸 있다. 번호 순서대로 소리가 지나간다.

## 넣고 빼기

![인서트 고르기](../img/insert-picker.webp)

1. 빈 인서트 칸을 누르고 플러그인을 고른다. 바로 그 창이 열린다.
2. 창 머리의 **ON** 은 켜고 끄기, **PRESET** 은 저장된 값, 휴지통은 지우기다.
3. 같은 채널 안에서 끌면 자리가 바뀌고, Ctrl (Alt · ⌘) 을 누르고 다른 채널로 끌면 복사된다.
4. 칸을 길게 누르면 지워진다.

지연이 있는 플러그인을 넣으면 다른 채널도 그만큼 늦춰 시간이 맞는다. 그만큼 전체 지연이 늘어나므로, 모니터 믹스를 만드는 채널에는 지연이 큰 플러그인을 피한다. PITCH SHIFTER 의 지연은 이렇게 맞춰지지 않는다.

## 템포에 맞추는 플러그인

템포를 쓰는 플러그인은 창 맨 위에 **TEMPO** 줄이 있다. 템포는 믹서에 하나뿐이라 여기서 바꾸면 템포를 쓰는 다른 플러그인도 함께 바뀐다.

- 숫자를 적거나 **TAP** 을 박자에 맞춰 누른다.
- **SYNC** 를 누른 때가 첫 박이 된다.
- 오른쪽에서 한 마디의 박 수를 고른다.

멀티트랙을 재생하는 동안에는 박자가 재생 위치를 따른다. 장면을 바꿔도 템포는 그대로다.

메모 칸이 있는 플러그인도 있다. 적은 글은 그 채널에 저장되고 장면에도 들어간다.

## 목록

플러그인마다 노브와 값의 범위, 쓰는 요령은 [14장 플러그인 상세](14-plugin-reference.md) 에 있다.

### EQ · FILTER

| 플러그인 | 쓰임 |
|---|---|
| **PARAMETRIC EQ** | 4밴드 EQ. 버스와 메인에 |
| **DYNAMIC EQ** | 소리가 클 때만 움직이는 EQ |
| **GRAPHIC EQ** | 31밴드 1/3 옥타브 |
| **BRICKWALL EQ** | 아주 가파른 컷. **SPLIT** 모드는 4대역으로 나눠 레벨 조절 |
| **HIGH-PASS · LOW-PASS** | 단독 필터, 6–48 dB/oct |

![그래픽 EQ](../img/plugin-geq.webp)

### DYNAMICS · MASTERING

| 플러그인 | 쓰임 |
|---|---|
| **COMPRESSOR · GATE · LIMITER** | 기본 다이내믹. LIMITER 는 지연이 없다 |
| **FET COMP** | 어택이 아주 빠른 컴프. INPUT 을 올릴수록 많이 누른다 |
| **OPTO LEVEL** | 느리고 부드러운 레벨러. 보컬 · 베이스 |
| **DE-ESSER** | 치찰음 줄이기. **LISTEN** 으로 자리를 찾는다 |
| **MULTIBAND COMP** | 3대역 컴프 |
| **TRANSIENT** | 어택과 꼬리를 키우거나 줄인다. 킥 · 스네어 |
| **MAXIMIZER** | 메인 마지막 칸. CEILING 을 넘지 않게 하면서 음량을 올린다. 트루피크, 1 · 3 · 4 밴드. 지연 약 1.7 ms |
| **SURR COMP** | 서라운드 메인용 컴프 |

![디에서](../img/plugin-deesser.webp)
![맥시마이저](../img/plugin-maximizer.webp)

### SATURATION · EXCITER

| 플러그인 | 쓰임 |
|---|---|
| **SATURATION** | TUBE · TAPE · CLIP. 배음을 더해 두껍게 |
| **EXCITER** | TUNE 위쪽에 배음을 더해 또렷하게. 조금만 쓴다 |

### DELAY · REVERB

| 플러그인 | 쓰임 |
|---|---|
| **REVERB** | 노브 넷으로 빠르게. ROOM · HALL · PLATE · CHAMBER · AMBIENCE |
| **REVERB HQ** | 초기 반사와 잔향을 세밀하게. SPACE 10가지 |
| **STUDIO REVERB** | PLATE · HALL · ROOM · INVERSE |
| **CONV REVERB** | 실제 공간과 장비에서 녹음한 잔향 |
| **SURR REVERB** | 서라운드 메인용 |
| **DELAY · TAPE DELAY** | 딜레이와 테이프 에코. TAPE DELAY 는 TAP 템포 |

센드로 쓰는 버스에서는 **MIX** 를 100 으로 한다. 원음이 섞이지 않는다.

![REVERB HQ](../img/plugin-reverb.webp)

### MODULATION · PITCH

**CHORUS · FLANGER · PHASER · TREMOLO / PAN** 과 **PITCH SHIFTER** (±12 반음, 지연 약 20–25 ms).

### FEEDBACK · ECHO · NOISE

| 플러그인 | 쓰임 |
|---|---|
| **FEEDBACK SUPP** | 하울링을 찾아 노치를 건다. 최대 8개 |
| **ECHO CANCEL** | 회의 · 통화에서 스피커 소리가 마이크로 되돌아오는 것을 줄인다. KEY 에 스피커로 나가는 소리를 고른다 |
| **VOICESEP** | 학습한 AI 모델로 반주에서 목소리만 가려낸다. 시험판, 48 kHz 전용 |

공연 전에 FEEDBACK SUPP 로 링아웃할 때는 **FIXED NOTCHES** 를 정하고 마이크 게인을 천천히 올린다. 먼저 잡힌 노치는 풀리지 않고 남는다.

### STEREO · METER · UTILITY

**STEREO IMAGER** (대역별 폭), **LOUDNESS** · **SURR LOUDNESS** (라우드니스 미터), **GAIN**.

### MEASUREMENT

| 플러그인 | 쓰임 |
|---|---|
| **ANALYZER** | RTA, 전달 함수, 딜레이 찾기, dB 미터 |
| **SIGNAL GENERATOR** | 핑크 · 화이트 노이즈, 사인 |
| **dB METER** | 소음계. A · Z 특성, LEQ, 교정기로 보정 |

> **주의** SIGNAL GENERATOR 는 큰 소리를 낸다. 꺼진 채로 들어가므로 LEVEL 을 낮추고 보낼 곳을 확인한 뒤 켠다.

## 스피커 시스템 측정

1. 빈 입력 채널에 **SIGNAL GENERATOR** 를 넣고 핑크 노이즈를 고른다.
2. 측정 마이크 채널의 인서트에 **ANALYZER** 를 넣는다. 마이크 채널은 **MAIN** 을 꺼 둔다.
3. ANALYZER 의 **REFERENCE** 에서 노이즈 채널을 고른다.
4. 노이즈를 켜고 채널의 MAIN 과 페이더를 올린다.
5. **FIND** 를 누르면 몇 초 뒤 스피커까지의 딜레이를 찾아 맞춘다.
6. 주황 선이 주파수 응답, 보라 선이 위상, 초록 선이 믿을 수 있는 정도 (코히런스) 다.
7. 메인이나 매트릭스 인서트의 EQ 로 조절한다.

ANALYZER 는 한 번에 하나만 잰다. 여러 개를 넣으면 마지막에 연 창이 동작한다.

## 플러그인 관리

**SETUP → PLUGINS** 에서 목록에 보일 플러그인을 고르고, 직접 만든 플러그인을 올린다 ([12장](12-setup.md#plugins-탭)). 플러그인을 만드는 법은 [15장 Plugin Studio](15-plugin-studio.md) 에 있다.

[← 버스 · 매트릭스 · 메인](04-buses-main.md) · [차례](README.md) · [다음: 모니터 · 토크백 · 듣기 →](06-monitor.md)
