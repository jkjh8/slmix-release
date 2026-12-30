# 14. 플러그인 상세

[← 단축키와 문제 해결](13-reference.md) · [차례](README.md) · [다음: Plugin Studio →](15-plugin-studio.md)

플러그인마다 쓰임, 노브의 뜻과 범위, 쓰는 요령을 적었다. 넣고 빼는 법과 측정 순서는 [5장](05-plugins.md) 에 있다. 직접 만드는 법은 [15장](15-plugin-studio.md) 이다.

## 모든 창에 있는 것

- **ON** : 켜고 끄기. 꺼도 자리와 값은 남는다.
- **PRESET** : FACTORY 는 들어 있는 값, USER 는 내가 저장한 값이다. **SAVE** 로 지금 값을 저장한다.
- 복사 단추 : 같은 플러그인을 다른 채널로 복사한다.
- **KEY** : 다른 채널이나 버스의 소리에 반응하게 한다. 있는 플러그인에만 보인다. **KEY: SELF** 는 자기 소리다.
- 그래프의 점은 끌어서 바꾼다. 노브를 두 번 누르거나 숫자를 치는 법은 [2장](02-overview.md#값-바꾸기) 과 같다.
- 센드를 받는 버스 (EFX) 에 넣은 리버브 · 딜레이 · 모듈레이션은 **MIX** 를 100 으로 한다. 채널에 직접 넣으면 10–40 에서 시작한다. 플랜저와 페이저는 50 근처로 쓴다.

| 묶음 | 플러그인 |
|---|---|
| EQ · FILTER | [PARAMETRIC EQ](#parametric-eq) · [DYNAMIC EQ](#dynamic-eq) · [GRAPHIC EQ](#graphic-eq) · [BRICKWALL EQ](#brickwall-eq) · [HIGH-PASS](#high-pass) · [LOW-PASS](#low-pass) |
| DYNAMICS | [COMPRESSOR](#compressor) · [GATE](#gate) · [LIMITER](#limiter) · [FET COMP](#fet-comp) · [OPTO LEVEL](#opto-level) · [DE-ESSER](#de-esser) · [MULTIBAND COMP](#multiband-comp) · [TRANSIENT](#transient) |
| SATURATION · EXCITER · MASTERING | [SATURATION](#saturation) · [EXCITER](#exciter) · [MAXIMIZER](#maximizer) |
| REVERB · DELAY | [REVERB](#reverb) · [REVERB HQ](#reverb-hq) · [STUDIO REVERB](#studio-reverb) · [CONV REVERB](#conv-reverb) · [SURR REVERB](#surr-reverb) · [DELAY](#delay) · [TAPE DELAY](#tape-delay) |
| MODULATION · PITCH | [CHORUS](#chorus) · [FLANGER](#flanger) · [PHASER](#phaser) · [TREMOLO / PAN](#tremolo--pan) · [PITCH SHIFTER](#pitch-shifter) |
| FEEDBACK · ECHO · NOISE | [FEEDBACK SUPP](#feedback-supp) · [ECHO CANCEL](#echo-cancel) · [VOICESEP](#voicesep) |
| STEREO · METER · UTILITY | [STEREO IMAGER](#stereo-imager) · [LOUDNESS](#loudness) · [GAIN](#gain) |
| SURROUND | [SURR COMP](#surr-comp) · [SURR LOUDNESS](#surr-loudness) |
| MEASUREMENT | [ANALYZER](#analyzer) · [SIGNAL GENERATOR](#signal-generator) · [dB METER](#db-meter) |

## EQ · FILTER 묶음

### PARAMETRIC EQ

4밴드 EQ 다. 입력 채널의 기본 EQ 와 같은 것이고, 버스 · 매트릭스 · 메인에는 인서트로 넣는다.

<img src="../img/plugin-eq4.webp" width="760" alt="PARAMETRIC EQ">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **TYPE** | peak · low_shelf · high_shelf · notch · hpf · lpf | low_shelf | 밴드 모양. peak 는 종 모양, shelf 는 한쪽 끝 전체, notch 는 한 점만 깊게, hpf · lpf 는 잘라 내기 |
| **FREQ** | 20 Hz – 20 kHz | 120 Hz | 밴드의 주파수 |
| **GAIN** | −24 – 24 dB | 0 dB | 올리거나 내리는 양 |
| **Q** | 0.1 – 50 | 0.707 | 폭. 값이 클수록 좁다 |

- 그래프의 점을 끌면 주파수와 게인, 점 위에서 휠을 돌리면 Q 가 바뀐다. 뒤에 지금 소리의 스펙트럼이 보인다.
- 답답하면 200–500 Hz 를 먼저 조금 깎고, 그다음에 고역을 올린다. 올리기보다 깎기가 하울링에 안전하다.

### DYNAMIC EQ

밴드마다 소리 크기에 따라 게인이 움직이는 EQ 다. 큰 소리에서만 거슬리는 대역을 다룰 때 쓴다. 평소에는 건드리지 않는다.

<img src="../img/plugin-deq.webp" width="760" alt="DYNAMIC EQ">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **TYPE** | bell · low_shelf · high_shelf | low_shelf | 밴드 모양 |
| **FREQ · Q** | 20 Hz – 20 kHz | 120 Hz | 밴드의 주파수. Q 는 폭 (0.3–10) |
| **GAIN** | −18 – 18 dB | 0 dB | 늘 걸려 있는 고정 게인 |
| **THR** | −60 – 0 dB | −30 dB | 움직이기 시작하는 레벨 |
| **RATIO** | 1 – 20 | 3 | 움직이는 세기 |
| **RANGE** | 0 – 24 dB | 6 dB | 움직이는 최대 폭 |
| **ATTACK** | 0.1 – 200 ms | 5 ms | 반응하는 시간 |
| **RELEASE** | 5 – 2000 ms | 100 ms | 돌아오는 시간 |
| **MODE** | compress · expand · upward | compress | compress 는 넘으면 깎고, upward 는 넘으면 올리고, expand 는 모자라면 깎는다 |

- 밴드 이름 옆 숫자가 지금 움직이는 양이다. **KEY** 로 다른 채널의 소리에 반응하게 할 수 있다.
- 프리셋: De-esser, Vocal smooth, Bass control, Air lift.

### GRAPHIC EQ

20 Hz–20 kHz 를 1/3 옥타브 31밴드로 나눈 EQ 다. 웨지 모니터와 스피커 튜닝에 쓴다.

<img src="../img/plugin-geq31.webp" width="760" alt="GRAPHIC EQ">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **20 … 20K** | −12 – 12 dB | 0 dB | 밴드마다 올리거나 내리는 양 |
| **Q MODE** | constant · proportional | proportional | proportional 은 조금 움직이면 넓고 많이 움직이면 좁다. constant 는 폭이 늘 같다 |
| **OUTPUT LEVEL** | −12 – 12 dB | 0 dB | 전체 레벨 보정 |

- 밴드를 위아래로 끌고, 두 번 누르면 0 dB 로 돌아간다. 0 dB 인 밴드는 처리하지 않는다.

### BRICKWALL EQ

최대 96 dB/oct 의 가파른 컷과 4밴드 EQ 다. **SPLIT** 모드에서는 소리를 네 대역으로 완전히 나눠 대역마다 레벨을 정한다. 스피커 보호와 서브 · 탑 나누기에 쓴다.

<img src="../img/plugin-bwall.webp" width="760" alt="BRICKWALL EQ">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **LOW CUT** | 10 Hz – 2 kHz | 30 Hz | 이 아래를 자른다 |
| **HIGH CUT** | 1 kHz – 22 kHz | 18 kHz | 이 위를 자른다 |
| **DB/OCT** | 24 · 48 · 72 · 96 | 96 | 컷의 기울기 |
| **MODE** | eq · split | eq | EQ 는 4밴드 EQ, SPLIT 은 4대역 분할 |
| **SPLIT 1–2 · 2–3 · 3–4** | 20 Hz – 20 kHz | 200 Hz | 대역을 나누는 주파수 (SPLIT) |
| **SLOPE** | 24 · 48 | 48 | 나누는 기울기 (SPLIT) |
| **LEVEL** | −60 – 12 dB | 0 dB | 대역마다 레벨 (SPLIT) |

- 그래프에서 L · H 는 컷, X1–X3 은 나누는 주파수다. 대역의 **ON** 을 끄면 그 대역은 소리가 나지 않는다.
- 프리셋: Speaker protect, Subwoofer, Top (with sub), Voice band.

### HIGH-PASS

저역만 자르는 단독 필터다. 채널 EQ 의 HPF 와 따로 한 번 더 걸 때나 버스에 쓴다.

<img src="../img/plugin-hpfilter.webp" width="591" alt="HIGH-PASS">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **TYPE** | butterworth · linkwitz-riley · bessel | butterworth | butterworth 는 평탄하고, linkwitz-riley 는 스피커 크로스오버용, bessel 은 울림이 적다 |
| **SLOPE** | 6 · 12 · 18 · 24 · 30 · 36 · 42 · 48 | 24 | 기울기 dB/oct |
| **FREQ** | 10 Hz – 20 kHz | 80 Hz | 자르는 주파수 |

- 점을 좌우로 끌면 주파수, 휠은 기울기다.
- 프리셋: Vocal 100Hz, Rumble 30Hz, Gentle 60Hz, Crossover 120Hz, Telephone.

### LOW-PASS

고역만 자르는 단독 필터다. 조절하는 것은 HIGH-PASS 와 같다.

<img src="../img/plugin-lpfilter.webp" width="591" alt="LOW-PASS">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **TYPE** | butterworth · linkwitz-riley · bessel | butterworth | 필터 형식 |
| **SLOPE** | 6 · 12 · 18 · 24 · 30 · 36 · 42 · 48 | 24 | 기울기 dB/oct |
| **FREQ** | 10 Hz – 20 kHz | 12 kHz | 자르는 주파수 |

- 프리셋: Air cut 16k, Hiss 10k, Warm 6k, Crossover 120Hz, Telephone.

## DYNAMICS 묶음

### COMPRESSOR

큰 소리를 눌러 크기를 고르게 한다. 입력 채널의 기본 COMP 와 같다.

<img src="../img/plugin-comp.webp" width="760" alt="COMPRESSOR">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **THRESHOLD** | −60 – 0 dB | −20 dB | 이보다 큰 소리를 누른다 |
| **RATIO** | 1 – 20 | 4 | 누르는 비율. 4 면 4 dB 넘은 것이 1 dB 가 된다 |
| **KNEE** | 0 – 24 dB | 6 dB | 누르기 시작하는 곳의 부드러움 |
| **ATTACK** | 0.05 – 500 ms | 5 ms | 누르기까지의 시간. 길면 타격감이 남는다 |
| **RELEASE** | 1 – 5000 ms | 50 ms | 풀리는 시간 |
| **MAKEUP** | 0 – 24 dB | 0 dB | 줄어든 만큼 다시 키운다 |
| **DETECTOR** | peak · rms | peak | peak 는 순간 크기, rms 는 평균 크기에 반응 |
| **SIDECHAIN HPF** | 0 Hz – 1 kHz | 0 Hz | 이 아래 저역에는 반응하지 않는다. 0 이면 끔 |
| **HOLD** | 0 – 500 ms | 0 ms | 풀리기 전에 붙들고 있는 시간 |
| **SMOOTHING** | 1pole · 2pole | 1pole | 2pole 은 움직임이 더 부드럽다 |

- 그래프에서 무릎 점은 THRESHOLD 와 MAKEUP, 오른쪽 끝의 작은 점은 RATIO 다. 옆 막대는 지금 누르는 양 (GR) 이다.
- **KEY** 에 다른 채널을 고르면 그 소리가 날 때 이 채널이 줄어든다 (덕킹). 음악 채널의 KEY 를 진행자 마이크로 두면 말할 때 음악이 내려간다.
- 보컬은 GR 이 3–6 dB 쯤 움직이게 시작한다. 프리셋: Vocal, Bus glue, Drums.

### GATE

작은 소리를 닫아 새어 드는 소리를 줄인다. 드럼 마이크에 많이 쓴다.

<img src="../img/plugin-gate.webp" width="760" alt="GATE">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **THRESHOLD** | −90 – 0 dB | −40 dB | 이보다 커지면 열린다 |
| **ATTACK** | 0.05 – 200 ms | 1 ms | 열리는 시간 |
| **RELEASE** | 1 – 5000 ms | 100 ms | 닫히는 시간 |
| **HOLD** | 0 – 2000 ms | 50 ms | 열린 채로 버티는 시간 |
| **RANGE** | −90 – 0 dB | −40 dB | 닫혔을 때 줄이는 양 |
| **HYSTERESIS** | 0 – 20 dB | 4 dB | 닫히는 레벨을 여는 레벨보다 이만큼 낮춘다. 떨림을 막는다 |
| **RATIO** | 0 – 20 | 0 | 1 이하면 게이트, 1 보다 크면 서서히 줄이는 익스팬더 |
| **KEY HPF · KEY LPF** | 0 Hz – 5 kHz | 0 Hz | 여닫는 판단에 쓸 대역. 0 이면 끔 (KEY LPF 는 20 kHz 까지) |
| **LOOKAHEAD** | 0 – 10 ms | 0 ms | 미리 보고 연다. 어택이 잘리지 않지만 그만큼 지연된다 |

- 그래프의 무릎 점은 THRESHOLD, 아래 작은 점은 RANGE 다.
- 심벌이 새어 스네어 게이트가 열리면 KEY LPF 를 낮춘다. RANGE 를 −20 dB 쯤으로 두면 닫힐 때 덜 어색하다.

### LIMITER

정한 레벨을 넘지 않게 누른다. 지연이 없어 채널과 모니터 버스에 쓰기 좋다.

<img src="../img/plugin-lim.webp" width="760" alt="LIMITER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **THRESHOLD** | −40 – 0 dB | −1 dB | 넘지 않게 할 레벨 |
| **RELEASE** | 1 – 5000 ms | 100 ms | 풀리는 시간 |
| **HOLD** | 0 – 500 ms | 20 ms | 풀리기 전에 붙드는 시간. 저역이 지저분하면 늘린다 |

- 메인 끝단에는 MAXIMIZER 를 쓴다. 인이어 버스 끝에 두면 갑작스러운 큰 소리로부터 귀를 보호하는 데 도움이 된다.

### FET COMP

옛 FET 컴프레서처럼 어택이 아주 빠르고 거친 색이 있다. 스네어 · 베이스 · 록 보컬에 쓴다.

<img src="../img/plugin-vfet.webp" width="591" alt="FET COMP">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **INPUT** | −20 – 40 dB | 0 dB | 기준 레벨이 고정이라, 올릴수록 많이 누른다 |
| **OUTPUT** | −40 – 20 dB | 0 dB | 나가는 레벨 |
| **ATTACK** | 20 – 800 µs | 200 µs | 반응 시간. 마이크로초 단위다 |
| **RELEASE** | 50 – 1100 ms | 300 ms | 풀리는 시간. 오래 눌리면 저절로 느려진다 |
| **RATIO** | 4 · 8 · 12 · 20 · all | 4 | all 은 버튼을 모두 누른 것처럼 세고 거칠다 |
| **MIX** | 0 – 100 % | 100 % | 원음과 섞는 비율. 100 이면 효과음만 |

- MIX 를 줄이면 원음에 섞는 병렬 압축이 된다.
- 프리셋: Vocal, Bass, Snare punch, Room smash, Parallel drums, Peak limit.

### OPTO LEVEL

옛 광학식 레벨러처럼 느리고 부드럽게 크기를 고른다. 노브가 둘뿐이다.

<img src="../img/plugin-vopto.webp" width="591" alt="OPTO LEVEL">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **PEAK REDUCTION** | 0 – 100 % | 40 % | 누르는 양 |
| **GAIN** | −20 – 40 dB | 0 dB | 줄어든 만큼 키운다 |
| **MODE** | compress · limit | compress | limit 가 더 세게 누른다 |

- 오른쪽 그림은 최근 12초의 GR 이다. 보컬은 가장 큰 구절에서 3–5 dB 가 움직이게 맞춘다.
- 프리셋: Vocal leveler, Bass, Gentle bus, Speech, Hard level.

### DE-ESSER

"ㅅ · ㅊ" 같은 치찰음만 줄인다.

<img src="../img/plugin-deesser.webp" width="591" alt="DE-ESSER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **FREQUENCY** | 2 kHz – 14 kHz | 6.5 kHz | 치찰음을 찾는 주파수 |
| **THRESHOLD** | −60 – 0 dB | −30 dB | 이보다 커지면 줄인다 |
| **RANGE** | 0 – 24 dB | 10 dB | 줄이는 최대 양 |
| **ATTACK** | 0.1 – 20 ms | 0.5 ms | 반응 시간 |
| **RELEASE** | 5 – 500 ms | 60 ms | 돌아오는 시간 |
| **MODE** | split · wide | split | split 은 고역만, wide 는 전체를 줄인다 |
| **LISTEN** | ON · OFF | OFF | 찾는 대역만 들려준다 |

- **LISTEN** 을 켜고 점을 좌우로 끌어 치찰음이 가장 크게 들리는 곳을 찾은 뒤 LISTEN 을 끈다. 점 위 휠은 THRESHOLD 다.
- 혀 짧은 소리처럼 들리면 RANGE 를 줄인다.

### MULTIBAND COMP

소리를 저 · 중 · 고 세 대역으로 나눠 따로 누른다. 메인이나 서브그룹에서 한 대역만 튀는 것을 잡는다.

<img src="../img/plugin-mbcomp.webp" width="591" alt="MULTIBAND COMP">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **SPLIT LOW–MID** | 40 Hz – 2 kHz | 200 Hz | 저역과 중역을 나누는 주파수 |
| **SPLIT MID–HIGH** | 400 Hz – 16 kHz | 3 kHz | 중역과 고역을 나누는 주파수 |
| **THRESHOLD** | −60 – 0 dB | −20 dB | 대역마다 누르기 시작하는 레벨 |
| **RATIO** | 1 – 20 | 3 | 대역마다 비율 |
| **ATTACK** | 0.1 – 200 ms | 10 ms | 반응 시간 |
| **RELEASE** | 10 – 2000 ms | 150 ms | 풀리는 시간 |
| **MAKEUP** | −12 – 24 dB | 0 dB | 대역마다 레벨 보정 |

- 그래프에서 색 선은 THRESHOLD, 휠은 RATIO, 파란 막대는 지금 GR 이다. 대역을 두 번 누르면 켜고 끈다.

### TRANSIENT

때리는 순간과 꼬리의 크기를 따로 바꾼다. 소리 크기와 상관없이 동작해 기준 레벨을 맞출 필요가 없다.

<img src="../img/plugin-transient.webp" width="591" alt="TRANSIENT">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **ATTACK** | −100 – 100 % | 0 % | 타격을 키우거나 줄인다 |
| **SUSTAIN** | −100 – 100 % | 0 % | 꼬리를 키우거나 줄인다 |
| **SUSTAIN TIME** | 20 – 1000 ms | 200 ms | 꼬리로 보는 길이 |
| **OUTPUT** | −12 – 12 dB | 0 dB | 나가는 레벨 |

- 킥이 묻히면 ATTACK 을, 방 울림이 많으면 SUSTAIN 을 내린다. 게이트보다 자연스럽게 짧아진다.

## SATURATION · EXCITER · MASTERING 묶음

### SATURATION

소리를 조금 찌그러뜨려 배음을 더한다. 두껍고 앞으로 나온 소리가 된다.

<img src="../img/plugin-saturator.webp" width="591" alt="SATURATION">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **MODE** | tube · tape · clip | tube | tube 는 따뜻하고, tape 는 고역이 먼저 눌려 부드럽고, clip 은 단단하고 거칠다 |
| **DRIVE** | 0 – 36 dB | 12 dB | 세기 |
| **EVEN (TUBE)** | 0 – 100 % | 30 % | 짝수 배음의 양. tube 에서만 쓴다 |
| **HIGH CUT** | 2 kHz – 20 kHz | 20 kHz | 날카로운 고역을 줄인다. 20 kHz 면 끔 |
| **AUTO GAIN** | ON · OFF | ON | DRIVE 를 올려도 크기를 비슷하게 맞춘다 |
| **OUTPUT** | −24 – 12 dB | 0 dB | 나가는 레벨 |
| **MIX** | 0 – 100 % | 100 % | 원음과 섞는 비율. 100 이면 효과음만 |

- AUTO GAIN 을 켠 채 DRIVE 를 많이 올리면 작은 소리와 잡음도 함께 커진다.
- 지연 27샘플 (48 kHz 에서 0.56 ms).

### EXCITER

정한 주파수 위에 배음을 만들어 더한다. 보컬 · 어쿠스틱 기타 · 오버헤드가 또렷해진다. EQ 로 고역을 올리는 것보다 잡음이 덜 커진다.

<img src="../img/plugin-exciter.webp" width="591" alt="EXCITER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **TUNE** | 1 kHz – 12 kHz | 4 kHz | 이 위의 소리로 배음을 만든다 |
| **HARMONICS** | 0 – 36 dB | 18 dB | 배음을 만드는 세기 |
| **CHARACTER** | 0 – 100 % | 30 % | 0 은 밝고 날카롭게, 올리면 따뜻하게 |
| **AMOUNT** | −40 – 6 dB | −6 dB | 더하는 양 |
| **OUTPUT** | −12 – 12 dB | 0 dB | 나가는 레벨 |

- AMOUNT 를 올리다 들리기 시작하면 조금 내린다. 보컬은 TUNE 3–5 kHz, 심벌은 8 kHz 위에서 시작한다.
- 많이 쓰면 귀가 빨리 피곤해진다. 지연 27샘플 (48 kHz 에서 0.56 ms).

### MAXIMIZER

메인의 마지막 칸에 넣는다. 음량을 올리면서 피크가 CEILING 을 넘지 않게 한다. 서라운드 메인에도 쓴다.

<img src="../img/plugin-maximizer.webp" width="591" alt="MAXIMIZER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **THRESHOLD** | −30 – 0 dB | 0 dB | 내린 만큼 소리가 커진다 |
| **CEILING** | −12 – 0 dB | −0.3 dB | 넘지 않을 최고 레벨 |
| **RELEASE** | 1 – 1000 ms | 50 ms | 풀리는 시간 |
| **AUTO RELEASE** | ON · OFF | ON | 짧은 피크는 빨리, 오래 눌리면 천천히 푼다 |
| **HOLD** | 0 – 20 ms | 10 ms | 풀리기 전에 붙드는 시간 |
| **TRUE PEAK** | ON · OFF | ON | 샘플 사이의 피크까지 막는다 |
| **CHANNEL LINK** | 0 – 100 % | 100 % | 좌우를 같이 누르는 정도. 100 이면 소리 위치가 흔들리지 않는다 |
| **KNEE** | 0 – 6 dB | 0 dB | 누르기 시작하는 곳의 부드러움 |
| **BANDS** | 1 band · 3 bands · 4 bands | 1 band | 대역 수. 3 · 4 는 저음이 고음을 누르지 않게 한다 |
| **CROSSOVER 1–3** | 40 Hz – 500 Hz | 120 Hz | 대역을 나누는 주파수. 1 의 범위이고 2 는 200 Hz–5 kHz, 3 은 1–16 kHz |
| **BAND 1–4 GAIN** | −12 – 12 dB | 0 dB | 대역마다 게인 |
| **DITHER** | off · 24 bit · 20 bit · 16 bit | off | 비트 수를 줄여 내보낼 때만 쓴다 |
| **NOISE SHAPING** | ON · OFF | OFF | 디더 잡음을 덜 들리는 고역으로 옮긴다 |

- 그래프 위에서 내려오는 막대가 지금 GR 이고, 오른쪽 위 숫자는 나가는 트루피크다. GR 이 3 dB 안팎이면 자연스럽다.
- 스트리밍과 방송용은 TRUE PEAK 를 켜고 CEILING 을 −1 dB 로 둔다. 납품처의 기준이 있으면 그것을 따른다.
- 지연 약 1.7 ms. 프리셋: Transparent, Loud master, Broadcast -1 dBTP, Multiband punch, 16-bit export.

## REVERB · DELAY 묶음

### REVERB

노브 넷으로 빠르게 쓰는 리버브다.

<img src="../img/plugin-reverb.webp" width="591" alt="REVERB">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **TIME** | 0.2 – 20 s | 2 s | 잔향이 사라지는 시간 |
| **PRE-DELAY** | 0 – 200 ms | 20 ms | 잔향이 시작되기 전의 틈. 늘리면 원음이 또렷하다 |
| **TONE** | — | — | 어둡게 (DARK) – 밝게 (BRIGHT) |
| **MIX** | 0 – 100 % | 25 % | 원음과 섞는 비율. 100 이면 효과음만 |

- 위의 ROOM · HALL · PLATE · CHAMBER · AMBIENCE 를 누르면 그 공간의 값으로 한 번에 바뀐다. 자세한 값은 **ALL PARAMETERS** 를 편다.
- 프리셋 10개: Room - Small, Plate - Vocal, Hall - Large, Church 등.

### REVERB HQ

초기 반사와 잔향을 따로 다듬는 고품질 리버브다. 보컬과 어쿠스틱 악기의 메인 리버브로 쓴다.

<img src="../img/plugin-hqverb.webp" width="760" alt="REVERB HQ">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **LEVEL** | −40 – 0 dB | −6 dB | 초기 반사의 크기 |
| **HI CUT (EARLY)** | 1 kHz – 20 kHz | 20 kHz | 초기 반사의 고역 컷. 20 kHz 면 끔 |
| **SIZE** | 0.4 – 2 | 1 | 공간의 크기 |
| **DECAY** | 0.2 – 20 s | 2 s | 잔향 시간 |
| **PRE-DELAY** | 0 – 200 ms | 20 ms | 초기 반사까지의 틈 |
| **LATE DELAY** | 0 – 100 ms | 0 ms | 잔향이 더 늦게 들어오게 한다 |
| **DIFFUSION** | 0 – 1 | 0.75 | 잔향의 촘촘함 |
| **CROSSOVER** | 500 Hz – 16 kHz | 5 kHz | 고역 잔향이 짧아지기 시작하는 주파수 |
| **LOW × · HIGH ×** | 0.5 – 2 | 1.1 | 저역 · 고역 잔향 시간의 배수. LOW 의 범위이고 HIGH 는 0.05–1 |
| **DEPTH · RATE** | 0 – 1 | 0.3 | 꼬리를 살짝 흔들어 금속성을 줄인다. RATE 는 0.05–3 Hz |
| **LO CUT** | 20 Hz – 1 kHz | 80 Hz | 잔향의 저역 컷 |
| **HI CUT** | 1 kHz – 20 kHz | 12 kHz | 잔향의 고역 컷 |
| **WIDTH** | 0 – 1.5 | 1 | 좌우 넓이. 0 은 모노 |
| **MIX** | 0 – 100 % | 30 % | 원음과 섞는 비율. 100 이면 효과음만 |

- 위 SPACE 단추 10개는 초기 반사의 꼴만 바꾼다. 잔향까지 한 번에 바꾸려면 **PRESET** (32개) 을 쓴다.
- 그래프는 위에서부터 초기 반사, 잔향이 줄어드는 모양, 주파수마다의 잔향 시간이다. 점을 끌어 바꾼다.
- 보컬이 멀어지면 PRE-DELAY 를 30–60 ms 로 늘리고 LO CUT 을 200 Hz 쯤으로 올린다.

### STUDIO REVERB

PLATE · HALL · ROOM · INVERSE 네 방식의 스튜디오 리버브다. INVERSE 는 잔향이 줄지 않고 뚝 끊기거나 거꾸로 커진다.

<img src="../img/plugin-sverb.webp" width="760" alt="STUDIO REVERB">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **IN LEVEL · OUT LEVEL** | 0 – 1 | 0.5 | 들어가고 나가는 크기 |
| **IN IMAGE · OUT IMAGE** | −90 – 90 | 45 | 입력 · 출력의 좌우 배치. 45 가 그대로 (OUT IMAGE 는 ±360) |
| **RVB TIME** | — | — | 잔향 시간. 초로 보이고 SIZE 에 따라서도 달라진다. ROOM 에서는 DECAY TIME |
| **REV TIME** | 140 – 720 ms | 406 ms | INVERSE 의 길이 |
| **MID SLOPE · LOW SLOPE** | −64 – 63 | 32 | INVERSE 의 기울기. + 는 커지고 − 는 작아진다 |
| **LOW TIME** | 0.2 – 4 x | 1 x | 저역 잔향 시간의 배수 |
| **CROSSOVER** | 20 Hz – 20 kHz | 600 Hz | 저역으로 보는 경계 |
| **HIGH FREQ · HIGH DAMP** | 0 – 24 dB | 12 dB | 고역이 먼저 사라지는 정도 |
| **PREDELAY** | 0 – 250 ms | 20 ms | 잔향 전의 틈 |
| **SIZE** | 4 – 40 m | 20 m | 공간의 크기 |
| **DIFFUSION** | 0 – 100 % | 70 % | 잔향의 촘촘함 |
| **BUILDUP** | 0 – 100 % | 50 % | 잔향이 차오르는 느림 |
| **DISPERSE** | 0 – 100 % | 15 % | 시작을 늦추고 퍼뜨린다 |
| **MODULATN · MODMOVE** | 0 – 100 % | 20 % | 꼬리의 흔들림 |
| **LO CUT · HI CUT** | 0 – 24 dB | 0 dB | 나가는 소리의 저역 · 고역 줄이기 (G 는 양, F 는 주파수) |
| **REFLECTIONS** | 0 – 500 ms | 0 ms | 좌우 반사음의 시간. 크기는 0–1 |
| **ECHO** | 0 – 500 ms | 0 ms | PLATE 에만 있는 반복음. FEED 는 ±100 % |
| **MIX** | 0 – 100 % | 100 % | 원음과 섞는 비율. 100 이면 효과음만 |

- 방식마다 쓰는 노브만 보인다. 단추를 누르면 그 방식의 기본값으로 바뀌고 MIX 와 레벨은 그대로 둔다.
- 넣으면 MIX 가 100 이다. 채널에 직접 넣었으면 먼저 줄인다.
- 프리셋 30개. Inverse - Gated Drums 는 80년대식 게이트 스네어다.

### CONV REVERB

실제 공간과 장비에서 녹음한 잔향 (IR) 을 입힌다. 콘서트홀 · 성당 · 스튜디오 · 플레이트 · 스프링이 있다.

<img src="../img/plugin-convverb.webp" width="591" alt="CONV REVERB">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **MIX** | 0 – 100 % | 30 % | 원음과 섞는 비율. 100 이면 효과음만 |
| **PRE-DELAY** | 0 – 250 ms | 0 ms | 잔향 전의 틈 |
| **LENGTH** | 10 – 100 % | 100 % | 꼬리를 자른다 |
| **LOW CUT** | 20 Hz – 1 kHz | 20 Hz | 잔향의 저역 컷. 20 Hz 면 끔 |
| **HIGH CUT** | 1 kHz – 20 kHz | 20 kHz | 잔향의 고역 컷. 20 kHz 면 끔 |
| **WIDTH** | 0 – 1.5 | 1 | 좌우 넓이. 0 은 모노 |
| **INPUT** | stereo · mono | stereo | MONO 는 좌우를 합쳐 넣는다 |

- 왼쪽 목록에서 공간을 고른다. **SYN** 표시는 녹음이 아니라 만들어 낸 잔향이다. 그림의 PRE 와 END 를 끌어도 된다.
- 지연이 없다. **IR FILE MISSING** 이 보이면 녹음 파일이 설치되지 않은 것이고, 만들어 낸 잔향으로 대신 나온다.

### SURR REVERB

서라운드 메인용 리버브다. 스피커마다 꼬리가 달라 공간이 넓게 들린다. LFE 는 건드리지 않는다.

<img src="../img/plugin-sreverb.webp" width="591" alt="SURR REVERB">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **CENTER LEVEL** | −40 – 6 dB | −6 dB | 가운데 스피커의 잔향 크기 |
| **REAR LEVEL** | −24 – 6 dB | 0 dB | 뒤 스피커의 잔향 크기 |
| **DECAY (RT60)** | 0.2 – 20 s | 2 s | 잔향 시간 |
| **MIX** | 0 – 100 % | 30 % | 원음과 섞는 비율. 100 이면 효과음만 |

- 나머지 노브는 REVERB HQ 와 같은 뜻이다. 대사가 흐려지면 CENTER LEVEL 을 내린다.

### DELAY

소리를 정한 시간만큼 늦춘다. 원음과 섞거나 반복하지 않는다. 스피커 시간 맞추기에 쓴다.

<img src="../img/plugin-delay.webp" width="591" alt="DELAY">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **DELAY** | 0 – 500 ms | 0 ms | 늦추는 시간. L/R SEPARATE 를 켜면 왼쪽만 |
| **L/R SEPARATE** | ON · OFF | OFF | 좌우를 따로 정한다 |
| **DELAY R** | 0 – 500 ms | 0 ms | 오른쪽의 시간 |

- 소리는 1 m 에 약 2.9 ms 걸린다. 딜레이 타워가 메인보다 20 m 앞이면 약 58 ms 다.
- 에코 효과에는 TAPE DELAY 를 쓴다.

### TAPE DELAY

옛 테이프 에코다. 반복될수록 고역이 줄고 음정이 조금 흔들린다.

<img src="../img/plugin-tape.webp" width="591" alt="TAPE DELAY">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **TIME** | 1 – 2000 ms | 350 ms | 메아리 간격 |
| **FEEDBACK** | 0 – 110 % | 40 % | 반복되는 양 |
| **MIX** | 0 – 100 % | 30 % | 원음과 섞는 비율. 100 이면 효과음만 |
| **WOW · FLUTTER** | 0 – 100 % | 15 % | 느린 흔들림과 빠른 흔들림 |
| **SATURATION** | 0 – 24 dB | 3 dB | 테이프 찌그러짐 |
| **LOW CUT** | 20 Hz – 2 kHz | 120 Hz | 메아리의 저역 컷 |
| **HIGH CUT** | 1 kHz – 20 kHz | 5 kHz | 메아리의 고역 컷 |
| **PING-PONG** | ON · OFF | OFF | 좌우로 번갈아 나온다 |

- **TAP** 을 박자에 맞춰 두드리면 시간이 맞고, 옆 단추로 음표 길이를 고른다.
- FEEDBACK 이 100 을 넘으면 메아리가 점점 커진다. 효과로 쓸 때만 넘긴다.

## MODULATION · PITCH 묶음

### CHORUS

조금 늦고 음정이 흔들리는 소리를 겹쳐 두껍고 넓게 만든다. 기타 · 건반 · 백보컬에 쓴다.

<img src="../img/plugin-chorus.webp" width="591" alt="CHORUS">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **VOICES** | 2 – 4 | 3 | 겹치는 수 |
| **DELAY** | 5 – 30 ms | 12 ms | 겹치는 소리의 늦음 |
| **RATE** | 0.05 Hz – 5 Hz | 0.8 Hz | 흔들리는 속도 |
| **DEPTH** | 0 – 100 % | 40 % | 흔들리는 폭 |
| **LFO SHAPE** | sine · triangle | sine | 흔들리는 모양 |
| **STEREO SPREAD** | 0 – 100 % | 50 % | 좌우로 펼치는 정도 |
| **FEEDBACK** | 0 – 50 % | 0 % | 되먹이는 양 |
| **TONE (HIGH CUT)** | 1 kHz – 20 kHz | 12 kHz | 겹친 소리의 고역 컷 |
| **MIX** | 0 – 100 % | 50 % | 원음과 섞는 비율. 100 이면 효과음만 |

- 그래프의 흰 점은 DEPTH 와 RATE, 네모는 DELAY, 파란 R 점은 좌우 펼침이다.
- 프리셋: Subtle double, Wide ensemble, Lush pad, Fast vibrato-ish.

### FLANGER

아주 짧은 딜레이를 움직여 제트기처럼 쓸리는 소리를 만든다.

<img src="../img/plugin-flanger.webp" width="591" alt="FLANGER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **RATE** | 0.05 Hz – 10 Hz | 0.3 Hz | 쓸리는 속도 |
| **DEPTH** | 0 – 100 % | 60 % | 쓸리는 폭 |
| **MANUAL (DELAY)** | 0.1 – 10 ms | 2 ms | 가운데 딜레이 시간 |
| **FEEDBACK** | −95 – 95 % | 50 % | 세기. − 는 속이 빈 듯한 소리 |
| **STEREO PHASE** | 0 – 180 deg | 90 deg | 좌우가 어긋나는 정도 |
| **MIX** | 0 – 100 % | 50 % | 원음과 섞는 비율. 100 이면 효과음만 |
| **LFO SHAPE** | sine · triangle | triangle | 움직이는 모양 |

- MIX 50 에서 효과가 가장 뚜렷하다. 프리셋: Classic sweep, Jet, Hollow (negative), Gentle stereo.

### PHASER

위상을 움직여 부드럽게 휘도는 소리를 만든다. 일렉트릭 피아노 · 기타에 쓴다.

<img src="../img/plugin-phaser.webp" width="591" alt="PHASER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **RATE** | 0.05 Hz – 10 Hz | 0.5 Hz | 도는 속도 |
| **DEPTH** | 0 – 100 % | 60 % | 도는 폭 |
| **CENTER** | 100 Hz – 5 kHz | 700 Hz | 가운데 주파수 |
| **FEEDBACK** | −95 – 95 % | 30 % | 세기 |
| **STAGES** | 2 · 4 · 6 · 8 · 12 | 4 | 단 수. 많을수록 진하다 |
| **STEREO PHASE** | 0 – 180 deg | 90 deg | 좌우가 어긋나는 정도 |
| **MIX** | 0 – 100 % | 50 % | 원음과 섞는 비율. 100 이면 효과음만 |

- MIX 를 100 으로 하면 위상만 바뀐 소리라 효과가 거의 들리지 않는다. 50 근처로 쓴다.
- 프리셋: Slow 4-stage, Deep 8-stage, Resonant 12, Fast warble.

### TREMOLO / PAN

음량을 주기적으로 흔든다. AUTO-PAN 을 켜면 스테레오 채널에서 좌우로 오간다.

<img src="../img/plugin-tremolo.webp" width="591" alt="TREMOLO / PAN">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **RATE** | 0.1 Hz – 20 Hz | 4 Hz | 속도 |
| **DEPTH** | 0 – 100 % | 50 % | 폭 |
| **LFO SHAPE** | sine · triangle · square | sine | square 는 뚝뚝 끊긴다 |
| **AUTO-PAN** | ON · OFF | OFF | 좌우로 오간다 |
| **STEREO PHASE** | 0 – 180 deg | 0 deg | 좌우가 어긋나는 정도 |

- 프리셋: Gentle, Choppy, Slow auto-pan, Stereo throb.

### PITCH SHIFTER

음정을 바꾼다. 더블링 · 하모니 · 옥타브 효과에 쓴다.

<img src="../img/plugin-pitch.webp" width="591" alt="PITCH SHIFTER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **PITCH** | −12 – 12 st | 0 st | 반음 단위 |
| **FINE** | −100 – 100 cent | 0 cent | 센트 단위 (100 센트 = 반음) |
| **WINDOW** | 10 – 100 ms | 40 ms | 길면 부드럽고 지연이 크다. 짧으면 빠르고 거칠다 |
| **MIX** | 0 – 100 % | 100 % | 원음과 섞는 비율. 100 이면 효과음만 |

- 보컬 더블링은 FINE ±5–15, MIX 30–50 으로 시작한다. 한 음씩 나는 소리에 맞고, 화음은 조금 흔들린다.
- WINDOW 40 ms 에서 약 20–25 ms 늦는다. **이 지연은 다른 채널과 자동으로 맞춰지지 않는다.**

## FEEDBACK · ECHO · NOISE 묶음

### FEEDBACK SUPP

하울링을 스스로 찾아 그 주파수만 좁게 깎는다 (노치). 최대 8개다.

<img src="../img/plugin-fbs.webp" width="591" alt="FEEDBACK SUPP">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **SENSITIVITY** | 6 – 30 dB | 15 dB | 주변보다 이만큼 솟으면 하울링으로 본다. 낮을수록 민감하다 |
| **PERSIST** | 30 – 2000 ms | 200 ms | 이만큼 이어져야 하울링으로 본다 |
| **THRESHOLD** | −90 – −10 dBFS | −50 dBFS | 이보다 작은 소리는 보지 않는다 |
| **NOTCH DEPTH** | −24 – −3 dB | −9 dB | 처음 깎는 양. 이어지면 두 배까지 깊어진다 |
| **NOTCH Q** | 5 – 80 | 30 | 노치의 폭. 클수록 좁다 |
| **MAX NOTCHES** | 1 – 8 | 8 | 노치 수 |
| **DEEPEN RATE** | 0.5 – 60 dB/s | 6 dB/s | 깊어지는 빠르기 |
| **RELEASE RATE** | 0 – 20 dB/s | 1 dB/s | 풀리는 빠르기. 0 이면 풀지 않는다 |
| **FIXED NOTCHES** | 0 – 8 | 0 | 처음 잡은 것 중 풀지 않을 수 |

- 그래프에서 파란 노치는 고정, 주황 노치는 움직이는 것이다. **CLEAR NOTCHES** 로 모두 지운다.
- 공연 전 링아웃: FIXED NOTCHES 를 4 쯤으로 두고 마이크 게인을 천천히 올려 울리는 곳을 차례로 잡는다. 끝나면 3 dB 쯤 내린다.
- 신시사이저나 휘파람처럼 한 음이 길게 이어지면 하울링으로 볼 수 있다. 그런 채널에는 PERSIST 를 늘리거나 쓰지 않는다.

### ECHO CANCEL

화상 회의나 통화에서 상대 목소리가 스피커에서 마이크로 되돌아가는 것을 지운다. 마이크 채널에 넣는다.

<img src="../img/plugin-aec.webp" width="591" alt="ECHO CANCEL">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **ECHO TAIL** | 50 – 400 ms | 200 ms | 다루는 메아리 길이. 큰 방일수록 길게 |
| **RESIDUAL SUPPRESSION** | −60 – 0 dB | −40 dB | 상대만 말할 때 남은 메아리를 줄이는 양 |
| **SUPPRESSION (DOUBLE TALK)** | −60 – 0 dB | −15 dB | 양쪽이 함께 말할 때 줄이는 양 |
| **NOISE REDUCTION** | ON · OFF | OFF | 에어컨 같은 일정한 잡음 줄이기 |
| **NOISE SUPPRESSION** | −40 – 0 dB | −15 dB | 잡음을 줄이는 양 |

- **KEY 에 스피커로 나가는 소리** (상대 목소리 채널이나 버스) 를 꼭 고른다. 고르지 않으면 아무것도 지우지 않는다.
- 상대에게 보내는 버스에는 상대 목소리를 넣지 않는다 (믹스 마이너스). 지연 2 ms. 무대 하울링에는 FEEDBACK SUPP 를 쓴다.

### VOICESEP

학습한 신경망으로 목소리만 남기고 반주를 줄인다. 학습한 모델 (10 ms 용 · 20 ms 용) 로 믹서 안에서 바로 처리하며 인터넷이 필요 없다. **시험판이고** 48 kHz 에서만 동작한다.

<img src="../img/plugin-voicesep.webp" width="591" alt="VOICESEP">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **VOCAL ONLY** | 0 – 1 | 1 | 0 은 원음, 1 은 분리한 소리 |
| **MAX CUT** | −80 – 0 dB | −30 dB | 반주를 깎는 한도. 음질이 먼저면 −10 – −20 dB |
| **RELEASE** | 0 – 500 ms | 0 ms | 깎일 때 천천히 내려가는 시간 |
| **STRENGTH** | 1 – 4 | 1.5 | 세게 깎는 정도. 목소리가 상하면 1 쪽으로 |
| **AUTO MAKEUP** | ON · OFF | ON | 줄어든 목소리 크기를 채운다 |
| **LATENCY** | 10 ms · 20 ms | 10 ms | 20 ms 는 조금 더 깨끗하고 10 ms 는 빠르다 |

- **학습 모델은 비상업용이다.** 대가를 받는 일에는 이 플러그인을 쓰지 않는다 ([LICENSE](../../LICENSE.md)).
- 창 아래 **STATE** 가 1 이면 학습 모델이 동작 중이다. 0 이면 원음이 그대로 지나간다. 샘플레이트가 48 kHz 인지 보고, 맞는데도 0 이면 그 믹서에 모델이 설치되지 않은 것이니 공급처에 문의한다.
- CPU 를 많이 쓴다. 필요한 채널에만 넣고 ENG % 를 본다. 인이어로 듣는 채널에는 10 ms 를 권한다.

## STEREO · METER · UTILITY 묶음

### STEREO IMAGER

저 · 중 · 고 대역마다 좌우 폭을 바꾼다. 스테레오 채널에서만 동작한다.

<img src="../img/plugin-imager.webp" width="591" alt="STEREO IMAGER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **LOW · MID · HIGH** | 0 – 200 % | 100 % | 대역의 폭. 0 은 모노, 100 은 그대로 |
| **200 Hz** | 40 Hz – 1 kHz | 200 Hz | 저역과 중역의 경계 |
| **4.00 kHz** | 1 kHz – 12 kHz | 4 kHz | 중역과 고역의 경계 |
| **OUTPUT** | −12 – 12 dB | 0 dB | 나가는 레벨 |

- 그림에서 대역을 위아래로, 경계를 좌우로 끈다. 저역을 모노로 모으면 서브가 단단해진다.
- **CORRELATION** 이 − 쪽에 머물면 모노로 들을 때 소리가 사라질 수 있다. 폭을 줄인다. 프리셋: Bass mono, Wide, Narrow, Mono.

### LOUDNESS

방송 · 스트리밍 기준의 라우드니스 (LUFS) 와 트루피크를 잰다. 소리는 바뀌지 않는다.

<img src="../img/plugin-meter.webp" width="760" alt="LOUDNESS">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **PROGRAM LOUDNESS** | — | — | 잰 시간 전체의 평균 음량 |
| **TRUE-PEAK MAX** | — | — | 가장 높았던 피크 |
| **LOUDNESS RANGE** | — | — | 작은 곳과 큰 곳의 차이 |
| **SHORT-TERM · MOMENTARY** | — | — | 최근 3초와 0.4초의 음량 |
| **TARGET** | — | — | 목표 −23 · −18 · −16 · −14 LUFS |

- 프로그램을 시작할 때 **RESET** 을 누른다. 쉬는 시간에는 **PAUSE** 로 멈춘다.
- PROGRAM 과 RANGE 는 **창이 열려 있는 동안만** 쌓인다.

### GAIN

레벨을 올리거나 내리고 위상을 뒤집는다. 인서트 사이의 레벨을 맞출 때 쓴다.

<img src="../img/plugin-gain.webp" width="591" alt="GAIN">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **GAIN** | −60 – 24 dB | 0 dB | 레벨 |
| **INVERT** | ON · OFF | OFF | 위상 뒤집기 |

- 플러그인 만들기 예제 (SDK) 와 같은 것이다.

## SURROUND 묶음

메인이 LCR · 5.1 · 7.1 일 때만 목록에 보인다. 모든 스피커에 한꺼번에 걸리므로 메인의 **LINK** 가 켜져 있어야 한다. SURR REVERB 는 위 [REVERB · DELAY](#surr-reverb) 에 있다.

### SURR COMP

서라운드 메인의 모든 스피커를 같은 양으로 누르는 컴프다. 소리 위치가 흔들리지 않는다.

<img src="../img/plugin-scomp.webp" width="760" alt="SURR COMP">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **LFE IN DETECTOR** | ON · OFF | OFF | 켜면 LFE 의 크기에도 반응한다 |

- 나머지 노브는 COMPRESSOR 와 같다.

### SURR LOUDNESS

서라운드 메인의 라우드니스와 트루피크를 잰다. 왼쪽 그림에 스피커 방향마다 크기가 보인다.

<img src="../img/plugin-smeter.webp" width="760" alt="SURR LOUDNESS">

- 읽는 법과 단추는 LOUDNESS 와 같다.

## MEASUREMENT 묶음

### ANALYZER

채널의 소리를 재는 창이다. 스펙트럼 (RTA), 두 신호를 비교하는 전달 함수, 스피커까지의 딜레이, 소음 크기를 본다. 소리는 바뀌지 않는다.

<img src="../img/plugin-analyzer.webp" width="620" alt="ANALYZER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **REFERENCE** | — | — | 비교할 채널. 없으면 RTA 만 나온다 |
| **DELAY** | 0 – 700 ms | 0 ms | 기준을 늦추는 시간. **FIND** 가 찾아 준다 |
| **AVERAGE** | fast · med · slow | med | 느릴수록 선이 매끈하다 |
| **WEIGHT** | — | — | A 는 사람 귀에 맞춘 값, Z 는 보정 없음 |
| **CAL REF · CAL** | — | — | 교정기로 dB SPL 에 맞춘다 |

- 주황은 크기, 보라는 위상, 초록은 코히런스다. 코히런스가 0.3 보다 낮은 곳은 믿기 어려워 선이 끊긴다.
- 스피커를 재는 순서는 [5장](05-plugins.md#스피커-시스템-측정) 에 있다. 위 사진은 EQ 를 건 버스를 핑크 노이즈로 잰 것이다.

### SIGNAL GENERATOR

측정용 소리를 낸다. 빈 입력 채널에 넣는다.

<img src="../img/plugin-siggen.webp" width="591" alt="SIGNAL GENERATOR">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **ON** | ON · OFF | OFF | 소리를 낸다 |
| **SIGNAL** | pink · white · sine | pink | 핑크 노이즈 · 화이트 노이즈 · 사인 |
| **LEVEL RMS** | −80 – 0 dBFS | −20 dBFS | 크기 |
| **SINE FREQ** | 20 Hz – 20 kHz | 1 kHz | 사인의 주파수 |
| **MODE** | replace · add | replace | replace 는 입력 대신, add 는 입력에 더한다 |

- 꺼진 채로 들어간다. LEVEL 을 낮추고 보낼 곳을 확인한 뒤 켠다.

### dB METER

소음계다. 측정 마이크 채널에 넣는다. 소리는 바뀌지 않는다.

<img src="../img/plugin-splmeter.webp" width="591" alt="dB METER">

| 조절 | 범위 | 기본 | 뜻 |
|---|---|---|---|
| **WEIGHT** | A · Z | A | A 는 사람 귀에 맞춘 값, Z 는 보정 없음 |
| **TIME** | fast · slow | slow | FAST 는 0.125초, SLOW 는 1초 평균 |
| **CAL REF** | 40 – 140 dB SPL | 94 dB SPL | 교정기의 값. 보통 94 |

- 교정: 마이크에 교정기를 끼워 켜고 CAL REF 에 그 값을 넣은 뒤 **CAL** 을 누른다. 그 뒤로 dB SPL 로 보인다. 마이크 게인을 바꾸면 다시 한다.
- **LEQ** 는 RESET 뒤의 평균, **MAX** 는 최댓값이다. 법으로 정한 소음 측정에는 인증된 소음계를 쓴다.

[← 단축키와 문제 해결](13-reference.md) · [차례](README.md) · [다음: Plugin Studio →](15-plugin-studio.md)
