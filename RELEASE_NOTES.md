## Lyrica v1.0.2

Download **Lyrica-1.0.2.apk** below, or update in-app: Setup → Check for Updates.

### What's new
- **Spotify login loop fixed** — login now completes and sticks (separate login overlay + cookie persistence; email + password recommended, Google/Facebook SSO can loop in embedded views). Setup shows login status and the last login error.
- **Library import** — connect once and your Spotify playlists + Liked Songs import INTO Lyrica (metadata + cover art, cached on-device, browsable offline in My Library with FULL / 30s PREVIEW / NO PREVIEW badges).
- **Spotify never opens** — no deep links, no remote control. Spotify tracks play 30-second previews inside Lyrica where available (Spotify's API/DRM does not allow any app to copy full songs out).
- **Local music = full songs** — Add Music picks MP3/audio files from your phone into Lyrica: full offline playback with seek and synced lyrics.
- **Honest empty state** — nothing playing shows "Nothing playing", no fake track/lyrics/trend. Demo design only behind Setup → Preview design.
- **In-app updater** — Setup → Check for Updates downloads from this repo and verifies size + SHA-256 before install. No token needed.

Installs over v1.0.1 (same signer), settings and library kept.
