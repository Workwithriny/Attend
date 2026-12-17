# Attend

**An ambient clinical documentation concept — designed around the part everyone else skips.**

Attend listens to a consultation, drafts the clinical note, and then makes that note fast and safe to *verify* before a clinician signs it.

🔗 **[Open the live prototype →](https://nimble-conkies-c06ebd.netlify.app)**  ·  best viewed in Chrome or Edge (the microphone and live transcript use the Web Speech API)

![The Attend dashboard, with notes grouped by what each one needs from the clinician](docs/screenshots/01-dashboard.png)

---

## The problem

Ambient AI scribes have largely solved the first half of clinical documentation. Speech recognition and note generation are good enough that the draft is usually close to right.

The second half is unsolved, and it is where the risk sits. **A generated note is fluent whether or not it is correct**, so errors do not announce themselves:

- A wrong value reads as well as a right one. *"Azithromycin 250 mg"* and *"Azithromycin 500 mg"* look equally plausible on the page.
- Inference is invisible. The model turns *"I quit a couple of years back"* into *"non-smoker"*, and nothing on the page reveals it.
- Omissions cannot be seen at all. If the patient mentioned borrowing a relative's codeine syrup and the model dropped it, there is no gap to notice.

A clinician finishing a consult has roughly sixty seconds of attention left. Under that pressure, the rational behaviour is to skim and sign.

## The thesis

> Most scribes compete on **draft quality**. The real bottleneck is **verification cost**.

So the note is **triaged, not just displayed**. Everything safe recedes into plain prose. The risky few percent is made impossible to skim past.

---

## Four design decisions

### 1. Four tiers of attention

Every statement in a draft sits in exactly one tier, and the tier decides how loudly it is drawn.

| Tier | How it looks | What it means |
|---|---|---|
| From speech | Plain prose | Traceable to a line in the transcript. Most of a note is this. |
| Inferred | Dotted underline | Normalised beyond the words spoken. Readable without stopping. |
| Needs a look | Amber chip | Low confidence, an unsupported value, or a contradiction. |
| Safety | Red chip | Medication, dose, allergy, laterality. **Blocks signing.** |

Amber and red appear nowhere else in the interface. The scarcity is the mechanism — spend the colour on decoration and it stops meaning anything.

![The review screen, with the note on the left and items to confirm on the right](docs/screenshots/02-review.png)

### 2. A flag is not a flag — four failure classes, four remedies

Collapsing every problem into a generic "check this" is the mistake most products make. Each class has a different cause, so each gets a different interface:

- **Misheard** — acoustic ambiguity → the audio, the candidate readings, and an empty field
- **Inferred** — over-normalisation → the patient's actual words beside the model's phrasing
- **Inconsistent** — the note contradicts itself → both statements, and a choice of which to keep
- **Unsupported value** — a number with no clear origin → an option to label it reported, not measured

### 3. Never guess a safety value

Where two readings both fit the audio, Attend shows both and **leaves the field empty** until a person picks. It shows six seconds of audio rather than a confidence percentage — percentages are uncalibrated, unactionable, and clinicians learn to ignore them.

![Confirming a medication dose, with the waveform and transcript as evidence](docs/screenshots/03-confirm-dose.png)

### 4. Omissions are recoverable

The hardest error to catch is the one that isn't there. **Said, not noted** lists every line the model dropped, with the reason it was dropped — so the model's judgement is yours to overrule.

![The said-not-noted screen, listing dropped transcript lines with reasons](docs/screenshots/04-said-not-noted.png)

---

## Three ways in, one way through

A consultation reaches Attend by one of three routes — **record live, upload a recording, or type notes**. The triage is identical in all three, because the verification layer is the product, not the microphone.

What changes is the *evidence*. With no audio there is nothing to play back, so Attend **cannot raise a misheard flag on a typed note — and it says so on the note** rather than quietly running one fewer check. A tool that silently drops a safety check when its evidence disappears is worse than one that admits the gap. Same principle as refusing to guess a dose.

The audio is real, not mimed: live capture uses `MediaRecorder` and the Web Speech API, uploaded files play back in the evidence panel, and where no recording exists the browser's own speech synthesis reads the transcript line aloud. No API keys, no server, no cost.

![Choosing how to capture a consultation: record, upload, or type](docs/screenshots/08-capture.png)

## The flow

The prototype runs end to end, with six patients who each have their own note, flags and transcript:

`Sign in → Verify → Setup → Dashboard → Consent → Choose capture → In consult → Review & sign → Confirm an item → Said-not-noted → Sign → Audit entry → Sign out`

A few things that genuinely work rather than being drawn:

- All three capture paths work — the microphone really opens, files really play, typed notes really draft
- Signing a note removes it from the dashboard and updates every count and the progress meter
- Safety items block the sign button until resolved — and the two **Settings** switches change real behaviour (turn off blocking and the button unlocks, labelled *"Sign with a safety item open"*)
- Resolving a flag rewrites the note inline and returns you to it, so the final read is always of the corrected version
- Patient consent gates the microphone

A first-time visitor gets a short, skippable **product tour** that points out the key moves; it can be replayed any time from the account menu.

![The guided product tour highlighting the New consultation button](docs/screenshots/07-tour.png)

The dashboard groups notes by **what each one needs from you** — blocked by a safety item, has items to confirm, nothing flagged — rather than by the clock.

## Accessibility

Clinical software is used under time pressure, on poor screens, by people who are tired. Accessibility here is not a compliance pass — it is what makes the triage legible at a glance.

- **No state is carried by colour alone.** Every flagged item has an icon, a word, and a position in a named group.
- **WCAG AA contrast throughout**, including small grey labels. Dimming signed rows with `opacity` was removed because it dropped their text under the threshold.
- **The accessible name contains the visible text**, so a screen-reader user and a sighted user name the same control the same way.
- Real buttons, links and inputs; visible focus rings; 44px touch targets; a live region announcing count and filter changes; reduced-motion support.

Verified with **axe-core against WCAG 2.0 / 2.1 A and AA on all fourteen screens — zero violations.** The only remaining flags are WCAG's inline-target exception (links inside sentences, marked phrases inside the note), reviewed and accepted rather than designed around.

## Responsive

One layout decision worth calling out: **on a phone the triage panel moves above the note.** Decide first, read second — the opposite of the desktop order, because scrolling past a long note to find the flags defeats the entire point.

<p align="center">
  <img src="docs/screenshots/05-mobile-dashboard.png" width="300" alt="The dashboard on a phone">
  <img src="docs/screenshots/06-mobile-review.png" width="300" alt="The review screen on a phone, with the triage panel above the note">
</p>

## Built with

A single self-contained HTML file — no build step, no dependencies, no framework. Vanilla JS with a small data model driving every screen. Open `index.html` in any browser.

Tested end to end with Playwright; audited with axe-core.

---

## Scope and limitations — read this

**This is a design concept and portfolio piece. It is not a medical device and not a real product.**

- All patients, notes, transcripts and audio are **fictional**. No real patient data is involved.
- The capture and playback are real; the **note generation is not**. The drafted notes are written in advance, so the "AI" behaviour is designed rather than implemented.
- Live transcription uses the browser's Web Speech API and works in Chrome and Edge. Other browsers fall back gracefully.
- The clinical content was written by a designer, not a clinician. It is plausible, not authoritative.
- Attend deliberately **does not** diagnose, suggest treatment, or auto-sign anything. Those are product positions, not missing features.

**The honest gap:** this has not been tested with practising clinicians, and not with screen-reader users. Both belong in the next round of work, and both would change the design.

---

## About

Designed and built by **Riny** — UI/UX Designer and AI Product Manager, working on AI-native products.

Portfolio: [workwithriny.github.io](https://workwithriny.github.io)

Feedback and criticism welcome — open an issue.
