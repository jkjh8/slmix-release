# 1. Installing and connecting

[Contents](README.md) · [Next: Finding your way around →](02-overview.md)

## What you need

| Item | Requirement |
|---|---|
| CPU | x86-64 with AVX2 and FMA (4th-generation Intel Core or newer, or equivalent) |
| Network | A wired port for AES67. It needs a network card with a **hardware PTP clock (PHC)**, and the Intel I350 or I210 is recommended ([Supported network cards](#supported-network-cards)) |
| To install from USB | A PC that boots with UEFI, and a disk that can be erased |
| Control | A browser on a computer, tablet or phone on the same network |

Two or more network ports are recommended: one for web control and one for AES67.

## Supported network cards

If you are buying a card, choose the **Intel I350** (2 or 4 ports) or the **Intel I210** (1 port). Each I350 port has its own clock, so a single card can run AES67 and PTP over two redundant networks.

In the tables, **PTP** means a port that carries the clock (**PTP PRIMARY · SECONDARY**), **Load sharing** means an extra port that takes part of the streams, and **Control** means the port for the web page.

### Cards we have used

| Card | PTP | Load sharing | Control | Notes |
|---|---|---|---|---|
| **Intel I350** (1 Gb, 2 or 4 ports) | ○ Recommended | ○ | ○ | We run a 2-port card with primary and secondary PTP |
| **Intel I210** (1 Gb) | ○ Recommended | ○ | ○ | Passed a test sending and receiving 384 channels at 96 kHz, split over two ports with an I225 / I226 card |
| **Intel I219** (on the motherboard, 1 Gb) | △ | ○ | ○ | Works, but its PTP timestamps vary much more than the I210's. Add an I350 or I210 where it matters |
| **Intel I225 / I226** (2.5 Gb) | △ | ○ | ○ | Carried shared audio without trouble. As the PTP port, one I226 card kept dropping its link and was replaced with an I210 |
| **Realtek RTL8111** (on the motherboard, 1 Gb) | × | ○ | ○ | No hardware PTP |

### Cards that should work

The Linux driver supports what slmix needs, but we have not used these cards with slmix. Test before you rely on one.

| Card | PTP | Notes |
|---|---|---|
| **Intel I211 · 82580 · I354** (1 Gb) | ○ | Same driver as the I350 and I210 |
| **Intel X550** (10 Gb) | ○ | |
| **NVIDIA / Mellanox ConnectX-4 or later** (10 Gb and up) | ○ | |
| **Intel I217 · I218 · 82579 · 82574L** (1 Gb) | △ | Same driver as the I219, so timestamps may vary in the same way |
| **Realtek RTL8125 · RTL8126** (2.5 · 5 Gb) | × | No hardware PTP. Use for control and load sharing only |

### Cards that cannot be the PTP port

These cards have hardware PTP, but their Linux drivers do not accept the clock settings slmix uses, so the clock does not lock with the current version. We found this in the driver code, not by testing the cards. Do not choose them for **PTP PRIMARY**, even if they appear in the list.

- Intel **X520 / 82599 · X540 · X710 / XL710 · 82576**
- Intel **E810** : when slmix was installed from the USB stick (the firmware the card needs is not included)
- Broadcom **BCM5719 · BCM5720 · BCM5762** : common in servers and business PCs
- Marvell / Aquantia **AQC107 · AQC113**

**USB network adapters** have no hardware PTP, so use them for control only. Use **Wi-Fi** for control only too. slmix blocks Realtek Wi-Fi cards that use the `rtw89` driver (such as the RTL8852BE), because they can interrupt the audio.

### Checking your card

Once the card is installed, the mixer shows whether it has hardware PTP. In **SETUP → DIAGNOSTICS**, look at the **PTP CLOCK** column under **NETWORK PORTS**.

![PTP CLOCK column under NETWORK PORTS](../img/net-ptp-clock.webp)

1. **A clock such as** `/dev/ptp0` means the port has hardware PTP.
2. `—` means the port has no hardware PTP. Use it for control and load sharing only.

The **PTP PRIMARY · SECONDARY** lists in **SETUP → NETWORK** also show only ports with hardware PTP. If a port is missing there, check this column first.

Some cards show a clock but still cannot lock. Use the driver name under **DRIVER** and the card's name to check that it is not one of the [cards that cannot be the PTP port](#cards-that-cannot-be-the-ptp-port).

Before installing, on Linux run `ethtool -T <port>`. The port can carry PTP if a number follows `PTP Hardware Clock` or `Hardware timestamp provider index`, and `all` is listed under `Hardware Receive Filter Modes`. Run `lspci | grep -i ethernet` to see the chip name.

## Installing from a USB stick (recommended)

**We recommend installing from the USB stick. It needs no extra configuration.** The operating system and everything the mixer needs are already set up, so you do not need to know Linux. Follow the steps below and choose a disk. After installation, choose the [first settings](#first-settings) on the web page.

> The USB installer may change between product versions. If a guide came with your image, follow that first.

> **Caution** Everything on the disk you choose is erased.

1. In the PC's BIOS, turn on UEFI boot. Turning Secure Boot off is simplest. A TPM is not needed.
2. Download the installer image (`slmix-<version>-usb.zip`) from [Releases](https://github.com/jkjh8/slmix-release/releases), unzip it, write the `.img` file inside to a USB stick with balenaEtcher or Rufus, and boot from it.
3. The slmix license is shown. Press Enter to page through it and type `yes` to accept. `no` stops the installer without touching any disk, and any other answer is asked again.
4. Enter the number of the disk to install on. A number that is not in the list is asked again.
5. Type the disk name again to confirm. A wrong name is asked again, and pressing Enter alone goes back to the disk list. Once the name matches, the disk is erased and installation starts, which takes a few minutes. To cancel, remove the USB stick and turn the PC off before you enter the name. Nothing is written to the disk until then.
6. When you see `Done. slmix is installed`, remove the USB stick and press Enter to restart.
7. Installation is complete when the monitor shows `slmix is running.` with the addresses to open. Open one of them in a browser on another computer or tablet. While the mixer is starting, the monitor shows `slmix is starting...`.

The monitor shows only this information and does not accept keyboard input. All setup and mixing is done in the browser, so you can unplug the monitor and keyboard after installation. If you see `(no network address yet)`, check the network cable and your router (DHCP).

If you install with Secure Boot on, a blue enrollment screen appears once at the first start. Choose **Enroll key from disk**, select `slmix.cer`, and restart.

If you see `INSTALL STOPPED`, correct the reason shown after it and try again.

The USB stick is only for the first installation. Later versions are uploaded from the web page ([chapter 12, Updating](12-setup.md#updating)).

## Connecting

Open this address in a browser on the same network:

- `http://mixingconsole.local/`
- If the name does not work, `http://<IP address of the mixer>/`

> **The name may not open over Wi-Fi.** `mixingconsole.local` is found with a method called mDNS, and many wireless routers do not pass mDNS on. The mixer is not faulty. On a phone, tablet or laptop connected by Wi-Fi, **open the mixer by its IP address.**

To find the IP address:

- A mixer installed from the USB stick shows its addresses on a connected monitor.
- On a computer connected by cable, open the mixer by name and look at **WIRED PORTS** in **SETUP → NETWORK**.
- Or look at the list of connected devices on your router's admin page.

To keep the address from changing, set a fixed address in **SETUP → NETWORK** ([chapter 9](09-network.md#addresses)). Then save it as a bookmark or on the home screen.

`https://` works too. The device creates its own certificate, so the browser warns you the first time.

Use Chrome or Edge on a computer, Safari on iPhone and iPad, and Chrome on Android. On an iPad, **Add to Home Screen** lets you use it like an app.

On a phone, the [personal mixer](06-monitor.md#personal-mixer-on-a-phone) opens instead of the console.

## First settings

1. **SETUP → SYSTEM → TIME ZONE**: used for logs and recording times.
2. **SETUP → NETWORK**: which ports carry web control, AES67 and PTP.
3. **SETUP → AUDIO I/O**: the PTP role.
4. **SETUP → MIXER**: sample rate and channel counts.
5. **SETUP → ACCOUNTS**: login. It is off at first, so anyone on the same network can change the mixer.

[Contents](README.md) · [Next: Finding your way around →](02-overview.md)
