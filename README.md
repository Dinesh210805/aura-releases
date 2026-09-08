<h1 align="center">AURA</h1>

<p align="center">
  <strong>Talk to your phone. It actually does it.</strong>
</p>

<p align="center">
  Most AI assistants talk. AURA acts. It sees your screen, understands the interface,<br/>
  and completes tasks by tapping the same buttons you would — entirely on your phone.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/Dinesh210805/aura-releases?style=flat-square&label=latest&color=A31621" alt="Latest release"/></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+"/>
  <img src="https://img.shields.io/badge/tools-56-000000?style=flat-square" alt="56 tools"/>
  <img src="https://img.shields.io/badge/price-free-success?style=flat-square" alt="Free"/>
  <img src="https://img.shields.io/badge/account-none-success?style=flat-square" alt="No account"/>
</p>

<p align="center">
  <a href="../../releases/latest"><strong>Download the APK</strong></a>
  &nbsp;·&nbsp;
  <a href="https://dinesh210805.github.io/aura-app/">Website</a>
  &nbsp;·&nbsp;
  <a href="https://dinesh210805.github.io/aura-app/download.html">Install guide</a>
  &nbsp;·&nbsp;
  <a href="https://dinesh210805.github.io/aura-app/mcp.html">For developers</a>
</p>

> [!NOTE]
> This repository distributes **release binaries only**. It contains no source code.

---

## No integrations. It just uses the app.

Assistants fail because they need every app to build them a door. AURA doesn't ask for a
door — it reads the screen and uses the app the way a person does.

You say what you want, in your own words. AURA looks at the screen, finds the thing it
needs, taps it, then looks again to check the tap actually worked. If it didn't, it tries
something else. It works in WhatsApp, Swiggy, Rapido, Gmail, Uber, YouTube, Maps — and in
apps nobody has ever tested it against, because nothing about it is app-specific.

There is **no AURA account, no subscription, and no AURA server**. You bring your own AI
provider key; it is stored encrypted on the phone and sent only to the provider you chose.

---

## See it work

Real runs, captured on a real phone. Click a frame to play the full recording.

<table>
<tr>
<td width="33%" align="center">
  <a href="https://dinesh210805.github.io/aura-app/assets/media/amazon-flipkart.mp4">
    <img src="media/demo-price.png" alt="AURA comparing prices across Amazon and Flipkart" width="100%"/>
  </a>
  <br/><strong>Find the better deal</strong>
</td>
<td width="33%" align="center">
  <a href="https://dinesh210805.github.io/aura-app/assets/media/lecafe.mp4">
    <img src="media/demo-cafe.png" alt="AURA finding a cafe and opening directions in Maps" width="100%"/>
  </a>
  <br/><strong>Find a café near Rock Beach</strong>
</td>
<td width="33%" align="center">
  <a href="https://dinesh210805.github.io/aura-app/assets/media/swiggy.mp4">
    <img src="media/demo-swiggy.png" alt="AURA searching Swiggy for coffee" width="100%"/>
  </a>
  <br/><strong>Search Swiggy for coffee</strong>
</td>
</tr>
<tr valign="top">
<td>

*"Open the browser and search for the Logitech MX Master 3S on both Amazon and Flipkart.
Compare final price, delivery date, seller rating, warranty and return policy, then tell
me which is the better deal — without adding anything to the cart."*

</td>
<td>

*"Find a highly rated café near Rock Beach, Puducherry, check its opening hours today,
and get directions to it in Maps."*

</td>
<td>

*"Open Swiggy in the browser, search for coffee, and stop on the results."* No cart, no
order — just a fast search from a plain-language request.

</td>
</tr>
</table>

Each of these is a live session, not a scripted macro. On the
[website](https://dinesh210805.github.io/aura-app/#demos) you can open the **working trace**
under each demo and read the run step by step — every tool call, in order, with what came
back.

---

## What it does

### It sees the whole screen, not just what apps expose

Maps, games, web views, custom-drawn buttons — if it's visible, AURA can find it and act
on it. Two independent passes run over the same frame, **entirely on your phone**: the
Android accessibility tree for pixel-accurate bounds, and an on-device vision model
(YOLOv8 + ML Kit OCR) for everything the tree can't describe. Every element it finds gets a
number, and the AI picks a number — never a guessed coordinate.

### It types in the apps that normally block automation

Rapido, Swiggy, Uber and most delivery and ride apps are built with React Native or
Flutter. They have no standard Android text field, so ordinary automation types into
nothing and silently reports success. AURA ships its own invisible keyboard, switches to it
only to enter your text, then switches straight back. **It never reads what you type.**

### Say "Hey AURA"

Wake word, speech detection and playback all run on the phone. Interrupt it mid-sentence
and it stops talking and listens, the way a person would. You can type instead of talking,
and you can stop a running task at any time from the bubble.

### One call, not ten taps

Alarms, timers, calls, texts, calendar events, directions and sharing go straight through
Android instead of opening an app and hunting for buttons. Where an app publishes a deep
link, AURA takes it — one jump instead of four taps.

### Answers without opening anything

*"What did Ravi say?"* — it reads the notification shade and can reply, dismiss, or pause
your music from there. Banking and security notifications are filtered out before the AI
ever sees them.

### Bring your own brain

Pick **Groq**, **OpenRouter** or **Google Gemini** and paste your own API key. Groq and
Gemini both have free tiers that are enough to try it. Keys are stored encrypted on the
phone and sent only to the provider you chose. Swap models whenever you like.

### It gets better at your apps

When AURA finds the route to something, it keeps the route — not the contents. A privacy
filter strips personal details before anything is written down, everything it remembers is
encrypted on the device, and you can read it and wipe it from Settings.

### 56 things it can actually do

Not 56 phrases it recognises — 56 tools it can call, in any order, checking the screen
between each one.

<details>
<summary><strong>The full list</strong></summary>

<br/>

| Group | Tools |
|---|---|
| **Perception** | `perceive_screen` `read_screen` `get_screenshot` `get_device_status` `watch_device_events` `request_screen_capture_permission` |
| **Gestures** | `tap` `double_tap` `long_press` `swipe` `scroll_up` `scroll_down` `scroll_left` `scroll_right` `scroll_to` `scroll_to_element` |
| **Input** | `type_text` `press_enter` `tap_text` |
| **Navigation** | `press_home` `press_back` `open_recent_apps` `launch_app` `lookup_app` |
| **Browser** | `browser_open` `browser_read` `browser_act` `browser_extract` `browser_find` `browser_wait` `browser_screenshot` `browser_tabs` `browser_upload` `browser_handoff` `browser_close` |
| **Notifications** | `read_notifications` `notification_action` `dismiss_notification` |
| **Media** | `get_media_sessions` `media_control` |
| **Contacts & files** | `resolve_contact` `find_files` `open_file` |
| **Deep links** | `list_app_deeplinks` `resolve_deeplink` `open_deeplink` |
| **System intents** | `system_intent` — dial, SMS, calendar, alarm, timer, share, navigate |
| **Flow control** | `verify_action` `wait_for` `validate_action` `end_session` |
| **Device & meta** | `volume_up` `volume_down` `mute` `connect_device` `echo` `get_usage_guide` `web_search` |

</details>

---

## It brought a browser. You watch it work.

Half the things you'd want done are on the web, not in an app. So AURA carries a real
browser — tabs, an address bar, back and home — and opens it **in front of you** instead of
somewhere you can't see.

- **Its tabs are your tabs.** Up to eight, with a strip you can scroll and a bar you can
  type into. Take the address bar off it mid-task and you're just browsing.
- **You stay logged in.** Sign in once and the session sticks, through closing the tab and
  through closing the app. Sites with their own password form work normally.
  **Google sign-in does not** — Google has blocked its login inside embedded browsers since
  2023, everywhere, for everyone.
- **Tools written as intentions.** `browser_find` asks for a thing by name and
  `browser_extract` takes a whole table at once, instead of twenty blind scrolls. Fewer
  round trips is why a price comparison finishes in a minute rather than ten.
- **A window, not a takeover.** Shrink it to a floating ball and get your phone back, or
  leave it up and read along. When something needs a human — a login, a captcha, a final
  confirm — it stops and hands you the page rather than guessing its way through.

Only ordinary web addresses can be opened; script and local-file targets are rejected
outright. But a browser reaches whatever the web reaches, so treat it the way you'd treat
handing someone your laptop: banking and payments are yours to do, not its.

---

## Things to say

Talk to it like a person, not a remote. There are no magic words and nothing to memorise —
and if it needs to know something, it asks.

| | |
|---|---|
| **Messages** | "Message Amma I'm running ten minutes late" · "What did Ravi say?" · "Reply and tell him I'll call back" |
| **Getting around** | "Book a Rapido to office" · "Navigate to Cubbon Park" · "Where am I right now?" |
| **The phone itself** | "Set an alarm for six thirty" · "Pause the music" · "Put a ten minute timer on" |
| **Finding things** | "Open the PDF I downloaded yesterday" · "Order my usual from Swiggy" · "What's on my screen?" |

If AURA can't do something it says so. It won't quietly report success for a task that
didn't happen.

---

## How it works

The reason most phone automation breaks is that it assumes the tap worked. AURA checks.

**1 · Perceive** — Capture the screen, find every element that can be touched, give each
one a number. Nothing is estimated from pixels.

**2 · Act** — Choose a number and a verb: tap 5, type into 4, scroll down. Where a direct
route exists, take it instead — a deep link beats four taps.

**3 · Verify** — Look again and confirm the screen actually changed. If it didn't, that's a
failure, not a success to report and move on from.

Then back to step 1, until the goal is met or AURA tells you it couldn't.

---

## You're handing it your phone. Here's what it can't do.

An assistant that can tap anything is only trustworthy if some things are permanently off
the table. These limits are enforced **in code, before any action runs** — the AI cannot
talk its way past them.

| | |
|---|---|
| **Banking apps stay shut** | Banking, payment and authenticator apps are on a blocklist. AURA refuses to open them or follow a link into them, and tells you why. |
| **It won't type your secrets** | Card numbers, CVVs, national ID numbers and anything shaped like *"my password is…"* are rejected before a single keystroke is sent. |
| **One gate, no side doors** | Every one of the 56 tools passes the same checkpoint — permission, policy, audit log. There is no path that skips it, including for the AI's own calls. |
| **It asks instead of guessing** | When a choice is genuinely yours — which address, which of three results — AURA stops and asks, out loud, rather than picking one and hoping. |
| **Perception never leaves the phone** | Reading the screen, detecting elements and recognising text all run locally. Your chosen AI model receives only what it needs to decide the next step. |
| **You can read the whole log** | Every tool call is recorded on the device and readable in the app — what it did, when, and whether it worked. |

**Honest limits.** AURA needs Android's accessibility service to see and touch the screen —
the same permission a screen reader uses. It reads screen content only while running a task
you asked for. AI can still misread a screen, so review anything that spends money or can't
be undone.

---

## Install

> [!IMPORTANT]
> This is an early release. AURA works, but it is young: some apps will trip it up, a run
> can stall or do the wrong thing, and a few screens it won't read yet. Nothing is
> destructive — you can stop a run at any time — but expect rough edges, and don't point it
> at anything you can't afford to have done twice.

**[Download the latest APK →](../../releases/latest)**
&nbsp;·&nbsp; Android 8.0 or newer &nbsp;·&nbsp; `arm64-v8a` and `armeabi-v7a`

Budget about five minutes. Most of it is Android asking whether you're sure, which it
should.

1. **Download the file on the phone itself**, not on a computer.
2. **Allow installs from your browser.** Android will say the browser isn't allowed to
   install apps — tap *Settings* in that message and turn the switch on. You can turn it
   back off afterwards.
3. **Get past Play Protect.** "Unsafe app blocked" means Google hasn't seen this developer
   before, not that it detected anything. Tap *More details → Install anyway*, or verify
   the fingerprint first (below).
4. **Allow restricted settings — the step everyone misses.** On Android 13 and newer,
   sideloaded apps are blocked from using the accessibility service, which AURA needs to
   work at all. Go to *Settings › Apps › AURA › ⋮ › Allow restricted settings* **before**
   opening AURA's setup, or onboarding sends you to a switch you're not allowed to flip
   yet — which reads like the app is broken.
5. **Open AURA and follow setup.** It asks for what it needs one screen at a time. Last,
   add an AI provider key in *Settings → Agent Brain*.

**On Xiaomi, OPPO, vivo, Huawei or Honor?** These brands add a second, private overlay
permission that Android's own switch doesn't cover — the tell-tale symptom is that
everything looks enabled and the floating bubble still never appears. The
[install guide](https://dinesh210805.github.io/aura-app/download.html) has the exact path
for each brand.

### Verifying a download

Every release lists its APK SHA-256, and all releases are signed with the same key, so
updates install cleanly over earlier versions without uninstalling.

```bash
# Windows (PowerShell)
Get-FileHash aura-<version>.apk -Algorithm SHA256

# macOS / Linux
shasum -a 256 aura-<version>.apk
```

---

## For developers: your phone is also an MCP server

The same 56 tools are exposed over the **Model Context Protocol**. Pair once with a 6-digit
PIN and Claude Code, Claude Desktop, Cursor or Copilot can drive a real Android handset
directly, over an encrypted peer-to-peer WebRTC link. No root, no ADB, no cloud round-trip —
signaling carries only the handshake, and every tool call travels phone ⇄ PC. Same on-device
tools, same safety gate.

<p align="center">
  <a href="https://dinesh210805.github.io/aura-app/assets/media/mcp.mp4">
    <img src="media/demo-mcp.png" alt="Claude Code driving a real Android phone through AURA's MCP server" width="82%"/>
  </a>
</p>

```bash
# Pre-warm once. This downloads native WebRTC dependencies and can take a minute.
# Do this BEFORE adding AURA to your MCP client — otherwise the client's startup
# timeout fires during the download and the first session looks like a failure.
npx aura-mcp-connect@latest --version

# Pair with the PIN shown in the app
npx aura-mcp-connect pair <PIN>
```

The bridge runs a shared local daemon at `http://127.0.0.1:4816/mcp`, so several MCP clients
can use one phone link at the same time.

Full setup, tool reference and client configuration:
**[MCP setup guide](https://dinesh210805.github.io/aura-app/mcp.html)**

---

## Known limits

- **No automatic updates.** Sideloaded builds can't update themselves. AURA shows a banner
  when a newer release exists and links back here.
- **Same network only, for the MCP feature.** Phone and computer must be on the same Wi-Fi.
  Cross-network connectivity needs a TURN relay that isn't configured yet.
- **Large download.** One universal build carrying on-device perception models and both ARM
  architectures. Per-architecture builds are planned and will cut this substantially.
- **Not on the Play Store.** Which is why the install has five steps instead of one.
- **Google sign-in doesn't work in the in-app browser.** Google blocks it in every embedded
  browser, not just this one.

---

## Privacy

Perception — reading the screen, detecting elements, recognising text — runs entirely on the
device. There is no AURA account and no AURA server in the path; your keys and your screen
never pass through us.

Crash reports are collected to diagnose failures. Usage analytics record only the **name,
duration, and success or failure** of a tool call — never task content, screen content, tool
arguments, or tool results.

Full text: **[Privacy policy and terms](https://dinesh210805.github.io/aura-app/privacy.html)**

---

## Help

Open **Settings → Permissions health** inside the app — it shows exactly which permission is
missing and takes you straight to the right screen. If that doesn't explain it, the
[install guide](https://dinesh210805.github.io/aura-app/download.html) covers the three most
common symptoms, or email **dinesh210805@gmail.com** with your phone model and Android
version.

<p align="center">
  <sub>Built in India · Free, no account, and you can uninstall it like any other app.</sub>
</p>
