# How it works

## The workbook is the record

The app never keeps a separate database of your finances. It keeps:

- the workbook as you last imported or exported it, and
- the entries you've made since then.

When you export, it opens that workbook and writes **only the cells you changed**. Everything else in the file stays byte for byte as it was. Clearing a typed value restores the workbook's original automatic formula.

## Calculations

The app rebuilds the workbook's hidden calculation sheet in JavaScript, column by column, so every number matches Excel. The tests compare the app with Excel's own results for synthetic scenarios: the opening month, missing balances, averages, both tithe carry rules, tithe by date with dated deposits, every goal type, goals and deposits written by the app's own export, tax, and rising card balances. They match on every value and every line of text.

Some rules worth knowing:

- Household spending = income − change in net cash − money moved into investments − household giving.
- Net cash = checking + savings + cash − card balances owed − loans.
- Weekly pay counts the paydays up to today; monthly pay counts once its date arrives. An income source's dated deposits are added to its automatic amount in the month they count in.
- Tithe runs day by day: each dated deposit's tithe is due on its date, the rest of a month's tithe-able income on the 1st, and each donation is taken off on its date (pay first on the same day). Each day's amount due is rounded to the cent on its own.
- Text comparisons ignore case, as in Excel.
- "Today" is your phone's date, as `TODAY()` is in Excel.

## The export stamp

Every export carries a small stamp inside the file (a document property, visible in Excel under File → Info → Properties) and the date and time in its name. Excel keeps the stamp when it saves. On import, the app compares the stamp with its own last export, and warns before an older copy replaces newer entries.

## Offline and updates

A service worker keeps the app's own files on the phone, so after the first visit it opens without internet. A new version downloads in the background and **waits**; it runs only after you tap **Update**.
