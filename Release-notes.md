# Release notes

## 0.10.0

- **Appearance choice.** On the Workbook page under This app, pick **Phone setting** (the default), **Light** or **Dark**. The choice stays on the phone even if you remove the workbook.
- **Giving puts the balance first.** Tithe this month and the log come first; the donation form opens from **+ Add a donation** and folds away again after you add one. Amounts on Giving show cents, so the balance and Tithe by month match to the penny.
- **The end of a month.** Below This month, the month says what's still to do (the required balances missing), or that it's in, with **Export now** when the workbook hasn't been exported since.
- **Less reading each month.** Once a month has been finished, the how-to text on Balances, Income and Investments folds behind **How to fill this**.
- **Easier to tap and read.** Small controls (×, ⋯, ±, the Workbook chip, the Dashboard's Fill button, deposit rows and their Add buttons) have full 44 px tap areas; buttons and rows give a quick press and focus cue (respecting Reduce Motion). Automatic numbers are easier to read and carry an **AUTO** tag alongside the italics; muted labels have more contrast.
- **Clearer feedback.** **Tithe by month** shows ▸ / ▾ again; failed imports, exports and storage errors show in red with ⚠ and a × to dismiss them; Import and Export show **Importing…** / **Exporting…** while working.

## 0.9.0

- **Tithe by month, worked out by date.** Tithe is kept by calendar month instead of by quarter. Each dated deposit adds its tithe on its own date; income with no date counts on the 1st of its month; each donation pays down what is owed when it is given, and on the same day pay counts first. When extra giving doesn't carry forward, anything given beyond what is owed is dropped at once.
- **Dated deposits.** In a month in the Ledger, each tithe-able income source has **+ Add a deposit**. A deposit stays in the month where you added it, and the source's grey amount includes it. Tap one to change or delete it.
- **Statement closes on day**, from the ⋯ beside an income source: it suggests the month for deposits typed in Excel without one.
- The Dashboard and Giving show **this month's** tithe; Giving lists **tithe by month**, with any extra that wasn't counted.
- **Which month a statement goes in:** the month it covers most of (ending on the 1st–15th: the month before; on the 16th or later: that month). Type each statement's own ending balance (cards: the statement's new balance).
- Needs a workbook in the FFOS 4.2 format for dated deposits; FFOS 4.0 and 4.1 still open.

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
