# Soundtrail — project site, privacy policy, and terms

Dependency-free GitHub Pages site for the Soundtrail Android app. It doubles as the project's
landing page: every outbound link points at the **active repository**,
[`mob5824m-wq/SoundTrail`](https://github.com/mob5824m-wq/SoundTrail), so the site funnels visitors,
issue reports, and license questions there.

- `/` — app overview: features, data flows, connections, install steps, FAQ, and the legal cards
- `/self-host/` — sync & analytics server guide: native setup, TLS, limits, zero-PII analytics, managed backups, operator duties
- `/privacy/` — Privacy Policy
- `/terms/` — Terms of Service
- `/404.html` — error page (GitHub Pages serves it for any unmatched path)
- `/assets/` — one stylesheet and the SVG app icon; `/sitemap.xml`, `/robots.txt`

Public operator: **Everett Grieve ([egrie-tech](https://github.com/egrie-tech), also known as [mob5824m-wq](https://github.com/mob5824m-wq)), Ontario, Canada** · Contact: **mob5824@proton.me**

There is no build step, no bundler, and no third-party request: no JavaScript, no analytics, no
external fonts or CSS. The only permitted `<script>` is a JSON-LD block (checked by the test), which
carries `MobileApplication` and `WebSite` schema for the landing page. Dark mode, print layout,
reduced-motion, and small-screen behaviour are pure CSS.

## Soundtrail 2.0 update (updated December 22, 2026)

Reviewed against [`mob5824m-wq/SoundTrail`](https://github.com/mob5824m-wq/SoundTrail), commit
`18b20814ed51a8c75ee5f9c20509769abe9354f3` (`main`), Android version **2.0.5** (`versionCode` 34),
package **`mob5824.soundtrail.app`** (renamed from `tech.egrie.soundtrail` in `v1.3.1`).

Major changes since the `v1.0.19` review:

- **Interactive vector maps & address search:** Replaced CARTO raster tiles with **OpenFreeMap**
  (`tiles.openfreemap.org`) vector tiles and **VersaTiles** (`tiles.versatiles.org`) fallback (no
  API key), and added typed address search via **Photon** (`photon.komoot.io`) with **Nominatim**
  (`nominatim.openstreetmap.org`) fallback (typed query only, never GPS or saved pins).
- **Sound Trails, Walk Mode, Place Stacks & schedules:** Connect pins into map routes with
  between-pins leg playlists, Reverse playback, smooth audio handoffs, and GPS Walk Mode. Added 10
  custom pin icons, count-badged Place Stacks, searching songs/albums/playlists when adding a pin,
  Home house marker & per-pin day/time schedules, arrival prompts or pre-approved auto-play, and
  background operation without persistent ongoing status notifications.
- **SoundTrail Passport:** Share pins, trails, and leg playlists via a scannable on-device QR code
  (`soundtrail://passport/...`), link, or `.json` file; import additively. Contains only validated
  opaque song references (`ytmusic:track:` / `jellyfin:item:`), never credentials or audio bytes.
- **Now Playing, Community Playlists & Insights:** Added a draggable Now Playing sheet with Shuffle,
  Repeat, Sleep Timer (15s fade-out), and 1-tap Pin song here; YouTube Music community playlist
  search; optional in-memory album covers (`i.ytimg.com` / `lh3.googleusercontent.com` / Jellyfin,
  toggleable in Settings); and on-device Listening Insights ("Your Sound Map").
- **100% on-device mood, Ask, 3 offline voices & Car Play wake word:** Removed external AI mood
  providers (Ollama, OpenAI-compatible, Arena, Google AI Studio) and TheAudioDB. Mood mixes,
  destination-based mood mapping in Ask, and Taste Quiz ranking (up to 10 genres, including Classic
  rock and Christian/worship) now run entirely on-device. Added 3 offline TTS voices (Warm, Bright,
  Calm) and opt-in hands-free `"Sound Trail"` / `"SoundTrail"` Car Play wake-word listening
  (`FOREGROUND_SERVICE_MICROPHONE`, `RECORD_AUDIO`).
- **UX, Widget, Quick Settings & themes:** Added home-screen widget, Android Quick Settings tiles
  (`Pin Song Here`, `Play My Taste`), 4 WCAG-AA themes (Default Mint, Christmas with optional
  snowfall, Autumn Warm, Ocean Midnight), and version-specific post-update Release Notes.
- **Manual signed releases & verified in-app GitHub updates:** Releases are now triggered manually
  via `.github/workflows/release.yml` and attach `soundtrail-2.0.5.apk`, `.sha256`, and
  `soundtrail-release-manifest.json`. Direct installs check GitHub Releases over HTTPS and verify
  monotonic `versionCode`, constant-time SHA-256, and X.509 certificate pinning before installing
  via `REQUEST_INSTALL_PACKAGES` (disabled on F-Droid installs; recipe at
  `fdroid/mob5824.soundtrail.app.yml`).
- **Expanded sync server & zero-PII analytics:** Added session listing/renewal/revocation
  (`SOUNDTRAIL_MAX_SESSIONS=10`), password change, account stats, opt-in anonymous app feature
  counters (`POST /v1/analytics`, **off by default** in the app, closed allowlist of coarse integer
  deltas, zero PII), CLI analytics (`python3 run.py analytics`, `python3 run.py prune`), and a
  fail-closed web dashboard (`/admin/analytics`, gated by `SOUNDTRAIL_ADMIN_TOKEN`).

## Policy basis

Technical review: [`mob5824m-wq/SoundTrail`](https://github.com/mob5824m-wq/SoundTrail), commit
`18b20814ed51a8c75ee5f9c20509769abe9354f3` (`main`), Android version **2.0.5** (`versionCode` 34),
reviewed December 22, 2026. Sources included `README.md`, `app/build.gradle.kts`,
`AndroidManifest.xml`, `backup_rules.xml`, `EndpointPolicy.kt`, `VectorTileMap.kt`,
`AddressGeocoder.kt`, `CoverArt.kt`, `Passport.kt`, `AppAnalytics.kt`, `AppUpdater.kt`,
`MoodEngine.kt`, `MoodModel.kt`, `TrackMoodTags.kt`, `CarWakeWordService.kt`,
`LocationWatchService.kt`, `SettingsScreen.kt`, and `server/` (`README.md`, `app.py`).

Operator-provided details carried forward unchanged: the operator self-hosts the default service in
Canada (`https://soundtrail.duckdns.org`); AWS is a possible future provider only; the operator
reports no server access logs. Website hosting infrastructure (including GitHub Pages) may
independently generate request logs; the app's no-access-log disclosure is not a claim about this
website.

The reviewed source snapshot is not the distributed build. **Verify against the APK users actually
receive** before relying on runtime network behaviour, permissions, or hosting configuration.

### Values that go stale on purpose

The landing page and `sitemap.xml` state pinned facts reviewed by hand, so a new release means
touching them: the software version in the JSON-LD block and the `Reviewed at v2.0.5` pill, the
`lastmod` dates in `sitemap.xml`, and the `December 22, 2026` stamps. The privacy and terms pages
also pin the version, package ID, and commit. `tests/check_site.py` asserts the sitemap dates and
the current disclosure set, so update them together.

## Preview and checks

```sh
python3 tests/check_site.py                      # structure, links, policy invariants
python3 -m http.server 8000 --bind 0.0.0.0       # then open http://localhost:8000/
```

Relative local links work under a path prefix. The `canonical` tags, `og:url`, `robots.txt`, and
`sitemap.xml` hard-code `https://egrie-tech.github.io/`; if the site ever moves origin, update all
four together.

## Hosting notes

The site is served by GitHub Pages from this repository. `.nojekyll` keeps the raw files available,
and the pages are plain static HTML so nothing executes on the visitor's device.
