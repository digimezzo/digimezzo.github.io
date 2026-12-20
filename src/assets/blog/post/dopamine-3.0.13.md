# Dopamine 3.0.13

Hello everyone!

I am happy to share **Dopamine 3.0.13**, an update that brings significant improvements to library indexing speed, better lyrics support, new keyboard shortcut settings, and several bug fixes and security improvements.

You can now pin your favorite artists to the top of the artist list, configure keyboard shortcuts, and skip forward or backward by 10 seconds using the arrow keys. This release also introduces synced lyrics from LRCLIB, with lyrics cached to disk to avoid unnecessary downloads.

Under the hood, I have replaced TagLib with music-metadata for reading and editing audio metadata. Library indexing is now significantly faster, and Discord integration has been updated to use a native IPC client.

Here is the full change log:

### Added

- Downloaded lyrics are now cached to disk to avoid downloading them again
- Ability to pin artists to the top of the artist list (Thank you @JeongJongMun)
- Smoother progress bar animation
- LRCLIB synced lyrics provider with .lrc caching (Thank you @dbqp01)
- Replaced discord-rpc with a native IPC client (Thank you @dbqp01)
- Settings screen to configure keyboard shortcuts
- Pressing the arrow keys skips playback 10 seconds forward or backward
- Clicking or double-clicking the tray icon in Windows shows the main window

### Changed

- Massive improvements to library indexing speed
- Replaced TagLib with music-metadata for reading and editing audio metadata
- Artist lookups on MusicBrainz now use musicbrainz-api, which respects the MusicBrainz rate limits
- Improved downloading of album covers from Last.fm (Thank you @dbqp01)
- Updated the Italian translation (Thank you @413Michele)
- Updated the Simplified Chinese translation (Thank you @jeremyooh)
- Updated the Vietnamese translation (Thank you @honhatduy)

### Fixed

- Smart playlist text rules now correctly match values with uppercase accented letters (Thank you @vefose)
- Multiple critical security vulnerabilities
- Duplicate tracks caused by differences in file path capitalization on Windows
- Timed lyrics that are out of order are now displayed chronologically
- Some album images not displaying

A big thank you to everyone who contributed to this release!

Download [here](https://github.com/digimezzo/dopamine/releases/tag/v3.0.13).

P.S.: If you enjoy Dopamine, please consider donating via [PayPal](https://www.paypal.com/donate/?hosted_button_id=N9Z4D62P24KRU) or buying me a [coffee](https://ko-fi.com/S6S11K63U). Your support keeps the music going!