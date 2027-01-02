# 5. Effects and plugins

[← Buses, matrix and main](04-buses-main.md) · [Contents](README.md) · [Next: Monitoring, talkback and listening →](06-monitor.md)

Every input, bus, matrix and main has eight insert slots. The signal passes through them in order.

## Adding and removing

![Insert picker](../img/insert-picker.webp)

1. Click an empty slot and choose a plugin. Its window opens.
2. In the title bar, **ON** switches it on or off, **PRESET** holds stored settings, and the trash icon removes it.
3. Drag a slot within the same channel to move it. Hold Ctrl (Alt, ⌘) and drag to another channel to copy it.
4. Press and hold a slot to remove the plugin.

When a plugin adds latency, slmix delays the other channels to match, which raises the overall latency. Avoid high-latency plugins on channels that feed monitor mixes. The delay of PITCH SHIFTER is not matched this way.

## Plugins that follow the tempo

A plugin that uses the tempo has a **TEMPO** row at the top of its window. The mixer has one tempo, so a change here reaches every plugin that uses it.

- Type a number, or press **TAP** in time.
- Pressing **SYNC** makes that moment the first beat.
- Choose the number of beats in a bar on the right.

While the multitrack player runs, the beat follows the playback position. Loading a scene does not change the tempo.

Some plugins also have a note box. The text is saved with the channel and in scenes.

## Plugin list

Controls, ranges and tips for each plugin are in [chapter 14, Plugin reference](14-plugin-reference.md).

### EQ · FILTER

| Plugin | Use |
|---|---|
| **PARAMETRIC EQ** | Four-band EQ for buses and main |
| **DYNAMIC EQ** | Acts only when the sound is loud |
| **GRAPHIC EQ** | 31 bands, 1/3 octave |
| **BRICKWALL EQ** | Very steep cuts. **SPLIT** mode divides the sound into four bands with their own levels |
| **HIGH-PASS · LOW-PASS** | Stand-alone filters, 6–48 dB/oct |

![Graphic EQ](../img/plugin-geq.webp)

### DYNAMICS · MASTERING

| Plugin | Use |
|---|---|
| **COMPRESSOR · GATE · LIMITER** | Basic dynamics. LIMITER adds no latency |
| **FET COMP** | Very fast attack. The higher the INPUT, the more it compresses |
| **OPTO LEVEL** | Slow, smooth leveling for vocals and bass |
| **DE-ESSER** | Reduces sibilance. Use **LISTEN** to find the frequency |
| **MULTIBAND COMP** | Three-band compressor |
| **TRANSIENT** | Raises or lowers attack and sustain. Good on kick and snare |
| **MAXIMIZER** | For the last main slot. Raises loudness without passing CEILING. True peak, 1, 3 or 4 bands. About 1.7 ms of latency |
| **SURR COMP** | Compressor for a surround main |

![De-esser](../img/plugin-deesser.webp)
![Maximizer](../img/plugin-maximizer.webp)

### SATURATION · EXCITER

| Plugin | Use |
|---|---|
| **SATURATION** | TUBE, TAPE or CLIP. Adds harmonics for a thicker sound |
| **EXCITER** | Adds harmonics above TUNE for clarity. Use sparingly |

### DELAY · REVERB

| Plugin | Use |
|---|---|
| **REVERB** | Quick, with four knobs. ROOM, HALL, PLATE, CHAMBER, AMBIENCE |
| **REVERB HQ** | Detailed control of early reflections and decay, with ten SPACE types |
| **STUDIO REVERB** | PLATE, HALL, ROOM, INVERSE |
| **CONV REVERB** | Reverb recorded in real spaces and from real hardware |
| **SURR REVERB** | For a surround main |
| **DELAY · TAPE DELAY** | Delay and tape echo. TAPE DELAY has tap tempo |

On a bus fed by sends, set **MIX** to 100 so no dry signal is added.

![REVERB HQ](../img/plugin-reverb.webp)

### MODULATION · PITCH

**CHORUS · FLANGER · PHASER · TREMOLO / PAN** and **PITCH SHIFTER** (±12 semitones, about 20–25 ms of latency).

### FEEDBACK · ECHO · NOISE

| Plugin | Use |
|---|---|
| **FEEDBACK SUPP** | Finds feedback and places notches, up to eight |
| **ECHO CANCEL** | In meetings and calls, reduces speaker sound returning through the microphone. Set KEY to the signal that feeds the speakers |
| **VOICESEP** | Uses a trained AI model to separate a voice from backing music. Experimental, 48 kHz only |

To ring out a system with FEEDBACK SUPP before a show, set **FIXED NOTCHES** and raise the microphone gain slowly. The first notches found stay in place.

### STEREO · METER · UTILITY

**STEREO IMAGER** (width per band), **LOUDNESS** and **SURR LOUDNESS** (loudness meters), **GAIN**.

### MEASUREMENT

| Plugin | Use |
|---|---|
| **ANALYZER** | RTA, transfer function, delay finder, dB meter |
| **SIGNAL GENERATOR** | Pink noise, white noise, sine |
| **dB METER** | Sound level meter with A and Z weighting, LEQ and calibration |

> **Caution** SIGNAL GENERATOR can be loud. It starts switched off. Lower LEVEL and check where the channel is routed before you turn it on.

## Measuring a speaker system

1. Insert **SIGNAL GENERATOR** on an empty input channel and choose pink noise.
2. Insert **ANALYZER** on the measurement microphone's channel. Keep that channel's **MAIN** off.
3. In ANALYZER, choose the noise channel as **REFERENCE**.
4. Turn on the noise, then raise its channel to main.
5. Press **FIND**. After a few seconds it finds and compensates the delay to the speaker.
6. The orange line is frequency response, purple is phase, and green is coherence, which shows how far to trust the result.
7. Correct with an EQ inserted on main or a matrix.

Only one ANALYZER measures at a time. If you insert several, the one opened last is active.

## Managing plugins

In **SETUP → PLUGINS** you choose which plugins appear in the list and upload your own ([chapter 12](12-setup.md#plugins-tab)). To make your own, see [chapter 15, Plugin Studio](15-plugin-studio.md).

[← Buses, matrix and main](04-buses-main.md) · [Contents](README.md) · [Next: Monitoring, talkback and listening →](06-monitor.md)
