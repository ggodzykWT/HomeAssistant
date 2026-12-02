# Nest thermostat setup (Phase 4, detailed)

About 30–45 minutes. Easiest on a computer (Mac) with several browser tabs.
Use Safari or Chrome, not the Home Assistant app. Google renames these
menus often, so labels may differ slightly.

## Before you start

- The thermostat is in the **Google Home app** under a **personal Google
  account (Gmail)**. Work or school Google Workspace accounts aren't allowed.
- A card for Google's **one-time $5** Device Access fee.
- Home Assistant open in a tab: `http://192.168.68.104:8123`.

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
4. On **My Home Assistant**, set the address to `http://192.168.68.104:8123`
   the first time, then **Open link**.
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
| "Must provide a Pub/Sub topic created in an associated Google Cloud project" | Create the topic in your own project (Part 1b). |
| "Invalid format, use projects/{project}/topics/{topic}" | Paste the full topic name, not just the ID, with no spaces. |
| Temperature updates are slow | Events not enabled in the Device Access project, or Pub/Sub subscription missing. Reconfigure. |

Official docs: <https://www.home-assistant.io/integrations/nest/>
