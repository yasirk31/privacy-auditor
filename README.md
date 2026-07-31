# Redactor — Shadow AI Privacy Auditor

A single-page tool that scans text **before** you paste it into a public AI tool
(ChatGPT, Gemini, Copilot) and flags, explains, and redacts sensitive information.

**The core design decision: the auditor never sees your data.** Everything —
detection, scoring, and redaction — runs locally in the browser using plain
JavaScript. No text is ever sent to a server, logged, or stored. A privacy tool
that itself transmitted your secrets would defeat its own purpose, so Redactor is
built to be safe to run even fully offline.

Live app: open `index.html` in any browser, or deploy it (see below).

---

## What it detects

Redactor covers **all six** sensitive-information categories in the brief:

| # | Category | Examples caught |
|---|----------|-----------------|
| 1 | Names & contact info | names (in context), emails, phone numbers, street addresses |
| 2 | Government / financial identifiers | SSNs, Luhn-valid card numbers, IBANs, bank account & routing numbers, passport / license numbers |
| 3 | Passwords, API keys, credentials | `sk-…`, `AKIA…`, GitHub `ghp_…`, JWTs, `password=…`, private-key blocks, Bearer tokens |
| 4 | Medical / sensitive personal | diagnoses ("diagnosed with…"), condition keywords, medical record numbers (MRN) |
| 5 | Employee / client / volunteer info | employee & volunteer IDs, compensation figures, labelled client/patient names |
| 6 | Confidential organizational / project info | "confidential", "do not distribute", "proprietary", internal project codenames |

Plus a **custom-rules** box so a user can flag their own terms (e.g. a real
project name), redacted as `[CUSTOM]`.

## How detection works

The engine is a layered set of detectors, run in priority order and then merged:

1. **Structured pattern matching (regex).** High-value, well-shaped identifiers
   (SSN, IBAN, keys, emails, phones, addresses) are matched with targeted regular
   expressions. Higher-stakes credentials run first.

2. **Validation, not just shape.** Candidate card numbers are confirmed with the
   **Luhn checksum** before being flagged, which sharply reduces false positives on
   ordinary long numbers.

3. **Context-gated heuristics (to avoid over-redaction).** Free-form items —
   personal names and medical conditions — are only flagged when a signal is
   present: an honorific ("Dr. Alvarez"), a lead-in ("my name is…", "Regards, …"),
   direct adjacency to an email/phone ("Dana Whitfield at dana@…"), or a medical
   verb ("diagnosed with…"). A bare capitalized word like *Tuesday* or *Room* is
   **not** treated as a name. Only the name itself is redacted, not the lead-in
   word — "Regards, Priya Sharma" becomes "Regards, `[NAME]`".

4. **Overlap resolution.** When two detectors match the same span, the
   higher-severity (and then longer) match wins, so nothing is double-tagged.

5. **Severity + risk score.** Each finding is weighted (critical / high / medium /
   low) into a 0–100 risk score with a live gauge, so the user sees *how* risky the
   text is, not just *that* it's risky.

Redaction rebuilds the text left-to-right, replacing each flagged span with a
readable token (`[EMAIL]`, `[SSN]`, `[API_KEY]`, …) — unless the user toggles an
item to **keep** it, which retracts its redaction bar and restores the original.

## Features

**Tier 1 (all met):** paste/type input · detects 6/6 categories · visual
highlighting with per-item category, severity, and plain-English explanation ·
review-and-redact with a copyable safe version · does **not** over-redact safe
sentences · 10 built-in fictional test cases.

**Tier 2 stretch goals included:** severity/risk scoring · one-click "copy safe
text" · per-finding keep/redact toggles (undo built in) · configurable custom
rules · an in-app **test runner** that executes all 10 cases and shows pass/fail
live · a fully client-side, zero-transmission architecture as a first-class
privacy feature.

## Testing

Ten fictional test cases ship inside the app — click **Run 10 test cases**. Seven
risky cases together exercise all six categories; three safe cases prove the tool
leaves ordinary text untouched. Current result: **10/10 pass.** Full inputs and
expected outputs are in [`TEST_CASES.md`](./TEST_CASES.md).

## Responsible data use

Every example — in the app dropdown, the test suite, and this repo — is
**fictional and synthetic**. No real personal, medical, financial, immigration,
employee, volunteer, or organizational data is collected, stored, or used. Because
the app runs entirely client-side, user input never leaves the browser.

## Known limitations

- Detection is **heuristic**, tuned toward common English/US formats. It will miss
  unusual formats and can occasionally over- or under-flag; the user should always
  review before sharing.
- Names are only caught with a contextual signal — a bare full name with no
  surrounding cue may pass through.
- International phone, ID, and address formats have partial coverage.
- Medical and confidential detection lean on keyword lists, so novel phrasings can
  be missed.
- Custom rules are session-only (cleared on reload) by design, to avoid storing
  anything.

## Future improvements

- Client-side NER (e.g. a small in-browser model) for names/orgs beyond context cues.
- Multilingual detection.
- Entropy-based secret detection for unknown token formats.
- A browser extension that warns in real time as you type into an AI site.
- User-tunable severity thresholds and category on/off switches.

## Run / deploy

**Locally:** double-click `index.html` — no build step, no dependencies.

**Deploy a live URL (pick one):**
- **GitHub Pages** — push this repo, then Settings → Pages → deploy from `main` / root.
- **Netlify** — drag the folder onto app.netlify.com/drop.
- **Vercel** — `vercel` in the repo, accept defaults.

The only external request is a Google Fonts stylesheet (fonts only — never your
text); for a fully air-gapped build, self-host the fonts or remove the `<link>`.
