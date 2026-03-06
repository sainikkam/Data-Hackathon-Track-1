# TRACK1_OVERVIEW

### DocketVault — Consent-Aware Legal Intake Vault on Portable Personal Data
**Track 1: Memory Infrastructure | March 2026**

---

## The Concept

**DocketVault** is a **consent-aware legal intake vault** that turns a person’s **portable data exports** (and/or **official OAuth connectors**) into a **lawyer-ready Evidence Pack**—organized, searchable, defensible, and shareable **only after explicit client approval**.

Instead of lawyers chasing clients for weeks (“send me everything”), DocketVault:
- imports the client’s documents + communications + timelines from **portable exports** (JSONL/ZIP/CSV/PDF/images/audio/video) and **Google OAuth** (Drive/Gmail/Calendar),
- uses an **X‑LLM-style multimodal layer** to convert screenshots, scans, receipts, audio, and video into language-aligned evidence,
- uses **LLM-assisted organization** to classify, summarize, and build a cited timeline,
- runs a **completeness engine** to flag what’s missing,
- and produces a clean **Evidence Pack** (PDF + indexes + export bundle) with an **audit log**.

> **Key differentiator for Track 1:** DocketVault is a *permissioned data pipeline* + *portable memory vault* that transforms scattered personal data into structured, consent-governed legal “memory” that can move between parties safely.

---

## Project Goal

Build a system that makes **user-controlled personal data portable and usable** in legal workflows:

1) **Minimize client effort** (imports + one approval step)  
2) **Eliminate lawyer document chase** (completeness + structured intake)  
3) **Improve confidentiality + defensibility** (consent gating, least-privilege, audit trail)  
4) **Turn multimodal evidence into usable memory** (X‑LLM-style extraction with citations)  
5) **Ship a compelling MVP in days** (realistic, demo-friendly, competition-aligned)

---

## Who We Serve (Two Consumers)

### Client Value
- **Less work**: no manual sorting across email, Drive, calendar, exports
- **More control**: preview, include/exclude, revoke access
- **Less anxiety**: sensitive-item flags + clear “what’s shared” transparency
- **Faster outcomes**: lawyers can act sooner with a coherent record

### Lawyer Value
- **Kills document chase**: fewer follow-ups, fewer resend loops
- **Higher-quality intake**: evidence arrives categorized + timeline-linked
- **Reduced risk**: consent tracking + least-privilege access + audit logs
- **Operational leverage**: less paralegal/admin time; faster time-to-file

---

## MVP Scope (Competition-Ready)

### What We Support in the MVP
**Ingestion**
- Portable export bundles (ZIP/JSONL/CSV/PDF/images/audio/video), schema-tolerant
- Google OAuth connectors:
  - **Drive** (selected files only)
  - **Gmail** (read-only)
  - **Google Calendar** (read-only)

**Core outputs**
- Matter workspace (timeline + evidence categories + search)
- Share Preview (client consent gate + sensitivity warnings)
- Evidence Pack export:
  - Intake Summary PDF
  - Evidence index CSV
  - Approved record subset (JSONL)
  - Audit log excerpt

**Trust layer**
- Read-only scopes (no sending email, no editing files/events)
- Per-matter access control (client vs lawyer)
- Audit log (view/export/share/revoke)
- Demo retention policy banner + deletion controls

### What We Explicitly Do NOT Claim in MVP
- No credential-based “AI login” scraping
- No guaranteed access to LinkedIn/X/AI chats via APIs (exports-first)
- No deep eDiscovery/legal hold tooling

---

## System Flow (End-to-End)

```
Client Data (Exports + Google OAuth)
              |
              v
+---------------------------+
|  Client-Private Vault     |
|  (Ingest + Normalize)     |
+---------------------------+
              |
              v
+---------------------------+
|  X‑LLM Multimodal Layer   |
|  - Images: screenshots,   |
|    receipts, scans →      |
|    text + structured      |
|    claims + bboxes        |
|  - Audio → transcript +   |
|    event candidates       |
|  - Video → scene summary  |
|    + timestamped clips    |
+---------------------------+
              |
              v
+---------------------------+
|  LLM Organization Layer   |
|  - Categorize + tag       |
|  - Timeline extraction    |
|  - Missing-items prompts  |
|  - Intake summary drafting|
+---------------------------+
              |
              v
+---------------------------+
|  Share Preview (Consent)  |
|  - Include/exclude items  |
|  - Sensitive gating       |
|  - Revoke anytime         |
+---------------------------+
              |
              v
+---------------------------+
|  Lawyer Workspace         |
|  + Evidence Pack Export   |
|  (PDF + indexes + audit)  |
+---------------------------+
```

---

## Google Consent UX (Lawyer-Safe)

### Consent principle
**Import is not sharing.** Google import only fills the **client-private vault**. The lawyer sees nothing until the client hits **Approve & Share**.

### Read-only, least-privilege scopes (MVP)
- Drive (selected files only): `https://www.googleapis.com/auth/drive.file`
- Gmail (read-only): `https://www.googleapis.com/auth/gmail.readonly`
- Calendar events (read-only): `https://www.googleapis.com/auth/calendar.events.readonly`

### Client-facing promises (shown in UX)
- “We never ask for your password.”
- “We will not send email or edit your files/calendar.”
- “Nothing is shared with your lawyer until you approve.”
- “You can disconnect and revoke access anytime.”

---

## Importing LinkedIn / X / AI Chats (Exports-First)

For sources with limited or gated APIs (LinkedIn, X, many AI chat products), DocketVault uses **exports-first**:

1) Client downloads their export ZIP(s)
2) Uploads them (directly or via Google Drive folder)
3) DocketVault downloads the ZIP from Drive, unpacks it, and parses records
4) Records are normalized into DocketVault’s internal schema and enriched by the multimodal/LLM layers

If an export format is unknown, DocketVault still stores the file securely and flags it as **“Needs Review”** (client can still include it in the Evidence Pack as an attachment).

---

## X‑LLM + LLM Capabilities Included in the MVP (Maximum Differentiation)

> **Principle:** model outputs are **annotations**, not ground truth. Every surfaced claim is **linked to source record IDs** (and for images/video/audio: regions/timestamps).

### 1) Matter-aware categorization + tagging
- Classify records into: Communications, Documents, Financial proofs, Calendar events, Narrative notes, Public posts
- Add: relevance score + suggested tags (e.g., “termination”, “offer”, “rent increase”)

### 2) Timeline extraction + key event summarization (with citations)
- Produce structured events:
  - timestamp, title, actors, confidence
  - citations to underlying record IDs
- Client confirmation step (“Correct / Edit / Remove”) to avoid errors

### 3) Checklist gap detection (LLM-assisted completeness)
- Compare imported evidence to a matter template
- Generate missing-items prompts:
  - “We see a reference to an offer letter but don’t have it.”
  - “We have screenshots but not the underlying thread export.”

### 4) Sensitive content detection + client gating
- Flag likely sensitive items (PII/health/financial identifiers)
- Prompt client before sharing:
  - “This appears sensitive—include/exclude?”

### 5) Attorney-ready Intake Summary drafting (clearly labeled as draft)
- Generate a one-page intake summary:
  - key timeline
  - evidence index highlights
  - unanswered questions
- Labeled as “AI-assisted draft” with citations to source records

### 6) X‑LLM multimodal understanding (images)
**Screenshots / receipts / scans → evidence-ready text + structured claims**
- Extract:
  - document type guess (receipt, chat screenshot, letter, contract, bill)
  - key fields (dates, amounts, identifiers)
  - key quotes
  - **bounding boxes** for each extracted field (for UI highlight)
- Output becomes searchable and contributes to timeline/completeness.

### 7) X‑LLM multimodal understanding (audio)
**Audio notes / voicemails → transcript + event candidates**
- Extract:
  - transcript segments with timestamps
  - named entities + dates mentioned
  - candidate timeline events (with confidence)
- UI links each claim to the audio timestamp for review.

### 8) X‑LLM multimodal understanding (video)
**Short video evidence → scene summary + timestamped “key moments”**
- Extract:
  - overall summary (“what happens”)
  - key moments (“00:12 shows …”) with timestamps
  - any visible text (signs, bills, on-screen messages) when applicable
- UI links each summary item to the timestamp for quick verification.

---

## Core Product Screens (MVP)

### Client
1) **Connect Google** (Drive/Gmail/Calendar) + **Import Exports**
2) **Matter Intake** (categorized items + timeline)
3) **Evidence Review with Highlights**
   - for images/PDFs: click to see **bounding-box highlights** for extracted fields
   - for audio/video: click to jump to **timestamped moments**
4) **Share Preview**
   - include/exclude categories + items
   - sensitive-item warnings
   - approve + revoke access

### Lawyer
1) **Matter Dashboard**
   - key timeline
   - evidence categories
   - search + filters
   - “Missing Items” checklist
2) **Evidence Viewer**
   - image/PDF viewer with bounding-box highlights
   - audio/video player with timestamped “key moments”
3) **Evidence Pack Export**
   - PDF + CSV + approved JSONL subset

---

## Data Model (High Level)

- `Persona/Client`
- `Matter`
- `Record` (normalized):
  - `id`, `ts`, `source`, `type`, `text`, `tags[]`, `refs[]`, `raw_pointer`
- `Artifact` (blobs like image/pdf/audio/video):
  - `artifact_id`, `mime_type`, `sha256`, `storage_uri`, `source`
- `Extraction` (X‑LLM outputs):
  - `artifact_id`, `extracted_text`, `structured_claims`, `confidence`
  - `regions` (bboxes) and/or `time_offsets` (audio/video)
  - `sensitivity_flags`
- `Annotation` (LLM outputs):
  - `record_id/artifact_id`, `category`, `relevance`, `entities`, `timeline_event_id`
- `Consent`:
  - imports allowed, sharing approvals, revocations
- `AuditLog`:
  - append-only actions (import, view, export, share, revoke)

---

## Security & Trust Features (MVP)

- Read-only OAuth scopes
- Per-matter role-based access (client vs lawyer)
- Signed, expiring download links for Evidence Packs
- Append-only audit log
- “No staff access” demo mode (support does not view content)
- Retention/deletion controls aligned to competition constraints

---

## Why This Wins Track 1 (Memory Infrastructure)

DocketVault directly addresses the track’s core problem: **how data moves between systems securely with user consent intact**—but applies it to a painful, high-value domain (legal).

- **Portable data in** (exports + official connectors)
- **User-controlled permissioning** (approve/exclude/revoke)
- **Multimodal memory → usable evidence** (X‑LLM-style extraction with citations)
- **Interoperable evidence out** (PDF + CSV + JSONL subset)
- **Auditability + trust** (logs, scope transparency)

---

## Demo Script (90 seconds)

1) Client connects Google Drive + imports an “Exports” folder  
2) DocketVault auto-categorizes + produces a key timeline  
3) Open a screenshot/receipt → show **bounding-box highlights** for extracted date/amount  
4) Open an audio note → show transcript + jump-to-timestamp citations  
5) Open a short video → show “key moments” timeline with timestamps  
6) Completeness panel flags missing items  
7) Client excludes one sensitive item, clicks **Approve & Share**  
8) Lawyer opens matter → downloads **Evidence Pack** (PDF + index + approved subset)  
9) Show audit log + revocation button + retention banner

---

## Success Metrics (MVP)

- Time to create an evidence pack: **< 3 minutes** after import
- Reduction in follow-up requests: **fewer missing items** surfaced upfront
- Client trust: **clear share preview + sensitive gating + highlightable citations**
- Lawyer usability: **export pack + searchable categories + timeline**
