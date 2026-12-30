# 10. 외부 제어

[← 패치 · AES67 · PTP · 네트워크](09-network.md) · [차례](README.md) · [다음: AI 도우미 →](11-ai.md)

**SETUP → CONTROL** 에서 페이더 서피스, MIDI 컨트롤러, OSC, TCP/IP 제어를 붙이고 Stream Deck 플러그인을 받는다. OSC 와 TCP/IP 는 처음에는 열려 있지 않다.

![CONTROL 탭](../img/setup-ctl.webp)

더할 방식을 누르고 값을 채운 뒤 **SAVE** 를 누른다.

> **주의** 로그인이 꺼져 있으면 네트워크의 어떤 주소든 OSC 와 TCP 로 믹서를 바꿀 수 있다. 로그인을 켜면 **NO-LOGIN ADDRESSES** 에 적은 주소만 로그인 없이 쓸 수 있다.

## 페이더 서피스 (MCU)

Mackie Control 방식의 USB 서피스를 믹서 PC 에 꽂고 **+ MCU SURFACE** 를 누른다. 모델 목록에는 Mackie MCU · XT, Behringer X-Touch · Extender · One, iCON, PreSonus FaderPort 8, SSL UF8 이 있다.

- 페이더 · 뮤트 · 솔로 · 선택 · 노브 · 미터 · 이름 표시가 이어진다.
- 확장기는 본체와 같은 **CHAIN** 번호를 넣으면 한 줄로 붙는다.
- **SCENE KEYS** 를 켜면 ◀◀ ▶▶ 로 장면을 옮긴다.

## MIDI 컨트롤러

1. **+ MIDI CONTROLLER** 로 장치를 넣고 **SAVE**.
2. **MIDI MAP** 에 다룰 대상을 쓴다. 예: `in/3/fader`
3. **LEARN** 을 누르고 20초 안에 컨트롤러를 움직인다.
4. **SAVE MAP**.

누르고 돌리는 방식은 **AUTO** 로 두면 대상에 맞게 정해진다. 끝없이 도는 노브는 relative 방식을 고른다.

## Stream Deck

Elgato Stream Deck 의 버튼과 다이얼에 믹서 기능을 붙인다. Stream Deck 은 믹서가 아니라 **조작하는 PC 나 맥** 에 꽂고, 플러그인이 네트워크로 믹서에 붙는다. 버튼에는 채널 이름과 지금 값이 나오고, 켜지면 색이 찬다. 웹에서 바꿔도 버튼이 따라온다.

![Stream Deck + 에 붙인 예](../img/deck-plus.webp)

그림은 버튼 8개와 다이얼 4개가 있는 Stream Deck + 의 예다. 다이얼이 없는 모델은 버튼만 쓴다.

### 설치

Windows 10 이상 또는 macOS 12 이상, Stream Deck 앱 7.1 이상이 필요하다.

1. Stream Deck 을 꽂은 컴퓨터에서 믹서 웹을 열고 **SETUP → CONTROL** 로 간다.
2. **⬇ STREAM DECK PLUGIN** 을 눌러 파일을 받는다. 옆의 **Mixer address** 가 나중에 넣을 주소다.
3. 받은 파일을 두 번 누르면 Stream Deck 앱이 설치한다. 앱의 액션 목록에 **slmix** 가 생긴다.

### 믹서 주소 넣기

처음 한 번만 한다. 모든 slmix 버튼이 같은 믹서를 쓴다.

![버튼 설정 화면. 왼쪽부터 처음 주소를 넣을 때, 센드 버튼, 다이얼](../img/deck-settings.webp)

1. slmix 액션 하나를 버튼에 끌어다 놓는다. 앱 아래쪽에 설정이 나온다.
2. **Mixer** 를 펴고 **Address** 에 웹을 여는 그 주소를 넣는다. 웹 주소에 포트를 붙여 쓰면 포트도 함께 넣는다.
3. 믹서에 로그인을 켜 두었으면 **User name** 과 **Password** 도 넣는다. **CONTROL** 권한이 있는 계정이어야 한다. 녹음 · 재생 버튼에는 **RECORD · PLAY** 권한도 있어야 한다.
4. **Connect** 를 누른다. **connected** 가 나오면 됐다.

### 버튼 맵핑

액션을 버튼에 끌어다 놓고 **Function** 에서 기능을, 그 아래에서 채널을 고른다. 바꾸면 바로 저장된다.

| 액션 | 고를 수 있는 기능 |
|---|---|
| **Mute** | 입력 · 버스 · 매트릭스 · MAIN · VCA 뮤트, 뮤트 그룹, 센드 켜기/끄기 |
| **Talk / Solo / Monitor** | 토크백 (누르는 동안 또는 켜기/끄기), 입력 · 버스 솔로, 솔로 모두 끄기, 모니터 DIM · MONO |
| **Scene** | 고른 장면 부르기, GO (다음 · 이전), 장면 UNDO |
| **Set Level** | 입력 · 버스 · MAIN 페이더를 정한 dB 로 |
| **Record / Play** | 녹음 시작/정지, BGM 1 · 2 와 멀티트랙 재생/일시정지 |
| **Custom Control** | [대상 이름](#대상-이름) 을 직접 넣는다. 켜기/끄기, 누르는 동안 켜기, 값 넣기, 올리기, 내리기 |

- **Label** 은 버튼에 보일 글자, **Lit colour** 는 켜졌을 때 색이다. 비워 두면 알아서 정해진다.
- 녹음 버튼은 잘못 누르지 않게 **1초 길게** 눌러야 시작하고 멈춘다.
- 플러그인 노브처럼 목록에 없는 것은 **Custom Control** 로 붙인다. 쓸 수 있는 이름은 [16장](16-control-api.md) 에 모두 있다.

### 다이얼 맵핑

다이얼이 있는 모델에서는 **Fader Dial** 을 다이얼 자리에 끌어다 놓는다.

| 기능 | 돌리면 | 누르면 |
|---|---|---|
| 입력 · 버스 · 매트릭스 · VCA · MAIN 페이더 | 레벨 | 뮤트 |
| 센드 | 센드 레벨 | 센드 켜기/끄기 |
| 모니터 | 모니터 레벨 | DIM |
| 팬 · 트림 | 값 | 기본값으로 |
| 대상 이름 직접 넣기 | 값 | 대상에 따라 위와 같다 |

### 버튼에 나오는 말

| 버튼 | 뜻과 할 일 |
|---|---|
| **SET MIXER** | 믹서 주소를 넣지 않았다. 버튼 설정의 **Mixer** 에 넣는다 |
| **OFFLINE** | 믹서가 답하지 않는다. 전원 · 네트워크 · 주소를 본다. 돌아오면 저절로 다시 붙는다 |
| **HOLD…** | 녹음 버튼을 계속 누르고 있으라는 뜻 |
| **✕** 와 짧은 글 | 믹서가 거절한 이유. 권한이 없거나 대상 이름이 틀렸을 때 나온다 |
| 설정의 *This mixer is too old* | 믹서가 이 기능이 없는 버전이다. 믹서를 업데이트한다 |

> **주의** 토크백을 누르는 동안 켜기로 쓸 때, 앱이 꺼지거나 쪽이 바뀌면 토크백도 꺼진다. 다만 누른 채로 LAN 선이 빠지면 믹서가 끊긴 것을 알 때까지 최대 2분쯤 켜져 있을 수 있다. 그때는 웹에서 끈다.

## 대상 이름

MIDI · OSC · TCP 가 같은 이름을 쓴다. `N` 은 채널 번호다.

| 대상 | 값 |
|---|---|
| `in/N/fader` `bus/N/fader` `mtx/N/fader` `vca/N/fader` `main/fader` | 0–1 (1 = +10 dB) |
| `…/gain` | dB (−120 = 꺼짐) |
| `…/mute` `…/solo` | 0 · 1 |
| `in/N/pan` | −1 – 1 |
| `in/N/trim` | dB, ±20 |
| `in/N/send/B/level` · `/on` · `/pre` | 버스 B 로 보내는 레벨 (dB) · 켜기 · PRE |
| `in/N/ins/S/bypass` | 인서트 S 번 바이패스 |
| `mg/N` | 뮤트 그룹 0 · 1 |
| `monitor/level` · `/dim` · `/mono` | dB · 0/1 · 0/1 |
| `talk/on` | 0 · 1 |
| `scene/recall` | 장면 번호, 이름 또는 CODE |
| `scene/next` `scene/prev` | 장면 넘기기 |

자주 쓰는 것만 적었다. 모든 대상 · 명령 · 답 · 플러그인 파라미터는 [16장 외부 제어 API](16-control-api.md) 에 있다.

## OSC

UDP, 기본 포트 9000. 주소는 `/slmix/` 뒤에 대상 이름을 붙인다.

| 메시지 | 뜻 |
|---|---|
| `/slmix/in/1/fader 0.75` | 값 쓰기 |
| `/slmix/in/1/fader` | 값 읽기. 같은 주소로 답이 온다 |
| `/slmix/scene/recall "OPENING"` | 장면 부르기 |
| `/slmix/subscribe` | 바뀔 때마다 받기. 15초 안에 다시 보내야 이어진다 |
| `/slmix/meters/subscribe in 100` | 입력 미터를 100 ms 마다 받기 |
| `/slmix/login 이름:비밀번호` | 로그인 |

## TCP/IP 텍스트

Crestron · AMX · Q-SYS · Companion 같은 제어기에 쓴다. 기본 포트 4520. 한 줄이 명령 하나다.

```text
set in/1/mute on
get bus/2/gain
inc main/gain 1
toggle mg/1
scene recall OPENING
sub in/1-8/mute
meter sub in/1-8 200
```

답은 `OK …` 또는 `ERR 이유` 다. 로그인이 켜져 있으면 먼저 `login 이름:비밀번호` 를 보낸다. 그 계정에 **CONTROL** 권한이 있어야 한다.

[← 패치 · AES67 · PTP · 네트워크](09-network.md) · [차례](README.md) · [다음: AI 도우미 →](11-ai.md)
