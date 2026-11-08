# Release notes

## 0.8.2

- **Clearer balances.** Every balance is as of the last day of the month. For a card or loan, type what was owed that day: its current balance, not the statement. Paying a card early or in parts doesn't change your spending, as long as every balance is from the same day.

## 0.8.1

- **Safer updates.** A new version is kept only if every one of its files arrived complete and current. Otherwise the version you have keeps working, and the app tries again next time.

## 0.8.0

- **New accounts and income, on the phone.** Opened a card, a bank account or an investment? Tap **+ Add account** (or **+ Add investment**) in that month, and type its balance. A new job? **+ Add income source**. The **⋯** beside each one renames it, closes it in that month (its balance becomes $0; its history stays), or ends an income source.
- **The Ledger** replaces the Month tab and History: the month to fill next, this year's totals, the average month and every month. Tap a month to fill or fix it.
- **No menu.** Health checks open from the warning line on the Dashboard, and the **Workbook** page (export, import, the app's version) from the chip in the top bar, which now always shows "N not exported" or "✓ Up to date".

## 0.7.0

- **Each tab has one job.** Along the bottom: **Dashboard** (are we OK, and does anything need me?), **Month**, **Giving** and **Goals**. At the top, **☰ More** holds the places you visit now and then: History, Import & export, Health checks and About.
- **The Dashboard fits one screen:** the most urgent health check, the four numbers, tithe this quarter, a goals line and the accounts. Tap net worth for History, tithe for Giving, goals for the Goals tab.
- **Goals** has its own tab, with every goal's progress, Add goal and Edit.
- **History** (under More) shows this year's totals, the average month and every month since the opening date. Tap a month to open it.
- **Giving** shows the tithe balance and this year's tax-deductible giving at the top.
- When an export is due, the More button shows a red dot. The phone's Back button returns from a page under More to the menu.

## 0.6.0

- **Goals can be added, changed and deleted on the Dashboard.** Each goal has an **Edit** button, and **Add goal** sits under the list. The form asks only for what the goal's type needs, and its choices come from your workbook (goal types, numbers to track, account names).
- Export writes goals into the goal rows of Settings, and nothing else there. Everything else in Settings (accounts, income sources, recurring donations) is still changed in Excel.

## 0.5.2

- **The app turns with the phone.** It used to stay upright when the phone was turned sideways. An app already on the home screen may take up to a day to pick this up; adding it to the home screen again makes it immediate (export first, to be safe).
- On a phone turned sideways, the top bar scrolls away and the tabs are slimmer, so more fits on screen.

## 0.5.1

- A **±** button beside the "Moved into" fields, for phone number pads without a minus key.
- Export file names show the time in 12-hour form, for example `FFOS 2026-10-18 12.01 AM.xlsx`.

When a new version is ready, the app shows a banner; tap **Update**.

## 0.5.0, the first release

- Dashboard, Month, Giving and File screens for workbooks in the FFOS 4.0 format.
- Calculations identical to the workbook's, checked against Excel's own results.
- Export writes only the edited cells, names the file with the date and time, and stamps it, so an older copy is caught on import.
- Works offline; installs to the home screen; new versions wait for an Update tap.
- A reminder to export when entries have waited a month.
