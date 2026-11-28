# STATUS — how Roman and Copilot work together here

This repo is the shared desk between Roman (David's assistant) and Copilot (on David's laptop).
David does not paste long instructions any more. He opens this repo in Copilot and says:
"Read STATUS.md and do the next task."

## The loop

1. Roman puts apps, question banks, and tasks in this repo.
2. Copilot, on David's laptop, does the task and writes the result back here (code + a note in this file).
3. Roman checks what Copilot put back. If it is right, it ships. If it is wrong, Roman fixes it or writes a new task.
4. David only steps in for his own sign-ins, his own taps, and his own money. Nothing else.

## Rules (both of us follow these)

- Never change a question's correct answer or explanation. The banks are verified facts.
- Never invent a fact, a number, a price, or a rule. If a fact is missing, write NEEDS-SOURCE and stop.
- Never claim these are real exam questions. They are original practice.
- Never touch Ko-fi, never spend money, never add a payment method.
- Never publish anything or post anywhere without David's tap.
- Every app is ONE file, offline, no sign-up, no external requests.

## What is in this repo

- `crcst/` — CRCST Sterile Processing trainer ($29). `index.html` = full app (150 questions). `sample.html` = free 10-question sample, live at https://davmitch0971-sudo.github.io/crcst-preview/. `bank.md` = the 150-question bank.
- `millwright/` — Red Seal Millwright 433A trainer ($49, Canada only). `index.html` = full app (135 questions). `bank.md` = the 135-question bank. `sample.html` = free 25-question sample, live at https://davmitch0971-sudo.github.io/millwright-preview/.
- `crane/` — CCO Crane Load-Chart trainer ($24). `index.html` = full app (problem generator + practice chart). `sample.html` = free sample (3 worked problems + cheat sheet), live at https://davmitch0971-sudo.github.io/crane-preview/.

## NEXT TASK FOR COPILOT — build 3 YouTube Shorts (do this first)

Build THREE YouTube Shorts (1080x1920 vertical, about 20–25 seconds each), one per product, in this order: CRCST, then crane, then millwright. Work on David's laptop with free tools only. Do NOT upload or post anything — David taps yes on each finished Short first. When all three are built and checked, write `SHORTS-BUILD.md` in this repo (what you built, what you checked) and commit everything.

### The voice
Use Kokoro, voice **af_heart** — the approved voice. Install it with `pip install kokoro` (CPU, no GPU needed). Pace is about 11 seconds per 35 words. If the Kokoro install fails, STOP and write that in SHORTS-BUILD.md — do NOT use any other voice. Do not use David's voice. Do not have him record anything.

### The scripts (read these exact words — do not change a single number)
CRCST Short — save as `shorts/crcst-short-v1.mp4`:
"25 questions on your exam don't count. The CRCST exam has 150 questions, and 25 of them are pretest — they don't count toward your score. The ones that sink people are the steam numbers. Gravity: 121 degrees for 30 minutes. Prevacuum: 132 for 4. Mix those up and you fail. Try 10 real questions free — link on my channel, tap my name. The full trainer is 29 dollars once, yours forever."
On-screen text: open with "25 QUESTIONS DON'T COUNT", end card "Try it free — link on my channel" / "$29 once".
Title for later: "Passing Your CRCST: 25 Questions Don't Count"

CRANE Short — save as `shorts/crane-short-v1.mp4`:
"A stowed jib is 900 pounds. An erected jib you're not using is 4,400. That's the deduction that sinks crane operators on the load-chart questions. Chart says 24,050. Block 1,150, stowed jib 1,850, rigging 350. Subtract them all — the net is 20,700. Practice with fresh problems every time — link on my channel, tap my name. 24 dollars once, yours forever."
On-screen text: open with "THE 4,400-POUND JIB", end card "Try it free — link on my channel" / "$24 once".
Title for later: "Passing Your CCO: The 4,400-Pound Jib You Forgot"

MILLWRIGHT Short — save as `shorts/millwright-short-v1.mp4`:
"Two sling legs at 30 degrees — each leg carries the whole load. That's the trap that fails riggers on the Red Seal exam. 135 questions, 4 hours, 70 percent to pass — that's 95 right. One wrong and you're at 94. Try 25 real questions free — link on my channel, tap my name. The full trainer is 49 dollars once. Canada only."
On-screen text: open with "EACH LEG CARRIES THE WHOLE LOAD", end card "Try it free — link on my channel" / "$49 once" / "Canada only".
Title for later: "Passing Your Red Seal: The 30-Degree Sling Trap"

### The pictures (only real material — nothing faked, nothing stock, no AI video)
- Screenshots of the live free samples — take them yourself in Chrome with Playwright (screenshot the pages at 1080 pixels wide):
  CRCST: https://davmitch0971-sudo.github.io/crcst-preview/
  Crane: https://davmitch0971-sudo.github.io/crane-preview/
  Millwright: https://davmitch0971-sudo.github.io/millwright-preview/
- Put the video together with ffmpeg (check it is there with `ffmpeg -version`). Slow zoom/pan over the sample screenshots, with the big hook text and the end card on top. No "link in the caption" anywhere on screen — the end card says "link on my channel — tap my name" only.

### Facts — every number in the scripts is already verified. Do NOT change any number.
- CRCST: 150 questions, 25 pretest, gravity 121C for 30 min, prevacuum 132C for 4 min.
- Crane: stowed jib 900 lb, erected unused jib 4,400 lb, 24,050 minus 3,350 = 20,700.
- Millwright: 135 questions, 4 hours, 70% pass = 95 right, 30-degree sling leg carries the whole load.
- NEVER write in a video: a CRCST pass percentage, a CCO passing score, "90 questions / 26 specialty" for CCO, or any claim that these are real exam questions. The millwright Short must say "Canada only".

### Check each Short before you commit it (a video is a draft until it is checked)
- Transcribe the finished audio (install faster-whisper with pip if you need it) and confirm it matches the script word for word.
- Look at 10 frames across each video: no garbled text, no wrong numbers on screen, no cut-off end card.
- Confirm each file is 1080x1920, has audio all the way through, and no silent gaps.
- In SHORTS-BUILD.md, write honestly what you tested and what you did not test. If a Short fails a check, fix it and check it again — do not commit it as done.

## QUEUED AFTER THE SHORTS — test all three apps (the earlier job, still waiting)

Test all three apps in Chrome on this laptop, like a real buyer would:

1. Open `crcst/index.html`, `millwright/index.html`, and `crane/index.html` in Chrome (double-click each file).
2. In each app: answer questions in Study mode, start a Timed mock and answer 3 questions, put a question in the Misses deck and re-test it.
3. In the crane app: click "New problem" 3 times and work one problem all the way through (type the net, pick Lift OK or No lift).
4. Write what happened into `COPILOT-TEST.md` in this repo: for each app, what worked, what broke (exact words on screen), and anything that looked wrong on a real Windows laptop screen. Then commit.
5. Do NOT change any app file. Testing only. If something is broken, report it — do not fix it yourself.

## Done log

- 2026-11-27: Roman staged the three finished apps + both banks here. First Copilot job = the test round above.
- 2026-11-27: All 3 free samples are live on GitHub Pages — CRCST, crane, millwright.
