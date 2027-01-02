# slmix 사용자 매뉴얼

[English](../en/README.md)

slmix 는 PC 한 대를 디지털 믹싱 콘솔로 쓰는 AoIP (Audio over IP) 믹서다. 소리는 AES67 네트워크와 오디오 인터페이스로 드나들고, 조작은 모두 웹 브라우저로 한다. PC·태블릿·휴대폰 여러 대가 같은 믹서를 동시에 다룰 수 있다. **AI 도우미**를 지원해 말로 믹서를 다룰 수 있고, 플러그인 40종이 들어 있으며, 직접 만들어 넣을 수도 있다.

![콘솔 화면](../img/console.webp)

## 할 수 있는 것

- **AI 도우미** : "보컬을 재 보고 더 또렷하게 해 줘" 처럼 말로 시킨다. Claude · ChatGPT · Gemini 를 쓰고, 바꾸기 전에 확인을 받는다 ([11장](11-ai.md)).
- **플러그인 40종** : EQ · 다이내믹 · 리버브 · 딜레이 · 모듈레이션 · 하울링 억제 · 측정 ([14장](14-plugin-reference.md)).
- **Plugin Studio** : 윈도에서 내 플러그인을 만들어 믹서로 보낸다 ([15장](15-plugin-studio.md)).
- **서라운드와 오토믹서** : 메인을 7.1 까지 쓰고, 회의 마이크를 자동으로 섞는다 ([4장](04-buses-main.md)).
- **외부 제어** : 페이더 서피스 · MIDI · Stream Deck · OSC · TCP/IP 로 다룬다. 모든 명령의 목록이 있다 ([10장](10-control.md), [16장](16-control-api.md)).
- **녹음과 버추얼 리허설** : 멀티트랙으로 녹음하고, 그 녹음을 채널로 되돌려 믹스를 다듬는다 ([8장](08-recording.md)). 장비 없이 파일만으로도 믹싱해 볼 수 있다 ([17장](17-virtual-rehearsal.md)).

![AI 도우미](../img/assist-ko.webp)

*AI 도우미와의 예시 대화*

## 규격

| 항목 | 최대 |
|---|---|
| 입력 채널 | 192 (모두 스테레오 가능) + BGM 2 |
| 믹스 버스 (AUX · GROUP · EFX) | 96 (모두 스테레오 가능) |
| 매트릭스 | 32 |
| VCA · 뮤트 그룹 | 16 · 32 |
| 메인 | 2.0 · LCR · 5.1 · 7.1 |
| 인서트 | 채널마다 8 |
| AES67 송신 · 수신 | 384 · 384 채널 |
| 멀티트랙 녹음 · 재생 | 384 트랙 |
| 샘플레이트 | 48 kHz · 96 kHz |

실제로 쓸 수 있는 채널과 플러그인 수는 PC 성능에 따라 다르다. 머리줄의 **ENG %** 로 여유를 본다.

## 차례

1. [설치와 접속](01-install.md)
2. [화면 둘러보기](02-overview.md)
3. [입력 채널](03-channels.md)
4. [버스 · 매트릭스 · 메인](04-buses-main.md)
5. [이펙트와 플러그인](05-plugins.md)
6. [모니터 · 토크백 · 듣기](06-monitor.md)
7. [장면과 쇼](07-scenes.md)
8. [녹음과 재생](08-recording.md)
9. [패치 · AES67 · PTP · 네트워크](09-network.md)
10. [외부 제어](10-control.md)
11. [AI 도우미](11-ai.md)
12. [설정과 유지 관리](12-setup.md)
13. [단축키와 문제 해결](13-reference.md)
14. [플러그인 상세](14-plugin-reference.md)
15. [Plugin Studio](15-plugin-studio.md)
16. [외부 제어 API](16-control-api.md)
17. [장비 없이 믹싱해 보기 (버추얼 리허설)](17-virtual-rehearsal.md)

## 처음 소리 내기

마이크나 AES67 장비가 아직 없다면 [17장](17-virtual-rehearsal.md) 을 따라 파일로 먼저 해 본다.

1. 브라우저에서 믹서를 연다 ([1장](01-install.md)).
2. **SETUP → AUDIO I/O** 에서 네트워크 스트림을 받는다 ([9장](09-network.md)).
3. **PATCH → INPUT PATCH** 에서 채널마다 입력 단자를 고른다.
4. **PATCH → OUTPUT PATCH** 에서 MAIN 을 스피커로 가는 출력 단자에 잇는다.
5. **CONSOLE** 에서 채널의 **MAIN** 을 켜고, **TRIM** 으로 레벨을 맞춘 뒤 페이더를 올린다.
6. **SCENES** 에서 장면으로 저장한다 ([7장](07-scenes.md)).

## 표기

- **굵은 영문** 은 화면에 보이는 글자다.
- **SETUP → NETWORK** 는 SETUP 페이지의 NETWORK 탭이라는 뜻이다.
- 주의 표시가 있는 조작은 소리가 끊기거나 다른 장비에 영향을 준다. 공연 중에는 하지 않는다.
