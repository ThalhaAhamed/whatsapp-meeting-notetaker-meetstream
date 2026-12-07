<div align="center">

<a href="https://www.whatsapp.com/business"><img src="docs/assets/whatsapp-logo.svg" alt="WhatsApp logo" height="64"></a>
&nbsp;&nbsp;&nbsp;<img src="docs/assets/times.svg" alt="×" height="24">&nbsp;&nbsp;&nbsp;
<a href="https://meetstream.ai"><img src="docs/assets/meetstream-logo.png" alt="MeetStream logo" height="64"></a>

# WhatsApp Meeting Notetaker with MeetStream

**Send a meeting link on WhatsApp. A bot joins the call and sends you the notes on WhatsApp.**

[![CI](https://github.com/meetstream-ai/whatsapp-meeting-notetaker/actions/workflows/ci.yml/badge.svg)](https://github.com/meetstream-ai/whatsapp-meeting-notetaker/actions/workflows/ci.yml)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-3776AB?logo=python&logoColor=white)](#quickstart)
[![WhatsApp Cloud API](https://img.shields.io/badge/chat-WhatsApp-25D366?logo=whatsapp&logoColor=white)](https://developers.facebook.com/docs/whatsapp/cloud-api)
[![MeetStream](https://img.shields.io/badge/meetings-MeetStream-FE6D24)](https://meetstream.ai)
[![MIT License](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

Zoom · Google Meet · Microsoft Teams · Google Calendar · Outlook

</div>

---

## Quickstart

You need a [MeetStream](https://app.meetstream.ai) API key, a
[WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api/get-started)
app, an AI key (OpenAI, Anthropic, Gemini or Grok) and a public HTTPS address
such as [ngrok](https://ngrok.com). Then:

```bash
# 1. Install (Python 3.12+)
git clone https://github.com/meetstream-ai/whatsapp-meeting-notetaker.git && cd whatsapp-meeting-notetaker
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -e ".[test]"

# 2. Start the tunnel first: its https:// address goes in .env and in both webhooks
ngrok http 8000                                        # leave it running; copy the https:// address

# 3. Configure (in a second terminal)
source .venv/bin/activate                              # Windows: .venv\Scripts\activate
cp .env.example .env                                   # Windows: copy .env.example .env
python -c "import secrets; print(secrets.token_urlsafe(48))"                                 # → SESSION_SECRET
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"    # → ENCRYPTION_KEY
#    set PUBLIC_BASE_URL to the tunnel's https:// address, then add the MeetStream, Meta and AI keys
#    (the app refuses to start with a SESSION_SECRET under 32 characters or an http:// address)

# 4. Run the app (same terminal; keep ngrok running)
uvicorn app.main:app --port 8000

# 5. Point the webhooks at the tunnel: Meta checks the address while the app is running
#    MeetStream: <tunnel>/webhooks/meetstream     Meta: <tunnel>/webhooks/whatsapp

# 6. Check every connection (in a third terminal)
source .venv/bin/activate                              # Windows: .venv\Scripts\activate
python -m app.check                                    # fix anything marked FAIL
```

Then send any Zoom, Google Meet or Teams link to the notetaker's WhatsApp
number. Each step is explained in [Setup](#setup). A free ngrok account includes one
fixed domain (Dashboard → Domains); start the tunnel with
`ngrok http --url=https://<your-domain> 8000` so the address, and the webhooks,
stay the same each time you restart.

---

## How it works

- [MeetStream](https://meetstream.ai) puts a bot in the call, records it and
  transcribes it, and tells the app by webhook when the transcript is ready.
- The [WhatsApp Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api)
  carries the conversation: links and commands in, notes out.
- Your AI model turns the transcript into notes.

```
 you, on WhatsApp: https://meet.google.com/abc-defg-hij
        │
        ▼
 notetaker ──► MeetStream bot joins the call, records and transcribes it
        │
        ▼  meeting ends
 your AI model writes the notes ──► WhatsApp: summary, decisions,
                                    discussion points, action items
```

Connect Google Calendar or Outlook and the notetaker books a bot for your
meetings without being sent a link.

## What the notes look like

The notes arrive as WhatsApp messages, formatted with WhatsApp's own bold and
italics, and split into numbered parts when long:

<p align="center"><img src="docs/assets/notes-whatsapp.png" alt="WhatsApp chat with the notetaker: a Google Meet link is sent, the notetaker replies that it is joining, then sends meeting notes with attendees, summary, key decisions, discussion points and action items with owners and due dates" width="640"></p>

**Attendees** are the people who spoke, from the transcript. Action items
carry an owner and due date when they were said. The notes are written in the
language most of the meeting was spoken in.

## Works with

- ✅ **Meetings:** Zoom, Google Meet and Microsoft Teams
- ✅ **Calendars:** Google Calendar and Outlook / Microsoft 365, with a per-user joining rule
- ✅ **Notes models:** OpenAI, Anthropic, Gemini, xAI Grok or any OpenAI-compatible service, chosen per user
- ✅ **Teams:** share notes with teammates who were in the meeting
- ✅ **Commands:** `stop` (bot leaves the call), `login` (settings link)

---

## Setup

### 1. MeetStream (app.meetstream.ai)

1. Create an API key.
2. **Configure > Webhooks**: add an endpoint at
   `https://<your public address>/webhooks/meetstream`. Keep the default events
   and also tick `bot.denied`, `bot.notallowed` and `bot.kicked`. Copy the
   signing secret; it is shown once.
3. For Zoom: save your Zoom app's credentials under **Integrations > Zoom**.
4. Leave **Calendar > Auto-schedule bots** off; this app books calendar bots itself.

### Calendars (optional)

* **Google:** in Google Cloud, create an OAuth client (Web application) with the
  redirect address `<PUBLIC_BASE_URL>/calendar/callback/google`, and add the
  scopes `calendar.events.readonly`, `calendar.readonly`, `userinfo.email` and
  `userinfo.profile`. While the app is in Testing, add users as test users;
  their access then lasts 7 days before they must reconnect. Publishing for
  real use needs Google's verification.
* **Outlook:** in Microsoft Entra, register a multitenant app with the redirect
  address `<PUBLIC_BASE_URL>/calendar/callback/outlook`, a client secret, and
  the delegated permissions `offline_access`, `openid`, `profile`, `email`,
  `User.Read` and `Calendars.Read`. Note when the secret expires.
* Put the IDs and secrets in `.env`. A provider without them is not offered.

### 2. Meta (developers.facebook.com)

The longest part, about 30 minutes. The checklist first; each step is explained
below it.

| ✓ | Step | Where | Gives you (`.env`) |
|---|---|---|---|
| ☐ | Create an app with the WhatsApp product | developers.facebook.com → My Apps | — |
| ☐ | Note the sending number's IDs | WhatsApp → API Setup | `META_PHONE_NUMBER_ID`, `META_WABA_ID`, `NOTETAKER_NUMBER` |
| ☐ | Copy the app secret | App settings → Basic | `META_APP_SECRET` |
| ☐ | Make a system user and a never-expiring token | Business Settings → System users | `META_ACCESS_TOKEN` |
| ☐ | Pick any random string | — | `META_VERIFY_TOKEN` |
| ☐ | Set the webhook and subscribe to `messages` | WhatsApp → Configuration | — |
| ☐ | Link the WhatsApp account to the app | one API call (step 4) | — |
| ☐ | Add a privacy policy URL and publish the app | App settings → Basic | — |
| ☐ | Submit the two templates | `python -m app.check --create-templates` | — |

Until Meta approves the templates (which needs a verified business), notes
arrive only if you messaged the notetaker in the last 24 hours. That's enough
for testing.

1. Create an app with the WhatsApp product and a WhatsApp Business account.
   Add the number the notetaker will send from. It should not be the number
   paired with MeetStream for calls.
2. Create a permanent access token: Business Settings > System users > Add
   (Admin), assign it the app (Manage app) and the WhatsApp account (Everything),
   then Generate token with `whatsapp_business_messaging` and
   `whatsapp_business_management`, expiry Never. The temporary token from the
   app dashboard stops sending (error 131005) once the app is published.
3. **WhatsApp > Configuration > Webhook**: callback
   `https://<your public address>/webhooks/whatsapp`, verify token = your
   `META_VERIFY_TOKEN`. Subscribe to the `messages` field, and to
   `group_lifecycle_update` if you use notes groups.
4. Link your WhatsApp Business Account to the app, or incoming messages go only
   to Meta's own test app. Meta's guided setup does not do this. With your
   access token: `POST https://graph.facebook.com/v25.0/<META_WABA_ID>/subscribed_apps`
   (check with a `GET` on the same address that your app is listed).
5. Publish the app (App settings → Basic needs a privacy policy URL; this app
   serves one at `/privacy`). Unpublished apps receive no real messages.
6. Submit two **Utility** templates in English (`en`) and wait for approval:
   * `notes_ready`: body `Your notes for {{1}} on {{2}} are ready.` with a
     quick-reply button `Send notes`.
   * `notes_error`: body `Notes for {{1}} could not be produced because {{2}}. Reply here if you need help.`

   Meta holds templates in PENDING, and blocks every message outside the 24-hour
   window, until the WhatsApp Business account can send. Check its health with
   `GET /<WABA_ID>?fields=health_status`. It needs: a valid payment method on the
   WhatsApp account, a complete business profile (Legal Name, Country, Website
   under Business Settings > Business Info), and business verification.

### 3. A public address

MeetStream and Meta only call public HTTPS addresses. For a local demo run a
tunnel, for example `ngrok http 8000`, and use its address above. On a server,
use its HTTPS address instead, and put the same address in `PUBLIC_BASE_URL`,
both webhooks and the calendar redirect addresses.

### 4. Run

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -e ".[test]"
copy .env.example .env   # then fill it in
.venv\Scripts\python -m uvicorn app.main:app --port 8000
```

### Or run it with Docker

```bash
docker compose up -d          # reads .env; SQLite is kept on the notetaker-data volume
```

The image runs as a non-root user, checks `/health`, and listens on `PORT`
(default 8000) for hosts that choose the port.

### 5. Check the setup

```powershell
.venv\Scripts\python -m app.check
```

It reports each part as OK, WARN or FAIL: missing settings, the MeetStream key,
whether Meta's sending number matches `NOTETAKER_NUMBER`, the two templates'
approval status (with `META_WABA_ID` set), and whether `PUBLIC_BASE_URL`
reaches the running app. To submit missing templates to Meta for approval:

```powershell
.venv\Scripts\python -m app.check --create-templates
```

It cannot see your MeetStream dashboard settings; it lists those to check by hand.

Then sign up as in [Using it](#using-it) (or set `OWNER_WHATSAPP_NUMBER` to skip it for yourself)
and send any meeting link to the notetaker's number.

## Using it

### Signing up and settings

1. Open `PUBLIC_BASE_URL` in a browser. The sign-up page shows a code such as
   `JOIN K7M2QX` and a button that opens WhatsApp with it filled in.
2. Send it to the notetaker from the number that should get notes. WhatsApp
   shows who sent it, which proves the number and records the opt-in. Codes
   work once, for 10 minutes.
3. The notetaker replies with a sign-in link (one use, 15 minutes, and a
   button press, so link previews cannot use it). Send **login** any time for a
   new one. There are no passwords.
4. In settings choose:
   * **AI service**: OpenAI, Anthropic, Gemini, xAI Grok or an OpenAI-compatible service,
     with a model name and API key. Keys are stored encrypted and shown only as
     their last four characters.
   * **Who receives your notes**: only you, you and teammates who were in the
     meeting, or your WhatsApp notes group.
   * **WhatsApp notes group**: the notetaker creates a group and shows its invite
     link; people join with the link (up to 8) and every meeting's notes are
     posted there. It cannot post in a group you already have.
   * **Team**: create one and share its invite code, or join one.
   * **Calendars**: connect Google or Outlook, and choose which meetings get a
     bot: every meeting with a link except ones you declined, only meetings you
     organise, or none.

Teammates are found by matching the meeting's attendees to the calendar invite,
so each teammate needs a connected calendar. Only meetings on the owner's
connected calendar are shared: for a link sent on WhatsApp, MeetStream gives no
attendee emails, so only the sender gets the notes. Error messages go to the
meeting's owner only.

Notes groups use WhatsApp's Groups API, which needs an Official Business Account;
until the number has one, creating a group is refused. If posting to the group
fails, the notes come to the owner instead, with a line saying so.

### Calendar meetings

Every 5 minutes the app reads each connected calendar's meetings for the next
24 hours from MeetStream and books a bot for each one that fits the owner's
rule. MeetStream moves or cancels the bot when the meeting changes. These bots
only record, so after the call the app asks MeetStream for the transcript, then
writes and sends the notes as usual.

* Keep MeetStream's own **Auto-schedule bots** switch **off**: it would join
  every meeting on every connected calendar, ignoring each user's rule.
* A meeting created less than about 5 minutes before it starts may be missed.
  Send its link to the notetaker instead.
* A meeting on two users' calendars gets one bot, booked for whoever's
  calendar is read first. The other user gets the notes only through team
  sharing.
* Changing the joining rule applies to meetings booked after the change.

### Features borrowed from other notetakers

See the [case study](docs/case_study.md) for what Fireflies, Otter, Fathom and
Read AI do and why each feature was taken or left out.

* **Recording notice:** on Zoom, Google Meet and Teams the bot posts a message
  in the meeting chat saying it is taking notes and how to remove it
  (`BOT_MESSAGE`).
* **"stop":** send it to the notetaker and the bot leaves any meeting it is in
  now; notes of what was recorded still follow. A calendar bot that has not
  joined yet is cancelled.
* **Skip one meeting:** settings lists upcoming calendar meetings with a
  **Skip** button. A skipped meeting is not booked again.
* **Richer notes:** attendees (everyone who spoke) at the top, action items
  with owner and due date when they were said, and notes written in the
  language most of the meeting was spoken in.

A chat notice is not consent. Recording laws differ by place; whoever sends the
bot must get consent where it is required.

### How it behaves

* If you have messaged the notetaker in the last 24 hours (sending the link
  counts), the full notes arrive as chat messages, split into numbered parts
  if long.
* Otherwise WhatsApp only allows an approved template, so you get "notes
  ready" with a **Send notes** button. Tap it and the full notes follow.
* Temporary failures are retried for up to 24 hours (after 1, 5, 15 and 30
  minutes, then hourly). Failures that retrying cannot fix, such as an empty
  or failed transcript, are reported straight away.
* A bot that goes quiet is checked: after 15 minutes without news, the app asks
  MeetStream for the bot's status (at most every 10 minutes). If it ended without
  joining (not admitted, denied, error) you get an error message; if it finished,
  the notes follow. MeetStream does not always send the final event.
* WhatsApp token problems (error 131005 access denied, 190 expired) are retried
  like other temporary failures, so notes wait for a fixed token instead of being
  dropped.
* Notes are deleted an hour after delivery (so a part WhatsApp reports undelivered
  can be sent again), or after 7 days if never tapped.
  MeetStream deletes the recording and transcript after 48 hours.

## What's inside

```
app/
  main.py               ← FastAPI app: wires the routes, retry loop and calendar scheduler
  pipeline.py           ← The loop: link → bot → transcript → notes, plus the quiet-bot check
  meetstream.py         ← MeetStream API: bots, transcripts, calendars, WhatsApp numbers
  whatsapp.py           ← WhatsApp Cloud API: text, templates, error codes
  delivery.py           ← Sends notes in parts, or a "notes ready" template outside 24 hours
  notes.py              ← The notes prompt for each AI provider, and the WhatsApp format
  scheduler.py          ← Every 5 minutes: books bots for upcoming calendar meetings
  retry.py              ← Retries temporary failures for up to 24 hours
  db.py                 ← SQLite: users, teams, meetings, deliveries
  accounts.py, crypto.py← Sign-up codes, sign-in links, encrypted AI keys
  links.py              ← Finds Zoom, Google Meet and Teams links in a message
  check.py              ← `python -m app.check`: tests every connection
  routes/               ← WhatsApp and MeetStream webhooks, settings pages, calendar sign-in
  templates/            ← Sign-up, settings and privacy pages
tests/                  ← The whole loop, with MeetStream, WhatsApp and the AI mocked
docs/designs/           ← The design document
docs/case_study.md      ← What other notetakers do, and what was borrowed
docs/research_notes.md  ← Background research for the design
Dockerfile, docker-compose.yml
```

## Design notes

- **Webhooks are verified.** WhatsApp requests are checked against Meta's
  `X-Hub-Signature-256`; MeetStream's against its signing secret.
- **Every webhook may arrive twice.** Messages and bot events are de-duplicated,
  and each bot is created with an idempotency key, so a retry never sends a
  second bot.
- **Nothing is dropped quietly.** Temporary failures are retried for 24 hours;
  failures that can't be fixed are reported on WhatsApp straight away.
- **Webhooks can go missing.** A bot with no news for 15 minutes is checked
  with MeetStream; if it ended, you get the notes or the reason it failed.
- **Only signed-up numbers are answered.** Each number proves itself by
  sending a one-time code from WhatsApp; there are no passwords.

## Development

```bash
pip install -e ".[test]"
pytest
```

The tests mock MeetStream, WhatsApp and the AI providers and run the whole
loop, with no keys needed. GitHub Actions runs them on Python 3.12 and 3.13,
and builds the Docker image, for every push and pull request. Changes are
listed in [CHANGELOG.md](CHANGELOG.md).

Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). To report a
security issue, see [SECURITY.md](SECURITY.md).

## Frequently Asked Questions

### Which meeting platforms does the WhatsApp notetaker support?

Zoom, Google Meet and Microsoft Teams, from a link sent on WhatsApp or from a
connected Google or Outlook calendar. Calls made on WhatsApp itself are not
recorded here; that is a separate project.

### How does the bot join a meeting?

The app asks the [MeetStream API](https://docs.meetstream.ai) to send a bot to
the link. MeetStream joins the call, records it and transcribes it, then tells
the app by webhook when the transcript is ready.

### Which AI model writes the notes?

Your choice: OpenAI, Anthropic, Gemini, xAI Grok or any OpenAI-compatible
service, set per user on the settings page. Keys are stored encrypted.

### Do I need to message the notetaker before the meeting?

No. WhatsApp lets a business send free-form messages only within 24 hours of
your last message, and sending the meeting link counts as one. So when you send
a link, the notes normally arrive as regular chat messages. If more than 24
hours have passed, for example with a calendar meeting you never messaged
about, the notetaker first sends a short message with a **Send notes** button.
Tap it and the full notes follow. That message is an approved template, which
Meta grants only to a verified business with a payment method.

### Can the notes go to a WhatsApp group?

Yes, to a group the notetaker creates: settings has a "Create notes group"
button, people join with its invite link (up to 8), and "My WhatsApp notes
group" sends every meeting's notes there. It cannot post in a group you already
have. Meta's Groups API needs an Official Business Account.

## Going live

The code is complete; these are account and hosting steps, done once:

1. **Meta business verification**, then a real WhatsApp number: put its ID and a
   system-user token in `META_PHONE_NUMBER_ID` and `META_ACCESS_TOKEN`. The
   number must be an Official Business Account for notes groups.
2. **Publish the Google consent screen** (Google verifies calendar access), so
   anyone can connect a calendar and access stops expiring after 7 days.
3. **Host it** on a server with `docker compose up -d` and an HTTPS address;
   use that address in `PUBLIC_BASE_URL`, both webhooks and the calendar
   redirect addresses.
4. **Use fresh keys** in the server's `.env` (AI key, secrets), never ones that
   were shared in chats or tickets.
5. **Subscribe Meta's webhook to `group_lifecycle_update`** to use notes groups.
6. Run `python -m app.check`, then one test meeting.

## Known limits

* If the app stops after WhatsApp accepts one part of the notes but before it
  records that, that part is sent again on retry.
* An error cannot reach you while WhatsApp itself is failing.
* Notes groups need an Official Business Account; an existing group cannot be
  joined.
* Google calendar access lasts 7 days while the Google consent screen is in
  Testing; reconnect on the settings page, or publish the consent screen.

## Links

- MeetStream: https://meetstream.ai · [docs](https://docs.meetstream.ai) · [dashboard](https://app.meetstream.ai)
- WhatsApp Cloud API: [docs](https://developers.facebook.com/docs/whatsapp/cloud-api)
- Design: [docs/designs/whatsapp_notetaker.md](docs/designs/whatsapp_notetaker.md)

## License

[MIT](LICENSE)
