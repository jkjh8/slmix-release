# 9. 패치 · AES67 · PTP · 네트워크

[← 녹음과 재생](08-recording.md) · [차례](README.md) · [다음: 외부 제어 →](10-control.md)

## 패치

**PATCH** 페이지에서 물리 단자와 채널을 잇는다. 단자는 AES67 스트림, 오디오 장치, 재생 (PLAY), 버스 리턴 등이다.

### INPUT PATCH

![INPUT PATCH](../img/patch-in.webp)

채널마다 **SOURCE** 를 눌러 단자를 고른다. 단자 하나를 여러 채널이 받아도 된다. 막대는 패치 전 단자의 레벨이라 선이 제대로 들어오는지 볼 때 쓴다.

### OUTPUT PATCH

![OUTPUT PATCH](../img/patch-out.webp)

MAIN · 버스 · 매트릭스 · 모니터 · 다이렉트 출력마다 **+ OUTPUT** 으로 단자를 고르고 **×** 로 뺀다. 한 신호를 여러 단자로 낼 수 있다. 이미 쓰는 단자를 고르면 이쪽으로 옮겨 온다.

### SEND MATRIX · LABELS

- **SEND MATRIX** : 입력과 버스의 표. 칸을 누르거나 끌어 센드를 한 번에 켜고 끈다. 새로 켠 센드는 0 dB, POST 다.
- **LABELS** : 채널 · 버스 · 단자의 이름과 색을 한꺼번에 고친다.

![SEND MATRIX](../img/send-matrix.webp)

## AES67

**SETUP → AUDIO I/O** 에서 다룬다.

![AUDIO I/O 탭](../img/setup-io.webp)

### 받기

1. **STREAMS ON THE NETWORK (SAP)** 의 **REFRESH** 를 누른다. 네트워크에 공지된 스트림이 나온다.
2. 받을 스트림의 **RECEIVE** 를 누른다.
3. 빈 AES67 입력 번호가 자동으로 채워진다. 확인하고 **OK**.
4. **RECEIVE (SINKS)** 줄의 RX 가 **RECEIVING** 이면 된다.
5. **PATCH → INPUT PATCH** 에서 채널에 잇는다.

- **DELAY** 는 네트워크 흔들림을 받아 주는 여유다. 기본 2 ms. 소리가 튀면 늘린다.
- **SAMPLE RATE 96k ≠ 48k** 가 나오면 레이트가 달라서 받지 않는 것이다. 양쪽을 같게 맞춘다.
- Dante 장비는 AES67 로 바꿔야 보인다. [Dante 장비와 연결하기](#dante-장비와-연결하기) 를 본다.

### 보내기

1. **TRANSMIT (SOURCES)** 의 **NEW** 줄에서 이름, 시작 번호, 채널 수 (2 또는 8) 를 정한다.
2. **ADD SOURCE** 를 누른다. 주소를 비우면 자동으로 정한다.
3. **PATCH → OUTPUT PATCH** 에서 보낼 신호를 그 AES67 출력에 잇는다.

**BULK** 는 여러 스트림을 한 번에 만든다. **SAP ANNOUNCE** 가 켜져 있으면 다른 장비의 목록에 이 믹서의 스트림이 보인다.

### Dante 장비와 연결하기

Dante 장비는 자기 방식으로만 통신하므로 Audinate 의 **Dante Controller** 에서 AES67 모드를 켜야 slmix 와 소리를 주고받는다. AES67 모드를 켜도 Dante 장비끼리는 그대로 Dante 로 통신한다.

**먼저 확인할 것**

| 항목 | 조건 |
|---|---|
| 장비 | AES67 을 지원하는 Dante 장비. 장치 보기 창에 **RTP 구성** (RTP Config) 탭이 있어야 한다. 옛 펌웨어는 **AES67 Config** 탭이다 |
| 샘플레이트 | 양쪽 모두 48 kHz. 96 kHz AES67 은 일부 새 Dante 장비만 된다 |
| 네트워크 | Dante **Primary** 포트와 slmix 의 **AES67 PRIMARY** 포트를 같은 기가비트 네트워크에. Dante 는 AES67 을 Primary 로만 보낸다 |
| 주소 | Dante 의 멀티캐스트 앞자리를 기본값 **69** 로. slmix 도 239.69.x.x 를 쓴다 |

#### 1. Dante Controller 열기

그림은 한국어판 Dante Controller 4.18 이다. 영어판이면 괄호 안의 이름을 찾는다. 버전에 따라 이름과 자리가 조금 다르다.

PC 를 Dante 네트워크에 꽂고 Dante Controller 를 연다. 처음 열면 네트워크를 고르는 창이 나온다.

<img src="../img/dante-interface.webp" width="480" alt="네트워크 고르기 창">

1. **1차 인터페이스** (Primary Interface) 에서 Dante 와 slmix 가 있는 네트워크의 랜 포트를 고른다. 아래 IP 가 그 네트워크의 주소인지 본다.
2. **Ok** 를 누른다.

창이 나오지 않는데 장비도 보이지 않으면, 도구 줄 왼쪽에서 다섯째 단추 **Dante 인터페이스 선택하기** 로 같은 창을 연다.

#### 2. Dante 장비를 AES67 로 바꾸기

소리를 주고받을 장비마다 한다. slmix 와 상관없는 Dante 장비는 그대로 두어도 된다.

![장치 메뉴의 장치 보기](../img/dante-device-menu.webp)

1. **장치** (Device) 메뉴를 누른다.
2. **장치 보기** (Device View, Ctrl+D) 를 누른다. 새 창이 열린다.

![RTP 구성 탭](../img/dante-rtp-config.webp)

1. 위쪽 가운데 목록에서 바꿀 장비를 고른다.
2. **RTP 구성** (RTP Config) 탭을 누른다. 옛 펌웨어는 **AES67 Config** 탭이다.
3. **신규** (New) 에서 **AES67** 을 고른다. AES67 Config 탭이면 **Enabled** 를 고른다. 확인 창이 나오면 **예** 를 누른다.
4. **재부팅** (Reboot) 을 누른다. 다시 시작해야 켜진다.

장비가 다시 나타나면 같은 탭을 본다.

![AES67 이 켜진 RTP 구성 탭](../img/dante-aes67-rtp-config.webp)

1. **현재** (Current) 가 **AES67** 이면 켜진 것이다.
2. **RTP 멀티캐스트 주소 프리픽스** (RTP Multicast Address Prefix) 의 **현재 프리픽스** 가 **239.69** 인지 본다. 다르면 아래 칸에 **69** 를 넣고 **설정** (Set) 을 누른다.

> **주의** 다시 시작하는 동안 그 장비의 소리가 끊긴다. 공연 중에는 하지 않는다. 바로 옆의 **구성 초기화** (Clear Config) 는 장비 설정을 지우는 단추이니 누르지 않는다.

#### 3. 시계 맞추기

AES67 로 바꾼 Dante 장비는 PTPv2 시계도 쓴다. 기준 시계를 하나만 고른다.

| 기준 시계 | slmix (**SETUP → AUDIO I/O → SETTINGS…**) | Dante Controller |
|---|---|---|
| **Dante** (Dante 장비가 많을 때 권장) | **SLAVE ONLY** | AES67 로 바꾼 장비 하나에만 **선호 리더** (Preferred Leader) 를 켠다 |
| **slmix** | **MAKE GRANDMASTER** | 모든 장비의 **선호 리더** 를 끈다 |

AES67 을 켠 장비에는 장치 보기 창에 **클럭킹 구성** (Clocking Config) 탭이 생긴다. **현재** 가 그림처럼 **PTPv2 (AES67 자동)** 이면 된다. 나머지는 그대로 둔다.

![클럭킹 구성 탭](../img/dante-aes67-clocking-config.webp)

이제 네트워크 보기 창의 **클록 상태** (Clock Status) 탭을 본다. 그림은 slmix 가 기준 시계이고 첫 장비만 AES67 을 켠 모습이다.

![AES67 을 켠 뒤의 클록 상태 탭](../img/dante-aes67-clock-status.webp)

1. **기본 v2 멀티캐스트** (Primary v2 Multicast) : AES67 을 켠 장비의 PTPv2 상태. slmix 가 기준이면 **팔로워** (Follower), 그 장비가 기준이면 **리더** (Leader) 다. **비활성화** (Disabled) 는 AES67 을 켜지 않은 장비다.
2. **동기화** (Sync) : 초록이면 시계가 맞은 것이다.

slmix 가 기준 시계여도 **기본 v1 멀티캐스트** 에는 Dante 장비 하나가 **리더** 로 나온다. Dante 끼리 쓰는 시계라 정상이다. 창 위쪽의 **기본 리더 클록** 이 **알 수 없는 장치** 로 나올 수도 있다.

**선호 리더** 는 같은 탭의 오른쪽 열이다. 아래 그림은 AES67 을 켜기 전 모습이다.

![선호 리더 열](../img/dante-clock-status.webp)

1. **기본 v2 멀티캐스트** : 켜기 전에는 모두 **비활성화** 다.
2. **선호 리더** : 체크 칸이 있는 장비만 고를 수 있다. 모두 **해당 없음** (N/A) 이면 slmix 를 기준 시계로 쓴다.

slmix 쪽은 **PTP** 상태가 초록이면 맞은 것이다.

#### 4. Dante 에서 slmix 로 받기

먼저 Dante Controller 에서 AES67 플로우를 만든다.

![멀티캐스트 플로우 단추](../img/dante-flow-button.webp)

장치 보기 창에서 보낼 장비를 고르고, 도구 줄의 **새 Multicast 플로우 생성하기** (Create a new multicast flow) 를 누른다. **송신** (Transmit) 탭의 **추가** 를 눌러도 된다.

<img src="../img/dante-aes67-flow.webp" width="480" alt="멀티캐스트 플로우 생성 창">

1. **AES67** 을 고른다. 처음에는 **Dante** 가 골라져 있다. 그대로 만들면 slmix 가 받지 못한다.
2. **IP 주소** 와 **포트** 는 자동으로 채워진다. 그대로 둔다.
3. 보낼 채널을 체크한다. 플로우 하나에 8채널까지다. 더 많으면 플로우를 더 만든다.
4. **만들기** (Create) 를 누른다. 확인 창 없이 바로 만들어진다.

![송신 탭의 AES67 플로우](../img/dante-aes67-tx-flow.webp)

1. 만든 플로우는 **송신** 탭 오른쪽에 **RTP 멀티캐스트 플로우** 로 나온다. 채널을 바꾸려면 같은 자리의 **삭제** 로 지우고 새로 만든다.

이제 slmix 의 **SETUP → AUDIO I/O** 에서 받는다.

![slmix 에서 받기](../img/dante-slmix-rx.webp)

1. **STREAMS ON THE NETWORK (SAP)** 의 **REFRESH** 를 누른다. 스트림이 나올 때까지 수십 초 걸릴 수 있다.
2. 그 스트림의 **RECEIVE** 를 누른다. 들어올 입력 번호를 확인하고 **OK**.

**RECEIVE (SINKS)** 의 RX 가 **RECEIVING** 이 되면 **PATCH → INPUT PATCH** 에서 채널에 잇는다.

#### 5. slmix 에서 Dante 로 보내기

slmix 의 **SETUP → AUDIO I/O** 에서 스트림을 만든다.

![slmix 에서 보내기](../img/dante-slmix-tx.webp)

1. **SAP ANNOUNCE** 를 **ON** 으로 한다. 그래야 Dante Controller 에 보인다.
2. **NEW** 줄에서 이름, 시작 번호, 채널 수를 정한다. 주소 칸은 비워 자동 (239.69.x.x) 으로 둔다.
3. **ADD SOURCE** 를 누른다.

**PATCH → OUTPUT PATCH** 에서 보낼 신호를 그 AES67 출력에 잇는다. 그다음 Dante Controller 의 **라우팅** (Routing) 탭에서 잇는다.

![라우팅 탭](../img/dante-routing.webp)

1. 위쪽 **송신기** (Transmitters) 에서 slmix 스트림을 찾는다. Dante 가 아닌 AES67 스트림은 **파란 글자** 다. **+** 를 눌러 채널을 펼친다.
2. 왼쪽 **수신기** (Receivers) 에서 받을 장비의 **+** 를 눌러 채널을 펼친다. 받는 장비도 AES67 모드여야 한다.
3. 보낼 채널과 받을 채널이 만나는 칸을 누른다. 다시 누르면 끊긴다.

잠깐 모래시계가 나온 뒤 **초록 체크** 로 바뀌면 이어진 것이다. 아래는 slmix 의 8번 채널을 Dante 장비의 수신 01 에 이은 모습이다.

![이어진 모습](../img/dante-aes67-subscribed.webp)

slmix 가 받는 쪽은 Dante Controller 에서 잇지 못한다. 언제나 slmix 화면에서 한다.

#### 안 될 때

| 증상 | 볼 것 |
|---|---|
| **RTP 구성** 이나 **AES67 Config** 탭이 없다 | 그 장비나 펌웨어가 AES67 을 지원하지 않는다. Dante Domain Manager 에 등록된 장비는 그쪽에서 켠다 |
| 플로우 창에 **AES67** 이 없다 | [이런 창](../img/dante-multicast-flow.webp) 이면 그 장비는 아직 AES67 모드가 아니다. 2 단계의 **현재** 를 다시 본다 |
| slmix 목록에 Dante 스트림이 없다 | AES67 플로우로 만들었는지, 켠 뒤 다시 시작했는지, 같은 네트워크인지 |
| Dante Controller 에 slmix 가 안 보인다 | **SAP ANNOUNCE** 가 켜져 있는지, 스위치가 멀티캐스트를 막지 않는지 |
| 이어졌는데 소리가 없다 | 앞자리 (69) 가 양쪽 같은지, 48 kHz 인지, PTP 가 초록인지 |
| 소리가 가끔 튄다 | GM 이 둘인지. slmix 가 받는 쪽이면 **DELAY** 를 늘린다 |

Dante Controller 의 자세한 사용법은 [Audinate 설명서](https://dev.audinate.com/GA/dante-controller/userguide/webhelp/content/aes67_config.htm) 를 본다.

### 수신 상태 보기

소리가 튀면 스트림의 **STATS** 를 연다.

| 값 | 뜻 |
|---|---|
| **LOST** | 오지 않은 패킷 |
| **LATE** | 늦게 와서 버린 패킷. DELAY 를 늘린다 |
| **PARTIAL (CLICK)** | 일부가 빈 블록. 클릭으로 들린다 |
| **EMPTY (GAP)** | 통째로 빈 블록. 끊김으로 들린다 |
| **NETWORK LATENCY** | 실제로 걸린 시간. LATENCY 보다 작아야 한다 |

소리가 튀었는데 PARTIAL 과 EMPTY 가 늘지 않았다면 보내는 장비 쪽 문제다.

## PTP

AES67 장비는 모두 같은 시계 (PTP) 를 따라야 한다. 네트워크에 기준이 되는 장비 (그랜드마스터, GM) 가 **딱 하나** 있어야 한다.

**SETUP → AUDIO I/O** 맨 위 줄에 상태가 나온다. **SETTINGS…** 에서 역할을 바꾼다.

- **SLAVE ONLY** : 다른 장비가 GM 일 때. Dante 네트워크에 붙을 때 보통 이것을 쓴다.
- **MAKE GRANDMASTER** : 이 믹서가 GM 이 된다.

상태가 초록이면 시계가 잡힌 것이다. **MORE THAN ONE PTP GRANDMASTER** 경고가 나오면 GM 을 하나만 남기고 나머지는 슬레이브로 바꾼다. 그대로 두면 클릭이 난다.

> **주의** PTP 역할이나 포트를 바꾸면 네트워크의 모든 장비가 시계를 다시 잡는다. 몇 초에서 1분까지 소리가 끊길 수 있다. 공연 중에는 하지 않는다.

## 네트워크 포트

![NETWORK 탭](../img/setup-net.webp)

### 주소

**WIRED PORTS** 의 **DHCP ✎** 를 누르면 고정 주소로 바꿀 수 있다. 새 주소로 다시 접속해 60초 안에 **KEEP** 을 눌러야 확정된다. 누르지 않으면 옛 주소로 돌아가므로 주소를 잘못 넣어도 믹서를 잃지 않는다.

무선랜이 있으면 **CONNECT TO WI-FI…** 로 붙을 수 있다. 조작용으로만 쓰고 AES67 은 유선으로 한다.

### 역할 나누기

**ASSIGNMENT** 에서 고르고 **APPLY** 를 누른다.

| 항목 | 뜻 |
|---|---|
| **CONTROL (WEB)** | 웹 화면을 여는 포트 |
| **AES67 PRIMARY** | 소리가 오가는 포트 |
| **AES67 SECONDARY** | 예비 네트워크 (ST 2022-7). 같은 소리를 두 길로 보내 한쪽이 끊겨도 이어진다 |
| **+ ADD LOAD-SHARING PORT** | 채널이 많을 때 스트림을 여러 포트로 나눈다. 96 kHz 384 채널은 1 Gb 포트 하나로 모자란다 |
| **PTP PRIMARY · SECONDARY** | 시계를 받는 포트. 하드웨어 PTP 가 되는 포트만 나온다. 지원하는지 보는 법은 [1장](01-install.md#내-랜카드-확인하기), 되는 카드는 [지원 랜카드](01-install.md#지원-랜카드) 에 있다 |

> **주의** AES67 · PTP 포트를 바꾸면 엔진이 다시 시작한다. 몇 초 동안 소리가 나지 않는다.

### 믹서 이름

**NETWORK DEVICES** 에서 믹서의 이름을 정하면 `http://<이름>.local/` 로 열린다. 한 네트워크에 믹서가 여럿이면 이름을 다르게 한다. 처음 이름은 `mixingconsole` 이다.

Wi-Fi 에서는 공유기가 mDNS 를 넘겨 주지 않아 이 이름이 열리지 않을 수 있다. 그때는 IP 주소로 연다 ([1장](01-install.md#접속하기)).

### 스위치 설정

- 관리형 기가비트 스위치를 쓴다. 절전 이더넷 (EEE) 은 끈다.
- 멀티캐스트가 많으면 IGMP 스누핑과 쿼리어를 켠다.
- QoS 를 쓸 수 있으면 PTP 를 가장 높게, AES67 오디오를 그다음으로 둔다.

## 오디오 장치

**SETUP → AUDIO I/O** 맨 아래 **AUDIO DEVICES** 에서 USB 오디오 인터페이스를 더하고 뺀다.

1. 인터페이스를 믹서 PC 에 꽂는다. 몇 초 안에 **connected — not added yet** 로 목록에 나온다.
2. **ADD** 를 누르고 확인한다. 인터페이스의 입력·출력이 모두 단자로 생긴다.
3. 채널의 **SOURCE** 에서 인터페이스의 입력을 고르고, 메인이나 버스의 **OUTPUT** 에서 인터페이스의 출력을 고른다.

> **주의** ADD 와 REMOVE 는 엔진을 다시 시작한다. 모든 출력이 몇 초 동안 소리가 나지 않는다. 녹음 중에는 할 수 없다.

더한 인터페이스는 뽑았다 꽂거나 전원을 껐다 켜도 저절로 다시 붙는다. 없는 동안 그 입력은 무음이다. 믹서의 샘플레이트를 지원하지 않는 인터페이스는 소리가 나지 않는다. 같은 모델을 두 대 쓰면 꽂는 차례에 따라 서로 바뀔 수 있다.

### 버퍼와 지연

USB 인터페이스는 자기 클럭으로 돌기 때문에 믹서가 샘플레이트를 계속 맞추고 (SRC), 그 사이에 버퍼를 둔다. 인터페이스마다 양을 고른다.

| 항목 | 뜻 | 처음 값 |
|---|---|---|
| **BUFFER** | 인터페이스와 한 번에 주고받는 양 | 96 샘플 (48 kHz 에서 2 ms) |
| **MARGIN** | 늦게 오는 데이터를 기다려 주는 여유. AUTO = BUFFER 두 배 + 64 샘플 | AUTO |
| **LATENCY** | 지금 입력·출력 지연 (추정). 아래에 끊긴 횟수가 나온다 | |

- 지연을 줄이려면 BUFFER 를 한 단계씩 낮춘다. 딱딱거리거나 **dropouts** 가 늘면 한 단계 올린다.
- 바꾸면 그 인터페이스만 잠깐 끊긴다. 다른 입출력은 그대로다.

[← 녹음과 재생](08-recording.md) · [차례](README.md) · [다음: 외부 제어 →](10-control.md)
