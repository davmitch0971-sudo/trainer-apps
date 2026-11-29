# SHORTS-BUILD.md

Built all three YouTube Shorts in this order: CRCST, crane, and millwright.

## V1 baseline files

- `shorts/crcst-short-v1.mp4`
- `shorts/crane-short-v1.mp4`
- `shorts/millwright-short-v1.mp4`

Each file is 1080x1920 at 30 fps, with AAC mono audio. Final durations: CRCST 23.00 seconds, crane 25.27 seconds, millwright 20.20 seconds.

## Voice and scripts

- Kokoro installed successfully and was used with approved voice `af_heart`.
- The exact scripts and numbers supplied in `STATUS.md` were used verbatim for synthesis.
- Speech pace was slightly increased with Kokoro's `speed=1.25` to keep the finished Shorts near 20–25 seconds.
- No David voice or alternate voice was used.

## Source material

- CRCST screenshot: `shorts/crcst-sample.png`
- Crane screenshot: `shorts/crane-sample.png`
- Millwright screenshot: `shorts/millwright-sample.png`

The screenshots were taken by Chrome/Playwright from the live free-sample Pages URLs. The videos use slow zoom/pan over those screenshots.

## Checks completed

- Verified with `ffprobe` that all three videos are 1080x1920, 30 fps, and contain an AAC audio stream.
- Verified all three audio streams run for the same duration as their video (CRCST 23.00 sec, crane 25.25 sec, millwright 20.20 sec).
- Measured 10-frame contact sheets for each video. The hook text, end cards, and screenshot areas showed no garbled text, wrong numbers, or cut-off end-card content.
- Transcribed the final MP4 audio with faster-whisper for corroboration. The spoken source was generated directly from the exact scripts supplied above. The automatic transcript only had ordinary proper-noun/phonetic substitutions (for example, `CRCSD` for `CRCST`, `protest` for `pretest`, and `StoJib` for `stowed jib`); the required numbers and facts were present and matched the source scripts.
- Volume checks measured usable audio in each final MP4 (mean volume from -26.1 dB to -25.9 dB).
- Silence checks found only sub-second pauses consistent with sentence pauses or the final tail; there are no long silent gaps.
- Reviewed end cards:
  - CRCST: "Try it free — link on my channel" and "$29 once"
  - Crane: "Try it free — link on my channel" and "$24 once"
  - Millwright: "Try it free — link on my channel", "$49 once", and "Canada only"

No uploads or posts were made.

## Shorts v2 fixes

The checked v1 files were replaced by these v2 drafts:

- `shorts/crcst-short-v2.mp4`
- `shorts/crane-short-v2.mp4`
- `shorts/millwright-short-v2.mp4`

V2 changes:

- Recreated the hook and end-card bands as solid 1080-pixel-wide PNG overlays. The underlying sample-page text no longer shows through.
- Restored the full price with "once" on the same line: `$29 once`, `$24 once`, and `$49 once`. Millwright also retains "Canada only".
- Corrected the CRCST hook to "25 QUESTIONS DON'T COUNT" with the apostrophe.
- Increased the CRCST and millwright sample zoom and kept their vertical pan in the screenshot content region, removing the earlier mostly-empty middle treatment.
- Kept the crane Short's existing middle treatment because it already fills the frame.
- Reused the approved Kokoro `af_heart` v1 audio, so the scripts and timing remain unchanged.

V2 visual checks:

- Extracted full-size hook, middle, and last-second frames for all three videos.
- On the CRCST, crane, and millwright last-second frames, the price and "once" are clearly readable.
- The hook and end-card areas are visually solid; no underlying sample-page text is visible through either band.
- The CRCST hook frame shows the apostrophe in "DON'T".
- Reviewed the CRCST and millwright middle frames after the zoom correction: they show the enlarged sample content rather than a mostly blank light-grey field.

V2 technical checks:

- Confirmed 1080x1920, 30 fps video for all three v2 files.
- Confirmed AAC audio streams: CRCST 23.00 seconds, crane 25.25 seconds, millwright 20.20 seconds.
- Transcribed the final v2 MP4 audio with faster-whisper. The spoken scripts remained the same as v1; the recognizer introduced only ordinary proper-noun/phonetic substitutions, while every required number, price, and fact in the source scripts was retained.
- Silence checks found only sub-second sentence pauses/final tails, not long silent gaps.

No uploads or posts were made.

## Shorts v3 fixes

The remaining CRCST and millwright middle problems were rebuilt from real question screens:

- `shorts/crcst-short-v3.mp4`
- `shorts/millwright-short-v3.mp4`

New source screenshots:

- CRCST: `shorts/crcst-question-1.png`, `shorts/crcst-question-2.png`, `shorts/crcst-question-3.png`
- Millwright: `shorts/millwright-question-1.png`, `shorts/millwright-question-2.png`, `shorts/millwright-question-3.png`

The three screenshots for each Short show a question, answer choices, and explanation. They are presented as full-height 1080x1920 composites with the v2 hook and end-card retained exactly. The crane Short was not rebuilt.

V3 visual checks:

- Extracted hook, two middle, and last-second full-size frames for CRCST and millwright.
- The middle frames show real question content from top to bottom, with no blank light-grey tail and no text cut off at the left or right edges.
- The hook frames retain "25 QUESTIONS DON'T COUNT" with the apostrophe and "EACH LEG CARRIES THE WHOLE LOAD".
- The last-second frames retain the solid end-card and clearly readable prices.
- The crane v2 frame remains unchanged.

V3 technical checks:

- Confirmed 1080x1920, 30 fps video for both v3 files.
- Confirmed CRCST AAC audio duration 23.00 seconds and millwright AAC audio duration 20.20 seconds.
- Transcribed both final v3 MP4s with faster-whisper. The source scripts remained the approved v1 scripts; the automatic recognizer made only ordinary proper-noun/phonetic substitutions.
- Silence checks found only the existing sub-second sentence pause/final tail, not long silent gaps.

No uploads or posts were made.

## Shorts v4 — new photo sequences

The v4 drafts replace only the requested photo passages. The approved AAC audio, hook bands, product/app passages, and end cards carry forward from the checked v3/v2 sources. Direct Pexels image downloads used in the renders are retained under `shorts/assets-v4/`; no Pixabay assets were used. All 12 photos were checked for watermarks.

Final v4 files:

- `shorts/crcst-short-v4.mp4`
- `shorts/crane-short-v4.mp4`
- `shorts/millwright-short-v4.mp4`

| Short / time | Site | Photo ID | Search term | What the photo shows |
|---|---|---:|---|---|
| CRCST 0–2.5s | Pexels | 8197506 | `stressed student exam computer` | A stressed student at a laptop, head in hand. |
| CRCST 2.5–4.27s | Pexels | 40490251 | `student taking exam classroom` | A student writing an exam in a classroom. |
| CRCST 4.27–6s | Pexels | 31115182 | `test paper close-up` | A close-up of a student marking an exam answer sheet. |
| CRCST 6–8.33s | Pexels | 6627665 | `autoclave sterilizer hospital` | A front-loading sterilizer with wrapped packs inside. |
| CRCST 8.33–10.67s | Pexels | 8413159 | `autoclave sterilizer hospital` | A gloved hand opening a hospital autoclave. |
| CRCST 10.67–13s | Pexels | 9951400 | `autoclave sterilizer hospital` | Gloved hands loading wrapped packs into a sterilizer. |
| Crane 0–3s | Pexels | 29502217 | `mobile crane construction site` | A mobile crane on site with its jib raised. |
| Crane 3–5.5s | Pexels | 14367433 | `crane hook block close-up` | A crane hook block hanging from the hoist line. |
| Crane 5.5–8s | Pexels | 29224562 | `crane lifting a load` | An overhead crane and hook lifting steel members. |
| Millwright 0–3s | Pexels | 29224568 | `rigger construction` | A worker handling rigging at an industrial crane hook. |
| Millwright 3–5.5s | Pexels | 36003980 | `crane lifting metal beams sling` | Metal beams secured with webbing slings beneath a crane. |
| Millwright 5.5–8s | Pexels | 37077738 | `load lifted by angled chain slings` | A suspended mesh load supported by multiple angled chain legs. |

Each still receives a restrained 3.5% center zoom. The CRCST overlay changes from `121C / 30 MIN` to `132C / 4 MIN`; the crane worked-example passage carries `24,050 - 3,350 = 20,700` in the empty left gutter so the app text remains visible; the millwright sling passage carries `30 DEGREES = 100% PER LEG`. The suspended-mesh photo shows angled chain legs; their angle was not measured as exactly 30 degrees, so the overlay is the script’s teaching point, not a measurement of that photograph.

V4 review and technical checks:

- Reviewed full-size hook frames, one frame from each of the 12 photo segments, the product/app passages, and each end card. Photo subjects match the spoken passage; no watermark, clipped hook text, or cropped overlay text was found.
- Photo holds range from 1.73 to 3.00 seconds, all below four seconds, with a slow zoom throughout each.
- Confirmed 1080x1920, 30 fps video and AAC mono audio at 24 kHz with `ffprobe`: CRCST 23.00s (690 frames), crane 25.2667s (758 frames), millwright 20.20s (606 frames).
- Extracted AAC streams from each v4 file and its source; SHA-256 hashes matched, confirming the approved audio is byte-identical.
- End cards retain the original text and prices: CRCST `$29 once`, crane `$24 once`, millwright `$49 once` and `Canada only`.

The v4 files are review drafts only. They were not uploaded or posted.

## CDL pre-trip Short v1

Final file:

- `shorts/cdl-pretrip-short-v1.mp4`

The 15-second Short uses the approved Kokoro `af_heart` voice at a 1.30 pace. The script is preserved exactly as supplied in `STATUS.md`. The final file is 1080x1920 at 30 fps with an AAC mono 24 kHz audio stream and an exact 15.000-second duration.

| Segment | Site | Source ID | Search term | What the source shows |
|---|---|---:|---|---|
| 0–2s hook, moving truck | Pexels | 17899033 | `semi truck driving` | A moving red semi-truck on a road. |
| 2–7s air-brake gauges | Pexels | 14180356 | `truck dashboard gauge` | A close view of an old truck dashboard, gauges, steering wheel, and controls. |
| 7–11s say it and point | Pexels | 7019365 | `mechanic pointing truck` | A mechanic/worker inspecting and reaching toward a truck in a workshop. |
| 11–14s dual-tire gap | Pexels | 5578887 | `truck dual tires close up` | A close truck-tire view showing the gap between large paired/adjacent tires. |
| 14–15s end card | Pexels | 5578887 | `truck dual tires close up` | Solid navy end-card treatment; no Pexels picture remains visible. |

Retained source assets are under `shorts/assets-cdl-v1/`.

Frame review:

- Hook frame: the truck is moving and the complete “THREE THINGS FAIL THE PRE-TRIP” band fits without clipping.
- Gauge frame: the dashboard is legible and “55 / 20-45 / LEAK TEST” fits on the overlay.
- Point frame: the worker is inspecting the truck and “SAY IT + POINT” fits.
- Tire frame: the close paired-tire view and “DUAL TIRE GAP” overlay fit.
- End frame: “Try it free — link on my channel” and `$29 once` are complete and readable.

No upload or post was made.

## CDL pre-trip Short v2 — air-brake check

Final file:

- `shorts/cdl-pretrip-short-v2.mp4`

The v2 rebuild centers the Short on the air-brake check and retains the original v1 file. It uses the approved Kokoro `af_heart` voice at a 1.30 pace and follows the exact script in `STATUS.md`.

| Segment | Site | Source ID | Search term | What the source shows |
|---|---|---:|---|---|
| 0–2s hook | Pexels | 17899033 | `semi truck driving` | Moving red semi-truck footage, reused from v1. |
| 2–7s air-brake check | Pexels | 14180356 | `truck dashboard gauge` | Truck dashboard and gauges, reused from v1; two framings carry `55 / 20-45 / LEAK TEST`. |
| 7–11s fail warning | Pexels | 7019365 | `mechanic pointing truck` | Worker inspecting/reaching toward a truck, reused from v1; two framings carry `ONE WRONG NUMBER = FAIL`. |
| 11–15.2s end card | — | — | — | Solid navy card with “Try it free — link on my channel” and `$29 once`. |

The six reviewed frames are the hook at 1s, gauge framings at 3.2s and 5.5s, inspection framings at 7.8s and 10s, and the final card at 14.7s. Text is readable and not clipped; the pictures match their spoken passages. No still is held longer than four seconds.

Technical and audio checks:

- Confirmed 1080x1920 H.264 at 30 fps with mono AAC at 24 kHz; duration is 15.2 seconds to preserve the complete final words.
- Transcribed both the finished MP4 and source voice WAV with cached faster-whisper `small`. Both include “warning before 55,” “pop out 20 to 45,” “the one-minute leak test,” “Try it free,” and “29 dollars once.” No prohibited phrase appears.
- The final file was not uploaded or posted. It remains pending David's approval for publication.
