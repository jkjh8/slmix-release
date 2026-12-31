# 4. Buses, matrix and main

[← Input channels](03-channels.md) · [Contents](README.md) · [Next: Effects and plugins →](05-plugins.md)

## Choosing the output port

The list on the left of a bus, matrix or main window runs IN → inserts 1–8 → FADER → **OUT**. Use the **OUT** row at the bottom to choose the port this signal goes to.

1. Click an empty part of the strip (**OPEN** on the main strip) to open the window.
2. Press **OUT** below **FADER**. A stereo bus or matrix has **OUT L** and **OUT R**, and main has one row per speaker in the current format.
3. Press a port in the list, which is grouped by device. It applies at once. Choose **— none —** to disconnect.

A port that is already taken shows **in use** and the name of its source. Choosing it moves the port here. If a signal feeds several ports, the row shows **+1** and so on. To feed more than one port, add them on the **PATCH** page.

> **Note** When several ports are connected, a new choice replaces only the first one, the one shown in the row. **— none —** disconnects all of them.

## Bus types

Press **BUS** in the layer list to see the bus strips.

![Bus layer](../img/layer-bus.webp)

| Type | Use | How channels feed it |
|---|---|---|
| **AUX** | Monitors, in-ears, mixes for other destinations | Level and PRE/POST per channel |
| **GROUP** | Processing several channels together, such as drums or backing vocals | ASSIGN (in or out) |
| **EFX** | Effects such as reverb and delay | Level and PRE/POST per channel |

Change the type with **TYPE** in the bus window or in **SETUP → MIXER → MIX BUSES**.

![Bus window](../img/bus.webp)

- **STEREO**: makes the bus stereo.
- **ALL PRE · ALL POST**: switches every send to this bus at once. It asks first, because monitor mixes change immediately.
- **MUTE FOLLOW**: when on, muting a channel also mutes its PRE sends.
- **OUTPUT**: the output ports.
- **RETURN TO**: brings the bus signal back into an input channel.
- **TO MATRIX**: levels to the matrixes.

Buses, matrixes and main have no fixed EQ or dynamics. Add them as inserts.

### Making a reverb bus

1. Set a bus to **EFX** and **ST**.
2. Insert **REVERB HQ** on that bus and set **MIX** to 100.
3. Turn on the bus's **MAIN** button.
4. On the vocal channel, turn on the send to this bus and raise its level.
5. To give the monitors reverb as well, raise the **TO AUX** knobs in the bus window.

## VCAs

A VCA controls the level of several channels with one fader. Click a number under **GROUPS → VCA** in the channel window, then use the fader in the **VCA** layer. Channel faders stay where they are and only the resulting level changes, so PRE sends are not affected.

## Mute groups

![Mute groups window](../img/mute-groups.webp)

Add channels with **GROUPS → MUTE GROUP** in the channel window. Mute them together from the **MUTE GROUPS** window in the monitor section.

## Automixer

![Automixer window](../img/automixer.webp)

For meetings and panels with several microphones, the automixer raises the microphone of the person speaking and lowers the others.

1. Turn on **SETUP → MIXER → AUTOMIXER**. **AUTOMIX** appears in the console's layer list.
2. Open the window with **OPEN AUTOMIXER…**.
3. Add microphones to a group with **+ ADD CHANNEL**.
4. To give someone priority, raise the weight knob in their row.

**RESPONSE** is how fast it reacts and **RANGE** is how far idle microphones are lowered. Channels in a group show a tag such as **AM1** on the strip.

## Matrix

![Matrix window](../img/matrix.webp)

A matrix mixes main and buses again for another output, such as delay speakers, a lobby or a broadcast feed. In the **MTX** layer, click an empty area of a strip to open its window, then raise the knobs under **MATRIX SOURCES**.

## Main

![Main window](../img/main.webp)

Press **OPEN** on the main strip.

| Format | Speakers |
|---|---|
| **2.0** | L R |
| **LCR** | L R C |
| **5.1** | L R C LFE Ls Rs |
| **7.1** | 5.1 + Lrs Rrs |

- With **LINK** on, one insert works across all speakers.
- **PAN LAW** is how much the level drops at the center.
- For LCR and larger, **›** beside the main fader opens a fader for each speaker.
- In 5.1 and 7.1, click a channel's pan to open the surround panner and drag the point.

> **Caution** Changing the format can remove main inserts that no longer fit. It asks before removing them.

## Meters

![Meters window](../img/meters.webp)

Open it with **METERS** in the monitor section. It has **INPUTS** and **OUTPUTS** tabs, and ↗ in the title bar moves it to its own window.

## Sum attenuation

Adding many channels raises the level. To leave headroom, slmix lowers buses, main and matrixes by **−6 dB** right after the sum. Change it to 0, −6, −12 or −18 in **SETUP → MIXER → SUM ATTENUATION**. It is not stored in scenes.

[← Input channels](03-channels.md) · [Contents](README.md) · [Next: Effects and plugins →](05-plugins.md)
