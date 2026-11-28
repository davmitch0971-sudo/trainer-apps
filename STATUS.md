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

## NEXT TASK FOR COPILOT — fix the Shorts middles (v3) — do this first

Roman checked v2 (commit c47736f) frame by frame. Three of the four v1 problems are FIXED and stay fixed — do not touch them:
- The end-card prices are there and readable: "$29 once" / "$24 once" / "$49 once".
- The hook and end-card bands are solid dark, nothing shows through.
- The CRCST hook reads "25 QUESTIONS DON'T COUNT" with the apostrophe.
- The audio is perfect (same v1 audio, transcripts match the scripts word for word).

One problem is left, in the CRCST and millwright Shorts only. The CRANE Short is done — do not change it.

**The middles still have a blank strip.** In the CRCST and millwright v2 videos, the bottom third of the frame is empty light grey in every middle frame, and the zoomed page text is cut off at the left and right edges. The reason: the blank is IN the source screenshot itself — the sample page is short, and below the last button ("Get the full app") there is nothing but empty page background. Zooming in cannot fix that; it only makes the text bigger and cuts the sides off.

Fix it this way, for CRCST and millwright only:
1. Take NEW screenshots that show real content filling the frame — open the live free sample and screenshot the QUESTION screens (a question being shown, with its options and the explanation), not the landing page. Take 2 or 3 different question screenshots per Short.
2. Rebuild the middle of each video from those question screenshots: slow pan through them so the frame is full of readable content from top to bottom at every moment. No empty grey areas, no text cut off at the edges.
3. Keep the v2 hook (solid band, same words) and the v2 end card (same words, same prices) exactly as they are. Keep the same v1 audio — do not re-record the voice.
4. Save as `shorts/crcst-short-v3.mp4` and `shorts/millwright-short-v3.mp4`. Do NOT touch the crane Short.

Check before you commit: look at full-size frames — one from the hook, two from the middle, one from the last second of each video. On every middle frame the content must fill the frame top to bottom with no blank strip and no text running off the edges. Write in SHORTS-BUILD.md what you changed and what the frames showed. Then commit + push.

Do NOT upload or post anything — David taps yes on each finished Short first.

### The scripts (read these exact words — do not change a single number)
CRCST Short:
"25 questions on your exam don't count. The CRCST exam has 150 questions, and 25 of them are pretest — they don't count toward your score. The ones that sink people are the steam numbers. Gravity: 121 degrees for 30 minutes. Prevacuum: 132 for 4. Mix those up and you fail. Try 10 real questions free — link on my channel, tap my name. The full trainer is 29 dollars once, yours forever."
On-screen text: open with "25 QUESTIONS DON'T COUNT", end card "Try it free — link on my channel" / "$29 once".
Title for later: "Passing Your CRCST: 25 Questions Don't Count"

CRANE Short (done — do not rebuild):
"A stowed jib is 900 pounds. An erected jib you're not using is 4,400. That's the deduction that sinks crane operators on the load-chart questions. Chart says 24,050. Block 1,150, stowed jib 1,850, rigging 350. Subtract them all — the net is 20,700. Practice with fresh problems every time — link on my channel, tap my name. 24 dollars once, yours forever."
On-screen text: open with "THE 4,400-POUND JIB", end card "Try it free — link on my channel" / "$24 once".
Title for later: "Passing Your CCO: The 4,400-Pound Jib You Forgot"

MILLWRIGHT Short:
"Two sling legs at 30 degrees — each leg carries the whole load. That's the trap that fails riggers on the Red Seal exam. 135 questions, 4 hours, 70 percent to pass — that's 95 right. One wrong and you're at 94. Try 25 real questions free — link on my channel, tap my name. The full trainer is 49 dollars once. Canada only."
On-screen text: open with "EACH LEG CARRIES THE WHOLE LOAD", end card "Try it free — link on my channel" / "$49 once" / "Canada only".
Title for later: "Passing Your Red Seal: The 30-Degree Sling Trap"

### Facts — every number in the scripts is already verified. Do NOT change any number.
- CRCST: 150 questions, 25 pretest, gravity 121C for 30 min, prevacuum 132C for 4 min.
- Crane: stowed jib 900 lb, erected unused jib 4,400 lb, 24,050 minus 3,350 = 20,700.
- Millwright: 135 questions, 4 hours, 70% pass = 95 right, 30-degree sling leg carries the whole load.
- NEVER write in a video: a CRCST pass percentage, a CCO passing score, "90 questions / 26 specialty" for CCO, or any claim that these are real exam questions. The millwright Short must say "Canada only".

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
- 2026-11-27: Copilot built Shorts v1 (commit 6ee4fd8). Roman checked them: audio perfect, but the end-card price is missing in all three, the hook/end bands are see-through, CRCST + millwright middles are mostly blank, CRCST hook says DONT. Fix is the next task above.
- 2026-11-27: Copilot built Shorts v2 (commit c47736f). Roman checked them: price fixed, bands solid, apostrophe fixed, audio still perfect. One thing left: CRCST + millwright middles still have a blank strip at the bottom (the blank is in the source screenshot) and the zoom cuts text off at the edges. Crane v2 is done. Fix is the next task above.
