# ToneDeff BBS for Raspberry Pi

Ready-to-flash Raspberry Pi images of **ToneDeff**, a bulletin board system
in the classic style: ANSI screens on an 80×25 terminal, message boards,
mail, one-liners and door games. Callers connect with an ordinary SSH client.

Each image is Raspberry Pi OS Lite (64-bit) with ToneDeff, three door games
and settings tuned for the Raspberry Pi Zero 2 W already in place. The images
are attached to this repository's [releases](../../releases). This repository
holds the instructions and the catalogue that Raspberry Pi Imager reads; the
ToneDeff source code is not published yet.

## Screenshots

A ToneDeff BBS on a Raspberry Pi Zero 2 W. Click a picture for full size.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/01-main-menu.png"><img src="docs/images/01-main-menu.png" alt="Main menu under a green block-letter ToneDeff Pi Micro logo, with the caller's details, who is on line, the last callers and the menu keys"></a>
      <br><sub><b>Main Menu — Classic BBS Experience</b></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/02-message-boards.png"><img src="docs/images/02-message-boards.png" alt="List of five message boards, General, Tech, Introductions, Games and SysOp, with their posts and dates"></a>
      <br><sub><b>Message Boards — Conversations and Community</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/03-one-liners.png"><img src="docs/images/03-one-liners.png" alt="One-liner wall with six short messages left by callers"></a>
      <br><sub><b>One-Liners — Old-School Social Interaction</b></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/04-door-games-menu.png"><img src="docs/images/04-door-games-menu.png" alt="Door games menu listing six games, each with its kind, how many are playing and whether it is open"></a>
      <br><sub><b>Door Games — Built-In Entertainment</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/05-sysop-console.png"><img src="docs/images/05-sysop-console.png" alt="SysOp console showing system details, today's activity, who is on line and the administration keys"></a>
      <br><sub><b>SysOp Console — System Administration</b></sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/images/06-terminal-settings.png"><img src="docs/images/06-terminal-settings.png" alt="Terminal settings with the connection details and a choice of modem speeds from 300 to 57600 bps"></a>
      <br><sub><b>Terminal Settings — Connection Customization</b></sub>
    </td>
  </tr>
</table>

Bone Dice, Dead Frequency and Grave Robber come with the image; this BBS's
SysOp added the other games shown.

## You need

- A Raspberry Pi Zero 2 W (the smallest Pi it supports), or a Pi 3, 4 or 5.
- A microSD card of 8 GB or more.
- [Raspberry Pi Imager](https://www.raspberrypi.com/software/) 2.0.3 or
  later, on any computer with a card reader.
- Your Wi-Fi name and password, or an Ethernet cable on a Pi that has a port.

## Flash it

**[Open the download page](https://tonedeffbbs.github.io/tonedeff-pi/)** and
click **Open in Raspberry Pi Imager**. Imager opens with ToneDeff in its list.

If that link doesn't open Imager, give Imager the catalogue yourself:

```
https://tonedeffbbs.github.io/tonedeff-pi/os_list.json
```

In Imager 2, choose **App Options**, then **Content Repository**, and paste
the address. Or start Imager from a command line with
`rpi-imager --repo https://tonedeffbbs.github.io/tonedeff-pi/os_list.json`.

Then:

1. Choose your Raspberry Pi model, then **ToneDeff BBS**, then your card.
2. When Imager offers to customise the settings, say yes and set:
   - a hostname, for example `mybbs`;
   - a username and password for logging in to the Pi itself;
   - your Wi-Fi, **with its country** (the Pi keeps Wi-Fi off until one is
     set);
   - SSH turned on.
3. Write the card, put it in the Pi and power it on. The first boot takes a
   few minutes.

Opening the image file with Imager's **Use custom** instead skips the
settings screen, and the Pi then comes up with no login and no Wi-Fi.

## Set up your BBS

SSH in to the Pi with the username you chose:

```sh
ssh you@mybbs.local
```

The login message says ToneDeff is not set up yet. Run:

```sh
sudo tonedeff-setup
```

A setup screen asks for your BBS's name, your SysOp username, a tagline and
who may call, with a preview of how the name looks to callers, then your
SysOp password. It installs the door games and starts the BBS, which then
starts at every boot.

Call your BBS from any computer on your network:

```sh
ssh -p 2222 guest@mybbs.local
```

Press **L** and log in with your SysOp username and password. On the Pi,
`tonedeff user list`, `tonedeff backup` and `tonedeff audit list` are the
everyday admin commands.

## Keep it up to date

New releases come out here. To upgrade, keeping your BBS:

```sh
sudo tonedeff-upgrade --check    # is there a newer one?
sudo tonedeff-upgrade            # upgrade (asks first)
sudo tonedeff-upgrade --wait     # wait for callers to leave first
sudo tonedeff-upgrade --rollback # go back to the version before
```

It checks the download, backs up your BBS, switches, restarts, and goes
back by itself if the new version does not come up.

Your BBS is also backed up every night at 03:30; the newest 7 backups are
in `/srv/tonedeff/mybbs/backups`. SD cards fail: copy one to another
machine now and then.

## Report a problem

Run this on the Pi, look inside the file it makes, and attach it to a new
[issue](../../issues/new/choose):

```sh
sudo tonedeff-report
```

It holds the versions, your Pi model, memory, the BBS's recent log and
settings, and no passwords, keys or accounts; addresses are masked.

## What's in the image

- ToneDeff, with the door games Bone Dice, Dead Frequency and Grave Robber.
- The BBS runs as its own `tonedeff` account in a restricted system service,
  capped at 300 MB of memory. It lives in `/srv/tonedeff/mybbs`.
- Bluetooth, camera and display detection are off; the system log is kept
  on the card, at most 16 MB.
- A firewall (`/etc/nftables.conf`) that lets in only private networks.

The image contains no keys, accounts or passwords. Each Pi makes its own SSH
host keys on its first boot, and setup creates the BBS's keys, database and
SysOp account on that Pi.

## Before you open it to the internet

ToneDeff is in early development. Logins and the SSH connection are not yet
hardened for the open internet, so the firewall admits only your own network.
Keep it that way unless you understand the risk.

## Check a download

Each release lists the SHA-256 checksum of its image, and has a `.sha256`
file next to it:

```sh
sha256sum -c tonedeff-VERSION-rpi-arm64.img.xz.sha256
```

Imager checks the download against the catalogue's checksum by itself.

## Licences

Raspberry Pi OS is made by Raspberry Pi Ltd and the Debian project and keeps
its own licences. ToneDeff's licence will be announced with its source code.
