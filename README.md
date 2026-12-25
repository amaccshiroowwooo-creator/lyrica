# Lyrica

Music library app with a glass lyric UI. **No login, no setup** — paste a
public Spotify playlist (or album/song) link and its songs appear in
Lyrica, saved on-device. **Press any song and stay on the lyrics
screen:** the full song plays inside Lyrica in a tiny 168x95 mini player
(free, may have ads); Lyrica does not download it. The first time for a
song, tap the first result once in the compact picker sheet (or use **Prepare playlist** to match a whole playlist upfront, one tap per song, then every press is instant) — after
that, pressing the song plays it automatically with moving lyrics.
There are no preview buttons: tapping a song always means the FULL
song. Local MP3/audio files you add from your phone also play full
inside Lyrica (offline).

Also inside: search your whole library, Favorites (heart any song),
Recently Played, fullscreen lyrics focus mode with adjustable text
size, offline lyrics cache, sleep timer, auto-next queue playback,
adjustable theme color, beat waveform, and adjustable
speed/seek/volume. Playlists must be public (anyone with the link);
Spotify's embed shows at most the first 100 songs, and Lyrica says so
when that limit is hit.

**Downloads:** convert your own local media to audio (MP3 if the
device has a native MP3 encoder, otherwise M4A) or MP4, and use the
online downloader for direct media files and your own unencrypted
HLS (.m3u8) streams you are authorized to download: link preview,
paste/share intake, speed and time left, Wi-Fi only toggle,
persisted queue, background progress, and history. Platform page
links and encrypted streams are not supported.

In-app updates: Setup -> Check for Updates. Published here in
`update/` (version.json + base64 apk.partNN chunks, public, no token);
the app verifies size + SHA-256 before opening the installer. When
nothing is playing the app shows an honest empty state — no fake track.

Every version is published both ways: the in-app update manifest above
AND a GitHub Release (tag `v<version>`, APK as downloadable asset,
notes from `RELEASE_NOTES.md`), created automatically by
`.github/workflows/release.yml` on each push to main.
