# Bug-hunting setup — audit (Dec 3, 2026)

Read-only check of the local repo copy at
`~/workspace/agentic-bug-hunter` (Agentic-Bug-Hunter v6.0.1).
Nothing in the repo was changed. No hunt or scan was run.

## 1. What is already in place

**Accounts — David's, already done**
- HackerOne researcher account — already his (confirmed Dec 3).
- Intigriti researcher account — already his (confirmed Dec 3).
- Bugcrowd — PERMANENTLY OUT, never again (Dec 3, David's call).
  He hunted there before, was awarded $5,000, the money showed in
  his account, then vanished when he came back days later with his
  ID to verify. He has screenshots and the emails to prove it, and
  Bugcrowd blocked his whole account when he asked about it. Do not
  suggest Bugcrowd, do not pick a Bugcrowd program, do not sign up
  again. HackerOne + Intigriti are the only platforms.

**The hunting tool — installed**
- Agentic-Bug-Hunter v6.0.1, installed on the laptop at
  `C:\Users\mitch\agentic-bug-hunter` and on this machine in a
  venv (`~/.venvs/bughunter`). `bughunter --help` works.
- Brain: Groq free tier, model `openai/gpt-oss-120b`. The key is
  kept in the secure connector and passed in at run time only.
  Do NOT use `llama-3.3-70b-versatile` — it was shut down on
  2026-08-16 and no longer works.

**Report templates — they exist**
- `skills/report-writing/SKILL.md` holds all four platform
  templates: HackerOne (line 72), Bugcrowd (line 148),
  Intigriti (line 185), Immunefi (line 247). It also has CVSS
  scoring, a title formula, and a pre-submit checklist.
- Extra help: `skills/bugcrowd-reporting/SKILL.md` (how to pick
  the right Bugcrowd category) and
  `skills/omni-killchain/references/report-writing.md`.

**Hunt memory — it exists**
- `bughunter/memory/` — pattern_db.py, hunt_journal.py,
  evidence.py, audit_log.py, redaction.py, research_case.py,
  schemas.py, rotation.py. Memory is stored as JSONL files in
  `~/.claude/hunt-memory/`, capped at 10 MB with 3 backups
  (rotation.py). Findings from one target carry to the next.

**Skills and commands — counted by hand**
- 25 skill folders in `skills/` (bug-bounty, web2-recon,
  web2-vuln-classes, report-writing, bugcrowd-reporting,
  triage-validation, jsmax, graphql-audit, credential-attack,
  and 16 more).
- 42 command files in `commands/` (recon, hunt, validate,
  report, autopilot, scope, scope-aggregate, triage, and more).
- 9 specialist agents in `bughunter/agents/` (recon-agent,
  recon-ranker, validator, report-writer, chain-builder,
  credential-hunter, token-auditor, web3-auditor, autopilot).

**Settings file — `config.example.json`**
- Fields: chaos_api_key, h1_api_token, output_dir (./findings),
  recon_dir (./recon), reports_dir (./reports),
  nuclei_severity (critical, high, medium), katana_depth (3),
  ffuf_threads (40), interactsh_server (oast.pro), plus a
  per-provider model list.
- Warning: its default model is Ollama `qwen2.5:14b`, which needs
  16 GB of RAM and will NOT run on David's 7.69 GB laptop. The
  real brain is Groq `openai/gpt-oss-120b` — use that.

**Practice targets**
- Juice Shop v20.5.0 at http://127.0.0.1:3000 — the real practice
  target. `/api/Products` answers 200. Localhost only.
- Demo target in the repo (`demo/app.py`, started with
  `bughunter/serve.py`, http://127.0.0.1:8080). Pure Python,
  no install needed. BUT see the surprise below — its bugs are
  fixed in the code now, so it finds little. Juice Shop is the
  practice target that matters.

**Recon tools the engine shells out to**
- `bughunter/tools/recon_engine.sh` (836 lines) runs: subfinder,
  httpx (ProjectDiscovery), nmap, gau, katana, ffuf, nuclei, and
  curl to fetch JavaScript files. It also runs a secrets sweep
  and a parameter-discovery step.
- Wordlists shipped in `bughunter/wordlists/`: common.txt
  (4,750 lines), raft-medium-dirs.txt (29,999),
  api-endpoints.txt (298), params.txt (6,453),
  sensitive-files.txt (109).

**Installer — `install_tools.sh`**
- Installs with Homebrew (Mac only): nmap, subfinder, httpx,
  nuclei, ffuf, amass. Installs with Go: gau v2.2.4,
  dalfox v2.13.0, subjack. Also installs sisakulint. Optional
  extras with flags: CI/CD scanner, credential-attack tools
  (hashcat, theharvester, kerbrute).
- On David's Windows laptop, Copilot installed the tools as
  prebuilt binaries instead — the script has no Windows path.

## 2. What was missing — now built

Five plain files in `~/workspace/tmp/bughunter-pack/`:

1. `submissions-tracker.csv` — one row per report: report ID,
   date, platform, program, bug class, severity, state
   (new / triaged / valid / duplicate / bounty / paid), triage
   reply, bounty awarded, bounty paid, notes. One practice row
   filled in (Juice Shop practice, $0) so David sees how it works.
2. `payout-ledger.csv` — date, platform, report ID, amount,
   status (pending / paid), running total. One practice row ($0).
3. `program-picker.md` — 3 real public paid programs, each
   checked live on Dec 3, 2026: Intigriti's own program
   (€50 floor, has a practice test area), BMW Group Public
   Program on Intigriti (€150 floor, 7 websites), Hostinger on
   HackerOne ($100 floor, 11 assets, actively paying). Plus the
   rule: avoid finance and healthcare first. And a hard rule:
   Bugcrowd is NEVER on the list (see section 1).
4. `beginner-ladder.md` — learn-then-hunt path with checkboxes:
   PortSwigger Academy free labs, then Juice Shop practice,
   then one real report, then keep going. Safety rules included.
5. `hunt-checklist.md` — one-page pre-hunt checklist: Groq key
   set, model openai/gpt-oss-120b, target in scope, scope read,
   nuclei templates updated, recon found real endpoints, findings
   validated, report written from the template, submitted, logged.

## 3. What still needs David's own hands

- **Burp Suite Community Edition (free)** — not installed yet.
  It is the free proxy tool for testing by hand. His laptop,
  Copilot can install it. Professional ($499/year) is NOT needed.
- **ID check before any Intigriti payout** — Intigriti needs an
  ID photo check (Onfido) before it pays anything. Do it when the
  first report is accepted, not before.
- **Bugcrowd is permanently out** — see section 1. Never suggest
  it, never pick a Bugcrowd program, never sign up again.
- **Nuclei templates on the laptop** — the first real scan needs
  `nuclei -update-templates` run once (the template files were
  never downloaded; only the index file is there).
- **No usernames, passwords, or API tokens are asked for here.**
  His HackerOne and Intigriti accounts are his own sign-ins.

## 4. The recon weakness — why it missed Juice Shop

**What the log shows** (`~/workspace/tmp/bughunter-hunt.log`,
Dec 2 run, stopped partway — the nuclei phase is the last line):

- Phase 2: httpx found 1 live host, http://127.0.0.1:3000,
  size 9,984, title "OWASP Juice Shop".
- Phase 4: katana found **0 URLs**. JS files: **0**. API
  endpoints: **0**. Total unique URLs: 1 (just the home page).
- Phase 5 (JavaScript analysis): skipped — no JS files to read.
- Phase 6 (ffuf): every made-up path returned 200 with the
  exact same size, 9,984. All false hits.
- Phase 7 (parameter discovery): skipped — no URLs with
  parameters were ever found.

**Why it happened, in plain words**

Juice Shop is a single-page app. The server sends back one small
shell page (9,984 bytes) and JavaScript builds the whole shop
inside the browser. The real pages and the real API calls
(`/api/Products` and friends) only exist after that JavaScript
runs.

The recon engine runs katana WITHOUT a real browser
(`bughunter/tools/recon_engine.sh`, lines 479–484: no
`-headless` flag). A plain crawler only reads the raw shell page,
which has no links to follow — so it found nothing. Every step
after that depends on katana's list, so they all came back empty
too: no JS files means no JavaScript analysis, no API endpoints,
no parameters to test.

Ffuf has a second, separate problem. Juice Shop answers EVERY
path with the same shell page and a 200 code — even made-up
paths like `/xyzzy`. The engine runs ffuf without auto-calibration
(no `-ac` flag, lines 579–587), so it never learns that "every
answer looks the same" and reports all 4,750 guesses as hits.

**The fix (3 parts)**

1. Run katana with a real browser: add `-headless` so it renders
   the page like a person would and sees the real links and
   JavaScript files. This needs Chrome or Chromium on the laptop.
2. Seed the known API paths instead of hoping the crawl finds
   them. The repo already ships the list:
   `bughunter/wordlists/api-endpoints.txt` (298 paths) — but the
   engine never feeds it to ffuf. Feed it in, and add Juice
   Shop's known `/api/` paths as starting points.
3. Add `-ac` to the ffuf command so it learns the shell page's
   size (9,984) and filters out every answer that is just that
   same page again.

**Workaround until the fix lands:** run katana, ffuf, and httpx
directly in PowerShell into the recon folder (skip
recon_engine.sh), then rerun `bughunter recon` so the AI reads
the real files. That step was already handed to Copilot on Dec 2.

## 5. Surprises found during the audit

1. **The installer never installs katana.** `install_tools.sh`
   installs nmap, subfinder, httpx, nuclei, ffuf, amass, gau,
   dalfox, and subjack — but katana and dnsx are nowhere in it,
   even though the recon engine depends on katana. On the laptop
   Copilot installed katana by hand, so it works there — but a
   fresh install from the script alone would break recon.
2. **The demo target's bugs are fixed.** Its README still lists
   6 planted bugs, but `demo/app.py` shows them hardened: the
   search box escapes input (line 185), `/.env` returns 403
   (line 163), redirects are allow-listed (line 208), and the
   fetch endpoint blocks private IPs (line 225). Expect it to
   find little. Juice Shop is the real practice target.
3. **The research said 33 commands; the repo has 42.**
   `commands/` holds 42 command files, not 33. The README count
   is out of date.
4. **Nuclei templates were never downloaded.** The cache folder
   has only the index file — the first real scan needs
   `nuclei -update-templates`.
5. **A ready-made API wordlist is ignored.** `bughunter/wordlists/
   api-endpoints.txt` (298 paths) exists, but the recon engine
   only feeds ffuf the generic `common.txt` list. The fix in
   section 4, part 2, is just wiring up a file that is already
   there.
6. **Programs pause without warning.** While checking the picker,
   Coveo's Intigriti program (rewards $100–$5,500) turned out to
   be PAUSED since Nov 30, 2026 — not accepting reports. Always
   check the program page on the day you start.
7. **The Dec 2 log is incomplete.** It ends in the middle of the
   nuclei phase because the run was stopped when David moved the
   work to his laptop. Nothing after that line was ever recorded.
