# SHORTS-BUILD.md

Built all three YouTube Shorts in this order: CRCST, crane, and millwright.

## Final files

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
