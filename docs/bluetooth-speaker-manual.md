# Bluetooth speaker on the Pi: manual steps (tested)

These are the exact steps that worked for our **JBL Charge** on the Raspberry
Pi 4 (Raspberry Pi OS 64-bit, hostname `familyhub`, user `pi`). The result is
a Music Assistant player called **Kitchen** (`media_player.kitchen` in Home
Assistant). Music Assistant runs on the Home Assistant VM at `192.168.68.104`.

The automated script [`../kiosk/setup-bt-speaker.sh`](../kiosk/setup-bt-speaker.sh)
does the same thing. Use these manual steps if copying the script to the Pi is
awkward.

Prompts tell you where a command goes: `pi@familyhub:~ $` is the normal Pi
shell; `[bluetoothctl]>` is inside the Bluetooth tool.

## 1. Connect and install

From the Mac:

```bash
ssh pi@familyhub.local
```

On the Pi:

```bash
sudo apt update && sudo apt install -y squeezelite pulseaudio-utils
```

```bash
sudo systemctl disable --now squeezelite
```

## 2. Make sure Bluetooth is on

If `bluetoothctl power on` fails with `org.bluez.Error.Failed` / `NotReady`:

```bash
rfkill list
```

```bash
sudo rfkill unblock bluetooth
```

```bash
sudo systemctl restart bluetooth
```

```bash
bluetoothctl power on
```

## 3. Pair the speaker

Put the speaker in pairing mode, then:

```bash
bluetoothctl
```

```
scan on
```

Wait for the speaker, e.g. `[NEW] Device 00:1D:DF:EE:2A:ED JBL Charge`, then:

```
scan off
pair 00:1D:DF:EE:2A:ED
trust 00:1D:DF:EE:2A:ED
connect 00:1D:DF:EE:2A:ED
exit
```

Test the sound (you should hear "Front left, front right"):

```bash
speaker-test -t wav -c 2 -l 1
```

## 4. Kitchen player for Music Assistant

```bash
mkdir -p ~/.config/systemd/user
```

```bash
nano ~/.config/systemd/user/squeezelite-kitchen.service
```

Paste, then save with Ctrl+O, Enter, Ctrl+X:

```
[Unit]
Description=Squeezelite player Kitchen for Music Assistant
After=pipewire.service wireplumber.service

[Service]
ExecStart=/usr/bin/squeezelite -n Kitchen -o default -C 5 -s 192.168.68.104
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```

Start it (no `sudo`):

```bash
systemctl --user daemon-reload
```

```bash
systemctl --user enable --now squeezelite-kitchen
```

```bash
systemctl --user status squeezelite-kitchen
```

Make it survive reboots (auto-login is needed for Bluetooth audio):

```bash
sudo raspi-config nonint do_boot_behaviour B4 && sudo loginctl enable-linger pi
```

## 5. Music Assistant

Music Assistant → ⚙ Settings → Providers → add **Squeezelite (Slimproto)** if
missing. **Kitchen** appears under Players. Play a Pandora station on Kitchen.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Unit squeezelite-kitchen.service could not be found` | The service file wasn't created. Redo step 4 with `nano`, and use `systemctl --user` without `sudo`. |
| Speaker silent after reboot | Turn the JBL off and on, or `bluetoothctl connect 00:1D:DF:EE:2A:ED`. |
| Kitchen missing in Music Assistant | Squeezelite provider not added, or the service isn't running (check status). |
| Plays from a phone instead | Disconnect the phone; the speaker plays from one device at a time. |
