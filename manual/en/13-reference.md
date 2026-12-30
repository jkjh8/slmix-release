# 13. Shortcuts and troubleshooting

[← Setup and maintenance](12-setup.md) · [Contents](README.md) · [Next: Plugin reference →](14-plugin-reference.md)

## Shortcuts

On a Mac, use ⌘ instead of Ctrl.

| Key | Action |
|---|---|
| Ctrl + ← → | Move along the faders |
| Ctrl + ↑ ↓ | Change layer |
| Ctrl + Z | Undo |
| Ctrl + Y, Ctrl + Shift + Z | Redo |
| Alt + → · ← | Recall the next · previous scene |
| Alt + ↓ · ↑ | Select a scene without recalling it |
| Alt + Z | Take back a scene recall |
| Number keys over a knob | Type a value |
| Ctrl (Alt) + drag | Paste EQ, DYN, SENDS or insert settings on another channel ([chapter 2](02-overview.md#pasting-settings-on-another-channel)) |
| Hold a button and drag sideways | Set that button on several channels at once ([chapter 2](02-overview.md#pressing-buttons-on-several-channels-at-once)) |
| Esc | Close a popup, cancel a drag copy |

Click the SLMIX logo for the console. Press and hold it to reload the page. Reloading does not interrupt audio.

## Troubleshooting

### The mixer page does not open

- Check that your device is on the same network as the mixer.
- Use the IP address instead of `mixingconsole.local`. Over Wi-Fi the router often does not pass mDNS on, so `.local` names are not found. Some Android devices and company networks have the same problem. [Chapter 1](01-install.md#connecting) explains how to find the IP address.
- If you changed ports, use the address of the port set as **CONTROL (WEB)**.

### A channel strip flashes red

This warns that the signal went above −0.5 dBFS and may distort. Lower the level ([chapter 2](02-overview.md#when-a-strip-flashes-red)).

### No sound arrives at a channel

1. In **PATCH → INPUT PATCH**, see whether the port's meter moves.
2. If it does not, the signal is not reaching the mixer. For AES67, check in **SETUP → AUDIO I/O** that RX shows **RECEIVING** and that PTP is green.
3. Check whether the channel is playing back a recording (PLAY). Return it with **ALL LIVE**.

### The channel meter moves but main is silent

- Check that the channel's **MAIN** is on and that **MUTE**, a **mute group** or a **VCA** is not silencing it.
- If the channel goes to a GROUP bus, check that bus's **MAIN**.
- In **PATCH → OUTPUT PATCH**, check that MAIN is connected to output ports.

### Clicks or dropouts

1. If **MISSED** rises in the top bar, the engine is short of headroom. Use fewer plugins or a longer processing block.
2. If LATE, PARTIAL or EMPTY rise in a stream's **STATS**, raise **DELAY** and check the switch.
3. If PTP is unstable, check for two grandmasters.
4. If all three are fine, check the sending device.

### A stream is not in the list

- Check that the sender announces it over SAP. Dante devices need AES67 mode and an AES67 multicast flow ([chapter 9](09-network.md#connecting-dante-devices)).
- Check whether the switch blocks multicast.
- Check that **AES67 PRIMARY** is the port connected to that network.

### Nothing in the monitor

- Check that **OUT L · R** are set in the monitor window and that **DIM** is off.
- With a **SOLO** on, you hear only that channel. Clear all with **SOLO** in the top bar.

### Moving a fader does not change main

A bus is selected in the mix row at the top. Click **MAIN**.

### Nothing can be changed

If you see **VIEW ONLY** or **SCREEN LOCKED**, log in or unlock the screen. If only some controls are blocked, your account does not have permission for them.

### Before you ask for help

Have ready the version (**SETUP → SYSTEM → THIS VERSION**), the time it happened, and the file downloaded from **DIAGNOSTICS → LOG**. The log can contain device names and addresses, so do not post it in public.

## Licenses

slmix is free to use. Selling it or equipment with it installed, modifying or redistributing it, and reverse engineering or copying its code require separate permission. See the [LICENSE](../../LICENSE.md) for the terms.

Open-source software used in slmix and its licenses are listed in [THIRD-PARTY-NOTICES](../../THIRD-PARTY-NOTICES.md).

[← Setup and maintenance](12-setup.md) · [Contents](README.md) · [Next: Plugin reference →](14-plugin-reference.md)
