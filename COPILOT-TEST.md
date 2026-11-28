# Copilot app test round

Tested the local `index.html` files in Chrome using `file://` URLs. The pages loaded without console errors or external requests; the only request for each app was its local HTML file.

## CRCST

- **Study:** Opened Instrument ID, answered question 1 correctly, saw “Correct!” and its explanation, and used Next to reach question 2.
- **Timed mock:** Started the 3-hour mock, answered the first three questions, and confirmed that quitting saves progress and remaining time.
- **Misses deck:** Answered the heavy-tissue scissors question incorrectly. The app showed “Not quite — the right answer is B.” and the explanation, and the home screen showed one missed question. Retested it correctly in the deck; it ended with “Deck clear — you got them all right!”
- **Screen:** At 390 px wide, buttons and text fit without horizontal overflow. At 1365 × 768, the centered layout was readable with broad side margins.
- **Issues:** None observed in these flows.

## Millwright

- **Study:** Opened Block A, answered the first question correctly, saw “Correct!” and its explanation, and used Next to reach question 2.
- **Timed mock:** Started the 4-hour mock, answered the first three questions, and confirmed that quitting saves progress and remaining time.
- **Misses deck:** Answered the Ontario trade-code question incorrectly. The app showed “Not quite — the right answer is B.” and the explanation, and the home screen showed one missed question. Retested it correctly; it ended with “Deck clear — you got them all right!”
- **Screen:** At 390 px wide, the title wraps and content continues below the fold as expected; no horizontal overflow. The desktop layout also fit without horizontal overflow.
- **Issues:** None observed in these flows.

## Crane

- **Study:** Reviewed “Worked examples” and “The 6 steps — gross to net.” These are lessons rather than question-and-answer Study questions; practice problems are under the separate Practice control.
- **Practice generator:** Clicked “Next problem” three times and received different setups. Some generated problems have blank chart cells; the app disables the net field and says “There is no gross capacity to work from. Answer the lift question only.”
- **Worked problem:** Entered a net and selected Lift OK for a generated problem. The app correctly marked the answer wrong and showed the expected net and “NO LIFT” verdict. Retested that problem in Misses deck with the correct net and No lift; it showed “Correct!” and the working, then “Deck clear — you got them all right!”
- **Timed drill:** Started the 60-minute drill and answered the first three problems, including a no-lift chart case, then confirmed that quitting saves progress and remaining time.
- **Screen:** At 390 px wide there was no horizontal overflow; at 1365 × 768 the content remained centered in a narrow column with wide side margins.
- **Issues:** No broken controls or console errors observed in these flows. The Study section has lessons rather than interactive questions, unlike the two quiz apps.
