# 15. Plugin Studio

[← Plugin reference](14-plugin-reference.md) · [Contents](README.md) · [Next: External control API →](16-control-api.md)

A Windows program for making your own plugins. In one window you write the audio processing in C, lay out the panel, listen through your PC speakers, and send the result to the mixer. The compiler is included, so there is nothing else to install.

![The CODE view of Plugin Studio](../img/studio-code.webp)

Code is on the left. At the top right, **PREVIEW** shows the window as it will look on the mixer. Below it, **LISTEN** plays test sound. Build results are at the bottom.

## Downloading and starting

1. On the mixer, open **SETUP → PLUGINS** and press **PLUGIN STUDIO** to download a zip (about 180 MB). Mixers installed from the USB stick do not include it yet, so the button is hidden.
2. Unzip it and run `slmix Plugin Studio.exe`.
3. If Windows warns about an unknown publisher, choose **More info → Run anyway**. Do this only for a file you downloaded from your own mixer.

## A new plugin

![New project](../img/studio-welcome.webp)

1. Choose a template.
2. In **Type**, enter the id used on the device. Start with a lowercase letter and use only lowercase letters, digits and `_`, up to 32 characters. It must differ from every other plugin.
3. In **Name**, enter the name to show on screen, then press **CREATE…** and choose a folder.

| Template | What it is |
|---|---|
| **4-band EQ** | Four-band EQ with a draggable graph and a free layout. A good place to start |
| **One-band filter** | One filter with a response graph and an output meter |
| **Gain** | The shortest example: gain and polarity |
| **Code panel** | You draw the whole window yourself in HTML and JavaScript |

A project is one folder. `<type>.c` is the audio processing, `<type>.ui.json` is the panel, and `build` holds the results. Next time, open it with **OPEN A .C FILE…** or from the recent list.

## Writing the processing (CODE)

A plugin is a single C file. You mostly edit three places.

| Place | What it does |
|---|---|
| Parameter table | Id, name, unit, range and default of each knob. Add one here and it becomes available to the panel |
| `design` | Turns knob values into coefficients. Do heavy calculation here |
| `process` | Processes the audio. Called every 1 ms |

Rules for `apply` and `process`:

- Do not allocate memory, touch files, take locks or call `printf`. If this code runs late, **audio drops out on the whole mixer.**
- When a value changes, move to it over 5–10 ms. An instant change clicks.
- Signals above 1.0 do arrive. Process them as they are, without clipping.
- If your plugin adds latency, report it so that the mixer can align other channels.

All rules and functions are described in the guide from **SETUP → PLUGINS → DOWNLOAD GUIDE**.

## Building and listening

1. Press **BUILD** (Ctrl+B). The first build takes tens of seconds, later ones about a second.
2. Errors appear in **BUILD** at the bottom. Click one to jump to that line.
3. **check passed** means the test passed too. It feeds in extreme knob values, silence and loud sound, and looks for invalid output. The numbers beside it are the time needed for one 1 ms block.
4. In **LISTEN**, choose **SINE**, **PINK NOISE**, **FILE** or **MIC** and press **PLAY**.
5. Turn the knobs in PREVIEW while you listen. Compare with **BYPASS**, and return to the defaults with **RESET**.

**48 k** and **96 k** are sample rates. Try both. Use headphones with **MIC**, because speakers will feed back.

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
| **ELEMENTS** | **Graph** response curve, **Text** label, **Frame** border |
| **CODE WIDGETS** | EQ curve, compressor curve, meter history and a blank one. You can edit their JavaScript |
| **PICTURES** | Backgrounds or logos, up to 400 KB each |

- Click an item to change its label, knob or fader style, and size below the grid. **DUPLICATE** copies it and **REMOVE** deletes it.
- Arrow keys move an item and Shift+arrows resize it. Red means two items overlap.
- **COLUMNS** sets the number of grid columns and **ACCENT** the highlight color.
- Code in **CODE WIDGETS** and **CODE PANEL** runs in isolation. It cannot reach the network or the rest of the mixer screen.

The **JSON** tab lets you edit the same layout as text.

## Sending it to the mixer

1. Press **SEND TO DEVICE**.
2. Enter the mixer's address in **Device address**. If login is on, enter an administrator account and password too.
3. Press **SEND**. The mixer checks the plugin again and adds it to the list.
4. Choose it in a channel insert.

When you change the plugin and send it again, channels already using it switch to the new version and keep their settings. The engine does not restart.

> **Caution** Plugins run inside the engine. Even after passing the check, faulty code can stop the mixer. Send only finished, tested plugins to a mixer used for shows.

## Without Studio

- **Uploading a file**: upload the `.so` from the `build` folder with **SETUP → PLUGINS → UPLOAD PLUGIN**. To replace an existing one, turn on **REPLACE SAME FILE**.
- **Building on Linux**: **DOWNLOAD SDK** gives you headers, an example and the checking tool. Build with `make` and check with `make check`.

## When something goes wrong

- **A knob is missing from the panel**: press **BUILD** after adding the parameter, then drag it in under PANEL.
- **Sending fails**: check the address, the password and that both are on the same network. The account must be an administrator.
- **The mixer rejects it**: read the reason in **BUILD**. Common ones are invalid values (NaN) and a **Type** that is already taken.
- **ENG % jumps when you insert it**: processing takes too long. Move heavy calculation to `design`.

[← Plugin reference](14-plugin-reference.md) · [Contents](README.md) · [Next: External control API →](16-control-api.md)
