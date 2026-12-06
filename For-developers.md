# For developers

Plain HTML, CSS and JavaScript (ES modules). No dependencies and no build step.

```
npm test                       # all tests (Node 24)
node scripts/serve.mjs         # local test server on http://127.0.0.1:5180
node scripts/stamp.mjs         # after changing any app file: refresh the build stamp in sw.js
```

## Layout

| Path | What |
|---|---|
| `src/zip.js`, `src/xlsx.js` | Read and patch the workbook; unchanged parts are copied byte for byte |
| `src/import.js` | Workbook → app data (FFOS 4.0 and newer; the Income log from 4.2) |
| `src/calc.js` | The workbook's calculations (same column names as its Calc sheet) |
| `src/dashboard.js`, `src/entry.js` | Dashboard view and entry logic |
| `src/app.js`, `src/store.js` | Screens and browser storage |
| `sw.js` | Offline copies and controlled updates |
| `test/` | Tests; `test/parity/` holds Excel's own results for synthetic scenarios |
| `scripts/` | Excel checks (Windows with Excel), fixtures, icons, build stamp, test server |
| `fixtures/` | The blank workbook template (FFOS 4.2) and the older FFOS 4.0 one (synthetic) |

## Rules

- Synthetic data only, everywhere: code, tests, fixtures, commits, pull requests and issues.
- No network APIs in `src/`; `sw.js` may load only the app's own files. Build the DOM with `createElement`.
- Keep `npm test` green, including parity. Re-record parity results only by running `scripts/excel-parity.ps1` with Excel.
- After changing any app file, run `node scripts/stamp.mjs`, or phones won't see the update. For a release, raise the version in `src/version.js` and `sw.js` and add a CHANGELOG entry.
- Changes go through a pull request; the **Check** workflow must pass. Besides `npm test`, it runs `test/browser/screens.mjs`: the screens at phone size in Chromium (Android) and WebKit (iPhone) (import, the one-screen Dashboard, the Ledger, Health checks and the Workbook page, typing, ±, a donation, export, reload, goals, adding and closing accounts and income sources), with Playwright installed for that step only.
