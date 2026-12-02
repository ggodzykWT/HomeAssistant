# Server: Dell OptiPlex 5050

The OptiPlex 5050 (Intel 6th/7th-gen Core i3/i5/i7) is a great Family Hub
server. It's faster than the N100 mini PCs in the shopping list, sips power
at idle (roughly 10–20 W), and its Intel graphics can handle media-server
video transcoding. It can run Home Assistant **and** a future media server
on the same box.

## What to install: Proxmox + Home Assistant OS

| Choice | What it is | Recommended? |
|---|---|---|
| **Proxmox VE** (free), with **Home Assistant OS in a virtual machine** | Proxmox turns the PC into a host that runs several separate systems side by side. Home Assistant gets its own complete Home Assistant OS, add-ons included, and the media server can be added next to it later without touching Home Assistant. | ✅ **Yes.** It fits your plan to add a media server. |
| Home Assistant OS directly on the PC | Simplest: the whole PC becomes Home Assistant, exactly like the Pi. | OK if you never want anything else on this box. A media server would then need its own hardware. |
| Ubuntu/Debian + Docker | Home Assistant as a container. | ❌ No add-on store (Music Assistant, voice add-ons), more manual upkeep. |

**Other free options compared:** TrueNAS Community Edition (best if the box
becomes mainly a file/NAS server with several drives; its VM support for
Home Assistant OS is less polished), XCP-ng (business-oriented, more complex),
Ubuntu + Cockpit/KVM (everything by hand), CasaOS/ZimaOS (easy media apps,
weak for Home Assistant OS). Unraid is very friendly but paid. For Home
Assistant plus a media server, Proxmox is the best free choice.

The rest of this guide sets up **Proxmox + Home Assistant OS**. Everything in
the main guide works the same inside the virtual machine.

```
 Dell OptiPlex 5050 (Proxmox VE)
 ├── VM: Home Assistant OS ......... everything in the main guide
 ├── (later) Jellyfin or Plex ...... media server, Phase 13
 └── (later) Immich ................ family photos
```

---

## Step 1: Check and prepare the hardware (30 minutes)

1. **Find the specs.** Press **F2** at power-on to open the BIOS. The main
   page shows the **processor** and **memory**. Note the **form factor**
   from the case: *Micro* (tiny), *Small Form Factor* or *Mini Tower*.
2. **Memory:** 8 GB is enough for Home Assistant alone. **16 GB** is
   recommended if a media server and Immich will join later. It uses DDR4
   desktop RAM (DIMMs; the Micro uses laptop-size SO-DIMMs). 16 GB costs
   about $20–35 used.
3. **Storage:** use an **SSD**. An old spinning hard drive makes Home
   Assistant sluggish.
   - The 5050 has an **M.2 slot** for an NVMe SSD (256–512 GB, about
     $25–40), or use a 2.5″ SATA SSD.
   - SFF and Mini Tower models also have a bay for a large hard drive later,
     for media files.
4. **Update the BIOS:** go to <https://www.dell.com/support>, enter the
   **service tag** (the sticker on the case), download the latest BIOS, and
   run it, from Windows if it still has Windows, or from a USB stick using
   the F12 boot menu's *BIOS Flash Update* option.
5. **BIOS settings (F2):**
   - **System Configuration → SATA Operation:** **AHCI** (not RAID).
   - **Virtualization Support:** enable **Virtualization** and **VT for
     Direct I/O**.
   - **Power Management → AC Recovery:** **Power On**, so the server comes
     back by itself after a power outage. *Important.*
   - **Secure Boot:** **Disabled** (keeps installation simple).
   - **Boot mode:** **UEFI**.
   - Apply and exit.
6. Connect it with **Ethernet** (or a converted phone jack or MoCA adapter;
   see [`phone-jacks.md`](phone-jacks.md) and [`coax-moca.md`](coax-moca.md))
   to the **same network as your phones and smart devices**.
   - **Our home:** the internet provider's box is `192.168.12.x`, and the
     **TP-Link Deco** mesh behind it is `192.168.68.x` (`255.255.252.0`,
     i.e. `/22`). All devices are on the Deco network, so plug the server
     into a **Deco** Ethernet port, not the provider's box.

## Step 2: Install Proxmox (30 minutes)

You'll need a USB stick (8 GB+), plus a monitor and keyboard for the OptiPlex
**during this step only**. After that you manage it from a browser on the
iPad or Mac.

1. On the Mac, download the **Proxmox VE 9.x ISO installer** (9.3 as of
   late November 2026; take the newest 9.x listed) from
   <https://www.proxmox.com/en/downloads>. Pick the regular (x86-64) ISO,
   not the Arm64 build. Don't use version 8, which no longer gets security
   updates.
2. **Write** the ISO to the USB stick. Copying the `.iso` file onto the
   stick won't boot. Save the download to the Mac first, then use
   **balenaEtcher** (<https://etcher.balena.io>: *Flash from file* → the ISO
   → *Select target* → the USB stick → *Flash!*) or Raspberry Pi Imager
   (**Choose OS → Use custom** → the ISO → the USB stick; answer **No** to OS
   customisation). Check the target's size before writing, since it gets
   erased. Afterwards "disk not readable" from macOS is normal; click
   **Eject**.
3. Plug the stick into the OptiPlex, power on and press **F12**, then choose
   the USB stick (UEFI).

   **F12 shows only "Windows Boot Manager"?** In the BIOS (F2):
   - **System Configuration → USB Configuration → Enable Boot Support**: on;
   - **POST Behavior → Fastboot → Thorough** (Minimal skips USB detection);
   - **Secure Boot → Disabled**, and **Boot List Option → UEFI**;
   - Apply and Exit. Have the stick plugged in **before** power-on, and
     prefer a **rear black USB 2.0 port**.
   - Still missing? **General → Boot Sequence → Add Boot Option**: browse
     the USB stick to `EFI\BOOT\BOOTX64.EFI`. If there's no EFI folder,
     the stick wasn't written properly. Rewrite it with balenaEtcher. A very
     old BIOS can also cause this; update it (Step 1).
4. Choose **Install Proxmox VE (Graphical)**:
   - **Target disk:** the SSD. The installer erases it.
   - **Country, time zone, keyboard:** yours.
   - **Password and email:** pick a strong password and save it in a
     password manager. The email is for system alerts.
   - **Network:** the installer pre-fills values from the network it's
     plugged into. Check they match your home network. **Our home:** IP
     `192.168.68.10/22`, Gateway `192.168.68.1`, DNS `192.168.68.1`.
     These can be typed in even when installing somewhere else; the
     installer doesn't need the network. Hostname: `pve.home.arpa`.
   - **Our addresses:** the Deco hands out `192.168.68.50`–`192.168.71.250`
     automatically. Proxmox uses the fixed address **`192.168.68.10`**, which
     is outside that range, so it can't conflict and needs no reservation.
     Keep any other fixed addresses below `.50`. The **Home Assistant VM**
     gets **`192.168.68.104`** from the Deco. Reserve that one in the Deco
     app (**More → Advanced → Address Reservation**).
5. When it finishes, remove the USB stick and let it reboot. The screen
   shows an address like `https://192.168.68.10:8006`. After this you can
   unplug the monitor and keyboard.
6. **In your router:** give that IP a **DHCP reservation** so it never
   changes.
7. On the iPad or Mac, open `https://<that IP>:8006`. Accept the browser's
   certificate warning (it's your own server). Log in as `root` with the
   password from step 4. Choose realm **Linux PAM**.
8. You'll see a "No valid subscription" message. Click **OK**. Proxmox is
   free; the subscription is optional paid support.
9. **Switch to the free update channel**, or updates will fail: node (`pve`)
   → **Updates → Repositories**. Select each line containing
   **enterprise** and click **Disable**. Then click **Add**, choose
   **No-Subscription**, and click **Add**. Finally go to **Updates →
   Refresh**, then **Upgrade**.

## Step 3: Create the Home Assistant virtual machine (20 minutes)

**Easiest: the community helper script.** The Proxmox VE Helper-Scripts
project (<https://community-scripts.github.io/ProxmoxVE/>) has a widely used
script that downloads the latest Home Assistant OS and creates a correctly
configured VM.

1. On the script site, search for **Home Assistant OS** (the **VM** one,
   not "Container/LXC"). Read the description and copy the command it shows.
2. In Proxmox, click your node (`pve`) on the left → **Shell**.
3. Paste the command and press Enter. Choose **Default settings**. That
   creates a UEFI VM with 2 CPU cores, 4 GB RAM and a 32 GB disk, and
   starts it.

**Or by hand,** following the official instructions at
<https://www.home-assistant.io/installation/alternative/>: download the
**KVM/Proxmox (.qcow2)** image and create a VM with BIOS **OVMF (UEFI)**,
machine **q35**, **2 cores**, **4 GB RAM**, and the imported image as its
disk (resize it to 32 GB+).

Then:

1. In Proxmox, select the new VM → **Options** → **Start at boot: Yes**.
   Home Assistant now starts automatically after power outages.
2. Wait ~5 minutes, then find the VM's IP under VM → **Summary**, or in
   the router. Give it a **DHCP reservation** too.
3. Open `http://homeassistant.local:8123` (or `http://<VM IP>:8123`).

## Step 4: Move your Home Assistant from the Pi

If you started on the Raspberry Pi ([`start-with-pi.md`](start-with-pi.md)):

1. On the Pi: Settings → System → Backups → **full backup** → download it,
   and **save the encryption key**.
2. **Shut down the Pi** so the two never run at the same time.
3. On the new Home Assistant's welcome screen, choose **Upload backup**,
   pick the file, and enter the key. Wait 10–30 minutes.
4. Check lights, Nest, Cozi, Arlo and Music Assistant.
5. Move the Pi's fixed IP reservation, or update bookmarks to the new VM's
   IP.
6. Then turn the Pi into the kitchen display (Phase 9, Option B).

If you didn't start on the Pi, choose **Create my smart home** and follow
Phase 2 onward in the main guide.

## Step 5: Extras

- **Zigbee/Thread USB radio (later):** plug it into the OptiPlex, then in
  Proxmox go to the VM → **Hardware → Add → USB Device → Use USB Vendor/Device
  ID**, pick the radio, and restart the VM.
- **More power for voice:** for fully local speech recognition (Whisper),
  raise the VM to **4 cores** and **6–8 GB RAM** under VM → Hardware.
- **Backups:** besides Home Assistant's own backups, Proxmox can back up the
  whole VM: Datacenter → **Backup** → Add a nightly job. Store it on a
  second drive or a NAS, not only on the same SSD.
- **Media server (Phase 13):** add **Jellyfin** or **Plex** and **Immich**
  as containers next to Home Assistant (the helper-scripts site has them),
  and give Jellyfin/Plex access to the Intel graphics for transcoding. Put
  media on a second, larger drive. See [`media-server.md`](media-server.md).
- **Updates:** update Home Assistant from inside Home Assistant as usual.
  Update Proxmox monthly (node → **Updates → Refresh → Upgrade**).

## Typical cost

| Item | ~Price |
|---|---|
| Dell OptiPlex 5050 | $0 if you already have one (used: $60–120) |
| 16 GB DDR4 RAM (if it has less) | $20–35 |
| 256–512 GB NVMe or SATA SSD (if it has a hard drive) | $25–40 |
| USB stick for the installer | $0–8 |
