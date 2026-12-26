# Clip credits

Single-shot video-call clips from Mixkit (https://mixkit.co), used under the Mixkit Stock Video
Free License (https://mixkit.co/license/#videoFree). Changes: audio removed, scaled 1080p → 720p,
re-encoded H.264 (CRF 18). Verify the license terms before any use beyond the hackathon demo.

| File | Mixkit page |
|------|-------------|
| call-desk.mp4 | https://mixkit.co/free-stock-video/therapist-in-his-office-talking-to-the-camera-4834/ |
| call-plants.mp4 | https://mixkit.co/free-stock-video/guy-facing-in-the-middle-of-a-video-call-on-10457/ |
| call-teacher.mp4 | https://mixkit.co/free-stock-video/teacher-in-online-class-10443/ |

## Get the clips

The videos are not included, because Mixkit's license does not clearly allow redistributing the raw files.
Download each one from its page above, save it here under the file name shown, and (optional) convert it to 720p
without audio: `ffmpeg -i in.mp4 -an -vf scale=1280:720 -c:v libx264 -crf 18 out.mp4`.
Without them the app still works with the webcam; the smoke test and offline experiments need them.
