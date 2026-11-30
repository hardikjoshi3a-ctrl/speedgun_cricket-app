# SpeedGun — Cricket Bowling Speed Estimator

A lightweight, mobile-friendly web app that estimates the speed of a cricket delivery from a video. Pick the moment the ball is released, pick the moment it arrives, tell the app how far the ball travelled, and SpeedGun works out the speed along with an estimated range and a quality rating.

The whole app is a single HTML file with no build step, no dependencies and no backend. Your video is processed on your device and is never uploaded.

> SpeedGun is an independent educational tool. It is not affiliated with the ICC or any governing body, and its results are estimates, not certified radar readings.

## Features

- **Record or upload** a delivery: record with the device camera, or pick an existing video from your gallery or files.
- **Frame-accurate marking**: step forward or back one frame at a time (once you enter the source FPS) and mark the *release* and *arrival* moments.
- **Two timing modes**
  - *Constant (CFR)*: time is calculated from the selected frame numbers and the FPS you enter.
  - *Variable / unknown*: time is the difference between the two selected timestamps.
- **Distance in metres or feet**, with an adjustable distance uncertainty.
- **Distance helpers** for when you have no tape measure: estimate from your step count, your foot length, or a known object such as a bat or a stump (71.1 cm).
- **Results at a glance**: speed in km/h and m/s, time, distance, an estimated range, and a Good / Moderate / Poor quality rating.
- **Saved results**: keep recent measurements on the device.
- **My measurements**: store your foot length, step length and hand span once and reuse them in the distance helpers.
- **Light and dark themes**, remembered between visits (the first visit follows your system setting).
- **App-like, screen-by-screen flow** with large touch targets, no page scrolling, and a built-in guidelines screen.

## How it works

1. Open the app and tap **Record video** or **Upload video**.
2. Confirm the clip details and enter the source frame rate (for example 120 or 240 FPS).
3. Pause the video at the exact moment of release and tap **Set release**, then pause at the arrival point and tap **Set arrival**.
4. Enter the distance the ball travelled, or use **Help me estimate**.
5. Tap **Calculate speed**.

The speed is calculated as:

```
speed (km/h) = distance (m) / time (s) × 3.6
```

The estimated range combines the distance uncertainty you enter with a timing uncertainty of one frame (1 ÷ FPS, or 0.02 s if no FPS is given), taken at their extremes. The quality rating is based on how large those uncertainties are relative to the distance and time. The range does not include other sources of error such as motion blur, choosing the wrong event, camera angle, or the real ball path.

## Getting started

There is nothing to install. Use any of these:

- **Open locally**: download `speedgun1.html` and open it in a modern browser.
- **GitHub Pages**: enable Pages for this repository (Settings → Pages) and open `https://<your-username>.github.io/speedgun_cricket-app/speedgun1.html`.
- **Any static host**: upload the file to any web server or static hosting service.

Camera recording needs a secure context, so use HTTPS (GitHub Pages provides this) or `localhost`. Uploading a video works everywhere.

## Tips for good results

- Use genuine high-frame-rate footage, 120 FPS or higher if possible.
- Keep the camera steady, the ball visible and the lighting good.
- Use the original clip. Social media apps can change frame timing.
- Choose the real release moment and a clear arrival point.
- Enter the distance the ball actually travelled, not automatically 22 yards. If the ball bounces before the arrival point, the distance must follow the real path.
- A measured distance is always better than a step or object estimate.

## Limitations

SpeedGun can calculate speed from two selected moments and a distance you supply, and show its assumptions and an estimated range. It cannot:

- guarantee the exact FPS of a video, since browsers cannot reliably read it from ordinary video metadata, so you need to confirm it yourself
- find the ball automatically
- work out the real ball path from a single distance
- provide a certified, professional reading

## Privacy

- Videos are processed entirely on your device. Nothing is uploaded.
- Your measurements, saved results, theme choice and first-run acknowledgement are stored in your browser's `localStorage` on that device only. No account is needed.
- For appearance only, the page loads fonts from Google Fonts and sample images from picsum.photos and Pixabay. If these cannot load, the app falls back to system fonts and hides the images, and still works.

## Using it inside a WebView

Because SpeedGun is one static page, it can be shown inside a WebView (for example the WebViewer component in MIT App Inventor) by pointing the WebView at the hosted URL. The page uses its own in-app toast and dialog instead of `alert()` and `prompt()`, which many WebViews block. Camera and file-picker support inside a WebView depends on the host app and device, so test recording and upload on your target device.

## Tech

- Plain HTML, CSS and vanilla JavaScript in a single file
- `MediaRecorder` and `getUserMedia` for in-browser recording
- `localStorage` for saved data

## Files

| File | Description |
| --- | --- |
| `speedgun1.html` | The complete app |
