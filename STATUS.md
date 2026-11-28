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

## NEXT TASK FOR COPILOT

Test all three apps in Chrome on this laptop, like a real buyer would. Do it now:

1. Open `crcst/index.html`, `millwright/index.html`, and `crane/index.html` in Chrome (double-click each file).
2. In each app: answer questions in Study mode, start a Timed mock and answer 3 questions, put a question in the Misses deck and re-test it.
3. In the crane app: click "New problem" 3 times and work one problem all the way through (type the net, pick Lift OK or No lift).
4. Write what happened into `COPILOT-TEST.md` in this repo: for each app, what worked, what broke (exact words on screen), and anything that looked wrong on a real Windows laptop screen. Then commit.
5. Do NOT change any app file. Testing only. If something is broken, report it — do not fix it yourself.

## Done log

- 2026-11-27: Roman staged the three finished apps + both banks here. First Copilot job = the test round above.
- 2026-11-27: All 3 free samples are live on GitHub Pages — CRCST, crane, millwright.
