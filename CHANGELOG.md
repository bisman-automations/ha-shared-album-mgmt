# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.6] - 2026-12-27

### Changed

- **Nothing changes in Home Assistant.** This release updates the tools that check the code (ruff 0.17.8 and mypy 2.5.0). pillow-heif stays at 1.8.1, because 1.9 needs a newer Pillow than Home Assistant allows.

## [0.1.5] - 2026-12-04

### Fixed

- **A photo cut off partway no longer stops the sync.** When the connection to Apple dropped in the middle of a download, the whole sync stopped there: the other photos weren't fetched, nothing was recorded, and Status stayed on "syncing" until the next run. That photo is now tried again like any other connection problem, and if it still fails it's counted under Last error while the rest carry on.
- **Deleting an album removes its repairs.** A repair about the album (no longer shared, an untrusted host, low disk space) stayed under Repairs after the album was deleted, until Home Assistant restarted.

## [0.1.4] - 2026-11-27

### Security

- **Album photos stay behind a login.** Home Assistant serves everything in its `www` folder at `/local/` to anyone who can reach it, without a login. An album can no longer be saved in a folder there (including a media folder that points into `www`), and an album already there gets a repair saying so and how to move it. It keeps syncing until you do.

## [0.1.3] - 2026-11-21

### Changed

- **Less work during a sync.** While photos download, only the Status sensor
  is updated with the progress; the other sensors, the Problem sensor and the
  Latest photo update only when what they show changes. The download progress
  is still shown on the Status sensor and in the panel, but is no longer saved
  in history every half second.
- **`latest.jpg` is copied only when it changes.** A sync that brings no newer
  photo leaves `latest.jpg` as it is instead of copying the photo again. It is
  still written again if it was deleted or replaced by hand.

## [0.1.2] - 2026-11-20

### Fixed

- **Reconfigure keeps working on Home Assistant 2026.12.** Changing an album's
  link or name now saves and lets the integration reload itself once, instead
  of asking Home Assistant to reload it as well. Home Assistant 2026.12 refuses
  that double reload, so Reconfigure would have failed there.

## [0.1.1] - 2026-11-19

### Fixed

- Confirming the album folder no longer blocks the event loop. `Path.resolve()`
  (which follows symlinks so a folder cannot write outside the media
  directory) runs in the executor during setup, together with loading the
  album's store, and the same check is used when the options flow, the setup
  dialog or the sidebar panel saves settings. Tests now watch `Path.resolve`
  so a later regression fails CI.

### Changed

- Shared Album Mgmt is in the HACS default store. The README's Marketplace
  and HACS sections say you can search for it without adding a custom
  repository; the custom repository steps stay as a fallback.
- Ruff 0.17.6, up from 0.17.5. The newest Home Assistant test harness is
  still 2026.10.4, and the 2026.10 minimum stays on its current pin.

## [0.1.0] - 2026-11-18

### Added

- First release: sync public iCloud shared albums (`photos.icloud.com/shared/album/…`
  and older `icloud.com/sharedalbum/#…` links) into a Home Assistant media
  folder, one config entry per album, no Apple ID needed.
- Photo format per album: convert HEIC to JPEG (largest version), keep
  originals as-is (largest version), or Apple's smaller JPEG.
- When a photo leaves the album: quarantine (restore or delete later), keep,
  or delete, with baseline, empty-listing, partial-listing, mass-removal and
  unchanged-file safety checks.
- Trusted-host allow-list for CloudKit partition (`pNN-ckdatabasews`),
  shared-streams and download hosts, extra trusted hosts per album, and a
  Repairs issue that trusts a new host.
- Sidebar panel for admins: album tabs with status and progress, a photo
  grid, quarantine review, settings, and adding albums.
- Sensors (status, last sync, items, space used, quarantined, last error), a
  problem binary sensor, a Sync now button and a latest-photo image entity.
- Actions: `sync_now`, `rebuild_index` and `purge_quarantine`.
- `index.json` and `latest.jpg` compatible with iCloud Shared Album Sync, and
  an `albums.json` catalog.
- Diagnostics with the album link and id redacted.
- Checked against a live public album: links are matched without regard to
  case in the scheme and host (`Https://…`), partition hosts with an explicit
  `:443` port are trusted, the album name is read from the share record's
  `cloudkit.title`, Apple's `Signature: …` data in the description field is
  not shown as a caption, and Apple's smaller JPEG falls back to the original
  (HEIC converted to JPEG) when Apple keeps no smaller JPEG. Modern links
  carry no contributor, so that field stays empty for them. Sanitized
  recorded responses are part of the tests.

[0.1.6]: https://github.com/bisman-automations/ha-shared-album-mgmt/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/bisman-automations/ha-shared-album-mgmt/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/bisman-automations/ha-shared-album-mgmt/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/bisman-automations/ha-shared-album-mgmt/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/bisman-automations/ha-shared-album-mgmt/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/bisman-automations/ha-shared-album-mgmt/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/bisman-automations/ha-shared-album-mgmt/releases/tag/v0.1.0
