# Deck as Gamepad

**Your Steam Deck becomes a wireless gamepad for your Windows PC.**
Bluetooth, directly — no shared Wi-Fi, nothing to install on the PC.
Windows sees a regular Xbox controller with its own built-in driver, so
any game that works with an Xbox controller works with the Deck.

*Early access.* Read “What is not tested yet” before installing.

## What it does

- **Xbox controller** for the widest game support, or **DualSense Edge
  with gyro** (tilt to aim) when you want it — one switch in settings.
- **PC sound in the Deck's headphones** — one toggle.
- **Reconnects by itself** after sleep, reboot or a dropped link.
- **Rumble** from games reaches the Deck.
- **The screen dims** while you play to save battery; touch it to see it
  again. Hold the View button to exit.
- **Updates itself.** New versions install in the background; you never
  download anything twice.

Measured on one Deck and one PC: input reaches the game in about 30 ms
on average (10–50 ms typically, rare spikes to 100–140 ms) — the class of
an ordinary Bluetooth controller, not a wired one.

## Install

1. On the Deck, switch to **Desktop Mode**.
2. Download **[Install Deck as Gamepad](https://deck-as-gamepad.jus2cat.workers.dev/install.desktop)**
   and double-click it. If the file manager asks whether to run it,
   choose to run (it is a small launcher that downloads the app and
   checks its signature).
3. Return to **Gaming Mode**. The app asks for the Deck's administrator
   password once — see below why. If your Deck has no password yet, it
   offers to create one.
4. Open the menu (**⋯**) → the gamepad tab → **Start**, and accept the
   invitation that appears on your PC.

From then on: **Play** in the tab, or **Deck as Gamepad** in your
library under *Non-Steam*.

## What it changes on your Deck

The Deck can act as a Bluetooth gamepad only with administrator rights
(to switch the Bluetooth stack into “device” mode). So the app asks for
the password **once** and puts three files into `/etc`: a small gate
script, the public key that verifies the app's signature, and a sudoers
rule that lets the gate run without a password. Everything else lives
in your home folder.

While the gamepad mode is on, the Deck's **own** Bluetooth headphones and
controllers are unavailable; they come back when you exit.

**Remove completely:** gamepad tab → Settings → Help and diagnostics →
*Remove from the Deck*. The Deck is left as it was.

## What is not tested yet

Honestly, so you don't find out the hard way:

- Measured only on **Steam Deck OLED**. On an LCD Deck the app warns you
  before installing and may not work.
- Measured only with **Windows 11** and one Bluetooth adapter. Other PCs
  and adapters will most likely work, but nobody has checked yet.
- Measured on **SteamOS 3.8**.
- A future Steam client update may hide the gamepad tab for a while. The
  gamepad keeps working from the library, and a fix arrives as an update.

## Something went wrong

Gamepad tab → Settings → Help and diagnostics → **Report a problem**.
It collects the app's logs for the last hour, removes your PC name,
device names and addresses, shows you what will be sent and asks before
sending. You get a report number.

## Early access

Each build works until a date shown next to its version (about two
months) and the next update extends it. That keeps everyone on a version
that still works with the current Steam.

---

Steam and Steam Deck are trademarks of Valve Corporation. This project is
not affiliated with Valve.

This repository only hosts release files; it is not the source code.
