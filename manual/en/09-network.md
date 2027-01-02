# 9. Patching, AES67, PTP and network

[← Recording and playback](08-recording.md) · [Contents](README.md) · [Next: External control →](10-control.md)

## Patching

The **PATCH** page connects physical ports to channels. Ports include AES67 streams, audio devices, playback (PLAY) and bus returns.

### INPUT PATCH

![INPUT PATCH](../img/patch-in.webp)

Click **SOURCE** on a channel and choose a port. One port can feed several channels. The bar shows the port's level before the patch, which helps you check cabling.

### OUTPUT PATCH

![OUTPUT PATCH](../img/patch-out.webp)

For MAIN, buses, matrixes, monitor and direct outputs, add ports with **+ OUTPUT** and remove them with **×**. One signal can feed several ports. If you pick a port that is already in use, it moves here.

### SEND MATRIX · LABELS

- **SEND MATRIX** is a grid of inputs and buses. Click or drag across cells to switch sends. New sends start at 0 dB, POST.
- **LABELS** edits names and colors of channels, buses and ports in one place.

![SEND MATRIX](../img/send-matrix.webp)

## AES67

Use **SETUP → AUDIO I/O**.

![AUDIO I/O tab](../img/setup-io.webp)

### Receiving

1. Press **REFRESH** under **STREAMS ON THE NETWORK (SAP)**. Streams announced on the network appear.
2. Press **RECEIVE** on the one you want.
3. Free AES67 inputs are filled in for you. Check them and press **OK**.
4. The stream works when RX shows **RECEIVING** under **RECEIVE (SINKS)**.
5. Connect it to channels in **PATCH → INPUT PATCH**.

- **DELAY** is the allowance for network jitter, 2 ms by default. Raise it if you hear clicks.
- **SAMPLE RATE 96k ≠ 48k** means the rates differ and the stream is not received. Set both sides to the same rate.
- Dante devices appear only after you switch them to AES67. See [Connecting Dante devices](#connecting-dante-devices).

### Transmitting

1. In the **NEW** row of **TRANSMIT (SOURCES)**, set the name, first channel and channel count (2 or 8).
2. Press **ADD SOURCE**. If you leave the address empty it is chosen automatically.
3. In **PATCH → OUTPUT PATCH**, connect the signal to those AES67 outputs.

**BULK** creates several streams at once. With **SAP ANNOUNCE** on, this mixer's streams appear in other devices' lists.

### Connecting Dante devices

Dante devices normally speak only Dante. To exchange audio with slmix, turn on AES67 mode in Audinate's **Dante Controller**. Dante devices still use Dante between themselves after you turn it on.

**Check first**

| Item | Requirement |
|---|---|
| Device | A Dante device that supports AES67. Its Device View must have an **RTP Config** tab (**AES67 Config** on older firmware) |
| Sample rate | 48 kHz on both sides. Only some newer Dante devices support AES67 at 96 kHz |
| Network | The Dante **Primary** port and slmix's **AES67 PRIMARY** port on the same gigabit network. Dante sends AES67 on Primary only |
| Address | Keep the Dante multicast prefix at its default, **69**. slmix also uses 239.69.x.x |

#### 1. Open Dante Controller

The pictures show the Korean version of Dante Controller 4.18. The red numbers match the steps, and the steps use the English names. Names and positions differ slightly between versions.

Connect a computer to the Dante network and open Dante Controller. The first time, it asks which network to use.

<img src="../img/dante-interface.webp" width="480" alt="Network selection window">

1. Under **Primary Interface**, choose the network port on the network that has Dante and slmix. Check that the IP below it belongs to that network.
2. Press **Ok**.

If the window does not appear and no devices are listed, open the same window with the fifth button from the left on the toolbar.

#### 2. Switch the Dante device to AES67

Do this for each device that exchanges audio with slmix. Other Dante devices can stay as they are.

![Device View in the Device menu](../img/dante-device-menu.webp)

1. Open the **Device** menu.
2. Choose **Device View** (Ctrl+D). A new window opens.

![RTP Config tab](../img/dante-rtp-config.webp)

1. Choose the device in the list at the top.
2. Open the **RTP Config** tab. Older firmware has an **AES67 Config** tab instead.
3. Under **New**, choose **AES67**. In an AES67 Config tab, choose **Enabled**. If a confirmation appears, press **Yes**.
4. Press **Reboot**. The change takes effect only after a restart.

When the device is back, look at the same tab.

![RTP Config tab with AES67 on](../img/dante-aes67-rtp-config.webp)

1. AES67 is on when **Current** says **AES67**.
2. Under **RTP Multicast Address Prefix**, check that the current prefix is **239.69**. If not, enter **69** in the field below and press **Set**.

> **Caution** The device is silent while it restarts. Do not do this during a show. Do not press **Clear Config** next to it, which erases the device's settings.

#### 3. Set the clock

A Dante device in AES67 mode also uses a PTPv2 clock. Choose one reference clock only.

| Reference clock | slmix (**SETUP → AUDIO I/O → SETTINGS…**) | Dante Controller |
|---|---|---|
| **Dante** (recommended with many Dante devices) | **SLAVE ONLY** | Turn on **Preferred Leader** on one AES67 device only |
| **slmix** | **MAKE GRANDMASTER** | Turn off **Preferred Leader** on every device |

A device with AES67 on gets a **Clocking Config** tab in Device View. **Current** should say PTPv2 (automatic for AES67), as in the picture. Leave the rest as it is.

![Clocking Config tab](../img/dante-aes67-clocking-config.webp)

Now open the **Clock Status** tab of the Network View window. In the picture slmix is the reference clock and only the first device has AES67 on.

![Clock Status tab with AES67 on](../img/dante-aes67-clock-status.webp)

1. **Primary v2 Multicast**: the PTPv2 state of a device with AES67 on. It shows **Follower** when slmix is the reference, or **Leader** when that device is. **Disabled** means AES67 is off on that device.
2. **Sync**: green means the clock is locked.

Even when slmix is the reference clock, one Dante device shows **Leader** under **Primary v1 Multicast**. This is normal: it is the clock Dante devices use between themselves. The leader clock at the top of the window may also show as an unknown device.

**Preferred Leader** is a column further right in the same tab. The picture below was taken before AES67 was turned on.

![Preferred Leader column](../img/dante-clock-status.webp)

1. **Primary v2 Multicast**: **Disabled** on every device before AES67 is turned on.
2. **Preferred Leader**: only devices with a check box can be chosen. If every device shows **N/A**, use slmix as the reference clock.

On the slmix side, the clock is right when the **PTP** state is green.

#### 4. From Dante to slmix

First make an AES67 flow in Dante Controller.

![Multicast flow button](../img/dante-flow-button.webp)

In Device View, choose the sending device and press **Create a new multicast flow** on the toolbar. The add button in the **Transmit** tab opens the same window.

<img src="../img/dante-aes67-flow.webp" width="480" alt="Create Multicast Flow window">

1. Choose **AES67**. **Dante** is selected at first, and slmix cannot receive that kind of flow.
2. The IP address and port are filled in automatically. Leave them.
3. Tick the channels to send. A flow holds up to 8 channels. Make more flows if you need more.
4. Press **Create**. The flow is made at once, with no confirmation.

![AES67 flow in the Transmit tab](../img/dante-aes67-tx-flow.webp)

1. The new flow appears on the right of the **Transmit** tab as an RTP multicast flow. To change its channels, delete it there and make a new one.

Now receive it in slmix, under **SETUP → AUDIO I/O**.

![Receiving in slmix](../img/dante-slmix-rx.webp)

1. Press **REFRESH** under **STREAMS ON THE NETWORK (SAP)**. The stream can take tens of seconds to appear.
2. Press **RECEIVE** on that stream. Check the input numbers it will use and press **OK**.

When RX under **RECEIVE (SINKS)** shows **RECEIVING**, connect it to channels in **PATCH → INPUT PATCH**.

#### 5. From slmix to Dante

Create a stream in slmix, under **SETUP → AUDIO I/O**.

![Sending from slmix](../img/dante-slmix-tx.webp)

1. Set **SAP ANNOUNCE** to **ON**. Dante Controller shows the stream only when it is on.
2. In the **NEW** row, set the name, first number and channel count. Leave the address empty so it is chosen automatically (239.69.x.x).
3. Press **ADD SOURCE**.

In **PATCH → OUTPUT PATCH**, connect the signal to those AES67 outputs. Then route it in the **Routing** tab of Dante Controller.

![Routing tab](../img/dante-routing.webp)

1. Find the slmix stream under **Transmitters** at the top. AES67 streams that are not Dante are in **blue**. Press **+** to show its channels.
2. Under **Receivers** on the left, press **+** on the receiving device to show its channels. That device must also be in AES67 mode.
3. Click the cell where the two channels meet. Click it again to disconnect.

An hourglass appears for a moment, then a **green check** when it is connected. Here slmix channel 8 goes to receive channel 01 of a Dante device.

![Connected](../img/dante-aes67-subscribed.webp)

You cannot route slmix's inputs from Dante Controller. What slmix receives is always set on the slmix page.

#### If it does not work

| Symptom | Check |
|---|---|
| There is no **RTP Config** or **AES67 Config** tab | The device or its firmware does not support AES67. For devices enrolled in Dante Domain Manager, turn it on there |
| The flow window has no **AES67** choice | If it looks like [this](../img/dante-multicast-flow.webp), the device is not in AES67 mode yet. Check **Current** in step 2 again |
| The Dante stream is not in slmix's list | Was it created as an AES67 flow, was the device restarted, and is it on the same network? |
| slmix is not shown in Dante Controller | Is **SAP ANNOUNCE** on, and does the switch block multicast? |
| Connected, but no sound | Is the prefix (69) the same on both sides, are both at 48 kHz, and is PTP green? |
| Occasional clicks | Are there two grandmasters? If slmix is receiving, raise **DELAY** |

For more on Dante Controller, see the [Audinate guide](https://dev.audinate.com/GA/dante-controller/userguide/webhelp/content/aes67_config.htm).

### Checking reception

If you hear clicks, open **STATS** on the stream.

| Value | Meaning |
|---|---|
| **LOST** | Packets that never arrived |
| **LATE** | Packets that arrived too late and were dropped. Raise DELAY |
| **PARTIAL (CLICK)** | Blocks with some samples missing, heard as a click |
| **EMPTY (GAP)** | Blocks with no data at all, heard as a gap |
| **NETWORK LATENCY** | The time packets really take. It must stay below LATENCY |

If you heard a click but PARTIAL and EMPTY did not rise, the problem is on the sending side.

## PTP

All AES67 devices must follow the same clock (PTP). The network needs **exactly one** reference device, the grandmaster (GM).

The top line of **SETUP → AUDIO I/O** shows the state. Change the role under **SETTINGS…**.

- **SLAVE ONLY**: another device is the GM. This is the usual choice when you join a Dante network.
- **MAKE GRANDMASTER**: this mixer becomes the GM.

Green means the clock is locked. If you see **MORE THAN ONE PTP GRANDMASTER**, keep one and set the rest to slave. Otherwise you will hear clicks.

> **Caution** Changing the PTP role or port makes every device on the network lock again. Audio can drop for a few seconds up to a minute. Do not do this during a show.

## Network ports

![NETWORK tab](../img/setup-net.webp)

### Addresses

Click **DHCP ✎** under **WIRED PORTS** to set a fixed address. Reconnect at the new address and press **KEEP** within 60 seconds to confirm it. Otherwise the old address returns, so a typing mistake does not lock you out.

If the PC has Wi-Fi, connect with **CONNECT TO WI-FI…**. Use it for control only and keep AES67 on a wired port.

### Assigning roles

Choose under **ASSIGNMENT** and press **APPLY**.

| Item | Meaning |
|---|---|
| **CONTROL (WEB)** | The port that serves the web page |
| **AES67 PRIMARY** | The port that carries audio |
| **AES67 SECONDARY** | A backup network (ST 2022-7). The same audio travels both paths, so it continues if one fails |
| **+ ADD LOAD-SHARING PORT** | Spreads streams over several ports. 384 channels at 96 kHz do not fit on one 1 Gb port |
| **PTP PRIMARY · SECONDARY** | Ports that carry the clock. Only ports with hardware PTP are listed. Chapter 1 shows [how to check a port](01-install.md#checking-your-card) and [which cards work](01-install.md#supported-network-cards) |

> **Caution** Changing AES67 or PTP ports restarts the engine. There is no sound for a few seconds.

### Mixer name

Set a name under **NETWORK DEVICES** and the mixer opens at `http://<name>.local/`. If there are several mixers on one network, give each a different name. The first name is `mixingconsole`.

Over Wi-Fi this name may not open because the router does not pass mDNS on. Use the IP address instead ([chapter 1](01-install.md#connecting)).

### Switch settings

- Use a managed gigabit switch. Turn off Energy-Efficient Ethernet (EEE).
- With a lot of multicast traffic, turn on IGMP snooping and a querier.
- If QoS is available, give PTP the highest priority and AES67 audio the next.

## Audio devices

Add and remove USB audio interfaces under **AUDIO DEVICES**, at the bottom of **SETUP → AUDIO I/O**.

1. Plug the interface into the mixer PC. Within a few seconds it is listed as **connected — not added yet**.
2. Press **ADD** and confirm. All inputs and outputs of the interface become ports.
3. Choose an input of the interface as a channel **SOURCE**, and an output of the interface as the **OUTPUT** of the main or a bus.

> **Caution** ADD and REMOVE restart the engine. There is no sound on any output for a few seconds. They are not available while recording.

An added interface reconnects by itself after you unplug it and plug it back in, or after a power cycle. While it is missing, its inputs are silent. An interface that does not support the mixer's sample rate stays silent. Two interfaces of the same model can swap places depending on the order they are plugged in.

### Buffer and latency

A USB interface runs on its own clock, so the mixer keeps converting the sample rate (SRC) and holds a buffer in between. Set the amount for each interface.

| Item | Meaning | Default |
|---|---|---|
| **BUFFER** | The amount exchanged with the interface at a time | 96 samples (2 ms at 48 kHz) |
| **MARGIN** | Spare time for data that arrives late. AUTO = twice the BUFFER + 64 samples | AUTO |
| **LATENCY** | The current input and output latency (estimate), with the number of dropouts below it | |

- To lower the latency, reduce BUFFER one step at a time. If you hear clicks or **dropouts** goes up, go back up one step.
- A change interrupts only that interface for a moment. Other inputs and outputs keep running.

[← Recording and playback](08-recording.md) · [Contents](README.md) · [Next: External control →](10-control.md)
