# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[semantic versioning](https://semver.org/).

## [0.1.1] - 2026-11-06

### Fixed

- After a reconnect, the plugin closes out any turn the old connection left open and, on
  `livekit-agents` versions that support it, restarts the audio clock for the new
  connection. Versions without that support keep working.
- Audio already sent is reported in usage when a connection ends early.
- A flushed final now ends the turn, so the next turn gets its own `START_OF_SPEECH`.

### Changed

- Tested with livekit-agents 1.8.10 and 1.8.11.
- Repository, issue and changelog links now point to
  [SaidwireLLC/saidwire-integrations](https://github.com/SaidwireLLC/saidwire-integrations).
- Cleaned up the README and package text.

## [0.1.0] - 2026-10-31

### Added

- `saidwire.STT`: streaming speech-to-text over WebSocket with interim and final
  transcripts, START/END_OF_SPEECH and usage events, and `recognize()` for pre-recorded
  audio.
- `manual_flush` support: the session's end-of-turn flush sends `Finalize`, which is
  answered right away with the final transcript.
- `early_word` events, `KeepAlive` while idle, `update_options()` with reconnect.
- Waits and retries while the service is starting up (HTTP 503 / 429 with `Retry-After`).
- Tested with livekit-agents 1.8.10.
