# 6. Monitoring, talkback and listening

[← Effects and plugins](05-plugins.md) · [Contents](README.md) · [Next: Scenes and shows →](07-scenes.md)

## Engineer's monitor

The monitor section on the right of the console has level, **DIM** and **MONO**. Click **ROUTING ›** to open the window.

<img src="../img/monitor.webp" alt="Monitor window" width="480">

- **SOURCE**: what you hear normally, MASTER or MATRIX.
- **OUT L · OUT R**: the output ports for your headphones or monitor speakers. You can add more than one.
- If **PEAK** lights, the monitor output is overloading. Lower the level.

## Solo

**SOLO** on a channel puts only that channel in the monitor. The main output does not change.

- **PFL**: the signal before the fader.
- **AFL**: the signal after fader and pan.

**SOLO** in the top bar clears all solos.

## Surround on headphones

When main is 5.1 or 7.1, the monitor window shows **VIRTUAL SURROUND**. It makes headphones sound as if speakers surround you. Only the monitor is delayed, by about 3 ms. Main outputs and recordings are unchanged. Turn it off when you listen on speakers.

## Talkback

<img src="../img/talk.webp" alt="Talkback window" width="420">

1. Press **TALK SETUP**.
2. Under **MICROPHONE INPUT**, choose the talkback microphone's channel. Keep that channel's **MAIN** off.
3. Choose the buses that should hear you.
4. Hold **TALK** while you speak.

## Listening in the browser

**LISTEN** in the top bar plays the monitor signal in the browser you are using. The button shows the delay in ms, roughly 0.2–0.5 seconds, so use it only for checking.

Choose what it plays with the **WEB** ports in **PATCH → OUTPUT PATCH**. There is one web stream, so everyone listening hears the same thing.

## Personal mixer on a phone

<img src="../img/phone-mix.webp" alt="Personal mixer on a phone" width="260">

Opening the mixer's address on a phone shows a page for performers. They choose their AUX bus and set how much of each channel they hear.

- **ON**: puts the channel in or out of my mix.
- **MY MIX**: overall volume of my mix.
- Add `#mix=bus number` to the address to fix it to one bus, for example `http://<IP address of the mixer>/#mix=2`. Phones use Wi-Fi, where `mixingconsole.local` may not open, so give out the IP address.
- **LISTEN** plays the mix on the phone. It switches the shared web stream to that bus, so other people's LISTEN changes too.

> **Caution** Choosing **MAIN** in the mix list changes the real main mix. Give performers a `#mix=` address. To restrict them properly, create an account with a bus range ([chapter 12](12-setup.md#accounts-tab)).

If you need the full console on a phone, press **FULL CONSOLE** in the mix list.

[← Effects and plugins](05-plugins.md) · [Contents](README.md) · [Next: Scenes and shows →](07-scenes.md)
