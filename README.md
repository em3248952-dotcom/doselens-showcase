<div align="center">
  <img src="assets/banner.png" alt="DoseLens — medication safety at the point of care" width="100%">
</div>

<h1 align="center">DoseLens</h1>

<p align="center"><strong>Medication safety at the point of care.</strong><br>
A bilingual pharmacy counter app that screens a prescription basket for drug interactions, duplicate therapy, allergies and dose limits — then verifies the pack by barcode and records the counselling.</p>

<p align="center">
  <a href="https://doselens.pages.dev"><img src="https://img.shields.io/badge/open%20the%20live%20app-doselens.pages.dev-0e5c5a?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Open the live app"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-web%20%2F%20PWA-0e5c5a?style=flat-square" alt="Web / PWA">
  <img src="https://img.shields.io/badge/language-English%20%2F%20Arabic-0e5c5a?style=flat-square" alt="English / Arabic">
  <img src="https://img.shields.io/badge/drug%20dataset-212%20drugs-0e5c5a?style=flat-square" alt="212 drugs">
  <img src="https://img.shields.io/badge/interaction%20pairs-8%2C467-0e5c5a?style=flat-square" alt="8,467 interaction pairs">
  <img src="https://img.shields.io/badge/status-demo%20%C2%B7%20not%20for%20clinical%20use-b3261e?style=flat-square" alt="Demo, not for clinical use">
</p>

---

## The problem

At a busy counter the pharmacist reads handwriting, checks interactions from memory or a separate website, picks a box that looks like another box, and counsels from habit. The second check is the first thing to disappear when the queue builds.

Medication harm is not a rare event. The WHO estimates that **1 in 10 patients is harmed in health care and more than half of that harm is preventable**, and that **1 in 30 patients is affected by medication-related harm, more than a quarter of it severe or life-threatening** ([WHO, patient safety fact sheet](https://www.who.int/news-room/fact-sheets/detail/patient-safety)).

DoseLens puts the check inside the workflow a pharmacy already follows, and writes every decision to a log that can be reviewed afterwards.

## What it does

| Check | What happens |
| --- | --- |
| **Basket screening** | Every item is screened against the other items *and* the patient's current medicines — 8,467 pairs, each traced to its source and severity. |
| **Duplicate therapy** | Items are grouped by ATC class, so two antihypertensives or two NSAIDs are flagged as duplication before they are dispensed together. |
| **Allergies** | Recorded allergies are matched against the drug's cross-sensitivity group; penicillin → cephalosporin cross-reactivity is raised as a warning rather than a hard block. |
| **Dose limits** | The entered dose becomes a daily total and is compared with a curated adult maximum for 91 drugs, with the basis for each limit shown next to it. Drugs with no reference limit show the label dosage text instead of a silent pass. |
| **Barcode verification** | Each item must be matched to the box on the shelf. A look-alike product locks the release and writes a near miss to the safety log. |
| **Counselling** | A per-medicine checklist, a leaflet in Arabic or English, a patient note and a 30-day refill reminder — completed with the pharmacist's name and the time. |
| **Safety log and analytics** | Every alert, override, near miss and counselling is timestamped. The dashboard turns them into counts a pharmacy can act on. |

## Screens

Every screen below is captured from the live build.

<table>
  <tr>
    <td align="center"><img src="assets/screen-login.png" width="230" alt="Sign in"><br><sub><b>Sign in</b></sub></td>
    <td align="center"><img src="assets/screen-capture.png" width="230" alt="New prescription"><br><sub><b>New prescription</b></sub></td>
    <td align="center"><img src="assets/screen-safety.png" width="230" alt="Safety check"><br><sub><b>Safety check</b></sub></td>
    <td align="center"><img src="assets/screen-verify.png" width="230" alt="Verify and dispense"><br><sub><b>Verify &amp; dispense</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screen-counsel.png" width="230" alt="Counselling"><br><sub><b>Counselling</b></sub></td>
    <td align="center"><img src="assets/screen-today.png" width="230" alt="Today"><br><sub><b>Today</b></sub></td>
    <td align="center"><img src="assets/screen-drugs.png" width="230" alt="Drug library"><br><sub><b>Drug library</b></sub></td>
    <td align="center"><img src="assets/screen-log.png" width="230" alt="Safety log"><br><sub><b>Safety log</b></sub></td>
  </tr>
</table>

## The same six steps a pharmacy already follows — with the check built in

| By hand | With DoseLens |
| --- | --- |
| The prescription arrives on paper, or as a photo from the patient. | **Capture:** search the drug, or type what is written, into a coded basket. |
| The handwriting is read and guessed at. | Each item is matched to a drug with an RxCUI and an ATC class. |
| Interactions are checked from memory or a separate website. | **Safety check:** interactions, duplication, allergy and dose, against the patient record. |
| The box is picked from the shelf by name. | **Verify:** the box barcode is matched to the item, or the release is blocked. |
| A label is printed; the second check may be skipped at busy times. | **Dispense:** patient, product and dose confirmed on screen and time-stamped. |
| Counselling is verbal and unrecorded. | **Counsel:** checklist, leaflet, note and refill reminder, all written to the record. |

## Under the hood

| Layer | How it is built |
| --- | --- |
| **Front end** | HTML, CSS and ES modules. No framework, no runtime dependency, about 600 KB before images — most of it the drug dataset. Installable as a PWA with an offline shell. |
| **Data pipeline** | A Node build script queries NLM RxNav for drug identity and ATC class and openFDA for label text, keeps the raw responses, and assembles one static JSON file. No API key and no runtime call to a third party. |
| **State and backend** | Supabase Postgres with row-level security for the patient record, prescriptions and the safety log; a local working copy and a write queue so the counter keeps working offline. |
| **Verification** | Headless Chrome scripts walk every screen at every width and in both languages, and fail the build on console errors, layout or bidi faults, or an untranslated string. |
| **Delivery** | A static build on Cloudflare Pages, served from the edge. |

## Data, and what it cannot do

- Interaction pairs come from **DDInter 2.0** (8,059 pairs with DDInter's own severity) and from **FDA label text** (408 pairs where DDInter has no entry). Each record says which source it came from, and label-sourced pairs carry the sentence they were extracted from.
- Drug identity and ATC class come from **NLM RxNav**; label text comes from **openFDA**. Maximum daily doses come from a curated adult table compiled from label dosage sections.
- DoseLens is **not a clinical decision support system** and has not been validated for patient care.
- A pair is recorded when one label names the other inside a contraindication, boxed warning or interactions section, so **absence of a pair does not mean absence of an interaction**.
- Severity is derived from the label section, not from a rating assigned by a clinical body. Dose limits cover adults only; paediatric and renal dosing are out of scope.
- In demo mode, patient records stay in the browser. With an account they sync to the pharmacy's database, which is what lets a second counter see the same record.

## Try it

The live app opens on a demo pharmacy — Al Noor Pharmacy, pharmacist `PH-0142`, three patients, and a prescription that trips a real interaction. No sign-up: choose **Demo**, type any four digits as the PIN, and the counter opens with the demo records loaded. Nothing leaves the browser in demo mode.

**[doselens.pages.dev →](https://doselens.pages.dev)**
