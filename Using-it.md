# Using it

Four tabs along the bottom, each for one job. There's no menu and no settings: everything is edited where you see it, and the two other pages open from what they're about.

| Where | Its question | How you get there |
|---|---|---|
| **Dashboard** | Are we OK, and does anything need me? | tab |
| **Ledger** | What happened each month, and recording it | tab, or **Fill** on the Dashboard |
| **Giving** | Record giving, and what do I owe? | tab, or tithe on the Dashboard |
| **Goals** | What are we working toward? | tab, or goals on the Dashboard |
| **Health checks** | Is the data complete? | the warning line on the Dashboard |
| **Workbook** | Is Excel up to date? | the chip in the top bar |

The phone's Back button returns from a month or a page to where you were.

## Dashboard

One screen, no scrolling. The same numbers and wording as the workbook's own Dashboard.

- A red reminder appears when entries have waited a month without an export.
- **As of [date]** (the end of your latest complete month) and **Fill [next month] →**.
- **The most urgent health check**, with "+N more" when there are others; tap it for Health checks. When nothing needs you, it says "✓ Everything checks out".
- **Net worth** with "▲/▼ $X vs last month" (tap it for the Ledger); **liquid cash** with "N months of living costs"; **owed** on cards and loans with the change since last month (▼ green, ▲ red); **investments** (and retirement) with this year's contributions.
- **Tithe this month:** what's owed, and "This month: $X given of $Y owed". Tap it for Giving.
- **Goals:** how many are off track, met and on the way. Tap it for the Goals tab.
- **Accounts:** the balance of each one.

## Ledger

- **Next:** the month to fill next, with its status and **Fill →**.
- **This year:** income, living costs, giving, invested, saved (and taxable income with the tax option). **Average month:** the same for your last full months.
- **Month by month:** every month up to this one, newest first, with its net worth, spending and saving. Tap a month to open it.

### A month

The status line uses the workbook's wording: ✓ Done, ⚠ Needs balances, In progress, ⚠ Previous month missing, ⚠ Check: spending < 0, History only.

**Which month a statement goes in:** each month holds the statements that cover most of it. A statement ending on the 1st–15th goes in the month before; one ending on the 16th or later goes in that month.

Automatic amounts are shown in italics with a small **AUTO** tag.

- **Balances:** required accounts first. Type each statement's own **ending balance**; for cards and loans, the statement's **new balance** (what's owed), as a positive number. Optional accounts left blank mean "unchanged" (their automatic value is last month's).
- **Income:** in the month of the statement it appears on. The automatic amount is the income source's usual pay, plus its dated deposits (below). Type to override it.
- **Costs:** family-paid (automatic = the usual amount) and one-time.
- **Investments:** each statement's ending value, and money moved in (+) or out (−) in the month of the statement it appears on. If your keyboard has no minus key, tap **±** beside the "Moved into" field.
- **Note**, and **This month:** the results update as you type.
- **The end of the month:** what's still to do (the required balances missing), or "✓ [month] is in", with **Export now** when the workbook hasn't been exported since.

Until your first month is finished, the how-to text on Balances, Income and Investments is shown in full; after that it folds behind **How to fill this**.

Typing a number, even 0, makes it *typed*. The **×** button puts it back to automatic. A formula you put in a cell in Excel is shown read-only, so the app never overwrites it. Amounts accepted: `1,234.56`, `$1,234`, `-50`, `(50)`.

### Dated deposits (for tithe)

With a workbook in the FFOS 4.2 format, each income source that counts toward tithe has **+ Add a deposit** under it: the date (as on the statement), the amount and an optional note. Add each deposit from the month's statement.

- The deposit **stays in the month where you added it**, whatever its date, and the source's automatic amount includes it. Tithe counts it **on its own date**.
- The month lists every deposit counted in it. Tap one to change or delete it.
- If you type the source's amount yourself, that number counts for the month; the app shows the deposits' total beside it, so you can see the difference.
- **Statement closes on day** (from **⋯** beside the source, or when adding one): only for deposits typed in Excel without a month. With the 1st–15th, a deposit on or before that day goes in the month before; with the 16th or later, one after that day goes in the next month.
- With an older workbook (FFOS 4.0 or 4.1) the Income section says to update the workbook to FFOS 4.2 first.

### New and closed accounts, investments and income sources

- **+ Add account** (under Balances): a name and a type (Checking, Savings, Cash, Card or Loan). It starts at $0; type its balance from the month you opened it. It isn't "required", so a blank month counts as unchanged.
- **+ Add investment** (under Investments): a name and a type (Investment or Retirement). It starts at $0; money you put in goes in its "Moved into" field.
- **+ Add income source** (under Income): a name, whether it counts toward tithe, and, if it pays the same amount regularly, the usual amount, how often and the payday. It counts from the month you add it in.
- **⋯** beside an account, investment or income source: **Rename** (goals that track an account follow the new name, and an income source's deposits stay with it), **Close in [month]** (its balance becomes $0 that month and it's marked closed; its history stays) or, for income, **Ended in [month]** (its automatic pay stops after that month).
- Changing an account's type, reordering, or making a new account "required" are done in Excel: they would change past months.

## Giving

At the top: **tithe this month** ("This month: $X given of $Y owed") and, with the tax option, **tax-deductible giving** this year. **Tithe by month** opens the list of months, newest first: carried in, due, given, the balance at the end, and any extra giving that wasn't counted.

Tithe is worked out day by day, in date order. Each dated deposit adds its tithe on its own date; income with no dated deposit counts on the 1st of its month. Each donation pays down what is owed when it is given, and on the same day pay counts first. If extra giving doesn't carry forward (a workbook setting), anything given beyond what is owed is dropped right then: that's "extra not counted".

**+ Add a donation** opens the form: the date, amount, recipient, what it was paid from, whose money it was (household money counts toward tithe; family money doesn't), a note, and **Tax-deductible**. It folds away again after you add. Below it, the log, newest first, by month. Tap a donation to edit or delete it. Amounts on Giving show cents.

## Goals

Every goal with its progress bar and what's left, for example "$4,300 to go", "⚠ $100 over" or "✓ Met".

- **Add goal** and **Edit**. The form asks only for what the type needs: a target, what it's based on (Percentage and Multiple), where the current value comes from, an account (with Specific Account) and a date (Save By Date). Tithe Balance needs only a name; it uses this month's tithe.
- Export writes goals into Settings in the workbook; the order is the order of the rows there.

## Health checks

Open it from the warning line on the Dashboard: the checks that need attention, then the ones that are fine.

## Workbook

Open it from the chip in the top bar. The chip says how many entries aren't exported yet, or "✓ Up to date".

- **Export workbook:** shares the workbook with your entries written in. Only the cells you changed are written; formatting, dropdowns, the chart and the hidden sheet stay exactly as they were.
- **Import a newer workbook:** replaces the phone's copy. If you have entries that aren't exported yet, or the file looks **older** than what the phone last exported, the app asks first.
- **This app:** version, offline status, storage status, **Update**, **Install app**, and **Appearance**: Phone setting (the default), Light or Dark.
- If an import, export or saving on the phone fails, a red message with ⚠ says what happened and what to do; × closes it.
- **Remove from this phone:** deletes everything on the phone (it asks first).

