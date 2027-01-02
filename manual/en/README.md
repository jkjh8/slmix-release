# slmix User Manual

[한국어](../ko/README.md)

slmix turns a PC into a digital mixing console for AoIP (Audio over IP). Audio enters and leaves through an AES67 network and audio interfaces, and you operate everything from a web browser. Several computers, tablets and phones can control the same mixer at once. slmix has a built-in **AI assistant** that lets you run the mixer in plain language, comes with 40 plugins, and accepts plugins you make yourself.

![Console page](../img/console.webp)

## What it can do

- **AI assistant**: give instructions such as "Measure the vocal and make it clearer". It works with Claude, ChatGPT or Gemini and asks before it changes anything ([chapter 11](11-ai.md)).
- **40 plugins**: EQ, dynamics, reverb, delay, modulation, feedback suppression and measurement ([chapter 14](14-plugin-reference.md)).
- **Plugin Studio**: make your own plugins on Windows and send them to the mixer ([chapter 15](15-plugin-studio.md)).
- **Surround and automixer**: use main up to 7.1 and mix conference microphones automatically ([chapter 4](04-buses-main.md)).
- **External control**: use fader surfaces, MIDI, Stream Deck, OSC and TCP/IP, with a full command reference ([chapter 10](10-control.md), [chapter 16](16-control-api.md)).
- **Recording and virtual rehearsal**: record multitrack, then play it back through the channels to refine the mix ([chapter 8](08-recording.md)). You can also mix from files alone, with no equipment ([chapter 17](17-virtual-rehearsal.md)).

![AI assistant](../img/assist-en.webp)

*An example conversation with the AI assistant*

## Specifications

| Item | Maximum |
|---|---|
| Input channels | 192 (all can be stereo) + 2 BGM |
| Mix buses (AUX · GROUP · EFX) | 96 (all can be stereo) |
| Matrix | 32 |
| VCAs · mute groups | 16 · 32 |
| Main | 2.0 · LCR · 5.1 · 7.1 |
| Inserts | 8 per channel |
| AES67 transmit · receive | 384 · 384 channels |
| Multitrack record · playback | 384 tracks |
| Sample rate | 48 kHz · 96 kHz |

How many channels and plugins you can actually run depends on the PC. Watch **ENG %** in the top bar for headroom.

## Contents

1. [Installing and connecting](01-install.md)
2. [Finding your way around](02-overview.md)
3. [Input channels](03-channels.md)
4. [Buses, matrix and main](04-buses-main.md)
5. [Effects and plugins](05-plugins.md)
6. [Monitoring, talkback and listening](06-monitor.md)
7. [Scenes and shows](07-scenes.md)
8. [Recording and playback](08-recording.md)
9. [Patching, AES67, PTP and network](09-network.md)
10. [External control](10-control.md)
11. [AI assistant](11-ai.md)
12. [Setup and maintenance](12-setup.md)
13. [Shortcuts and troubleshooting](13-reference.md)
14. [Plugin reference](14-plugin-reference.md)
15. [Plugin Studio](15-plugin-studio.md)
16. [External control API](16-control-api.md)
17. [Mixing without any equipment (virtual rehearsal)](17-virtual-rehearsal.md)

## Getting your first sound

No microphones or AES67 devices yet? Start with files instead, as described in [chapter 17](17-virtual-rehearsal.md).

1. Open the mixer in a browser ([chapter 1](01-install.md)).
2. In **SETUP → AUDIO I/O**, receive a network stream ([chapter 9](09-network.md)).
3. In **PATCH → INPUT PATCH**, choose an input port for each channel.
4. In **PATCH → OUTPUT PATCH**, connect MAIN to the output ports that feed your speakers.
5. In **CONSOLE**, turn on the channel's **MAIN** button, set the level with **TRIM**, and raise the fader.
6. Store the result as a scene ([chapter 7](07-scenes.md)).

## Conventions

- **Bold capitals** are labels you see on screen.
- **SETUP → NETWORK** means the NETWORK tab of the SETUP page.
- Steps marked **Caution** interrupt audio or affect other devices. Do not do them during a show.
