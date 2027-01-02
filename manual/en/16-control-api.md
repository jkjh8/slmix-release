# 16. External control API

[← Plugin Studio](15-plugin-studio.md) · [Contents](README.md) · [Next: Mixing without any equipment →](17-virtual-rehearsal.md)

This is the full reference for controlling the mixer from Crestron, AMX, Q-SYS, Companion or your own software. [Chapter 10](10-control.md) covers setup and simple examples. A Stream Deck uses the plugin in [chapter 10](10-control.md#stream-deck), and its **Custom Control** action takes the target names below. MCP, for connecting AI apps, is in [chapter 11](11-ai.md).

- [Connecting](#connecting) · [Target list](#target-list) · [Fader values and dB](#fader-values-and-db)
- [TCP/IP text commands](#tcpip-text-commands) · [OSC messages](#osc-messages) · [MIDI map](#midi-map)
- [Plugin parameters](#plugin-parameters) · [Common problems](#common-problems)

## Connecting

| Method | Transport | Default port | Notes |
|---|---|---|---|
| **TCP/IP text** | TCP · UDP | 4520 | One command per line. Every write is answered with the result |
| **OSC** | UDP | 9000 | Addresses start with `/slmix/`. Writes are not answered |
| **MIDI** | USB | none | Links CC, note, program change and pitch bend to targets |

Add a connection in **SETUP → CONTROL** and press **SAVE** to open it. No port is open at first. You can add up to 16 in total. Choose a port from 1024 to 65535. Ports used by AES67, PTP and the web page are refused.

### Permissions

| State | What is allowed |
|---|---|
| Login is off | Anyone can read and write |
| Login is on, address listed under **NO-LOGIN ADDRESSES** | Read and write without logging in. Patterns such as `10.0.0.*` work |
| Login is on, any other address | Read only. To write, send `login name:password`. The account needs the **CONTROL** permission |
| Surfaces and MIDI connected over USB | Write without logging in |

The connection is not encrypted. Use it inside a control network and never open it to the internet.

## Target list

TCP text, OSC and MIDI share the same names. OSC puts `/slmix/` in front. Names are case-sensitive.

- `N` is the channel number you see on the console. A stereo channel is one number.
- You can write a range in place of a number, for example `in/1-8/mute`. One command covers up to 256 targets.
- Values beyond the range are limited to the end of it. Writing 20 to `gain` gives 10.

### Channels

| Target | Value | Meaning |
|---|---|---|
| `in/N/fader` · `bus/N/fader` · `mtx/N/fader` | 0 – 1 | Fader position. 0 = −∞, 0.8 = 0 dB, 1 = +10 dB |
| `in/N/gain` · `bus/N/gain` · `mtx/N/gain` | −120 – 10 dB | The fader in dB. −120 = −∞ |
| `in/N/mute` · `bus/N/mute` · `mtx/N/mute` | 0 · 1 | Mute |
| `in/N/solo` · `bus/N/solo` | 0 · 1 | Solo |
| `in/N/name` · `bus/N/name` · `mtx/N/name` | text | Name. An empty value restores the default name |
| `in/N/pan` | −1 – 1 | Pan. −1 left, 0 center, 1 right |
| `in/N/trim` | −20 – 20 dB | Input trim |
| `in/N/phase` | 0 · 1 | Polarity reverse |

The highest `N` is 192 for inputs, 96 for buses and 32 for matrixes, limited to the counts set in **SETUP → MIXER**.

### Sends

| Target | Value | Meaning |
|---|---|---|
| `in/N/send/B/level` | −120 – 10 dB | Level from input N to bus B |
| `in/N/send/B/on` | 0 · 1 | Send on |
| `in/N/send/B/pre` | 0 · 1 | 1 = PRE, 0 = POST |

### EQ, dynamics and plugins

| Target | Value | Meaning |
|---|---|---|
| `in/N/fx/1/<id>` | Depends on the plugin | HPF |
| `in/N/fx/2/<id>` | 〃 | EQ |
| `in/N/fx/3/<id>` | 〃 | GATE |
| `in/N/fx/4/<id>` | 〃 | COMP |
| `in/N/ins/S/<id>` · `bus/N/ins/S/<id>` · `mtx/N/ins/S/<id>` · `main/ins/S/<id>` | 〃 | The plugin in insert slot S (1–8) |
| `…/fx/S/bypass` · `…/ins/S/bypass` | 0 · 1 | 1 = bypassed (off) |

- `<id>` is the id in the [plugin parameters](#plugin-parameters) tables. For example, `in/11/fx/2/b1_gain` is the gain of the first EQ band on channel 11.
- Use `ins` for inserts. It follows the slot number, so adding or removing plugins in other slots does not change it. `fx` counts the order in the chain, so it is only safe for the four fixed positions (1–4) of input channels.
- An empty slot answers `not found`.

### Main, VCAs and mute groups

| Target | Value | Meaning |
|---|---|---|
| `main/fader` · `main/gain` · `main/mute` | As above | The whole main mix |
| `vca/N/fader` · `gain` · `mute` · `name` | As above | VCA 1–16 |
| `mg/N` | 0 · 1 | Mute group on (1–32, up to the number you set). `mg/N/on` is the same |
| `mg/N/name` | text | Mute group name |

### Monitor and talkback

| Target | Value | Meaning |
|---|---|---|
| `monitor/level` | −120 – 20 dB | Monitor level |
| `monitor/dim` · `monitor/mono` | 0 · 1 | Dim · mono |
| `talk/on` | 0 · 1 | Talkback. Send 1 to start and 0 to stop |

### Scenes

These are write-only. Except for `recall`, sending 1 runs the action.

| Target | Value | Meaning |
|---|---|---|
| `scene/recall` | number · name · CODE | Recall a scene. CODE ignores upper and lower case |
| `scene/next` · `scene/prev` | 1 | Recall the next or previous scene |
| `scene/go` | 1 | Recall the selected scene (**GO** in the top bar) |
| `scene/undo` | 1 | Undo the scene recall |
| `scene/update` | 1 | Overwrite the current scene with the current state |

> **Caution** `scene/update` changes the stored scene. Be careful when you assign it to a button.

## Fader values and dB

`fader` follows the same curve as the fader on screen, with straight lines between the points. If you work in dB, `gain` is easier.

| fader | 1.0 | 0.9 | 0.8 | 0.69 | 0.58 | 0.42 | 0.30 | 0.20 | 0.08 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|
| dB | +10 | +5 | 0 | −5 | −10 | −20 | −30 | −40 | −60 | −∞ |

## TCP/IP text commands

Each line is one command and ends with `\n` or `\r\n`. Put values with spaces in double quotes. Lines that start with `#` are ignored. An error does not close the connection.

| Command | Reply | Meaning |
|---|---|---|
| `get <target>` | `<target> <value>` | Read. A range gives one line each |
| `set <target> <value>` | `OK <target> <value after writing>` | Write a number, `on` `off` `true` `false`, or text |
| `inc <target> [step]` · `dec <target> [step]` | `OK <target> <value>` | Raise or lower. The default step is 1, 0.01 for `fader` and 0.05 for `pan` |
| `toggle <target>` | `OK <target> <value>` | Swap 0 and 1. Only for on/off targets |
| `scene recall <number, name or CODE>` | `OK scene` | Recall a scene |
| `scene next` · `prev` · `go` · `undo` · `update` | `OK scene` | Same as the scene table above |
| `scene list` | `scene <number> <name>` lines | List scenes |
| `sub <targets…>` · `sub all` | Current values, `OK`, then `<target> <value>` on every change | Receive changes |
| `unsub <targets…>` · `unsub all` | `OK` | Stop. `all` stops meters too |
| `meter sub <channels…> [ms]` | `OK meter <ms>ms`, then `meter …` lines | Receive meters, every 50–2000 ms, 100 by default |
| `meter unsub [channels…]` | `OK` | Stop meters |
| `list [prefix]` | Target names | Find targets, up to 200 lines. Sends and plugin parameters are not listed |
| `login <name>:<password>` | `OK admin` · `OK operator` · `ERR wrong PIN` | Log in |
| `ping` | `PONG` | Check the connection |
| `help` · `quit` | Command summary · `OK bye` | |

### Example session

`>` marks the lines you send.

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

### Receiving changes

- `sub` first sends the current values. After that, changes arrive in groups about every 60 ms. Over TCP it lasts as long as the connection.
- While a value glides, intermediate values arrive too. The last one you received is the current value.
- A value you have just written is not echoed back for 300 ms.

### Meters

- Write channels as `in/1-8` `in/*` `bus/3` `mtx/2` `main`. One connection can have up to 512.
- Each line holds all the channels you asked for, in dBFS. Silence is `-inf`. Main is split into `main/L` `main/R` and so on.
- Meters are not available over UDP.

### Errors

| Reply | Reason |
|---|---|
| `ERR login required` | You are in read-only mode. Log in or add the address to **NO-LOGIN ADDRESSES** |
| `ERR wrong PIN` | Wrong name or password. Repeated failures block you for a while |
| `ERR <target> not found` | No such channel, an empty insert slot, or no such parameter |
| `ERR <target> fx param` | The plugin has no parameter with that id |
| `ERR <target>: bad range` | The range is reversed or covers more than 256 targets |
| `ERR scene no such scene` | No scene with that number, name or CODE |
| `ERR unknown command (help)` | The command name is wrong |

## OSC messages

The address is `/slmix/` plus the target. Send values as `i` `f` `s` `T` `F` (`h` `d` `b` are read too). Bundles work.

| Message | Reply | Meaning |
|---|---|---|
| `/slmix/<target> <value>` | None | Write. Read it back to confirm |
| `/slmix/<target>` | `/slmix/<target> <value>` | Read, when sent without a value |
| `/slmix/subscribe [targets…]` | Current values, then every change | All targets if you list none. **Send it again within 15 seconds** to stay subscribed |
| `/slmix/unsubscribe` | None | Stop |
| `/slmix/meters/subscribe <in·bus·main·mtx> [ms]` | `/slmix/meters/<group>` with one `f` per channel | Meters in dBFS, −120 for silence. Send this again within 15 seconds too |
| `/slmix/meters/unsubscribe [group]` | None | Stop meters |
| `/slmix/login "name:password"` | `/slmix/login <0·1·2>` | 0 = read only, 1 = operate, 2 = administrator |
| `/slmix/ping` | `/slmix/pong` | Check the connection |

- Reply types: `i` for on/off values, `f` for other numbers, `s` for names.
- Replies go to the address and port you sent from.
- An unknown address gets no reply.

| Example | Meaning |
|---|---|
| `/slmix/in/1/fader ,f 0.8` | Input 1 to 0 dB |
| `/slmix/in/1/mute ,i 1` or `,T` | Mute input 1 |
| `/slmix/in/3/send/2/level ,f -6.0` | Input 3 to bus 2 at −6 dB |
| `/slmix/bus/5/ins/1/bypass ,i 1` | Turn off insert 1 on bus 5 |
| `/slmix/scene/recall ,s "Opening"` | Recall a scene by name |

## MIDI map

Make entries in **SETUP → CONTROL → MIDI MAP**, up to 512.

| Kind | Meaning |
|---|---|
| `cc` | Control change, 0–127 |
| `cc14` | 14-bit CC. Uses numbers 0–31 together with the same number + 32 |
| `note` | Notes, for buttons |
| `pc` | Program change. On `scene/recall` it recalls the scene with the program number + 1 |
| `pb` | Pitch bend (14-bit) |

| Mode | Meaning |
|---|---|
| **AUTO** | TOGGLE for on/off targets, ABSOLUTE for the rest |
| **ABSOLUTE** | Absolute position. 0–127 covers the target's full range |
| **RELATIVE** (sign bit) · (2's compl.) · (64 = 0) | Endless encoders. Match the relative format in your controller's manual |
| **TOGGLE** | Flips with each press |
| **MOMENTARY** | On while held. Suits `talk/on` |
| **ON** · **OFF** | Always on · always off |

`gain` and send levels follow the fader curve. When a value changes, the same message is sent back to the controller so lamps and motor faders stay in step.

## Plugin parameters

These ids go into `in/N/fx/S/<id>` and `…/ins/S/<id>`. Send values in the units shown. For choices, send the number in front. [Chapter 14](14-plugin-reference.md) explains what the knobs do.

The word beside each title is the plugin type. A plugin you uploaded uses the ids its maker chose.

[HPF](#hpf-hpf) · [PARAMETRIC EQ](#parametric-eq-eq4) · [DYNAMIC EQ](#dynamic-eq-deq) · [GRAPHIC EQ](#graphic-eq-geq31) · [BRICKWALL EQ](#brickwall-eq-bwall) · [HIGH-PASS](#high-pass-hpfilter) · [LOW-PASS](#low-pass-lpfilter) · [COMPRESSOR](#compressor-comp) · [GATE](#gate-gate) · [LIMITER](#limiter-lim) · [FET COMP](#fet-comp-vfet) · [OPTO LEVEL](#opto-level-vopto) · [DE-ESSER](#de-esser-deesser) · [MULTIBAND COMP](#multiband-comp-mbcomp) · [TRANSIENT](#transient-transient) · [SATURATION](#saturation-saturator) · [EXCITER](#exciter-exciter) · [MAXIMIZER](#maximizer-maximizer) · [REVERB](#reverb-reverb) · [REVERB HQ](#reverb-hq-hqverb) · [STUDIO REVERB](#studio-reverb-sverb) · [CONV REVERB](#conv-reverb-convverb) · [SURR REVERB](#surr-reverb-sreverb) · [DELAY](#delay-delay) · [TAPE DELAY](#tape-delay-tape) · [CHORUS](#chorus-chorus) · [FLANGER](#flanger-flanger) · [PHASER](#phaser-phaser) · [TREMOLO / PAN](#tremolo--pan-tremolo) · [PITCH SHIFTER](#pitch-shifter-pitch) · [FEEDBACK SUPP](#feedback-supp-fbs) · [ECHO CANCEL](#echo-cancel-aec) · [VOICESEP](#voicesep-voicesep) · [STEREO IMAGER](#stereo-imager-imager) · [LOUDNESS](#loudness-meter) · [GAIN](#gain-gain) · [SURR COMP](#surr-comp-scomp) · [SURR LOUDNESS](#surr-loudness-smeter) · [ANALYZER](#analyzer-analyzer) · [SIGNAL GENERATOR](#signal-generator-siggen) · [dB METER](#db-meter-splmeter)

#### HPF `hpf`

| id | Name | Values | Default |
|---|---|---|---|
| `slope` | Slope | 0 = 12 · 1 = 24 · 2 = 48 | 0 |
| `fc` | Frequency | 10 – 1000 Hz | 80 |
| `on` | On | 0 · 1 | 1 |

#### PARAMETRIC EQ `eq4`

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
|---|---|---|---|
| `type` | Type | 0 = butterworth · 1 = linkwitz-riley · 2 = bessel | 0 |
| `slope` | Slope | 0 = 6 · 1 = 12 · 2 = 18 · 3 = 24 · 4 = 30 · 5 = 36 · 6 = 42 · 7 = 48 | 3 |
| `freq` | Freq | 10 – 20000 Hz | 80 |

#### LOW-PASS `lpfilter`

| id | Name | Values | Default |
|---|---|---|---|
| `type` | Type | 0 = butterworth · 1 = linkwitz-riley · 2 = bessel | 0 |
| `slope` | Slope | 0 = 6 · 1 = 12 · 2 = 18 · 3 = 24 · 4 = 30 · 5 = 36 · 6 = 42 · 7 = 48 | 3 |
| `freq` | Freq | 10 – 20000 Hz | 12000 |

#### COMPRESSOR `comp`

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
|---|---|---|---|
| `thr` | Threshold | −40 – 0 dB | −1 |
| `release` | Release | 1 – 5000 ms | 100 |
| `hold` | Hold | 0 – 500 ms | 20 |

#### FET COMP `vfet`

| id | Name | Values | Default |
|---|---|---|---|
| `input` | Input | −20 – 40 dB | 0 |
| `output` | Output | −40 – 20 dB | 0 |
| `attack` | Attack | 20 – 800 µs | 200 |
| `release` | Release | 50 – 1100 ms | 300 |
| `ratio` | Ratio | 0 = 4 · 1 = 8 · 2 = 12 · 3 = 20 · 4 = all | 0 |
| `mix` | Mix | 0 – 100 % | 100 |

#### OPTO LEVEL `vopto`

| id | Name | Values | Default |
|---|---|---|---|
| `peak` | Peak reduction | 0 – 100 % | 40 |
| `gain` | Gain | −20 – 40 dB | 0 |
| `mode` | Mode | 0 = compress · 1 = limit | 0 |

#### DE-ESSER `deesser`

| id | Name | Values | Default |
|---|---|---|---|
| `freq` | Frequency | 2000 – 14000 Hz | 6500 |
| `thr` | Threshold | −60 – 0 dB | −30 |
| `range` | Range | 0 – 24 dB | 10 |
| `attack` | Attack | 0.1 – 20 ms | 0.5 |
| `release` | Release | 5 – 500 ms | 60 |
| `mode` | Mode | 0 = split · 1 = wide | 0 |
| `listen` | Listen | 0 · 1 | 0 |

#### MULTIBAND COMP `mbcomp`

| id | Name | Values | Default |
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

| id | Name | Values | Default |
|---|---|---|---|
| `attack` | Attack | −100 – 100 % | 0 |
| `sustain` | Sustain | −100 – 100 % | 0 |
| `sustain_time` | Sustain time | 20 – 1000 ms | 200 |
| `output` | Output | −12 – 12 dB | 0 |

#### SATURATION `saturator`

| id | Name | Values | Default |
|---|---|---|---|
| `mode` | Mode | 0 = tube · 1 = tape · 2 = clip | 0 |
| `drive` | Drive | 0 – 36 dB | 12 |
| `even` | Even (tube) | 0 – 100 % | 30 |
| `hicut` | High cut | 2000 – 20000 Hz | 20000 |
| `auto` | Auto gain | 0 · 1 | 1 |
| `out` | Output | −24 – 12 dB | 0 |
| `mix` | Mix | 0 – 100 % | 100 |

#### EXCITER `exciter`

| id | Name | Values | Default |
|---|---|---|---|
| `tune` | Tune | 1000 – 12000 Hz | 4000 |
| `harm` | Harmonics | 0 – 36 dB | 18 |
| `char` | Character | 0 – 100 % | 30 |
| `amount` | Amount | −40 – 6 dB | −6 |
| `out` | Output | −12 – 12 dB | 0 |

#### MAXIMIZER `maximizer`

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
|---|---|---|---|
| `time` | Delay | 0 – 500 ms | 0 |
| `split` | L/R separate | 0 · 1 | 0 |
| `time_r` | Delay R | 0 – 500 ms | 0 |

#### TAPE DELAY `tape`

| id | Name | Values | Default |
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

| id | Name | Values | Default |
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

| id | Name | Values | Default |
|---|---|---|---|
| `rate` | Rate | 0.05 – 10 Hz | 0.3 |
| `depth` | Depth | 0 – 100 % | 60 |
| `manual` | Manual (delay) | 0.1 – 10 ms | 2 |
| `feedback` | Feedback | −95 – 95 % | 50 |
| `phase` | Stereo phase | 0 – 180 deg | 90 |
| `mix` | Mix | 0 – 100 % | 50 |
| `shape` | LFO shape | 0 = sine · 1 = triangle | 1 |

#### PHASER `phaser`

| id | Name | Values | Default |
|---|---|---|---|
| `rate` | Rate | 0.05 – 10 Hz | 0.5 |
| `depth` | Depth | 0 – 100 % | 60 |
| `freq` | Center | 100 – 5000 Hz | 700 |
| `feedback` | Feedback | −95 – 95 % | 30 |
| `stages` | Stages | 0 = 2 · 1 = 4 · 2 = 6 · 3 = 8 · 4 = 12 | 1 |
| `phase` | Stereo phase | 0 – 180 deg | 90 |
| `mix` | Mix | 0 – 100 % | 50 |

#### TREMOLO / PAN `tremolo`

| id | Name | Values | Default |
|---|---|---|---|
| `rate` | Rate | 0.1 – 20 Hz | 4 |
| `depth` | Depth | 0 – 100 % | 50 |
| `shape` | LFO shape | 0 = sine · 1 = triangle · 2 = square | 0 |
| `pan` | Auto-pan | 0 · 1 | 0 |
| `phase` | Stereo phase | 0 – 180 deg | 0 |

#### PITCH SHIFTER `pitch`

| id | Name | Values | Default |
|---|---|---|---|
| `semitones` | Pitch | −12 – 12 st | 0 |
| `cents` | Fine | −100 – 100 cent | 0 |
| `window` | Window | 10 – 100 ms | 40 |
| `mix` | Mix | 0 – 100 % | 100 |

#### FEEDBACK SUPP `fbs`

| id | Name | Values | Default |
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

| id | Name | Values | Default |
|---|---|---|---|
| `tail` | Echo tail | 50 – 400 ms | 200 |
| `suppress` | Residual suppression | −60 – 0 dB | −40 |
| `suppress_dt` | Suppression (double talk) | −60 – 0 dB | −15 |
| `denoise` | Noise reduction | 0 · 1 | 0 |
| `noise` | Noise suppression | −40 – 0 dB | −15 |

#### VOICESEP `voicesep`

| id | Name | Values | Default |
|---|---|---|---|
| `mix` | Vocal only | 0 – 1 | 1 |
| `floor` | Max cut | −80 – 0 dB | −30 |
| `release` | Release | 0 – 500 ms | 0 |
| `strength` | Strength | 1 – 4 | 1.5 |
| `makeup` | Auto makeup | 0 · 1 | 1 |
| `latency` | Latency | 0 = 10 ms · 1 = 20 ms | 0 |

#### STEREO IMAGER `imager`

| id | Name | Values | Default |
|---|---|---|---|
| `low_freq` | Low crossover | 40 – 1000 Hz | 200 |
| `high_freq` | High crossover | 1000 – 12000 Hz | 4000 |
| `low_width` | Low width | 0 – 200 % | 100 |
| `mid_width` | Mid width | 0 – 200 % | 100 |
| `high_width` | High width | 0 – 200 % | 100 |
| `output` | Output | −12 – 12 dB | 0 |

#### LOUDNESS `meter`

No parameters.

#### GAIN `gain`

| id | Name | Values | Default |
|---|---|---|---|
| `gain` | Gain | −60 – 24 dB | 0 |
| `invert` | Invert | 0 · 1 | 0 |

#### SURR COMP `scomp`

| id | Name | Values | Default |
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

No parameters.

#### ANALYZER `analyzer`

| id | Name | Values | Default |
|---|---|---|---|
| `ref` | Reference input | 0 – 96 | 0 |
| `delay` | Reference delay | 0 – 700 ms | 0 |
| `avg` | Average | 0 = fast · 1 = med · 2 = slow | 1 |

#### SIGNAL GENERATOR `siggen`

| id | Name | Values | Default |
|---|---|---|---|
| `on` | On | 0 · 1 | 0 |
| `type` | Signal | 0 = pink · 1 = white · 2 = sine | 0 |
| `level` | Level RMS | −80 – 0 dBFS | −20 |
| `freq` | Sine freq | 20 – 20000 Hz | 1000 |
| `mode` | Mode | 0 = replace · 1 = add | 0 |

#### dB METER `splmeter`

| id | Name | Values | Default |
|---|---|---|---|
| `weight` | Weighting | 0 = A · 1 = Z | 0 |
| `time` | Time | 0 = fast · 1 = slow | 1 |
| `cal` | Calibration | −40 – 200 dB | 0 |
| `cal_ref` | CAL reference | 40 – 140 dB SPL | 94 |
| `reset` | Reset LEQ/MAX | 0 – 1e+06 | 0 |

## Common problems

- **Cannot connect**: check that you pressed **SAVE**, that the row is on, and that you use the mixer's **CONTROL (WEB)** address.
- **Reading works but nothing changes**: login is on. See [Permissions](#permissions).
- **OSC stops after 15 seconds**: the subscription was not renewed. Send it every 10 seconds.
- **Names with spaces fail**: use double quotes in TCP text.
- **The name address does not connect**: enter the IP address in the controller instead of `.local`.

[← Plugin Studio](15-plugin-studio.md) · [Contents](README.md) · [Next: Mixing without any equipment →](17-virtual-rehearsal.md)
