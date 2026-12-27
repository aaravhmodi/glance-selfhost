<div align="center">

<img src="docs/logo.svg" width="76" alt="">

# Glance

**Spend video bits where the viewer is looking.**

Gaze-tracked video compression from an ordinary webcam, in the browser,<br>with an honest test of whether it beats a normal encoder.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-990000?style=flat-square&logo=webgl&logoColor=white)
![WebCodecs](https://img.shields.io/badge/WebCodecs-VP9-4285F4?style=flat-square)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Face_Landmarker-0097A7?style=flat-square)
![Python](https://img.shields.io/badge/Python-ffmpeg_harness-3776AB?style=flat-square&logo=python&logoColor=white)
![Local-first](https://img.shields.io/badge/local--first-no_external_requests-1f4d35?style=flat-square)

[What it does](#what-it-does) · [Try it](#try-it) · [Results](#results) · [How it works](#how-it-works) · [Limits](#limits-and-what-is-not-measured)

<img src="docs/demo.webp" width="880" alt="Demo video of glance">

<p><a href="docs/demo.mp4?raw=true">Download the 35-second demo as MP4</a></p>

<sub>The demo on its built-in test pattern. The percentage compares the same quantiser setting, not equal quality: see <a href="#results">Results</a> for the fair comparison.</sub>

</div>

## What it does

Your eye only sees sharply in a small patch (about 5° across). Everything outside it can be coarser without you noticing. Glance applies that to video calls.

<table>
<tr>
<td width="50%" valign="top">

**Tracks your gaze**

From a normal webcam, in the browser. Nine dots to calibrate, no special hardware.

</td>
<td width="50%" valign="top">

**Sharp where you look**

The video is progressively blurred away from your gaze, before it is encoded.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Side by side, live**

A normal and a foveated stream from the same frames, with bitrate and percent saved.

</td>
<td width="50%" valign="top">

**Reports where it loses**

An offline harness scores quality where the viewer looks, against a baseline with identical encoder settings.

</td>
</tr>
</table>

## Try it

You need Chrome, and either Docker or Node 22+. Everything runs on your machine and makes no external requests.

**1. Start it.**

```sh
git clone https://github.com/aaravhmodi/glance-selfhost && cd glance-selfhost
docker compose up -d --build   # http://localhost:8095
```

For development instead: `cd web && npm ci && npm run dev` (http://localhost:5173).

**2. Tell it your screen width**, so degrees are right: add `?screencm=<width in cm>` to the address (and `&dist=<cm>` if you do not sit 60 cm away).

**3. Allow the webcam, then press:**

| Key | What happens |
| --- | --- |
| **C** | Follow the 9 dots to calibrate |
| **T** | Test the accuracy, in degrees |
| **E** then **S** | Start both encoders and show them side by side |
| **R** | Tint the picture to show where the bits go |

No webcam? Press **E** then **S** and move the mouse: it stands in for your gaze. Video clips are not included; [`web/public/clips/CREDITS.md`](web/public/clips/CREDITS.md) says how to add them.

## Keys

| Key | Action |
|---|---|
| `M` | Toggle mouse or eyes as the gaze source (falls back to the mouse after 500 ms without a face) |
| `C` | Calibrate (Esc cancels) · `X` recenter · `T` validate accuracy |
| `V` | Camera view with landmarks, eye corners and iris circles |
| `1`-`9` | Pick a source: clips, then webcam |
| `F` | Preview the foveation on the main view |
| `E` | Start the two encoders · `S` split screen with live kbps and percent saved |
| `R` | Reveal: tint the quality map (red sharp, blue coarse); drawn on the viewer only, never encoded |
| `B` | Bad-network mode: both encoders at 500 kbps CBR |
| `G` | Record the gaze trace; a second press downloads JSON |

## Results

Foveal PSNR is measured in a disc around the true gaze point. All gaze traces are **synthetic**
(seeded generators), clips are those listed in `web/public/clips/CREDITS.md`, and every comparison uses identical
encoder flags for both streams.

| Method | Video-call clips, equal bitrate | Busy, screen and game clips, equal bitrate | Bitrate saved at equal foveal quality |
|---|---|---|---|
| **Per-block quality** (H.264, x264 ROI) | **+2.72 to +3.46 dB, wins 9 of 9** | −0.28 to +4.40 dB, wins 8 of 9 | **46.5 to 62.0 %** on all six clips |
| **Blur pre-filter** (VP9, what the browser demo does) | −3.15 to +0.48 dB, wins 5 of 29 (mean −1.14 dB) | +1.05 to +4.59 dB, wins 24 of 24 | 0.8 to 15.9 % on calls (6 of 10), 41.6 to 48.5 % on busy content |
| **Two-layer grid** (VP9 low-res base plus a sharp crop) | −5.36 to −3.32 dB, wins 0 of 9 | +0.57 to +2.78 dB, wins 9 of 9 | not reached on calls, 14.6 to 27.5 % elsewhere |

<p align="center">
  <img src="results/charts/exp_a_saved.svg" width="48%" alt="Bitrate saved at equal foveal quality, by clip and fovea size">
  <img src="results/charts/exp_b_gain.svg" width="48%" alt="Foveal PSNR gain at equal bitrate, by clip and bitrate cap">
</p>

**What this says**

- Only **per-block quality** wins on video calls, by about **+3 dB** where the viewer looks, or about
  **half the bitrate** at the same foveal quality. It needs a native encoder: no shipped browser API
  exposes per-region quality (`docs/research.md` §8).
- The **blur pre-filter** the browser demo uses is bit-exact inside the fovea before encoding, but it
  **loses on talking heads** once the encoder's rate control sees a moving fovea. It wins on busy
  content, and the skeptic audit below says how much of that is real.
- **Tracker error is fatal for blur.** With simulated lag and error it lost in all 21 tracker-error
  conditions (mean −6.17 dB at 100 ms lag); 100 ms of lag alone gives about 2.9° of realised error
  on a saccade.

<p align="center"><img src="results/charts/tracker_error.svg" width="60%" alt="Foveal PSNR loss as simulated tracker error grows"></p>

### The skeptic audit

`offline/experiments/skeptic.py --all` attacks the results instead of confirming them
(`results/raw/skeptic.json`):

- **Measurement and baseline are fair.** An independent scorer agrees within 0.005 dB, and both
  streams use the identical encoder command.
- **Busy-content gains are partly dropped frames.** At ≤1000 kbps the baseline drops 50 to 86 of 90
  frames. Counting only frames both streams encoded, the river gain falls from +3.59 to +0.23 dB and
  the spreadsheet gain from +3.04 to +0.61 dB. At 4000 kbps, with almost no drops, the gain is real
  (+2.77 and +4.61 dB).
- **Blur's call-clip loss comes from a jumpy trace.** With a fixed or calm call-like gaze it wins by
  about 1 dB; with a trace that jumps every 0.2 to 0.6 s it loses everywhere.
- **Scoring just outside the fovea is unforgiving.** Over a disc 1.5× the fovea radius, blur loses
  even with a fixed gaze (+1.08 to −2.87 dB).
- **A real bug was found and fixed:** on ffmpeg 8 the pre-filter corrupted tagged mp4 clips. There is
  now a regression test.

Full numbers: [`docs/results_experiments.md`](docs/results_experiments.md) (generated from
`results/raw/*.json`).

## How it works

```mermaid
flowchart LR
  CAM[Webcam] --> LM[MediaPipe Face Landmarker<br/>478 landmarks · iris · head pose]
  LM --> FEAT[Features<br/>iris offsets · yaw · pitch · lid opening]
  FEAT --> REG[Calibrated ridge regression<br/>9 dots · leave-one-dot-out CV]
  REG --> FILT[One-Euro filter<br/>+ saccade snap]
  FILT --> GAZE((Gaze x, y))
  SRC[Clip · webcam · synthetic] --> FOV
  GAZE --> FOV[WebGL2 foveator<br/>Gaussian quality falloff · mip LOD]
  SRC --> ENC1[VP9 encoder A<br/>normal]
  FOV --> ENC2[VP9 encoder B<br/>foveated]
  ENC1 & ENC2 --> DEC[Decoders]
  DEC --> SPLIT[Split screen<br/>live kbps · % saved]
```

| Part | Where | What it does |
|---|---|---|
| Gaze features | `web/src/gaze/features.ts` | Pure maths: iris offsets in eye widths per eye, head pose from the transform matrix, eyelid opening |
| Calibration | `gaze/regression.ts`, `gaze/calib.ts` | 9 dots, corners first, 300 ms drop then 1 s sample, per-dot median; ridge regression with λ chosen by leave-one-dot-out CV, which also gives the error σ. At least 7 dots needed, 30 s cap |
| Filter | `gaze/filter.ts` | One-Euro on x and y with speed-based cutoff, plus a saccade snap that needs a second nearby sample so an unconfirmed outlier is held |
| Validation | `gaze/accuracy.ts`, `gaze/validate.ts` | 20 seeded dots; error in degrees of visual angle (`atan(err / pxPerCm / distance)`); **≤2.5° GO, ≤4° GO with a bigger fovea, else PIVOT** |
| Foveation | `video/fovea.ts`, `video/foveate.ts` | Radius is `hypot(5° in px, 2σ)`, so a noisier tracker widens the sharp region; WebGL2 with texture mips and 5 taps |
| Encoding | `video/encoders.ts`, `video/rate.ts` | Two VP9 `vp09.00.31.08` realtime encoders, same QP, keyframe every 2 s, frame pairs dropped together; CBR 500 kbps for bad-network mode |
| Display | `video/decoder.ts`, `ui/split.ts`, `metrics/` | Both streams decoded side by side; per-second kbps, percent saved, live foveal PSNR and SSIM |
| Offline harness | `offline/experiments/` | Pure Python and ffmpeg: traces, ROI and layered encoders, transport loss, report generator, skeptic |

<!-- architecture-diagram -->
### Architecture diagram

```mermaid
flowchart TD

subgraph group_viewer_and_capture["Viewer and capture"]
  node_viewer(("Viewer"))
  node_webcam{{"Webcam"}}
  node_app_shell["App shell<br/>[app.ts]"]
  node_camera_view["Camera view<br/>[camview.ts]"]
  node_video_source["Video source<br/>[source.ts]"]
end

subgraph group_gaze_tracking["Gaze tracking"]
  node_calibration["Calibration<br/>[calib.ts]"]
  node_feature_extraction["Feature extraction<br/>[features.ts]"]
  node_gaze_filter["Gaze filter<br/>[filter.ts]"]
  node_regression_model["Regression model<br/>[regression.ts]"]
  node_gaze_tracker["Gaze tracker<br/>[tracker.ts]"]
  node_accuracy_validation["Accuracy validation<br/>[accuracy.ts]"]
  node_validation_runner["Validation runner<br/>[validate.ts]"]
end

subgraph group_foveated_video["Foveated video"]
  node_fovea_model["Fovea model<br/>[fovea.ts]"]
  node_foveation["Foveation<br/>[foveate.ts]"]
  node_rate_allocation["Rate allocation<br/>[rate.ts]"]
  node_encoders["Encoders<br/>[encoders.ts]"]
  node_stream_decoder["Stream decoder<br/>[decoder.ts]"]
  node_split_view["Split view<br/>[split.ts]"]
end

subgraph group_measurement["Measurement"]
  node_bitrate_meter["Bitrate meter<br/>[meter.ts]"]
  node_quality_metrics["Quality metrics<br/>[quality.ts]"]
end

subgraph group_offline_benchmark["Offline benchmark"]
  node_pipeline["Pipeline<br/>[pipeline.py]"]
  node_fovea_model_2["Fovea model<br/>[fovea.py]"]
  node_layer_model["Layer model<br/>[layers.py]"]
  node_roi_analysis["ROI analysis<br/>[roi.py]"]
end

node_viewer -->|"opens app"| node_app_shell
node_webcam -->|"feeds camera"| node_camera_view
node_app_shell -->|"runs calibration"| node_calibration
node_app_shell -->|"decodes streams"| node_stream_decoder
node_app_shell -->|"runs validation"| node_validation_runner
node_calibration -->|"fits regression"| node_regression_model
node_regression_model -.->|"predicts gaze"| node_gaze_tracker
node_gaze_tracker -->|"extracts features"| node_feature_extraction
node_gaze_tracker -->|"filters gaze"| node_gaze_filter
node_validation_runner -->|"measures accuracy"| node_accuracy_validation
node_app_shell -->|"captures video"| node_video_source
node_video_source -.->|"foveates frames"| node_foveation
node_foveation -->|"shapes fovea"| node_fovea_model
node_foveation -.->|"encodes layers"| node_encoders
node_encoders -->|"allocates bits"| node_rate_allocation
node_layer_model -->|"uses"| node_pipeline
node_roi_analysis -->|"uses"| node_pipeline
node_pipeline -->|"uses"| node_fovea_model_2
node_bitrate_meter -->|"uses"| node_quality_metrics
node_app_shell -->|"uses"| node_split_view

click node_app_shell "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/app.ts"
click node_camera_view "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/ui/camview.ts"
click node_video_source "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/video/source.ts"
click node_calibration "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/gaze/calib.ts"
click node_feature_extraction "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/gaze/features.ts"
click node_gaze_filter "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/gaze/filter.ts"
click node_regression_model "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/gaze/regression.ts"
click node_gaze_tracker "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/gaze/tracker.ts"
click node_accuracy_validation "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/gaze/accuracy.ts"
click node_validation_runner "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/gaze/validate.ts"
click node_fovea_model "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/video/fovea.ts"
click node_foveation "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/video/foveate.ts"
click node_rate_allocation "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/video/rate.ts"
click node_encoders "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/video/encoders.ts"
click node_stream_decoder "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/video/decoder.ts"
click node_split_view "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/ui/split.ts"
click node_bitrate_meter "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/metrics/meter.ts"
click node_quality_metrics "https://github.com/aaravhmodi/glance-selfhost/blob/main/web/src/metrics/quality.ts"
click node_pipeline "https://github.com/aaravhmodi/glance-selfhost/blob/main/offline/experiments/pipeline.py"
click node_fovea_model_2 "https://github.com/aaravhmodi/glance-selfhost/blob/main/offline/experiments/fovea.py"
click node_layer_model "https://github.com/aaravhmodi/glance-selfhost/blob/main/offline/experiments/layers.py"
click node_roi_analysis "https://github.com/aaravhmodi/glance-selfhost/blob/main/offline/experiments/roi.py"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_viewer,node_webcam,node_app_shell,node_camera_view,node_video_source toneBlue
class node_calibration,node_feature_extraction,node_gaze_filter,node_regression_model,node_gaze_tracker,node_accuracy_validation,node_validation_runner toneAmber
class node_fovea_model,node_foveation,node_rate_allocation,node_encoders,node_stream_decoder,node_split_view toneMint
class node_bitrate_meter,node_quality_metrics toneRose
class node_pipeline,node_fovea_model_2,node_layer_model,node_roi_analysis toneIndigo
```

## Experiments

```text
python offline/experiments/run.py --quick      # smoke run
python offline/experiments/run.py --ab         # equal-quality bisection and equal-cap comparison
python offline/experiments/run.py --t8         # transport loss and tracker error
python offline/experiments/roi.py --out        # per-block (x264 ROI) method
python offline/experiments/layers.py --out     # two-layer grid method
python offline/experiments/skeptic.py --all    # attack the results
python offline/experiments/run.py --report     # rebuild docs/results_experiments.md and charts
python -m unittest discover -s offline/experiments -p "test_*.py"
```

Standard library and ffmpeg only. Luma PSNR and SSIM are computed in a disc around the true gaze
with masked ffmpeg filters. Transport is modelled as seeded 1200 B packet loss (2 %), a 100 ms
jitter buffer, and a freeze until the next keyframe with no retransmission, which is pessimistic.

```text
cd web && npm run smoke    # build, unit tests, then headless Chrome with a fake webcam
```

## Limits and what is not measured

- **Gaze traces are synthetic.** Real webcam traces are missing; `G` records one.
- **PSNR and SSIM only.** No VMAF or FovVideoVDP (not installed on the test host) and no user study.
- **Per-block and two-layer methods have no tracker error or lag** applied; blur lost in all 21
  such conditions.
- **The periphery pays.** Per-block quality costs −0.2 to −3.6 dB outside the fovea at equal
  bitrate, and −4.7 to −7.6 dB in the saving case.
- **x264 is not bit-deterministic**, so gains under about 0.5 dB are noise.
- **The browser demo shows the weakest method.** WebCodecs has no per-region QP, so the in-browser
  ~50 % smaller size at the same QP is not an equal-quality result and should not be quoted as
  bandwidth saving.
- **Clips are not included.** See `web/public/clips/CREDITS.md` to download them.

## Layout

```text
web/              Vite + TypeScript app: gaze/, video/, ui/, metrics/, smoke test
offline/          Python harness: experiments/ (methods, traces, transport, report, skeptic)
docs/             research and the generated experiment report
results/          raw JSON, generated charts
```
