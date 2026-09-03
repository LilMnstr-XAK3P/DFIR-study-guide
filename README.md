# Digital Forensics — Interactive Study Guide

An **unofficial**, student-made interactive review companion for a digital forensics
course. It is a single self-contained web app: 14 collapsible chapter outlines,
flashcards, self-check questions, an interactive radial **mind map**, and an
**Evidence Arcade** (matching, crossword, and Jeopardy) — all offline, no build step,
no external dependencies.

> ⚠️ **Unofficial.** This is a personal study aid. It is not affiliated with,
> authored by, or endorsed by any certification body or course publisher.

It ships in two forms from the same files:

- **A website** you can host on GitHub Pages.
- **A SCORM 1.2 package** you can upload to Canvas (or any SCORM 1.2 LMS), where it
  reports progress automatically.

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app (HTML + CSS + JS inline). |
| `fonts/` | Bundled web fonts (Chakra Petch, IBM Plex Sans/Mono) so it renders offline. |
| `imsmanifest.xml` | SCORM 1.2 manifest (only needed for the LMS package). |
| `Digital Forensics Study Guide - SCORM 1.2.zip` | Ready-to-upload SCORM package. |

---

## Host it as a website (GitHub Pages)

1. Create a new GitHub repository (e.g. `digital-forensics-study-guide`).
2. From this folder, push the site:

   ```bash
   git remote add origin https://github.com/<you>/digital-forensics-study-guide.git
   git branch -M main
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a
   branch**, pick **`main`** and **`/ (root)`**, then **Save**.
4. After a minute the site is live at
   `https://<you>.github.io/digital-forensics-study-guide/`.

The `.nojekyll` file tells Pages to serve the files as-is.

---

## Use it in Canvas (SCORM 1.2)

1. In your Canvas course, install/enable the **SCORM** tool (left-nav) if it isn't
   already.
2. Go to **SCORM → Upload** and choose
   `Digital Forensics Study Guide - SCORM 1.2.zip`.
3. Import it, then (optionally) load it as an assignment/module item.
4. It reports **completion** to the gradebook as soon as a learner opens it
   (progress-only — there is no pass/fail score), and remembers each learner's
   place, mastered flashcards, and game bests via SCORM `suspend_data`.

To rebuild the zip after editing `index.html`, re-zip the three items **flat** (no
wrapping folder):

```bash
zip -r "Digital Forensics Study Guide - SCORM 1.2.zip" imsmanifest.xml index.html fonts
```

---

## Contents

Fourteen chapters: Computer Forensics & Investigations · Investigation Process ·
Hard Disks & File Systems · Data Acquisition & Analysis · Anti-Forensics ·
OS Forensics · Network Forensics · Web Attacks · Database Forensics · Cloud
Forensics · Malware Forensics · Email Crimes · Mobile Forensics · Report Writing.
