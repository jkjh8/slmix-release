# 14. Plugin reference

[← Shortcuts and troubleshooting](13-reference.md) · [Contents](README.md) · [Next: Plugin Studio →](15-plugin-studio.md)

What each plugin is for, what its controls do, their ranges, and tips. How to insert plugins and measure a system is in [chapter 5](05-plugins.md). To make your own, see [chapter 15](15-plugin-studio.md).

## Common to every window

- **ON** switches the plugin on or off. Its slot and settings stay.
- **PRESET**: FACTORY lists built-in settings and USER your own. **SAVE** stores the current settings.
- The copy button copies the plugin to other channels.
- **KEY** makes the plugin react to another channel or bus. It appears only on plugins that support it. **KEY: SELF** is the channel's own sound.
- Drag the points on a graph. Double-clicking knobs and typing values work as in [chapter 2](02-overview.md#changing-values).
- On a bus fed by sends (EFX), set **MIX** to 100 for reverb, delay and modulation. Directly on a channel, start at 10–40. Keep flanger and phaser near 50.

| Group | Plugins |
|---|---|
| EQ · FILTER | [PARAMETRIC EQ](#parametric-eq) · [DYNAMIC EQ](#dynamic-eq) · [GRAPHIC EQ](#graphic-eq) · [BRICKWALL EQ](#brickwall-eq) · [HIGH-PASS](#high-pass) · [LOW-PASS](#low-pass) |
| DYNAMICS | [COMPRESSOR](#compressor) · [GATE](#gate) · [LIMITER](#limiter) · [FET COMP](#fet-comp) · [OPTO LEVEL](#opto-level) · [DE-ESSER](#de-esser) · [MULTIBAND COMP](#multiband-comp) · [TRANSIENT](#transient) |
| SATURATION · EXCITER · MASTERING | [SATURATION](#saturation) · [EXCITER](#exciter) · [MAXIMIZER](#maximizer) |
| REVERB · DELAY | [REVERB](#reverb) · [REVERB HQ](#reverb-hq) · [STUDIO REVERB](#studio-reverb) · [CONV REVERB](#conv-reverb) · [SURR REVERB](#surr-reverb) · [DELAY](#delay) · [TAPE DELAY](#tape-delay) |
| MODULATION · PITCH | [CHORUS](#chorus) · [FLANGER](#flanger) · [PHASER](#phaser) · [TREMOLO / PAN](#tremolo--pan) · [PITCH SHIFTER](#pitch-shifter) |
| FEEDBACK · ECHO · NOISE | [FEEDBACK SUPP](#feedback-supp) · [ECHO CANCEL](#echo-cancel) · [VOICESEP](#voicesep) |
| STEREO · METER · UTILITY | [STEREO IMAGER](#stereo-imager) · [LOUDNESS](#loudness) · [GAIN](#gain) |
| SURROUND | [SURR COMP](#surr-comp) · [SURR LOUDNESS](#surr-loudness) |
| MEASUREMENT | [ANALYZER](#analyzer) · [SIGNAL GENERATOR](#signal-generator) · [dB METER](#db-meter) |

## EQ · FILTER plugins

### PARAMETRIC EQ

A four-band EQ, the same one built into every input channel. Insert it on buses, matrices and main.

<img src="../img/plugin-eq4.webp" width="760" alt="PARAMETRIC EQ">

| Control | Range | Default | What it does |
|---|---|---|---|
| **TYPE** | peak · low_shelf · high_shelf · notch · hpf · lpf | low_shelf | Band shape: peak (bell), shelves, notch, or high-pass and low-pass |
| **FREQ** | 20 Hz – 20 kHz | 120 Hz | Band frequency |
| **GAIN** | −24 – 24 dB | 0 dB | Boost or cut |
| **Q** | 0.1 – 50 | 0.707 | Width. Higher is narrower |

- Drag a point to set frequency and gain, and scroll over it to change Q. The live spectrum is drawn behind the curve.
- For a muddy sound, cut a little at 200–500 Hz before you boost the highs. Cutting is safer than boosting where feedback is a risk.

### DYNAMIC EQ

An EQ whose gain moves with the level in each band. Use it for a range that is only a problem when it gets loud.

<img src="../img/plugin-deq.webp" width="760" alt="DYNAMIC EQ">

| Control | Range | Default | What it does |
|---|---|---|---|
| **TYPE** | bell · low_shelf · high_shelf | low_shelf | Band shape |
| **FREQ · Q** | 20 Hz – 20 kHz | 120 Hz | Band frequency. Q sets the width (0.3–10) |
| **GAIN** | −18 – 18 dB | 0 dB | Fixed gain that is always applied |
| **THR** | −60 – 0 dB | −30 dB | Level where the band starts to move |
| **RATIO** | 1 – 20 | 3 | How strongly it moves |
| **RANGE** | 0 – 24 dB | 6 dB | Most the gain may move |
| **ATTACK** | 0.1 – 200 ms | 5 ms | Time to react |
| **RELEASE** | 5 – 2000 ms | 100 ms | Time to return |
| **MODE** | compress · expand · upward | compress | compress cuts above the threshold, upward boosts above it, expand cuts below it |

- The number beside each band name is the current movement. With **KEY**, the bands react to another channel.
- Presets: De-esser, Vocal smooth, Bass control, Air lift.

### GRAPHIC EQ

A 31-band EQ at 1/3-octave steps from 20 Hz to 20 kHz, for wedges and speaker tuning.

<img src="../img/plugin-geq31.webp" width="760" alt="GRAPHIC EQ">

| Control | Range | Default | What it does |
|---|---|---|---|
| **20 … 20K** | −12 – 12 dB | 0 dB | Boost or cut per band |
| **Q MODE** | constant · proportional | proportional | proportional is wide for small moves and narrow for large ones. constant keeps the same width |
| **OUTPUT LEVEL** | −12 – 12 dB | 0 dB | Overall level trim |

- Drag a band up or down. Double-click it to return to 0 dB. Bands at 0 dB are not processed.

### BRICKWALL EQ

Cuts as steep as 96 dB/oct plus a four-band EQ. In **SPLIT** mode the sound is divided into four separate bands with their own levels. Use it to protect speakers or to feed subs and tops.

<img src="../img/plugin-bwall.webp" width="760" alt="BRICKWALL EQ">

| Control | Range | Default | What it does |
|---|---|---|---|
| **LOW CUT** | 10 Hz – 2 kHz | 30 Hz | Cuts below this frequency |
| **HIGH CUT** | 1 kHz – 22 kHz | 18 kHz | Cuts above this frequency |
| **DB/OCT** | 24 · 48 · 72 · 96 | 96 | Slope of the cuts |
| **MODE** | eq · split | eq | EQ is a four-band EQ, SPLIT divides into four bands |
| **SPLIT 1–2 · 2–3 · 3–4** | 20 Hz – 20 kHz | 200 Hz | Split frequencies (SPLIT) |
| **SLOPE** | 24 · 48 | 48 | Slope of the splits (SPLIT) |
| **LEVEL** | −60 – 12 dB | 0 dB | Level of each band (SPLIT) |

- On the graph, L and H are the cuts and X1–X3 the split points. Turning a band **ON** off silences that band.
- Presets: Speaker protect, Subwoofer, Top (with sub), Voice band.

### HIGH-PASS

A stand-alone filter that removes low frequencies. Use it on buses, or in addition to the HPF in the channel EQ.

<img src="../img/plugin-hpfilter.webp" width="591" alt="HIGH-PASS">

| Control | Range | Default | What it does |
|---|---|---|---|
| **TYPE** | butterworth · linkwitz-riley · bessel | butterworth | butterworth is flat, linkwitz-riley suits speaker crossovers, bessel rings least |
| **SLOPE** | 6 · 12 · 18 · 24 · 30 · 36 · 42 · 48 | 24 | Slope in dB/oct |
| **FREQ** | 10 Hz – 20 kHz | 80 Hz | Cutoff frequency |

- Drag the point sideways for frequency and scroll for slope.
- Presets: Vocal 100Hz, Rumble 30Hz, Gentle 60Hz, Crossover 120Hz, Telephone.

### LOW-PASS

A stand-alone filter that removes high frequencies. It works like HIGH-PASS.

<img src="../img/plugin-lpfilter.webp" width="591" alt="LOW-PASS">

| Control | Range | Default | What it does |
|---|---|---|---|
| **TYPE** | butterworth · linkwitz-riley · bessel | butterworth | Filter type |
| **SLOPE** | 6 · 12 · 18 · 24 · 30 · 36 · 42 · 48 | 24 | Slope in dB/oct |
| **FREQ** | 10 Hz – 20 kHz | 12 kHz | Cutoff frequency |

- Presets: Air cut 16k, Hiss 10k, Warm 6k, Crossover 120Hz, Telephone.

## DYNAMICS plugins

### COMPRESSOR

Evens out level by turning down the loud parts. It is the same as the COMP built into input channels.

<img src="../img/plugin-comp.webp" width="760" alt="COMPRESSOR">

| Control | Range | Default | What it does |
|---|---|---|---|
| **THRESHOLD** | −60 – 0 dB | −20 dB | Sound above this level is compressed |
| **RATIO** | 1 – 20 | 4 | Amount. At 4, a 4 dB overshoot becomes 1 dB |
| **KNEE** | 0 – 24 dB | 6 dB | How gradually compression sets in |
| **ATTACK** | 0.05 – 500 ms | 5 ms | Time to clamp down. Longer keeps the punch |
| **RELEASE** | 1 – 5000 ms | 50 ms | Time to let go |
| **MAKEUP** | 0 – 24 dB | 0 dB | Gain to restore the level |
| **DETECTOR** | peak · rms | peak | peak follows instantaneous level, rms follows average level |
| **SIDECHAIN HPF** | 0 Hz – 1 kHz | 0 Hz | Ignores lows below this. 0 is off |
| **HOLD** | 0 – 500 ms | 0 ms | Time held before release |
| **SMOOTHING** | 1pole · 2pole | 1pole | 2pole moves more smoothly |

- On the graph, the knee point sets THRESHOLD and MAKEUP, and the small point at the right end sets RATIO. The bar shows gain reduction (GR).
- Choose another channel in **KEY** and this channel drops when that one sounds (ducking). Set the KEY of the music channel to the presenter's microphone and the music dips during speech.
- For vocals, start with about 3–6 dB of GR. Presets: Vocal, Bus glue, Drums.

### GATE

Closes on quiet sound to reduce spill. Common on drum microphones.

<img src="../img/plugin-gate.webp" width="760" alt="GATE">

| Control | Range | Default | What it does |
|---|---|---|---|
| **THRESHOLD** | −90 – 0 dB | −40 dB | Opens above this level |
| **ATTACK** | 0.05 – 200 ms | 1 ms | Time to open |
| **RELEASE** | 1 – 5000 ms | 100 ms | Time to close |
| **HOLD** | 0 – 2000 ms | 50 ms | Time it stays open |
| **RANGE** | −90 – 0 dB | −40 dB | How far it turns down when closed |
| **HYSTERESIS** | 0 – 20 dB | 4 dB | Closes this much below the opening level, which prevents chatter |
| **RATIO** | 0 – 20 | 0 | 1 or less is a gate. Above 1 it is an expander |
| **KEY HPF · KEY LPF** | 0 Hz – 5 kHz | 0 Hz | Range used to decide opening. 0 is off (KEY LPF goes up to 20 kHz) |
| **LOOKAHEAD** | 0 – 10 ms | 0 ms | Opens ahead of the sound so the attack is kept, but adds that much latency |

- On the graph, the knee point sets THRESHOLD and the small lower point sets RANGE.
- If cymbal spill opens a snare gate, lower KEY LPF. A RANGE of about −20 dB sounds more natural than full closing.

### LIMITER

Holds the level at a ceiling. It adds no latency, so it suits channels and monitor buses.

<img src="../img/plugin-lim.webp" width="760" alt="LIMITER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **THRESHOLD** | −40 – 0 dB | −1 dB | Level not to exceed |
| **RELEASE** | 1 – 5000 ms | 100 ms | Time to let go |
| **HOLD** | 0 – 500 ms | 20 ms | Time held before release. Raise it if the lows distort |

- For the end of the main chain, use MAXIMIZER. At the end of an in-ear bus, a LIMITER helps protect ears from sudden loud sounds.

### FET COMP

Modelled on vintage FET compressors: very fast attack and an edgy color. Good on snare, bass and rock vocals.

<img src="../img/plugin-vfet.webp" width="591" alt="FET COMP">

| Control | Range | Default | What it does |
|---|---|---|---|
| **INPUT** | −20 – 40 dB | 0 dB | The threshold is fixed, so raising this compresses more |
| **OUTPUT** | −40 – 20 dB | 0 dB | Output level |
| **ATTACK** | 20 – 800 µs | 200 µs | Reaction time, in microseconds |
| **RELEASE** | 50 – 1100 ms | 300 ms | Time to let go. It slows down by itself after long compression |
| **RATIO** | 4 · 8 · 12 · 20 · all | 4 | all is the aggressive "all buttons in" setting |
| **MIX** | 0 – 100 % | 100 % | Dry/wet balance. At 100 only the effect is heard |

- Lower MIX for parallel compression.
- Presets: Vocal, Bass, Snare punch, Room smash, Parallel drums, Peak limit.

### OPTO LEVEL

Modelled on vintage optical levelers. It evens out level slowly and smoothly with just two knobs.

<img src="../img/plugin-vopto.webp" width="591" alt="OPTO LEVEL">

| Control | Range | Default | What it does |
|---|---|---|---|
| **PEAK REDUCTION** | 0 – 100 % | 40 % | Amount of compression |
| **GAIN** | −20 – 40 dB | 0 dB | Makeup gain |
| **MODE** | compress · limit | compress | limit compresses harder |

- The right-hand graph shows GR over the last 12 seconds. For vocals, aim for 3–5 dB on the loudest phrases.
- Presets: Vocal leveler, Bass, Gentle bus, Speech, Hard level.

### DE-ESSER

Reduces harsh "s" and "sh" sounds only.

<img src="../img/plugin-deesser.webp" width="591" alt="DE-ESSER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **FREQUENCY** | 2 kHz – 14 kHz | 6.5 kHz | Frequency where it listens for sibilance |
| **THRESHOLD** | −60 – 0 dB | −30 dB | Reduces above this level |
| **RANGE** | 0 – 24 dB | 10 dB | Most it may reduce |
| **ATTACK** | 0.1 – 20 ms | 0.5 ms | Time to react |
| **RELEASE** | 5 – 500 ms | 60 ms | Time to return |
| **MODE** | split · wide | split | split reduces only the highs, wide reduces everything |
| **LISTEN** | ON · OFF | OFF | Plays only the range being detected |

- Turn on **LISTEN**, drag the point sideways until the sibilance is loudest, then turn LISTEN off. Scroll over the point for THRESHOLD.
- If the voice starts to lisp, lower RANGE.

### MULTIBAND COMP

Splits the sound into low, mid and high and compresses each one separately. Useful on main or a subgroup when one range jumps out.

<img src="../img/plugin-mbcomp.webp" width="591" alt="MULTIBAND COMP">

| Control | Range | Default | What it does |
|---|---|---|---|
| **SPLIT LOW–MID** | 40 Hz – 2 kHz | 200 Hz | Split between low and mid |
| **SPLIT MID–HIGH** | 400 Hz – 16 kHz | 3 kHz | Split between mid and high |
| **THRESHOLD** | −60 – 0 dB | −20 dB | Threshold of each band |
| **RATIO** | 1 – 20 | 3 | Ratio of each band |
| **ATTACK** | 0.1 – 200 ms | 10 ms | Time to react |
| **RELEASE** | 10 – 2000 ms | 150 ms | Time to let go |
| **MAKEUP** | −12 – 24 dB | 0 dB | Level trim of each band |

- On the graph, the colored lines are THRESHOLD, scrolling sets RATIO, and the blue bars show GR. Double-click a band to switch it on or off.

### TRANSIENT

Changes the attack and the tail of a sound separately. It works at any level, so there is no threshold to set.

<img src="../img/plugin-transient.webp" width="591" alt="TRANSIENT">

| Control | Range | Default | What it does |
|---|---|---|---|
| **ATTACK** | −100 – 100 % | 0 % | Raises or lowers the hit |
| **SUSTAIN** | −100 – 100 % | 0 % | Raises or lowers the tail |
| **SUSTAIN TIME** | 20 – 1000 ms | 200 ms | Length treated as the tail |
| **OUTPUT** | −12 – 12 dB | 0 dB | Output level |

- If a kick is buried, raise ATTACK. If there is too much room, lower SUSTAIN. It shortens sound more naturally than a gate.

## SATURATION · EXCITER · MASTERING plugins

### SATURATION

Adds harmonics by gently distorting the sound, which makes it thicker and more forward.

<img src="../img/plugin-saturator.webp" width="591" alt="SATURATION">

| Control | Range | Default | What it does |
|---|---|---|---|
| **MODE** | tube · tape · clip | tube | tube is warm, tape softens the highs first, clip is hard and rough |
| **DRIVE** | 0 – 36 dB | 12 dB | Amount |
| **EVEN (TUBE)** | 0 – 100 % | 30 % | Even harmonics. Used only by tube |
| **HIGH CUT** | 2 kHz – 20 kHz | 20 kHz | Tames sharp highs. 20 kHz is off |
| **AUTO GAIN** | ON · OFF | ON | Keeps the level similar as DRIVE rises |
| **OUTPUT** | −24 – 12 dB | 0 dB | Output level |
| **MIX** | 0 – 100 % | 100 % | Dry/wet balance. At 100 only the effect is heard |

- With AUTO GAIN on and a high DRIVE, quiet sounds and noise get louder too.
- Latency: 27 samples (0.56 ms at 48 kHz).

### EXCITER

Creates harmonics above a chosen frequency and adds them. Vocals, acoustic guitar and overheads become clearer, with less added noise than an EQ boost.

<img src="../img/plugin-exciter.webp" width="591" alt="EXCITER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **TUNE** | 1 kHz – 12 kHz | 4 kHz | Harmonics are made from sound above this |
| **HARMONICS** | 0 – 36 dB | 18 dB | How strongly harmonics are generated |
| **CHARACTER** | 0 – 100 % | 30 % | 0 is bright and sharp, higher is warmer |
| **AMOUNT** | −40 – 6 dB | −6 dB | How much is added |
| **OUTPUT** | −12 – 12 dB | 0 dB | Output level |

- Raise AMOUNT until you hear it, then back off a little. Start TUNE at 3–5 kHz for vocals and above 8 kHz for cymbals.
- Too much tires the ears. Latency: 27 samples (0.56 ms at 48 kHz).

### MAXIMIZER

Goes in the last main slot. It raises loudness while keeping peaks under CEILING. It also works on a surround main.

<img src="../img/plugin-maximizer.webp" width="591" alt="MAXIMIZER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **THRESHOLD** | −30 – 0 dB | 0 dB | The lower it is, the louder the result |
| **CEILING** | −12 – 0 dB | −0.3 dB | Highest level allowed |
| **RELEASE** | 1 – 1000 ms | 50 ms | Time to let go |
| **AUTO RELEASE** | ON · OFF | ON | Fast for short peaks, slower for long reduction |
| **HOLD** | 0 – 20 ms | 10 ms | Time held before release |
| **TRUE PEAK** | ON · OFF | ON | Also catches peaks between samples |
| **CHANNEL LINK** | 0 – 100 % | 100 % | How far channels are reduced together. 100 keeps the image steady |
| **KNEE** | 0 – 6 dB | 0 dB | How gradually limiting sets in |
| **BANDS** | 1 band · 3 bands · 4 bands | 1 band | Number of bands. With 3 or 4, bass does not push down the highs |
| **CROSSOVER 1–3** | 40 Hz – 500 Hz | 120 Hz | Split frequencies. The range shown is for 1. 2 is 200 Hz–5 kHz, 3 is 1–16 kHz |
| **BAND 1–4 GAIN** | −12 – 12 dB | 0 dB | Gain of each band |
| **DITHER** | off · 24 bit · 20 bit · 16 bit | off | Only for output at a reduced bit depth |
| **NOISE SHAPING** | ON · OFF | OFF | Moves dither noise to less audible highs |

- Bars coming down from the top of the graph show GR, and the number at the top right is the output true peak. About 3 dB of GR sounds natural.
- For streaming and broadcast, keep TRUE PEAK on and set CEILING to −1 dB, or follow your client's specification.
- Latency: about 1.7 ms. Presets: Transparent, Loud master, Broadcast -1 dBTP, Multiband punch, 16-bit export.

## REVERB · DELAY plugins

### REVERB

A quick reverb with four knobs.

<img src="../img/plugin-reverb.webp" width="591" alt="REVERB">

| Control | Range | Default | What it does |
|---|---|---|---|
| **TIME** | 0.2 – 20 s | 2 s | How long the reverb lasts |
| **PRE-DELAY** | 0 – 200 ms | 20 ms | Gap before the reverb starts. More keeps the dry sound clear |
| **TONE** | — | — | DARK to BRIGHT |
| **MIX** | 0 – 100 % | 25 % | Dry/wet balance. At 100 only the effect is heard |

- Press ROOM, HALL, PLATE, CHAMBER or AMBIENCE to load the settings for that space. Open **ALL PARAMETERS** for the rest.
- Ten presets, including Room - Small, Plate - Vocal, Hall - Large and Church.

### REVERB HQ

A high-quality reverb with separate control of early reflections and decay. Use it as the main reverb for vocals and acoustic instruments.

<img src="../img/plugin-hqverb.webp" width="760" alt="REVERB HQ">

| Control | Range | Default | What it does |
|---|---|---|---|
| **LEVEL** | −40 – 0 dB | −6 dB | Level of early reflections |
| **HI CUT (EARLY)** | 1 kHz – 20 kHz | 20 kHz | High cut on early reflections. 20 kHz is off |
| **SIZE** | 0.4 – 2 | 1 | Size of the space |
| **DECAY** | 0.2 – 20 s | 2 s | Reverb time |
| **PRE-DELAY** | 0 – 200 ms | 20 ms | Gap before the early reflections |
| **LATE DELAY** | 0 – 100 ms | 0 ms | Makes the tail enter later |
| **DIFFUSION** | 0 – 1 | 0.75 | Density of the tail |
| **CROSSOVER** | 500 Hz – 16 kHz | 5 kHz | Where high-frequency decay starts to shorten |
| **LOW × · HIGH ×** | 0.5 – 2 | 1.1 | Multiplier for low and high decay time. The range shown is for LOW. HIGH is 0.05–1 |
| **DEPTH · RATE** | 0 – 1 | 0.3 | Slight movement that hides metallic ringing. RATE is 0.05–3 Hz |
| **LO CUT** | 20 Hz – 1 kHz | 80 Hz | Low cut on the reverb |
| **HI CUT** | 1 kHz – 20 kHz | 12 kHz | High cut on the reverb |
| **WIDTH** | 0 – 1.5 | 1 | Stereo width. 0 is mono |
| **MIX** | 0 – 100 % | 30 % | Dry/wet balance. At 100 only the effect is heard |

- The ten SPACE buttons change only the early-reflection pattern. To change the whole reverb, use one of the 32 entries in **PRESET**.
- From top to bottom, the graphs show early reflections, the decay, and reverb time by frequency. Drag the points.
- If the vocal moves too far back, raise PRE-DELAY to 30–60 ms and LO CUT to about 200 Hz.

### STUDIO REVERB

A studio-style reverb with PLATE, HALL, ROOM and INVERSE algorithms. INVERSE cuts off suddenly or builds up instead of fading.

<img src="../img/plugin-sverb.webp" width="760" alt="STUDIO REVERB">

| Control | Range | Default | What it does |
|---|---|---|---|
| **IN LEVEL · OUT LEVEL** | 0 – 1 | 0.5 | Input and output level |
| **IN IMAGE · OUT IMAGE** | −90 – 90 | 45 | Stereo placement of input and output. 45 leaves it unchanged (OUT IMAGE is ±360) |
| **RVB TIME** | — | — | Reverb time, shown in seconds. It also depends on SIZE. In ROOM it is DECAY TIME |
| **REV TIME** | 140 – 720 ms | 406 ms | Length of INVERSE |
| **MID SLOPE · LOW SLOPE** | −64 – 63 | 32 | Slope of INVERSE. + builds up, − fades |
| **LOW TIME** | 0.2 – 4 x | 1 x | Multiplier for low decay time |
| **CROSSOVER** | 20 Hz – 20 kHz | 600 Hz | Upper limit of the low range |
| **HIGH FREQ · HIGH DAMP** | 0 – 24 dB | 12 dB | How much faster the highs fade |
| **PREDELAY** | 0 – 250 ms | 20 ms | Gap before the reverb |
| **SIZE** | 4 – 40 m | 20 m | Size of the space |
| **DIFFUSION** | 0 – 100 % | 70 % | Density |
| **BUILDUP** | 0 – 100 % | 50 % | How slowly the reverb builds |
| **DISPERSE** | 0 – 100 % | 15 % | Delays and spreads the start |
| **MODULATN · MODMOVE** | 0 – 100 % | 20 % | Movement in the tail |
| **LO CUT · HI CUT** | 0 – 24 dB | 0 dB | Reduces lows and highs of the output (G is the amount, F the frequency) |
| **REFLECTIONS** | 0 – 500 ms | 0 ms | Time of the left and right reflections. Their level is 0–1 |
| **ECHO** | 0 – 500 ms | 0 ms | Repeats, in PLATE only. FEED is ±100 % |
| **MIX** | 0 – 100 % | 100 % | Dry/wet balance. At 100 only the effect is heard |

- Only the knobs used by each algorithm are shown. Pressing an algorithm button loads its defaults but keeps MIX and the levels.
- MIX starts at 100. If you insert it directly on a channel, lower it first.
- 30 presets. Inverse - Gated Drums gives the 1980s gated snare.

### CONV REVERB

Applies reverb recorded in real spaces and from real hardware (impulse responses): concert halls, churches, studio rooms, plate and spring.

<img src="../img/plugin-convverb.webp" width="591" alt="CONV REVERB">

| Control | Range | Default | What it does |
|---|---|---|---|
| **MIX** | 0 – 100 % | 30 % | Dry/wet balance. At 100 only the effect is heard |
| **PRE-DELAY** | 0 – 250 ms | 0 ms | Gap before the reverb |
| **LENGTH** | 10 – 100 % | 100 % | Shortens the tail |
| **LOW CUT** | 20 Hz – 1 kHz | 20 Hz | Low cut on the reverb. 20 Hz is off |
| **HIGH CUT** | 1 kHz – 20 kHz | 20 kHz | High cut on the reverb. 20 kHz is off |
| **WIDTH** | 0 – 1.5 | 1 | Stereo width. 0 is mono |
| **INPUT** | stereo · mono | stereo | MONO sums left and right first |

- Choose a space from the list on the left. Entries marked **SYN** are synthesized, not recorded. You can also drag PRE and END on the picture.
- It adds no latency. **IR FILE MISSING** means the recording is not installed and a synthesized one is used instead.

### SURR REVERB

A reverb for a surround main. Each speaker gets a different tail for a wide sense of space. LFE is left alone.

<img src="../img/plugin-sreverb.webp" width="591" alt="SURR REVERB">

| Control | Range | Default | What it does |
|---|---|---|---|
| **CENTER LEVEL** | −40 – 6 dB | −6 dB | Reverb level in the center speaker |
| **REAR LEVEL** | −24 – 6 dB | 0 dB | Reverb level in the rear speakers |
| **DECAY (RT60)** | 0.2 – 20 s | 2 s | Reverb time |
| **MIX** | 0 – 100 % | 30 % | Dry/wet balance. At 100 only the effect is heard |

- The remaining knobs work as in REVERB HQ. If dialogue gets blurred, lower CENTER LEVEL.

### DELAY

Delays the sound by a set time. It does not mix in the dry sound or repeat. Use it for speaker alignment.

<img src="../img/plugin-delay.webp" width="591" alt="DELAY">

| Control | Range | Default | What it does |
|---|---|---|---|
| **DELAY** | 0 – 500 ms | 0 ms | Delay time. Left only when L/R SEPARATE is on |
| **L/R SEPARATE** | ON · OFF | OFF | Sets left and right separately |
| **DELAY R** | 0 – 500 ms | 0 ms | Delay of the right side |

- Sound takes about 2.9 ms per meter. A delay tower 20 m in front of main needs about 58 ms.
- For echo effects, use TAPE DELAY.

### TAPE DELAY

A vintage-style tape echo. Repeats get darker and waver slightly in pitch.

<img src="../img/plugin-tape.webp" width="591" alt="TAPE DELAY">

| Control | Range | Default | What it does |
|---|---|---|---|
| **TIME** | 1 – 2000 ms | 350 ms | Time between repeats |
| **FEEDBACK** | 0 – 110 % | 40 % | Amount of repeats |
| **MIX** | 0 – 100 % | 30 % | Dry/wet balance. At 100 only the effect is heard |
| **WOW · FLUTTER** | 0 – 100 % | 15 % | Slow and fast pitch wobble |
| **SATURATION** | 0 – 24 dB | 3 dB | Tape distortion |
| **LOW CUT** | 20 Hz – 2 kHz | 120 Hz | Low cut on the repeats |
| **HIGH CUT** | 1 kHz – 20 kHz | 5 kHz | High cut on the repeats |
| **PING-PONG** | ON · OFF | OFF | Repeats alternate left and right |

- Tap **TAP** in time to set the tempo, then choose a note length beside it.
- Above 100, FEEDBACK makes the echo grow. Go there only for effect.

## MODULATION · PITCH plugins

### CHORUS

Layers slightly late, slightly detuned copies for a thicker and wider sound. For guitars, keys and backing vocals.

<img src="../img/plugin-chorus.webp" width="591" alt="CHORUS">

| Control | Range | Default | What it does |
|---|---|---|---|
| **VOICES** | 2 – 4 | 3 | Number of copies |
| **DELAY** | 5 – 30 ms | 12 ms | Delay of the copies |
| **RATE** | 0.05 Hz – 5 Hz | 0.8 Hz | Speed of the movement |
| **DEPTH** | 0 – 100 % | 40 % | Amount of movement |
| **LFO SHAPE** | sine · triangle | sine | Shape of the movement |
| **STEREO SPREAD** | 0 – 100 % | 50 % | How far it spreads left and right |
| **FEEDBACK** | 0 – 50 % | 0 % | Amount fed back |
| **TONE (HIGH CUT)** | 1 kHz – 20 kHz | 12 kHz | High cut on the copies |
| **MIX** | 0 – 100 % | 50 % | Dry/wet balance. At 100 only the effect is heard |

- On the graph, the white point is DEPTH and RATE, the square is DELAY, and the blue R point is the stereo spread.
- Presets: Subtle double, Wide ensemble, Lush pad, Fast vibrato-ish.

### FLANGER

Moves a very short delay to make a sweeping, jet-like sound.

<img src="../img/plugin-flanger.webp" width="591" alt="FLANGER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **RATE** | 0.05 Hz – 10 Hz | 0.3 Hz | Speed of the sweep |
| **DEPTH** | 0 – 100 % | 60 % | Width of the sweep |
| **MANUAL (DELAY)** | 0.1 – 10 ms | 2 ms | Center delay time |
| **FEEDBACK** | −95 – 95 % | 50 % | Intensity. Negative values sound hollow |
| **STEREO PHASE** | 0 – 180 deg | 90 deg | Offset between left and right |
| **MIX** | 0 – 100 % | 50 % | Dry/wet balance. At 100 only the effect is heard |
| **LFO SHAPE** | sine · triangle | triangle | Shape of the movement |

- The effect is strongest at MIX 50. Presets: Classic sweep, Jet, Hollow (negative), Gentle stereo.

### PHASER

Shifts phase to make a soft swirling sound. For electric piano and guitar.

<img src="../img/plugin-phaser.webp" width="591" alt="PHASER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **RATE** | 0.05 Hz – 10 Hz | 0.5 Hz | Speed |
| **DEPTH** | 0 – 100 % | 60 % | Amount of movement |
| **CENTER** | 100 Hz – 5 kHz | 700 Hz | Center frequency |
| **FEEDBACK** | −95 – 95 % | 30 % | Intensity |
| **STAGES** | 2 · 4 · 6 · 8 · 12 | 4 | Number of stages. More is deeper |
| **STEREO PHASE** | 0 – 180 deg | 90 deg | Offset between left and right |
| **MIX** | 0 – 100 % | 50 % | Dry/wet balance. At 100 only the effect is heard |

- At MIX 100 only the phase-shifted sound remains and the effect almost disappears. Stay near 50.
- Presets: Slow 4-stage, Deep 8-stage, Resonant 12, Fast warble.

### TREMOLO / PAN

Moves the volume up and down in a cycle. With AUTO-PAN on, a stereo channel moves left and right instead.

<img src="../img/plugin-tremolo.webp" width="591" alt="TREMOLO / PAN">

| Control | Range | Default | What it does |
|---|---|---|---|
| **RATE** | 0.1 Hz – 20 Hz | 4 Hz | Speed |
| **DEPTH** | 0 – 100 % | 50 % | Amount |
| **LFO SHAPE** | sine · triangle · square | sine | square gives a chopped sound |
| **AUTO-PAN** | ON · OFF | OFF | Moves left and right |
| **STEREO PHASE** | 0 – 180 deg | 0 deg | Offset between left and right |

- Presets: Gentle, Choppy, Slow auto-pan, Stereo throb.

### PITCH SHIFTER

Changes pitch, for doubling, harmonies and octave effects.

<img src="../img/plugin-pitch.webp" width="591" alt="PITCH SHIFTER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **PITCH** | −12 – 12 st | 0 st | In semitones |
| **FINE** | −100 – 100 cent | 0 cent | In cents (100 cents = 1 semitone) |
| **WINDOW** | 10 – 100 ms | 40 ms | Longer is smoother with more latency, shorter is faster and rougher |
| **MIX** | 0 – 100 % | 100 % | Dry/wet balance. At 100 only the effect is heard |

- For vocal doubling, start with FINE ±5–15 and MIX 30–50. It suits single notes. Chords waver a little.
- At a WINDOW of 40 ms the sound is about 20–25 ms late. **slmix does not compensate for this delay on other channels.**

## FEEDBACK · ECHO · NOISE plugins

### FEEDBACK SUPP

Finds feedback by itself and cuts only that frequency with a narrow notch, up to eight at once.

<img src="../img/plugin-fbs.webp" width="591" alt="FEEDBACK SUPP">

| Control | Range | Default | What it does |
|---|---|---|---|
| **SENSITIVITY** | 6 – 30 dB | 15 dB | How far a peak must stand out. Lower is more sensitive |
| **PERSIST** | 30 – 2000 ms | 200 ms | How long it must last |
| **THRESHOLD** | −90 – −10 dBFS | −50 dBFS | Ignores sound below this |
| **NOTCH DEPTH** | −24 – −3 dB | −9 dB | Initial cut. It can deepen to twice this |
| **NOTCH Q** | 5 – 80 | 30 | Notch width. Higher is narrower |
| **MAX NOTCHES** | 1 – 8 | 8 | Number of notches |
| **DEEPEN RATE** | 0.5 – 60 dB/s | 6 dB/s | How fast notches deepen |
| **RELEASE RATE** | 0 – 20 dB/s | 1 dB/s | How fast notches release. 0 never releases |
| **FIXED NOTCHES** | 0 – 8 | 0 | How many of the first notches stay in place |

- On the graph, blue notches are fixed and orange ones move. **CLEAR NOTCHES** removes them all.
- To ring out before a show, set FIXED NOTCHES to about 4 and raise the microphone gain slowly so each ringing frequency is caught in turn. Then back off about 3 dB.
- A long steady tone, such as a synth or whistling, can be mistaken for feedback. On such channels raise PERSIST or leave the plugin out.

### ECHO CANCEL

In video meetings and calls, removes the far end's voice that travels from the speakers back into the microphone. Insert it on the microphone channel.

<img src="../img/plugin-aec.webp" width="591" alt="ECHO CANCEL">

| Control | Range | Default | What it does |
|---|---|---|---|
| **ECHO TAIL** | 50 – 400 ms | 200 ms | Length of echo it handles. Longer for larger rooms |
| **RESIDUAL SUPPRESSION** | −60 – 0 dB | −40 dB | Reduction of leftover echo while only the far end talks |
| **SUPPRESSION (DOUBLE TALK)** | −60 – 0 dB | −15 dB | Reduction while both sides talk |
| **NOISE REDUCTION** | ON · OFF | OFF | Reduces steady noise such as air conditioning |
| **NOISE SUPPRESSION** | −40 – 0 dB | −15 dB | Amount of noise reduction |

- Always set **KEY to the sound that goes to the speakers** (the far-end channel or its bus). Without it nothing is removed.
- Leave the far end's own voice out of the bus you send back to them (mix-minus). Latency: 2 ms. For stage feedback, use FEEDBACK SUPP.

### VOICESEP

Uses a trained neural network to keep the voice and reduce the backing. It runs trained models (one for 10 ms, one for 20 ms) inside the mixer and needs no internet connection. **It is experimental** and works only at 48 kHz.

<img src="../img/plugin-voicesep.webp" width="591" alt="VOICESEP">

| Control | Range | Default | What it does |
|---|---|---|---|
| **VOCAL ONLY** | 0 – 1 | 1 | 0 is the original, 1 is the separated voice |
| **MAX CUT** | −80 – 0 dB | −30 dB | Limit on how far the backing is cut. For better quality use −10 to −20 dB |
| **RELEASE** | 0 – 500 ms | 0 ms | Time to fade down when cutting |
| **STRENGTH** | 1 – 4 | 1.5 | How hard it cuts. Go toward 1 if the voice suffers |
| **AUTO MAKEUP** | ON · OFF | ON | Restores lost voice level |
| **LATENCY** | 10 ms · 20 ms | 10 ms | 20 ms is slightly cleaner, 10 ms is faster |

- **The trained models are for non-commercial use only.** Do not use this plugin on paid work ([LICENSE](../../LICENSE.md)).
- **STATE** at the bottom shows 1 when the trained model is working. At 0 the original passes through. Check that the sample rate is 48 kHz. If it is and STATE stays at 0, the model is not installed on that mixer, so contact your supplier.
- It uses a lot of CPU. Insert it only where needed and watch ENG %. For in-ear monitoring, use 10 ms.

## STEREO · METER · UTILITY plugins

### STEREO IMAGER

Changes stereo width separately for low, mid and high. It works only on stereo channels.

<img src="../img/plugin-imager.webp" width="591" alt="STEREO IMAGER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **LOW · MID · HIGH** | 0 – 200 % | 100 % | Width of each band. 0 is mono, 100 is unchanged |
| **200 Hz** | 40 Hz – 1 kHz | 200 Hz | Boundary between low and mid |
| **4.00 kHz** | 1 kHz – 12 kHz | 4 kHz | Boundary between mid and high |
| **OUTPUT** | −12 – 12 dB | 0 dB | Output level |

- On the picture, drag bands up and down and boundaries sideways. Making the lows mono tightens the subs.
- If **CORRELATION** stays on the − side, sound may vanish in mono, so reduce the width. Presets: Bass mono, Wide, Narrow, Mono.

### LOUDNESS

Measures loudness (LUFS) and true peak as used in broadcast and streaming. It does not change the sound.

<img src="../img/plugin-meter.webp" width="760" alt="LOUDNESS">

| Control | Range | Default | What it does |
|---|---|---|---|
| **PROGRAM LOUDNESS** | — | — | Average loudness since the start |
| **TRUE-PEAK MAX** | — | — | Highest peak so far |
| **LOUDNESS RANGE** | — | — | Difference between quiet and loud passages |
| **SHORT-TERM · MOMENTARY** | — | — | Loudness of the last 3 s and 0.4 s |
| **TARGET** | — | — | Target of −23, −18, −16 or −14 LUFS |

- Press **RESET** when the program starts and **PAUSE** during breaks.
- PROGRAM and RANGE accumulate **only while the window is open**.

### GAIN

Raises or lowers the level and flips polarity. Use it to match levels between inserts.

<img src="../img/plugin-gain.webp" width="591" alt="GAIN">

| Control | Range | Default | What it does |
|---|---|---|---|
| **GAIN** | −60 – 24 dB | 0 dB | Level |
| **INVERT** | ON · OFF | OFF | Polarity flip |

- It is the same plugin as the SDK example.

## SURROUND plugins

These appear only when main is LCR, 5.1 or 7.1. They work on all speakers at once, so **LINK** must be on for main. SURR REVERB is described [above](#surr-reverb).

### SURR COMP

Compresses all speakers of a surround main by the same amount, so the image stays steady.

<img src="../img/plugin-scomp.webp" width="760" alt="SURR COMP">

| Control | Range | Default | What it does |
|---|---|---|---|
| **LFE IN DETECTOR** | ON · OFF | OFF | When on, it also reacts to LFE level |

- The other knobs are the same as in COMPRESSOR.

### SURR LOUDNESS

Measures loudness and true peak of a surround main. The picture on the left shows the level in each speaker direction.

<img src="../img/plugin-smeter.webp" width="760" alt="SURR LOUDNESS">

- Readings and buttons are the same as in LOUDNESS.

## MEASUREMENT plugins

### ANALYZER

A measurement window for the channel: spectrum (RTA), transfer function between two signals, delay to a speaker, and sound level. It does not change the sound.

<img src="../img/plugin-analyzer.webp" width="620" alt="ANALYZER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **REFERENCE** | — | — | Channel to compare with. Without it only the RTA is shown |
| **DELAY** | 0 – 700 ms | 0 ms | Delay applied to the reference. **FIND** finds it |
| **AVERAGE** | fast · med · slow | med | Slower gives smoother lines |
| **WEIGHT** | — | — | A follows human hearing, Z is unweighted |
| **CAL REF · CAL** | — | — | Calibrates to dB SPL with a calibrator |

- Orange is magnitude, purple is phase and green is coherence. Where coherence is below 0.3 the result is unreliable and the lines break.
- The steps for measuring speakers are in [chapter 5](05-plugins.md#measuring-a-speaker-system). The picture above measures a bus with an EQ, using pink noise.

### SIGNAL GENERATOR

Produces test signals. Insert it on an empty input channel.

<img src="../img/plugin-siggen.webp" width="591" alt="SIGNAL GENERATOR">

| Control | Range | Default | What it does |
|---|---|---|---|
| **ON** | ON · OFF | OFF | Starts the sound |
| **SIGNAL** | pink · white · sine | pink | Pink noise, white noise or sine |
| **LEVEL RMS** | −80 – 0 dBFS | −20 dBFS | Level |
| **SINE FREQ** | 20 Hz – 20 kHz | 1 kHz | Sine frequency |
| **MODE** | replace · add | replace | replace takes over the input, add is mixed with it |

- It starts switched off. Lower LEVEL and check the routing before you turn it on.

### dB METER

A sound level meter for a measurement microphone channel. It does not change the sound.

<img src="../img/plugin-splmeter.webp" width="591" alt="dB METER">

| Control | Range | Default | What it does |
|---|---|---|---|
| **WEIGHT** | A · Z | A | A follows human hearing, Z is unweighted |
| **TIME** | fast · slow | slow | FAST averages over 0.125 s, SLOW over 1 s |
| **CAL REF** | 40 – 140 dB SPL | 94 dB SPL | Level of your calibrator, usually 94 |

- To calibrate, fit the calibrator to the microphone, turn it on, enter its level in CAL REF and press **CAL**. Readings are then in dB SPL. Repeat this if you change the microphone gain.
- **LEQ** is the average since RESET and **MAX** the highest value. For legally required measurements, use a certified meter.

[← Shortcuts and troubleshooting](13-reference.md) · [Contents](README.md) · [Next: Plugin Studio →](15-plugin-studio.md)
