# AirTrace • Gesture Arcade

**[Play AirTrace on your phone or computer ↗](https://airtrace-by-layla.vercel.app)**

AirTrace is a browser-based gesture game by **Layla Kader Suma**. Trace a bowtie, diamond, and triangle using your fingertip in the air or directly on a touchscreen. The project explores a human–computer interaction question: how can someone tell when a camera-based interface has started, followed, and understood their gesture? A mirrored view, a live stroke, and immediate recognition feedback make each stage visible.

## How to play

1. Open the live game. The first target is a bowtie. Follow its guide in one continuous stroke and return to your starting point.
2. **Touch or mouse:** drag to draw and lift to submit. **Camera:** tap **Enable camera**, grant access, and hold one hand in view. Pinch your index finger and thumb together to draw, then separate them to submit.
   For a pinch-free camera option, tap **Point to draw**, trace with your index finger while keeping your palm visible, then tap **Finish stroke**. Brief tracking gaps pause the stroke. Resume near the last point within 1.4 seconds. Longer gaps or large jumps require a fresh stroke.
3. For the bowtie, go from upper left to lower right, straight up, diagonally to lower left, then straight up to close. A successful trace unlocks the diamond, then the triangle. Either drawing direction works.
4. Retry a missed shape as often as you like. **Restart** resets progress. **Stop camera** releases the webcam.

## Materials and technology

| Component | Role |
| --- | --- |
| Phone, tablet, or computer with a modern browser | Runs the game. A touchscreen or mouse works without a camera. |
| Optional front-facing camera | Supplies live hand motion. Camera mode needs permission, HTTPS or localhost, and an internet connection to load the model. |
| Google MediaPipe Tasks Vision 0.10.14 and Hand Landmarker | Estimate hand landmarks locally. Pinch distance relative to palm size controls when a stroke starts and ends. |
| JavaScript and Canvas 2D | Capture input, display the trail, and classify completed strokes. |
| HTML, CSS, and SVG | Provide the responsive layout, controls, and shape guides. |
| Vercel | Serves the static game over HTTPS. |

## Stroke stabilization

A time-aware fingertip filter suppresses small movements and responds faster to deliberate motion. A six-pixel path simplifier straightens the displayed trail while retaining corners. Recognition uses that same simplified path. Pinch mode uses separate start and release thresholds with a short hold to avoid triggering on a single frame.

## How recognition works

The hand model locates the fingertips. A separate geometric matcher identifies the drawn shape. It checks size, aspect ratio, and closure, normalizes the path, and samples 64 points at equal distances. It compares the stroke with the target outline in both directions and at different starting positions. A match advances the round.

The app processes camera frames on the device. Its code does not record video or upload frames. Camera tracking can lose the hand in poor lighting or when fingers overlap. The shape matcher expects approximately upright drawings. The distance threshold is a heuristic.

## Run and host

The complete game is in `index.html`. No package installation, build command, database, or API key is required.

```sh
git clone https://github.com/LaylaKader/air-gesture-recognizer.git
cd air-gesture-recognizer
python -m http.server 8000
```

Open `http://localhost:8000`. To host your own copy, import the repository into Vercel as a static project, choose **Other** for the framework, leave the build command empty, and serve the repository root. Another HTTPS static host can serve the same file.

## Verification

Synthetic recognition checks covered all nine combinations of the three drawn shapes and three target templates. Each shape matched its own target and was rejected for the other two. These checks cover the trajectory matcher. Live tracking also depends on the device, browser, lighting, and camera permissions.
