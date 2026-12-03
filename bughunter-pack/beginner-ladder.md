# Beginner ladder — learn, then hunt

Do the steps in order. Do not skip ahead to a real program.
Tick each box when it is done.

## Step 1 — Learn the bugs (free)

- [ ] Open PortSwigger Web Security Academy:
  https://portswigger.net/web-security
  It is free. It teaches the top 10 website bugs with hands-on labs.
- [ ] Finish the Cross-Site Scripting (XSS) learning path.
- [ ] Finish the SQL Injection (SQLi) learning path.
- [ ] Finish the Access Control (IDOR) learning path.

**Done looks like:** you can explain, in your own words, what XSS,
SQL injection, and IDOR are, and you solved at least one lab of each.

## Step 2 — Practice on a fake shop on your own laptop

- [ ] Juice Shop is already on the laptop at http://127.0.0.1:3000
  (a deliberately broken fake shop — it is yours to break).
  Project page: https://github.com/juice-shop/juice-shop
- [ ] Run the hunt loop on it: recon, then hunt, then validate,
  then report. Localhost only — never point the tool at a real site.
- [ ] Find 3 Juice Shop challenges and write down, for each one,
  what the bug was and the exact steps that proved it.

**Done looks like:** 3 bugs found in Juice Shop, each with proof
steps written down, and one practice report written from the
report template in the tool.

## Step 3 — First real report

- [ ] Pick ONE program from program-picker.md.
- [ ] Read its whole scope page. Write down what is in scope and
  what is out of scope. If anything is unclear, do not test it.
- [ ] Hunt ONE bug class only (IDOR or stored XSS are the usual
  beginner picks).
- [ ] Write the report from the tool's report template
  (skills/report-writing/SKILL.md has the HackerOne, Bugcrowd,
  Intigriti and Immunefi templates).
- [ ] Submit it, then log it in submissions-tracker.csv the same day.

**Done looks like:** one report sent to a real program, logged in
the tracker, with the triage reply waited for (1–7 days is normal).

## Step 4 — Keep going

- [ ] Expect duplicates. Most hunters send 5–20 reports before the
  first paid one. A duplicate pays $0 and is normal, not a failure.
- [ ] After each report, write down what worked in the hunt memory
  so the next hunt is smarter.
- [ ] Only after a first paid report, think about a second program
  or a new bug class.

**Done looks like:** the tracker shows reports moving from "new"
to "triaged" to "valid", and the payout ledger has its first
real dollar in it. Realistic time: months, not days.

---

## Safety rules — never break these

1. Only test what the scope document allows. Read it all first.
2. Never test a live site without written scope (a program page
   that says you are allowed). Testing without permission can get
   you banned, and in the worst case it is breaking the law.
3. First to find wins. If someone else reported the same bug first,
   yours is a duplicate and pays $0.
4. A report needs proof, not a guess. Show the exact steps that
   make the bug happen, with screenshots. "I think this might be
   vulnerable" pays nothing.
5. Never test finance or healthcare programs first.
6. Never use the password-spraying skill outside an authorized scope.
7. Practice targets (Juice Shop, the demo target) run on your own
   laptop only. Never put them on the public internet.
