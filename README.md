# slmix

[English](#english) · [한국어](#한국어)

## English

slmix is an AoIP (AES67) mixer that turns a single PC into a digital mixing console, operated entirely from a web browser. This repository holds the **installer files and the user manual** only. The slmix source code is not published.

![Console screen](manual/img/console.webp)

- 192 input channels, 96 mix buses, 32 matrices, 384/384 AES67 channels in and out (usable numbers depend on the PC)
- 40 plugins, multitrack recording and playback, scenes and shows
- AI assistant, and external control by Stream Deck, MIDI, OSC and TCP/IP

See the **[brochure (PDF)](brochure/slmix-brochure-en.pdf)** for a tour of the screens and features.

### Download

Get the files from [**Releases**](https://github.com/jkjh8/slmix-release/releases).

| File | Use it for |
|---|---|
| `slmix-<version>-usb.img.xz` | First installation: the installer image to write to a USB stick |
| `slmix-<version>-debian-sources.tar` · `-licenses.tar.gz` | Open-source source code and license texts. Not needed to install |
| `SHA256SUMS` | Checking your downloads |

Update files (`.slup`) for mixers that are already installed will be added with later versions.

### Install

> **Caution** Everything on the disk you choose is erased.

1. Write `slmix-<version>-usb.img.xz` to a USB stick with [balenaEtcher](https://etcher.balena.io) or [Rufus](https://rufus.ie). You do not need to unpack it.
2. Boot the mixer PC from that stick (UEFI), accept the license, and choose the disk as the screen tells you.
3. When it finishes, remove the stick, restart, and open `http://mixingconsole.local/` in a browser on the same network.

PC and network card requirements and the full steps are in [chapter 1 of the manual](manual/en/01-install.md).

### Manual

- [English](manual/en/README.md)
- [한국어](manual/ko/README.md)

### License

**slmix is free to use.** See [LICENSE.md](LICENSE.md) for the full terms. The following need separate written permission:

- selling slmix, or equipment with slmix installed
- modifying or redistributing slmix
- reverse engineering slmix, or copying its code

The trained models of the VOICESEP plugin are for non-commercial use only. Do not use them on paid work.

To ask for permission, open an [issue](https://github.com/jkjh8/slmix-release/issues). Issues are public, so do not post contact details or contract terms.

The Linux system and open-source software in the installer image keep their own licenses, and the restriction above does not apply to them. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the list and where to get the source.

Dante and Dante Controller are trademarks of Audinate, and Stream Deck is a trademark of Elgato. Other product names are trademarks of their owners. slmix is not affiliated with these companies.

## 한국어

PC 한 대를 디지털 믹싱 콘솔로 쓰는 AoIP (AES67) 믹서입니다. 조작은 모두 웹 브라우저로 합니다. 이 저장소에는 **설치 파일과 사용자 매뉴얼**만 있습니다. slmix 의 소스 코드는 공개하지 않습니다.

![콘솔 화면](manual/img/console.webp)

- 입력 192 채널, 믹스 버스 96, 매트릭스 32, AES67 송수신 384/384 (실제 수는 PC 성능에 따라 다름)
- 플러그인 40종, 멀티트랙 녹음과 재생, 장면과 쇼
- AI 도우미, Stream Deck · MIDI · OSC · TCP/IP 외부 제어

화면과 기능은 **[소개 자료 (PDF)](brochure/slmix-brochure-ko.pdf)** 에서 한눈에 볼 수 있습니다.

### 내려받기

[**Releases**](https://github.com/jkjh8/slmix-release/releases) 에서 받습니다.

| 파일 | 언제 |
|---|---|
| `slmix-<버전>-usb.img.xz` | 처음 설치할 때. USB 메모리에 쓰는 설치 이미지 |
| `slmix-<버전>-debian-sources.tar` · `-licenses.tar.gz` | 오픈소스 소스 코드와 라이선스 원문. 설치에는 필요 없음 |
| `SHA256SUMS` | 받은 파일 확인용 |

이미 설치한 믹서를 새 버전으로 올리는 업데이트 파일 (`.slup`) 은 다음 버전부터 함께 올립니다.

### 설치

> **주의** 고른 디스크의 내용은 모두 지워집니다.

1. `slmix-<버전>-usb.img.xz` 를 [balenaEtcher](https://etcher.balena.io) 나 [Rufus](https://rufus.ie) 로 USB 메모리에 씁니다. 압축을 풀 필요가 없습니다.
2. 믹서로 쓸 PC 를 그 USB 로 부팅하고 (UEFI), 사용 허가에 동의한 뒤 화면의 안내대로 디스크를 고릅니다.
3. 설치가 끝나면 USB 를 빼고 다시 시작한 뒤, 같은 네트워크의 브라우저에서 `http://mixingconsole.local/` 을 엽니다.

필요한 PC 와 랜카드, 자세한 순서는 [매뉴얼 1장](manual/ko/01-install.md) 에 있습니다.

### 매뉴얼

- [한국어](manual/ko/README.md)
- [English](manual/en/README.md)

### 라이선스

**slmix 는 무료로 쓸 수 있습니다.** 전문은 [LICENSE.md](LICENSE.md) 에 있습니다. 다음은 별도의 서면 허가가 필요합니다.

- slmix 의 판매, slmix 를 설치한 장비의 판매
- slmix 를 고치거나 재배포하는 것
- slmix 의 역분석과 코드 복제

VOICESEP 플러그인의 학습 모델은 비상업용입니다. 대가를 받는 일에는 쓰지 마세요.

허가 문의는 [Issues](https://github.com/jkjh8/slmix-release/issues) 에 남겨 주세요. 누구나 볼 수 있는 곳이니 연락처나 계약 내용은 적지 마세요.

설치 이미지에 든 리눅스와 오픈소스는 각자의 라이선스를 따르며, 위 제한은 적용되지 않습니다. 목록과 소스 받는 곳은 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) 에 있습니다.

Dante 와 Dante Controller 는 Audinate, Stream Deck 은 Elgato 의 상표입니다. 그 밖의 제품 이름도 각 회사의 상표이며, slmix 는 이 회사들과 관계가 없습니다.
