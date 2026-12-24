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
- Budget: about 90 actions. This is a RESUME session: a previous agent already covered
  the earlier checklist items and was stopped by a time limit before writing a report.
  Do NOT redo completed items. Start at the item marked RESUME HERE. Stop earlier only if the app crashes twice,
  or after 4 different attempts on the same blocked step (note it and move to the next item).
- Write everything under `results/<persona>/`. Nothing else.

## What to check (adapt to your app)
1. First launch and onboarding until the main screen.
2. The persona's goal (personas.json, `goal`).
3. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast.
4. Error and empty states: no network answer, empty lists, wrong input.
5. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp / 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.


## Report checkpointing (mandatory, overrides "final report at the end")
Your session can be cut off by a turn cap or timeout at any moment, and a report
written only at the end is lost. So:
1. FIRST, before testing, create `results/<persona>/report.md` with the summary
   skeleton and `results/<persona>/findings.json` as `{"score": 0, "issues": []}`.
2. After EACH checklist item, append that item's verdict (done/blocked/not found),
   findings with screenshot numbers, and update findings.json and the score.
3. Reserve your last 30 turns for the final summary only. If you estimate fewer
   than 40 turns remain, stop testing, finalise the report, and end.
4. Stuck rule: if the same screen or form fails 3 attempts, record it as a finding,
   abandon that form, and move to the next item. Never loop on one form.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`

## fynd.money specifics

App: fynd.money, a manual double-entry expense and ledger tracker. No bank feeds, no ads.
Two modes: Local Mode (fully offline, encrypted on-device database, no account) and
hosted mode (sign in, syncs with fynd.money web).

Demo account (dummy, fictional data, safe to use and modify):
- Email: demo@fynd.money
- Password: Demo@1234

Test plan: RESUME session. Already covered in the previous session, skip these:
Items 1-10: onboarding, demo sign-in (production API), Overview, Transactions, new
transaction flows, Accounts, Plan, reports, import/export, AI assistant. The previous
session ended on the Settings screen.
Start at RESUME HERE and complete every remaining item, then write the report.
In the report summary, state that items before RESUME HERE were covered in a prior
session (screenshots archived separately) and this report covers the remainder.

1. First launch: onboarding, demo/preview if offered, mode choice. Note anything confusing.
2. Sign in with the demo account above. This build points at the production API
   (https://www.fynd.money/api): if sign-in still shows Network Error, report the exact
   message and any server URL shown, then continue in Local Mode for the rest.
3. Overview tab: balances, net worth, charts, recent activity, quick actions, AI button.
   Verify totals against the accounts list.
4. Transactions tab: list, search, filters (type, account, category, date), sort,
   open a transaction detail, edit it, void/delete only entries YOU created.
5. New transaction: expense, income, and transfer, each with amount, category, account,
   date, note. Quick add / quick entry chips. Split or multi-ledger if offered.
   Verify each appears in the list and balances move by the exact amount.
   Then edit one, void one, delete one, and verify balances revert.
6. Accounts tab: open every account type present, create a new cash account, edit it,
   archive or delete the one you created. Liabilities and credit cards if present.
7. Plan tab: budgets (create, edit, delete one), goals (create, contribute, delete one),
   loans or liabilities section, recurring transactions (create one, pause/delete it),
   automations or rules if present.
8. Reports/analytics: every chart and report screen, date range switching, export or
   share if offered (do not actually send anything outside the app).
9. Import: open the import flow, read what formats it accepts, do not confirm any
   replace-import. Export/backup: open it, note formats, do not share files out.
10. AI assistant: open Ask fynd.money, send one harmless question about the demo data,
    note the answer quality and any error. AI/BYOK settings screen: read only.
RESUME HERE. 11. Settings: theme (switch light/dark and back), currency, language, notification
    listener opt-in (do NOT grant notification access; note the explanation), biometric
    lock, tab bar customisation, MCP/API tokens (do not create tokens), profile,
    account deletion path (open and read, do NOT confirm deletion).
12. Error states: wrong password once on a fresh sign-in, empty form submits, very
    large amount, future date, zero amount, invalid email.
13. Sign out. Local Mode: create a local vault, add one transaction, force-stop and
    relaunch the app, check the data survived. Then sign back in with the demo account
    and confirm hosted data is intact.

Watch especially: amounts and balances arithmetic, currency formatting (INR), date handling,
text overflow at your font scale, dark mode contrast, keyboard covering buttons, back button
behaviour, and any screen that loads forever.

Minute-feature sweep (mandatory): within the remaining items, open EVERY visible
button, icon, menu, tab, chip, toggle, search field, filter, sort option, settings
row, and overflow menu at least once. If a control opens a sheet or dialog, read it,
try its primary action when safe under the guardrails, then close it. Keep a running
list in your progress notes of every control you opened, and before writing the
report, re-scan each remaining screen for any control not on that list and open it.
Nothing is too small to check: empty states, help/info icons, badges, banners,
pull-to-refresh, long-press menus, swipe actions on list rows, and back-button
behaviour from every screen.
