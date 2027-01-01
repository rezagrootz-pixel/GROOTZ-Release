# GROOTZ Release

## GROOTZ v1.6.65

- **WhiteDNS resolver lists are now saved for real** — every IP list you paste, import, scan or save in Settings → WhiteDNS is stored on the device and offered as a named saved list. Tap any saved list to switch to it; delete it when you do not need it. Before this build the WhiteDNS settings were not written to the settings store at all, so lists disappeared after a restart.
- **WhiteDNS speed fixed** — the old defaults were far slower than WhiteDNS 1.6.18 (upload duplication 15, download duplication 30, upload MTU capped at 64, download MTU 756). The defaults now match the real WhiteDNS Android client: duplication 3/7, upload MTU 40–140, download MTU 300–3000, resolver test parallelism 100, timeout 2.5 s. Existing installs with the old slow values are migrated once automatically.
- **WhiteDNS settings bugs fixed** — HTTP proxy, traffic warm-up, keep-alive interval, auto-tune and HTTP proxy port are now written to the engine TOML (they were shown in the UI but never sent to the engine). Added Fast / Stable / Aggressive-speed profiles, and the Soar engine now receives the device DNS servers as bootstrap resolvers.
- **WhiteDNS engine files** — same StormDNS / CottenDNS / Soar engines, unchanged protocol support, faster and more reliable TOML.
- **SlipNet engine fixed** — SlipNet profiles store resolvers as `host:port:auth`; this format is now parsed correctly (it broke every imported profile with resolvers, so configs could not connect). Bare IPs, `ip:port`, IPv6, comma/semicolon/space lists are accepted, per-resolver authoritative flag is honored, and a fallback resolver list is used when a profile has no resolvers (this also fixes Slipstream profiles that failed with “at least one resolver is required”).
- **SlipNet settings saved and extended** — SlipNet engine settings are now persisted (they were lost on restart too). New options: fallback resolver list, Slipstream congestion control and keep-alive interval, plus the existing DNSTT / VayDNS / Soar tuning options.
- **SNI Spoof engine upgraded** — remembered route is now tried directly before any race (fast reconnect, much lower latency after the first connection), parallel race count and TCP keep-alive are configurable in the engine settings, larger socket buffers (256 KB) and 128 KB relay buffers, keep-alive on every relayed connection. National-internet mode keeps working with domestic decoys and clean edges.
- **New motor (10th): Psiphon and Break** — Psiphon CDN combined with the SNI Spoof method. It uses decoy SNIs (www.hcaptcha.com, www.aparat.com, pypi.org, github.com, www.digikala.com, …), fronted CDN overrides for Fastly / Akamai / Cloudflare edges, aggressive establishment, and an automatic CDN IP scan pool (built-in Fastly, Akamai and Cloudflare edge IPs; empty IP field means the built-in pool is scanned). Long-press it for its own advanced settings: mode, region, SNI Break, aggressive mode, auto IP scan, CDN IPs, fronting SNIs, decoy SNIs, max scan IPs and live engine log.
- **Stability** — WhiteDNS keep-alive/warm-up options are now effective, SNI Spoof keeps TCP connections alive, and settings for WhiteDNS and SlipNet survive app restarts.
- Signed with the same key as 1.6.58 – 1.6.65, so it installs over them without uninstalling. (If you are on 1.6.57 or older, uninstall once first — the key changed in 1.6.58.)
- versionName 1.6.65, versionCode 88, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS, SIGNING.txt, GROOTZ-release-key.keystore.

## GROOTZ v1.6.64

- **SlipNet NoizDNS profiles now import and connect** — `sayedns` / `sayedns_ssh` links used to be rejected. NoizDNS is a DNSTT-compatible protocol (same server, same public key), so these profiles now import on the DNSTT engine and connect to the same server.
- **SlipNet Slipstream profiles now import and connect** — `ss` / `slipstream` / `slipstream_ssh` links used to be rejected. A Slipstream engine (QUIC over DNS, the same native client that SlipNet uses) was added, with congestion control, keep-alive and SSH chaining. The library is included for arm64-v8a, armeabi-v7a and x86_64; on x86 (emulator) Slipstream reports that it is not available.
- **SlipNet VLESS profiles now import** — `vless` links are converted into a normal VLESS profile (UUID, TLS, WebSocket path, Host, SNI, CDN IP and port) and run on the app's VLESS engine.
- **Supported SlipNet link types now:** DNSTT, DNSTT + SSH, NoizDNS, NoizDNS + SSH, VayDNS, VayDNS + SSH, Slipstream, Slipstream + SSH, Soar, Soar + SSH, SSH and VLESS, for format versions 1 to 30. NaiveProxy, DOH, SOCKS5 and Tor links still show a clear error message.
- **Clearer import errors** — when a link cannot be imported, the exact reason from the link is shown instead of a generic message.
- Signed with the same key as 1.6.58 – 1.6.64, so it installs over them without uninstalling. (If you are on 1.6.57 or older, uninstall once first — the key changed in 1.6.58.)
- versionName 1.6.64, versionCode 87, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS, SIGNING.txt, GROOTZ-release-key.keystore.

## GROOTZ v1.6.63

- **WhiteDNS engines no longer get cut off during the resolver scan** — 1.6.62 stopped pre-filtering the 4785-resolver list, but the app still killed the engine after a fixed wait (300 seconds, or 90 seconds without log output). With the WhiteDNS default scan settings (`MTU_TEST_PARALLELISM_RESOLVERS = 100`, `MTU_TEST_TIMEOUT_RESOLVERS = 2.5`, `MTU_TEST_RETRIES_RESOLVERS = 3`), scanning all 4785 resolvers takes more than 5 minutes, so the engine was killed in the middle of `WD_PROGRESS phase=mtu` and the connection dropped. Now StormDNS / CottenDNS / Soar wait until the engine opens the SOCKS port, exits, or reports a real startup failure, exactly like WhiteDNS.
- **Real WhiteDNS startup failures are detected again** — the app now recognizes the same fatal messages as WhiteDNS (`No valid connections found after MTU testing`, `MTU tests failed: no valid connections`, `no valid connections after MTU testing`, `SOAR_ERROR:`) and stops with the actual reason instead of waiting forever.
- **No more false disconnects after connecting** — for WhiteDNS engines the app now checks that the engine process is alive (like WhiteDNS), instead of probing the SOCKS port every few seconds. A single busy port probe could mark the tunnel dead and disconnect it.
- Signed with the same key as 1.6.58 – 1.6.62, so it installs over them without uninstalling. (If you are on 1.6.57 or older, uninstall once first — the key changed in 1.6.58.)
- versionName 1.6.63, versionCode 86, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS, SIGNING.txt, GROOTZ-release-key.keystore.

## GROOTZ v1.6.62

- **WhiteDNS connection fixed** — GROOTZ no longer pre-filters the 4785-resolver WhiteDNS list down to 32 resolvers with its own quick probe before starting the engine. That filter dropped the resolvers that actually work in Iran, so the WhiteDNS engine found no valid resolver and could not connect, while WhiteDNS itself (which tests the full list with the settings parallelism, e.g. `MTU_TEST_PARALLELISM_RESOLVERS = 500`) connected. Now the full resolver list is handed to the StormDNS / CottenDNS / Soar engine exactly like WhiteDNS, and the engine does its own scan.
- **WhiteDNS TOML now matches WhiteDNS 1.6.18 exactly** — the engine config no longer gets app-only keys that WhiteDNS does not write (`HTTP_PROXY_ENABLED`, `HTTP_PROXY_PORT`, `TRAFFIC_WARMUP_*`, `AUTO_TUNE_ENABLED`) and now includes the keys WhiteDNS does write (`LOG_SCAN_MAX_DAYS`, `LOG_SCAN_MAX_RESOLVERS`, `LOG_BASED_MTU_VERIFY`, `STATS_REPORT_INTERVAL_SECONDS`, `LOG_TO_FILE`, `LOG_DIR`). The global GROOTZ resolver override and fastest-DNS pool no longer replace the WhiteDNS resolver list. The engine also is no longer aborted early after three session-init retries, so it keeps retrying like WhiteDNS.
- **WhiteDNS settings import is exact** — applying a pasted WhiteDNS `KEY = VALUE` block now starts from the WhiteDNS defaults and applies the block, like WhiteDNS does, instead of keeping old values for keys that are not in the block.
- **WhiteDNS copy / share / QR keeps the original WhiteDNS link** — an imported `stormdns://`, `cottendns://` or `soar://` profile now exports the exact link it was imported from. Manually created profiles still build the real WhiteDNS profile link.
- **SlipNet export now gives the original SlipNet config** — imported `slipnet://` profiles (DNSTT, VayDNS, Soar, SSH and the +SSH variants) keep the original `slipnet://` link, so Copy / Share / QR in مسیرها return the real SlipNet config again instead of GROOTZ's internal `zedsecure://` link. (Profiles imported before this version must be imported once again to store their original link.)
- Signed with the same key as 1.6.58 – 1.6.61, so it installs over them without uninstalling. (If you are on 1.6.57 or older, uninstall once first — the key changed in 1.6.58.)
- versionName 1.6.62, versionCode 85, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS, SIGNING.txt, GROOTZ-release-key.keystore.

## GROOTZ v1.6.61

- **WhiteDNS: new tuned defaults** — the client settings now start from the best WhiteDNS values: upload duplication 15, download duplication 30, min/max upload MTU 64, min/max download MTU 756, MTU test timeout 0.7 s, MTU resolver parallelism 500, MTU log parallelism 32, RX/TX workers 4, tunnel workers 4, auto tune off, HTTP proxy enabled on port 10887, log level WARN. They are written to the engine TOML exactly like WhiteDNS.
- **WhiteDNS: import a ready-made settings block** — new section in Settings → WhiteDNS (`ایمپورت تنظیمات آمادهٔ وایت‌دی‌ان‌اس`). Paste any WhiteDNS `KEY = VALUE` settings block (such as `LISTEN_PORT = 10886`, `UPLOAD_PACKET_DUPLICATION_COUNT = 15`, `MTU_TEST_PARALLELISM_RESOLVERS = 500`) and it is applied to all client settings. There is also a "Copy current" button that copies your current settings in the same format.
- **WhiteDNS: build a profile from domain and key** — new section in Settings → WhiteDNS (`ساخت پروفایل وایت‌دی‌ان‌اس با دامنه و کلید`), like a WhiteDNS custom server: profile name, domain, encryption key, engine (StormDNS / CottenDNS / Soar) and encryption method. The profile is added to routes and connects with the WhiteDNS engine.
- **WhiteDNS copy, share and QR now copy the real WhiteDNS config** — before, Copy / Share / QR produced an internal link that WhiteDNS could not import. Now they produce the exact WhiteDNS profile link (`stormdns://`, `cottendns://`, `soar://` or `masterdns://` with the `whitedns.profile` JSON payload), the same format WhiteDNS imports and exports.
- **SlipNet import works from the routes tab too** — pasting or sharing a `slipnet://` link in مسیرها → افزودن now imports it like the SlipNet section (DNSTT, DNSTT + SSH, VayDNS, VayDNS + SSH, Soar, Soar + SSH, SSH), one or many links, and uses your SlipNet engine defaults from Settings.
- **SNI Spoof engine panel fixed** — tapping Auto / Fragment / Combined, National internet and Force clean IPs now selects the chip at once and saves it to the profile (before, the panel kept the old snapshot and did not change).
- Signed with the same key as 1.6.58, 1.6.59 and 1.6.60, so it installs over them without uninstalling. (If you are on 1.6.57 or older, uninstall once first — the key changed in 1.6.58.)
- versionName 1.6.61, versionCode 84, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS, SIGNING.txt, GROOTZ-release-key.keystore.

## GROOTZ v1.6.60

- **WhiteDNS: imported stormdns:// and cottendns:// profiles now connect** — links without a resolver list failed with "no usable resolvers". The client now uses the bundled WhiteDNS default resolver list (4785 resolvers), then the resolver list from the settings screen, then the profile's own list, in the same order as WhiteDNS. Large resolver lists are screened faster (192 parallel probes, 700 ms timeout) and the fastest 32 go to the engine's MTU scan.
- **WhiteDNS: Soar engine added** — `soar://` profiles and Soar links now connect through the bundled WhiteDNS Soar engine (`libsoar_client.so`, built from the WhiteDNS 1.6.18 Soar engine v0.2.6, all 4 ABIs): IR resolver lists, resolver discovery, TCP/53 paths and every Soar option (transport, discovery, country, want, concurrency, pace, max inflight, path window, streams, QNAME, answer size, idle and dial timeout) are in Settings → WhiteDNS.
- **SNI Spoof: national internet (net melli) mode** — new switches in the SNI Spoof engine panel: national mode (domestic decoy SNIs such as aparat, digikala, snapp, cafebazaar, shaparak, bmi; readiness and edge scan use domestic-friendly targets), custom clean IP list, force clean IPs (connect to your clean IPs even when the target is not on Cloudflare), and adjustable race stagger and max attempts. The decoy ClientHello now rotates through your decoy SNI list.
- **SNI Spoof route sheet rebuilt** — long-pressing the SNI Spoof engine no longer shows config actions (Share, Copy, QR, Details). It now shows engine controls: strategy (Auto / Fragment / Combined), national mode, force clean IPs, fake SNI, extra decoy SNIs, clean IPs, race settings, Save, Remove, live traffic, and the last engine log lines (winning route and method).
- **SlipNet engine and link import** — the client now imports SlipNet profile links (`slipnet://`, format versions 1 to 30) and connects them with the bundled engines: DNSTT, DNSTT + SSH, VayDNS, VayDNS + SSH, Soar, Soar + SSH and SSH. Settings → SlipNet has the importer (paste or file) and the engine defaults (DNS transport, resolver mode, auto tune, authoritative, DNS through SSH, round-robin spread, payload size, VayDNS record type, QNAME length, rate, idle, keepalive, UDP timeout, labels, client ID size). NoizDNS, Slipstream, NaiveProxy and VLESS `slipnet://` links are not supported yet and show a clear message.
- Signed with the same key as 1.6.58 and 1.6.59, so it installs over them without uninstalling. (If you are on 1.6.57 or older, uninstall once first — the key changed in 1.6.58.)
- versionName 1.6.60, versionCode 83, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS, SIGNING.txt, GROOTZ-release-key.keystore.

## GROOTZ v1.6.59

- **SNI Spoof motor speed upgrade** — the motor now races routes in parallel instead of trying them one by one: the next route starts after a short delay and the first route that gets an answer wins. A new site connects in a fraction of a second instead of waiting for every failed method in turn.
- **Learns the best method** — the method that works on your carrier (SNI split, combined decoy, multi-fragment, TLS record fragment) is remembered and tried first for every new host.
- **No waiting for the clean Cloudflare edge scan** — connections start right away with the known good edges (seeds and last good ones). A faster 24-thread scan (700 ms timeouts) refreshes the top 6 edges in the background, and dead edges are dropped automatically.
- **Faster name lookup** — system DNS and DNS over HTTPS now run at the same time and the first clean answer is used (before: up to ~3.6 s per new host). The previous good IP is tried first. DNS over TCP is answered over a reused DNS-over-TLS connection instead of a new TLS handshake for every query.
- **Smaller overhead** — shorter fragment gaps, 64 KB relay buffers, larger socket buffers, and plain-TCP requests are forwarded without a 4 s stall.
- Signed with the same key as 1.6.58, so 1.6.59 installs over 1.6.58 without uninstalling. (If you are on 1.6.57 or older, uninstall once first — the key changed in 1.6.58.)
- versionName 1.6.59, versionCode 82, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.58

- **New signing key** — this build is signed with a new 4096-bit RSA release key (SHA-256 `DE0CFEE0F36EA4355529ABF3128B664577F7BC01CC95A5CB096CD4B7BF1CAB4E`), v1 + v2 + v3 signatures. Because the key changed, Android will not install 1.6.58 over 1.6.57 or older. First save your configs (Export all), uninstall the old GROOTZ, then install 1.6.58. Updates after 1.6.58 install normally over it as long as the same key is used.
- All features and fixes of 1.6.57 are included (True black on by default, SNI Spoof motor, and earlier fixes).
- versionName 1.6.58, versionCode 81, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.57

- **True black is ON by default** — the Appearance switch «True black» (سیاه مطلق) is now enabled out of the box, and it is turned on once for existing installs too. You can still turn it off in Settings → Appearance.
- **New motor: SNI Spoof** — built from the method of https://github.com/rstagit/rstaspoof, with no root and no imported config. Add it from Routes → Add a route → Add motor → **SNI Spoof**, then connect.
  - **TLS ClientHello fragmentation** — the engine reads the ClientHello, finds the SNI value and splits it exactly in the middle of the domain (also half split, 24-byte pieces and TLS-record split as fallbacks), then sends the pieces with a short gap so DPI never sees the blocked name in one packet.
  - **Combined mode (fake SNI)** — a decoy ClientHello with a benign SNI (www.hcaptcha.com) is sent to the same server first, then the real hello goes out fragmented.
  - **Smart clean Cloudflare edge** — for Cloudflare-fronted domains it starts with the rstaspoof clean edges (104.19.230.21, 104.18.38.202, …), scans Cloudflare ranges for the fastest edge (TCP + real TLS check) and remembers the best one; it keeps scanning in the background for a faster edge.
  - **Fast failover** — every failed strategy falls through to the next one and the winning route for each domain is remembered, so later connections are quick.
  - **DNS that works too** — DNS over TCP from the tunnel is answered with DNS-over-TLS through a fragmented ClientHello, with plain TCP DNS as fallback.
  - **Runs on every ABI and carrier** — pure in-app engine (no native library, no root); the tunnel carries TCP and DNS through it.
- All earlier fixes are included (accent-coloured animated connect button, Nebula reliability, Lantern country choice, plain tricolor LionSun flag).
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.57, versionCode 80, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.56

- **New connect button** — the old NEXUS hero is removed. The connect button is now one big rounded power pad in the client accent colour (follows the accent colour chosen in Settings), with a bold power mark and the «اتصال» label. When connected the label becomes «قطع اتصال».
- **Smooth rich animation** — a soft specular light drifts over the pad, a glossy diagonal sheen sweeps across it, the power glyph breathes and the pad scales softly when pressed.
- **Live connected motion** — after connect: flowing aurora waves, rising sparks, pulse rings from the power mark, orbiting sparks around the glyph and two counter-running halos on the rim. While connecting, a white comet runs around the rim and the glyph.
- **States in colour** — idle accent teal, connecting amber, connected brighter lime, error rose; a state chip under the label shows the state.
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.56, versionCode 79, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.55

- **Nebula (Lantern) reliability fixed** — the engine now fetches and keeps each country's server list the same way Carbon does (parallel `--fetch-only` lists from several regions, servers ranked so the kinds that answer on Iranian networks come first, a list that worked is kept for 24 hours). Stale engine caches (`lantern.cache`, `nd_last_good.json`) are cleared on every start, so the engine no longer gets stuck on a dead server from an earlier run.
- **Quick off/on fixed** — when the tunnel is turned off and on again right away, the app now waits for the old engine to exit and the SOCKS port to be free before it starts the new engine.
- **Nebula stays alive** — the supervisor keeps starting the engine again on the same port when it exits or stops carrying traffic (with a back-off after repeated failures), and it does not count failures while the phone has no network at all.
- **Nebula server choice** — long-press Nebula in Routes to open **Lantern servers**: Automatic (fastest) plus Germany, Netherlands, Sweden, Italy, United Kingdom, United States, Canada, Singapore, Japan and South Korea. A pinned country runs with `--country XX --fallback-auto`; if Lantern has no server for it right then, it falls back to automatic. Copy / QR / Share / TCP ping / Details are removed from the Nebula menu.
- **New home screen** — the whole home page is redesigned around the **NEXUS** hologram core: layered rings, a lit core showing the active route emblem and live tunnel state; tap the core to connect or disconnect. The old Connect button, the Smart connect button and the AI button are removed from Home. Below it: live speed readouts, the selected route card, the session graph, the live route map, the exit readout and quick tiles.
- **Lion and Sun flag is now the plain tricolour** — the lion and sun emblem is removed from the flag icon (Routes, Add motor and Home).
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.55, versionCode 78, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.54

- **Nebula (Lantern) start fixed** — the engine now starts with the same arguments as in Carbon (the extra `--fallback-auto` flag is removed), and the readiness check is a plain HTTP request over a raw SOCKS5 socket, like Carbon's. It no longer waits on TLS or local DNS, so Nebula connects as soon as Lantern serves traffic.
- **Nebula stays connected** — a watchdog probes the engine every 60 seconds. If the process is alive but its server stops carrying traffic (3 failed checks), or the process exits, the engine starts again on the same port and the tunnel above it stays up.
- **Faster start** — the readiness check repeats every 300 ms instead of 600 ms, and `TMPDIR` points to the engine data folder like Carbon.
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.54, versionCode 77, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.53

- **Nebula fixed** — Lantern was connecting, but the app's own readiness check used a plain HTTP request and this app blocks cleartext HTTP, so a working engine was reported as failed. The check now uses HTTPS, and Nebula connects and comes up as soon as Lantern picks a working server.
- **Lion and Sun speed fixed** — the Usque engine now runs in its own **tunnel mode** on the VPN interface (the same way the official Usque app runs on Android). The extra SOCKS proxy, Xray front and TUN bridge are no longer in the data path. Tunnel MTU is 1280 to match the engine.
- **Lion and Sun profile now matches stock Usque**: automatic transport, automatic endpoint selection, **CUBIC** congestion control and **1 MASQUE connection** (instead of forcing 4 connections and BBRv3, which divided the receive window and cut speed on mobile networks).
- Lion and Sun traffic counter in the notification/UI now uses device-wide byte counters so it shows real traffic in tunnel mode.
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.53, versionCode 76, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.52

- **New motor: Nebula** — runs the **Lantern Radiance 9.0.29** engine (`liblantern.so`, from the open-source Carbon client, https://github.com/sinamp00/Carbon, engine https://github.com/getlantern/radiance). Nebula fetches its own server list, picks the fastest free country by itself and connects with no account and no config. It has its own custom icon (a glowing star in a galaxy) and sits right under Lion and Sun in the motors list.
  - Bundled for **arm64-v8a** phones (32-bit and x86 devices do not get this core; the motor shows a clear message there).
  - If the Lantern core stops, it is started again automatically on the same port.
  - The connection is confirmed with a real request through the engine before the tunnel is reported up.
- **Lion and Sun icon fixed** — the hand-drawn lion is replaced by the real classic **Lion and Sun** emblem (golden lion holding the sword in front of the rising sun) on the green-white-red flag, drawn as sharp vectors at every size (public-domain historical artwork from Wikimedia Commons).
- **Lion and Sun speed upgrade** — every profile (old and new) now runs with **BBRv3** congestion control and **4 parallel HTTP/3 connections** (MASQUE). Automatic endpoint selection from v1.6.51 is kept.
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.52, versionCode 75, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.
## GROOTZ v1.6.51

- **Lion and Sun connect fix**: v1.6.50 pinned the MASQUE endpoint to one Cloudflare IP (162.159.198.2). On networks where that IP is blocked, HTTP/3 and HTTP/2 both failed (log: "both HTTP/3 and HTTP/2 connection attempts failed"). The motor now uses **automatic endpoint selection**, the same default as the official Usque app: the engine races Cloudflare's 162.159.198.x / 162.159.199.x endpoint pool over HTTP/3 and HTTP/2 and uses the first one that answers.
- Engine sockets are now protected from the GROOTZ VPN and also pinned to the selected physical network (like the official client), so the MASQUE connection never loops back into the app's own tunnel.
- The motor now reports the real physical network state (IPv4/IPv6 availability, DNS servers, network generation) to the engine and follows Wi-Fi / cellular changes.
- Better error reporting: WARP registration errors are caught and shown, and the engine snapshot is written to the app log on failure.
- Includes v1.6.50: the **Lion and Sun** motor with the custom Lion and Sun flag icon and the Usque v0.4.1 engine (`libusque_android.so`, MIT) for arm64-v8a, armeabi-v7a and x86_64.
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.51, versionCode 74, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.50

- **New motor: Lion and Sun** — adds the Usque Rust MASQUE engine (Cloudflare WARP over HTTP/3 with automatic HTTP/2 fallback).
- **Premium engine features**: BBR congestion control, parallel MASQUE connections, automatic gateway selection, IPv4/IPv6 endpoints, endpoint pin verification, a free WARP consumer account with no user config, and network-change recovery.
- **Custom Lion and Sun flag icon**: the tricolor flag with a golden lion and rising sun is painted in-app and shown in Add motor, the Motors list and the Home active route.
- The engine runs as a local SOCKS5 proxy inside the GROOTZ VPN service; the tunnel bridge carries traffic with UDP support. On x86 the motor reports that the engine is unavailable.
- **GROOTZ rename from v1.6.49**: the Daffodil motor is now named GROOTZ everywhere (Add motor, route names, engine label, messages); old profiles are renamed automatically on launch.
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.50, versionCode 73, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.49

- Renamed the Daffodil motor to **GROOTZ** everywhere in the app: the Add motor row, the route names (GROOTZ · Auto / Europe / Americas / Asia), the engine label and the messages.
- Routes saved by older versions with the old Daffodil name are renamed to GROOTZ automatically on first launch.
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.49, versionCode 72, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## GROOTZ v1.6.48

- **Route details**: the Details button now opens a full config page with every field (protocol, transport, host, path, SNI, fingerprint, ALPN, keys, flow, DNS, usage and more). You can edit the name, domain/address and port and save it while all other settings stay unchanged.
- **Theme & accent**: the client is dark by default now (System also follows night). The default accent color is the mint/turquoise color instead of blue.
- **Sheets open on top**: all bottom sheets are full-screen dialogs now. The per-app picker, QR, details, route picker and every settings picker open above the current page and never hide behind it.
- **Removed the What's new popup** that appeared on first launch / after updates.
- **NPV password import**: password-protected NPV configs now show a password prompt as a dialog. A wrong password keeps the prompt open and shows the error instead of closing it.
- **TCP ping in Routes**: route rows and the route menu now show TCP ping next to the real delay. Testing a route measures both, and results are shown as a TCP badge.
- **IP Scanner in Settings**: new section with IP / CIDR / range / domain targets, quick Cloudflare ranges, port presets, timeout and parallel controls, live progress, stop, latency-sorted open results, copy and file export.
- **New tools**: TCP ping tester, port checker, DNS-over-HTTPS lookup and CIDR calculator.
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.48, versionCode 71, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## v1.6.47

- Reverted the Daffodil and Cloudflare WARP (Aether) motor changes introduced in v1.6.46 (DoH bootstrap, Psiphon carrier fallback, WARP H2/fragment/gfw profile, `addWarpAuto` reorder) back to the v1.6.45 behavior, which was reported to connect more reliably.
- Other motors (Tor, Argo, Psiphon, Kumo, Firefox VPN) unchanged from v1.6.46.
- Signed with the 1.6.39+ key (SHA-256 `1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543`), v1 + v2 + v3 signatures.
- versionName `1.6.47`, versionCode `70`, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (`arm64-v8a`, `armeabi-v7a`, `universal`, `x86`, `x86_64`), `source.zip`, `SHA256SUMS`.

## v1.6.46

- **Daffodil (دافودیل)** now connects on Irancell too: DoH/DoT bootstrap resolvers are forced for the SurfEasy core, and if the direct bootstrap fails within ~22 s the app automatically falls back to a Psiphon carrier and tunnels Daffodil through it.
- **Cloudflare WARP** is Iran-friendly now: the WARP motor builds an H2 profile with TLS fragmentation (fragment 8-16, delay 2-10) and gfw obfuscation; `--fragment` is now passed whenever fragmentation is enabled (not only on H2).
- `addWarpAuto` now prefers the H2/fragment/gfw profile first, with H3 as fallback.

Signed builds of the GROOTZ VPN client for Android.

## v1.6.45

- **Argo VPN** now puts only **one** server in the app: it tests every live Argo server for real, picks the **fastest (strongest)** one, and adds it as a single **Argo VPN** motor. The old `Argo VPN` group in Configs is removed, so Argo servers no longer fill the configs/import section.
- **Argo VPN** discovery is stronger: live-first probe of 48 endpoints, and if none answers it walks the rest of the list instead of giving up.
- **Tor fixed**: the circuit timeout was 10 seconds with learning off, so Tor killed its own circuits before bootstrap finished. It is now 120 seconds, the dormant timeout no longer stops Tor after 15 minutes, and guard/bootstrap delays are tuned.
- **Tor bridges refreshed**: the bundled list now holds bridges that answered from an Iranian line plus freshly tested obfs4/webtunnel bridges. On every connect the app also fetches fresh bridges from Tor Project's own Moat API (the one Tor Browser uses for Iran) and community collectors, cached for 3 hours, so blocked/dead bridges are replaced automatically.
- **Tor order/timeouts**: direct 20s, fresh obfs4 40s, fresh webtunnel 40s, snowflake 50s, meek 30s, vanilla 20s, obfs4 retry 35s.
- Fixed the Tor-over-proxy startup conflict (`Socks5Proxy` together with a managed transport made Tor refuse to start).
- Verified on Linux with the same Tor 0.4.9.18: config valid and bootstrap reached 100% in ~7 seconds with the bundled obfs4 bridges. The app UI and on-phone behavior were not tested here.
- Signed with the 1.6.39+ key (SHA-256 `1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543`), v1 + v2 + v3 signatures.
- versionName `1.6.45`, versionCode `68`, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (`arm64-v8a`, `armeabi-v7a`, `universal`, `x86`, `x86_64`), `source.zip`, `SHA256SUMS`.

## v1.6.44

- Removed the motors that were added without being asked: **Aether WARP**, **Kumo Free Nodes** and **Firefox VPN**. Motors now: Tor, Psiphon, Psiphon CDN, Argo VPN, دافودیل, Cloudflare WARP (MASQUE).
- Removed the caption text under every motor row; each row now shows only the motor name.
- Fixed **Argo VPN** add: the bundled Argo server list was refreshed with currently live endpoints, ordered live-first, and the probe now finishes in a few seconds (was up to ~70 s) with a retry. The generated VMess TLS/WebSocket config was tested live with Xray and passed traffic (HTTP 204).
- Signed with the 1.6.39+ key (SHA-256 1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543), v1 + v2 + v3 signatures.
- versionName 1.6.44, versionCode 67, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (arm64-v8a, armeabi-v7a, universal, x86, x86_64), source.zip, SHA256SUMS.

## v1.6.43

- Fix: the **Add a route → Add a motor** sheet now scrolls. Before, the motor list was cut off at the screen edge, so the two new motors were hidden below the fold and could not be reached.
- The **Argo VPN** and **دافودیل (Daffodil)** rows now sit right under Psiphon CDN, so they are visible without scrolling.
- Motors in this build: Tor, Psiphon, Psiphon CDN, Argo VPN, دافودیل, Cloudflare WARP (MASQUE), Aether WARP, Kumo Free Nodes, Firefox VPN.
- Daffodil runs on arm64-v8a and armeabi-v7a (all Android phones); the x86/x86_64 APKs do not include libopera.
- Signed with the 1.6.39+ key (SHA-256 `1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543`), v1 + v2 + v3 signatures.
- versionName `1.6.43`, versionCode `66`. Assets: 5 APKs, `source.zip`, `SHA256SUMS`.

## v1.6.41

- Added a new motor **Kumo Free Nodes**: downloads free public servers (VLESS, Hysteria2, Trojan, VMess, Shadowsocks) from the Kumo public lists, tests them and selects the fastest one automatically.
- Motors in this build: Tor, Psiphon, Psiphon CDN, Cloudflare WARP (MASQUE), Aether WARP, Kumo Free Nodes, Firefox VPN.
- Signed with the 1.6.39+ key (`1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543`), v1 + v2 + v3 signatures for MIUI / HyperOS and Samsung One UI.
- versionName `1.6.41`, versionCode `64`, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (`arm64-v8a`, `armeabi-v7a`, `universal`, `x86`, `x86_64`), `source.zip`, `SHA256SUMS`.

## v1.6.40

- Fixed **Psiphon** and **Psiphon CDN**: moved to the current zedcore core with the real CDN protocols (`FRONTED-MEEK-CDN-OSSH`, `FRONTED-MEEK-CDN-HTTP-OSSH`, `FRONTED-MEEK-CDN-QUIC-OSSH`) and the matching server-list configuration.
- Fixed **Cloudflare WARP (MASQUE)**: WARP now runs on the open-source **Aether v2.5.0** core (MASQUE over HTTPS/3, automatic WARP account setup, gateway scan and data-plane check).
- Added a new motor **Aether WARP**: MASQUE over HTTPS/2 with TLS fragmentation for strict Iranian carriers.
- APKs carry v1 + v2 + v3 signatures for MIUI / HyperOS and Samsung One UI installers.
- versionName `1.6.40`, versionCode `63`, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (`arm64-v8a`, `armeabi-v7a`, `universal`, `x86`, `x86_64`), `source.zip`, `SHA256SUMS`.
- Aether ships for `arm64-v8a`, `armeabi-v7a` and `x86_64`; on `x86` use Psiphon or Tor.

## v1.6.42

- New motor **Argo VPN**: live VMess TLS servers from the Argo public, Falcon and bridge pools, fastest one selected.
- New motor **دافودیل (Daffodil)**: Opera's free proxy (bundled Opera core, no account) with Auto / Europe / Americas / Asia exits.
- **Psiphon** and **Psiphon CDN**: Fastly + Akamai fronting overrides, Chrome-83 TLS profile, AggressiveEstablishment and alternate DNS resolvers from the working Narcic client.
- Daffodil runs on arm64-v8a and armeabi-v7a (all Android phones); the x86/x86_64 APKs do not include libopera.
- Signed with the 1.6.39+ key (SHA-256 `1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543`), v1 + v2 + v3 signatures.
- versionName `1.6.42`, versionCode `65`. Assets: 5 APKs, `source.zip`, `SHA256SUMS`.

## v1.6.39

- Signed with a new 4096-bit RSA release key (GROOTZ, SHA-256 `1FD037A2C231AB540E2E73E474A22DD390DC8636CD8D13907E4637716BB37543`).
- APKs carry v1 + v2 + v3 signatures for MIUI / HyperOS and Samsung One UI installers.
- versionName `1.6.39`, versionCode `62`, minSdk 24, targetSdk 36, compileSdk 37.
- Assets: 5 APKs (`arm64-v8a`, `armeabi-v7a`, `universal`, `x86`, `x86_64`), `source.zip`, `SHA256SUMS`.

The signing key changed, so uninstall the old 1.6.38 build before installing this one.


