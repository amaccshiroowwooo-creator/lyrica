## Lyrica v1.1.0

Download **Lyrica-1.1.0.apk** below, or update in-app: Setup, then Check for Updates.

### Audio fix — no more silent failure
- **Real embed origin:** the full-song player now loads with a real youtube.com base/origin instead of a fake local origin that could break embed config and autoplay.
- **Bigger mini player:** 240x135 embed area in the corner (was 168x95, below the official minimum class), draggable, lyrics stay dominant.
- **Autoplay watchdog:** if the song is not playing within 4 seconds, the player expands with a clear "Tap play to start audio" prompt. Once playing, it shrinks back to the mini player by itself.
- **Visible status:** the player strip shows Loading / Playing / Paused / Error with the error code, so a screenshot shows exactly what happened.
- **Setup > Test audio:** plays a short test tone so you can check device audio separately from the song player.

Lyrica does not download songs, extract streams, or block ads; full songs play in the official embed player inside Lyrica and may have ads.

Installs over v1.0.9 (same signer), saved library, settings, and remembered song picks kept.
