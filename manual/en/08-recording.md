# 8. Recording and playback

[← Scenes and shows](07-scenes.md) · [Contents](README.md) · [Next: Patching, AES67, PTP and network →](09-network.md)

The **RECORDER** page has the tabs **RECORD**, **SESSIONS · PLAYBACK** and **BGM PLAYER**.

## Recording

![RECORD tab](../img/rec-rec.webp)

1. Choose **MODE**. **MASTER** records main to one file. **MULTITRACK** records each channel separately.
2. For multitrack, choose **SOURCE**. **DIRECT OUT** is each channel's direct signal, **RAW INPUT** is the untouched signal at the input port.
3. Choose the channels to record. They show a red dot on their strips.
4. Press **REC**. You can also start and stop with **REC** in the top bar.

Files are 32-bit float WAV, one mono file per channel. A stereo channel becomes two files, `_L` and `_R`. Each file carries its start time, so a DAW can place it at its original position.

Free disk space is shown at the upper right. One track at 48 kHz takes about 0.7 GB per hour.

## Multitrack playback and virtual soundcheck

![SESSIONS tab](../img/rec-sess.webp)

Play a recorded session in place of the channel inputs and set up a mix without the performers. For a full walkthrough, from preparing files to listening, see [chapter 17](17-virtual-rehearsal.md).

1. Open a session in the **SESSIONS** list.
2. Choose a channel for each lane. **AUTO** assigns them in order.
3. Press **ALL PLAY** and the channels take the recorded sound. EQ, sends and faders work as usual.
4. Press **PLAY**. **LOOP** repeats.
5. When you finish, always press **ALL LIVE** to return to the real inputs.

- **ZIP** downloads a session. **UPLOAD…** accepts WAV files made elsewhere.
- Starting a recording stops playback and returns every channel to LIVE.

> **Caution** Audio and PTP may drop out while files upload or download, on this mixer and on other AES67 devices on the network. **FAST UPLOAD** stops all audio while it converts. Do not transfer files during a show.

## BGM

![BGM PLAYER tab](../img/rec-bgm.webp)

Two decks play background music. You can upload WAV, FLAC and MP3 files.

1. Upload files with **UPLOAD…**.
2. Load one onto a deck with **→ 1** or **→ 2**.
3. Press ▶.

- **+ NEW** creates a playlist. You choose whether it moves on to the next track.
- Each deck has its own repeat buttons, in the PLAYBACK window and on the BGM PLAYER tab. Press a lit button again to turn it off.
  - **LOOP 1** repeats the current track.
  - **LOOP ALL** goes back to the first track after the last one in the playlist. It needs a playlist on the deck.
- The decks appear as channels in the **BGM** layer, with fader, EQ and sends like any other channel. Their **MAIN** must be on to reach main.
- **PLAYBACK** in the top bar opens a small player that stays open on every page.
- **SPLIT** in its title bar shows BGM 1 and BGM 2 in two windows. You can move, minimize and close each one. **JOIN** puts them back in one window. This browser remembers the layout and positions.

<img src="../img/playback-window.webp" alt="PLAYBACK window" width="440">

<img src="../img/playback-split.webp" alt="BGM 1 and BGM 2 in separate windows" width="800">

[← Scenes and shows](07-scenes.md) · [Contents](README.md) · [Next: Patching, AES67, PTP and network →](09-network.md)
