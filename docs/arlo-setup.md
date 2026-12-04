# Arlo cameras setup (Phase 7, detailed)

Arlo has no official Home Assistant integration. We use the community
integration **Aarlo** (<https://github.com/twrecked/hass-aarlo>). About 30–45
minutes, mostly account preparation.

**Why a second Arlo account:** Arlo allows one login at a time per account. If
Home Assistant used the main account, the phone app would keep getting logged
out. Share the cameras with a "friend" account used only by Home Assistant.

## 1. Email for Home Assistant

- Create a new Gmail address (e.g. `ourhome.arlo@gmail.com`). Arlo sends
  login codes there; Home Assistant reads them automatically.
- On that Gmail: turn on **2-Step Verification**, then create an **App
  password** at <https://myaccount.google.com/apppasswords> (name it
  `Home Assistant Arlo`). Save the 16-character password.

## 2. Share the cameras

1. Arlo app (main account) → **Settings → Grant Access → Add** → the new Gmail
   → select all cameras/doorbell → **Allow access rights** on → send.
2. Accept the invite from the new Gmail and create the Arlo account.
3. Log in once at <https://my.arlo.com> with the friend account; choose
   **Email** for verification codes if asked.

## 3. Install Aarlo

1. **Settings → Marketplace** → search **Aarlo** → Install. (Not listed: HACS
   custom repository `https://github.com/twrecked/hass-aarlo`.)
2. Restart Home Assistant.

## 4. Connect

**Settings → Devices & services → + Add integration → Aarlo**:

| Field | Value |
|---|---|
| Username / password | the **friend** Arlo account |
| 2FA source | `IMAP` |
| 2FA type | `email` |
| IMAP host | `imap.gmail.com` (port 993) |
| IMAP username | the new Gmail address |
| IMAP password | the 16-character **app password** |

Enter credentials only in Home Assistant, never in chat or in this repo.

## 5. Entities

Per camera, typically: `camera.aarlo_<name>`, `binary_sensor.aarlo_motion_<name>`,
`binary_sensor.aarlo_ding_<name>` (doorbell), `sensor.aarlo_battery_level_<name>`,
plus `alarm_control_panel.aarlo_<base>` for Arlo modes. The doorbell and motion
automations in [`../config/packages/family_hub.yaml`](../config/packages/family_hub.yaml)
use `binary_sensor.aarlo_ding_front_door` and `binary_sensor.aarlo_motion_front_door`.
Rename them, or edit the automations to match.

## 6. Expectations

- Live view takes a few seconds (cloud). Show snapshots on the dashboard and
  open live view on tap.
- Frequent live viewing drains battery cameras.
- If Arlo changes its login flow, update Aarlo (Marketplace → Aarlo → Update).

## Troubleshooting

| Problem | Fix |
|---|---|
| Phone Arlo app keeps logging out | Home Assistant is using the main account; switch Aarlo to the friend account. |
| Login hangs at two-factor | Check the IMAP settings and app password; make sure the friend account's verification method is Email. |
| No cameras listed | The friend account wasn't given access to those cameras, or **Allow access rights** was off. Re-share from the main account. |
| Integration suddenly fails after weeks | Update Aarlo; Arlo may have changed its login system. |
