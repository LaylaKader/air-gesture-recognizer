# Air Gesture Recognizer

A standalone browser demo for tracing a bowtie in the air. MediaPipe Hand Landmarker tracks one hand. A separate trajectory matcher checks the shape of the stroke.

## Run locally

With Python 3 installed, run:

```sh
git clone https://github.com/LaylaKader/air-gesture-recognizer.git
cd air-gesture-recognizer
python -m http.server 8000
```

Open http://localhost:8000 in your browser. Drag on the pad with a mouse or finger to try it immediately. For camera mode, click **Enable camera** and allow access. The browser downloads the tracking runtime and model, then processes frames locally. Camera mode requires localhost or HTTPS.

## Draw a bowtie

Pinch thumb and index finger together and move your hand through the four corners: upper left → lower right → upper right → lower left → upper left. Release the pinch to classify. You can start at another corner or trace in reverse. Keep your hand visible throughout the stroke. Use **Stop camera** to release the webcam.

The classifier normalizes and resamples a closed stroke, then compares it with a bowtie template in both directions. The threshold is heuristic. Lighting, occlusion, and uneven hand movement can affect recognition.
