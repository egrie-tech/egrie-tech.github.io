# Soundtrail — project site, privacy policy, and terms

Dependency-free GitHub Pages site for the Soundtrail Android app. It doubles as the project's
landing page: every outbound link points at the **active repository**,
[`mob5824m-wq/SoundTrail`](https://github.com/mob5824m-wq/SoundTrail), so the site funnels visitors,
issue reports, and license questions there.

- `/` — app overview: features, data flows, connections, install steps, FAQ, and the legal cards
- `/self-host/` — sync server guide: native setup, TLS, limits, managed backups, operator duties
- `/privacy/` — Privacy Policy
- `/terms/` — Terms of Service
- `/404.html` — error page (GitHub Pages serves it for any unmatched path)
- `/assets/` — one stylesheet and the SVG app icon; `/sitemap.xml`, `/robots.txt`

Public operator: **Everett Grieve ([egrie-tech](https://github.com/egrie-tech), also known as [mob5824m-wq](https://github.com/mob5824m-wq)), Ontario, Canada** · Contact: **mob5824@proton.me**

There is no build step, no bundler, and no third-party request: no JavaScript, no analytics, no
external fonts or CSS. The only permitted `<script>` is a JSON-LD block (checked by the test), which
carries `MobileApplication` and `WebSite` schema for the landing page. Dark mode, print layout,
reduced-motion, and small-screen behaviour are pure CSS.

## Music sources and the Google removal (updated December 4, 2026)

Development moved from `egrie-tech/Geotagged-Music-App` to `mob5824m-wq/SoundTrail`. The new
repository carries the same history up to `22d906f`, and its release workflow has published
`v1.0.9` through `v1.0.19`, each with a debug APK attached (`soundtrail-<version>-debug.apk`).
The latest checked release is **v1.0.19** (`versionCode` 20, published December 3, 2026). The old
repository still holds the `v1.0.1`–`v1.0.8` release assets; the package name is unchanged
(`tech.egrie.soundtrail`). The site therefore links the active repository's Releases page and names
the current APK, rather than describing an empty Releases tab.

The app has since been reworked around **two music sources, neither of which needs a sign-in**:
the listener's own **Jellyfin server** and **YouTube Music** (reached through its public web
endpoints with no account, no cookies, and no sign-in), plus audio files the listener attaches
themselves. **Spotify, SoundCloud, and the Google-account YouTube connection are removed**, along
with their OAuth and client-secret flows. The app now contains **no Google Play services code** and
makes no Play services call, so the whole product works on a de-Googled phone with nothing
registered at a third party. YouTube audio extraction is also gone: YouTube Music is a playback
source, not a download source, and its audio is never saved for keeps.

New since the v1.0.14 review: **opt-in ListenBrainz scrobbling** (off by default, the listener's
own token, artist/title/album/duration only), a **first-run taste quiz** that tilts mood mixes by at
most 12% without overruling the reading, **managed on-device snapshots** (newest ten kept), search
filters, and YouTube Music playlist import. The server dropped its audio-extraction route and the
`yt-dlp`/FFmpeg/Deno dependencies — it is now plain Python standard library — and it **backs up its
own database** (integrity-checked snapshots at startup and every 24 hours, newest 7 kept).

The site's copy, the privacy policy, the terms, and the self-host guide were rewritten to match.
The disclosure test now pins the current set: no Spotify/SoundCloud/Google sections, the Jellyfin
and YouTube Music data flows, the ListenBrainz token rules, the on-device snapshot boundary, and
the v1.0.19 version facts.

## Policy basis

Technical review: [`mob5824m-wq/SoundTrail`](https://github.com/mob5824m-wq/SoundTrail), commit
`be10a21ee7641c19cbe1d5818f916052ce662808` (`main`), Android version **1.0.19** (`versionCode` 20),
reviewed December 4, 2026. Sources included the README, manifest, dependencies, network security
config, the Jellyfin and YouTube Music integrations, the unified in-app player and queue, the map
tile loader, sync client, backup code, the `assistant/`, `voice/`, `mood/`, `scrobble/`, `taste/`,
and `playback/` packages, the release workflows, and `server/` (README, API routes, rate limits,
`run.py`, managed backups).

The v1.0.14 review and the changes that followed remain aligned:

- **Default server URL.** The app falls back to `https://soundtrail.duckdns.org` when the sync URL
  field is empty, so the policy names it. The claim that the server is contacted only after
  sign-up/sign-in or enabled sync is backed by the sync flow (a signed-in account and this device's
  stored recovery key).
- **No Google services.** The app contains no Google Play services or Google Activity Recognition
  code and no OAuth, client-secret, or browser-sign-in flows. YouTube Music is reached through
  public web endpoints without a Google account, so the landing page states this plainly rather
  than carving out an exception. `tests/check_site.py` rejects any overbroad or stale
  Google-services claim.
- **In-app playback.** The unified `MediaPlayer` player and queue (Jellyfin streams, YouTube Music
  streams resolved on demand, local files, and attached audio) run under a `mediaPlayback`
  foreground service and one `MediaSession`. Nothing is handed to another player, and YouTube Music
  audio is never downloaded for keeps.
- **Jellyfin downloads** use the server's official authenticated endpoint, obey that account's
  permissions, and are capped at 250 MiB per track. Library records keep `jellyfin:item:<id>`
  references — not URLs or tokens.

The v1.0.19 review adds these disclosures:

- **YouTube Music.** Public web endpoints, no account, no cookies, no sign-in. A track is stored as
  an opaque reference (`ytmusic:track:<videoId>`), never as a web URL or endpoint; the stream is
  resolved when you press play and is not saved. Provider-side restrictions are reported, never
  bypassed.
- **ListenBrainz scrobbling.** Off by default. The listener pastes their own token; submissions
  carry artist, title, album, duration, and time only. A listen counts after half the track or
  four minutes. The token is kept in private preferences, masked, never logged, and not in backups,
  exports, or sync.
- **Taste quiz.** On-device, no account, no network. Answers are stored as option ids in the same
  private preferences file as the mood settings, never synced, never backed up, never exported.
- **Managed backups, in three layers.** On-device snapshots (newest ten, private storage,
  restore/delete/opt-out), Android Auto Backup (pins, playlists, automations only — the Keystore
  secret store, tokens, settings, audio, and snapshots are excluded), and the server's own verified
  database snapshots. All three are separate from encrypted cloud sync.
- **Ask and Mood search.** Ask matches the local library first, then the connected Jellyfin server.
  A mood reading always looks on the listener's Jellyfin server; a model's named songs are searched
  for there before anything is offered, and a song that cannot be found is left out.
- **Release automation.** Merged pull requests bump the patch version and `versionCode` and
  publish a release with a debug APK; manual runs are supported, and the F-Droid gates run before
  tagging. The site's install copy reflects `v1.0.19`.

Operator-provided details carried forward unchanged: the operator self-hosts the default service in
Canada; AWS is a possible future provider only; the operator reports no server access logs. Website
hosting infrastructure (including GitHub Pages or the preview platform) may independently generate
request logs; the app's no-access-log disclosure is not a claim about this website.

The reviewed source snapshot is not the distributed build. **Verify against the APK users actually
receive** before relying on: the default-server connection behaviour, whether sync's library upload
is limited to what the policy says, microphone and speech-engine behaviour on real devices, the
model endpoints and defaults, and any analytics/telemetry beyond what is disclosed. Source review
cannot verify hosting configuration, logging, or dashboard analytics.

## Policy choices made for the operator

- Ontario and applicable Canadian federal law, with mandatory consumer protections preserved.
- Services intended for adults (18+ and the age of majority where they live), without a claim of
  technical age verification. MIT software permissions remain separate.
- No payment obligation under these terms; any future paid service needs separate disclosed terms.
  Third-party model usage and API charges are the user's own.
- Canadian privacy rights and PIPEDA language only where applicable, not a claim that every
  processing activity falls under that statute.
- No invented postal address, log-retention period, or AWS deployment.
- No promise that deleting an account erases independent hosts, other devices, user-exported
  backups, model-provider records, ListenBrainz records, or speech-engine records.
- AI readings and speech recognition are described as optional third-party processing, with the
  providers and the data they receive named, and no claim about their retention beyond "their own
  policy".
- Android Auto is described as a local media exposure with a narrow caller allowlist, not as a new
  cloud service.

## Release checklist

1. Check the policies against the distributed APK and the actual default-server configuration.
   Confirm library sync is limited to what is disclosed, and that app/server analytics, logs,
   backups, and third-party services match these disclosures. The server's managed backups are new
   since the last review — confirm the backup folder is protected and copied off-host.
2. Keep `https://soundtrail.duckdns.org` current in `privacy/` and `terms/` (and in the app) if the
   endpoint, its hosting country, or its subprocessors change. Material hosting changes require a
   policy revision first.
3. Add permanent policy links to the app, Jellyfin sign-in, registration, and any store listing,
   and provide a meaningful opportunity to review and accept the terms where required. Align store
   audience settings with the adult-service rule. These website files do not implement app-side
   changes.
4. Provide the prominent location and microphone disclosures Android requires before collection, and
   make sure users can distinguish connecting to the sync server from connecting a Jellyfin server,
   a mood model, or ListenBrainz: the server discloses IP address and timing even with no library
   upload.
5. Honour any model-provider and ListenBrainz terms and deletion/consent processes. Review any
   model-provider terms before advertising a specific hosted endpoint.
6. Verify the Android Auto caller allowlist and the debug-build "Unknown sources" path on a real
   head unit or Desktop Head Unit, and check that the exported service never exposes tokens or the
   Jellyfin address.
7. Obtain appropriate legal review. Keep the monitored email current, and verify a workable
   account-deletion assistance process for users who cannot sign in.
8. Deploy through the normal review process and configure GitHub Pages. Keep policy URLs stable.

### Values that go stale on purpose

The landing page and `sitemap.xml` state pinned facts reviewed by hand, so a new release means
touching them: the software version in the JSON-LD block and the `Reviewed at v1.0.19` pill, the
`lastmod` dates in `sitemap.xml`, and the `December 4, 2026` stamps. The privacy and terms pages
also pin the version and commit. `tests/check_site.py` asserts the sitemap dates and the current
disclosure set, so update them together. `python3 tests/check_site.py` is the mechanical half of
that job; the policy text itself still needs a human against the source.

## Preview and checks

```sh
python3 tests/check_site.py                      # structure, links, policy invariants
python3 -m http.server 8000 --bind 0.0.0.0       # then open http://localhost:8000/
```

Relative local links work under a path prefix. The `canonical` tags, `og:url`, `robots.txt`, and
`sitemap.xml` hard-code `https://egrie-tech.github.io/`; if the site ever moves origin, update all
four together (or delete the canonicals and say so here).

`tests/check_site.py` enforces more than link health: no executable script, no inline event handler,
no iframe, no external stylesheet or font host, every external host inside a small allow-list, the
superseded repository linked nowhere, the contact address present on every page, one decorative logo
per page, and the current disclosure set — including the Jellyfin and YouTube Music flows, the
ListenBrainz token rules, the on-device snapshot boundary, the no-Google-services statement, the
microphone and speech path, the optional model providers and their data, the off-by-default AI
switch, and the v1.0.19 version facts. Keep it that way when adding pages — add them to `PAGES` (and
`INDEXED` plus the sitemap if they should be indexed).

## Hosting notes

The site is served by GitHub Pages from this repository. `.nojekyll` keeps the raw files available,
and the pages are plain static HTML so nothing executes on the visitor's device.
