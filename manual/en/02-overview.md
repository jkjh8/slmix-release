# 2. Finding your way around

[← Installing and connecting](01-install.md) · [Contents](README.md) · [Next: Input channels →](03-channels.md)

![Console page with numbers](../img/console.webp)

| No. | Name | What it does |
|---|---|---|
| 1 | Pages | **CONSOLE · PATCH · RECORDER · SETUP**. The icon beside them opens a new window with strips only, for a second monitor |
| 2 | Status | Connection, engine load (**ENG %**) and **PTP**. Click for details |
| 3 | Record · play · listen | **REC**, multitrack playback, **LISTEN**, **PLAYBACK** (BGM) |
| 4 | Undo · scenes | ↶ ↷, scene number and name, ◀ ▶ to select, **GO** to recall, **SEL** and **SOLO** to clear all |
| 5 | Mix select | **MAIN** or a bus. Choosing a bus turns the faders into send levels for that bus |
| 6 | Channel processing | Input port, TRIM, EQ, DYN, inserts, SENDS, pan |
| 7 | Buttons | **MUTE · SOLO · SEL · MAIN** |
| 8 | Fader and meter | The cell below shows VCAs. Click it to open the channel window |
| 9 | Main | Main inserts, matrix sends, **MUTE · DIM · OPEN** and the main fader |
| 10 | Monitor | Monitor level, **DIM · MONO · PFL**, **MUTE GROUPS · USER KEYS · METERS** |
| 11 | Layers | **INPUT · BUS · MTX · VCA · BGM** and your own layers. Add one with **+** |
| 12 | Talkback | **TALK SETUP** and **TALK** |
| 13 | Banks | Move to channels that do not fit on screen |

In a narrow window, some top-bar buttons move into the **⋯** menu.

## Reading the status

- Green dot: normal.
- **OFFLINE**: the browser lost its connection to the mixer. Audio keeps running.
- **MISSED n**: blocks the engine did not finish in time. If the number keeps rising, use fewer plugins or a longer processing block ([chapter 12](12-setup.md#mixer-tab)).
- Red PTP: the network clock is not locked ([chapter 9](09-network.md#ptp)).

## The channel strip

<img src="../img/strip.webp" alt="Channel strip" width="120" align="right">

The signal flows from top to bottom.

1. **Number and name**: click to change the name and color. A red dot marks a channel that will be recorded, **ST** marks stereo.
2. **Input port** and **Ø** (polarity). Stereo channels have **ØL** and **ØR**.
3. **TRIM**: input level, ±20 dB.
4. **EQ** and **DYN**: small graphs. Click to open the window. A green dot means on.
5. **Inserts**: click an empty slot to choose a plugin. Each channel has eight slots.
6. **SENDS**: levels to the buses. Click to open the window.
7. **Pan**.
8. **MUTE · SOLO · SEL · MAIN**.
9. **Fader**: +10 dB at the top, −∞ at the bottom.
10. **VCA badge** and the button that opens the channel window (⧉).

<br clear="right">

### When a strip flashes red

<img src="../img/strip-peak.webp" alt="Channel 1 strip flashing red" width="342">

When an input or output signal **peaks** (its meter goes above −0.5 dBFS), the whole channel strip **flashes red** for about 1.5 seconds. This applies to every strip with a meter, so buses and matrixes flash as well as inputs. It warns you that the sound may distort.

- On an input channel, lower **TRIM**. If it still flashes, lower the microphone preamp or the sending device.
- On a bus or matrix, lower the channels feeding it or its own fader.

## Working with windows

- You can open several windows at once. Drag the title bar to move one.
- **_** minimizes a window to a tab at the bottom, **×** closes it.
- Each browser remembers positions and sizes.

## Changing values

| Action | Result |
|---|---|
| Drag up or down | Change the value |
| Mouse wheel | One step at a time |
| Double-click | 0 dB or the default |
| Point at a control and type a number | Enter the value directly. Enter applies, Esc cancels |
| Hold a button and drag across strips | [Press buttons on several channels at once](#pressing-buttons-on-several-channels-at-once) |
| Ctrl (Alt, ⌘) + drag | [Paste settings on another channel](#pasting-settings-on-another-channel) |

Double-tap does not work in Safari on iPad. Tap a knob to open a large fader and press **RESET** there.

All shortcuts are in [chapter 13](13-reference.md#shortcuts).

## Pressing buttons on several channels at once

![Holding MUTE and dragging sideways](../img/drag-buttons.webp)

**Hold a button and drag across the next channels** to press the same button on each one you pass. It works with a mouse and with touch.

1. Press the button on the first channel and keep holding.
2. Move over the same button on the channels beside it.
3. Release on the last channel.

- It works with **MUTE · SOLO · SEL · MAIN**, **MUTE** on VCAs, **ON** in the automixer, send **ON** while a bus is selected, and the cells in **PATCH → SEND MATRIX**.
- If the first button turns on, the rest turn on. If it turns off, the rest turn off.
- When several channels are selected with **SEL**, moving the fader, mute, pan or sends of one moves them all. **SEL** in the top bar clears the selection.

## Pasting settings on another channel

![Holding Ctrl and dragging the EQ of channel 11 to channel 14](../img/drag-copy.webp)

**Hold Ctrl**, drag a box on the strip and drop it on the same box of another channel. The settings are pasted there. **Alt**, and **⌘** on a Mac, do exactly the same.

1. Hold Ctrl.
2. Press the box you want to copy and drag it to another channel. The channel that will receive it is marked in yellow.
3. Release the mouse button first, then Ctrl.

| Box you drag | What is pasted |
|---|---|
| **EQ** | HPF and the whole EQ |
| **DYN** | Gate and compressor |
| **SENDS** | Levels to all buses |
| **MTX** on a bus | Levels to the matrixes |
| An insert slot | That plugin with its settings. It goes into the slot where you drop it |

- The settings already on the receiving channel are replaced. If you dropped it in the wrong place, press ↶.
- To reach a channel that is not on screen, keep dragging and wait at the left or right end of the faders. The next channels appear.
- Press Esc while dragging to cancel.
- Dragging an insert **without** Ctrl only moves it to another slot on the same channel.
- Some Linux desktops use Alt + drag to move windows. Use Ctrl there.
- To paste to many channels at once, **COPY TO** in the EQ and DYN windows is easier.

## Making your own layer

Collect the channels you use most in a layer of your own, for example the vocal channels together with the vocal reverb bus. You can mix inputs, buses and matrixes, and make up to 16 layers.

**1. Press + at the bottom of the layer list on the right.**

<img src="../img/view-add.webp" alt="Layer list and the + button" width="122">

**2. Type a name and click the channels.** They are placed from left to right in the order you click them. Click again to remove one. Press **DONE** when you have finished.

![Window for choosing the name and channels](../img/view-edit.webp)

**3. The new name appears in the layer list.** Click it to see only those channels.

![A layer with only vocals and effect buses](../img/view-result.webp)

- To add channels or change the name, press the large **+** after the last strip.
- To remove channels, press **EDIT** at the bottom and then the red **−** on a strip. Press **DONE** when you have finished.
- To delete the layer, press **EDIT** and then **DELETE VIEW**.
- Layers are stored on the mixer and appear on the other screens too.

## Undo

↶ or Ctrl+Z goes back up to 50 steps. All screens share one history, so **it also undoes what someone else changed.** Settings such as patching, channel counts and names are not part of undo.

[← Installing and connecting](01-install.md) · [Contents](README.md) · [Next: Input channels →](03-channels.md)
