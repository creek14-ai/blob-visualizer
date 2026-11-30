# Vintage Blob Visualizer

Psychedelic audio-reactive visualizer for Android phones. Designed for projector / HDMI output.

## Features
- Microphone input with adaptive thresholds (handles phone mic compression)
- Bass (40–140 Hz) + Snare (160–380 Hz) onset detection
- 6-second BPM estimation once energy exceeds threshold
- Continuous moving-average BPM adjustment for live timing changes
- Phase-locked pulsing with latency compensation (~80 ms)
- Black background, high-contrast bold stage colors
- Dim blobs when BPM is not locked
- Continuous organic amoeba-like movement with size/reach pulses
- Soft overlapping blobs that visually join and separate

## Quick Test (before hosting)
1. Download `visualizer.html`
2. Transfer it to your Android phone
3. Open it in Chrome
4. Tap "Start Mic" and allow microphone access
5. Play music near the phone
6. Plug in USB-C → HDMI adapter for projector output
7. Press `F` or use browser menu for fullscreen
8. Double-tap the screen to hide/show the status overlay

## Host on GitHub Pages (recommended)
1. Create a free GitHub account
2. Create a new public repository (e.g. `blob-visualizer`)
3. Upload `visualizer.html` and rename it to `index.html`
4. Go to Settings → Pages
5. Source: Deploy from branch → main → / (root)
6. Wait a minute, then open the provided URL on your phone

The page is fully client-side. Once loaded, it works offline (mic still required).

## Controls
- Double-tap: toggle status overlay
- `F` key (or browser fullscreen): enter/exit fullscreen
- Colors slowly cycle between bold stage colors while BPM is locked

## Notes
- Best results with music that has clear kick/snare energy
- Phone mic compression is handled via adaptive thresholds
- Latency compensation is set to ~80 ms (typical audio buffer + processing). You can tweak `LATENCY_COMP_MS` in the code if needed.
- Designed for dark rooms / projectors (pure black background)

Enjoy the show.
