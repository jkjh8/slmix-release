# 3. Input channels

[← Finding your way around](02-overview.md) · [Contents](README.md) · [Next: Buses, matrix and main →](04-buses-main.md)

## The channel window

Click the ⧉ cell at the bottom of a strip to open the channel window.

![Channel window](../img/channel.webp)

The list on the left is the processing order: IN → TRIM → HPF → EQ → GATE → COMP → inserts 1–8 → FADER.

| Section | Contents |
|---|---|
| **INPUT** | SOURCE (input port), TRIM, PHASE, STEREO. DIRECT sets where the signal for multitrack recording and direct outputs is taken (PRE = before the fader) |
| **EQ · DYN · SENDS** | A summary. **OPEN** shows the large window |
| **GROUPS** | VCA and mute group membership |
| **PAN** | Pan and **TO MAIN** |
| **FADER** | MUTE, SOLO, **SAFE** and the fader |

With **SAFE** on, recalling a scene does not change the channel.

## Mono and stereo

Use **STEREO → ST** in the channel window or **MONO/ST** in **PATCH → INPUT PATCH**. Changing to stereo does not shift channel numbers or use up another channel.

## EQ

![EQ window](../img/eq.webp)

There is an HPF and four bands (LOW, LO-MID, HI-MID, HIGH).

- Drag a point sideways for frequency and up or down for gain. The wheel sets Q.
- Each band has its own **ON** and **TYPE**.
- **ON** in the title bar switches the whole EQ, including the HPF.
- The gray shape is the spectrum of the signal passing through.
- **PRESET** holds ready-made settings and your own.

Dynamic and graphic EQs are inserts ([chapter 5](05-plugins.md)).

## Gate and compressor

![DYNAMICS window](../img/dyn.webp)

- **GATE** lowers sounds below THRESHOLD by RANGE.
- **COMP** reduces sounds above THRESHOLD by RATIO. MAKEUP brings the level back.
- You can drag the white points in the graphs. The bar shows gain reduction.
- **KEY** lets another channel trigger the processor (sidechain).
- ⇄ in the title bar swaps the order of GATE and COMP.

## Sends

![SENDS window](../img/sends.webp)

- **ON** sends the channel to that bus.
- **PRE / POST** takes the signal before or after the channel fader. Monitors usually use PRE and effects use POST.
- The knob sets the level.
- Stereo buses have an extra pan knob. While **F** is lit it follows the channel pan. Turning the knob makes it independent.
- **GROUP** buses have no level, only **ASSIGN**. They always take the signal after the fader.

### Setting sends with the faders (Sends on Fader)

![Sends on Fader](../img/sends-on-fader.webp)

Click a bus in the row at the top and every channel fader becomes the send level to that bus. The background takes the bus color, and **ON** replaces **MUTE**. Click **MAIN** to return.

## Moving several channels together

- Channels with **SEL** on move their faders, mutes, pans and sends together. Level differences are kept.
- EQ, DYN and inserts are not linked. Copy them instead.
- Press **SEL** in the top bar to clear the selection.

For channels that always belong together, use a **VCA** or a **mute group** ([chapter 4](04-buses-main.md#vcas)).

## Copying settings and the channel library

- Hold Ctrl (Alt, ⌘) and drag an EQ, DYN, SENDS or insert cell to the same cell on another channel. Pause at the edge of the screen to move to the next bank.
- On a touch screen, press the copy icon in the window's title bar and choose the target channels.
- The **book icon** in the channel window is the channel library. It stores EQ, dynamics, inserts, trim, name, color and pan under a name, ready to recall on another channel. It is kept apart from shows and can be exported to a file. Faders, sends and mutes are not included.

[← Finding your way around](02-overview.md) · [Contents](README.md) · [Next: Buses, matrix and main →](04-buses-main.md)
