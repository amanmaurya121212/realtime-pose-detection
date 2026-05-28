# Real-Time Pose Detection

A browser-based real-time human pose detection app. It captures the webcam feed,
runs the **PoseNet** deep-learning model (via [ml5.js](https://ml5js.org/)) to detect
body keypoints, and draws a live skeleton overlay on top of the video using
[p5.js](https://p5js.org/).

## Features

- Live webcam capture rendered to a p5.js canvas
- Real-time detection of 17 body keypoints (nose, eyes, shoulders, elbows, wrists,
  hips, knees, ankles)
- Skeleton drawn by connecting detected joints
- Face markers (eyes / nose) and per-joint keypoint dots
- Distance calculations between joints (shoulder width, limb lengths) — the
  scaffolding for overlaying an "Iron-Man-style" suit on the tracked body

## Tech Stack

- **p5.js** — canvas rendering and webcam capture
- **ml5.js** — PoseNet model wrapper (runs entirely in the browser, no server)
- Plain HTML / CSS / JavaScript

## Running Locally

PoseNet needs to be served over HTTP (the browser blocks webcam access on `file://`),
so start a small static server from the project folder:

```bash
# Python 3
python -m http.server 8000

# or Node
npx serve .
```

Then open <http://localhost:8000> and allow camera access.

## Project Structure

```
.
├── index.html   # loads p5.js, ml5.js and the sketch
├── sketch.js    # PoseNet setup + draw loop (keypoints, skeleton, distances)
└── style.css    # basic page styling
```

## Notes

- The optional Iron-Man **suit overlay** (helmet, arms, legs) is present in
  `sketch.js` as commented-out code. It expects image assets
  (`ironmanhead.png`, `suit.png`, `luphand.png`, etc.) that are **not included**
  in this repository. The skeleton-tracking demo runs without them.
