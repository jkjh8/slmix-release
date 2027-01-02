# 16. 외부 제어 API

[← Plugin Studio](15-plugin-studio.md) · [차례](README.md) · [다음: 장비 없이 믹싱해 보기 →](17-virtual-rehearsal.md)

Crestron · AMX · Q-SYS · Companion 같은 제어기나 직접 만든 프로그램에서 믹서를 다룰 때 보는 상세 목록이다. 켜는 법과 간단한 예는 [10장](10-control.md) 에 있다. Stream Deck 은 [10장](10-control.md#stream-deck) 의 플러그인을 쓰고, **Custom Control** 에 아래 대상 이름을 넣을 수 있다. AI 앱을 붙이는 MCP 는 [11장](11-ai.md) 에 있다.

- [연결](#연결) · [대상 목록](#대상-목록) · [페이더 값과 dB](#페이더-값과-db)
- [TCP/IP 텍스트 명령](#tcpip-텍스트-명령) · [OSC 메시지](#osc-메시지) · [MIDI 맵](#midi-맵)
- [플러그인 파라미터](#플러그인-파라미터) · [자주 막히는 곳](#자주-막히는-곳)

## 연결

| 방식 | 전송 | 기본 포트 | 특징 |
|---|---|---|---|
| **TCP/IP 텍스트** | TCP · UDP | 4520 | 한 줄이 명령 하나. 쓴 결과를 답으로 돌려준다 |
| **OSC** | UDP | 9000 | 주소 `/slmix/…`. 쓰기에는 답이 없다 |
| **MIDI** | USB | 없음 | CC · 노트 · 프로그램 체인지 · 피치벤드를 대상에 붙인다 |

**SETUP → CONTROL** 에서 더하고 **SAVE** 해야 열린다. 처음에는 아무 포트도 열려 있지 않다. 모두 합쳐 16개까지 더할 수 있다. 포트는 1024–65535 에서 고르고, AES67 · PTP · 웹이 쓰는 포트는 고를 수 없다.

### 권한

| 상태 | 할 수 있는 것 |
|---|---|
| 로그인이 꺼져 있음 | 누구나 읽고 쓴다 |
| 로그인이 켜져 있음, **NO-LOGIN ADDRESSES** 에 적은 주소 | 로그인 없이 읽고 쓴다. `10.0.0.*` 처럼 적을 수 있다 |
| 로그인이 켜져 있음, 그 밖의 주소 | 읽기만. 쓰려면 `login 이름:비밀번호`. 계정에 **CONTROL** 권한이 있어야 한다 |
| USB 로 꽂은 서피스 · MIDI | 로그인 없이 쓴다 |

암호화하지 않는 연결이다. 제어용 네트워크 안에서만 쓰고 인터넷에 열지 않는다.

## 대상 목록

TCP 텍스트 · OSC · MIDI 가 같은 이름을 쓴다. OSC 는 앞에 `/slmix/` 를 붙인다. 대소문자를 가린다.

- `N` 은 콘솔에 보이는 채널 번호다. 스테레오 채널도 번호 하나다.
- 채널 번호 자리에 범위를 쓸 수 있다. 예: `in/1-8/mute`. 한 번에 256개까지.
- 범위를 넘는 값은 끝값으로 맞춰진다. 예: `gain` 에 20 을 쓰면 10 이 된다.

### 채널

| 대상 | 값 | 뜻 |
|---|---|---|
| `in/N/fader` · `bus/N/fader` · `mtx/N/fader` | 0 – 1 | 페이더 위치. 0 = −∞, 0.8 = 0 dB, 1 = +10 dB |
| `in/N/gain` · `bus/N/gain` · `mtx/N/gain` | −120 – 10 dB | 페이더를 dB 로. −120 = −∞ |
| `in/N/mute` · `bus/N/mute` · `mtx/N/mute` | 0 · 1 | 뮤트 |
| `in/N/solo` · `bus/N/solo` | 0 · 1 | 솔로 |
| `in/N/name` · `bus/N/name` · `mtx/N/name` | 문자열 | 이름. 빈 값을 쓰면 기본 이름으로 돌아간다 |
| `in/N/pan` | −1 – 1 | 팬. −1 왼쪽, 0 가운데, 1 오른쪽 |
| `in/N/trim` | −20 – 20 dB | 입력 트림 |
| `in/N/phase` | 0 · 1 | 위상 반전 |

`N` 의 최대는 입력 192, 버스 96, 매트릭스 32 이고 실제로는 **SETUP → MIXER** 에서 정한 수까지다.

### 센드

| 대상 | 값 | 뜻 |
|---|---|---|
| `in/N/send/B/level` | −120 – 10 dB | 입력 N 에서 버스 B 로 보내는 양 |
| `in/N/send/B/on` | 0 · 1 | 센드 켜기 |
| `in/N/send/B/pre` | 0 · 1 | 1 = PRE, 0 = POST |

### EQ · 다이내믹 · 플러그인

| 대상 | 값 | 뜻 |
|---|---|---|
| `in/N/fx/1/<id>` | 플러그인마다 | HPF |
| `in/N/fx/2/<id>` | 〃 | EQ |
| `in/N/fx/3/<id>` | 〃 | GATE |
| `in/N/fx/4/<id>` | 〃 | COMP |
| `in/N/ins/S/<id>` · `bus/N/ins/S/<id>` · `mtx/N/ins/S/<id>` · `main/ins/S/<id>` | 〃 | 인서트 S 번 칸 (1–8) 에 든 플러그인 |
| `…/fx/S/bypass` · `…/ins/S/bypass` | 0 · 1 | 1 = 바이패스 (꺼짐) |

- `<id>` 는 [플러그인 파라미터](#플러그인-파라미터) 표의 id 다. 예: `in/11/fx/2/b1_gain` 은 11번 채널 EQ 첫 밴드의 게인.
- 인서트는 `ins` 로 쓴다. 칸 번호를 따라가므로 앞 칸에 무엇을 넣고 빼도 바뀌지 않는다. `fx` 는 체인의 순서라서 입력 채널의 고정 네 칸 (1–4) 에만 쓰는 것이 안전하다.
- 빈 칸을 부르면 `not found` 다.

### 메인 · VCA · 뮤트 그룹

| 대상 | 값 | 뜻 |
|---|---|---|
| `main/fader` · `main/gain` · `main/mute` | 위와 같음 | 메인 전체 |
| `vca/N/fader` · `gain` · `mute` · `name` | 위와 같음 | VCA 1–16 |
| `mg/N` | 0 · 1 | 뮤트 그룹 켜기 (1–32, 만들어 둔 수까지). `mg/N/on` 도 같다 |
| `mg/N/name` | 문자열 | 뮤트 그룹 이름 |

### 모니터 · 토크백

| 대상 | 값 | 뜻 |
|---|---|---|
| `monitor/level` | −120 – 20 dB | 모니터 레벨 |
| `monitor/dim` · `monitor/mono` | 0 · 1 | 딤 · 모노 |
| `talk/on` | 0 · 1 | 토크백. 1 을 보내고 끝나면 0 을 보낸다 |

### 장면

쓰기만 된다. `recall` 말고는 1 을 보내면 실행된다.

| 대상 | 값 | 뜻 |
|---|---|---|
| `scene/recall` | 번호 · 이름 · CODE | 장면 부르기. CODE 는 대소문자를 가리지 않는다 |
| `scene/next` · `scene/prev` | 1 | 다음 · 이전 장면 부르기 |
| `scene/go` | 1 | 골라 둔 장면 부르기 (머리줄 **GO**) |
| `scene/undo` | 1 | 장면 부르기 취소 |
| `scene/update` | 1 | 지금 상태를 지금 장면에 덮어 저장 |

> **주의** `scene/update` 는 저장된 장면을 바꾼다. 제어기 단추에 넣을 때 조심한다.

## 페이더 값과 dB

`fader` 는 화면의 페이더와 같은 곡선이다. 점 사이는 직선으로 잇는다. dB 로 계산할 때는 `gain` 을 쓰는 편이 쉽다.

| fader | 1.0 | 0.9 | 0.8 | 0.69 | 0.58 | 0.42 | 0.30 | 0.20 | 0.08 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|
| dB | +10 | +5 | 0 | −5 | −10 | −20 | −30 | −40 | −60 | −∞ |

## TCP/IP 텍스트 명령

한 줄이 명령 하나고 줄 끝은 `\n` 또는 `\r\n` 이다. 공백이 든 값은 큰따옴표로 묶는다. `#` 로 시작하는 줄은 무시한다. 오류가 나도 연결은 끊기지 않는다.

| 명령 | 답 | 뜻 |
|---|---|---|
| `get <대상>` | `<대상> <값>` | 읽기. 범위면 한 줄씩 |
| `set <대상> <값>` | `OK <대상> <쓴 뒤의 값>` | 쓰기. 값은 숫자, `on` `off` `true` `false`, 문자열 |
| `inc <대상> [걸음]` · `dec <대상> [걸음]` | `OK <대상> <값>` | 올리기 · 내리기. 걸음을 빼면 1, `fader` 는 0.01, `pan` 은 0.05 |
| `toggle <대상>` | `OK <대상> <값>` | 0 과 1 을 바꾼다. 켜고 끄는 대상에만 쓴다 |
| `scene recall <번호·이름·CODE>` | `OK scene` | 장면 부르기 |
| `scene next` · `prev` · `go` · `undo` · `update` | `OK scene` | 위 장면 표와 같다 |
| `scene list` | `scene <번호> <이름>` 줄들 | 장면 목록 |
| `sub <대상…>` · `sub all` | 지금 값 줄들, `OK`, 이후 바뀔 때마다 `<대상> <값>` | 변화 받기 |
| `unsub <대상…>` · `unsub all` | `OK` | 그만 받기. `all` 은 미터도 멈춘다 |
| `meter sub <채널…> [ms]` | `OK meter <ms>ms`, 이후 `meter …` 줄 | 미터 받기. 50–2000 ms, 기본 100 |
| `meter unsub [채널…]` | `OK` | 미터 그만 받기 |
| `list [앞부분]` | 대상 이름 줄들 | 대상 찾기. 200줄까지. 센드와 플러그인 파라미터는 나오지 않는다 |
| `login <이름>:<비밀번호>` | `OK admin` · `OK operator` · `ERR wrong PIN` | 로그인 |
| `ping` | `PONG` | 연결 확인 |
| `help` · `quit` | 명령 요약 · `OK bye` | |

### 주고받는 예

`>` 는 보낸 줄이다.

```text
> set in/1/gain -5
OK in/1/gain -5
> set in/1-3/mute on
OK in/1/mute 1
OK in/2/mute 1
OK in/3/mute 1
> set in/1/name "Lead Vox"
OK in/1/name "Lead Vox"
> get in/11/fx/2/b1_gain
in/11/fx/2/b1_gain -3
> toggle mg/1
OK mg/1 1
> scene list
scene 1 Walk-in
scene 2 Opening
scene 3 "Song 1"
> scene recall Opening
OK scene
> meter sub in/1-3 main 500
OK meter 500ms
meter in/1 -27.6 in/2 -19.4 in/3 -inf main/L -19.7 main/R -20.5
```

### 변화 받기

- `sub` 를 보내면 지금 값이 먼저 오고, 그다음부터 바뀔 때마다 약 60 ms 간격으로 묶여 온다. TCP 는 연결이 살아 있는 동안 이어진다.
- 값이 부드럽게 움직이는 동안에는 중간 값도 온다. 마지막에 온 값이 지금 값이다.
- 내가 방금 쓴 값은 300 ms 동안 되돌아오지 않는다.

### 미터

- 채널은 `in/1-8` `in/*` `bus/3` `mtx/2` `main` 처럼 쓴다. 한 연결에서 512개까지.
- 한 줄에 구독한 채널이 모두 들어 있다. 단위는 dBFS, 무음은 `-inf`. 메인은 `main/L` `main/R` 처럼 나뉜다.
- UDP 로는 미터를 받을 수 없다.

### 오류

| 답 | 까닭 |
|---|---|
| `ERR login required` | 읽기 전용 상태다. 로그인하거나 **NO-LOGIN ADDRESSES** 에 주소를 넣는다 |
| `ERR wrong PIN` | 이름이나 비밀번호가 틀렸다. 여러 번 틀리면 잠시 막힌다 |
| `ERR <대상> not found` | 없는 채널, 빈 인서트 칸, 없는 파라미터 |
| `ERR <대상> fx param` | 그 플러그인에 없는 파라미터 id |
| `ERR <대상>: bad range` | 범위가 256개를 넘거나 거꾸로다 |
| `ERR scene no such scene` | 그런 번호 · 이름 · CODE 가 없다 |
| `ERR unknown command (help)` | 명령 이름이 틀렸다 |

## OSC 메시지

주소는 `/slmix/` + 대상이다. 값은 `i` `f` `s` `T` `F` 로 보낸다 (`h` `d` `b` 도 읽는다). 번들도 된다.

| 메시지 | 답 | 뜻 |
|---|---|---|
| `/slmix/<대상> <값>` | 없음 | 쓰기. 확인하려면 다시 읽는다 |
| `/slmix/<대상>` | `/slmix/<대상> <값>` | 값 없이 보내면 읽기 |
| `/slmix/subscribe [대상…]` | 지금 값, 이후 바뀔 때마다 | 대상을 빼면 전체. **15초 안에 다시 보내야** 이어진다 |
| `/slmix/unsubscribe` | 없음 | 그만 받기 |
| `/slmix/meters/subscribe <in·bus·main·mtx> [ms]` | `/slmix/meters/<묶음>` 에 채널 수만큼 `f` | 미터. dBFS, 무음은 −120. 이것도 15초 안에 다시 보낸다 |
| `/slmix/meters/unsubscribe [묶음]` | 없음 | 미터 그만 받기 |
| `/slmix/login "이름:비밀번호"` | `/slmix/login <0·1·2>` | 0 = 읽기만, 1 = 조작, 2 = 관리자 |
| `/slmix/ping` | `/slmix/pong` | 연결 확인 |

- 답의 타입: 켜고 끄는 값은 `i`, 다른 숫자는 `f`, 이름은 `s`.
- 답은 보낸 쪽의 주소와 포트로 온다.
- 없는 주소를 보내면 아무 답도 없다.

| 예 | 뜻 |
|---|---|
| `/slmix/in/1/fader ,f 0.8` | 1번 입력을 0 dB 로 |
| `/slmix/in/1/mute ,i 1` 또는 `,T` | 1번 입력 뮤트 |
| `/slmix/in/3/send/2/level ,f -6.0` | 3번 입력을 버스 2 로 −6 dB |
| `/slmix/bus/5/ins/1/bypass ,i 1` | 버스 5 의 1번 인서트 끄기 |
| `/slmix/scene/recall ,s "Opening"` | 이름으로 장면 부르기 |

## MIDI 맵

**SETUP → CONTROL → MIDI MAP** 에서 만든다. 항목은 512개까지.

| 종류 | 뜻 |
|---|---|
| `cc` | 컨트롤 체인지 0–127 |
| `cc14` | 14비트 CC. 번호 0–31 과 그 번호 + 32 를 함께 쓴다 |
| `note` | 노트. 단추에 쓴다 |
| `pc` | 프로그램 체인지. `scene/recall` 에 붙이면 프로그램 번호 + 1 번 장면을 부른다 |
| `pb` | 피치벤드 (14비트) |

| 방식 | 뜻 |
|---|---|
| **AUTO** | 켜고 끄는 대상은 TOGGLE, 나머지는 ABSOLUTE |
| **ABSOLUTE** | 위치 그대로. 0–127 이 대상의 처음부터 끝까지 |
| **RELATIVE** (sign bit) · (2's compl.) · (64 = 0) | 끝없이 도는 노브. 컨트롤러 설명서의 relative 방식에 맞춘다 |
| **TOGGLE** | 누를 때마다 뒤집기 |
| **MOMENTARY** | 누르는 동안만 켜짐. `talk/on` 에 알맞다 |
| **ON** · **OFF** | 늘 켜기 · 늘 끄기 |

`gain` 과 센드 레벨은 페이더 곡선을 따라 움직인다. 값이 바뀌면 같은 메시지를 컨트롤러로 되돌려 보내 램프와 모터 페이더를 맞춘다.

## 플러그인 파라미터

`in/N/fx/S/<id>` 와 `…/ins/S/<id>` 에 쓰는 id 다. 값은 표의 단위 그대로 쓴다. 고르는 값은 앞의 숫자를 보낸다. 노브의 뜻은 [14장](14-plugin-reference.md) 에 있다.

제목 옆의 이름은 플러그인 종류다. 직접 올린 플러그인의 id 는 만든 사람이 정한 것을 쓴다.

[HPF](#hpf-hpf) · [PARAMETRIC EQ](#parametric-eq-eq4) · [DYNAMIC EQ](#dynamic-eq-deq) · [GRAPHIC EQ](#graphic-eq-geq31) · [BRICKWALL EQ](#brickwall-eq-bwall) · [HIGH-PASS](#high-pass-hpfilter) · [LOW-PASS](#low-pass-lpfilter) · [COMPRESSOR](#compressor-comp) · [GATE](#gate-gate) · [LIMITER](#limiter-lim) · [FET COMP](#fet-comp-vfet) · [OPTO LEVEL](#opto-level-vopto) · [DE-ESSER](#de-esser-deesser) · [MULTIBAND COMP](#multiband-comp-mbcomp) · [TRANSIENT](#transient-transient) · [SATURATION](#saturation-saturator) · [EXCITER](#exciter-exciter) · [MAXIMIZER](#maximizer-maximizer) · [REVERB](#reverb-reverb) · [REVERB HQ](#reverb-hq-hqverb) · [STUDIO REVERB](#studio-reverb-sverb) · [CONV REVERB](#conv-reverb-convverb) · [SURR REVERB](#surr-reverb-sreverb) · [DELAY](#delay-delay) · [TAPE DELAY](#tape-delay-tape) · [CHORUS](#chorus-chorus) · [FLANGER](#flanger-flanger) · [PHASER](#phaser-phaser) · [TREMOLO / PAN](#tremolo--pan-tremolo) · [PITCH SHIFTER](#pitch-shifter-pitch) · [FEEDBACK SUPP](#feedback-supp-fbs) · [ECHO CANCEL](#echo-cancel-aec) · [VOICESEP](#voicesep-voicesep) · [STEREO IMAGER](#stereo-imager-imager) · [LOUDNESS](#loudness-meter) · [GAIN](#gain-gain) · [SURR COMP](#surr-comp-scomp) · [SURR LOUDNESS](#surr-loudness-smeter) · [ANALYZER](#analyzer-analyzer) · [SIGNAL GENERATOR](#signal-generator-siggen) · [dB METER](#db-meter-splmeter)

#### HPF `hpf`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `slope` | Slope | 0 = 12 · 1 = 24 · 2 = 48 | 0 |
| `fc` | Frequency | 10 – 1000 Hz | 80 |
| `on` | On | 0 · 1 | 1 |

#### PARAMETRIC EQ `eq4`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `b1_type` | Band 1 type | 0 = peak · 1 = low_shelf · 2 = high_shelf · 3 = notch · 4 = hpf · 5 = lpf | 1 |
| `b1_fc` | Band 1 freq | 20 – 20000 Hz | 120 |
| `b1_q` | Band 1 Q | 0.1 – 50 | 0.707 |
| `b1_gain` | Band 1 gain | −24 – 24 dB | 0 |
| `b1_on` | Band 1 on | 0 · 1 | 0 |
| `b2_type` | Band 2 type | 0 = peak · 1 = low_shelf · 2 = high_shelf · 3 = notch · 4 = hpf · 5 = lpf | 0 |
| `b2_fc` | Band 2 freq | 20 – 20000 Hz | 500 |
| `b2_q` | Band 2 Q | 0.1 – 50 | 0.707 |
| `b2_gain` | Band 2 gain | −24 – 24 dB | 0 |
| `b2_on` | Band 2 on | 0 · 1 | 0 |
| `b3_type` | Band 3 type | 0 = peak · 1 = low_shelf · 2 = high_shelf · 3 = notch · 4 = hpf · 5 = lpf | 0 |
| `b3_fc` | Band 3 freq | 20 – 20000 Hz | 2500 |
| `b3_q` | Band 3 Q | 0.1 – 50 | 0.707 |
| `b3_gain` | Band 3 gain | −24 – 24 dB | 0 |
| `b3_on` | Band 3 on | 0 · 1 | 0 |
| `b4_type` | Band 4 type | 0 = peak · 1 = low_shelf · 2 = high_shelf · 3 = notch · 4 = hpf · 5 = lpf | 2 |
| `b4_fc` | Band 4 freq | 20 – 20000 Hz | 8000 |
| `b4_q` | Band 4 Q | 0.1 – 50 | 0.707 |
| `b4_gain` | Band 4 gain | −24 – 24 dB | 0 |
| `b4_on` | Band 4 on | 0 · 1 | 0 |
| `q_mode` | Q mode | 0 = constant · 1 = proportional | 0 |

#### DYNAMIC EQ `deq`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `b1_on` | Band 1 on | 0 · 1 | 0 |
| `b1_type` | Band 1 type | 0 = bell · 1 = low_shelf · 2 = high_shelf | 1 |
| `b1_freq` | Band 1 freq | 20 – 20000 Hz | 120 |
| `b1_q` | Band 1 Q | 0.3 – 10 | 1.4 |
| `b1_gain` | Band 1 static gain | −18 – 18 dB | 0 |
| `b1_thr` | Band 1 threshold | −60 – 0 dB | −30 |
| `b1_ratio` | Band 1 ratio | 1 – 20 | 3 |
| `b1_range` | Band 1 range | 0 – 24 dB | 6 |
| `b1_attack` | Band 1 attack | 0.1 – 200 ms | 5 |
| `b1_release` | Band 1 release | 5 – 2000 ms | 100 |
| `b1_mode` | Band 1 mode | 0 = compress · 1 = expand · 2 = upward | 0 |
| `b2_on` | Band 2 on | 0 · 1 | 0 |
| `b2_type` | Band 2 type | 0 = bell · 1 = low_shelf · 2 = high_shelf | 0 |
| `b2_freq` | Band 2 freq | 20 – 20000 Hz | 400 |
| `b2_q` | Band 2 Q | 0.3 – 10 | 1.4 |
| `b2_gain` | Band 2 static gain | −18 – 18 dB | 0 |
| `b2_thr` | Band 2 threshold | −60 – 0 dB | −30 |
| `b2_ratio` | Band 2 ratio | 1 – 20 | 3 |
| `b2_range` | Band 2 range | 0 – 24 dB | 6 |
| `b2_attack` | Band 2 attack | 0.1 – 200 ms | 5 |
| `b2_release` | Band 2 release | 5 – 2000 ms | 100 |
| `b2_mode` | Band 2 mode | 0 = compress · 1 = expand · 2 = upward | 0 |
| `b3_on` | Band 3 on | 0 · 1 | 0 |
| `b3_type` | Band 3 type | 0 = bell · 1 = low_shelf · 2 = high_shelf | 0 |
| `b3_freq` | Band 3 freq | 20 – 20000 Hz | 3000 |
| `b3_q` | Band 3 Q | 0.3 – 10 | 1.4 |
| `b3_gain` | Band 3 static gain | −18 – 18 dB | 0 |
| `b3_thr` | Band 3 threshold | −60 – 0 dB | −30 |
| `b3_ratio` | Band 3 ratio | 1 – 20 | 3 |
| `b3_range` | Band 3 range | 0 – 24 dB | 6 |
| `b3_attack` | Band 3 attack | 0.1 – 200 ms | 5 |
| `b3_release` | Band 3 release | 5 – 2000 ms | 100 |
| `b3_mode` | Band 3 mode | 0 = compress · 1 = expand · 2 = upward | 0 |
| `b4_on` | Band 4 on | 0 · 1 | 0 |
| `b4_type` | Band 4 type | 0 = bell · 1 = low_shelf · 2 = high_shelf | 2 |
| `b4_freq` | Band 4 freq | 20 – 20000 Hz | 8000 |
| `b4_q` | Band 4 Q | 0.3 – 10 | 1.4 |
| `b4_gain` | Band 4 static gain | −18 – 18 dB | 0 |
| `b4_thr` | Band 4 threshold | −60 – 0 dB | −30 |
| `b4_ratio` | Band 4 ratio | 1 – 20 | 3 |
| `b4_range` | Band 4 range | 0 – 24 dB | 6 |
| `b4_attack` | Band 4 attack | 0.1 – 200 ms | 5 |
| `b4_release` | Band 4 release | 5 – 2000 ms | 100 |
| `b4_mode` | Band 4 mode | 0 = compress · 1 = expand · 2 = upward | 0 |

#### GRAPHIC EQ `geq31`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `g20` | 20 Hz | −12 – 12 dB | 0 |
| `g25` | 25 Hz | −12 – 12 dB | 0 |
| `g31` | 31.5 Hz | −12 – 12 dB | 0 |
| `g40` | 40 Hz | −12 – 12 dB | 0 |
| `g50` | 50 Hz | −12 – 12 dB | 0 |
| `g63` | 63 Hz | −12 – 12 dB | 0 |
| `g80` | 80 Hz | −12 – 12 dB | 0 |
| `g100` | 100 Hz | −12 – 12 dB | 0 |
| `g125` | 125 Hz | −12 – 12 dB | 0 |
| `g160` | 160 Hz | −12 – 12 dB | 0 |
| `g200` | 200 Hz | −12 – 12 dB | 0 |
| `g250` | 250 Hz | −12 – 12 dB | 0 |
| `g315` | 315 Hz | −12 – 12 dB | 0 |
| `g400` | 400 Hz | −12 – 12 dB | 0 |
| `g500` | 500 Hz | −12 – 12 dB | 0 |
| `g630` | 630 Hz | −12 – 12 dB | 0 |
| `g800` | 800 Hz | −12 – 12 dB | 0 |
| `g1k` | 1 kHz | −12 – 12 dB | 0 |
| `g1k25` | 1.25 kHz | −12 – 12 dB | 0 |
| `g1k6` | 1.6 kHz | −12 – 12 dB | 0 |
| `g2k` | 2 kHz | −12 – 12 dB | 0 |
| `g2k5` | 2.5 kHz | −12 – 12 dB | 0 |
| `g3k15` | 3.15 kHz | −12 – 12 dB | 0 |
| `g4k` | 4 kHz | −12 – 12 dB | 0 |
| `g5k` | 5 kHz | −12 – 12 dB | 0 |
| `g6k3` | 6.3 kHz | −12 – 12 dB | 0 |
| `g8k` | 8 kHz | −12 – 12 dB | 0 |
| `g10k` | 10 kHz | −12 – 12 dB | 0 |
| `g12k5` | 12.5 kHz | −12 – 12 dB | 0 |
| `g16k` | 16 kHz | −12 – 12 dB | 0 |
| `g20k` | 20 kHz | −12 – 12 dB | 0 |
| `q_mode` | Q mode | 0 = constant · 1 = proportional | 1 |
| `level` | Output level | −12 – 12 dB | 0 |

#### BRICKWALL EQ `bwall`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `hp_on` | Low cut on | 0 · 1 | 1 |
| `hp_freq` | Low cut | 10 – 2000 Hz | 30 |
| `hp_slope` | Low cut slope | 0 = 24 · 1 = 48 · 2 = 72 · 3 = 96 | 3 |
| `lp_on` | High cut on | 0 · 1 | 1 |
| `lp_freq` | High cut | 1000 – 22000 Hz | 18000 |
| `lp_slope` | High cut slope | 0 = 24 · 1 = 48 · 2 = 72 · 3 = 96 | 3 |
| `b1_type` | Band 1 type | 0 = peak · 1 = low_shelf · 2 = high_shelf · 3 = notch · 4 = hpf · 5 = lpf | 1 |
| `b1_fc` | Band 1 freq | 20 – 20000 Hz | 120 |
| `b1_q` | Band 1 Q | 0.1 – 50 | 0.707 |
| `b1_gain` | Band 1 gain | −24 – 24 dB | 0 |
| `b1_on` | Band 1 on | 0 · 1 | 0 |
| `b2_type` | Band 2 type | 0 = peak · 1 = low_shelf · 2 = high_shelf · 3 = notch · 4 = hpf · 5 = lpf | 0 |
| `b2_fc` | Band 2 freq | 20 – 20000 Hz | 500 |
| `b2_q` | Band 2 Q | 0.1 – 50 | 0.707 |
| `b2_gain` | Band 2 gain | −24 – 24 dB | 0 |
| `b2_on` | Band 2 on | 0 · 1 | 0 |
| `b3_type` | Band 3 type | 0 = peak · 1 = low_shelf · 2 = high_shelf · 3 = notch · 4 = hpf · 5 = lpf | 0 |
| `b3_fc` | Band 3 freq | 20 – 20000 Hz | 2500 |
| `b3_q` | Band 3 Q | 0.1 – 50 | 0.707 |
| `b3_gain` | Band 3 gain | −24 – 24 dB | 0 |
| `b3_on` | Band 3 on | 0 · 1 | 0 |
| `b4_type` | Band 4 type | 0 = peak · 1 = low_shelf · 2 = high_shelf · 3 = notch · 4 = hpf · 5 = lpf | 2 |
| `b4_fc` | Band 4 freq | 20 – 20000 Hz | 8000 |
| `b4_q` | Band 4 Q | 0.1 – 50 | 0.707 |
| `b4_gain` | Band 4 gain | −24 – 24 dB | 0 |
| `b4_on` | Band 4 on | 0 · 1 | 0 |
| `mode` | Mode | 0 = eq · 1 = split | 0 |
| `xo_slope` | Split slope | 0 = 24 · 1 = 48 | 1 |
| `x1_freq` | Split 1–2 | 20 – 20000 Hz | 200 |
| `x2_freq` | Split 2–3 | 20 – 20000 Hz | 1500 |
| `x3_freq` | Split 3–4 | 20 – 20000 Hz | 6000 |
| `s1_gain` | Split band 1 gain | −60 – 12 dB | 0 |
| `s2_gain` | Split band 2 gain | −60 – 12 dB | 0 |
| `s3_gain` | Split band 3 gain | −60 – 12 dB | 0 |
| `s4_gain` | Split band 4 gain | −60 – 12 dB | 0 |
| `s1_on` | Split band 1 on | 0 · 1 | 1 |
| `s2_on` | Split band 2 on | 0 · 1 | 1 |
| `s3_on` | Split band 3 on | 0 · 1 | 1 |
| `s4_on` | Split band 4 on | 0 · 1 | 1 |

#### HIGH-PASS `hpfilter`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `type` | Type | 0 = butterworth · 1 = linkwitz-riley · 2 = bessel | 0 |
| `slope` | Slope | 0 = 6 · 1 = 12 · 2 = 18 · 3 = 24 · 4 = 30 · 5 = 36 · 6 = 42 · 7 = 48 | 3 |
| `freq` | Freq | 10 – 20000 Hz | 80 |

#### LOW-PASS `lpfilter`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `type` | Type | 0 = butterworth · 1 = linkwitz-riley · 2 = bessel | 0 |
| `slope` | Slope | 0 = 6 · 1 = 12 · 2 = 18 · 3 = 24 · 4 = 30 · 5 = 36 · 6 = 42 · 7 = 48 | 3 |
| `freq` | Freq | 10 – 20000 Hz | 12000 |

#### COMPRESSOR `comp`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `thr` | Threshold | −60 – 0 dB | −20 |
| `ratio` | Ratio | 1 – 20 | 4 |
| `knee` | Knee | 0 – 24 dB | 6 |
| `attack` | Attack | 0.05 – 500 ms | 5 |
| `release` | Release | 1 – 5000 ms | 50 |
| `makeup` | Makeup | 0 – 24 dB | 0 |
| `detector` | Detector | 0 = peak · 1 = rms | 0 |
| `sc_hpf` | Sidechain HPF | 0 – 1000 Hz | 0 |
| `hold` | Hold | 0 – 500 ms | 0 |
| `smooth` | Smoothing | 0 = 1pole · 1 = 2pole | 0 |

#### GATE `gate`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `thr` | Threshold | −90 – 0 dB | −40 |
| `attack` | Attack | 0.05 – 200 ms | 1 |
| `release` | Release | 1 – 5000 ms | 100 |
| `hold` | Hold | 0 – 2000 ms | 50 |
| `range` | Range | −90 – 0 dB | −40 |
| `hyst` | Hysteresis | 0 – 20 dB | 4 |
| `ratio` | Ratio | 0 – 20 | 0 |
| `key_hpf` | Key HPF | 0 – 5000 Hz | 0 |
| `key_lpf` | Key LPF | 0 – 20000 Hz | 0 |
| `lookahead` | Lookahead | 0 – 10 ms | 0 |

#### LIMITER `lim`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `thr` | Threshold | −40 – 0 dB | −1 |
| `release` | Release | 1 – 5000 ms | 100 |
| `hold` | Hold | 0 – 500 ms | 20 |

#### FET COMP `vfet`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `input` | Input | −20 – 40 dB | 0 |
| `output` | Output | −40 – 20 dB | 0 |
| `attack` | Attack | 20 – 800 µs | 200 |
| `release` | Release | 50 – 1100 ms | 300 |
| `ratio` | Ratio | 0 = 4 · 1 = 8 · 2 = 12 · 3 = 20 · 4 = all | 0 |
| `mix` | Mix | 0 – 100 % | 100 |

#### OPTO LEVEL `vopto`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `peak` | Peak reduction | 0 – 100 % | 40 |
| `gain` | Gain | −20 – 40 dB | 0 |
| `mode` | Mode | 0 = compress · 1 = limit | 0 |

#### DE-ESSER `deesser`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `freq` | Frequency | 2000 – 14000 Hz | 6500 |
| `thr` | Threshold | −60 – 0 dB | −30 |
| `range` | Range | 0 – 24 dB | 10 |
| `attack` | Attack | 0.1 – 20 ms | 0.5 |
| `release` | Release | 5 – 500 ms | 60 |
| `mode` | Mode | 0 = split · 1 = wide | 0 |
| `listen` | Listen | 0 · 1 | 0 |

#### MULTIBAND COMP `mbcomp`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `x1_freq` | Split low–mid | 40 – 2000 Hz | 200 |
| `x2_freq` | Split mid–high | 400 – 16000 Hz | 3000 |
| `b1_thr` | Band 1 threshold | −60 – 0 dB | −20 |
| `b1_ratio` | Band 1 ratio | 1 – 20 | 3 |
| `b1_attack` | Band 1 attack | 0.1 – 200 ms | 10 |
| `b1_release` | Band 1 release | 10 – 2000 ms | 150 |
| `b1_makeup` | Band 1 makeup | −12 – 24 dB | 0 |
| `b1_on` | Band 1 on | 0 · 1 | 1 |
| `b2_thr` | Band 2 threshold | −60 – 0 dB | −20 |
| `b2_ratio` | Band 2 ratio | 1 – 20 | 3 |
| `b2_attack` | Band 2 attack | 0.1 – 200 ms | 10 |
| `b2_release` | Band 2 release | 10 – 2000 ms | 150 |
| `b2_makeup` | Band 2 makeup | −12 – 24 dB | 0 |
| `b2_on` | Band 2 on | 0 · 1 | 1 |
| `b3_thr` | Band 3 threshold | −60 – 0 dB | −20 |
| `b3_ratio` | Band 3 ratio | 1 – 20 | 3 |
| `b3_attack` | Band 3 attack | 0.1 – 200 ms | 10 |
| `b3_release` | Band 3 release | 10 – 2000 ms | 150 |
| `b3_makeup` | Band 3 makeup | −12 – 24 dB | 0 |
| `b3_on` | Band 3 on | 0 · 1 | 1 |

#### TRANSIENT `transient`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `attack` | Attack | −100 – 100 % | 0 |
| `sustain` | Sustain | −100 – 100 % | 0 |
| `sustain_time` | Sustain time | 20 – 1000 ms | 200 |
| `output` | Output | −12 – 12 dB | 0 |

#### SATURATION `saturator`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `mode` | Mode | 0 = tube · 1 = tape · 2 = clip | 0 |
| `drive` | Drive | 0 – 36 dB | 12 |
| `even` | Even (tube) | 0 – 100 % | 30 |
| `hicut` | High cut | 2000 – 20000 Hz | 20000 |
| `auto` | Auto gain | 0 · 1 | 1 |
| `out` | Output | −24 – 12 dB | 0 |
| `mix` | Mix | 0 – 100 % | 100 |

#### EXCITER `exciter`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `tune` | Tune | 1000 – 12000 Hz | 4000 |
| `harm` | Harmonics | 0 – 36 dB | 18 |
| `char` | Character | 0 – 100 % | 30 |
| `amount` | Amount | −40 – 6 dB | −6 |
| `out` | Output | −12 – 12 dB | 0 |

#### MAXIMIZER `maximizer`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `threshold` | Threshold | −30 – 0 dB | 0 |
| `ceiling` | Ceiling | −12 – 0 dB | −0.3 |
| `release` | Release | 1 – 1000 ms | 50 |
| `auto` | Auto release | 0 · 1 | 1 |
| `hold` | Hold | 0 – 20 ms | 10 |
| `tp` | True peak | 0 · 1 | 1 |
| `link` | Channel link | 0 – 100 % | 100 |
| `knee` | Knee | 0 – 6 dB | 0 |
| `bands` | Bands | 0 = 1 band · 1 = 3 bands · 2 = 4 bands | 0 |
| `xo1` | Crossover 1 | 40 – 500 Hz | 120 |
| `xo2` | Crossover 2 | 200 – 5000 Hz | 1000 |
| `xo3` | Crossover 3 | 1000 – 16000 Hz | 6000 |
| `dither` | Dither | 0 = off · 1 = 24 bit · 2 = 20 bit · 3 = 16 bit | 0 |
| `shape` | Noise shaping | 0 · 1 | 0 |
| `bg1` | Band 1 gain | −12 – 12 dB | 0 |
| `bg2` | Band 2 gain | −12 – 12 dB | 0 |
| `bg3` | Band 3 gain | −12 – 12 dB | 0 |
| `bg4` | Band 4 gain | −12 – 12 dB | 0 |

#### REVERB `reverb`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `mix` | Mix | 0 – 100 % | 25 |
| `predelay` | Pre-delay | 0 – 200 ms | 20 |
| `decay` | Decay (RT60) | 0.2 – 20 s | 2 |
| `size` | Size | 10 – 100 % | 70 |
| `hf_ratio` | HF decay ratio | 0.1 – 1 | 0.5 |
| `diffusion` | Diffusion | 0 – 100 % | 70 |
| `mod` | Modulation | 0 – 100 % | 25 |
| `locut` | Low cut | 20 – 1000 Hz | 100 |
| `hicut` | High cut | 1000 – 20000 Hz | 10000 |
| `width` | Width | 0 – 100 % | 100 |

#### REVERB HQ `hqverb`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `mix` | Mix | 0 – 100 % | 30 |
| `predelay` | Pre-delay | 0 – 200 ms | 20 |
| `size` | Size | 0.4 – 2 | 1 |
| `decay` | Decay (RT60) | 0.2 – 20 s | 2 |
| `damp_freq` | Damping freq | 500 – 16000 Hz | 5000 |
| `damp` | HF decay ratio | 0.05 – 1 | 0.5 |
| `bass` | LF decay ratio | 0.5 – 2 | 1.1 |
| `diffusion` | Diffusion | 0 – 1 | 0.75 |
| `mod_depth` | Mod depth | 0 – 1 | 0.3 |
| `mod_rate` | Mod rate | 0.05 – 3 Hz | 0.6 |
| `early` | Early reflections | −40 – 0 dB | −6 |
| `width` | Width | 0 – 1.5 | 1 |
| `lowcut` | Low cut | 20 – 1000 Hz | 80 |
| `highcut` | High cut | 1000 – 20000 Hz | 12000 |
| `er_type` | Space (early pattern) | 0 = classic · 1 = small room · 2 = studio · 3 = club · 4 = concert hall · 5 = church · 6 = chamber · 7 = plate · 8 = ambience · 9 = arena | 0 |
| `late_delay` | Late delay | 0 – 100 ms | 0 |
| `er_hicut` | Early hi cut | 1000 – 20000 Hz | 20000 |

#### STUDIO REVERB `sverb`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `algo` | Algorithm | 0 = plate · 1 = hall · 2 = room · 3 = inverse | 1 |
| `in_level` | Level input | 0 – 1 | 0.5 |
| `out_level` | Level output | 0 – 1 | 1 |
| `mix` | Mix | 0 – 100 % | 100 |
| `in_image` | Image in | −90 – 90 | 45 |
| `out_image` | Image out | −360 – 360 | 45 |
| `rvb_time` | Reverb time | 0 – 100 % | 72 |
| `inv_time` | Inverse time | 140 – 720 ms | 406 |
| `low_time` | Reverb low time | 0.2 – 4 x | 1 |
| `crossover` | Crossover | 20 – 20000 Hz | 600 |
| `hi_freq` | High freq | 20 – 20000 Hz | 8000 |
| `hi_damp` | High damping | 0 – 24 dB | 12 |
| `predelay` | Pre delay | 0 – 250 ms | 20 |
| `size` | Reverb size | 4 – 40 m | 20 |
| `diffusion` | Diffusion | 0 – 100 % | 70 |
| `buildup` | Buildup | 0 – 100 % | 50 |
| `disperse` | Disperse | 0 – 100 % | 15 |
| `modulation` | Modulation | 0 – 100 % | 20 |
| `mod_move` | Modulation movement | 0 – 23.2 | 0 |
| `out_lo_freq` | Output low freq | 20 – 20000 Hz | 1000 |
| `out_lo_cut` | Output low gain | 0 – 24 dB | 0 |
| `out_hi_freq` | Output high freq | 20 – 20000 Hz | 10000 |
| `out_hi_cut` | Output high gain | 0 – 24 dB | 0 |
| `refl_time_l` | Reflec delay L | 0 – 500 ms | 0 |
| `refl_level_l` | Reflec delay level L | 0 – 1 | 0 |
| `refl_time_r` | Reflec delay R | 0 – 500 ms | 0 |
| `refl_level_r` | Reflec delay level R | 0 – 1 | 0 |
| `echo_time_l` | Echo delay L | 0 – 500 ms | 0 |
| `echo_feed_l` | Echo delay feedback L | −100 – 100 % | 0 |
| `echo_time_r` | Echo delay R | 0 – 500 ms | 0 |
| `echo_feed_r` | Echo delay feedback R | −100 – 100 % | 0 |
| `decay_level` | Decay level mix | 0 – 1 | 1 |
| `refl_mix` | Reflec mix | 0 – 100 % | 0 |
| `low_slope` | Low slope | −64 – 63 | 0 |
| `mid_slope` | Mid slope | −64 – 63 | 32 |

#### CONV REVERB `convverb`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `ir` | Impulse response | 0 = studio (synth) · 1 = drum room (synth) · 2 = chamber (synth) · 3 = concert hall (synth) · 4 = large hall (synth) · 5 = cathedral (synth) · 6 = plate (synth) · 7 = spring (synth) · 8 = jack lyons concert hall · 9 = york minster · 10 = cathedral · 11 = small church · 12 = studio b · 13 = dark plate · 14 = bx spring | 8 |
| `mix` | Mix | 0 – 100 % | 30 |
| `predelay` | Pre-delay | 0 – 250 ms | 0 |
| `length` | Length | 10 – 100 % | 100 |
| `lowcut` | Low cut | 20 – 1000 Hz | 20 |
| `highcut` | High cut | 1000 – 20000 Hz | 20000 |
| `width` | Width | 0 – 1.5 | 1 |
| `input` | Input | 0 = stereo · 1 = mono | 0 |

#### SURR REVERB `sreverb`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `mix` | Mix | 0 – 100 % | 30 |
| `predelay` | Pre-delay | 0 – 200 ms | 20 |
| `size` | Size | 0.4 – 2 | 1 |
| `decay` | Decay (RT60) | 0.2 – 20 s | 2 |
| `damp_freq` | Damping freq | 500 – 16000 Hz | 5000 |
| `damp` | HF decay ratio | 0.05 – 1 | 0.5 |
| `bass` | LF decay ratio | 0.5 – 2 | 1.1 |
| `diffusion` | Diffusion | 0 – 1 | 0.75 |
| `mod_depth` | Mod depth | 0 – 1 | 0.3 |
| `mod_rate` | Mod rate | 0.05 – 3 Hz | 0.6 |
| `early` | Early reflections | −40 – 0 dB | −6 |
| `width` | Width | 0 – 1.5 | 1 |
| `lowcut` | Low cut | 20 – 1000 Hz | 80 |
| `highcut` | High cut | 1000 – 20000 Hz | 12000 |
| `rear` | Rear level | −24 – 6 dB | 0 |
| `center` | Center level | −40 – 6 dB | −6 |

#### DELAY `delay`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `time` | Delay | 0 – 500 ms | 0 |
| `split` | L/R separate | 0 · 1 | 0 |
| `time_r` | Delay R | 0 – 500 ms | 0 |

#### TAPE DELAY `tape`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `time` | Time | 1 – 2000 ms | 350 |
| `feedback` | Feedback | 0 – 110 % | 40 |
| `mix` | Mix | 0 – 100 % | 30 |
| `wow` | Wow | 0 – 100 % | 15 |
| `flutter` | Flutter | 0 – 100 % | 10 |
| `drive` | Saturation | 0 – 24 dB | 3 |
| `locut` | Low cut | 20 – 2000 Hz | 120 |
| `hicut` | High cut | 1000 – 20000 Hz | 5000 |
| `pingpong` | Ping-pong | 0 · 1 | 0 |

#### CHORUS `chorus`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `voices` | Voices | 2 – 4 | 3 |
| `delay` | Delay | 5 – 30 ms | 12 |
| `rate` | Rate | 0.05 – 5 Hz | 0.8 |
| `depth` | Depth | 0 – 100 % | 40 |
| `shape` | LFO shape | 0 = sine · 1 = triangle | 0 |
| `spread` | Stereo spread | 0 – 100 % | 50 |
| `feedback` | Feedback | 0 – 50 % | 0 |
| `tone` | Tone (high cut) | 1000 – 20000 Hz | 12000 |
| `mix` | Mix | 0 – 100 % | 50 |

#### FLANGER `flanger`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `rate` | Rate | 0.05 – 10 Hz | 0.3 |
| `depth` | Depth | 0 – 100 % | 60 |
| `manual` | Manual (delay) | 0.1 – 10 ms | 2 |
| `feedback` | Feedback | −95 – 95 % | 50 |
| `phase` | Stereo phase | 0 – 180 deg | 90 |
| `mix` | Mix | 0 – 100 % | 50 |
| `shape` | LFO shape | 0 = sine · 1 = triangle | 1 |

#### PHASER `phaser`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `rate` | Rate | 0.05 – 10 Hz | 0.5 |
| `depth` | Depth | 0 – 100 % | 60 |
| `freq` | Center | 100 – 5000 Hz | 700 |
| `feedback` | Feedback | −95 – 95 % | 30 |
| `stages` | Stages | 0 = 2 · 1 = 4 · 2 = 6 · 3 = 8 · 4 = 12 | 1 |
| `phase` | Stereo phase | 0 – 180 deg | 90 |
| `mix` | Mix | 0 – 100 % | 50 |

#### TREMOLO / PAN `tremolo`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `rate` | Rate | 0.1 – 20 Hz | 4 |
| `depth` | Depth | 0 – 100 % | 50 |
| `shape` | LFO shape | 0 = sine · 1 = triangle · 2 = square | 0 |
| `pan` | Auto-pan | 0 · 1 | 0 |
| `phase` | Stereo phase | 0 – 180 deg | 0 |

#### PITCH SHIFTER `pitch`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `semitones` | Pitch | −12 – 12 st | 0 |
| `cents` | Fine | −100 – 100 cent | 0 |
| `window` | Window | 10 – 100 ms | 40 |
| `mix` | Mix | 0 – 100 % | 100 |

#### FEEDBACK SUPP `fbs`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `sens` | Sensitivity | 6 – 30 dB | 15 |
| `persist` | Persist | 30 – 2000 ms | 200 |
| `thr` | Threshold | −90 – −10 dBFS | −50 |
| `depth` | Notch depth | −24 – −3 dB | −9 |
| `q` | Notch Q | 5 – 80 | 30 |
| `max` | Max notches | 1 – 8 | 8 |
| `clear` | Clear notches | 0 · 1 | 0 |
| `attack` | Deepen rate | 0.5 – 60 dB/s | 6 |
| `release` | Release rate | 0 – 20 dB/s | 1 |
| `fixed` | Fixed notches | 0 – 8 | 0 |

#### ECHO CANCEL `aec`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `tail` | Echo tail | 50 – 400 ms | 200 |
| `suppress` | Residual suppression | −60 – 0 dB | −40 |
| `suppress_dt` | Suppression (double talk) | −60 – 0 dB | −15 |
| `denoise` | Noise reduction | 0 · 1 | 0 |
| `noise` | Noise suppression | −40 – 0 dB | −15 |

#### VOICESEP `voicesep`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `mix` | Vocal only | 0 – 1 | 1 |
| `floor` | Max cut | −80 – 0 dB | −30 |
| `release` | Release | 0 – 500 ms | 0 |
| `strength` | Strength | 1 – 4 | 1.5 |
| `makeup` | Auto makeup | 0 · 1 | 1 |
| `latency` | Latency | 0 = 10 ms · 1 = 20 ms | 0 |

#### STEREO IMAGER `imager`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `low_freq` | Low crossover | 40 – 1000 Hz | 200 |
| `high_freq` | High crossover | 1000 – 12000 Hz | 4000 |
| `low_width` | Low width | 0 – 200 % | 100 |
| `mid_width` | Mid width | 0 – 200 % | 100 |
| `high_width` | High width | 0 – 200 % | 100 |
| `output` | Output | −12 – 12 dB | 0 |

#### LOUDNESS `meter`

조절할 값이 없다.

#### GAIN `gain`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `gain` | Gain | −60 – 24 dB | 0 |
| `invert` | Invert | 0 · 1 | 0 |

#### SURR COMP `scomp`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `thr` | Threshold | −60 – 0 dB | −20 |
| `ratio` | Ratio | 1 – 20 | 4 |
| `knee` | Knee | 0 – 24 dB | 6 |
| `attack` | Attack | 0.05 – 500 ms | 5 |
| `release` | Release | 1 – 5000 ms | 50 |
| `makeup` | Makeup | 0 – 24 dB | 0 |
| `detector` | Detector | 0 = peak · 1 = rms | 0 |
| `sc_hpf` | Sidechain HPF | 0 – 1000 Hz | 0 |
| `hold` | Hold | 0 – 500 ms | 0 |
| `smooth` | Smoothing | 0 = 1pole · 1 = 2pole | 0 |
| `lfe_det` | LFE in detector | 0 · 1 | 0 |

#### SURR LOUDNESS `smeter`

조절할 값이 없다.

#### ANALYZER `analyzer`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `ref` | Reference input | 0 – 96 | 0 |
| `delay` | Reference delay | 0 – 700 ms | 0 |
| `avg` | Average | 0 = fast · 1 = med · 2 = slow | 1 |

#### SIGNAL GENERATOR `siggen`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `on` | On | 0 · 1 | 0 |
| `type` | Signal | 0 = pink · 1 = white · 2 = sine | 0 |
| `level` | Level RMS | −80 – 0 dBFS | −20 |
| `freq` | Sine freq | 20 – 20000 Hz | 1000 |
| `mode` | Mode | 0 = replace · 1 = add | 0 |

#### dB METER `splmeter`

| id | 이름 | 값 | 기본 |
|---|---|---|---|
| `weight` | Weighting | 0 = A · 1 = Z | 0 |
| `time` | Time | 0 = fast · 1 = slow | 1 |
| `cal` | Calibration | −40 – 200 dB | 0 |
| `cal_ref` | CAL reference | 40 – 140 dB SPL | 94 |
| `reset` | Reset LEQ/MAX | 0 – 1e+06 | 0 |

## 자주 막히는 곳

- **연결이 안 된다**: **SAVE** 를 눌렀는지, 그 줄이 켜져 있는지, 믹서의 **CONTROL (WEB)** 주소로 붙었는지 본다.
- **읽히는데 바뀌지 않는다**: 로그인이 켜져 있다. [권한](#권한) 을 본다.
- **OSC 가 15초 뒤 멈춘다**: 구독을 다시 보내지 않은 것이다. 10초마다 보낸다.
- **이름에 공백이 있으면 안 된다**: TCP 텍스트에서는 큰따옴표로 묶는다.
- **이름 주소로 안 붙는다**: 제어기에는 `.local` 대신 IP 주소를 넣는다.

[← Plugin Studio](15-plugin-studio.md) · [차례](README.md) · [다음: 장비 없이 믹싱해 보기 →](17-virtual-rehearsal.md)
