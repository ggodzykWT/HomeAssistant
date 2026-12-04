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

## 6. Auto-reconnect service (recommended)

Reconnects the JBL whenever it's switched on, keeps it as the default
output, and calls Home Assistant webhooks `kitchen-speaker-disconnected` /
`kitchen-speaker-connected` when the connection changes (checked every 5
seconds). Home Assistant automations then **pause** the Kitchen player when
the speaker drops, and optionally resume it when it returns. See the
`hub_kitchen_speaker_*` automations in
[`../config/packages/family_hub.yaml`](../config/packages/family_hub.yaml).
Our Home Assistant answers on port 80; if yours uses `:8123`, add it to
`HA_WEBHOOK`.

```bash
mkdir -p ~/.local/bin
```

```bash
nano ~/.local/bin/bt-speaker-keepalive
```

Paste, then save (Ctrl+O, Enter, Ctrl+X):

```bash
#!/usr/bin/env bash
# Keep the kitchen JBL connected, keep it as the default output, and tell
# Home Assistant when it connects or disconnects.
MAC="00:1D:DF:EE:2A:ED"
SINK_PREFIX="bluez_output.${MAC//:/_}"
HA_WEBHOOK="http://192.168.68.104/api/webhook"
LAST=""
TRIES=0
while true; do
  if bluetoothctl info "$MAC" 2>/dev/null | grep -q "Connected: yes"; then
    STATE="connected"
    TRIES=0
  else
    STATE="disconnected"
    # Try to reconnect about every 20 seconds.
    TRIES=$((TRIES + 1))
    if [ $((TRIES % 4)) -eq 1 ]; then
      bluetoothctl connect "$MAC" >/dev/null 2>&1
    fi
  fi
  if [ -n "$LAST" ] && [ "$STATE" != "$LAST" ]; then
    curl -s -m 5 -X POST "$HA_WEBHOOK/kitchen-speaker-$STATE" >/dev/null
  fi
  LAST="$STATE"
  SINK="$(pactl list short sinks 2>/dev/null | awk -v p="$SINK_PREFIX" '$2 ~ p {print $2; exit}')"
  if [ -n "$SINK" ] && [ "$(pactl get-default-sink 2>/dev/null)" != "$SINK" ]; then
    pactl set-default-sink "$SINK"
  fi
  sleep 5
done
```

```bash
chmod +x ~/.local/bin/bt-speaker-keepalive
```

```bash
nano ~/.config/systemd/user/bt-speaker-keepalive.service
```

Paste, then save:

```
[Unit]
Description=Keep the kitchen JBL speaker connected
After=pipewire.service wireplumber.service

[Service]
ExecStart=%h/.local/bin/bt-speaker-keepalive
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
```

```bash
systemctl --user enable --now bt-speaker-keepalive
```

Test: turn the JBL off and on; it reconnects within ~20–30 seconds. When a
phone is using the speaker, reconnect attempts simply fail until the phone
disconnects. For a new speaker, change `MAC=` and run
`systemctl --user restart bt-speaker-keepalive`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Unit squeezelite-kitchen.service could not be found` | The service file wasn't created. Redo step 4 with `nano`, and use `systemctl --user` without `sudo`. |
| Speaker silent after reboot | Turn the JBL off and on (the auto-reconnect service picks it up), or `bluetoothctl connect 00:1D:DF:EE:2A:ED`. Still silent: `systemctl --user restart squeezelite-kitchen`. |
| Kitchen missing in Music Assistant | Squeezelite provider not added, or the service isn't running (check status). |
| Music doesn't pause when the JBL turns off | Test: `curl -s -X POST http://192.168.68.104/api/webhook/kitchen-speaker-disconnected`. Pauses → check `journalctl --user -u bt-speaker-keepalive -n 20`; doesn't → check the automation's Traces in Home Assistant. |
| Plays from a phone instead | Disconnect the phone; the speaker plays from one device at a time. |
