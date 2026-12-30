# 10. External control

[← Patching, AES67, PTP and network](09-network.md) · [Contents](README.md) · [Next: AI assistant →](11-ai.md)

**SETUP → CONTROL** connects fader surfaces, MIDI controllers, OSC and TCP/IP control, and has the Stream Deck plugin to download. OSC and TCP/IP are closed at first.

![CONTROL tab](../img/setup-ctl.webp)

Press the type to add, fill in the row, and press **SAVE**.

> **Caution** While login is off, any address on the network can change the mixer over OSC and TCP. With login on, only the addresses you enter under **NO-LOGIN ADDRESSES** can do so without logging in.

## Fader surfaces (MCU)

Plug a USB surface that uses Mackie Control into the mixer PC and press **+ MCU SURFACE**. The model list has Mackie MCU and XT, Behringer X-Touch, Extender and One, iCON, PreSonus FaderPort 8 and SSL UF8.

- Faders, mute, solo, select, knobs, meters and name displays are connected.
- Give an extender the same **CHAIN** number as its main unit to join them in one row.
- **SCENE KEYS** makes ◀◀ ▶▶ step through scenes.

## MIDI controllers

1. Add the device with **+ MIDI CONTROLLER** and press **SAVE**.
2. Under **MIDI MAP**, type the target, for example `in/3/fader`.
3. Press **LEARN** and move the control within 20 seconds.
4. Press **SAVE MAP**.

Leave the mode on **AUTO** and it follows the target. For endless encoders choose a relative mode.

## Stream Deck

Put mixer functions on the keys and dials of an Elgato Stream Deck. The Stream Deck plugs into **the PC or Mac you operate from**, not into the mixer, and the plugin reaches the mixer over the network. Keys show the channel name and the current value, and fill with color when on. They follow changes made in the web page too.

![Example layout on a Stream Deck +](../img/deck-plus.webp)

The picture shows an example for a Stream Deck +, which has 8 keys and 4 dials. Models without dials use the keys only.

### Install

You need Windows 10 or later, or macOS 12 or later, and Stream Deck app 7.1 or later.

1. On the computer the Stream Deck is plugged into, open the mixer page and go to **SETUP → CONTROL**.
2. Press **⬇ STREAM DECK PLUGIN** to download the file. The **Mixer address** next to it is the one you enter later.
3. Double-click the file and the Stream Deck app installs it. **slmix** appears in the app's action list.

### Enter the mixer address

You do this once. All slmix keys use the same mixer.

![Key settings. From the left: entering the address the first time, a send key, a dial](../img/deck-settings.webp)

1. Drag any slmix action onto a key. Its settings appear at the bottom of the app.
2. Open **Mixer** and type the address you open the mixer page with under **Address**. If that address includes a port, include the port.
3. If login is on at the mixer, fill in **User name** and **Password** too. The account needs **CONTROL**. Recording and playback keys also need **RECORD · PLAY**.
4. Press **Connect**. You are done when it says **connected**.

### Map the keys

Drag an action onto a key, choose what it does under **Function**, and choose the channel below it. Changes are saved at once.

| Action | Functions |
|---|---|
| **Mute** | Mute an input, bus, matrix, MAIN or VCA, a mute group, or switch a send on or off |
| **Talk / Solo / Monitor** | Talkback (while held, or on / off), solo an input or bus, clear all solos, monitor DIM and MONO |
| **Scene** | Recall a chosen scene, GO (next or previous), scene UNDO |
| **Set Level** | Set an input, bus or MAIN fader to a fixed dB value |
| **Record / Play** | Start or stop recording, play or pause BGM 1, BGM 2 and multitrack |
| **Custom Control** | Type a [target name](#target-names). On / off, on while held, set, increase or decrease |

- **Label** is the text on the key and **Lit colour** is its color when on. Leave them alone and they are chosen for you.
- Hold the recording key for **1 second** to start or stop, so a stray touch does nothing.
- For anything not in the list, such as a plugin knob, use **Custom Control**. [Chapter 16](16-control-api.md) has every name.

### Map the dials

On models with dials, drag **Fader Dial** onto a dial.

| Function | Turn | Press |
|---|---|---|
| Input, bus, matrix, VCA and MAIN fader | Level | Mute |
| Send | Send level | Send on / off |
| Monitor | Monitor level | DIM |
| Pan, trim | Value | Back to default |
| Any target name | Value | As above, depending on the target |

### What the keys say

| Key | Meaning and what to do |
|---|---|
| **SET MIXER** | No mixer address yet. Enter it under **Mixer** in the key settings |
| **OFFLINE** | The mixer does not answer. Check its power, the network and the address. It reconnects by itself |
| **HOLD…** | Keep holding the recording key |
| **✕** and a short text | Why the mixer refused: usually a missing permission or a wrong target name |
| *This mixer is too old* in the settings | The mixer's version does not have this feature. Update the mixer |

> **Caution** With hold-to-talk, talkback turns off if the app closes or the page changes while you hold the key. If the LAN cable comes out while you hold it, talkback can stay on for up to about 2 minutes until the mixer notices. Turn it off in the web page.

## Target names

MIDI, OSC and TCP use the same names. `N` is the channel number.

| Target | Value |
|---|---|
| `in/N/fader` `bus/N/fader` `mtx/N/fader` `vca/N/fader` `main/fader` | 0–1 (1 = +10 dB) |
| `…/gain` | dB (−120 = off) |
| `…/mute` `…/solo` | 0 · 1 |
| `in/N/pan` | −1 to 1 |
| `in/N/trim` | dB, ±20 |
| `in/N/send/B/level` · `/on` · `/pre` | Send to bus B: level (dB) · on · PRE |
| `in/N/ins/S/bypass` | Bypass insert slot S |
| `mg/N` | Mute group 0 · 1 |
| `monitor/level` · `/dim` · `/mono` | dB · 0/1 · 0/1 |
| `talk/on` | 0 · 1 |
| `scene/recall` | Scene number, name or CODE |
| `scene/next` `scene/prev` | Step through scenes |

These are the common ones. Every target, command, reply and plugin parameter is in [chapter 16, External control API](16-control-api.md).

## OSC

UDP, port 9000 by default. The address is `/slmix/` followed by the target name.

| Message | Meaning |
|---|---|
| `/slmix/in/1/fader 0.75` | Set a value |
| `/slmix/in/1/fader` | Read a value. The reply uses the same address |
| `/slmix/scene/recall "OPENING"` | Recall a scene |
| `/slmix/subscribe` | Receive changes. Send it again within 15 seconds to stay subscribed |
| `/slmix/meters/subscribe in 100` | Receive input meters every 100 ms |
| `/slmix/login name:password` | Log in |

## TCP/IP text

For controllers such as Crestron, AMX, Q-SYS and Companion. The default port is 4520 and each line is one command.

```text
set in/1/mute on
get bus/2/gain
inc main/gain 1
toggle mg/1
scene recall OPENING
sub in/1-8/mute
meter sub in/1-8 200
```

Set commands answer `OK …` or `ERR reason`. With login on, first send `login name:password`. The account needs the **CONTROL** permission.

[← Patching, AES67, PTP and network](09-network.md) · [Contents](README.md) · [Next: AI assistant →](11-ai.md)
