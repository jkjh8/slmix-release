# 12. Setup and maintenance

[← AI assistant](11-ai.md) · [Contents](README.md) · [Next: Shortcuts and troubleshooting →](13-reference.md)

Tabs in **SETUP**: MIXER · AUDIO I/O ([chapter 9](09-network.md)) · NETWORK ([chapter 9](09-network.md#network-ports)) · CONTROL ([chapter 10](10-control.md)) · AI ([chapter 11](11-ai.md)) · PLUGINS · ACCOUNTS · SYSTEM · DIAGNOSTICS.

## MIXER tab

![MIXER tab](../img/setup-mixer.webp)

| Item | Meaning |
|---|---|
| **CHANNEL COUNTS** | Number of inputs, buses, matrixes, VCAs and mute groups. Turn on only what you need. Removed channels keep their settings and return when you raise the count again |
| **SUM ATTENUATION** | See [Sum attenuation](04-buses-main.md#sum-attenuation) |
| **SAMPLE RATE** | 48 or 96 kHz |
| **PROCESSING BLOCK** | 1, 2 or 3 ms. Raise it if the engine is busy. Latency rises with it |
| **MIX DELAY (PDC)** | Alignment for plugin latency. 0 is automatic |
| **MASTER · PAN** | Main format, chain link and pan law |
| **RESET MIXER** | Returns the mixer to its starting state. You can keep patching and names |

> **Caution** Changing the sample rate or processing block restarts the engine, with a few seconds of silence.

## PLUGINS tab

![PLUGINS tab](../img/setup-plug.webp)

- Turning **USE** off hides a plugin from the insert list. Ones already inserted keep working.
- Upload your own plugins with **UPLOAD PLUGIN**. To make one, download the **GUIDE** and **SDK** from this tab, or **PLUGIN STUDIO** for Windows ([chapter 15](15-plugin-studio.md)).

> **Caution** Plugins run inside the engine. Upload only ones you trust.

## ACCOUNTS tab

![ACCOUNTS tab](../img/setup-acct.webp)

Only administrators see this tab.

### Turning on login

1. First create an administrator (**ADMIN**) with **+ ADD**. The password needs at least 4 characters.
2. If needed, create users (**USER**) and set which areas, channels and buses they may change. For example, a monitor engineer might get buses `1-4` only.
3. Turn **LOGIN** to **ON**.

Screens that are not logged in can look but not change anything (**VIEW ONLY**).

> **Caution** If you lose every administrator password, it cannot be recovered from the web page. Keep it somewhere safe.

### Screen lock

Set a **LOCK PIN** (4–12 digits) and a padlock appears in the top bar. It locks that screen only. Audio and other screens continue. If you forget the PIN, unlock with an administrator password.

### Access from the internet

Do not expose the mixer directly to the internet. If you need remote access, use a VPN. At the very least, turn on login and open it only over `https`.

## SYSTEM tab

![SYSTEM tab](../img/setup-sys.webp)

- **POWER**: **REBOOT** and **POWER OFF**. Shut down here before you disconnect power.
- **TIME ZONE · AUTO TIME · NTP SERVERS**: the clock. Without internet, **SET FROM THIS DEVICE** copies the time of the device you are using.
- **THIS BROWSER**: screen scale, bank size and knob popup, for this browser only.

### Updating

> **Caution** Audio stops during an update. Audio and PTP may also drop out while the file uploads, on this mixer and on other AES67 devices on the network. Do not update during a show. **EXPORT** your show first.

1. Under **NEW VERSION → CHOOSE FILE…**, choose the `.slup` file you received.
2. The device checks its signature and refuses files that are not genuine. It also refuses files made for another kind of installation: a device installed from the install USB takes only files whose names end in `-os.slup`.
3. Press **UPDATE TO …**.
4. If a window asks whether to reboot, press **REBOOT NOW**. Audio stops for about a minute. To do it later, press **LATER**, then press **REBOOT NOW…** on the **AFTER REBOOT** line when you are ready. The current version keeps running until you reboot. Devices that show no window switch over by themselves.
5. When the page reconnects, check **THIS VERSION**.

If the new version does not start properly, the device returns to the previous one by itself. **ROLL BACK** returns to the previous version by hand. The button works only when such a version is stored. A device installed from the install USB reboots at once, and audio stops for about a minute.

How to return to the original state depends on how the device was installed.

- Installed from the install USB: **FACTORY RESET → RESET…** erases the mixer, shows, scenes, accounts, network settings and added plug-ins, then reboots. Recordings, playback music and the current version stay. The IP address goes back to automatic (DHCP), so the address you connect to may change. This cannot be undone, so **EXPORT** your show first.
- Installed from the Linux package: **RESTORE FACTORY** returns to the version first installed.

## DIAGNOSTICS tab

![DIAGNOSTICS tab](../img/setup-diag.webp)

- **STATUS**: engine, CPU, AES67, PTP and devices in one place.
- **LOG**: the event log. Search it, and save it with **DOWNLOAD**. Send this file along when you ask for help.

If `LOAD` goes above 80 % or `MISSED` keeps rising, there is not enough headroom. Use fewer plugins or a longer **PROCESSING BLOCK**.

## Backups

- Shows: **SCENES → SHOWS → EXPORT**
- Channel library: the book icon in the channel window, then export
- Recordings: **RECORDER → SESSIONS · PLAYBACK → ZIP**

Network, account and AES67 settings are not part of a show. Note them separately.

[← AI assistant](11-ai.md) · [Contents](README.md) · [Next: Shortcuts and troubleshooting →](13-reference.md)
