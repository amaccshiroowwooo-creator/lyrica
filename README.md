# Lyrica

Spotify playlist player with glass purple-red lyric UI. In-app updates:
Setup -> Check for Updates. Published here in `update/` (version.json +
base64 apk.partNN chunks, public, no token); the app verifies size +
SHA-256 before opening the installer. When nothing is playing the app
shows an honest empty state — no fake track.
