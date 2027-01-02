# 15. Plugin Studio

[← Plugin reference](14-plugin-reference.md) · [Contents](README.md) · [Next: External control API →](16-control-api.md)

A Windows program for making your own plugins. In one window you describe the sound you want, wire blocks together or write C, lay out the panel, listen through your PC speakers, and send the result to the mixer. The compiler is included, so there is nothing else to install.

![The CODE view of Plugin Studio](../img/studio-code.webp)

Code is on the left. At the top right, **PREVIEW** shows the window as it will look on the mixer. Below it, **LISTEN** plays test sound. Build results are at the bottom.

## Downloading and starting

1. Download the Windows installer (`slmix-plugin-studio-<version>-setup.exe`, about 128 MB) from [Releases](https://github.com/jkjh8/slmix-release/releases).
2. Run the file to install it, then open **slmix Plugin Studio** from the Start menu. To update, install the new version over the old one. To remove it, use the app list in Windows Settings.
3. If Windows warns about an unknown publisher during installation, choose **More info → Run anyway**. Do this only for a file you downloaded from the Releases page above.

## A new plugin

![New project](../img/studio-welcome.webp)

1. Choose a template.
2. In **Type**, enter the id used on the device. Start with a lowercase letter and use only lowercase letters, digits and `_`, up to 32 characters. It must differ from every other plugin.
3. In **Name**, enter the name to show on screen, then press **CREATE…** and choose a folder.

| Template | What it is |
|---|---|
| **Blocks: empty** | Wire blocks on an empty board. No C needed |
| **Blocks: echo** · **auto-wah** · **ducker with logic** | Finished plugins made from blocks, to look into and change |
| **Blocks: beat chopper** | Chops the sound in time with the mixer tempo, with a wave picture and a note to type in |
| **4-band EQ** | Four-band EQ with a draggable graph and a free layout. A good place to start in C |
| **One-band filter** | One filter with a response graph and an output meter |
| **Gain** | The shortest example: gain and polarity |
| **Code panel** | You draw the whole window yourself in HTML and JavaScript |
| **Modulation delay** | Echo, chorus and tape wobble |
| **Granular cloud** | Cuts the sound into grains and scatters them |
| **Spectral freeze** | Holds the sound of this moment |
| **Shimmer reverb** | A reverb whose tail climbs by an octave or a fifth |
| **Auto-wah filter** | A filter that opens with your playing |
| **Drive** | From warmth to rough fuzz |
| **Side-chain ducker** | Lowers the music while a voice (KEY) speaks |
| **Vocoder** | A synthesizer that talks with your voice |

A project is one folder. `<type>.c` is the audio processing (`<type>.patch.json` for blocks), `<type>.ui.json` is the panel, and `build` holds the results. Next time, open it with **OPEN A PLUG-IN…** or from the recent list.

## Saying what you want (IDEA)

![The IDEA view](../img/studio-idea.webp)

Describe the sound in your own words. The AI wires the blocks (or writes the C code, if the project is in C) and draws the panel. When a build fails, it reads the error and fixes it. Only results that pass reach the preview on the right.

1. On the start screen, fill in **Or just say what it should do** and press **CREATE…**. In an open project, write in the **IDEA** tab and press **MAKE IT**. Any language works.
2. The first time, the **AI FOR IDEAS** window opens. Choose an AI service and enter your key. Pick a model with **LIST**, check it with **TEST**, then press **SAVE**.
3. Play sound on the right and keep talking: "a bit darker", "two knobs only", "make it look like a vintage tape machine".

- **VERSIONS**: every result is kept, up to 30. Click one to go back to it. Changes you made by hand are kept as a version the next time you ask.
- **STOP** ends the work. Whatever passed until then stays.
- The result is an ordinary project. Carry on by hand in PATCH and PANEL. Files change only when you press **SAVE** or **BUILD**.

> **Caution** Your words, this plugin's blocks, code and panel, and the measurements go to the AI service you chose. Sound is never sent. The service bills your own account. The AI measures but cannot hear, so let your ears decide.

The key is stored locked on this PC only, and the screen shows just its last four characters. To work without the internet, choose **Other** and enter the address of an AI server on your own PC or network.

## Building from blocks (PATCH)

![The PATCH view](../img/studio-patch.webp)

Templates marked **NO C** open in the PATCH tab. Drag blocks in from the list on the left and connect them with wires.

### Wiring

- Drag from a dot on the right of one block to a dot on the left of another. To disconnect, pull the wire off its dot and drop it on empty space.
- Drop a block on a wire to insert it there.
- There are three kinds of wire, and you connect like to like. If two dots do not fit, Studio says why and which block to put between them.

| Wire | What it carries |
|---|---|
| **sound**, orange | Audio |
| **value**, blue | A moving number: an LFO, a level, a calculation. Can also drive a knob |
| **logic**, green | On or off: compare, and, or, wait, button. Can also drive a knob |

- The diamonds on the left of a block are its knobs. Wire a value to one and it moves the knob. Click the wire to set its range and curve below.
- The diamond next to the block's name is its on switch. A logic wire there turns the block on and off without a click.
- A dashed wire goes back to an earlier block. It arrives one sample later.
- While sound is playing, wires light up and show their current value.

Drag a knob on a block to turn it, and double-click it for the default. Changes build by themselves and you hear them at once. Press **SAVE** to keep them in the file.

### Putting controls on the panel

1. Click a block. Its knobs and outputs appear as buttons below.
2. Press one, such as **+ Time**, and it becomes a knob in the mixer's window. Those marked **▮** become meters. Press again to remove it.
3. **+ ANOTHER KNOB** connects one panel knob to several block knobs. Each line has its own **at start**, **at end** and **Curve**. Swap the two values to make it move the other way.

Select a block and the linked parts of the panel get a blue outline. Click a part in the preview and its block lights up. The **BLOCKS** list in the PANEL tab holds everything not on the panel yet. You can drag from there too.

Only knobs on the panel are stored in scenes and can be moved by external control. The limits are 64 knobs and 16 meters.

### Tempo, sound files and graphs

![A plugin that follows the tempo](../img/studio-beat.webp)

| Block | What it does |
|---|---|
| **Tempo** | Follows the mixer tempo. Gives a signal on every note and the length of the note in milliseconds. Wire the length to the **Time** of an echo for an echo in time |
| **Sample** | Plays a sound file when **Play** turns on |
| **Wavetable** | Plays notes with a sound file as the waveform |
| **Scope** · **Spectrum** | Draw the wave and the spectrum on the mixer screen |

- To choose a sound file, click the block and press **ADD…**. It becomes a WAV in the project and is sent to the mixer with the plugin. Each file can be up to 2.9 MB (about 15 seconds in stereo). Anything longer is cut at the end.
- **Scope** and **Spectrum** appear on the panel after you click the block and press **+ ∿**. Up to four graphs fit in one plugin.
- A plugin that uses the tempo shows a **TEMPO** row at the top of the preview. Use the **PLAYER** button to hear it with the mixer's player running and stopped.

### The code inside a block

![Block code](../img/studio-block.webp)

Double-click a block to open its JavaScript. Changing a built-in block makes your own copy, and the original stays as it is. **HELP** lists everything you can use. Mistakes show below as you type. **‹ BLOCKS** takes you back.

**+ NEW** makes an empty block: **Sound** for audio, **Value or logic** for numbers and switches, **C (expert)** for C. A C block has no safety net.

### Groups and reuse

- Select several blocks and press **GROUP** (Ctrl+G) to make them one. Double-click it to go inside, and **UNGROUP** to undo it.
- **SAVE TO MY BLOCKS** makes a block available to other plugins, under **MY BLOCKS**.
- Drag on empty space to select several. Ctrl+C · V · D, Delete and Ctrl+Z · Y work. The wheel moves the view, Ctrl+wheel zooms, and **FIT** (F) shows everything.

The **CODE** tab shows the C made from the blocks. It is read-only.

## Writing the processing (CODE)

A plugin is a single C file. You mostly edit three places.

| Place | What it does |
|---|---|
| Parameter table | Id, name, unit, range and default of each knob. Add one here and it becomes available to the panel |
| **+ PARAMETER** | Fill in a form and the parameter line is added to the code |
| `design` | Turns knob values into coefficients. Do heavy calculation here |
| `process` | Processes the audio. Called every 1 ms |

Rules for `apply` and `process`:

- Do not allocate memory, touch files, take locks or call `printf`. If this code runs late, **audio drops out on the whole mixer.**
- When a value changes, move to it over 5–10 ms. An instant change clicks.
- Signals above 1.0 do arrive. Process them as they are, without clipping.
- If your plugin adds latency, report it so that the mixer can align other channels.

Delays, LFOs, filters, saturation and other building blocks are in `aoip_fx_kit.h`. Use them instead of writing your own.

All rules and functions are described in the guide from **SETUP → PLUGINS → DOWNLOAD GUIDE**.

## Building and listening

1. Press **BUILD** (Ctrl+B). The first build takes tens of seconds, later ones about a second.
2. Errors appear in **BUILD** at the bottom. Click one to jump to that line.
3. **check passed** means the test passed too. It feeds in extreme and random knob values, silence and loud sound, and looks for invalid output and memory errors. The numbers beside it are the time needed for one 1 ms block, and **busiest** is the longest one.
4. In **LISTEN**, choose **SINE**, **PINK NOISE**, **FILE** or **MIC** and press **PLAY**.
5. Turn the knobs in PREVIEW while you listen. Compare with **BYPASS**, and clear leftover tails with **RESET**.

**48 k** and **96 k** are sample rates. Try both. Use headphones with **MIC**, because speakers will feed back.

| Button | What it does |
|---|---|
| **A** · **B** · **COPY** | Switches between two sets of knob values. COPY copies the current set to the other side |
| **RANDOM** | Turns the knobs at random. Output and mix stay where they are |
| **SAVE PRESET** | Stores the current values in the plugin as a preset. It appears under **PRESET** on the mixer |
| **SPECTRUM** · **WAVE** | A picture of the sound before (gray) and after (orange) |
| **KEY** | A sound file for the side-chain. Shown only for plugins that take a key |
| **SAVE WAV** | Saves the processed sound, with the current knob values, as a WAV file |
| **LARGE** | Shows the preview at tablet size |

With **FILE**, drag across the waveform to loop a part. Double-click to return to the whole file.

The **PLUG-IN** tab at the bottom lists the parameters, meters and latency.

## Designing the panel (PANEL)

![The PANEL editor](../img/studio-panel.webp)

There are three ways to do it.

- **FREE LAYOUT**: drag items onto a grid. This is the usual choice.
- **SECTIONS**: stack groups from top to bottom. The simplest.
- **CODE PANEL**: write the whole window in HTML.

In FREE LAYOUT, drag items from the list on the left onto the grid.

| List | What it holds |
|---|---|
| **PARAMETERS** | Knobs, faders, buttons and selectors |
| **METERS** | Meter bars |
| **CONTROLS** | Controls that are not connected yet: **Knob**, horizontal and vertical **Slider**, **Number**, three kinds of **Button** (on/off switches with each press, hold is on while pressed, set jumps to one value), **Button row** to pick one of several, **XY pad**, **Step bars** |
| **DISPLAYS** | Displays that are not connected yet: horizontal and vertical **LED**, **Needle**, **Round**, **Bar**, and **Text** |
| **ELEMENTS** | **Frame** border, **Graph** response curve, **Motion** moving picture, **Note** box |
| **CODE WIDGETS** | EQ curve, compressor curve, meter history and a blank one. You can edit their JavaScript |
| **PICTURES** | Backgrounds, logos and knob pictures. Up to 2 MB each and 16 MB in total. Large photos are made smaller for you |
| **LAYERS** | Front-to-back order, with a lock and a hide-while-editing switch |

- **PLACE ALL** places every parameter and meter that is not on the panel yet.
- Click an item to see its settings below the grid. **Looks like** turns it into a knob, fader, slider or button.
- Shift-click, or drag from an empty spot, to select several. Move them together and line them up with **ALIGN**.
- Arrow keys move an item and Shift+arrows resize it. Ctrl+C, V and D copy, paste and duplicate. Ctrl+Z and Y undo and redo.
- Red means two items overlap. To overlap on purpose, turn on **Free**. The item leaves the grid and can go anywhere.
- The strip at the top sets the **THEME**, the **ACCENT** and **GROUND** colors, **TABS** for several pages, and **+ FONT…** for a font file.

![Panels made with themes and the new parts](../img/studio-themes.webp)

### Shape and color (STYLE)

Change the shape, corners, border, shadow, glow, colors and text size. A button has separate settings for **OFF**, **ON**, **PRESSED** and **HOVER**. A yellow note warns you when the text is too close to its background color. **SAVE AS STYLE** keeps the look, and other items can use it through **My style**.

### Designing first, connecting later

1. Build the panel from the parts in **CONTROLS** and **DISPLAYS**. A part that is not connected has a yellow border and says **not connected**.
2. Drag a name from **PARAMETERS**, **METERS** or **BLOCKS** onto a part.
3. Drop it when the part gets a green border and says **CONNECT**.

| While dragging | Parts that accept the value |
|---|---|
| No key | Text, meters, controls and any part that is not connected |
| Hold Ctrl | Pictures, frames and Motion as well |
| Hold Shift | None. A new part is placed on top |

- A meter connected to a slider or knob turns that part into a display. A meter is the level of the sound, so it cannot be turned. If the part already controls something, hold Ctrl while you drop.
- Connect a parameter to a picture and you can drag the picture to change the value. Connect a meter and its brightness follows the level.
- If the two do not fit, the part gets a red border and says **NOT HERE**, with the reason below the grid.
- You can also click the part and choose below the grid: **Controls** for controls and pictures, **Shows** for meters, **Show value** for text, **Follows** for Motion.
- **DISCONNECT** takes the value off. The part stays where it is. Select several parts to disconnect them together.
- Press **NOT CONNECTED** at the top to step through the parts that are waiting. They do not appear in the preview or on the mixer.

> **Note** A meter that shows a knob's value needs the new mixer version too.

### Using the panel of another plug-in

Press **USE ANOTHER PANEL…** and pick the `.ui.json` or `.c` file of another project. Its pictures and fonts come with it. Parameters and meters with the same names are connected right away. The other parts wait for you to drop a value on them. This replaces the current panel, so press **UNDO** to get it back.

### Changing labels

Click the part and type in **Label**. A button row shows its label above the buttons, and the fields next to it rename each button. If a button has a **Text** under **STYLE**, that text is shown instead of the label.

### Live values in text

Write `{time:u}` in a text and it shows the current value of that knob with its unit. You can also pick it from **Show value**. **+ STATE TEXT** shows other words and colors when a condition is met, such as red text while the level is being reduced.

### Your own pictures

Drop or paste a picture onto the panel and it is placed freely.

- Choose a parameter in **Controls** to make the picture a knob or a button. Transparent areas do not respond to clicks.
- **+ REACT** makes it turn, move, grow or light up with a knob or with the sound. It can also swap pictures or play a film strip.
- **SHOW WHEN** shows an item only when a condition is met. It works for every kind of item.

### Moving pictures

**Motion** moves with the sound. Choose waves, particles, orbit or rings, then the meter or knob it follows, its color, speed and number.

**TRY ANOTHER LOOK** changes the arrangement, theme and knob style all at once. Press **UNDO** if you preferred the old one.

### Other settings

- **Note** is a box to type in on the mixer. The text is saved with the channel and in scenes.
- **COLUMNS** sets the number of grid columns.
- Code in **CODE WIDGETS** and **CODE PANEL** runs in isolation. It cannot reach the network or the rest of the mixer screen.

The **JSON** tab lets you edit the same layout as text.

## Sending it to the mixer

1. Press **SEND TO DEVICE**.
2. Enter the mixer's address in **Device address**. If login is on, enter an administrator account and password too.
3. While you are still testing, leave **Still an experiment** on. The mixer shows **EXP** in its list and window. Turn it off and send again when the plugin is ready.
4. Press **SEND**. Pictures, fonts and sound files are sent too. The mixer checks the plugin again and adds it to the list.
5. Choose it in a channel insert.

When you change the plugin and send it again, channels already using it switch to the new version and keep their settings. The engine does not restart.

> **Caution** Plugins run inside the engine. Even after passing the check, faulty code can stop the mixer. Send only finished, tested plugins to a mixer used for shows.

## Without Studio

- **Uploading a file**: upload the `.so` from the `build` folder with **SETUP → PLUGINS → UPLOAD PLUGIN**. To replace an existing one, turn on **REPLACE SAME FILE**.
- **Building on Linux**: **DOWNLOAD SDK** gives you headers, an example and the checking tool. Build with `make` and check with `make check`.

## When something goes wrong

- **The AI does not answer**: press the AI name at the bottom of IDEA and run **TEST**. Check the key, your balance and the internet connection.
- **The AI keeps failing**: it stops by itself after six failures in a row. Ask for one thing at a time, or choose a larger model.
- **A wire will not connect**: the two kinds differ. Put the block named in the message between them. To move a knob with sound, go through **Level**.
- **A block goes quiet and comes back**: its numbers grew without end and only that block was restarted. Lower the feedback.
- **A knob is missing from the panel**: press **BUILD** after adding the parameter, then drag it in under PANEL.
- **Sending fails**: check the address, the password and that both are on the same network. The account must be an administrator.
- **SHOW LOCK is on**: the mixer is locked for a show and does not take plugins. Turn the lock off and send again.
- **New parts appear as plain knobs on the mixer**: the mixer runs an older version. Update it.
- **The mixer refuses a plugin that uses the tempo or sound files**: the mixer runs an older version. Update it.
- **The Sample block is silent**: check that a sound file is chosen and that a logic wire goes into **Play**.
- **The mixer rejects it**: read the reason in **BUILD**. Common ones are invalid values (NaN) and a **Type** that is already taken.
- **ENG % jumps when you insert it**: processing takes too long. Move heavy calculation to `design`.

[← Plugin reference](14-plugin-reference.md) · [Contents](README.md) · [Next: External control API →](16-control-api.md)
