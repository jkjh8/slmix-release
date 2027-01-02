# 17. Mixing without any equipment (virtual rehearsal)

[← External control API](16-control-api.md) · [Contents](README.md)

You can practise mixing with no microphones, no stagebox and no AES67 devices. Multitrack files play into the channels and you listen in the browser. EQ, dynamics, inserts, sends, faders and scenes behave exactly as they do in a show, so this is a good way to learn the mixer or to prepare a mix in advance.

![The console while mixing recorded files](../img/rehearsal-console.webp)

## What you need

| Item | Notes |
|---|---|
| A PC with slmix installed | The requirements are the same as in [chapter 1](01-install.md#what-you-need). Keep the network cable plugged in |
| A device with a browser | A PC or tablet. Plug your headphones into this one |
| Multitrack files | One WAV, FLAC or MP3 file per instrument |

Microphones, a stagebox, AES67 speakers and an audio interface are not needed. A red **PTP UNLOCKED** in the top bar is fine. PTP is only needed to send and receive audio over AES67. File playback and browser listening work without it.

### Getting multitrack files

- **Recorded with slmix**: record a show or rehearsal in **MULTITRACK** mode. Set **SOURCE** to **RAW INPUT**. This is the sound before trim and EQ, so you can mix it again from the start ([chapter 8](08-recording.md#recording)). On the same mixer there is nothing to upload, so go straight to [step 2](#2-connect-the-files-to-channels).
- **Exported from a DAW**: export one file per track, all starting at the beginning of the song. Files that start at different points will play out of time.

Good file names save work.

- Start with a number. `01_Kick`, `02_Snare` and so on line up in channel order.
- If a stereo track is split into two files, only the final `_L` and `_R` should differ. `05_Keys_L` and `05_Keys_R` pair automatically. `05_Keys_L` and `06_Keys_R` do not, because the numbers differ.

## 1. Upload the files

![A session with uploaded files](../img/rehearsal-upload.webp)

1. Open **RECORDER → SESSIONS · PLAYBACK**.
2. Press **+ NEW SESSION**, type a name and press **CREATE**.
3. Press **UPLOAD…** in the row of the new session and select all the files at once. Unpack a ZIP first.
4. Wait until every row shows `OK`. Files are converted to the mixer's sample rate.

> **Caution** Audio and PTP may drop out while files upload, including on other AES67 devices on the network. Do not do this on a mixer or network that is in use for a show.

## 2. Connect the files to channels

![Lanes connected to channels](../img/rehearsal-lanes.webp)

1. Press **PLAY** in the session's row. The session opens in **MULTITRACK PLAYBACK** at the top. It does not start playing yet.
2. Press **AUTO**. The lanes connect to the inputs in order, starting at 1. To start elsewhere, change **MAP 1:1 FROM IN** first. A session recorded on this mixer is already connected to the channels it came from, so skip this step.
3. If a stereo lane shows `Mono channel — plays L only`, press **ST** in that row to make the channel stereo.
4. Press **ALL PLAY**. The channels now take their sound from the files instead of their input ports.
5. Turn on **LOOP** and press **▶ PLAY**.

**MULTITRACK** appears in the top bar. Use it to play and pause from any page.

## 3. Listen

1. Open **CONSOLE**. The connected channels show **▶ PLAY** and their meters move.
2. Turn on **MAIN** on each channel. It is off at first, and main stays silent until you turn it on.
3. Press **LISTEN** in the top bar. You hear the mix in the headphones of the device you are using.

You do not need to patch any outputs. **LISTEN** carries the monitor signal, so turning on **SOLO** lets you hear that channel alone.

Sound in the browser is about 0.2–0.5 seconds late. It is normal to hear a fader move a moment after you make it.

## 4. Mix

There is no fixed order. If you are new to mixing, try this.

1. **Levels**: leave the faders near 0 and set the channel meters with **TRIM**. Turn down any strip that flashes red.
2. **Balance**: pull all the faders down, then bring them up one at a time, starting with kick, bass and vocal.
3. **EQ**: use **SOLO** to hear one channel and cut low end it does not need and frequencies that sound muddy. Then release **SOLO** and check it in the full mix ([chapter 3](03-channels.md#eq)).
4. **Dynamics**: use **COMP** on the vocal and bass to even out their level ([chapter 3](03-channels.md#gate-and-compressor)).
5. **Reverb**: insert a reverb on an EFX bus and feed it from the channels' **SENDS** ([chapter 4](04-buses-main.md), [chapter 5](05-plugins.md)).
6. **Monitor mixes**: build mixes for the performers on AUX buses. This is also a good time to try the [personal mixer](06-monitor.md#personal-mixer-on-a-phone) on a phone.

To work on a difficult passage, click the progress bar in **MULTITRACK PLAYBACK** to jump back to it.

## 5. Save it and take it to the venue

1. In the scene window, type a name and press **STORE SCENE**. You can store one scene per song and practise stepping through them with **GO** ([chapter 7](07-scenes.md)).
2. In **RECORDER → SESSIONS · PLAYBACK**, press **ALL LIVE**. The channels return to their real inputs. Your mix settings stay.
3. Save the show in the **SHOWS** tab of the scene window. To move it to another mixer, download it with **EXPORT** and load it there with **IMPORT…**.
4. At the venue, set the input patch and start again from **TRIM** for each microphone. Files and real microphones have different levels.

> **Caution** Always press **ALL LIVE** before a show. A channel left on **PLAY** does not receive its microphone.

## Good to know

- Pressing **REC** during playback stops playback and returns every channel to LIVE. This means you cannot record the virtual rehearsal mix to a file on the same mixer.
- Channels show the file names during playback. **ALL LIVE** brings back their own names.
- Feedback and the acoustics of the room do not show up here. Set speaker EQ and deal with feedback at the venue.

## If you hear nothing

| Symptom | Check |
|---|---|
| Channel meters do not move | Is **MULTITRACK** in the top bar playing, and do the channels show **▶ PLAY**? If not, press **ALL PLAY** |
| Channels move but the main meter does not | **MAIN**, **MUTE** and the fader on the channels |
| Main moves but you hear nothing | Is **LISTEN** on and showing a delay in ms? Check the device volume, the monitor level and **DIM** |
| You hear only one channel | Press **SOLO** in the top bar to release them all |
| A stereo track plays on one side only | **ST** in its lane |
| **ENG** is not green | Is a cable plugged into the **AES67 PRIMARY** port in **SETUP → NETWORK**, and does it have an IP address? The engine does not start without one |

[← External control API](16-control-api.md) · [Contents](README.md)
