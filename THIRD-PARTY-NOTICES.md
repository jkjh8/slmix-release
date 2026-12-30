# Third-party notices · 오픈소스 고지

The terms for slmix itself are in [LICENSE.md](LICENSE.md). The components below are covered by their own licenses, not by those terms.

slmix 자체의 조건은 [LICENSE.md](LICENSE.md) 에 있습니다. 아래 구성 요소에는 그 조건이 아니라 각자의 라이선스가 적용됩니다.

## Linux system in the installer image · 설치 이미지의 리눅스

- The installer image and the `-os.slup` update contain the Linux kernel and packages from Debian 13 (trixie) under GPL, LGPL, MIT, BSD and other licenses. Copyright and license files for each package are in `/usr/share/doc/*/copyright` on the device and in `slmix-<version>-licenses.tar.gz` in the release.
- **Source code**: `slmix-<version>-debian-sources.tar` in the same release holds the Debian source packages for exactly the versions in the image (listed in its `SOURCES.tsv`). The source of the modified linuxptp is `slmix/licenses/src/linuxptp-slmix.tar.gz` inside `-licenses.tar.gz`.
- `firmware-realtek`, `intel-microcode` and `amd64-microcode` are firmware that the manufacturers release as binaries only. Their redistribution terms are in the same files.
- Node.js 22 (MIT and others) is included. Its license is `node/LICENSE` in `-licenses.tar.gz`.

---

- 설치 이미지와 `-os.slup` 업데이트에는 데비안 13 (trixie) 의 리눅스 커널과 패키지 (GPL · LGPL · MIT · BSD 등) 가 들어 있습니다. 패키지마다 저작권과 라이선스 문서는 장비의 `/usr/share/doc/*/copyright` 와 릴리스의 `slmix-<버전>-licenses.tar.gz` 에 있습니다.
- **소스 코드** : 같은 릴리스의 `slmix-<버전>-debian-sources.tar` 에 이미지에 든 판 그대로의 데비안 소스 패키지가 모두 있습니다 (목록은 그 안의 `SOURCES.tsv`). 고친 linuxptp 의 소스는 `-licenses.tar.gz` 안의 `slmix/licenses/src/linuxptp-slmix.tar.gz` 입니다.
- `firmware-realtek`, `intel-microcode`, `amd64-microcode` 는 제조사가 바이너리로만 배포하는 펌웨어입니다. 재배포 조건은 같은 문서에 있습니다.
- Node.js 22 (MIT 외) 가 들어 있습니다. 라이선스는 `-licenses.tar.gz` 안의 `node/LICENSE` 입니다.

## Components inside slmix · slmix 에 든 구성 요소

원문은 `-licenses.tar.gz` 안의 `slmix/licenses/` 에 있습니다. License texts are in `slmix/licenses/` inside `-licenses.tar.gz`.

| 구성 요소 | 어디에 | 라이선스 | 원문 |
|---|---|---|---|
| uWebSockets | slmix_ctl (정적으로 묶음) | Apache-2.0 | `uWebSockets-LICENSE` |
| uSockets | slmix_ctl (정적으로 묶음) | Apache-2.0 | `uSockets-LICENSE` |
| yyjson | slmix_ctl·slmix_engine | MIT | `yyjson-LICENSE` |
| dr_libs (dr_wav·dr_flac·dr_mp3, David Reid) | slmix_ctl (파일 변환) | 퍼블릭 도메인 또는 MIT-0 (고를 수 있음) | 헤더 안 |
| speexdsp (Xiph.org, Jean-Marc Valin, Analog Devices) — slmix 수정: 입출력 float | fx `aec.so` | BSD-3-Clause | `speexdsp-COPYING` |
| linuxptp v4.2 — slmix 수정: Sync 튐 거르기 (`clock.c`·`config.c`, `grep -n aoip`) | 따로 된 실행 파일 `slmix-ptp4l`·`slmix-pmc`·`slmix-phc2sys` | **GPL-2.0** | `linuxptp-COPYING`, 소스 `src/linuxptp-slmix.tar.gz` |
| SADIE II HRIR (University of York) D2 KEMAR 48 kHz — slmix 수정: 수평 9 방향, 앞 58 샘플·192 탭으로 자름, 정규화 | 엔진 표 `hrir_tab.h` (모니터 가상 서라운드) | Apache-2.0 | `SADIE-II-LICENSE` |
| OpenAIR "Jack Lyons Concert Hall (University of York)" LP2 — Attribute this work to: www.openairlib.net Audiolab, University of York, Alex Duffell, Aishwarya Sridhar, Zhong Li. slmix 수정 (modified): B-format 을 가상 카디오이드 ±50° 스테레오로, 96 → 48 kHz, 피크 −1 dBFS | fx `convverb` IR `ir/openair_jack_lyons_lp2.wav` | CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) | `CC-BY-4.0.txt` |
| OpenAIR "York Minster" ORTF — Attribute this work to: www.openairlib.net Audiolab, University of York, Damian T. Murphy. 파일은 그대로, 재생 때 앞 무음·꼬리를 자르고 크기를 맞춘다 (modified in use) | fx `convverb` IR `ir/openair_york_minster_ortf.wav` | CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) | `CC-BY-4.0.txt` |
| Freesound "Studio B Near" by recordinghopkins (https://freesound.org/s/175322/) — 파일은 그대로, 재생 때 다듬음 (modified in use) | fx `convverb` IR `ir/fs_rh_studio_b_near.wav` | CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) | `CC-BY-4.0.txt` |
| Freesound "Large Dark Plate 03" by recordinghopkins (https://freesound.org/s/175312/) — 파일은 그대로, 재생 때 다듬음 (modified in use) | fx `convverb` IR `ir/fs_rh_large_dark_plate_03.wav` | CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) | `CC-BY-4.0.txt` |
| Freesound "BX Spring 03" by recordinghopkins (https://freesound.org/s/175299/) — 파일은 그대로, 재생 때 다듬음 (modified in use) | fx `convverb` IR `ir/fs_rh_bx_spring_03.wav` | CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/) | `CC-BY-4.0.txt` |
| Freesound "IR_Cathedral_5m_Stereo.wav" by Nox_Sound (https://freesound.org/s/648945/) | fx `convverb` IR `ir/fs_nox_cathedral.wav` | CC0 1.0 (의무 없음 — 출처만 적음) | — |
| Freesound "IR_Church_Small_5m_Stereo.wav" by Nox_Sound (https://freesound.org/s/585739/) | fx `convverb` IR `ir/fs_nox_church_small.wav` | CC0 1.0 (의무 없음 — 출처만 적음) | — |
| voicesep 학습 모델 (`models/voicesep*.bin`) — 음원 자체는 들어 있지 않다. 학습에 쓴 것: MUSDB18-HQ (Rafii, Liutkus, Stöter, Mimilakis, Bittner — https://doi.org/10.5281/zenodo.3338373), Demucs `htdemucs_ft` (Meta, 코드 MIT) 의 출력, 직접 녹음한 라이브 | fx `voicesep` | MUSDB18-HQ 는 비상업·교육 목적 (곡마다 다름) — **이 모델은 비상업용으로만** | — |
| Vue 3 (Evan You 외) | 웹 UI | MIT | `vue-LICENSE` |
| opus-decoder 0.7.12 · @wasm-audio-decoders/common (Ethan Halsall) | 웹 UI (웹 듣기 — WASM) | MIT | `opus-decoder-LICENSE` |
| libopus (Xiph.Org 외) — opus-decoder 안에 WASM 으로 | 웹 UI (웹 듣기) | BSD-3-Clause (일부 BSD-2-Clause) | `libopus-COPYING` |
| Barlow Condensed · IBM Plex Sans KR · JetBrains Mono (Fontsource 묶음) | 웹 UI 글꼴 | SIL OFL 1.1 | `font-*-LICENSE` |
| Anthropic TypeScript SDK (@anthropic-ai/sdk) · OpenAI Node SDK (openai) · Google Gen AI SDK (@google/genai) 과 그것들이 쓰는 npm 패키지 | AI 도우미 `/usr/lib/slmix/ai/slmix-ai.mjs` (한 파일로 묶음) | Apache-2.0 · MIT · BSD-3-Clause · Unlicense (패키지마다 — `ai/LIST.tsv`) | `ai/` 폴더 (패키지마다 원문·NOTICE) |
