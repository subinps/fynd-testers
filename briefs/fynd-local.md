# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 300 actions. Do not stop early: complete every section below, then finalise the report. This is a UI/UX audit pass, not only bug hunting. Stop earlier only if the app crashes twice,
  or after 4 different attempts on the same blocked step (note it and move to the next item).
- Write everything under `results/<persona>/`. Nothing else.



## Mission: LOCAL MODE ONLY, full logic and feature audit
Use ONLY Local Mode / Use it offline. Never sign in, never create an account.
Each persona has an isolated vault, so your numbers are yours alone: verify
every number exactly. This is a logic audit, not a beauty contest: find
broken items, non-working features, wrong calculations, inconsistent totals,
silent failures, data loss, and anything that does not do what it claims.
UI/UX issues are secondary, record them briefly.

## Arithmetic discipline (mandatory)
Keep a running ledger in your report: every entry you create with amount,
from, to, expected balances after. After EACH operation screenshot the
relevant balance and check: account balance, category total, Overview net
worth, assets, liabilities, safe-to-spend, budget spent, goal progress.
Flag any delta that does not equal the entry amount. Use round distinct
amounts (1000, 2500, 777, 12345) so errors are traceable. Test paise
amounts (99.99), zero, negative if allowed, very large (9999999), future
date, past date, duplicate entry, edit amount, void, delete, restore.

## Report checkpointing (mandatory)
1. FIRST create results/<persona>/report.md and findings.json
   {"score": 0, "issues": []}.
2. After EACH section append verdict done/blocked/not-found/broken, your
   arithmetic checks with expected vs actual, findings with screenshots.
3. Reserve last 30 turns for final summary. Stuck 3 attempts: record, move on.

## Sections, in order, every feature
1. Local start: blank name behaviour, name entry, wizard, skip paths.
   What exists in a fresh vault: accounts, ledgers, categories seeded?
2. Accounts: create cash, bank, credit card, loan, wallet with opening
   balances. Edit, archive, delete own account, balance after each.
3. First expense end to end, ledger picker behaviour, income, transfer
   between own accounts (net worth must not change), card payment.
4. Transactions: list, search, filters, sort, detail, edit amount/date/
   category, void, delete, trash restore, duplicate. Balance revert checks.
5. Budgets: create, spend against, over-budget state, percent math,
   warnings, dismiss, edit, delete.
6. Goals: create, contribute, withdraw, progress percent, pace, delete.
7. Recurring: create rule, next run date, suggested rules, edit, delete,
   does it post or only remind.
8. Loans and debts: create, EMI, interest, payoff, balances.
9. Splits: group, members, equal and unequal split math to the paisa,
   settle up, who owes whom, delete. Works offline? What needs network?
10. Reports: P&L, balance sheet, cash flow, trial balance, tax, insights,
    analytics. Cross-check every total against your running ledger.
    Net worth must be ONE number everywhere.
11. Automations and FinScript: templates, create rule, rehearse, does it
    run locally, error handling on bad script.
12. AI assistant: no key state, setup flow, does anything work offline.
13. Import/export/backup: formats offered, export file created, import
    preview, replace-import guardrails (do not confirm replace).
14. Settings: appearance, currency change effect on numbers, language,
    notifications, app lock, navigation modules, MCP/API in local mode,
    profile, data reset path (do not confirm reset).
15. Global search, notifications, help/guide, empty states.
16. Persistence: force-stop and relaunch, verify every balance and entry
    survives. Lock/unlock if enabled. Switch theme, relaunch.
17. Edge cases: zero, negative, huge, future date, empty names, duplicate
    names, delete account with entries, delete category in use.
Minute sweep: every button, icon, chip, toggle, menu, long-press, swipe.

Guardrails: local only, no sign-in, no account deletion, no token creation,
no notification access, no replace-import confirm, no data reset confirm.

## Final report
report.md: summary, score /10, per-section verdicts, arithmetic table
expected vs actual, issues most severe first (blocker/major/minor/cosmetic)
with screenshots and exact reproduction, broken/non-working feature list,
logic issues list.
findings.json: {"score": 7, "issues": [{"title": "...", "severity": "major",
"screen": "...", "screens": ["05"]}]}
