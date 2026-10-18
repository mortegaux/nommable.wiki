# Filing Bugs and Requesting Features

Found something broken, or want something Nommable doesn't do yet? The fastest way to report it is the built-in feedback widget — it is on every page, and it automatically includes context the admin needs to reproduce the problem.

## Send feedback with the widget

1. Click the floating bug button at the **bottom-right** of any page (tooltip: "Report a bug or request a feature"). A dialog titled **Report a bug / Request a feature** opens.
2. Choose a **Type**: **Bug** or **Feature request**.
3. Write a **Summary** (required, up to 200 characters) — one line describing the problem or idea, e.g. "Shopping list items disappear on refresh".
4. Add **Details** (optional) — what happened, what you expected, and the steps to reproduce it. See "What makes a good report" below.
5. Click **Send feedback**. You will see "Thanks! Your feedback has been sent." Or click **Cancel** to close without sending.

### What the widget captures automatically

You don't need to include any of this yourself — it is sent with every report:

- **Route** — the page you were on when you reported it (e.g. `/shopping-lists`).
- **Viewport** — your browser window size (e.g. `1280x800`).
- **Browser metadata** — your browser's user-agent string.
- **App version** — the Nommable version you are running.

The report is also tied to your account, so the admin can see who submitted it.

If your admin has turned on **Share anonymous feedback with Nommable developers** (in Settings → Data Management), the dialog shows an extra notice: the report will be forwarded to the Nommable team in anonymized form — feedback text, app version, route, viewport, and browser metadata only, with no names, emails, recipes, or private data included. That forwarding is off unless an admin explicitly enables it.

## What makes a good report

- **Bug:** what you did, what happened instead, and what you expected. Include the page you were on and whether it happens every time or only sometimes. If an error message appeared, quote it.
- **Feature request:** what you want to do, why it matters, and how you imagine it working. One idea per report keeps triage simple.
- Keep the summary to one line — the details box is the place for the full story.

## For admins: the feedback inbox

Admins triage reports at **/admin/feedback** (user menu → **Feedback inbox**, admin only). The page is titled **Feedback inbox** and lists every report with its type, status, summary, page, submitter, and how long ago it arrived.

- Filter by **Type**: **All**, **Bug**, **Feature**.
- Filter by **Status**: **All**, **Open**, **In progress**, **Resolved**.
- Click a report to expand it and see its full details plus the captured context (route, app version, viewport, submitted time, user agent).
- Change its status from the expanded view: **Mark in progress**, **Mark resolved**, or **Reopen** a resolved report.

## Alternative: GitHub issues

If you prefer, you can also [open an issue on GitHub](https://github.com/mortegaux/nommable/issues). Include the same things — what happened, what you expected, steps to reproduce, and the app version (from Settings → System) — since GitHub issues don't get the widget's automatic context.

## See also

- [Getting Started](https://github.com/mortegaux/nommable/wiki/Getting-Started)
- [Updating](https://github.com/mortegaux/nommable/wiki/Updating)