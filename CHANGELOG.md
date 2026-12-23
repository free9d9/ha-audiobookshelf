# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- **A timeout now says so in the log.** When Audiobookshelf took too long to answer,
  the error ended in "failed:" with nothing after it.

## [0.13.6]

### Changed

- **Tested with Audiobookshelf 3.0.1.** That line removes the old user tokens that
  never expired. This integration signs in with an API key, so nothing changes.

### Fixed

- **Linking the root user with another admin's key now says why it fails.**
  Audiobookshelf only lets the root account create a key for root. That refusal
  escaped the Configure form as an unknown error; it is now shown on the form,
  and the README explains which key to use.
- **A failed link no longer leaves keys behind.** When one user was refused, keys
  already created for the others in the same step stayed active on the server.
  They are now revoked.

## [0.13.5]

### Changed

- **Ready for Home Assistant 2026.11.** Install steps now cover the built-in
  Marketplace, which replaces HACS in that release, and the manifest declares
  its Marketplace category. Tested against 2026.11.2.

### Fixed

- **Removing a stale device no longer logs a deprecation warning.** When a
  library or user was deleted on the server, the cleanup used a device registry
  call that Home Assistant will stop accepting in 2027.8.
- **Device info no longer leans on a compatibility layer.** `DeviceInfo` stopped
  being a dict in 2026.11, and unpacking it only works through a layer Home
  Assistant plans to deprecate.

## [0.13.4]

### Fixed

- **Diagnostics no longer name anyone.** Account usernames were kept on
  purpose, in the linked users, the server's users and `listening_now`, which
  published the names of everyone in the household whenever a dump went into
  a public issue. Each account now gets a neutral label (`user_1`, `user_2`),
  the same one in every section, so a dump still shows which linked account is
  the one listening.
- **Setup no longer reads time zone data on the event loop.** The check for a
  server keeping a different clock built a `ZoneInfo` from the zone the server
  reports, and the first lookup of a zone reads tzdata from disk, which Home
  Assistant's blocking-call detector reports. It now goes through Home
  Assistant's own async helper and compares against Home Assistant's zone.

## [0.13.3]

### Changed

- **Pauses in Absorb and AudioBooth show within about a minute, not two and a
  half.** Both apps push downloaded playback to the server every 20 seconds on
  any connection (checked in their source; Absorb since at least 1.10.0), so
  their downloaded sessions now get the same 45-second freshness window as
  streaming. Other apps keep 150 seconds, which the official Android app needs
  for its once-a-minute cellular syncs.

## [0.13.2]

### Fixed

- **A library that had not grown in two months showed an empty recently-added
  feed and an `unknown` sensor.** The feed came from Audiobookshelf's own
  Recently Added shelf, which only holds items added in the last 60 days and
  is left out of the response entirely otherwise. The live E-Books library
  (newest item added July 3) hit exactly that. The feed is now the library's
  newest items by date added, with no cutoff.

## [0.13.1]

### Changed

- Diagnostics redact the server URL as well as the keys and tokens. People
  attach diagnostics to public issues, and the URL names their host.
- Diagnostics include the Audiobookshelf server version, the first question
  on nearly every bug report.

## [0.13.0]

### Added

- **Downloaded playback shows on the media players (#5).** When an app plays a
  downloaded book it never opens a session on the server and emits no socket
  event, but while the phone has a connection it syncs the session into
  Audiobookshelf's database as it plays (every ~20 seconds of listening in
  AudioBooth; every 15 seconds on Wi-Fi and 60 on cellular in the official
  Android app). The 15-second playback poll now also reads recent sessions
  from `/api/sessions`, so downloaded listening shows as playing, pauses, and
  fires `playback_started` / `playback_stopped` like streaming does. The media
  player gains a `downloaded` attribute. A downloaded session counts as
  playing for 150 seconds after its last sync (a cellular sync can be a minute
  apart), and shows as paused for 30 minutes after it, since the server never
  closes one. With the phone fully offline nothing reaches the server, so
  nothing can show until it reconnects.

### Changed

- The media player's `device` attribute falls back to the app name and
  version (for example "AudioBooth iOS 1.11") when a client reports no
  device model, instead of a bare "ios".

## [0.12.4]

### Fixed

- The cover proxy also serves a request Home Assistant has already
  authenticated, signature or not. Dashboard cards that fetch same-origin
  images with the user's bearer token (`hass.fetchWithAuth`), and strip
  per-URL credentials so token churn cannot trip the IP ban, would otherwise
  have been refused every poster by 0.12.3. Unauthenticated requests still need
  a valid signature, and still get a 404 without one.

## [0.12.3]

### Fixed

- **Cover art could get a dashboard IP-banned after a Home Assistant restart.**
  Cover URLs were signed with Home Assistant's signed paths, whose secret lives
  in memory, so every restart invalidated every poster URL a dashboard held. A
  card that lazy-loads posters then requested dead URLs, Home Assistant
  answered each with a 401, and with `ip_ban_enabled` its login-attempt limit
  counts every 401: at a limit of 3, scrolling one stale card could ban a wall
  display. Covers are now signed with the integration's own key, stored in
  `.storage`, so URLs stay valid across restarts (and browsers keep them
  cached), and a stale or forged URL gets a 404, which is not a failed login.
- The cover view no longer returns aiohttp exception objects, which aiohttp
  has deprecated.

## [0.12.2]

### Fixed

- **Pause and resume now show within seconds, not minutes (#5).**
  Audiobookshelf sends an admin nothing when a client pauses or resumes, so a
  resume waited for the five-minute poll and a pause took up to two minutes to
  appear. Playback state is now polled on its own every 15 seconds, from
  `/api/sessions/open` alone (the server answers it from memory), and entities
  are written only when a session or its playing/paused standing changes. A
  resume shows within about 15 seconds and a pause within about a minute. The
  full poll of libraries and users stays at five minutes, and constant
  listening can no longer postpone it.
- A session now counts as playing for 45 seconds after its last sync, down
  from 90. Clients sync every 10 seconds (web) to 20 seconds (iOS, measured on
  a live server), so that is two missed syncs.
- **No more `via_device` deprecation warning on Home Assistant 2026.9+.**
  Library and user devices now link to the server device with
  `via_device_id`, which Home Assistant 2026.8 introduced; `via_device` stops
  working in 2027.8. Older releases keep using `via_device`. Tests now run on
  Home Assistant 2026.9.4, which is how this slipped through before.

## [0.12.1]

### Fixed

- **Library and user devices lost their link to the server device.** The
  server device was only created along with the first server-level entity, but
  Home Assistant sets platforms up in parallel, so the per-library scan buttons
  and similar could point at it before it existed. Home Assistant logged
  "non existing `via_device`" and dropped the link, so libraries and users no
  longer appeared under Audiobookshelf Plus on the device page. The server
  device is now created before any platform loads; existing links are restored
  on the next start.

## [0.12.0]

Verified against Audiobookshelf 2.37.0. Every server change from 2.35.1 through
2.37.0 was checked against the endpoints, socket events and auth this
integration uses; none of them breaks anything.

### Added

- **The realtime connection signs in with your API key on Audiobookshelf 2.37.0
  and later.** Older servers refused API keys on the Socket.IO handshake, so the
  key was traded for a legacy user token from `/api/me`, which Audiobookshelf
  now marks deprecated. From 2.37.0 the key itself is used, so revoking the key
  cuts off realtime updates too. Older servers keep the `/api/me` route.
- **A repair issue when Audiobookshelf and Home Assistant keep different
  clocks.** Audiobookshelf buckets listening time by its own calendar day, so a
  server left on the container default of UTC puts evening listening on the
  wrong day in the Today, This week and This month sensors. Audiobookshelf has
  reported its zone since 2.36.0; older servers are not checked.

### Changed

- **Realtime updates now means the server accepted us, not just that a socket
  is open.** Audiobookshelf answers a bad token with `auth_failed` and leaves
  the connection open, so the sensor used to read on while nothing was being
  delivered. It now turns on at the server's `init`, and turns off the moment
  the server refuses or the connection drops, rather than at the next poll. A
  refusal is logged with Audiobookshelf's reason, and triggers an immediate poll
  so a revoked key goes straight to the re-authentication prompt.

### Fixed

- **Real-time playback and scan updates were never arriving.** Since the move
  to aioaudiobookshelf-plus in 0.9.0, the library's `init_client()` registered
  its own handlers for `user_stream_update`, `task_started` and `task_finished`
  after ours, and Socket.IO keeps only one handler per event. So a new
  listening session only showed up on the next poll (up to five minutes), the
  per-library `scanning` sensors never turned on, and
  `audiobookshelf_plus_scan_completed` never fired. Our handlers are now
  registered after the library's, and a test runs the library's real
  `init_client()` so this cannot come back unseen. This is the likely cause of
  #5.
- The server update entity now has a title, "Audiobookshelf server". Settings >
  Updates heads each row with the device name and shows the title beside the
  new version, so with no title a new Audiobookshelf release appeared as
  "Audiobookshelf Plus 2.37.0" and read like an update to this integration. It
  still has no install button; upgrading the server stays your call.

## [0.11.0]

### Added

- **Actions can be pointed at a specific server.** `continue_listening`,
  `remove_progress` and `get_year_in_review` each take an optional
  `config_entry`, shown in the UI as a server picker. More than one
  Audiobookshelf server has always been configurable (the unique id is
  host:port), but the actions resolved through "the first loaded entry", so with
  two servers a dashboard button could act on the wrong one. `remove_progress`
  cannot be undone, which made that a real way to delete the wrong person's
  place in a book.

  With no `config_entry` given, an action now asks every configured server who
  the call is for and proceeds only when exactly one of them has a matching
  linked user, which is what happens with a single server and usually what
  happens with two. Where more than one matches, it raises and asks for the
  server rather than choosing. Nothing changes for a single-server setup.
- `remove_progress` and `get_year_in_review` name the server they acted on in
  their response, as `server`.

### Changed

- The integration is called **Audiobookshelf Plus** everywhere, matching
  `hacs.json`. It previously presented as "Audiobookshelf" in the manifest and
  the setup docs, which is the name wolffshots/hass-audiobookshelf already uses
  in HACS, so the two were hard to tell apart when browsing or on the
  integrations page.
- New config entries are titled `Audiobookshelf Plus (<host>)`. Existing entries
  keep the title they have; rename one from its ⋮ menu if you want the host in
  it. Device and entity names are unchanged.

### Fixed

- Unloading or reloading one server closed the playback sessions running against
  every other one. Sessions live in a single map keyed by speaker, and teardown
  walked all of it, so a listener mid-chapter on server B was hung up on because
  server A reloaded. Teardown is now scoped to the entry being unloaded.
- The signed cover-URL cache grew without bound. It was keyed by the full URL,
  which carries the item's `updatedAt`, so every edit to an item added a row and
  no row was ever removed. It is now keyed per item, so an edit replaces the row
  it supersedes; lapsed rows are swept when a new URL is signed, and an entry's
  rows are dropped when it unloads.

## [0.10.1]

### Fixed

- The "API key is about to expire" repair issue showed the expiry date in UTC
  rather than in Home Assistant's own timezone. The date comes from the key's
  `exp` claim, which is UTC, and west of Greenwich a key that lapses in the
  small hours UTC belongs to the previous local day. Anyone in a negative-offset
  zone was told their key survived a day longer than it does, and could act a
  day late on it. The date is now rendered with `dt_util.as_local`, so it
  follows whatever timezone the instance is configured for.
- The `last_updated` attribute on each user's media player rendered in UTC.
  Nothing parses it, so it exists purely to be read, and reading UTC digits in
  a negative-offset timezone can name the wrong day. It is now rendered in the
  instance's timezone. It remains offset-aware ISO-8601 and the same instant,
  so any template or card parsing it is unaffected.

Timestamps that Home Assistant renders itself are unchanged: the
`recently_added` and `last_scan` sensors hand over aware datetimes and are
already shown in local time, and the `data[]` entries in the recently-added
feed stay UTC ISO-8601 because they are transport for a card that formats them
itself.

## [0.10.0]

### Added

- Per-user last-session attributes on each user's media player, so a dashboard
  can show what someone was last listening to, and how far in, even when their
  live player is idle. Audiobookshelf reports a user's latest session for
  downloaded and offline playback too, which never opens a live session on the
  server, so this makes that otherwise invisible listening visible. When a user
  has a last session with a library item, the media player exposes `last_title`,
  `last_author`, `last_cover` (a signed cover-proxy URL, the same kind the
  recently-added feed uses), `last_position` and `last_duration` in seconds, and
  `last_updated`. The live playing, paused and idle behavior is unchanged.

## [0.9.0]

### Changed

- Switched the backing library from `aioaudiobookshelf` to `aioaudiobookshelf-plus`
  (version 0.2.0), a fully typed, PEP-561 compliant fork that ships a `py.typed`
  marker. Because the dependency's real types are now visible to `mypy --strict`,
  the integration no longer needs an `ignore_missing_imports` override for it, which
  satisfies the Platinum `strict-typing` quality-scale rule. This is a drop-in
  re-point with no behavioral change: the same client factories, schema classes,
  and client methods are used, only under the new import namespace.

## [0.8.0]

### Changed

- The integration domain changed from `audiobookshelf` to `audiobookshelf_plus`.
  A separate third-party integration already uses the `audiobookshelf` domain, and
  two integrations cannot share a `custom_components` folder name or a domain
  namespace on the same Home Assistant instance. Moving to `audiobookshelf_plus`
  lets this integration be installed side by side with the existing one without a
  folder or namespace collision.

### Migration notes

Because this is a brand-new domain, the old `audiobookshelf` domain simply ceases
to exist for this integration; there is no in-place registry migration from it.
After updating, the following names carry the new prefix:

- Entity ids now begin with the new domain, for example
  `sensor.audiobookshelf_listening_now` becomes
  `sensor.audiobookshelf_plus_listening_now`, and
  `media_player.audiobookshelf_<user>` becomes
  `media_player.audiobookshelf_plus_<user>`.
- Bus events are renamed: `audiobookshelf_playback_started`,
  `audiobookshelf_playback_stopped` and `audiobookshelf_scan_completed` become
  `audiobookshelf_plus_playback_started`, `audiobookshelf_plus_playback_stopped`
  and `audiobookshelf_plus_scan_completed`.
- Services move under the new domain: `audiobookshelf_plus.continue_listening`,
  `audiobookshelf_plus.remove_progress` and `audiobookshelf_plus.get_year_in_review`.

Update any automations, scripts and dashboards that reference the old entity ids,
events or services.

### Known issues

- The `audiobookshelf_plus` domain has no entry in `home-assistant/brands` yet, so
  the integration icon does not resolve until a brands PR is merged.
