<div align="center">

<img src="docs/icon.png" width="120" alt="PhoneLink pirate ship icon" />

# 🏴‍☠️ PhoneLink

### One APK. Two phones. Same Wi-Fi. Visible family control.

**MY PHONE** controls **BROTHER PHONE** — lock/unlock apps,
block the gallery, view the screen and tap on it. Everything is
visible on the brother phone. No hidden mode, no cloud, no account.

![Version](https://img.shields.io/badge/version-0.8.36-0ea5a4)
![Android](https://img.shields.io/badge/Android-8%2B-3ddc84)
![Kotlin](https://img.shields.io/badge/Kotlin-100%25-7f52ff)
![Encryption](https://img.shields.io/badge/X25519%20%2B%20AES--256--GCM-111827)

</div>

> **Current version: v0.8.36** (versionCode 67) · APK ~8.94 MB ·
>  Cumulative since v0.8.15: Accessibility connected status, AppLock no-timer relock, always-connected idle/screen-off, outside-home relay reconnect, ping graph/diagnostic, crash/lifecycle, command expiry, perf/battery (dedupe, lazy apps, sampled logs), button/status UI, instant View (no Decline banner/Stop). Update BOTH phones — in-app online
> update and manual GitHub Releases APK stay.

<img src="docs/preview.png" width="360" alt="PhoneLink v0.8.0 preview" />

*Preview mock of the app screens (not a real-phone screenshot).*

---

## ⚓ What is PhoneLink?

PhoneLink is a small family-control app built for one job: a big
brother helping manage a little brother's phone at home.

- **Same APK on both phones.** Pick your role on first open:
  **MY PHONE** (controller) or **BROTHER PHONE** (controlled).
- **Same Wi-Fi only.** The phones talk directly to each other on your
  home network. No server, no cloud account, no tracking.
- **Visible consent only.** The brother phone always shows when
  control is ON, shows a notification while the screen is being
  viewed, and shows a visible notification/timer during calls and screen view. There is no hidden
  or spy mode — by design.

## 🗺️ Features

| Area | What you can do |
|---|---|
| **Connection** | Scan a pairing QR or type IP + code + token, Connect, Status, Disconnect, or Fully turn OFF brother control |
| **Main control** | Wake + Lock side by side, Back / Home / Recents, Ring phone, Vibrate |
| **Screen + touch** | **Smooth** mode up to 30 fps (brother taps Start now once) or **No popup** mode (lower fps), live fps + lag readout, tap / swipe / long-press on the picture, **Stop** ends it instantly |
| **Voice call** | **Call brother** auto-answers like an intercom (brother can turn auto-answer OFF → Accept/Decline); brother can call MY PHONE (controller taps Accept). Timer + Mute/Speaker/Camera-off on both phones; **End only on MY PHONE** (brother phone has no End button); mic/camera only during call, nothing recorded |
| **Apps** | Brother's app grid with icons and today's usage — ▶ Open on brother phone, tap a card to 🔒 LOCK / 🔓 unlock |
| **App control** | Lock/Unlock only — no timer, bedtime or daily limit |
| **Block gallery** | One toggle locks the system photo picker, gallery apps, and WhatsApp/Telegram camera & gallery screens |
| **Volume / Sound** | Volume −/+, slider, mute, Ring / Vibrate / Silent |
| **Display / Light** | Brightness −/+, slider, torch |
| **Settings panels** | Open Wi-Fi / Bluetooth / airplane / mobile-data panels on the brother phone |
| **Logs** | Full log since last clear, shared as one .txt file (never cut), cleared after you confirm sending — easy bug reports |
| **Updates** | In-app online update from this repo, or phone-to-phone update over Wi-Fi |

Locking an app that is **already open** (yes, even YouTube Shorts)
shows the big LOCKED screen immediately. Unlocking closes it.

## 📲 Install

1. Download **`PhoneLink.apk`** from the latest [GitHub Release](https://github.com/for-testingxd/PhoneLink/releases/latest)
   (manual) on **both phones** and install it. The same APK is
   also in the repo root for the in-app online update bridge. Android will warn about installing
   outside the Play Store — that is normal for a sideloaded APK.
2. Open PhoneLink on both phones and follow the short English
   tutorial. Choose **MY PHONE** on yours, **BROTHER PHONE** on his.
3. On the brother phone: tap **START**, allow the permissions the
   tutorial asks for, and set battery to **Unrestricted**
   (Settings → Apps → PhoneLink → Battery) so Android does not kill
   the service.
4. On MY PHONE: **Scan QR** from the brother phone (or type the IP,
   6-digit code and token shown there), then tap **Connect**.

> **Restricted setting?** If Android blocks the Accessibility switch
> for a sideloaded app: Settings → Apps → PhoneLink → ⋮ →
> **Allow restricted settings**, then turn Accessibility ON.

## 🔄 Update

- **Online (easy):** open PhoneLink on each phone → **Check online
  update** → **Install** when a new version is found. Always update
  **both phones** to the same version.
- **Manual:** download `PhoneLink.apk` from the latest GitHub
  Release and install it. Both paths stay — every publish updates
  the Release asset, the repo-root APK, and `update.json`.
- **Phone-to-phone:** MY PHONE can also send a newer APK to the
  brother phone over the encrypted Wi-Fi link. He taps Install there.
- Updates are verified before installing: exact official address
  (repo-root raw APK or version-bound GitHub Release asset),
  SHA-256 hash, package name and signing key must all match.
  Android never installs silently — a person always taps Install.
- After updating the brother phone, tap **START** again. If screen
  view does not work after an update, toggle Accessibility OFF/ON
  once so Android picks up the new service settings.

## 🔐 Permissions, explained honestly

PhoneLink asks only for what a feature needs, and the tutorial
explains each one before asking:

| Permission | Why |
|---|---|
| **Accessibility** (brother phone) | Shows the LOCKED screen, detects the foreground app, does Back/Home/Recents and touch gestures, takes screen-view frames. It does **not** read screen content, chats or passwords (`canRetrieveWindowContent=false`) |
| **Device admin** (brother phone) | Lets MY PHONE lock the brother phone screen. Nothing else |
| **Usage access** (brother phone) | Today's screen time and daily/per-app limits |
| **Modify system settings** | Brightness control |
| **Camera** (MY PHONE only) | Scanning the pairing QR. Frames stay in memory, nothing is saved |
| **Install packages** | The in-app update button. Android still asks before every install |
| **Notifications / foreground service** | The always-visible "control is ON" and "screen is being viewed" notices |

No location. No contacts. No message reading. No microphone.

## 🛡️ Security

- **Screenshots:** allowed on normal screens. Blocked only while
  the pairing code, token, or QR is actually shown (auto-hides).

- **Pairing secret:** a 6-digit code **plus** a long random token
  (or the QR, which contains both — treat the QR like a password).
  The secret itself is never sent over Wi-Fi.
- **Hard encryption:** every session makes fresh ephemeral
  **X25519** keys, derives separate keys with **HKDF-SHA256**, and
  encrypts commands, replies and screen frames with
  **AES-256-GCM**. Fresh keys each session = forward secrecy: old
  captured traffic stays unreadable even if the token later leaks.
- **Fake phones rejected:** both sides prove they know the pairing
  secret before any command runs. Replay and tampered messages are
  rejected. Wrong-code guessing is rate-limited with lockout.
- **No secrets in this repo:** no token, password or pairing code is
  stored here or inside the APK. The online updater needs no GitHub
  account or token.
- **Touch safety:** remote taps work only during an active screen
  view, and are blocked on the lock screen and in Settings,
  installer and permission screens. There is **no remote unlock** —
  Wake only lights the screen; the brother unlocks it himself.

## 🌊 Honest limits

- **Same Wi-Fi only.** Phone OFF, Wi-Fi off, or different networks =
  unreachable. There is no cloud relay.
- **It is a deterrent, not a prison.** The brother can turn off
  Accessibility or uninstall the app. If Accessibility is OFF, the
  LOCKED screen cannot show — PhoneLink warns about this in Status.
- **Android rules still apply.** A normal app cannot silently toggle
  Wi-Fi/Bluetooth/airplane mode, force-stop other apps, or unlock a
  PIN/fingerprint lock screen. PhoneLink opens the right panel and
  the brother taps the switch.
- **Gallery block is best-effort.** It matches known gallery/camera
  screens by app + screen name without reading content. If WhatsApp
  or Telegram renames a screen, a bypass can appear until it is
  added. The strongest block is denying Photos/media permission to
  those apps in Android Settings.
- **Battery:** idle ON-and-waiting is event-driven (a listening
  socket, no busy polling; rule rechecks only when rules are active
  and the screen is on) — near-zero effect normally. Screen view
  (Smooth highest) and voice calls use the most and only run while
  used, max 60 minutes. Fully OFF = zero PhoneLink background.
- **Sideloaded + debug-signed:** Android shows an install warning.
  This is a personal/family project, not a Play Store product.
  No app is 100% unbreakable — PhoneLink is attack-tested after
  every update, and remaining limits are written here, not hidden.

## 🧭 Disconnect vs Fully OFF

- **Disconnect** — closes *your* connection only. Brother control
  stays ON and waiting; reconnect any time.
- **Fully turn OFF brother control** — stops the brother service
  completely. Nothing can reconnect until **START** is tapped on
  the brother phone itself.

## 📜 Changelog

See [CHANGELOG.md](CHANGELOG.md) for every version, including the
bugs found on real phones and how each one was fixed.

---

<div align="center">

🏴‍☠️ *Sail safe: same Wi-Fi, visible consent, brother always knows.* ⚓

Made with Kotlin · ~4,900 lines · pirate/anime theme, original art

</div>

## Credits

Built by Kailu with Muse.
