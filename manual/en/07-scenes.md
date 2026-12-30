# 7. Scenes and shows

[← Monitoring, talkback and listening](06-monitor.md) · [Contents](README.md) · [Next: Recording and playback →](08-recording.md)

- A **scene** is a snapshot of faders, mutes, pans, sends, EQ, dynamics and inserts. Make one for each song or cue. It does not contain patching or the channel layout.
- A **show** is the whole mixer setup together with all its scenes. Make one for each event or venue.

## The scenes window

<img src="../img/scenes.webp" alt="Scenes window" width="560">

Click the scene **number** in the top bar to open it. Clicking the name shows a list to select from.

| To do this | Do this |
|---|---|
| Store a new scene | Type a name and press **STORE SCENE** |
| Overwrite | **UPDATE** in its row |
| Select | ◀ ▶. This selects without recalling |
| Recall | **GO**. With nothing selected it recalls the next scene |
| Take back a recall | **UNDO** |
| Save or open a show | The **SHOWS** tab |

If you change something after a recall, **EDITED** appears. Changes are not stored automatically. Press **UPDATE** to keep them.

## Editing scenes

![Scene editor](../img/scene-editor.webp)

Press **EDIT** in the title bar of the scenes window.

- **VALUES (EDIT WITHOUT RECALL)** changes values inside a scene without touching the sound. Cells that differ from the console are orange.
- **INFO · SCOPE · CONTROL** has the name, number, note, fade time, scope, external control and timecode cue.
- The lock prevents overwriting. ⏭ skips the scene when you step with GO.
- **PASTE…** copies part of one scene into others.
- **RENUMBER** numbers the scenes again.

### Fades

With a fade time, faders, sends, pans and VCAs move over that time. Mutes, EQ, dynamics and inserts change at the moment of recall.

### Scope and SAFE

- **SCOPE** sets which channels and items this scene changes.
- **SAFE** on a channel protects it from every scene. Use it for channels you run by hand, such as the host's microphone.

### DEFAULT

Returns all values to their starting state. Patching and plugins stay.

> **Caution** DEFAULT moves faders to 0 dB and turns off every MAIN assignment.

## Recalling with timecode

Choose the source under **TIMECODE** at the lower left of the scene editor.

- **LTC**: choose the input port that carries the timecode signal. The frame rate is detected automatically.
- **MTC**: first add a MIDI controller in **SETUP → CONTROL**.

Enter a time as the scene's **TIMECODE CUE** and turn on **CHASE**. The scene is recalled at that time. If the timecode jumps by more than two seconds, nothing is recalled.

## Recalling from other equipment

Give a scene a **CODE** (such as `OPENING`) or a MIDI message, and external controllers can recall it ([chapter 10](10-control.md)).

## User keys

<img src="../img/user-keys.webp" alt="User keys" width="480">

Sixteen buttons for the actions you use most. Open **USER KEYS** in the monitor section, press **EDIT**, click a cell, and choose a function, name and color. Functions include scene GO, mutes, mute groups, talkback, recording and BGM playback.

## Moving a show

In the **SHOWS** tab, **EXPORT** downloads a file and **IMPORT** loads it on another mixer. Exporting before and after an event also gives you a backup.

[← Monitoring, talkback and listening](06-monitor.md) · [Contents](README.md) · [Next: Recording and playback →](08-recording.md)
