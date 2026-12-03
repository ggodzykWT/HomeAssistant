# Nest thermostat setup (Phase 4, detailed)

About 30–45 minutes. Easiest on a computer (Mac) with several browser tabs.
Use Safari or Chrome, not the Home Assistant app. Google renames these
menus often, so labels may differ slightly.

## Before you start

- The thermostat is in the **Google Home app** under a **personal Google
  account (Gmail)**. Work or school Google Workspace accounts aren't allowed.
- A card for Google's **one-time $5** Device Access fee.
- Home Assistant open in a tab. **Ours runs on port 80**: `http://192.168.68.104`,
  with no `:8123` (a setting carried over from the Pi). Use whatever address
  is in your browser's address bar when Home Assistant is open.
- In **the same browser** you'll use for setup, open <https://my.home-assistant.io>
  and set your Home Assistant URL (for us `http://192.168.68.104`). It's saved
  per browser, so setting it on the iPad doesn't help on the Mac.

## Part 1: Google Cloud project

At <https://console.cloud.google.com>, signed in with the Gmail that owns the
thermostat:

1. **New project** → `Home Assistant` → Create. Copy its **Project ID**
   (e.g. `home-assistant-123456`).
2. Enable **Smart Device Management API** and **Cloud Pub/Sub API**.
3. **OAuth consent screen / Google Auth Platform:** User type **External**;
   app name `Home Assistant`; your Gmail as support and contact email. Then
   **Publish app** so it says **In production**. In *Testing*, Google
   disconnects Home Assistant every 7 days.
4. **Credentials / Clients → Create OAuth client ID:** type **Web
   application**; redirect URI exactly
   `https://my.home-assistant.io/redirect/oauth`. Copy the **Client ID** and
   **Client secret**. Keep the secret private.

### Part 1b: Pub/Sub topic (required)

Device Access now requires a Pub/Sub topic **in your own Cloud project**
(Google's pre-made `projects/sdm-prod/...` topics are no longer accepted).

1. Open <https://console.cloud.google.com/cloudpubsub/topic/list> with the
   **Home Assistant** project selected. Enable the API if asked. Google may
   ask you to link a **billing account**. Nest events stay well inside the
   free allowance (expect $0); optionally add a $1 budget alert.
2. **Create topic** → Topic ID `nest-events` → untick "Add a default
   subscription" → Create. Copy the full **Topic name**:
   `projects/<cloud-project-id>/topics/nest-events`.
3. In the Topics list, tick `nest-events` → **Permissions** panel (or "Show
   info panel") → **Add principal** `sdm-publisher@googlegroups.com` with role
   **Pub/Sub Publisher** → Save.

Home Assistant and Device Access both need the **full** name
(`projects/.../topics/...`). Just the topic ID gives "invalid format".

## Part 2: Device Access ($5)

At <https://console.nest.google.com/device-access>, same Gmail:

1. Accept the terms and pay $5.
2. **Create project:** name `Home Assistant`, paste the **OAuth Client ID**,
   **Enable events** with the full topic name from Part 1b. On an existing
   project: **Pub/Sub topic → ⋮ / Edit**, paste, then Save.
3. Copy the **Device Access Project ID** (a long UUID, different from the
   Cloud project ID).

## Part 3: Connect Home Assistant

1. Settings → Devices & services → **Add integration → Google Nest**.
2. Enter the Cloud Project ID, then Client ID / Client secret, then the
   Device Access Project ID.
3. Sign in with the personal Gmail. On "Google hasn't verified this app",
   choose **Advanced → Go to Home Assistant (unsafe)** (it's your own app).
   On the permissions page, select your home and the thermostat, then
   **Allow**.
4. You return to Home Assistant through **My Home Assistant** (see "Before you
   start"). If you land on an error page instead, quickly replace everything
   before `?code=` in the address bar with
   `http://192.168.68.104/auth/external/callback` (add `:8123` only if your Home
   Assistant uses it), keep the `?code=…` part, and press Enter. The code
   expires in minutes.
5. Enter the same full **Pub/Sub topic** name if asked. For the
   **subscription**, choose **create new**.
6. Assign the thermostat to an area.

## Part 4: Check

- Google Nest shows the thermostat: a `climate.` entity plus temperature and
  humidity sensors.
- Changes in Home Assistant reach the thermostat, and changes on the
  thermostat show in Home Assistant, within seconds.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Error 400: redirect_uri_mismatch` | Redirect URI must be exactly `https://my.home-assistant.io/redirect/oauth`. |
| "Invalid client" right after creating credentials | Wait 5 minutes and retry. |
| No devices on the permissions page | Signed in with a different Google account than the one in Google Home. |
| Disconnects after about 7 days | Consent screen still in Testing. Publish it, then **Reconfigure** the integration. |
| "Access blocked: … has not completed the Google verification process" | Consent screen in Testing: **Publish app**, or add your Gmail under **Audience → Test users**. Test mode needs re-sign-in every 7 days. |
| "To publish your app you must complete your configuration on the Branding page" | Fill in app name, support email, developer email; if still blocked add home page `https://www.home-assistant.io`, privacy `https://www.home-assistant.io/privacy/`, authorized domain `home-assistant.io`. |
| "Page not found" (Netlify) at `my.home-assistant.io/...` after Allow | My Home Assistant has the wrong/no URL saved **in this browser**. Set it, or use the address-bar fix in Part 3 step 4. |
| "Refused to connect" after Allow | Wrong port in the return address. Use the port your Home Assistant actually uses (ours: none, port 80), or Home Assistant was mid-restart; wait 3–5 min. |
| "This is already being configured" | Restart Home Assistant (Settings → System → ⏻ → Restart) to clear the old attempt. |
| "Must provide a Pub/Sub topic created in an associated Google Cloud project" | Create the topic in your own project (Part 1b). |
| "Invalid format, use projects/{project}/topics/{topic}" | Paste the full topic name, not just the ID, with no spaces. |
| Temperature updates are slow | Events not enabled in the Device Access project, or Pub/Sub subscription missing. Reconfigure. |

Official docs: <https://www.home-assistant.io/integrations/nest/>
