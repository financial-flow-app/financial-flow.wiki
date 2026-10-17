# Privacy and security

- **No server, no account, no bank connection.** The app is a set of static files.
- **Your data stays on your phone,** in the browser's storage for this app only. It leaves only when you tap Export and choose where to send it.
- **The page can't send data anywhere.** Its Content-Security-Policy blocks every network connection for data. The automatic tests fail if the policy is missing or weaker, or if the code uses any network API.
- **No outside code.** No ads, analytics, fonts or libraries from other servers; every file is the app's own.
- **Offline copies** of the app's files are kept by a service worker that only loads files from the app's own address, never your data.
- **No silent updates.** New code runs only after you tap Update.
- **Changes are checked.** The main branch accepts changes only through a pull request whose automatic checks pass.
- **No PIN in the app.** Your phone's lock screen protects it; a PIN without encryption would only look safe.
- **Exported files hold your numbers.** Keep them private.

Found a problem? Please use **Security → Report a vulnerability** on the repository, and never include real numbers, names or workbook files in a report. See also [SECURITY.md](https://github.com/financial-flow-app/financial-flow/blob/main/SECURITY.md).
