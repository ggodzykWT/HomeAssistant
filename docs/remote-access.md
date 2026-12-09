# Remote access (Phase 12, detailed)

Home Assistant runs at `http://192.168.68.104` on the home (Deco) network only.
To use it away from home (phones on cellular, a work computer) we use **Home
Assistant Cloud** (Nabu Casa, ~$65/yr), which we already subscribe to.

Why Cloud: it works through our two-router setup (provider box + Deco), needs
no port forwarding, and needs nothing installed on other computers except the
Home Assistant app or a browser. Avoid port forwarding Home Assistant to the
internet.

## 1. Check Cloud on the server

1. **Settings → Home Assistant Cloud**: signed in. Sign in again if the restore
   from the Pi didn't keep it.
2. **Remote control / Remote access**: turned **on**.
3. Copy the remote address (`https://<random>.ui.nabu.casa`). Keep it private
   (password manager), and don't commit it to this repo.
4. Test: on a phone with **Wi-Fi off**, open the address. You should get the Home
   Assistant login page.

## 2. Phones and iPad: switch automatically between home and away

Home Assistant app → **Settings → Companion app → (server)**:

| Setting | Value |
|---|---|
| Internal URL | `http://192.168.68.104` |
| Home network (SSIDs) | the Deco Wi-Fi name |
| External URL | the `https://….ui.nabu.casa` address |

The app uses the local address at home and the Cloud address elsewhere.

## 3. Work Mac

1. Mac App Store → **Home Assistant** (official Companion app). If installing
   apps is blocked, bookmark the Cloud address in a browser instead.
2. Open the app → enter address manually → the `https://….ui.nabu.casa`
   address → log in with the Home Assistant username and password.
3. On a work computer, **don't allow location**. In the app's **Settings →
   Sensors**, turn off anything you don't want reported to Home Assistant.
4. Check workplace rules about personal apps and remote access on work
   devices. Log out if others use the computer.

## Lessons from setting up the family phones (Dec 2026)

- **Android (newer app):** the server screen shows *Home Assistant URL*,
  *Home Network*, *Internal Connection URL* and *Use Home Assistant Cloud*. Turn
  **Use Home Assistant Cloud** on; you don't need an external URL.
- **App stuck on `http://192.168.68.104` when away:** the phone can't tell it
  left home (no Wi-Fi name under Home Network, or no location permission). The
  quick fix is to **clear the Internal URL** so the app always uses the Cloud.
- **iPhone:** Settings → Companion App → Servers → Home → turn **Home Assistant
  Cloud** on; Location **Always** + Precise; Background App Refresh on.
- **Location not reporting at all:** in the app → Manage sensors → turn on
  **Background location** and **Location zone**. Samsung: Battery →
  *Unrestricted*, and add the app to *Never sleeping apps*.
- **Bark Phone (managed Samsung):** permissions can look right while the app's
  own location sensors are off. Enable them in the app, then check the Bark
  parent app if it still doesn't report.
- Give each family member **their own login**, linked to their person, so
  phones attach to the right person automatically.

## Alternative: Tailscale (free)

Install the **Tailscale** app in Home Assistant (Settings → Apps) and Tailscale
on each device. It's free, but it puts VPN software on every device, which many
workplaces don't allow on work computers.

## Troubleshooting

| Problem | Fix |
|---|---|
| Cloud address doesn't load | Settings → Home Assistant Cloud on the server: sign in again if disconnected; wait a minute. |
| App works at home but not away | External URL missing in the app's Companion app settings. |
| App slow at home | Internal URL / home Wi-Fi name not set, so it goes through the Cloud. |
| Work Mac can't install the app | Use the Cloud address in a browser. |
