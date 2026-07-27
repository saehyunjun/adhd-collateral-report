# ADHD Collateral Report

A web-based questionnaire for collecting a collateral report: an account of a
patient's ADHD symptoms from someone who knows them well, such as a partner,
parent, sibling, close friend, or roommate.

The form walks the respondent through the eighteen DSM symptom items across
inattention and hyperactivity/impulsivity, plus fields for the respondent's
name, their relationship to the patient, how long they have known them, and a
section on functional impairment. When the respondent is finished, the form
assembles their answers into a plain-text report they can send to the
clinician.

## No Backend

This is a single static HTML file. There is no server, no database, no
analytics, and no build step. All logic runs in the respondent's browser.

Nothing is stored or transmitted server-side. The form makes no network
requests of its own: there is no `fetch`, no `XMLHttpRequest`, and no
`localStorage` or `sessionStorage` writes. Answers exist only in the page's
memory and disappear when the tab is closed.

Responses leave the browser only when the respondent chooses to export them,
by one of three routes:

- **Copy** puts the assembled report on the clipboard.
- **Email** opens the respondent's own mail client with a prefilled `mailto:`
  draft. Nothing is sent until they send it.
- **Download** saves the report as a `.txt` file to their machine.

In every case the respondent decides where the report goes. Delivery is
entirely outside this page.

The one external asset is a Google Fonts `<link>` for IBM Plex. That request
goes to Google's font CDN and carries no form data. The page renders fine
without it if the network is unavailable or the request is blocked, falling
back to system fonts.

## Running It Locally

Either open the file directly:

```
open index.html
```

Or serve the directory over HTTP, which is closer to how it behaves when
deployed:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000.

Both work. The form has no origin-dependent behavior, so `file://` is fine for
filling it out and testing exports.

## Editing

Everything lives in `index.html`: markup, styles, and script. Open it in any
editor. There is no dependency to install and nothing to compile, so a change
is live on the next page reload.
