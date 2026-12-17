# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versioning follows [Semantic Versioning](https://semver.org/).
中文版本见 [CHANGELOG.zh-CN.md](CHANGELOG.zh-CN.md)。

## [Unreleased]

## [0.6.0] - 2026-12-19

### Added
- Three new search tabs: artists, albums, podcasts (bilingual). Artists/albums drill
  down (top-50 hot songs / full album tracks, with Play All); podcasts search returns
  playable episodes directly (official `search/voice/get`) and reuse the existing
  playback chain.
- All five search kinds now go through the signed `weapi search/get`: the anonymous
  plain `api/search/get` is silently emptied by NetEase risk control (-462); error
  codes are passed through instead of fake-empty success.
- Album drill-down fix: tracks live in the top-level `songs` of `v1/album/{id}`
  (`album.songs` is always empty).
- Docs: "Multiple agents (profiles) in one gateway" section — per-profile install
  semantics, the built-in missing-backend hint, per-profile provisioning commands,
  and the shared gateway-root fallback.

### Fixed
- The new portal shell force-flattened the plugin's frosted-glass panel
  (`portal-floating.css` declares `backdrop-filter: none` at specificity (0,5,1));
  the plugin reclaims glass + 62% translucency with `!important`, verified by a
  cascade A/B experiment in a live portal-shell probe window.
- Search tab row no longer squeezes (`flex-shrink:0`); horizontal scroll on narrow panels.
- The "N songs" counter in search results now goes through the bilingual i18n messages.

## [0.5.0] - 2026-11-10

### Added
- **SMS verification-code login**: sign in with phone number + 6-digit code beside the QR code on the Account tab — official web endpoints, 60s resend cooldown, Chinese/English error hints, and a one-click 打开验证页面 button that opens NetEase's official risk-control verification page when error 8810 / -462 appears.
- QR login strategy ladder: official classic web QR content + the new type=3 protocol, automatic downgrade when risk-control codes (-462 / -460 / 8810 / 8821) bite, plus a manual QR-swap button in the panel.
- Blocked-QR guidance now suggests switching to SMS login instead of regenerating codes; the cookie fallback hint covers both methods (以上两种方式被风控拦截？).
- Frosted-glass panel surface (translucent 62% surface + 12px blur, tuned on real hardware).
- Banner redrawn from a pure SVG source (`docs/banner.svg` is now authoritative): vinyl record + traced beamed note + articulated tonearm + x-gradient contour field.

### Fixed
- Personal FM rows show a signal-tower placeholder icon when the track carries no cover (was an empty slot).
- Transient TLS/transport glitches (SSL EOF bursts from NetEase load balancers) now retry with exponential backoff instead of surfacing as panel errors.
- SMS endpoints corrected to the live official ones (the eapi captcha/login variants are dead upstream) and the login payload field fixed to `phone`.

### Changed
- Catalog review remediation (pre-listing): QR login runs as a plain client again — the pre-create /discover NMTID warm-up existed to slip past NetEase's risk check and has been removed (SMS login and cookie import remain the fallbacks if QR gets blocked).
- Delisted / unlicensed songs are no longer force-inserted into the liked playlist; NetEase's own refusal message is shown to the user instead.
- The 打开验证页面 button only opens `https://*.163.com` URLs taken from NetEase's response.
- `/diag` caps the stored size of each breadcrumb event.
## [0.4.0] - 2026-11-09

### Added
- The status-bar dots now dance to the **real audio spectrum**: the fake scrolling marquee is replaced by a live analyser (Web Audio) wired straight into the playing stream — bass hits punch through the dot grid, pauses decay smoothly.
- Per-track CORS probe with automatic fallback: if a CDN ever stops sending `Access-Control-Allow-Origin`, playback stays audible and the visualiser quietly steps aside.
- Visualiser self-heal: a dead audio chain (suspended context / tainted element) rebuilds a clean player automatically; the status bar falls back to the classic marquee when no spectrum is available.
- Previous-track button on the status bar with official rewind semantics (>3s restarts the current track, ≤3s jumps to the previous).
- Vinyl record player art: the Now Playing cover spins as a black-groove record with an articulated S-shaped tonearm that drops onto the record on play and parks off it on pause; the current track's thumbnail renders as a mini spinning disc in every list.
- `/diag` breadcrumb route persists visualiser events to disk for troubleshooting.

### Changed
- Visualiser loop rebuilt to survive pause/resume/track changes without re-creating the audio graph; AudioContext is closed on plugin dispose.

## [0.3.0] - 2026-11-09

### Added
- Like button (♥) on the status bar itself, next to the transport controls — tap to collect, tap again to un-collect, exactly like the official player bar. Filled red when the current song is already liked.
- Heart states are synced from the server after login, so the button (and every song row) reflects the real "Liked Music" playlist, including songs collected on other devices.

### Fixed
- Like/unlike API call used wrong request parameters and silently never worked for logged-in accounts; it now toggles reliably in both directions.
- Unlicensed / delisted songs can now still be collected (forced insert into the liked playlist fallback).

## [0.2.0] - 2026-11-09

### Added
- "For You" tab: Daily Recommendations, recommended playlists (including the official Private Radar dynamic list), and Personal FM with one-tap play.

## [0.1.0] - 2026-11-07

### Added
- Initial release: status-bar mini player for NetEase Cloud Music — search, playback, synced lyrics, playlists, liked songs, volume/mode controls, QR login and cookie login, bilingual UI (EN/中文).
