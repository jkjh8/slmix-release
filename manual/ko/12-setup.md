# 12. 설정과 유지 관리

[← AI 도우미](11-ai.md) · [차례](README.md) · [다음: 단축키와 문제 해결 →](13-reference.md)

**SETUP** 의 탭: MIXER · AUDIO I/O ([9장](09-network.md)) · NETWORK ([9장](09-network.md#네트워크-포트)) · CONTROL ([10장](10-control.md)) · AI ([11장](11-ai.md)) · PLUGINS · ACCOUNTS · SYSTEM · DIAGNOSTICS.

## MIXER 탭

![MIXER 탭](../img/setup-mixer.webp)

| 항목 | 뜻 |
|---|---|
| **CHANNEL COUNTS** | 입력 · 버스 · 매트릭스 · VCA · 뮤트 그룹 수. 필요한 만큼만 켠다. 줄여도 설정은 남아서 다시 늘리면 돌아온다 |
| **SUM ATTENUATION** | [합산 감쇠](04-buses-main.md#합산-감쇠) |
| **SAMPLE RATE** | 48 · 96 kHz |
| **PROCESSING BLOCK** | 1 · 2 · 3 ms. 엔진이 바쁘면 늘린다. 그만큼 지연이 는다 |
| **MIX DELAY (PDC)** | 플러그인 지연 맞추기. 0 은 자동 |
| **MASTER · PAN** | 메인 형식, 체인 묶기, 팬 법칙 |
| **RESET MIXER** | 믹서를 처음 상태로. 패치와 이름은 남길 수 있다 |

> **주의** 샘플레이트와 처리 블록을 바꾸면 엔진이 다시 시작해 몇 초 동안 소리가 나지 않는다.

## PLUGINS 탭

![PLUGINS 탭](../img/setup-plug.webp)

- **USE** 를 끄면 인서트 고르기 목록에서 감춘다. 이미 넣은 것은 그대로 동작한다.
- 직접 만든 플러그인은 **UPLOAD PLUGIN** 으로 올린다. 만드는 방법은 이 탭에서 받는 **GUIDE** 와 **SDK**, 윈도용 **PLUGIN STUDIO** 에 있다 ([15장](15-plugin-studio.md)).

> **주의** 플러그인은 엔진 안에서 돈다. 믿을 수 있는 것만 올린다.

## ACCOUNTS 탭

![ACCOUNTS 탭](../img/setup-acct.webp)

관리자에게만 보인다.

### 로그인 켜기

1. **+ ADD** 로 관리자 (**ADMIN**) 계정을 먼저 만든다. 비밀번호는 4자 이상.
2. 필요하면 사용자 (**USER**) 계정을 만들고 바꿀 수 있는 영역과 채널 · 버스 범위를 정한다. 예: 모니터 엔지니어는 버스 `1-4` 만.
3. **LOGIN** 을 **ON** 으로 한다.

로그인하지 않은 화면은 보기만 된다 (**VIEW ONLY**).

> **주의** 관리자 비밀번호를 잃으면 웹에서는 되살릴 수 없다. 안전한 곳에 적어 둔다.

### 화면 잠금

**LOCK PIN** (숫자 4–12자리) 을 정하면 머리줄에 자물쇠가 생긴다. 누르면 그 화면만 잠긴다. 소리와 다른 화면은 그대로다. PIN 을 잊었으면 관리자 비밀번호로 푼다.

### 인터넷에서 접속할 때

믹서를 인터넷에 직접 열지 않는다. 꼭 필요하면 VPN 을 쓴다. 적어도 로그인을 켜고 `https` 로만 연다.

## SYSTEM 탭

![SYSTEM 탭](../img/setup-sys.webp)

- **POWER** : **REBOOT** · **POWER OFF**. 전원을 뽑기 전에 여기서 끈다.
- **TIME ZONE · AUTO TIME · NTP SERVERS** : 시계. 인터넷이 없으면 **SET FROM THIS DEVICE** 로 지금 쓰는 기기의 시각에 맞춘다.
- **THIS BROWSER** : 이 브라우저에만 적용되는 화면 배율, 뱅크 크기, 노브 팝업.

### 업데이트

> **주의** 업데이트하는 동안 소리가 끊긴다. 파일을 올리는 동안에도 이 믹서와 네트워크의 다른 AES67 장비에서 소리와 PTP 가 끊길 수 있다. 공연 중에는 하지 않는다. 먼저 쇼를 **EXPORT** 해 둔다.

1. **NEW VERSION → CHOOSE FILE…** 에서 받은 `.slup` 파일을 고른다.
2. 장비가 서명을 확인한다. 정식 파일이 아니면 거절된다. 장비 종류에 맞지 않는 파일도 거절된다 — 설치 USB 로 깐 장비는 이름이 `-os.slup` 으로 끝나는 파일만 받는다.
3. **UPDATE TO …** 를 누른다.
4. 재부팅할지 묻는 창이 나오면 **REBOOT NOW** 를 누른다. 소리가 1 분쯤 끊긴다. 나중에 하려면 **LATER** 를 누르고, 준비되면 **AFTER REBOOT** 줄의 **REBOOT NOW…** 를 누른다. 재부팅할 때까지는 지금 버전이 그대로 돈다. 창이 나오지 않는 장비는 스스로 바뀐다.
5. 화면이 다시 연결되면 **THIS VERSION** 을 확인한다.

새 버전이 제대로 뜨지 않으면 장비가 스스로 직전 버전으로 돌아간다. **ROLL BACK** 은 손으로 직전 버전으로 되돌린다. 되돌릴 버전이 보관되어 있을 때만 단추가 켜진다. 설치 USB 로 깐 장비는 바로 재부팅하고, 소리가 1 분쯤 끊긴다.

처음 상태로 되돌리는 방법은 설치한 방법에 따라 다르다.

- 설치 USB 로 깐 장비: **FACTORY RESET → RESET…** 이 믹서, 쇼, 장면, 계정, 네트워크 설정, 추가한 플러그인을 모두 지우고 재부팅한다. 녹음과 재생 음원, 지금 버전은 그대로 남는다. IP 주소가 자동 (DHCP) 으로 돌아가므로 접속 주소가 바뀔 수 있다. 되살릴 수 없으니 먼저 쇼를 **EXPORT** 해 둔다.
- 리눅스 설치 패키지로 깐 장비: **RESTORE FACTORY** 가 처음 설치한 버전으로 되돌린다.

## DIAGNOSTICS 탭

![DIAGNOSTICS 탭](../img/setup-diag.webp)

- **STATUS** : 엔진, CPU, AES67, PTP, 장치의 상태를 한곳에서 본다.
- **LOG** : 기록. 낱말로 찾고 **DOWNLOAD** 로 내려받는다. 문의할 때 이 파일을 함께 보낸다.

`LOAD` 가 80 % 를 넘거나 `MISSED` 가 계속 늘면 여유가 모자란 것이다. 플러그인을 줄이거나 **PROCESSING BLOCK** 을 늘린다.

## 백업

- 쇼 : **SCENES → SHOWS → EXPORT**
- 채널 라이브러리 : 채널 창의 책 아이콘 → 내보내기
- 녹음 : **RECORDER → SESSIONS · PLAYBACK → ZIP**

네트워크 · 계정 · AES67 설정은 쇼에 들어 있지 않다. 따로 적어 둔다.

[← AI 도우미](11-ai.md) · [차례](README.md) · [다음: 단축키와 문제 해결 →](13-reference.md)
