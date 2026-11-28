# Moorhen Video Synthesiser

A sound-reactive retro video effects app that runs in the browser. Moorhen takes live video from your camera (or a video file you load) and bends it in time with sound: pixelating, posterizing, colour-splitting and ghosting the picture as the music plays. The look is 8-bit console meets 1970s pop video.

Everything lives in a single file, `index.html`: no build step, no dependencies, no server-side code.

## Running it

Camera and microphone access only works over `https://` or `http://localhost`. It won't work if you open the file directly (`file://`).

```bash
cd MoorhenVideo_v1.4.1
python3 -m http.server 8000
# then open http://localhost:8000
```

Click **Start** and allow camera and microphone access. Play some music out loud and watch the picture react.

It is also deployed via GitHub Pages at https://doctorbrassica.github.io/.

## How it works

```
camera / video file → hidden <video> → 320×240 work canvas
    → effect chain (each effect driven by an audio band)
    → display canvas (crisp, smoothing-off upscale)

microphone / file soundtrack → Web Audio AnalyserNode
    → loudness + bass / mid / treble bands → attack/decay envelopes
```

- **Low-resolution work canvas.** All effects run on a 320×240 canvas, which keeps pixel processing fast. The low resolution is also the aesthetic. The display canvas upscales it with smoothing turned off, so pixels stay crisp and chunky.
- **Audio drivers.** The analyser produces four drivers: overall **level**, plus **bass** (20–250 Hz), **mid** (250 Hz–2 kHz) and **treble** (2–10 kHz). Each one is smoothed with a fast-attack, slow-decay envelope, so effects punch in on beats and melt away afterwards.
- **Per-effect drivers.** Every effect has a dropdown for the driver that moves it. So, for example, the kick drum can crunch the pixels while the hi-hats tear the colours apart.

## Effects

They run in this order (order matters):

| Effect | Default driver | What it does |
|---|---|---|
| **Manifold** *(new, off by default)* | level | 3D timbre trail drawn over the video (see below) |
| **Pixelate** | bass | Block size grows with the sound (2 px quiet → 24 px loud) |
| **Posterize** | mid | Fewer colour levels per channel when loud (7 → 2) |
| **RGB Split** | treble | Red and blue channels slide apart: analogue-TV colour fringing |
| **Edge Glow** | treble | Fluorescent outlines; pick a base colour, and optionally let a band spin the hue |
| **Scanlines** | level | CRT raster + vignette; louder sound gives a darker raster |
| **Trails** *(off by default)* | level | Video feedback ghosting that blooms outward; louder sound gives longer smears. Zooms from the Manifold's trail head when that effect is on (`from:trail`), or from the centre |

Each effect has its own checkbox in the FX bar.

## Sources

- **Camera + microphone.** The front camera is mirrored. The **⟲ Front/Back** button switches cameras on phones.
- **Video file.** **Video…** loads a local file, which plays on loop. Its soundtrack drives the effects and plays through your speakers. Use the **Source** menu to switch between camera and file.

The microphone is never routed to the speakers, to avoid feedback.

## Recording

**● Rec** (or **R**) records the output as a `.webm` file with sound, at 1280×960 with crisp pixels. Press it again to stop, and the file downloads automatically. On phones, a **Share clip** button also appears so you can send the recording to the share sheet.

For an Instagram-friendly MP4:

```bash
ffmpeg -i moorhen-<date>.webm -c:v libx264 -pix_fmt yuv420p -crf 18 -preset slow \
       -c:a aac -b:a 192k -movflags +faststart insta.mp4
```

## Controls

| Key / action | Effect |
|---|---|
| **Space** | Show the controls (they auto-hide ~2.6 s after the mouse stops while live) |
| **F** / ⛶ | Toggle fullscreen |
| **R** / ● Rec | Start / stop recording |
| Tap the picture (touch) | Show / hide the controls |
| **Sensitivity** slider | Scales how strongly sound drives the effects |
| **Motion** slider | How strongly movement in the video steers the Manifold (0 = ignore, 1 = default, 4 = very twitchy) |

On phones, the app fills the screen and the control bars scroll sideways. It also works as an "Add to Home Screen" app, and it keeps the screen awake while running.

## New in v1.4.0: the Manifold effect

The Manifold plots the *character* of the sound rather than its loudness, as a glowing trail in a slowly rotating 3D space:

- **X: spectral tilt** (MFCC 1). Bassy/dark versus bright.
- **Y: spectral bend** (MFCC 2), pushed downward by **spectral flux**. Drum hits and plucks "strike" the trail down; steady notes ride high.
- **Z: texture** (MFCC 3).

Each axis auto-ranges to whatever it is hearing. Points are born white, fade through cyan to red, and disappear after 5 seconds. A noise gate (tied to the Sensitivity slider) stops the trail drifting in silence.

Its controls:

- **Driver dropdown.** Sets brightness and orbit speed.
- **into FX / over FX.** Chooses where it sits in the chain. **into FX** draws it first, so pixelate, posterize and the other effects process it along with the video. **over FX** draws it just before Scanlines, so it stays crisp.

The trail is drawn additively (it adds light), so it shows best on darker footage. The live feature values are available in the browser console as `DEBUG.manifold`.

The Manifold effect is a reimplementation of the package from https://github.com/DostoevskysPiano/bird-song, which is itself a reimplementation of the Spatiotemporal Acoustic Manifold concept, inspired by the work of [Lucio Arese](https://www.lucioarese.net/) and his "Seeing Birdsong" (Visual Birds) series.

The original uses Three.js/WebGL. Moorhen's version is rewritten in plain canvas 2D, with a small hand-rolled 3D projection, so the app stays a single dependency-free file.

## New in v1.4.1: the video and the Manifold interact

Three low-cost links between the trail and the picture:

- **Blend mode** (Manifold's `glow / invert / overlay / screen` menu). *glow* adds light, as in v1.4.0, and shows best on dark footage. *invert* uses a difference blend, so the trail cuts through any footage, bright or dark. *overlay* and *screen* tint the video instead.
- **Trails follow the trail head** (Trails' `from:trail / from:centre` menu). With both effects on, the feedback ghosting zooms outward from wherever the Manifold is currently drawing, so the smear drifts around the frame with the sound. The anchor eases towards the head rather than snapping, and falls back to the centre when the Manifold is off or silent.
- **Movement steers the Manifold** (Manifold's `motion:on / off` menu). Each frame, the untouched video is shrunk to 32×24 and compared with the previous frame. More movement swings the camera up over the top of the manifold, and the side of the picture you move on sets which way it spins, so you can play it with your body as well as with sound. The **Motion** slider sets how strongly: higher values boost the response, let smaller movements count, and give bigger spins and tilts. The measurement is taken before any effects run, so the effects' own flicker doesn't count as motion. It costs about 0.02 ms per frame.

Live values are in the browser console as `DEBUG.motion`.

## Browser notes

- Works in current Chrome, Edge, Firefox and Safari (desktop and mobile).
- Echo cancellation, noise suppression and auto-gain are switched off on the mic, so music dynamics reach the effects intact.
- If the browser blocks video playback, pick the file again with **Video…**.
