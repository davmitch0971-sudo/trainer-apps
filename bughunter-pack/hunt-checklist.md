# Hunt checklist — run through this before every hunt

Tick each box. If any box is not ticked, stop and fix it first.

## Before you start

- [ ] Groq key is set for this run (from the secure connector,
  at run time only — never saved in a file).
- [ ] Brain model is openai/gpt-oss-120b.
  (Do NOT use llama-3.3-70b-versatile — it was shut down on
  2026-08-16 and no longer works.)
- [ ] Target is localhost (Juice Shop at 127.0.0.1:3000) OR a real
  program whose scope page you have read in full. Never a live
  site with no written scope.
- [ ] Scope read and written down: what is in scope, what is out
  of scope. If it is unclear, do not test it.
- [ ] Nuclei templates are up to date (run `nuclei -update-templates`
  once before the first real scan).

## Recon ran and found real endpoints

- [ ] Recon ran and the output shows real URLs — not 0 URLs.
  (If katana shows 0 URLs on a single-page app, see the fix in
  AUDIT.md: run katana with a real browser, and seed the known
  API paths.)
- [ ] The endpoint list has real API paths in it (for example
  /api/Products on Juice Shop).
- [ ] Directory fuzzing results were filtered so the "every page
  returns the same page" false hits are gone (ffuf -ac).

## Findings are real

- [ ] Each finding was validated — it reproduces with exact steps.
- [ ] Screenshots or proof saved. No proof, no report.
- [ ] Secrets and other people's private data are removed from
  the proof (redact cookies and personal details).

## Report and log

- [ ] Report written from the template
  (skills/report-writing/SKILL.md — HackerOne, Bugcrowd,
  Intigriti, or Immunefi, whichever platform the program is on).
- [ ] Report submitted on the platform.
- [ ] Report logged in submissions-tracker.csv the same day.
- [ ] If a bounty is awarded, log it in payout-ledger.csv.
