# Getting started with just the Raspberry Pi

You don't have to wait for the server. The Raspberry Pi can **run Home
Assistant temporarily**. Everything you set up on it moves to the server
later with a single backup file, and then the Pi becomes the kitchen display
as planned.

```
 Now:     Raspberry Pi = Home Assistant server (temporary)
          Dashboard on phones / laptop / any tablet browser

 Later:   Backup ──► restore on the mini PC (everything moves over)
          Raspberry Pi wiped ──► kitchen display + Bluetooth speaker bridge
```

Nothing you do now is wasted.

---

## What works on the Pi, and what waits for the server

| Phase | Do it now on the Pi? | Notes |
|---|---|---|
| 0 Inventory | ✅ | No hardware needed. |
| 2 Install Home Assistant | ✅ | Home Assistant OS on the Pi (below). |
| 3 Lights and plugs | ✅ | Moves to the server in the backup. |
| 4 Nest thermostat | ✅ | Moves over, and keeps working after the move. |
| 5 Cozi calendar | ✅ | |
| 6 Music Assistant | ✅ partly | Add Spotify etc. now. Play to an existing Chromecast/Sonos/AirPlay speaker, or skip playback for now. The Bluetooth speaker has to wait until the Pi becomes the display. |
| 7 Arlo cameras | ✅ | |
| 8 Voice | ⚠️ | Typed commands work everywhere. If you already have a Voice PE, use the Home Assistant Cloud free trial for speech; local speech recognition is slow on a Pi. |
| 9 Kitchen display | ❌ wait | The Pi is busy being the server. Use a phone, tablet or laptop browser to see the dashboard meanwhile. |
| 10 Dashboard | ✅ | Build and tweak it in any browser. |
| 11 Routines | ✅ | |
| 13 Media server | ❌ wait | Not on the Pi. |

---

## Step 1: Check your Pi (5 minutes)

**How to tell which Pi you have:**

- **On the board:** the model is printed near the row of pins. If it isn't,
  the ports tell you: a power button and a "PCIe" connector means a **Pi 5**;
  two micro-HDMI ports and USB-C power means a **Pi 4**; one full-size HDMI
  port and micro-USB power means a **Pi 3** or older.
- **From Raspberry Pi OS** (Terminal, also works over VNC):
  - `cat /proc/device-tree/model` shows the model;
  - `free -h` shows the memory. A total of ~3.7 GB means a 4 GB Pi;
  - `cat /etc/os-release` shows the OS version. "Raspbian" means 32-bit;
    "11 (bullseye)" is old. That doesn't matter for installing Home
    Assistant, which replaces it.
- **From Home Assistant:** Settings → System → Repairs → ⋮ → System
  information → **Board**.

- **Raspberry Pi 5 or Pi 4 with at least 4 GB RAM:** good.
- **Pi 4 with 2 GB:** works for lights, Nest, Cozi and Arlo. Music Assistant
  may be sluggish.
- **Pi 3 or older:** works for basics only, so expect it to be slow.
- **Your Pi: Pi 4 Model B Rev 1.1, 4 GB.** Good for the temporary server
  and for the kitchen display later. Rev 1.1 notes:
  - Use the **official Raspberry Pi 4 power supply** (5.1 V, 3 A). Early
    Pi 4 boards won't power up from some "smart" USB-C laptop chargers and
    cables.
  - Use a case with a **heatsink or fan**. These boards run warm, and the
    Pi runs 24/7 as a server.
  - To boot from a **USB SSD**, first update the bootloader: Raspberry Pi
    Imager → *Misc utility images → Bootloader → USB Boot*, boot once from
    that card, then flash Home Assistant to the SSD. Using a microSD card
    skips this.
- **Storage:** a good-quality microSD card (A2 rated, 32 GB+) is fine for a
  few months. A USB SSD is better if you have one.
- **Network:** plug the Pi into the router with an **Ethernet cable** if you
  can. Wi-Fi works but is less reliable for a server.

## Step 2: Install Home Assistant OS on the Pi (30–60 minutes)

Use a **new microSD card** and keep the old one as a backup. The easiest
way is from a **Mac or PC with a USB card reader**. No monitor is needed for
the Pi, which is useful if you normally reach it through VNC.

1. On the Mac or PC, install **Raspberry Pi Imager**
   (<https://www.raspberrypi.com/software/>). On a Mac, drag it into
   Applications.
2. Plug in the card reader with the new card. If the Mac says the disk is
   unreadable, click **Ignore**.
3. **Choose device** → **Raspberry Pi 4**. **Choose OS** → *Other
   specific-purpose OS* → *Home assistants and home automation* → **Home
   Assistant** (the Raspberry Pi 4 image). **Choose storage** → the card.
   Check the size so you don't pick another drive.
4. If asked about **OS customisation**, choose **No**. Confirm the erase,
   enter the Mac password if asked, and wait for **"Write Successful"**.
   Afterwards "disk not readable" from macOS is normal; click **Ignore** or
   **Eject**.
5. Shut down the Pi, take out the old card, and label it as a backup.

*No Mac/PC?* From Raspberry Pi OS (even over VNC), install Imager with
`sudo apt update && sudo apt install -y rpi-imager` and write to the new card
in a **USB card reader**. A Pi can't overwrite the card it's running from.

Then:

2. Put the new card in the Pi, connect Ethernet, power it on, and wait
   **10–20 minutes** for the first start. "Preparing Home Assistant" shows
   until it's ready.
3. On a phone, iPad or computer **on the home Wi-Fi**, open `http://homeassistant.local:8123`. If that
   doesn't load, use the Pi's IP address from your router's device list.
4. Choose **Create my smart home**. Do *not* choose "restore" (that's for
   later, on the server).
5. Continue with **Phase 2** of the main guide: owner account, HACS,
   people, Companion apps.

> The Pi's touchscreen will only show a text screen while it runs Home
> Assistant OS, and **VNC no longer works**. That's normal. Manage it from
> Safari or the Home Assistant app.

## Step 3: Set up the integrations (an evening or two)

Follow the main guide's phases in order:

- **Phase 3:** lights and plugs, and assign rooms.
- **Phase 4:** Nest. The Google Device Access registration and OAuth setup
  carry over to the server, so you only do them once.
- **Phase 5:** Cozi calendar feed.
- **Phase 6:** Music Assistant add-on and your Spotify account.
- **Phase 7:** Arlo (Aarlo from HACS).
- **Phases 10–11:** the dashboard (`config/dashboards/family-hub.yaml`) and
  automations (`config/packages/family_hub.yaml`).

Two temporary adjustments while the Pi is the server:

- The kitchen speaker entity (`media_player.kitchen`) won't exist yet. Point
  announcements at another speaker you already have, or leave those
  automations off until the display is built.
- The display-screen automations (screen on/off) don't apply yet. Leave them
  turned off (Settings → Automations → toggle).

## Step 4: Things to prepare in parallel (no Pi needed)

- **Fill in the inventory** in [`device-inventory.md`](device-inventory.md).
- **Copy the Cozi feed URLs** (Cozi → Settings → Shared Cozi Calendars).
- **Create the Arlo "friend" account** and an email box with an app
  password for 2FA (Phase 7).
- **Check your wiring:** open one phone jack and read the cable
  ([`phone-jacks.md`](phone-jacks.md)), and look at your coax splitter
  ([`coax-moca.md`](coax-moca.md)). That decides where the server can live.
- **Pick photos** for the screensaver and put them in one folder.
- **Decide on the server** (basic mini PC, or a stronger one for a future
  media server). See [`media-server.md`](media-server.md).

---

## Step 5: Move to the server when it arrives (1 hour)

1. **On the Pi:** Settings → System → **Backups** → **Back up now** →
   **Full backup**. When it finishes, **download** the backup file to your
   computer.
2. **Save the backup encryption key.** Home Assistant encrypts backups; find
   the key under Settings → System → Backups → ⋮ → *Encryption key*. Without
   it the backup can't be restored. Store it in a password manager.
3. **Shut down the Pi** (Settings → System → ⋮ → Shut down) so two Home
   Assistants never run at once.
4. **Install Home Assistant OS on the server.** For the Dell OptiPlex, follow
   Steps 1–3 of [`dell-optiplex-server.md`](dell-optiplex-server.md). For a
   mini PC, follow Phase 2, steps 1–2 of the main guide.
5. At the welcome screen choose **Upload backup** (restore), pick the file,
   and enter the encryption key. Wait 10–30 minutes.
6. **Router:** move the fixed-IP (DHCP reservation) from the Pi to the mini
   PC, or update bookmarks to the new address.
   `http://homeassistant.local:8123` keeps working either way.
7. **Check** that lights, Nest, Cozi, Arlo and Music Assistant all work.
   Anything that complains can be fixed under Settings → Devices &
   services → **Reconfigure**.
8. If you bought a Zigbee/Thread USB radio, move it from the Pi to the mini
   PC; the paired devices come along with the backup.

## Step 6: Turn the Pi into the kitchen display

Now do **Phase 9, Option B** of the main guide:

1. Re-flash the Pi with **Raspberry Pi OS (64-bit, with desktop)**. This
   wipes Home Assistant from the Pi, which is fine because it now lives on
   the server.
2. Run [`kiosk/setup-pi-kiosk.sh`](../kiosk/setup-pi-kiosk.sh) with the
   server's dashboard address.
3. Run [`kiosk/setup-bt-speaker.sh`](../kiosk/setup-bt-speaker.sh) to pair
   the kitchen Bluetooth speaker. `media_player.kitchen` then appears.
4. Turn the announcement and display-screen automations back on.
