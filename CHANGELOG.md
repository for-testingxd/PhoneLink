## 0.8.36 — 2027-01-02
- Cumulative changes since v0.8.15 (v0.8.16-v0.8.36). Update BOTH phones.
- Accessibility connected status.
- AppLock no-timer relock.
- Always-connected idle/screen-off; outside-home relay reconnect.
- Ping graph/diagnostic.
- Crash/lifecycle fixes; command expiry.
- Performance/battery: dedupe, lazy apps, sampled logs.
- Button/status UI.
- Instant View: no Decline banner/Stop.
- APK 0.8.36 code 67, 9378203 bytes, SHA-256 4b09cb9acb5f29ea95b298bf318dde94bb747d39857de386da78494147239eaf.

## 0.8.15 — 2026-12-31
- Security fixes, faster install/startup. Update BOTH phones.
- APK 0.8.15 code 46, 9365915 bytes, SHA-256 5655851f1c8bf3819be465f568d1b5f7d77a3381b4691ea0ce018dfcbd00b7db.

## 0.8.13 — 2026-12-31
- Colorful UI, pill tabs. Update BOTH phones.
- APK 0.8.13 code 44, 9361819 bytes, SHA-256 93c23300ecf6d69d697d7a7cbd121e1615e9c07b7ee3db0fc2d37c8016f9bad7.

## 0.8.12 — 2026-12-31
- Faster update check, IP optional. Update BOTH phones.
- APK 0.8.12 code 43, 9361819 bytes, SHA-256 5332f1d6506d38897dee5e8d3922bf5f0801b8f897d8bc217afd211e0c1936be.

## 0.8.11 — 2026-12-31
- Offline/Connecting/Connected fix. Update BOTH phones.
- APK 0.8.11 code 42, 9361819 bytes, SHA-256 154ab3774524b1148e6f15daa4998c048ccd5cf1f5696174e54dfd69398f5cdd.

## 0.8.10 — 2026-12-31
- Old UI back, security hardening, internet mode. Update BOTH phones.
- APK 0.8.10 code 41, 9357723 bytes, SHA-256 c4a9f64a5f265d25591a95606a959e0f2326e8e6bb147c70192957e182d711fd.

## 0.8.5 — 2026-12-30
- App Lock 2-minute grace, Choose app Add/Remove lock, Reset code. Update BOTH phones.
- APK 0.8.5 code 36, 9349531 bytes, SHA-256 3b34f771d178df9c8a1c1e546eca90476db4020c44e55937d8670a5aacf7af61.

## 0.7.20 — 2026-12-29 — reference UI + fast update check
- Reference UI applied: slate background, blue + green accents,
  tighter corners, Quick tools tiles (Lock/Ring/Call/Torch/Wake/Video).
  LOCKED/call/QR screens recolored. UI-only, all features/security kept.
- Online update cache-bust: manifest + root APK fetch add a
  timestamp query + no-cache headers, so GitHub cache cannot hide
  a fresh update. Host/path still exact, SHA/signer checks unchanged.
- v0.7.19 violet UI backed up for rollback. Same signer, permissions same.
APK 0.7.20 code 30, 1447399 bytes, SHA-256 8e6d3534316714faa3a3baab81d5aa3db67aa49c642eca873117de0989438783, same signer.

## 0.7.19 — 2026-12-29 — new UI by Claude
- New look: deep violet background, violet + mint accents,
  rounder cards/buttons, soft gradient accent surfaces,
  LOCKED/call/QR screens recolored to match.
- UI-only change (5 files): all v0.7.18 features and security
  kept, no feature loss, permissions identical, same signer.
- Old UI (v0.7.18) backed up for easy rollback if not liked.
## 0.7.18 — 2026-12-29 — full logs, never cut
- Why logs arrived cut (~50 lines): Share sent the log as long
  plain text, and the receiving app truncated it. PhoneLink
  itself held the full log.
- Share full log file: one phonelink-logs.txt attachment with
  EVERY entry since the last clear. Short note text only; the
  file is complete. Provider serves exactly that one cache file,
  read-only, not exported, grant only to the app you pick.
- After you come back from sending, PhoneLink asks "Logs sent
  to Muse?" — Clear sent logs removes exactly the entries that
  were sent (hash-checked; entries logged after stay), Keep logs
  deletes nothing if you cancelled. Next share starts fresh.
- Copy all logs copies the full snapshot, then asks the same
  clear question (clipboard text stays either way).
- Log safety cap raised 1000 entries/256 KB -> 5000/1 MB so a
  since-last-share log is not trimmed in normal use; header
  warns if the cap is ever hit. Secrets redaction unchanged:
  pairing code/token/PIN/IPs never in the file.
- Permissions identical to 0.7.17, same signer.
APK 0.7.18 code 28, 1447399 bytes, SHA-256 cf9a1d0de64e6b06151071b734be62b3e4f7dd62f480ca1da2192e2061325fb4, same signer.

## 0.7.17 — 2026-12-29 — intensive security test fixes
- 4 audit rounds (auth/crypto, lock/gallery, call/screen/STOP,
  update/logs/permissions). No auth bypass/replay/downgrade found.
- Fixed: phantom call notification after STOP/End; brother could
  not call MY PHONE after one outgoing call; stale Smooth consent
  never expired; Accept STOP/Fully OFF UI lied on failure; lock
  usage-race bypass; overlay thread races; installer-name spoof;
  truthful blocked/gallery replies; private-Wi-Fi-only peers;
  lockout map-full fail-closed; gesture after STOP window;
  update grant to all APK handlers; same-version fingerprint
  swap; slow-drip update downloads; log redaction gaps; pairing
  secret plaintext fallback (now fail closed); unused multicast
  permission removed; gallery camera/file-manager coverage wider.
- Honest residuals: debug signer (keystore now chmod 600),
  gallery/PiP/split best-effort (fragments cannot be told apart
  without reading content), Settings force-stop always possible,
  Parent PIN should be set. Not real-phone tested yet.
APK 0.7.17 code 27, 1439207 bytes, SHA-256 891fc1a26a77a9dec67cf48cf37431afe61629c282274833ce729058a5bb48dc, same signer.

## 0.7.16 — 2026-12-28 — screenshots + both update paths
- Screenshots allowed on normal screens. FLAG_SECURE only while
  pairing code/token/QR is actually shown; cleared on hide,
  auto-hide, or leaving to a dashboard (secrets re-masked).
  Why it was restricted before: both dashboards were FLAG_SECURE
  because pairing secrets live there — too broad, now scoped.
- BOTH updates stay: manual GitHub Releases APK + in-app online
  update. Root PhoneLink.apk bridge restored; update.json points
  to the root raw URL so v0.7.14 (root-only) accepts it again.
  This build accepts either exact official URL (root raw, no
  redirect; or version-bound release asset, one redirect hop to
  GitHub asset hosts), then SHA-256 + package + signer + version.
- Every publish: new Release + APK asset, root APK replaced,
  update.json last, README version + preview updated.
APK 0.7.16 code 26, 1439207 bytes, SHA-256 1f048755a8afdaedafde2fd31006fba2c10e8e10db50dd6271e70ac54d48c3aa, same signer.

## 0.7.15 — 2026-12-28 — crash fix + instant view + no timer
- Crash fix: every startForegroundService() now calls
  startForeground() first (repeat ACTION_LISTEN crashed v0.7.14).
- Smooth declined now says why plainly (Cancel/timeout/blocked).
- Brother call: no End anywhere (screen/notification/overlay),
  Back cannot cut call, Decline only pre-answer auto-answer OFF.
- View screen now = instant No-popup by default, no permission
  ask on brother phone. Smooth optional, needs Start now once
  (Android consent cannot be bypassed).
- Timer/rules removed completely: per-app/daily/bedtime/schedules
  gone, old rules cleared on update. Lock/Unlock + gallery stay.
- Accept STOP switch beside Call/Video: grey OFF, green ON when
  brother requests STOP, tap to turn OFF both.
- APK moves to GitHub Releases; online update uses the exact
  version-bound release asset URL (one redirect hop to GitHub
  asset hosts, SHA-256 + signer verified). NOTE: v0.7.14 only
  accepts the old root APK URL, so install v0.7.15 once from
  Releases manually; later updates are in-app again.
APK 0.7.15 code 25, 1435111 bytes, SHA-256 f8f35282c15a4ff52801ea517df390fa8ba21499696baccc9f454cac9ee35bf3, same signer.

## 0.7.0 — 2026-12-28 — Muse Round 3 polish + attack
Features (no new permissions, pirate theme, English, visible consent):
- Dashboard: connection banner (connected/connecting/off + reply ms),
  stat cards (battery/today/locked/Wi-Fi), 7-day column chart + week
  average, usage % shares, empty states everywhere (apps/search/usage/
  history/timeline/request).
- Apps: search (name/package/category) + sort (most used / name /
  locked first / limit nearly done); list cached with icons decoded
  once, render capped, fake-server entries capped/deduped/cleaned.
- Weekday/weekend schedule presets (School/Strict/Relaxed/OFF): fixed
  bundles in Rules, controller picks a name only; day from anchored
  rules clock; manual bedtime/daily/clear turns schedule OFF and says so.
- Request more time: brother asks +15/+30 on his dashboard or the
  LOCKED screen (time-finished only — bonus cannot open lock/bedtime),
  controller sees request card (status + 45s quiet poll while open and
  connected; no push if MY PHONE app is closed) and approves/denies.
  One pending, 10-min ask cooldown (cancel/deny does not reset it),
  2h expiry, exact random id consumed atomically (no double grant),
  bonus cap respected, both phones notified/logged.
- Reward bonus +15/+30 with fixed reasons (homework/chores/reading/
  good behaviour), same 600m/day cap, logged + brother notified.
Round 3 attack (local simulation + code audit, no real phone/network):
found+fixed schedule daily-limit bypass on app open (accessibility
fast-path used manual daily limit, not effective schedule limit);
request cooldown future-clock lockout; rate-limit error clearing the
request card; quiet-poll status spam + poll leaking past activity
destroy; search paste flood; fake brother phone UI floods via STATUS
strings / USAGE categories+overflow / HISTORY entry count. Simulation
all-pass: request spam/replay/expiry/cap, schedule table, reward
allowlist, search/sort, proof + cross-port + code-only 200k brute,
AES-GCM replay/tamper/direction (Java), permission audit identical.
APK 0.7.0 code 10, 8,834,182 bytes, manual build, signature v2/v3
verified, same signer as 0.6.1 (updates in place), permissions
identical to 0.6.1. 0.6.1 backed up. Not yet run on a real phone.

## 0.6.1 — 2026-12-28 — Muse Round 2 intense attack + fixes
Local simulation + full code audit of the 0.6.0 rules layer (no real
phone/network attacked). Found+fixed: essential-app substring spoof
(com.evil.launcher.* skipped all rules) and Settings open in bedtime
(clock change / disable Accessibility) — essential is now exact system
dialer/launcher/emergency/clock only; wall-clock jump no longer moves
bedtime/daily/bonus (anchored to elapsed time, jump logged); usage
counted in seconds (59s x 100 apps was counted as 0) and time rules
fail closed if Usage access is revoked; 1.5s block debounce reopen
bypass; timeline poisoning (alternating events, fake app-label lines)
via sanitize + dedupe + 12/min cap; invalid rules values were coerced/
defaulted (bonus -5 gave +15, daily 999999 gave 1440) and optInt type
confusion — now strict whole-number ranges; unlimited fake-package
storage bloat (caps 200/50/200, installed check, synchronized writes);
no post-auth rate limit (120 cmd/min/conn + expensive/popup/rules
cooldowns); preset batch write, never loosens stricter limits, exact
category list (no substring spoof); Focus/Study twice locked apps
forever (restore-set overwrite); always-allow Settings/installer and
limits on essential/always apps rejected; file .part disk-fill,
overwrite-delete, cross-connection hijack, tiny-chunk flood, .apk
receive blocked, 50-file/100MB quota; STOP now also stops screen
sharing, screen per-IP cap + 60m stream cap, 12h session cap; IPv6
/64 lockout key, monotonic deadlines/lockout; clipboard-get cap,
icon/screen bitmap-dimension caps, notification-title sanitize.
APK 8.8MB (8,809,582 bytes) manual build, v0.6.1 code 9, signature
v2/v3 verified, same signer as 0.6.0 (updates in place). 0.6.0 APK
backed up as PhoneLink-0.6.0-backup.apk. Not yet run on real phone.

## 0.6.0 — 2026-12-28 — Muse family rules (limits, bedtime, reports)
Inspiration only (no copied assets/text): Google Family Link, Qustodio,
Bark, AirDroid all centre on per-app limits, bedtime/downtime, bonus
time, always-allowed apps and daily/weekly reports. Bark-style message
scanning and location were NOT added (visible-consent design).
- New Rules.kt (no new permissions): per-app daily limits (long-press
  app in grid: 30/60/120/off), daily total limit (2h/4h/off), bedtime
  (preset 10pm-7am or custom HH:MM-HH:MM), bonus time +15/+30m today
  only, always-allowed apps (work in bedtime/daily; manual lock wins),
  Phone/Settings/Clock/launcher always work in bedtime.
- Enforcement: Accessibility checks on app open + 60s checker while
  control ON; LOCKED screen now shows the reason (locked / bedtime /
  app time finished / daily finished). Android usage stats can lag a
  few minutes, so a block can land a little late — honest limit.
- Quick presets: Study 60m, Social 30m/day, Games 60m/day, Video
  60m/day (by app category), Bedtime, Clear time limits.
- Reports: usage today with total, category totals (Games/Social/
  Video...), app names + limit badges; last-7-days chart with top app;
  activity timeline (connect, lock, limit, bedtime, blocked...) shown
  on BOTH phones — brother sees the same list, nothing hidden.
- Dashboard health: reply ping ms, Wi-Fi signal strength/Mbps,
  control uptime, version, today screen time, rules summary.
  Brother screen: Family rules card + timeline card.
- App grid badges: category, used today, limit, always-allowed.
- APK 8.4MB manual build, v0.6.0 code 8, signature v2/v3 verified,
  same signer as 0.5.1 (updates in place). Not yet run on real phone.

## 0.4.0 — 2026-12-28 — Muse encrypted protocol + app-lock UI + rich features
- Crypto.kt: code + 80-bit long token, HMAC challenge-response both ways
  (secret never sent, fake server rejected), AES-256-GCM per message with
  direction+counter AAD (replay/tamper rejected). Screen frames encrypted.
  Lockout (5 fails) unchanged. Retest simulation: sniff no plaintext,
  replay/tamper rejected, code-only brute 200k found nothing.
- App lock UI: APPS returns icons + locked flags; controller tap/long-press
  toggles lock; BlockActivity big LOCKED screen; locking foreground app
  blocks immediately; unlock from controller only.
- Features: dashboard + battery bar, usage chart, Focus 30m auto-unlock,
  clipboard send/get, file/photo send chunked encrypted (25MB cap,
  PhoneLinkReceived folder + notification), 24-wallpaper pack remote set,
  torch strobe. Original pirate/sea anime launcher icon all densities,
  sea-navy accent. APK 8.4MB, manual build, signature verified.
- Not yet run on real phone.

## 0.3.1 — 2026-12-28 — Muse security hardening + first APK build
Auth rate-limit lockout (5 fails -> 60s+, also screen port), SecureRandom
pairing code, constant-time compare, max 4 connections, 8KB line cap,
allowBackup=false, cleartext off, generic NSD name, package-name
validation, androidx removed (platform Notification.Builder).
APK built manually (aapt2+kotlinc+d8+apksigner, Gradle daemon broken
here), 725KB, debug-signed, signature verified. Remaining risk: plain
TCP on LAN (sniff/fake-server) — encrypted protocol is next version.
See PhoneLink-security-report.md. Not yet run on a real phone.

# Changelog

## 0.3.0 — 2026-12-28 — Muse family-control upgrade (little brother phone)
Visible consent only, no hidden spy mode.
- Side panel UI: always-visible QUICK column (BACK/HOME/RECENTS/LOCK/
  STATUS/VIEW) beside the scrolling controller page.
- Instant navigation: persistent paired socket (tcpNoDelay) reused for
  every command instead of connect-per-tap; auto-reconnect on drop.
- Saved pairing: controller saves IP+code after first successful connect
  (opt-in checkbox, untick forgets), auto-reconnect STATUS ping on open
  with retry/backoff. Controlled: START_STICKY service, NSD re-advertise
  on Wi-Fi return, opt-in auto-start after reboot (BootReceiver, default
  OFF, ON notification still permanent).
- Screen view with MediaProjection consent: SCREEN_VIEW_REQUEST opens
  ScreenShareActivity on controlled phone -> system "Start now/Cancel"
  popup -> ScreenShareService (mediaProjection FGS, permanent sharing
  notification + Stop) streams ~5fps downscaled JPEG on port 8766 after
  pairing-code auth; controller View screen renders frames in ImageView,
  Stop view disconnects. Silent view impossible by Android design.
- Uninstall request: UNINSTALL_APP opens ACTION_DELETE system
  Uninstall/Cancel confirmation on controlled phone; holder taps
  Uninstall. Silent delete needs device-owner — explained, not done.
- Manifest: FOREGROUND_SERVICE_MEDIA_PROJECTION, REQUEST_DELETE_PACKAGES,
  RECEIVE_BOOT_COMPLETED; ScreenShareActivity/Service + BootReceiver.
Version 0.2.0 -> 0.3.0 (code 3). Not built here (no Android SDK);
build in Android Studio, expect possible small compile fixes.

## 0.2.0 — 2026-12-28 — Muse full-control expansion
Controller buttons + controlled handlers: volume up/down/mute/unmute/set %,
brightness up/down/set % (WRITE_SETTINGS), flashlight on/off/toggle, ringer
ring/vibrate/silent, DND on/off, media prev/play-pause/next, Home/Back/
Recents/shade/quick-settings (accessibility global actions), screenshot
(accessibility, saved on controlled phone, not sent), open/close app
(close = Home + kill background; Android blocks true force-stop), Wi-Fi/
Bluetooth/airplane/data settings panels (Android 10+ blocks direct toggle),
wake screen, find-ring 10s, vibrate, expanded status (charging, volume,
brightness, ringer, torch, foreground app, free storage), optional
notification titles (listener permission, last 20, memory only).
Permissions 4–6 added (modify settings / DND / notification access), each
optional, errors name the missing grant. No PIN unlock (impossible).
Size: coroutines dep removed, only androidx.core; APK expected a few MB,
far under 500 MB. Visible consent + pairing unchanged.
Not built here (no Android SDK); build in Android Studio.

## 0.1.0 — 2026-12-28 — Muse starter
One-APK controller/controlled, same-Wi-Fi TCP + NSD discovery, 6-digit pairing,
status/battery, device-admin phone lock, accessibility app lock, usage stats.
Visible consent only. Not built here (no Android SDK); build in Android Studio.

## 0.5.0 — 2026-12-28 — Muse UI redesign + security retest
- First screen: MY PHONE / BROTHER PHONE big cards, dark sea + gold pirate
  theme. Simple English tutorial wizard per role (progress dots, Back/Next/
  Skip, permissions one by one with why). Controller dashboard cards, app
  icon grid with LOCKED/open badges, polished quick panel (no text wrap).
  Brother screen: ON/OFF status, IP/code/token with Copy, permission
  checklist with real ✅ ticks, role switch, tutorial replay.
- Added UNLOCK_ALL command + Disconnect button. Encryption/app-lock kept.
- Security fixes: file-name leading dots stripped (no ".." names), file
  receive synchronized. Attack simulation retest passed (see report).
- APK 8.4MB manual build, signature v2/v3 verified. Not yet run on phone
  with new UI; first install is the real test.

## 0.5.1 — 2026-12-28 — Muse intense attack test + fixes
Local simulation + full code audit (no real phone/network attacked).
Found+fixed: screen-port unbounded readLine memory flood; slowloris
(absolute 10s handshake deadline, per-IP conn cap 2); malformed packets
now count toward per-IP lockout with decay (was global, attacker locked
legit user); STOP closes live sockets; new code/token kicks live
control+screen sessions (pairing re-checked per command/frame);
cross-port proof reuse blocked by purpose domain separation in
sessionKey/proof ("control"/"screen"); controller reply line cap 2MB;
file receive .part+rename (no overwrite/partial); token removed from
clipboard copy; screen slot taken only after auth; counter rekey at 1M;
strobe single-thread guard; Throwable-safe dispatch.
APK rebuilt manual, 8.4MB, v0.5.1 code 7, signature verified.
See PhoneLink-security-report.md. Not yet run on real phone.

## 0.7.1 — 2026-12-28 — Muse Round 4 final (hardest attack + perf/battery)
No new features/permissions. Found+fixed: authenticated idle link was
dropped after 20s while request poll is 45s (reconnect churn, first tap
after idle often failed) — idle now 120s; picked file was fully loaded
into memory before the 25MB check (huge file = OOM crash on MY PHONE) —
now streamed with hard cap; per-IP connection maps (control+screen)
grew forever with rotating IPv6 addresses — entries removed at zero;
usage-stats query ran on every app switch/60s check/STATUS — cached
30s (block can be ~30s later, Android usage already lags minutes);
APPS reply could exceed controller 2MB cap (150 apps x 60KB icons) —
now 120 apps, icon cap 10KB, labels computed once; USAGE reused its
query instead of a second one; screen-view handshake could hang
forever on a fake server — 10s timeout (paired static screen unaffected);
activity destroy leaked socket/thread — now cleaned up; turning a
schedule off via manual bedtime/daily now shows the resulting rules
(old manual values resurface — no surprise). Perf audit: no wakelock
held (3s wake only), no background poll on brother phone, 60s rule
check only while control ON, 45s request poll only while MY PHONE
dashboard open+connected, screen stream ~5fps/540px/60m cap only with
consent, APK 8.5MB mostly 24 wallpapers (7.5MB). Regression: Java
crypto 14/14 (cross-port/who, wrong code/token, 200k code-only brute,
replay/direction/tamper/truncate), logic 39/40 (1 test expectation
wrong: "a.b" is a valid package shape, installed-check guards it),
static audit clean (no shell/WebView/cleartext/backup), permissions
identical to 0.7.0. APK 0.7.1 code 11, 8,834,182 bytes, signature
v2/v3 verified, same signer (updates in place), 0.7.0 backed up.
Preview mock: your_files/phonelink-0.7-preview.png (mock, not screenshot).
Not yet run on a real phone.

## 0.7.2 — 2026-12-28 — Logs + QR pairing + full cyber test
- LOGS section near top of both dashboards (+ role screen): timestamped
  events/errors, Copy all / Copy errors only / Share / Clear (confirm),
  header with version/Android/model/role. App-private file, max 1000
  entries / 256KB, dedupe + 180/min rate limit, newline-injection
  flattening, secret redaction (code/token/password/OTP/proof/blobs),
  payloads never logged (clipboard/file/notification/QR). Uncaught
  crash handler persists stack trace for copy after reopen.
- QR pairing (ZXing core 3.5.3, libs/, SHA-1 verified from Maven):
  brother phone Show pairing QR hidden by default, 60s auto-hide,
  hide on leave, FLAG_SECURE while visible, "QR = password" warning.
  MY PHONE in-app Camera2+ZXing scanner; CAMERA permission optional,
  requested only in scanner, frames in memory only, no storage.
  Strict payload PLINK1|privateIPv4|6digit|token; URLs/public IP/
  extra fields/malformed rejected. Scan fills boxes only, masked
  confirmation, user taps Connect (no silent auto-connect).
- Full cyber round: 200k brute, sniff/replay/tamper/cross-port, fake
  peers, malformed/oversized, flood/slowloris caps, log flood/
  injection/leakage, 16 malicious QR payloads, QR roundtrip,
  file/package/rules/clock/lockout regressions, permission audit.
  All passed, no new hole found. APK code 12, signature v2/v3 same
  signer, 0.7.1 backed up. Preview: phonelink-0.7.2-preview.png.
  Not yet run on a real phone.

## 0.7.3 — 2026-12-28 — Simplify + touch control + Disconnect/Fully OFF + gallery block
- Settings-style sections: Connection, Main control (Wake+Lock together),
  Screen + touch, Status, Apps, Rules, Volume/Sound (slider),
  Display/Light (slider), Connection/Settings panels (open panel only;
  Android blocks direct Wi-Fi/Bluetooth/airplane/data toggles).
- Touch control only during consented screen-view session: tap/swipe/
  long-press on controller picture, normalized coordinates with
  letterbox correction, HMAC proof bound to screen session key + exact
  counter, 250ms/120-per-min rate limits, max 2 gestures in flight.
  Blocked on lock screen and PhoneLink/Settings/installer/permission/
  SystemUI foreground. Accessibility canPerformGestures=true,
  canRetrieveWindowContent stays false. No remote unlock, no PIN use.
- Disconnect vs Fully OFF: Disconnect closes controller socket/view
  only (brother ON waiting). Fully turn OFF (confirmation dialog)
  sends authenticated CONTROL_OFF; brother service/screen/discovery/
  rules checker stop, auto-start disabled, no remote restart path,
  START on brother phone required. Brother UI: ON waiting vs OFF.
  No polling on MY PHONE (request poll removed).
- Block gallery / photo picker toggle (Rules, default OFF, controller
  or brother local UI): exact system picker/DocumentsUI/gallery
  packages blocked with LOCKED screen. WhatsApp/Telegram permission
  settings shortcuts for denying Photos/media (strongest block).
  Internal media grids cannot be blocked without screen reading.
- Removed clutter + server-side rejection: wallpaper (assets deleted),
  school/study/focus presets, schedules, request/reward/bonus, chart,
  timeline, file/clipboard, notification titles, screenshot, uninstall,
  media/DND/shade/quick commands. Old removed-feature state cleared.
  NotifListener + REQUEST_DELETE_PACKAGES removed. APK ~1.3MB.
- Cyber test: Java simulation 35/35 (200k code-only brute, sniff,
  replay/tamper/cross-port, fake peers, gesture proof/replay/flood/
  coordinate injection/expiry), static audit 90 checks then gallery
  logic checks (spoof picker names, toggle, permission-UI exemption).
  Preview: phonelink-0.7.3-preview.png. Not yet run on a real phone;
  touch coordinate mapping is the main untested part.
- Real-phone v0.7.2 bug fixes: QR manual Y-plane rotation (synthetic
  0/90/180/270 decode test), scan timer cancel + decode-error dedupe;
  APPS 32px cached icons + total budget + 30s timeout + in-flight
  guard + error-reply handling; screen-view state machine
  (waiting/ready/connecting/connected/declined/timeout, duplicate
  guard, bounded connect retry, touch only when connected); open app
  only from Apps list, empty package sends nothing; cooldown countdown
  buttons; log LAN-IP masking. Audit now 102 checks, attack sim 35/35,
  QR/IP regression 6/6.

## 0.7.4 — 2026-12-28 — Resilience + queue + phone-to-phone update
- Real-phone v0.7.3 log: LOCK then ECONNREFUSED spam. Root cause NOT
  proven (brother log needed): service OFF/crashed/OEM-killed/IP change.
  Fixes: desired-state separate from running state; server socket
  rebind loop with backoff; START_STICKY + watchdog alarm +
  Accessibility watchdog + MY_PACKAGE_REPLACED restart, all gated on
  desired ON (STOP/Fully OFF never revived); boot stays opt-in;
  heartbeat + brother UI ON/OFF/stopped states; battery-Unrestricted
  check/button + Status field; tap-START notification if restart refused.
- Bug found: auth-fail handler called itself recursively (stack
  overflow on bad handshake); fixed to record lockout failure.
- Controller: no 5-attempt STATUS spam; single-flight reconnect with
  5–60s backoff, clear OFF/unreachable banner, deduped error logs;
  saved-pairing IP-change discovery (private IP, max 3 candidates,
  pairing proof required before trust).
- APPS: brother metadata cache 10min + prewarm, fresh lock/usage
  overlay; controller cache + instant render; optimistic lock/limit
  cards, command queue coalesces latest state per app, no full APPS
  reload after lock/unlock/limit/unlock-all; rules cooldown removed
  (120/min cap remains).
- Phone-to-phone update (no GitHub): MY PHONE picks PhoneLink APK,
  validates package/signer/version/size/SHA-256, sends chunked over
  authenticated encrypted connection with progress; brother verifies
  hash/package/signer/newer-version, stores in private cache, shows
  Install button + notification; Android installer, user tap, no
  silent install; START again after install. MY PHONE still updates
  via Muse link/QR. New permission REQUEST_INSTALL_PACKAGES.
- Logs: version-change marker; IP masking/secrets unchanged.
- Cyber: static audit 141/141, update/queue/backoff attack sim 15/15
  (fake conn, tamper, signer, downgrade, oversize, flood, replay).
  APK code 14, same signer, 0.7.3 backed up.

## 0.7.5 — 2026-12-28 — Online update + hard encryption v3
- Online update both roles: Check button + auto-check max once/day
  on app open, checking/up-to-date/available+notes/downloading %/
  ready Install/error retry UI. Source: public repo
  for-testingxd/PhoneLink (user made it public; no secrets/token/
  pairing in repo), raw main/update.json + main/PhoneLink.apk.
  Exact HTTPS URLs only, redirects rejected, manifest 16KB cap +
  strict fields, newer versionCode + replay guard (max-seen),
  APK 50MB cap, SHA-256 + package + signer + version match,
  Android installer user tap, brother START again after install.
  No GitHub token/account/password anywhere.
- Hard encryption protocol v3: ephemeral X25519 per session
  (pure Kotlin RFC7748, all Android versions), HKDF-SHA256 with
  pairing-secret salt deriving separate enc/gesture/update/proof
  keys, transcript binds purpose+nonces+both ephemeral keys,
  small-order rejection, constant-time proofs, key wiping,
  AES-256-GCM + exact counters kept, random 96-bit IV per
  message/frame. Forward secrecy: captured traffic cannot be
  decrypted later even if pairing token leaks. Old protocol
  downgrade rejected on control + screen: BOTH phones update to
  0.7.5 together; code/token format unchanged, no re-pair.
- Phone-to-phone update kept, now UPDATE_END carries HMAC proof
  under the derived update key. Fully OFF/encryption/features kept.
- Cyber: X25519 RFC vectors + symmetry/small-order JVM test OK;
  attack sim + static audit 44/44 (MITM epk swap, fake peer,
  replay, forward secrecy, evil host/http/other-repo manifest,
  downgrade/same/replay/oversize/malformed manifest).
- APK code 15, same signer, 0.7.4 backed up.

## 0.7.6 — 2026-12-28 — WhatsApp camera gallery-strip bypass fix
- Bug (real phone photo): WhatsApp camera showed gallery thumbnail
  strip despite Block gallery ON, because only system picker/gallery
  packages were blocked.
- Fix: when Block gallery ON, WhatsApp (com.whatsapp, .w4b) and
  Telegram (org.telegram.messenger, .web, org.thunderdog.challegram)
  internal camera/gallery/media-picker activities LOCK, matched by
  Accessibility window-state package + activity class only
  (camera.CameraActivity, gallerypicker.GalleryPicker/MediaPicker,
  mediaview, PhotoPicker/PhotoViewer/MediaActivity patterns).
  Normal chat/home classes exempt. No content reading:
  canRetrieveWindowContent stays false.
- LOCKED screen re-checks with blocked class (chat allowed must not
  auto-close it). Toggling ON while camera already open blocks
  immediately; minute rule check also uses foreground class.
- Brother log while block ON: foreground pkg+class (deduped) and
  BLOCKED gallery-camera pkg/class. No content logged.
- Controller toggle: clear ON/OFF confirmed by brother STATUS/RULES/
  reply; rapid taps coalesce, latest final state wins, pending state
  shown until confirmed.
- Hard encryption v3, online update, phone-to-phone update, Fully
  OFF no-revive kept. Cyber/logic test 44/44 (spoof pkg/class, chat
  normal, OFF allowed, WA/TG camera blocked, toggle race, no content
  permission). APK code 16, same signer, 0.7.5 backed up.
- Honest limit: Telegram internal fragments may not change activity
  class; renamed WhatsApp activities need brother log class. Denying
  Photos/media permission remains strongest block.

## 0.7.7 — 2026-12-28 — Rapid taps, foreground lock, screen view no popup
- Bug (real log 15:12-15:19 IST): rapid OPEN_APP / SETTINGS_PANEL taps
  earned repeated "too fast, wait 2 seconds" errors. Fix: controller
  coalesces popup commands (OPEN_APP, APP_SETTINGS, SETTINGS_PANEL,
  FIND_RING, VIBRATE, SCREEN_VIEW_REQUEST) latest-wins with silent
  2.1s spacing and "⏳ Opening…" card state; brother server dedupes
  same command inside 2s (OK) and queues a different one latest-wins
  (OK queued) instead of erroring. Expensive STATUS/APPS/RULES repeat
  returns cached reply. 120/min post-auth abuse cap kept. Identical
  log lines dedupe within 10s even when interleaved; quiet STATUS
  polls log state changes only.
- Bug (photo 15:17 IST): YouTube card LOCKED (9h43m/30m) but brother
  still watching Shorts. Fix: LOCK_APP/LIMIT_SET enforce foreground
  block immediately + retries, Accessibility rechecks foreground
  every 5s, rule check every 15s, LOCKED screen rechecks unlock
  every 3s. Brother log: LOCK_APP pkg/foreground/class/accessibility,
  BLOCKED locked-app pkg reason. STATUS reports accessibilityOn;
  controller warns clearly if Accessibility OFF (then LOCKED screen
  cannot show — honest limit). Exact package from lock list only.
- Screen view: Accessibility takeScreenshot (Android 11+) after
  one-time setup grant — no per-session Start-now popup. Persistent
  notification with Stop while viewing, brother UI viewing state,
  controller Stop/cancel ends immediately, auto-stop on disconnect
  and 60min, encrypted frames to paired controller only, no
  recording/storage. Adaptive ~3-5fps with screenshot-rate backoff.
  Fallback: MediaProjection consent popup on Android <11 or
  Accessibility OFF/unavailable, with clear message. Controller:
  waiting countdown 60s, Cancel button, plain declined/timeout
  reason, auto-connect when ready.
- UI clarity: app cards show "🔒 LOCKED" vs "🔓 Not locked" (was
  confusing "🔓 open"); help line: Tap card = lock/unlock, Open
  button = open on brother phone, long-press = daily limit.
- Gallery-camera block, hard encryption v3, online update kept.
  Cyber/logic test 32/32 + foreground-lock 10/10 (rapid flood,
  latest-wins, dedupe/queue, 120 cap, replay counter, spoof pkg).
  APK code 17, same signer, 0.7.6 backed up.

## 0.7.8 — 2026-12-28 — Wrong-app LOCKED + WhatsApp gallery fix
- Bug (voice 15:55 IST): locked YouTube still opened; LOCKED screen
  appeared later inside PhoneLink. Root cause: LOCKED activity was
  launched into PhoneLink's task and periodic checks trusted stale
  tracked foreground. Fix: LOCKED is now an Accessibility overlay
  over the locked app itself; before showing, fresh usage-event
  foreground proof must exactly equal the blocked package;
  own/launcher/SystemUI/Settings-permission foreground is never
  blocked; foreground change / PhoneLink resume dismisses LOCKED
  immediately; fallback BlockActivity has its own taskAffinity and
  wrong-foreground self-dismiss. Brother log: BLOCKED decision
  shown/skipped/dismissed pkg/foreground/class/origin, locked-app
  foreground pkg/class/locked/limit/accessibility (deduped).
- Bug (voice 15:56 IST): gallery block ON but WhatsApp gallery
  photos still showed. Fix: any WhatsApp/Telegram activity class
  containing gallery/media/picker/camera/photo/video/attach is
  blocked; chat/home/conversation/call classes allowlisted;
  immediate enforce on toggle ON + 5s recheck; foreground pkg/class
  logged on every change while ON. Honest limit: internal fragments
  inside one LaunchActivity class cannot be told apart; log proves
  it, Photos-permission deny remains strongest step.
- No remote-update feature (cancelled). Logic/cyber test 26/26 +
  static audit (overlay, fresh gate, spoof packages, chat allowed,
  gallery OFF allowed, no content reading). APK code 18, same
  signer, 0.7.7 backed up.

## 0.7.9 — 2026-12-28 — Smooth screen + voice intercom + battery
- Screen view two modes: Smooth (MediaProjection hardware capture,
  virtual display max 720 wide, target 30fps, brother taps Start
  now once) and No popup (Accessibility screenshot, 480 wide,
  target 10fps). Latest-frame-only pipeline (old frames dropped,
  never queued as lag), unchanged-frame skip, adaptive JPEG
  quality 55-70, decode off UI thread with coalesced draws, live
  fps + lag readout on controller, rotation resize, mode switch
  stops old stream first, unknown mode rejected.
- Voice intercom: MY PHONE Call brother auto-answers on brother
  phone (setting in brother setup, default ON explained in
  tutorial; OFF = Accept/Decline). Brother can call MY PHONE;
  controller taps Accept. Speaker ON by default, audio focus
  ducks/pauses other media, full-screen call UI + Accessibility
  overlay bar (End/Mute) over YouTube/game, wake screen during
  call only. Timer mm:ss, Mute/Speaker/End both sides, End stops
  mic instantly. PCM16 16kHz 20ms packets, AES-256-GCM exact
  counter (replay/tamper rejected), paired X25519 purpose "call",
  call flood cap 3/min, no-answer 30s, mic permission only for
  calls, visible notification, no recording/storage.
- Battery: idle brother service event-driven (socket accept),
  foreground recheck only when rules active + screen on (else
  60s cheap check), rule check 15s with rules / 60s without,
  heartbeat 60s, wake locks only during call/screen/lock moments
  with timeouts, no keepalive spam, controller listener is a
  blocking socket (no polling). Fully OFF = zero background.
- Logic/cyber test 33/33 + static audit. APK code 19, same
  signer, 0.7.8 backed up.

## 0.7.10 — 2026-12-28 — Security+stability, live status, video call, UI
- H1-H7/M1,M4-M8 audit fixes: authenticated-session ownership (unauth
  LAN connect cannot kill screen/call), call packet-loop every-exit
  end + heartbeat ping/12s timeout + 60-min cap + exact packet
  size/rate caps, controller listener auth-only ringing, brother
  accept-loop until paired caller, central stopEverything (STOP/
  Fully OFF/pairing reset stop mic/camera/screen, desired gates),
  auto-answer stays default ON (user choice) with mute preserved,
  visible End, 60-min cap; empty screen mode rejected, No popup
  high-importance notification; global handshake rate/concurrency
  cap, locked lockout entries never evicted, consent decline
  cooldown 60s + ready expiry 90s + SCREEN_STOP cancels retries,
  async END (blocked write cannot delay mic stop), client absolute
  handshake deadlines, LOCK_APP protected/not-installed guard,
  update abort on disconnect, commit() security state, token
  tap-to-reveal + FLAG_SECURE brother dashboard.
- Stability: sync end reasons, heartbeat keepalive, MIUI consent
  (bring-to-front + full-screen notification, shown/granted/denied/
  timeout logs), controller "Waiting brother tap Start now"
  countdown, cancel stops retries, version-mismatch warning,
  screen ready+mode proof before connect.
- Brother live status card (MY PHONE home middle): ON/OFF, current
  app label, screen on/off/locked, battery, Wi-Fi, last seen,
  call/screen state; refresh on connect + every 10s while app open
  and connected only. Paired STATUS only, no content reading.
- Video call: front camera + voice both ways, brother auto-answer
  like voice, timer, Mute/Camera-off/End both sides, visible
  notification/camera indicator, encrypted latest-frame JPEG
  (~8fps adaptive low res/quality, exact-counter AAD), fake-frame
  guards, no recording, camera permission denied = voice-only.
- Logs: filter chips All/Errors/Call/Screen/Apps/Gallery/Update/
  Link/Wake-Lock, grouped sections, latest error pinned per
  section with count, Copy latest errors only + full copy kept.
- UI: dark navy rounded cards, pirate header + version pill +
  settings, Connected/Live Link card, Quick Actions grid, Live
  Screen View (red STOP, fps/lag pill, sliders, Lock Now/Send
  Alert/App Drawer/Mute, Back/Home/Recents), Protection card,
  App Control locked-red/allowed-green. No function removed.
- Release gate: build OK, cyber/logic simulation 36/36, all 42
  commands dispatched, permissions diff = only
  FOREGROUND_SERVICE_CAMERA added, same signer, 0.7.9 backed up.
  NOT published to GitHub. Real-phone test still needed (below).

## 0.7.11 — 2026-12-28 — Second audit highs + Parent PIN
- LOCKED overlay poison fixed: own overlay/call/dialog/Block events
  return before foreground tracking; only MainActivity counts as
  PhoneLink foreground. Shade/PiP/split no longer dismiss LOCKED
  (transient SystemUI ignored, windows shape check, 5s re-block).
- Exemptions hardened: Settings/permission/installer/launcher/dialer
  need real system app; installer no manual/bedtime exemption;
  Settings-permission exemption 3-min absolute, no sliding, only
  from an allowed app; launcher/dialer bedtime-only (manual lock +
  gallery always win); default dialer/launcher change logged.
- WatchdogReceiver split exported=false; exported BootReceiver only
  protected broadcasts. Install tap re-hashes + re-validates before
  installer grant, URI revoked after. Online update exact URL in
  download + prefs manifest revalidated. Picked APK deleted on every
  reject/cancel/finish; dead validation now gates.
- Gallery block: Photos-category apps + known file managers added,
  best-effort copy on both dashboards.
- Pairing: code+token masked tap-to-show (60s auto-hide) both
  dashboards, FLAG_SECURE both, password inputs no
  suggestions/autofill/long-press copy, code/token never to
  clipboard, saved pairing + brother code/token AES-GCM Keystore
  encrypted at rest (legacy plaintext migrated + deleted).
- Parent PIN (brother phone, optional, default OFF, deterrent only):
  salted PBKDF2 hash, gates STOP/gallery-off/role/new code/clear
  logs/auto-answer, 5 wrong = growing lockout, forgot = reset from
  paired MY PHONE.
- Log redaction broadened (underscore/JSON/Bearer/bare code/token,
  case-insensitive), dedupe map hard-capped. Accessibility
  description discloses screenshot screen view. Clock cumulative
  drift capped 5 min. QR camera lifecycle generation guard.
  Screen consent one-shot nonce. BlockActivity stale UI refresh.
- Signer unchanged (same debug cert, updates in place); keystore +
  password outside source/repo, build.sh reads env/local file.
- Retest: 69/69 local simulations + static + APK checks pass.
  Permissions identical to 0.7.10. Not published; not real-phone
  tested yet.

## 0.7.12 — 2026-12-28 — Medium-holes security round (local, not published)
- Parent PIN now also gates showing pairing code/token/QR, log
  copy/share, and auto-start OFF on the brother phone (hide stays
  free). MY PHONE shown code/token auto-hides after 60s.
- Split-screen: LOCKED is never dismissed while the locked app is
  still visible in a window and still blocked (central dismiss
  guard; periodic recheck clears it when split ends).
- Clock jump: usage query runs to max(wall, anchored) and extends
  back on a backward jump, so app/daily limits keep counting after
  a clock change instead of freezing up to 24h.
- Screen Decline/Stop: 60s cooldown now blocks BOTH Smooth and
  No-popup modes; brother Stop-sharing starts the cooldown;
  no mode switch out of waiting-consent.
- Online update: maxSeen saved only after a download is fully
  verified (never on manifest fetch), jump cap 10000 -> 100, and a
  poisoned stored maxSeen beyond the cap is ignored (self-heal).
- Pairing reset closes the live control socket immediately and
  pairing/desired state is re-checked after the blocking read,
  before dispatch (no one-more-command).
- IPv6 lockout key expands compressed forms before /64 grouping.
- Same signer, same permissions, UI unchanged. Not published;
  not real-phone tested yet.

## 0.7.13 — 2026-12-28 — Real-phone fixes + STOP approval (local, not published)
- App-lock stale LOCKED fix for ALL apps: removed wrong
  "2+ windows = split" heuristic (kept LOCKED over Home/recents
  after swipe-remove); only split divider / PiP proof keeps it.
  Recents clears overlay, 2s overlay recheck dismisses stale /
  no-longer-blocked, unlock rechecks only that package, overlay
  reason text refreshes when a limit still blocks after unlock.
  Controller shows LOCKED vs Blocked (rule) vs Allowed truth.
- No-popup screen faster: scale from hardware bitmap (no full-res
  copy), adaptive width 360-540 + quality 40-62, 50ms target with
  gentle 400ms-cap backoff, capture-start lag trailer, controller
  RGB565 decode + pending-frame recycle, honest real fps readout.
- Smooth consent front (MIUI): waiting-consent state + deadline
  set at request, wake screen, direct launch + retries, visible
  Accessibility tap-Open/Cancel banner fallback, countdown label,
  consentShown/notificationsOn in STATUS, plain fallback messages.
  Brother Start now still required; consent never bypassed.
- STOP approval: brother STOP sends a 5-min request; MY PHONE
  Approve turns OFF both, Decline/timeout keeps ON, 60s re-ask
  cooldown. Parent PIN local stop escape if set; Settings force
  stop always possible (not trapped offline). Controller Fully
  OFF unchanged (disconnects both).
- Same signer, same permissions. Retest 115/115 local checks
  (7-package generic lock simulation, STOP simulation, APK).
  Not published; not real-phone tested yet.

## 0.7.14 — 2026-12-28 — Call End controller-only
- Audio/video call End is MY PHONE only: brother phone has no End
  button on call screen, notification, or Accessibility overlay,
  and a brother END packet is ignored by the controller.
- Brother timer, visible notification, Android mic/camera
  indicators, Mute and Camera-off privacy controls stay.
  Decline remains only before answering (auto-answer OFF).
- Controller End ends both phones. 60-min cap, 30s ring timeout
  and heartbeat-loss safety ends remain.
- Cameras stay independent: controller camera can be OFF while
  brother camera is ON in a video call.
- Same signer, same permissions as 0.7.13.
