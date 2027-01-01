# Cognitrack

**An academic productivity platform for research scholars** — a daily task and to-do tracker joined to the
registers a thesis actually needs, in one app that works offline and keeps every entry on your own device.

👉 **[Open Cognitrack](https://usecognitrack.github.io/)**

Most scholars run a to-do app for deadlines, a notebook for bench readings, a spreadsheet for patients
and a folder of PDFs for the literature — and none of them know about each other. Cognitrack keeps the
task tracker, but gives every kind of academic work its own register and gathers all the dates back into
one place.

## What it holds

**Plan and track**

- **Today** — every dated item from every register in one list, overdue first, plus what you logged in the last seven days
- **Daily tasks** — to-do list with area, estimate, due date and overdue flags
- **Academics** — assignments, seminars, journal clubs, paper presentations, sessional exams, subject-wise
- **Thesis & papers** — chapters and manuscripts with status and word counts

**Research registers**

- **Standardisation** — physicochemical parameters against specification, with a mean ± SD helper for replicates
- **Animal experiments** — IAEC protocol, species, group, dose and route, observations
- **In vitro** — assay, concentration, replicates, IC50/EC50, controls
- **Clinical research** — trial registration, participant code, arm, visit, outcome, adverse events
- **Cases & procedures** — case reports and series, surgery, and regimenal therapy (Hijama, Fasd, Dalak, Riyazat) with outcome and follow-up
- **Investigations** — haematology, biochemistry, histopathology and physiology against reference ranges, *plus the classical examination*: Ajnas-e-Ashra for mizaj, baul and baraz
- **Formulation** — batch records for compound formulations: dosage form, source text, batch size, yield, QC stage
- **Field & survey** — community and PSM work: design, sampling, target versus collected, tool, ethics reference
- **Reviews** — systematic reviews and meta-analyses: PROSPERO number, screening counts, effect estimate, I², risk-of-bias tool
- **Literature** — searches and screening decisions

Every record carries a **branch** field, so Moalajat, Ilmul Advia, Ilmul Saidla, Jarahat, Niswan, Atfal,
PSM, Mahiyatul Amraz, Munafeul Aza, Tashreeh, Kulliyat and the rest can all file work under their own
department.

## How your data is kept

- Entries never leave the device. There is no server, no account, no analytics and no outside request —
  the font and every icon ship inside the app.
- On first open you set a passcode. Everything is encrypted with it (PBKDF2 + AES-GCM) and the app will
  not open without it. A forgotten passcode cannot be reset.
- Export any register as CSV, or back up everything as JSON. A new phone can restore straight from the
  lock screen.
- Because the device holds the only copy, take the backup the app reminds you about.

Use codes, not names, for patients and participants, and work only under your ethics approval.

## Installing

Open the link, then:

- **iPhone / iPad** — Safari → Share → *Add to Home Screen*
- **Android** — Chrome → *Install app* (or menu → *Install app*)

It then opens from an icon like any other app, with no browser bar, and runs without a connection.
When a new version is released the app notices and offers an **Update now** bar.

## Contents of this repository

A single-page app with no build step and no dependencies: `index.html`, a service worker (`sw.js`) for
offline use, `manifest.webmanifest`, the icons, and a self-hosted font. Published with GitHub Pages.

## Also here

**[Tiryaq](https://usecognitrack.github.io/game/)** — a 2048 puzzle where the tiles are Unani dosage forms:
Safoof, Joshanda, Arq, Sharbat, Khamira, Majoon, Itrifal, Laooq, Roghan, Kushta, and finally Tiryaq.
Installs and plays offline the same way.

**[Qasbah Drive](https://usecognitrack.github.io/city/)** — a small top-down open world. Drive, get out and walk,
dodge traffic and lose the police. A five-chapter story against three villains, or free roam courier runs.
Four original heroes, each with its own origin and its own perk. Installs and plays offline too.

**[Gully Cricket](https://usecognitrack.github.io/gully/)** — one street, two overs, three wickets. Swipe to play the
shot, time it for four and six, break the window for a bonus, then set a target and chase it. Installs and plays offline.

**[CricPulse](https://usecognitrack.github.io/score/)** — live, upcoming and recent cricket with full scorecards.
No ads, no tracking, nothing stored on a server: it calls cricketdata.org straight from your phone with your own free
key, refreshes only while a match is live and the app is open, shows how much of the daily quota is left, and keeps the
last scores for when the connection goes.
