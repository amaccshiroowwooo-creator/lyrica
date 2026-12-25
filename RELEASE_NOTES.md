## Lyrica v1.0.8

Download **Lyrica-1.0.8.apk** below, or update in-app: Setup, then Check for Updates.

### Fixed: FULL song audio in the mini player, no preview buttons
- **All preview buttons and labels are removed.** Every song row now has one action: tap the song (or FULL) and the FULL song plays in Lyrica. The tap-a-song setting is gone because there is only one behavior.
- **New full-song engine:** the first press for a song opens a picker sheet with search results inside Lyrica. Tapping a result is intercepted and swapped straight into the official embed player in a **visible 16:9 mini player** (draggable, Expand / Change / Close) while the lyrics interface stays the main screen. The previous hidden-player approach could stay silent; the player is now always visible while it plays.
- **Later presses are automatic:** Lyrica remembers the version you picked, so pressing the same song again loads the embed mini player directly — no picker, no leaving Lyrica.
- If a picked version cannot play embedded, Lyrica forgets it, says so, and reopens the picker so you can choose another result.
- Lyrics sync now aligns when the player actually reports playing, pauses when the player pauses, and auto-next still advances the queue when a song ends.
- **Lyrics no longer jump or overlap:** one monotonic position source (the embed player's own reported time when available) drives lyrics, progress, and the clock — backward/jittery reports freeze the display instead of jumping back, the active line only moves forward, all lines share one size so nothing overlaps, and only one scroll animation runs at a time.
- **Playlist header fixed:** Refresh / Delete buttons are no longer clipped at the top on tablet landscape.

Everything else stays: paste a public Spotify playlist link (no login, first 100 songs), local files full in Lyrica, moving synced lyrics, search, Favorites, Recently Played, lyrics focus mode, lyrics cache, sleep timer, auto-next, adjustable theme color, beat waveform, adjustable speed/seek/volume for in-Lyrica audio.

Lyrica does not download songs, extract streams, or block ads; full songs play in the official embed player inside Lyrica and may have ads. A first press per song needs one tap on a result; repeats are automatic.

Installs over v1.0.7 (same signer), saved library, settings, and remembered song picks kept.
