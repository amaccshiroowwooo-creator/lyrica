# Lyrica

Music library app with glass purple-red lyric UI. **No login, no setup** —
paste a public Spotify playlist (or album/song) link and its songs appear
in Lyrica, saved on-device. Tap **YT Music** on any track (or a playlist's
**YT Music queue** / **Copy tracklist**) and Lyrica searches that exact
song on YouTube Music, where it plays free (may have ads); Lyrica does
not download it. 30-second previews and local MP3/audio files you add
from your phone play inside Lyrica (offline, synced lyrics). Playlists
must be public (anyone with the link); Spotify's embed shows at most the
first 100 songs, and Lyrica says so when that limit is hit.

In-app updates: Setup -> Check for Updates. Published here in
`update/` (version.json + base64 apk.partNN chunks, public, no token);
the app verifies size + SHA-256 before opening the installer. When
nothing is playing the app shows an honest empty state — no fake track.

Every version is published both ways: the in-app update manifest above
AND a GitHub Release (tag `v<version>`, APK as downloadable asset,
notes from `RELEASE_NOTES.md`), created automatically by
`.github/workflows/release.yml` on each push to main.
