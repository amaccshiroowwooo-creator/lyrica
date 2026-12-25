# Lyrica

Music library app with glass purple-red lyric UI. Imports your Spotify
playlists + Liked Songs INTO Lyrica (metadata + cover art, cached
on-device) and plays 30-second previews in-app — it never opens the
Spotify app. Spotify does not allow any app to copy full songs out, so
full songs come from local MP3/audio files you add from your phone
(full playback, offline, synced lyrics).

In-app updates: Setup -> Check for Updates. Published here in
`update/` (version.json + base64 apk.partNN chunks, public, no token);
the app verifies size + SHA-256 before opening the installer. When
nothing is playing the app shows an honest empty state — no fake track.

Spotify connect note: new developer apps are in Development Mode — add
your Spotify account email under Dashboard -> app -> Settings ->
**Users and Access** or Spotify returns 403. Lyrica Setup shows the
exact error + fix steps and a Reconnect button.

Every version is published both ways: the in-app update manifest above
AND a GitHub Release (tag `v<version>`, APK as downloadable asset,
notes from `RELEASE_NOTES.md`), created automatically by
`.github/workflows/release.yml` on each push to main.
