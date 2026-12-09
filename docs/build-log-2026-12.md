# Build log: December 2026 (what's actually running)

This page records the Family Hub as it is **actually built** (Home Assistant
2026.12.x on Home Assistant OS in a KVM virtual machine). It covers the work
done in early December 2026. The phase guides in the README describe the plan;
this page describes the result. The live exports are in `config/`.

> **Names are anonymized in this repo.** The kids appear as *Child 1*, *Child 2*
> and *Child 3*, and their entity IDs as `child_1`, `child_2`, `child_3` (e.g.
> `person.child_1`, `calendar.child_1_s_calendar`). Before pasting an export
> back into Home Assistant, search and replace these with the real entity IDs.

## Integrations in use

| Area | Integration | Notes |
|---|---|---|
| Calendar | Remote Calendar (7 feeds: Cozi + 6 per-person) | Refreshed every 15 min by an automation (the built-in refresh is ~daily) |
| Lists | Local To-do (Grocery list) + Shopping list | New lists: To-do lists → Create list |
| Cameras | **Aarlo** (Marketplace) | Arlo "friend" account + Gmail IMAP app password for 2FA |
| Garage | **Aladdin Connect** (built-in, Genie OAuth) | `cover.garage_garage_door` |
| Lights | LIFX, Philips Hue (bridge) | |
| Govee | **Govee Cloud Integration** (Marketplace, lasswellt) | Replaced the old LaggAt `govee` (broke on 2026.11 "color mode" requirement). H5082 dual plugs show one switch **per outlet**. Rate limit is 10,000 req/day, so poll ≥ 180 s. |
| Hubspace | **Hubspace-Homeassistant** (jdeath, added by link) | Front yard plug |
| Music | Music Assistant add-on + Pandora + RadioBrowser | Kitchen player = Squeezelite on the kitchen Pi |
| Weather | Met.no | Drives the weather readout and the weather animation |
| Voice | Assist pipeline → Home Assistant Cloud STT/TTS | Whisper add-on can't run: the VM CPU type lacks x86-64-v2 |
| Remote | Home Assistant Cloud (Nabu Casa) | Remote UI + cloudhooks for phone location |
| Nest | Google Nest | Thermostat |

**HACS → Marketplace:** Home Assistant 2026.11 replaced HACS with the built-in
**Marketplace** (Settings → Marketplace). Custom repos are added with **Add from
link**, which needs a one-time GitHub device login.

Frontend resources: `week-planner-card`, `card-mod` (v4).

## Dashboards

**Family Hub** (`config/dashboards/family-hub.yaml`), top to bottom:

- Garage icon in the upper left (red = closed, green = open; tap for controls).
  The weather readout in the upper right (Met.no).
- **Who's home** badges for each person (state or zone name).
- Shortcut buttons: Music (Music Assistant), Lights & Plugs, Lists, Calendar
  (month view), Browser (opens Google), Talk (Assist, voice).
- Christmas countdown (Jinja template).
- **Next 3 Days** (Week Planner card, card-mod): gridlines, color **dots** per
  person, 12-hour times, today highlighted, past events dimmed, **NOW** event in
  bold with a gold outline.
- Cameras (4 Arlo), Grocery list styled as a **notepad**, **Jukebox** (media
  control styled as a jukebox) with a volume bar that has −/+ circles in it.
- **Timers**: Kitchen Timer + *Add timer* (up to 3 extra, each nameable, with
  Remove). The Kitchen speaker announces when one finishes.
- **Alarm**: on/off, time, days (Every day / School days / Weekends / Just
  once), spoken message.
- `/family-hub/calendar` subview: full **month** grid, Sunday-first, ← → months.
- Seasonal look (card-mod): evergreen background, red/gold cards, and a
  **weather-driven animation** that follows `weather.home` (sun glow, clouds,
  rain, snow, lightning, fog, night stars).

**Lights & Plugs** (`config/dashboards/lights-plugs.yaml`): LIFX, Hue, Govee
lights, Govee plugs (per outlet), Hubspace.

## Automations (`config/automations/`)

| Automation | What it does |
|---|---|
| Refresh family calendars | `homeassistant.update_entity` on all 7 calendars every 15 min and at start |
| Close garage when Child 1 leaves (school days) | Mon–Fri, away 2 min, garage not closed → close + notify Dad. Skips Cozi days off. |
| Garage check 6:50 AM (school days) | Garage open at 6:50 → if Dad home, notify Dad; else close + notify. Skips Cozi days off. |
| Kitchen timer finished – announce | Any Family Hub timer → TTS on the Kitchen speaker with the timer's name |
| Family Hub alarm clock | At the set time / days → TTS on Kitchen + notify Dad; "Just once" turns itself off |
| Kitchen speaker disconnected / reconnected | Webhooks from the Pi's Bluetooth watcher pause/resume music |

**Cozi day-off check:** automations call `calendar.get_events` for today on the
Cozi feed and skip if any title contains *no school, break, vacation, holiday,
snow day,* or *day off*. "1/2 day" still counts as a school day.

## People, phones and location

- Each family member has their own Home Assistant login (kids are non-admin),
  linked to their person, so a phone attaches to the right person automatically.
- Phones use **Home Assistant Cloud** when away. See `remote-access.md`.
- Zones exist for school, gym, stores, etc. Their names and addresses are kept
  out of this public repo.

## Kitchen speaker (Squeezelite on the Pi)

The Pi runs Squeezelite as a **user** service:
`~/.config/systemd/user/squeezelite-kitchen.service`. The system `squeezelite`
service is disabled. Two fixes were applied on 2026-12-09:

```ini
[Service]
ExecStartPre=/bin/sh -c "until ip route | grep -q default; do sleep 2; done"
ExecStart=/usr/bin/squeezelite -m dc:a6:32:41:9c:f3 -n Kitchen -o default -C 5 -s 192.168.68.104
```

- `-m` pins the player ID. Without it, Squeezelite started before the network
  once and registered as `00:00:00:00:00:00`, which created a duplicate
  "Kitchen" player in Music Assistant.
- `ExecStartPre` waits for a default route before starting.

Apply changes with `systemctl --user daemon-reload && systemctl --user restart squeezelite-kitchen`.

## Known issues / to do

- **Child 2's phone is a Bark Phone.** Location only started reporting after the
  app's Location sensors were enabled. Keep "Use Home Assistant Cloud" on, and
  clear the internal URL if it gets stuck on the home address.
- Govee **Smart LED Bulb** and **Bulb #10** are offline in the Govee app. The
  Govee account login (optional, for push updates) failed. The API key works.
- Hands-free wake word needs a voice satellite (e.g. Home Assistant Voice
  Preview Edition). The iPad is tap-to-talk only.
- To run Whisper locally, set the VM CPU type to `host` (Proxmox → Hardware →
  Processors).
- Alexa routines can't be exported. They are rebuilt by hand (see
  `device-inventory.md`).

## Removed during cleanup (2026-12-09)

Get HACS add-on and the hacs/addons add-on repo, Whisper add-on, the old LaggAt
Govee integration, the "open garage when Dad arrives" automation, and the
duplicate `00:00…` Kitchen player.
