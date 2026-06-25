# Anemometer (no extra hardware)

A single-file web app that estimates wind speed *and visualizes airflow* using only a smartphone's built-in microphone, camera, and compass. Works on OnePlus Nord 4 (Chrome) and any modern mobile browser. Hosts on GitHub Pages.

## Features

- **Two sensing modes** — microphone (acoustic) and camera (optical flow). Permission requested each session.
- **All units** — m/s, km/h, mph, with Beaufort scale label.
- **Live flow visualization** layered on the camera feed (or canvas in mic mode):
  - **Flow arrows** — per-cell Lucas-Kanade optical flow vectors (real motion)
  - **Heatmap** — frame-difference intensity per cell (real motion)
  - **Particles** — animated drift particles steered by flow + speed
  - All three toggle independently.
- **History panel** — 60-second speed timeline + 16-sector wind rose.
- **Direction estimation** — phone compass (DeviceOrientation) combined with dominant optical-flow direction in camera mode; phone heading only in mic mode (sound has no spatial info).
- **Calibration** — preset profiles (indoor/outdoor) + manual calibration to a known wind, stored per method.
- **Privacy** — all sensors stop the moment you tap Stop, leave the page, or background the tab.

## Deploy to GitHub Pages

1. Create a public repo, e.g. `anemometer`.
2. Drop `index.html` at the repo root and commit.
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / root → Save.
4. Wait ~30 s. Live at `https://<username>.github.io/anemometer/`.
5. HTTPS is required for mic/camera/compass access — GitHub Pages provides this automatically.

## How the visualizations work

**Arrows & heatmap (camera mode).** The video is downsampled to 80×60. A 16×12 grid of cells runs a Lucas-Kanade optical-flow solve at the center of each cell using a 5×5 neighborhood — giving a real per-cell motion vector. The heatmap colors cells by frame-difference magnitude; the arrows draw each cell's flow vector.

**Particles (both modes).** Particles are spawned at the screen edge opposite the flow direction and drift across at a speed proportional to the current m/s reading. In camera mode they ride the average optical-flow direction; in mic mode they drift left→right by default.

**Direction.** `DeviceOrientation` gives the phone's heading. In camera mode the dominant flow vector is rotated by the heading to estimate true direction. In mic mode only the phone's heading is shown — sound carries no directional information. The compass listener is removed on Stop.

## Honest limits

- Mic readings inflate near speech, music, or HVAC hum.
- Camera shake reads as wind — brace the phone.
- Compass on Android phones drifts; calibrate by waving the phone in a figure-8.
- Without manual calibration, absolute m/s values are rough estimates. *Relative* readings (this corner vs that corner of the room) are far more meaningful.
- This is a teaching tool / estimator, not a certified instrument.

## Privacy

No network calls. No analytics. No persistence beyond a calibration factor in `localStorage`. All sensors release on Stop / page hide / unload.
