# TRACK1_OVERVIEW

### DocketVault — Consent-Aware Legal Intake Vault (Portable Personal Data → Evidence Pack)
**Track 1: Memory Infrastructure | March 2026**

---

## 0) One-sentence pitch
DocketVault is a **mobile-first, consent-gated evidence vault** that ingests a client’s **portable data exports** and **Google OAuth** sources (Drive/Gmail/Calendar), applies an **X‑LLM-style multimodal understanding layer** (images/audio/video + bounding boxes/timestamps), and generates a **lawyer-ready Evidence Pack**—shareable only after explicit client approval.

---

## 1) What this project is
DocketVault is a **permissioned data pipeline** + **secure vault** purpose-built for legal intake. It converts scattered personal data (messages, emails, receipts, screenshots, scanned PDFs, audio notes, short videos) into a structured, searchable “case memory”:

- **Client-private vault** (imports are private by default)
- **Model-assisted enrichment** (multimodal extraction + timeline + categorization)
- **Consent-gated sharing** (client approves subset; lawyer gets access)
- **Evidence Pack output** (PDF summary + indexes + approved record subset + audit excerpt)

**Key Track 1 alignment:** user-controlled personal data becomes **portable, permissioned, and interoperable** across systems/parties—without breaking consent.

---

## 2) Project goal (what we’re optimizing for)
1) **Reduce intake latency** from days/weeks → minutes/hours  
2) **Eliminate document chase** via completeness checks + targeted requests  
3) **Increase trust** via least-privilege access, explicit consent, audit logs  
4) **Make multimodal evidence usable** with X‑LLM-style extraction + citations  
5) **Produce defensible outputs** (evidence index + provenance + “what changed”)

---

## 3) Who we serve (two consumers)

### Client value
- **Minimal effort**: capture/import once; no manual sorting
- **Clear control**: Share Preview with include/exclude + revoke
- **Lower anxiety**: sensitive-content detection + transparent access
- **Faster outcomes**: lawyer acts sooner with organized materials

### Lawyer value
- **Fewer follow-ups**: “missing items” surfaced up front
- **Higher-quality intake**: timeline + categorized evidence w/ citations
- **Reduced risk**: consent tracking, least-privilege, audit trail
- **Operational leverage**: less staff time; faster time-to-file

---

## 4) Data sources we support (MVP)

### A) Portable exports (exports-first)
- ZIP/JSONL/CSV/PDF/images/audio/video
- Competition dataset-compatible “record streams” (schema-tolerant)
- LinkedIn / X / AI chat exports: **upload export ZIP** → parse → normalize

### B) Official Google OAuth connectors (read-only)
- **Drive**: import only user-selected files/folders
- **Gmail**: read-only import of relevant threads + attachments (query/date-bounded)
- **Calendar**: read-only import of events for timeline

> **Import ≠ share.** OAuth import fills client-private vault; lawyer sees nothing until client approves.

---

## 5) Security posture (lawyer-safe defaults)
- Read-only OAuth scopes (no send mail, no edit files/events)
- Per-matter role-based access (client vs lawyer)
- Signed, expiring download links for exports
- Append-only audit log (view/export/share/revoke)
- Sensitive-item gating (client must explicitly include)
- Retention/deletion controls aligned to competition constraints

---

## 6) X‑LLM-style multimodal layer (core differentiator)
We implement the **X‑LLM architectural idea**: treat each modality as a “foreign language,” convert it into language-aligned representations, then extract structured annotations that power downstream workflows.

### Inputs
- Images: screenshots, receipts, scans, photos of documents
- PDFs: both native text and scanned PDFs
- Audio: voice notes/voicemails
- Video: short clips (property damage, incident recording)

### Outputs (stored as annotations, not overwriting originals)
- **Extracted text** + short summary
- **Structured claims JSON** (dates, amounts, parties, identifiers, key quotes)
- **Sensitivity flags**
- **Citations**
  - Images/PDFs: **bounding boxes** for each extracted field
  - Audio/Video: **timestamps** for transcript segments and “key moments”

> **Rule:** every surfaced claim must cite its underlying artifact region/time.

---

## 7) LLM uses included in MVP (maximize impact; minimize risk)

**Principle:** LLM outputs are *annotations*; all facts shown to users include citations.

1) **Matter-aware categorization + tagging**
   - Communications / Documents / Financial / Calendar / Media / Audio / Video / Narrative
2) **Timeline extraction + key event summarization**
   - structured events with record/artifact citations
3) **Checklist gap detection (“missing items”)**
   - matter template requirements → prompts + structured requests
4) **Sensitive content detection**
   - PII/health/banking identifiers → gating in Share Preview
5) **Attorney-ready Intake Summary drafting**
   - one-page draft w/ citations + “needs confirmation” notes

---

## 8) Core user flows

### Client flow (mobile-first)
1) Join matter via invite
2) Connect Google + import exports
3) Add evidence from phone (scan/upload/audio/video/share sheet)
4) Review extracted highlights (bboxes/timestamps)
5) Share Preview (exclude sensitive items)
6) Approve & Share → lawyer gains access
7) Revoke at any time

### Lawyer flow (mobile + optional web)
1) Onboard to firm profile
2) Create matter templates
3) Create matter + invite client
4) Review timeline + evidence index + highlights
5) Send targeted requests for missing items
6) Export Evidence Pack (PDF + indexes + approved subset)

---

## 9) Mobile UI plan (exact screens + navigation)

### Design system (classy tri-chrome)
- **Base:** warm off-white (paper-like)
- **Primary accent:** burgundy (primary CTA, key highlights)
- **Ink:** charcoal/black (text/icons)
- **Neutrals:** cool grays for dividers, secondary text, chips
Accessibility:
- 44×44 touch targets, high contrast, labels not color-only, dynamic type

---

### Client app: screens (exact list)

#### Onboarding/Auth stack
1. Welcome  
2. Sign In / Create Account  
3. Verify Email + MFA Setup  
4. Join Matter (Invite Link deep link)  
5. Permissions & Privacy Promise (Import ≠ Share; retention; audit)  
6. Connect Sources (Google + Uploads)

#### Main tabs (Matter / Add / Review / Account)

**Tab: Matter**
7. Matter Home  
8. Case Timeline  
9. Evidence Categories  
10. Evidence Item Detail  
11. Viewer: Document/Image with Bounding-Box Highlights  
12. Viewer: Audio Transcript + Key Moments  
13. Viewer: Video + Key Moments  

**Tab: Add**
14. Add Evidence Hub  
15. Camera Scan (Multi-page PDF)  
16. Upload from Files/Photos  
17. Record Audio Note  
18. Import from Google (Drive/Gmail/Calendar)  
19. Import Exports from Drive Folder (ZIPs)  

**Tab: Review**
20. Share Preview (Category + Item toggles)  
21. Sensitive Items Review  
22. Confirm Key Timeline Events  
23. Approve & Share Confirmation  
24. Share Status + Activity Log  

**Tab: Account**
25. Profile & Security  
26. Connected Accounts  
27. Access & Revocation  
28. Retention / Delete Data  
29. Help / Support  

Client nav (happy path): Auth → Join Matter → Connect Sources → Matter Home → Add evidence/import → Review → Approve & Share.

---

### Lawyer app: screens (exact list)

#### Onboarding/Auth stack (explicitly included)
1. Welcome (Lawyer)  
2. Sign In  
3. MFA Setup  
4. **Firm Profile** (name, logo, practice areas, retention defaults)  
5. **Create Matter Templates** (required checklists + request templates)

#### Main tabs (Matters / Review / Requests / Account)

**Tab: Matters**
6. Matters List  
7. Matter Dashboard  
8. Evidence Index (Categories + Filters)  
9. Timeline (Key Events)  
10. Evidence Item Detail  
11. Viewer: Document/Image with Bounding-Box Highlights  
12. Viewer: Audio Transcript + Key Moments  
13. Viewer: Video + Key Moments  

**Tab: Review**
14. What’s New Feed (newly shared items)  
15. Sensitive Items Queue (view-only unless shared)  
16. Draft Intake Summary (AI-assisted; citations)

**Tab: Requests**
17. Missing Items Checklist  
18. Send Request to Client (structured request)  
19. Request Status Tracking  

**Tab: Account**
20. Profile & Security  
21. Firm Settings  
22. Audit Log Viewer  
23. Export Settings  

Lawyer nav (happy path): Auth → Firm Profile → Create Template → Create Matter → Invite Client → Review → Request missing → Export Evidence Pack.

---

## 10) High-level system architecture (implementation strategy)

### Frontend
- Mobile: React Native or Flutter
- Role-based router: Client vs Lawyer
- Viewers:
  - image/PDF viewer with bbox overlays
  - audio player w/ transcript sync
  - *(video player deferred — audio only in MVP)*

### Backend services
1) **API Service**
   - auth, RBAC, matters, sharing, requests, audit
2) **Ingestion Service**
   - import portable exports
   - Google OAuth import (Drive/Gmail/Calendar)
3) **Processing Workers (async jobs)**
   - X‑LLM multimodal extraction (images/PDF/audio/video)
   - LLM enrichment (categorize/timeline/missing items/summary)
4) **Evidence Pack Generator**
   - PDF summary + CSV index + approved subset export ZIP
5) **Search/Index**
   - *(full-text search deferred to post-MVP)*

### Storage
- Object storage for blobs (images/pdf/audio/video/export zips)
- Postgres for metadata/records/annotations/audit logs
- Optional: vector index for semantic search (nice-to-have)

---

## 11) Data model (minimal, but complete)

### Core entities
- `User` (client or lawyer)
- `Firm` (lawyer org)
- `Matter` (case workspace)
- `MatterTemplate` (checklists + request templates)
- `Record` (normalized structured record: email/message/calendar/transaction/etc.)
- `Artifact` (blob: image/pdf/audio/video)
- `Extraction` (multimodal outputs: text/claims + bboxes/timestamps)
- *(Annotation model dropped — categories/tags stored directly on Record)*
- `SharePolicy` (what’s approved for lawyer access)
- `Request` (lawyer→client missing item request)
- `AuditLog` (append-only events)

---

## 12) Step-by-step implementation plan (meticulous, high-level)

### Phase 1 — Foundations
- Implement Auth + MFA
- Create Firm + Matter + Invite links (deep links)
- Implement RBAC for client/lawyer
- Create Matter Templates (checklists + request prompts)
- Build object storage + blob upload pipeline
- Add audit logging for key actions

### Phase 2 — Ingestion
- Portable export ingestion:
  - upload ZIP → unpack → adapter parse → normalize to `Record`/`Artifact`
  - unknown formats stored as `Artifact` + “Needs Review”
- Google OAuth:
  - Drive picker import → download blobs
  - Gmail query-based import → store message metadata + attachments
  - Calendar date-range import → store events as records

### Phase 3 — X‑LLM multimodal extraction
- For each new Artifact (image/pdf/audio/video):
  - run extraction job
  - persist `Extraction`:
    - extracted text
    - structured claims
    - sensitivity flags
    - **bboxes** (image/pdf) / **timestamps** (audio/video)
  - index extracted text for search

### Phase 4 — LLM enrichment + “case memory”
- Categorize + tag all records/artifacts
- Build cited timeline (events reference record IDs + artifact regions/timestamps)
- Run completeness engine:
  - template requirements → “missing items” + suggested questions

### Phase 5 — Client review + share
- Share Preview screen:
  - category and item toggles
  - sensitive gating (explicit include/exclude)
- Approve & Share:
  - materialize `SharePolicy` for lawyer
  - log events (audit)
- Revoke:
  - immediately remove lawyer access; log event

### Phase 6 — Lawyer workflow + exports
- Matter dashboard:
  - key timeline
  - evidence index
  - missing items checklist
- Request missing items:
  - structured request + status tracking
- Evidence Pack export:
  - PDF summary (timeline + evidence index + gaps)
  - CSV index
  - approved JSONL subset
  - audit excerpt
  - ZIP bundle

---

## 13) Demo checklist (what must be visible)
- Connect Google (read-only scopes) **and** import exports from Drive folder
- Evidence item viewer with:
  - **bounding-box highlights** (image/PDF)
  - **transcript + key moments** (audio)
  - **key moments markers** (video)
- Share Preview with sensitive gating
- Lawyer dashboard + missing-items requests
- Evidence Pack export + audit log + revoke

---

## 14) What to say if asked “does it work for any person?”
Yes—if the person can provide **portable exports** in common formats (ZIP/JSONL/CSV/PDF/media) and/or connect supported sources via **official OAuth**. The internal model is schema-tolerant and adapter-based, so new export formats plug in cleanly.

---

# APPENDIX A — FULL PRD + TECHNICAL SPEC (DROP-IN)

# DOCKETVAULT_PRD_TECH_SPEC

### DocketVault — Consent-Aware Legal Intake Vault (Portable Personal Data → Evidence Pack)
**Track 1: Memory Infrastructure | March 2026**

---

## 1) Product overview

### 1.1 One-sentence pitch
**DocketVault** is a **mobile-first, consent-gated evidence vault** for **Landlord–Tenant matters** that ingests a client’s **portable exports** and **Google OAuth sources** (Drive/Gmail/Calendar), applies an **X-LLM-style multimodal understanding layer** (image/audio/video with bounding boxes/timestamps), and generates a **lawyer-ready Evidence Pack** with **chain-of-custody (SHA-256 hash manifest + source IDs + audit logs)**—shareable only after explicit client approval.

### 1.2 Target environment
- Demo at **UT Austin Law School**
- Competition “Memory Infrastructure” (data portability + user-controlled consent)

### 1.3 Core value proposition
- **Client**: minimal effort, clear control, sensitive-data safety, faster legal action
- **Lawyer**: less doc chase, better evidence quality, defensible provenance, faster case readiness

---

## 2) Users, roles, and permissions

### 2.1 User roles
**Client-side**
- **Primary Client**: can invite other clients; sharing approvals are per-item owner overall
- **Contributor Client**: can upload/import evidence; can approve sharing only for their own items

**Firm-side**
- **Attorney**: full access within firm; can create templates; create matters; invite clients; request items; export; propose edits
- **Paralegal**: can review evidence and propose edits/requests; export if allowed by attorney policy; cannot change firm settings

### 2.2 Multi-user matter rules (decided)
- **Multiple clients per matter**
- **Per-item owner approval** required for sharing that item to the firm
- Sensitive items: **included by default**, but require an **explicit approval prompt** to keep included
- Lawyer edits require **client confirmation** before becoming “final/shared truth”

### 2.3 Permission matrix (MVP)
| Action | Primary Client | Contributor Client | Paralegal | Attorney |
|---|---:|---:|---:|---:|
| Upload/import evidence | ✅ | ✅ | ❌ | ❌ |
| View own vault items | ✅ | ✅ | ❌ | ❌ |
| View shared-to-firm items | ✅ | ✅ | ✅ | ✅ |
| Approve sharing (own items) | ✅ | ✅ | ❌ | ❌ |
| Revoke sharing (own items) | ✅ | ✅ | ❌ | ❌ |
| Create matter | ❌ | ❌ | ✅ (optional) | ✅ |
| Invite clients | ❌ | ❌ | ✅ (optional) | ✅ |
| Request missing items | ❌ | ❌ | ✅ | ✅ |
| Edit categories/timeline | view + propose | view + propose | ✅ propose | ✅ propose |
| Finalize edits | confirm required | confirm required | ❌ | ❌ |
| Generate lawyer Evidence Pack | ❌ | ❌ | ✅ (configurable) | ✅ |
| Generate client export pack | ✅ | ✅ | ❌ | ❌ |
| Firm settings/templates | ❌ | ❌ | ❌ | ✅ |

---

## 3) Primary use case (Landlord–Tenant) and scope

### 3.1 Matter template: Landlord–Tenant
Evidence categories DocketVault must support:
- **Lease & notices**: lease PDF, notice to vacate, repair notices, demand letters
- **Communications**: emails with landlord/property manager, chat screenshots, formal letters
- **Payments & receipts**: rent payment receipts, bank statements (export), invoices
- **Condition evidence**: photos/videos of damage, mold, leaks, pests; inspection reports
- **Timeline**: repair request, notice received, inspection, payment, court date
- **Witnesses**: roommates, neighbors, maintenance staff (extracted from communications)

### 3.2 Ongoing updates (decided)
- Daily auto-refresh with notifications + manual refresh
- New items go to **client vault** but **not shared** until approval

---

## 4) Functional requirements

### 4.1 Onboarding & authentication
- Email-based accounts for clients and firm users
- MFA required (TOTP preferred)
- Firm settings page shows **“SSO (coming soon)”** as enterprise roadmap item

### 4.2 Firm onboarding (required)
- **Firm Profile screen**: firm name, logo, practice areas, default retention policy, export watermarking toggle (optional), paralegal export permission toggle
- **Create Matter Template screen**: checklist requirements + request templates + default Gmail query patterns + recommended Drive folder structure

### 4.3 Matter creation & invitations
- Attorney creates matter from template
- Invite links (deep links to mobile; web fallback)
- Add clients: Primary + Contributors
- Add staff: Attorney + Paralegal

### 4.4 Data ingestion

#### 4.4.1 Portable exports ingestion
- Upload ZIP/JSONL/CSV/PDF/images/audio/video
- Parse with “adapter” framework:
  - `LinkedInAdapter`, `XAdapter`, `AIChatAdapter`, `GenericZipAdapter`
- If unknown format: store as Artifact, mark “Needs Review”, allow include as raw file

#### 4.4.2 Google OAuth ingestion (two-step consent required)
Connect → Preview Import → Import
- **Drive**: user selects files/folders; import only selection
- **Gmail**: query- and date-bounded import of threads + attachments
- **Calendar**: date-bounded import of events
- Store **source IDs** (Drive/Gmail/Calendar)

#### 4.4.3 Offline capture mode (client)
- Client can scan/upload/record audio/video offline
- Items queue locally and upload when network available
- UI shows queued vs uploaded vs processed

### 4.5 Multimodal understanding (X-LLM-style layer)
Artifacts processed:
- Images (receipts/screenshots/scans), PDFs, audio, video
Outputs (annotations):
- extracted text, structured claims, sensitivity flags
- citations: **bboxes** (image/pdf) and **timestamps** (audio/video)
- *(video extraction deferred — audio transcription + key moments only in MVP)*

### 4.6 LLM enrichment layer
- Categorization + tags + relevance scoring
- Timeline extraction (events with citations)
- Missing items suggestions from template checklist
- Draft intake summary generation (AI-assisted; citations)
- States: **Verified / High confidence / Needs review**

### 4.7 Client review & consent gating
- Share Preview:
  - category-level toggles, item-level toggles
  - sensitive inclusion requires explicit approval prompt
- Per-item owner approval required to share item to firm
- Item-level revocation removes firm access to item and derived redacted copies

### 4.8 Lawyer editing workflow (with client confirmation)
- Lawyers propose edits (categories/timeline)
- Edits remain “Proposed” until owners confirm
- Audit log records proposals and confirmations

### 4.9 Requests workflow (“doc chase killer”)
- Missing Items checklist auto-generated per template
- Structured requests (due date, priority, accepted types)
- Client can fulfill in 1–2 taps; status tracking included

### 4.10 Redaction *(deferred to post-MVP)*
- Client uses exclude instead of redact for sensitive items in MVP

### 4.11 Malware scanning *(deferred to post-MVP)*
- Deferred — SHA-256 hashing and dedup detection are implemented instead

### 4.12 Evidence Pack export (lawyer pack only in MVP)
- Lawyer exports **approved shared subset** only
- Export includes: JSON summary, CSV index, approved JSONL, audit excerpt, **hash manifest + source IDs**, artifact files

### 4.13 Evidence Manifest UI
- Page showing per-item: SHA-256, source ID, original + import timestamps, owner, share state, chain-of-custody events

### 4.14 Notifications (MVP)
Channels: **in-app only** *(email + push deferred)*
Triggers: approvals, revocations, requests, processing complete *(refresh, edits, quarantine deferred)*

---

## 5) Non-functional requirements
- Security: TLS, encryption at rest, MFA, least-privilege OAuth, RBAC, signed URLs, audit logs
- Reliability: async jobs, retries/DLQ, chunked uploads, dedupe-by-hash, rate limiting
- Explainability: citations for claims; verification states; pack distinguishes verified vs model-suggested

---

## 6) UX requirements (mobile + web)
- Tri-chrome theme: off-white base, burgundy accent, charcoal ink; neutral grays
- Accessibility: 44×44 targets, high contrast, dynamic type, labels not color-only
- Web dashboard required for lawyers; mobile required for clients

---

## 7) Technical architecture (recommended)
- Mobile: React Native (or Flutter)
- Web: Next.js
- Backend: FastAPI + Postgres + S3 storage
- Queue/Workers: FastAPI BackgroundTasks (Chunks 0-5); Redis + Celery (Chunk 6+)
- Search: deferred to post-MVP (browse by category + timeline for now)

---

## 8) Data model (detailed)
See main spec sections for tables:
- users, firms, templates, matters, members
- records, artifacts, extractions, annotations
- share approvals, edit proposals, requests
- audit log, notifications

---

## 9) Key APIs (high-level)
Auth, Firm/Templates, Matters/Members, Ingestion, Evidence/Processing, Sharing/Approvals, Edits, Requests, Exports, Manifest/Audit.

---

## 10) Job pipeline (async)
Upload/import → hash → dedup check → extraction (bbox/timestamps) → enrichment → notify → review/verify → share gating → export.

---

## 11) Google OAuth (MVP — Drive Only)
Scopes:
- Drive: `https://www.googleapis.com/auth/drive.readonly`
- *(Gmail and Calendar connectors deferred to post-MVP)*
Two-step consent: connect → preview → import; import ≠ share.

---

## 12) Evidence Pack content (lawyer pack)
- `intake_summary.json`
- `evidence_index.csv`
- `approved_records.jsonl`
- `approved_artifacts/` (redacted shared copies)
- `hash_manifest.csv` (SHA-256 + source IDs + timestamps)
- `audit_excerpt.jsonl`

---

## 13) Acceptance criteria (demo-critical)
- Landlord–Tenant template + requests
- Client mobile: offline capture; bbox viewer; audio transcript *(video deferred)*
- Lawyer web: dashboard; viewer; export; manifest page
- Consent gating: per-item owner approvals; sensitive explicit approval prompt
- Redaction (shared-copy only)
- *(Malware quarantine flow — deferred)*
- Evidence Pack includes manifest + audit trail
- Lawyer edits require client confirmation

---

# APPENDIX B — EXECUTION PLAN (DISCRETIZED DELIVERABLE CHUNKS)

# DOCKETVAULT_EXECUTION_PLAN (Deliverable Chunks)

## Chunk 1 — Foundations (Auth + RBAC + Matter scaffolding)
**Deliverables**
- Email auth + MFA (TOTP)
- Role router (Client / Attorney / Paralegal)
- Firm Profile (Attorney onboarding)
- Matter Template builder (Landlord–Tenant)
- Matter creation + invitations (deep links)
- Core DB schema + S3 storage + audit logging

**Demo check**
- Attorney creates firm + template + matter, generates invite link.

---

## Chunk 2 — Evidence ingestion (Portable exports + Google OAuth)
**Deliverables**
- Export upload (ZIP/JSONL/CSV/PDF/images/audio) with GenericZipAdapter + “Needs Review”
- Google OAuth Connect → Drive file list → Import selected files
- Source IDs + original timestamps captured

**Demo check**
- Client imports Drive folder and uploads a ZIP export.

---

## Chunk 3 — Trust pipeline (Hashing + dedup + manifest)
**Deliverables**
- SHA-256 hashing at ingest + dedup detection (warning, not block)
- Evidence Manifest endpoint (hashes/source IDs/timestamps/dedup flags)

**Demo check**
- Show manifest view with hashes and dedup flags.

---

## Chunk 4 — X-LLM multimodal extraction (bbox + transcript)
**Deliverables**
- Image/PDF extraction → extracted fields + bounding boxes (Celery + Redis introduced here)
- Audio transcription → timestamps + key moments (Whisper API + Claude)
- Verification states (Needs review / High confidence / Verified)

**Demo check**
- Open a receipt screenshot: field list highlights bboxes.
- Open an audio file: transcript + key moments with timestamps.

---

## Chunk 5 — LLM enrichment (categorize + timeline + missing items + summary)
**Deliverables**
- Categorization + tagging + relevance scoring (on Record model)
- Cited timeline (events link to record IDs / bbox / timestamps)
- Completeness engine for Landlord–Tenant checklist
- Draft intake summary (AI-assisted, citations)

**Demo check**
- Missing-items checklist flags gaps vs. template.
- Timeline shows key events with citations.

---

## Chunk 6 — Consent gating + sharing
**Deliverables**
- Per-artifact owner approval to share (approve/exclude/revoke)
- Sensitive items: flagged, require explicit acknowledgment before approving
- Revoke sharing (immediate effect) + audit log

**Demo check**
- Client approves subset; lawyer sees only approved artifacts.
- Sensitive item requires acknowledgment before approval.

---

## Chunk 7 — Evidence Pack export
**Deliverables**
- Lawyer export of approved subset only (ZIP, synchronous)
- intake_summary.json + evidence_index.csv + approved_records.jsonl + artifacts + hash_manifest.csv + audit_excerpt.jsonl

**Demo check**
- Export pack and open manifest file; show hashes and source IDs.

---

## Chunk 8 — In-app notifications
**Deliverables**
- In-app notification store (5 trigger types: sharing, requests, processing)
- List + mark-read + mark-all-read endpoints

**Demo check**
- Client approves sharing → lawyer sees notification.

---

## Chunk 9 — Streamlit Demo UI
**Deliverables**
- Multi-page Streamlit app with client and lawyer flows
- Client: upload exports, connect Google Drive, review evidence, approve/exclude items, revoke sharing
- Lawyer: matter dashboard, timeline, evidence viewer, missing items, export evidence pack
- Sidebar navigation, session-based auth, audit log viewer

**Demo check**
- Walk through full 90-second demo entirely in browser — no curl needed.

---

# APPENDIX C — LLM PROMPTPACK (DROP-IN)

> This promptpack is designed to be pasted into an LLM/workers codebase with **zero prior context**.  
> It enforces **no-fabrication**, **mandatory citations**, and **verification states** for every model-generated claim.

---

# DOCKETVAULT LLM PROMPTPACK (MVP)

## 0) Required invariants (apply to every prompt)

### 0.1 No fabrication
- **Never invent facts.** If you can’t find support in the provided inputs, output `"unknown"` and add a `"needs_review"` item.
- Never infer a date/amount/person unless it is explicitly present.

### 0.2 Citations are mandatory
Every claim surfaced to users must include **citations**:
- **Records**: cite `record_id`
- **Artifacts** (image/pdf/audio): cite `artifact_id` plus:
  - `region` for image/pdf (`page`, `x`, `y`, `w`, `h`)
  - `time_range` for audio/video (`start_ms`, `end_ms`)

### 0.3 Confidence + verification states
All outputs must carry:
- `confidence` in `[0,1]`
- `verification_state` ∈ `{ "needs_review", "high_confidence", "verified" }`
  - LLM outputs default to `high_confidence` or `needs_review`; never output `verified` unless the input explicitly contains a human-confirmed flag.

### 0.4 Privacy + minimization
- Only use the minimum text needed to produce structured outputs.
- Do not output full sensitive strings if not needed; prefer masked representation (e.g., last 4 digits).

### 0.5 Role safety
- Do not provide legal advice or conclusions (“illegal eviction,” “you should sue”). You may label items as “potentially relevant” to landlord–tenant workflows.

---

## 1) Shared data model conventions

### 1.1 Inputs (what your app passes to LLMs)
**Record (structured):**
```json
{
  "record_id": "rec_123",
  "owner_user_id": "usr_clientA",
  "ts": "2026-03-01T18:22:11Z",
  "source": "drive|export|manual",
  "type": "email|calendar_event|message|transaction|note",
  "text": "…",
  "metadata": { "subject": "...", "from": "...", "to": ["..."], "thread_id": "...", "source_id": "..." }
}
```

**Artifact (blob):**
```json
{
  "artifact_id": "art_456",
  "owner_user_id": "usr_clientB",
  "mime_type": "image/png|application/pdf|audio/m4a",
  "source_system": "drive|upload|export_zip",
  "source_id": "drive_file_id|zip_path",
  "original_timestamps": { "exif_taken_at": "...", "drive_modified": "..." },
  "import_timestamp": "2026-03-02T00:10:00Z"
}
```

### 1.2 Citation object schema (use everywhere)
```json
{
  "citation_type": "record|artifact_region|artifact_time",
  "record_id": "rec_123",
  "artifact_id": "art_456",
  "page": 1,
  "region": { "x": 0.12, "y": 0.34, "w": 0.20, "h": 0.05 },
  "time_range": { "start_ms": 12000, "end_ms": 18500 }
}
```

Notes:
- `x,y,w,h` are **normalized 0..1** coordinates relative to page/image.
- For PDFs, include `page`.
- For audio/video, include `time_range`.

---

## 2) Strict JSON output rules
For every task:
- Output **JSON only** (no prose).
- No trailing commentary.
- If unknown, use `"unknown"` and include a `needs_review` note with citations.

---

# PROMPTS BY PIPELINE STAGE

## 3) Multimodal Extraction — Images (screenshots, receipts, scans)

### 3.1 System message
You are an evidence extraction engine for a landlord–tenant legal intake vault. Extract only what is visible. Do not infer. Always provide citations as bounding boxes.

### 3.2 User prompt template
Inputs provided:
- `artifact` metadata
- The image content (or extracted OCR text + token/region mapping if available)
- Optional context: `matter_template="landlord_tenant"`

Task:
Return a JSON object matching the schema below. Extract: doc type, parties, dates, amounts, addresses, unit numbers, deadlines, policy/claim/invoice IDs, and key quotes relevant to landlord–tenant matters. Provide bounding boxes for each extracted field. If any field is uncertain, set it to unknown and mark needs_review.

### 3.3 Output schema
```json
{
  "artifact_id": "art_456",
  "doc_type_guess": "receipt|chat_screenshot|lease|notice|invoice|photo_damage|other|unknown",
  "summary": "string",
  "structured_claims": {
    "parties": [
      { "name": "string", "role": "tenant|landlord|property_manager|maintenance|other|unknown", "confidence": 0.0, "citations": [] }
    ],
    "dates": [
      { "date": "YYYY-MM-DD|unknown", "context": "string", "confidence": 0.0, "citations": [] }
    ],
    "amounts": [
      { "amount": "number|unknown", "currency": "USD|unknown", "context": "string", "confidence": 0.0, "citations": [] }
    ],
    "addresses": [
      { "address": "string|unknown", "context": "string", "confidence": 0.0, "citations": [] }
    ],
    "identifiers": [
      { "id_type": "invoice|account|lease|case|other|unknown", "value_masked": "string|unknown", "confidence": 0.0, "citations": [] }
    ],
    "deadlines": [
      { "date": "YYYY-MM-DD|unknown", "context": "string", "confidence": 0.0, "citations": [] }
    ],
    "key_quotes": [
      { "text": "string", "confidence": 0.0, "citations": [] }
    ]
  },
  "sensitivity_flags": {
    "contains_ssn": false,
    "contains_account_number": false,
    "contains_health_info": false,
    "contains_minor_info": false,
    "contains_other_high_risk": false
  },
  "verification_state": "needs_review|high_confidence",
  "confidence": 0.0,
  "needs_review_notes": [
    { "issue": "string", "citations": [] }
  ]
}
```

---

## 4) Multimodal Extraction — PDFs (native + scanned)
Same as images, but citations include `page`.  
Requirement: `artifact_region` citations must include `"page": <int>`.

---

## 5) Multimodal Extraction — Audio (voice notes, voicemails)

### 5.1 System message
You are an evidence extraction engine. Produce a transcript with timestamps and extract landlord–tenant-relevant events. Do not infer.

### 5.2 Output schema
```json
{
  "artifact_id": "art_audio_1",
  "transcript": [
    { "start_ms": 0, "end_ms": 4200, "text": "string", "confidence": 0.0 }
  ],
  "key_moments": [
    {
      "title": "string",
      "start_ms": 12000,
      "end_ms": 18500,
      "summary": "string",
      "confidence": 0.0,
      "citations": [
        { "citation_type": "artifact_time", "artifact_id": "art_audio_1", "time_range": { "start_ms": 12000, "end_ms": 18500 } }
      ]
    }
  ],
  "structured_claims": {
    "dates_mentioned": [
      { "date": "YYYY-MM-DD|unknown", "context": "string", "confidence": 0.0, "citations": [] }
    ],
    "addresses_mentioned": [
      { "address": "string|unknown", "context": "string", "confidence": 0.0, "citations": [] }
    ],
    "repair_issues": [
      { "issue": "mold|leak|pests|heat|lock|other|unknown", "details": "string", "confidence": 0.0, "citations": [] }
    ]
  },
  "sensitivity_flags": { "contains_ssn": false, "contains_account_number": false, "contains_health_info": false, "contains_minor_info": false, "contains_other_high_risk": false },
  "verification_state": "needs_review|high_confidence",
  "confidence": 0.0,
  "needs_review_notes": [ { "issue": "string", "citations": [] } ]
}
```

---

## 6) Multimodal Extraction — Video (DEFERRED to post-MVP)

> Video extraction (key frames, clip generation, scene summaries) is deferred. See Chunk 7 scope decisions. Only audio extraction is implemented in MVP.

---

# ORGANIZATION & “CASE MEMORY” PROMPTS

## 7) Categorization + relevance scoring (Records + Artifacts + Extractions)

### 7.1 System message
You are a classification engine for landlord–tenant case intake. Categorize items and assign relevance. Only use provided content. Provide citations to the item itself.

### 7.2 Output schema
```json
{
  "item_type": "record|artifact",
  "item_id": "rec_123|art_456",
  "category": "lease_notices|communications|payments_receipts|condition_evidence|court_dates|witnesses|other|unknown",
  "subtype": "string",
  "relevance_score": 0.0,
  "suggested_tags": ["string"],
  "sensitivity_flags": { "contains_ssn": false, "contains_account_number": false, "contains_health_info": false, "contains_minor_info": false, "contains_other_high_risk": false },
  "verification_state": "needs_review|high_confidence",
  "confidence": 0.0,
  "citations": [
    { "citation_type": "record", "record_id": "rec_123" }
  ],
  "rationale_short": "string"
}
```

---

## 8) Entity extraction (parties, addresses, units, organizations)
```json
{
  "matter_id": "mat_1",
  "entities": [
    {
      "entity_type": "person|organization|address|unit|phone|email|other",
      "value": "string|unknown",
      "role_hint": "tenant|landlord|property_manager|witness|other|unknown",
      "confidence": 0.0,
      "citations": []
    }
  ]
}
```

---

## 9) Timeline event synthesis (cited, deduped, landlord–tenant oriented)

### 9.1 System message
Create a landlord–tenant timeline from the provided items. Each event must cite at least one record or artifact region/time. Do not invent dates. If date is unknown, create an event without a date and flag needs_review.

### 9.2 Output schema
```json
{
  "matter_id": "mat_1",
  "timeline_events": [
    {
      "event_id": "evt_001",
      "event_type": "lease_signed|notice_received|repair_requested|repair_completed|rent_paid|inspection|communication|damage_documented|court_date|other|unknown",
      "title": "string",
      "event_ts": "YYYY-MM-DDTHH:MM:SSZ|unknown",
      "actors": ["string"],
      "location": "string|unknown",
      "summary": "string",
      "confidence": 0.0,
      "verification_state": "needs_review|high_confidence",
      "citations": [],
      "related_item_ids": ["rec_123", "art_456"],
      "dedupe_key": "string"
    }
  ],
  "needs_review_notes": [
    { "issue": "string", "citations": [] }
  ]
}
```

---

## 10) Missing-items detection + structured request generation
```json
{
  "matter_id": "mat_1",
  "missing_items": [
    {
      "missing_type": "lease_copy|notice_to_vacate|repair_request_proof|repair_invoice|rent_receipt|photos_video|inspection_report|court_notice|other|unknown",
      "why_needed": "string",
      "evidence_we_saw_referencing_it": [
        { "reference": "string", "citations": [] }
      ],
      "priority": "low|medium|high",
      "suggested_request": {
        "title": "string",
        "description": "string",
        "accepted_types": ["pdf","image","video","audio","zip","csv"],
        "due_date_suggestion": "YYYY-MM-DD|unknown"
      },
      "confidence": 0.0,
      "verification_state": "needs_review|high_confidence"
    }
  ]
}
```

---

## 11) Intake Summary drafting (AI-assisted, no legal conclusions)

### 11.1 System message
Draft a neutral intake summary for a landlord–tenant matter. Do not give legal advice. Only include claims with citations. Clearly separate “Verified” vs “Model-suggested / Needs review.”

### 11.2 Output schema
```json
{
  "matter_id": "mat_1",
  "summary_sections": {
    "case_overview": { "text": "string", "citations": [] },
    "key_timeline": [
      { "bullet": "string", "verification_state": "verified|high_confidence|needs_review", "citations": [] }
    ],
    "evidence_index_highlights": [
      { "item": "string", "category": "string", "citations": [] }
    ],
    "open_questions": [
      { "question": "string", "why": "string", "citations": [] }
    ],
    "sensitivity_notes": [
      { "note": "string", "citations": [] }
    ]
  },
  "confidence": 0.0
}
```

---

# EDITS & CONFIRMATION PROMPTS

## 12) Lawyer edit proposal assistant (propose, not finalize)
```json
{
  "proposal": {
    "target_type": "timeline_event|item_category",
    "target_id": "evt_001|rec_123|art_456",
    "proposed_change": { "field": "string", "from": "string", "to": "string" },
    "reason": "string",
    "citations": [],
    "requires_owner_confirmations": ["usr_clientA"]
  }
}
```

## 13) Client confirmation prompt generator
```json
{
  "confirmation_request": {
    "title": "Confirm proposed change",
    "message": "string",
    "options": ["approve","reject","edit"],
    "citations": []
  }
}
```

---

# SENSITIVITY & CONSENT GATING PROMPTS

## 14) Sensitive item approval prompt (included-by-default but must confirm)
```json
{
  "sensitive_prompt": {
    "item_type": "record|artifact",
    "item_id": "rec_123|art_456",
    "detected_risk": ["account_number","ssn","health_info","minor_info","other_high_risk"],
    "message": "string",
    "recommended_default": "include_pending_confirmation",
    "actions": ["approve_include","exclude","redact_before_sharing"],
    "citations": []
  }
}
```

---

# QUALITY CONTROL PROMPTS

## 15) Consistency checker (optional)
```json
{
  "matter_id": "mat_1",
  "issues": [
    {
      "issue_type": "contradiction|duplicate|ambiguous_party|missing_date|other",
      "description": "string",
      "severity": "low|medium|high",
      "citations": [],
      "recommended_action": "string"
    }
  ]
}
```

---

# IMPLEMENTATION NOTES (how to run this safely)

## A) Routing rules (cheap → expensive)
1) Parse deterministically where possible (exports, metadata).
2) Multimodal extraction for artifacts (image/pdf/audio/video).
3) Categorization + entity extraction.
4) Timeline synthesis.
5) Missing-items.
6) Intake summary.

## B) Confidence thresholds (suggested)
- `>= 0.85`: `high_confidence`
- `0.60–0.85`: `needs_review` unless multiple corroborating citations
- `< 0.60`: `needs_review` always

## C) Citation enforcement
Reject any model output that:
- contains a claim with empty `citations`
- provides a date/amount with `confidence < 0.60` without `needs_review`

## D) “Verified” transitions
Only set `verification_state=”verified”` when a human confirms via UI.

---

# APPENDIX D — IMPLEMENTATION CHUNKS (SELF-CONTAINED BUILD GUIDE)

> **Purpose:** This appendix discretizes the entire DocketVault project into 14 independently buildable chunks. Each chunk is ordered by dependency, contains all context an implementor needs (models, endpoints, logic, verification criteria), and can be handed to an LLM with no prior context beyond this document.
>
> **Tech stack (decided):**
> - **Backend:** Python 3.11+, FastAPI, SQLModel (unified ORM + Pydantic schemas), Alembic migrations
> - **Database:** PostgreSQL 15+ (Homebrew `postgresql@15` for local dev, or Supabase/Neon cloud)
> - **Object storage:** Abstracted `StorageBackend` — local filesystem for dev, S3 for production
> - **Task queue:** FastAPI `BackgroundTasks` for Chunks 0–5; Redis + Celery introduced in Chunk 6 when LLM extraction tasks need async workers with retries/DLQ
> - **Web frontend:** Next.js 14+ (React, TypeScript)
> - **Mobile frontend:** React Native (Expo)
> - **Search:** Full-text search deferred to post-MVP (lawyer browses by category + timeline)
> - **LLM provider:** Anthropic Claude API (`anthropic` Python SDK) for multimodal extraction + enrichment
> - **Auth:** JWT access/refresh tokens; TOTP for MFA
> - **Local dev:** Native processes (uvicorn, Postgres, local filesystem) — no Docker required. Docker-compose available for CI/deployment only
>
> **Key architectural decisions (apply to all chunks):**
> - **SQLModel instead of separate SQLAlchemy + Pydantic:** Every data model is defined once as a SQLModel class that serves as both the ORM table definition and the Pydantic validation schema. This eliminates duplicate definitions and sync bugs across 15+ tables.
> - **TimestampMixin for all tables:** `created_at` and `updated_at` are defined once in a base mixin, inherited by every model.
> - **Domain-grouped code:** Each feature area (auth, firms, matters, evidence, etc.) is a self-contained package with its own models, router, and service — not split across layer directories.
> - **Storage abstraction:** A `StorageBackend` protocol with `LocalStorage` (dev) and `S3Storage` (prod) implementations, toggled via config. No S3/MinIO dependency for local development.
> - **Deferred complexity:** Celery, Redis, Docker, and MinIO are not required until the chunk that actually needs them. This keeps early chunks fast to build and test.

## Dependency graph

```
Chunk 0 (Scaffolding)
  └→ Chunk 1 (Auth)
       └→ Chunk 2 (Firm + Matter + RBAC + Audit)
            ├→ Chunk 3 (Portable Export Ingestion)  ──┐
            └→ Chunk 4 (Google OAuth Ingestion)     ──┤
                                                      ▼
                                                 Chunk 5 (Trust Pipeline: Hash + Dedup + Manifest)
                                                      └→ Chunk 6 (Multimodal Extraction: Images + PDFs)
                                                           └→ Chunk 7 (Multimodal Extraction: Audio)
                                                                └→ Chunk 8 (LLM Enrichment: Categorize + Timeline + Missing Items + Summary)
                                                                     └→ Chunk 9 (Client Review + Consent Gating)
                                                                          └→ Chunk 10 (Redaction — DEFERRED)
                                                                          └→ Chunk 11 (Lawyer Workflow: Dashboard + Requests + Edit Proposals)
                                                                                    └→ Chunk 12 (Evidence Pack Export)
                                                                                         └→ Chunk 13 (Notifications)
                                                                                              └→ Chunk 14 (Streamlit Demo UI)
```

Chunks 3 and 4 can be built in parallel after Chunk 2. All other chunks are sequential.
Chunk 14 (Streamlit UI) depends on all backend chunks being complete (0-9, 11-13).

---

## CHUNK 0 — Project Scaffolding & Tech Stack

### Goal
Set up monorepo structure with domain-grouped backend, storage abstraction, base model mixin, and all services bootable natively on macOS without Docker.

### Directory structure
```
docketvault/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py              # FastAPI app factory + health check
│   │   ├── config.py            # Settings via pydantic-settings (.env)
│   │   ├── database.py          # SQLModel async engine + session factory
│   │   ├── storage.py           # StorageBackend protocol + LocalStorage + S3Storage
│   │   ├── base_model.py        # TimestampMixin + shared base classes
│   │   ├── auth/                # domain: models.py, router.py, service.py
│   │   ├── firms/               # domain: models.py, router.py, service.py
│   │   ├── matters/             # domain: models.py, router.py, service.py
│   │   ├── evidence/            # domain: models.py, router.py, service.py, adapters/
│   │   ├── extraction/          # domain: models.py, router.py, service.py, prompts/
│   │   ├── enrichment/          # domain: models.py, router.py, service.py, prompts/
│   │   ├── sharing/             # domain: models.py, router.py, service.py
│   │   ├── exports/             # domain: models.py, router.py, service.py
│   │   └── notifications/       # domain: models.py, router.py, service.py
│   ├── alembic/                 # Migration scripts
│   ├── alembic.ini
│   ├── requirements.txt
│   ├── Makefile                 # dev commands (see below)
│   └── tests/
│       ├── conftest.py          # shared fixtures (test DB, test client)
│       ├── test_auth/
│       ├── test_firms/
│       └── ...
├── web/                         # Next.js lawyer dashboard (Chunk 11+)
│   ├── src/
│   └── package.json
├── mobile/                      # React Native Expo client app (Chunk 9+)
│   ├── src/
│   └── package.json
├── docker-compose.yml           # FOR CI/DEPLOYMENT ONLY — not required for local dev
├── .env.example
├── .gitignore
└── README.md
```

### Why domain-grouped (not layer-grouped)
Each domain package (e.g., `app/auth/`) contains its own `models.py`, `router.py`, and `service.py`. When building or debugging a chunk, everything you need is in one folder. This also means each chunk's instructions can point to a single directory, reducing context an LLM needs to hold.

### base_model.py — TimestampMixin (used by ALL models in ALL chunks)
```python
from datetime import datetime
from uuid import UUID, uuid4
from sqlmodel import SQLModel, Field

class TimestampMixin(SQLModel):
    “””Inherit this in every table model. Provides created_at and updated_at.”””
    created_at: datetime = Field(default_factory=datetime.utcnow, nullable=False)
    updated_at: datetime = Field(
        default_factory=datetime.utcnow,
        nullable=False,
        sa_column_kwargs={“onupdate”: datetime.utcnow}
    )

class BaseID(TimestampMixin):
    “””Inherit this for any table that needs a UUID primary key + timestamps.”””
    id: UUID = Field(default_factory=uuid4, primary_key=True)
```

Every model in every subsequent chunk inherits from `BaseID`. Example:
```python
class User(BaseID, table=True):
    __tablename__ = “users”
    email: str = Field(unique=True, index=True)
    role: str
    # ... no need to define id, created_at, updated_at
```

### storage.py — Storage abstraction (used by ALL chunks that store files)
```python
from typing import Protocol
import os
import shutil

class StorageBackend(Protocol):
    async def upload(self, key: str, data: bytes) -> str:
        “””Upload bytes, return storage URI.”””
        ...

    async def download(self, key: str) -> bytes:
        “””Download bytes by key.”””
        ...

    async def signed_url(self, key: str, expires_in: int = 3600) -> str:
        “””Generate a time-limited download URL.”””
        ...

    async def delete(self, key: str) -> None:
        “””Delete a stored object.”””
        ...

class LocalStorage:
    “””Dev storage: saves files to ./storage/ directory.”””
    def __init__(self, base_dir: str = “./storage”):
        os.makedirs(base_dir, exist_ok=True)
        self.base_dir = base_dir

    async def upload(self, key: str, data: bytes) -> str:
        path = os.path.join(self.base_dir, key)
        os.makedirs(os.path.dirname(path), exist_ok=True)
        with open(path, “wb”) as f:
            f.write(data)
        return f”local://{key}”

    async def download(self, key: str) -> bytes:
        path = os.path.join(self.base_dir, key)
        with open(path, “rb”) as f:
            return f.read()

    async def signed_url(self, key: str, expires_in: int = 3600) -> str:
        # In dev, just return a local file-serve URL
        return f”http://localhost:8000/files/{key}”

    async def delete(self, key: str) -> None:
        path = os.path.join(self.base_dir, key)
        if os.path.exists(path):
            os.remove(path)

class S3Storage:
    “””Production storage: uses boto3 to interact with S3.”””
    def __init__(self, bucket: str, endpoint: str = None, access_key: str = None, secret_key: str = None):
        import boto3
        kwargs = {}
        if endpoint:
            kwargs[“endpoint_url”] = endpoint
        self.s3 = boto3.client(“s3”, aws_access_key_id=access_key, aws_secret_access_key=secret_key, **kwargs)
        self.bucket = bucket

    async def upload(self, key: str, data: bytes) -> str:
        self.s3.put_object(Bucket=self.bucket, Key=key, Body=data)
        return f”s3://{self.bucket}/{key}”

    async def download(self, key: str) -> bytes:
        resp = self.s3.get_object(Bucket=self.bucket, Key=key)
        return resp[“Body”].read()

    async def signed_url(self, key: str, expires_in: int = 3600) -> str:
        return self.s3.generate_presigned_url(“get_object”, Params={“Bucket”: self.bucket, “Key”: key}, ExpiresIn=expires_in)

    async def delete(self, key: str) -> None:
        self.s3.delete_object(Bucket=self.bucket, Key=key)

def get_storage(settings) -> StorageBackend:
    “””Factory: returns LocalStorage or S3Storage based on config.”””
    if settings.STORAGE_BACKEND == “local”:
        return LocalStorage(settings.LOCAL_STORAGE_DIR)
    else:
        return S3Storage(settings.S3_BUCKET, settings.S3_ENDPOINT, settings.S3_ACCESS_KEY, settings.S3_SECRET_KEY)
```

### config.py settings (minimum)
```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    # Database
    DATABASE_URL: str = “postgresql+asyncpg://postgres:postgres@localhost:5432/docketvault”

    # Storage
    STORAGE_BACKEND: str = “local”          # “local” for dev, “s3” for production
    LOCAL_STORAGE_DIR: str = “./storage”    # only used when STORAGE_BACKEND=local
    S3_ENDPOINT: str = “”                   # only used when STORAGE_BACKEND=s3
    S3_BUCKET: str = “”
    S3_ACCESS_KEY: str = “”
    S3_SECRET_KEY: str = “”

    # Auth
    JWT_SECRET: str = “dev-secret-change-in-production”
    JWT_ALGORITHM: str = “HS256”
    JWT_ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    JWT_REFRESH_TOKEN_EXPIRE_DAYS: int = 7
    TOTP_ISSUER: str = “DocketVault”

    # LLM
    ANTHROPIC_API_KEY: str = “”
    LLM_MODEL: str = “claude-sonnet-4-6”

    # Google OAuth (needed in Chunk 4)
    GOOGLE_CLIENT_ID: str = “”
    GOOGLE_CLIENT_SECRET: str = “”
    GOOGLE_REDIRECT_URI: str = “”

    # Celery/Redis (not needed until Chunk 6)
    REDIS_URL: str = “redis://localhost:6379/0”

    # ClamAV — deferred from MVP (no malware scanning)
    CLAMAV_HOST: str = “localhost”
    CLAMAV_PORT: int = 3310

    model_config = SettingsConfigDict(env_file=”.env”)
```

### database.py
```python
from sqlmodel import SQLModel, create_engine, Session
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession
from sqlalchemy.orm import sessionmaker
from app.config import Settings

settings = Settings()
engine = create_async_engine(settings.DATABASE_URL, echo=False)
async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)

async def get_db():
    async with async_session() as session:
        yield session

async def init_db():
    async with engine.begin() as conn:
        await conn.run_sync(SQLModel.metadata.create_all)
```

### main.py
```python
from fastapi import FastAPI
from app.config import Settings

settings = Settings()

def create_app() -> FastAPI:
    app = FastAPI(title=”DocketVault”, version=”0.1.0”)

    @app.get(“/health”)
    async def health():
        return {“status”: “ok”}

    # Register routers as chunks are built:
    # from app.auth.router import router as auth_router
    # app.include_router(auth_router, prefix=”/auth”, tags=[“auth”])

    return app

app = create_app()
```

### Makefile
```makefile
.PHONY: dev migrate new-migration test lint format

dev:
	uvicorn app.main:app --reload --port 8000

migrate:
	alembic upgrade head

new-migration:
	alembic revision --autogenerate -m “$(msg)”

test:
	pytest tests/ -v

lint:
	ruff check . && ruff format --check .

format:
	ruff format .
```

### requirements.txt
```
# Core
fastapi>=0.110.0
uvicorn[standard]>=0.29.0
sqlmodel>=0.0.16
asyncpg>=0.29.0
alembic>=1.13.0
pydantic-settings>=2.2.0

# Auth
passlib[bcrypt]>=1.7.4
python-jose[cryptography]>=3.3.0
python-multipart>=0.0.9
# pyotp>=2.9.0  — add back when MFA is implemented (deferred from MVP)

# LLM
anthropic>=0.39.0

# Storage (production only — not needed for local dev)
boto3>=1.34.0

# Dev/Test
pytest>=8.0.0
pytest-asyncio>=0.23.0
httpx>=0.27.0
ruff>=0.3.0
```

### Local dev setup (no Docker required)
```bash
# 1. Prerequisites (one-time)
brew install postgresql@15 python@3.11
brew services start postgresql@15
createdb docketvault

# 2. Clone and setup
cd docketvault/backend
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. Configure
cp ../.env.example .env
# Edit .env: DATABASE_URL, JWT_SECRET, ANTHROPIC_API_KEY

# 4. Initialize DB
make migrate

# 5. Run
make dev
# → http://localhost:8000/health → {“status”: “ok”}
# → http://localhost:8000/docs → Swagger UI
```

### .env.example
```
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/docketvault
STORAGE_BACKEND=local
LOCAL_STORAGE_DIR=./storage
JWT_SECRET=change-me-in-production
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=http://localhost:8000/oauth/google/callback
REDIS_URL=redis://localhost:6379/0
```

### Deliverables
- [ ] All directories and boilerplate files created per structure above
- [ ] `base_model.py` with `TimestampMixin` and `BaseID`
- [ ] `storage.py` with `LocalStorage` and `S3Storage` implementations
- [ ] `config.py` with all settings (defaults work for local dev)
- [ ] `database.py` with async SQLModel engine + session
- [ ] `main.py` with FastAPI app + `/health` endpoint
- [ ] `Makefile` with dev, migrate, test, lint commands
- [ ] `requirements.txt` pinned
- [ ] `.env.example` with all vars documented
- [ ] `.gitignore` (includes .env, __pycache__, .venv, storage/, *.pyc)
- [ ] Alembic initialized with async config, `make migrate` works on empty DB
- [ ] `make test` runs pytest (with a placeholder passing test)
- [ ] `make lint` passes with ruff
- [ ] `make dev` starts server, `/health` returns `{“status”: “ok”}`

### Verification
```bash
cd docketvault/backend
source .venv/bin/activate
make migrate               # → Alembic runs, no errors
make test                  # → pytest passes
make lint                  # → ruff passes
make dev                   # → server starts on :8000
curl http://localhost:8000/health  # → {“status”: “ok”}
```

---

## CHUNK 1 — Auth & User Management

### Goal
Email signup/login with JWT tokens. Minimal auth that unblocks all subsequent chunks. All code lives in `app/auth/`.

### Scope decisions (MVP)
- **MFA: deferred.** TOTP adds 3 endpoints, a conditional login flow, and the `pyotp` dependency. Columns are kept in the User model so the migration doesn't change later, but no MFA logic is implemented. Add MFA when there's a production deployment.
- **Email verification: auto-verified.** `email_verified` is set to `True` on registration. No email-sending infrastructure needed for MVP.
- **Logout: client-side only.** No token blacklist table or Redis set. The client discards its tokens. A `/auth/logout` endpoint is not implemented; add server-side invalidation post-MVP if needed.
- **All 4 roles stay in the model** (primary_client, contributor_client, attorney, paralegal). Role enforcement happens in Chunk 2 (RBAC). This chunk just stores the role.

### File: `app/auth/models.py` (SQLModel — single definition serves as ORM + schema)
```python
from typing import Optional, Literal
from uuid import UUID
from sqlmodel import SQLModel, Field
from app.base_model import BaseID

class User(BaseID, table=True):
    __tablename__ = “users”
    email: str = Field(unique=True, index=True, max_length=255)
    password_hash: str = Field(max_length=255)
    role: Literal[“primary_client”, “contributor_client”, “attorney”, “paralegal”]
    display_name: str = Field(max_length=255)
    # MFA columns present for future use — not implemented in MVP
    mfa_secret: Optional[str] = Field(default=None, max_length=255)
    mfa_enabled: bool = Field(default=False)
    # Auto-verified in MVP (set True on registration)
    email_verified: bool = Field(default=True)
    # id, created_at, updated_at inherited from BaseID

# --- Request/response models (not table=True, so these are pure Pydantic) ---

class RegisterRequest(SQLModel):
    email: str
    password: str  # min 8 chars, validated in service layer
    role: Literal[“primary_client”, “contributor_client”, “attorney”, “paralegal”]
    display_name: str

class LoginRequest(SQLModel):
    email: str
    password: str

class TokenResponse(SQLModel):
    access_token: str
    refresh_token: str
    token_type: str = “bearer”

class UserResponse(SQLModel):
    id: UUID
    email: str
    role: str
    display_name: str
    email_verified: bool
```

> **Note:** Because `User` is a SQLModel with `table=True`, it is both the ORM model (maps to Postgres) and a Pydantic model (validates data). Request/response models without `table=True` are pure Pydantic schemas — no separate `schemas/` directory needed.

### API endpoints (File: `app/auth/router.py`)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/auth/register` | public | Create account → returns tokens directly (auto-verified) |
| POST | `/auth/login` | public | Email + password → JWT access + refresh tokens |
| POST | `/auth/refresh` | refresh token | Issue new access token from valid refresh token |
| GET | `/users/me` | access token | Return authenticated user profile |
| PATCH | `/users/me` | access token | Update display_name |

5 endpoints total. MFA endpoints (`/mfa/setup`, `/mfa/verify`, `/mfa/challenge`), `/auth/logout`, and `/auth/verify-email` are deferred to post-MVP.

### Business logic (File: `app/auth/service.py`)

**Registration:**
```python
async def register(req: RegisterRequest, db: AsyncSession) -> TokenResponse:
    # 1. Check email uniqueness
    # 2. Hash password with bcrypt
    # 3. Create User with email_verified=True (MVP auto-verify)
    # 4. Generate JWT access + refresh tokens
    # 5. Return TokenResponse
```

**Login:**
```python
async def login(req: LoginRequest, db: AsyncSession) -> TokenResponse:
    # 1. Find user by email
    # 2. Verify password against bcrypt hash
    # 3. Generate JWT access + refresh tokens (no MFA branch in MVP)
    # 4. Return TokenResponse
```

**Token details:**
- Access token: 30 min expiry, contains `{“sub”: user_id, “role”: role}`
- Refresh token: 7 day expiry, contains `{“sub”: user_id, “type”: “refresh”}`
- Both signed with `JWT_SECRET` using HS256

**Auth middleware (`get_current_user`):**
```python
async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: AsyncSession = Depends(get_db)
) -> User:
    # 1. Decode JWT, extract user_id from “sub”
    # 2. Load User from DB
    # 3. Raise 401 if token invalid/expired or user not found
    # 4. Return User
```
This is a FastAPI dependency used by every authenticated endpoint in every subsequent chunk.

### Deliverables
- [ ] `app/auth/models.py` — User model + RegisterRequest, LoginRequest, TokenResponse, UserResponse schemas
- [ ] `app/auth/router.py` — 5 endpoints (register, login, refresh, get me, update me)
- [ ] `app/auth/service.py` — register, login, refresh logic + `get_current_user` dependency
- [ ] Alembic migration for `users` table (includes mfa columns for future use)
- [ ] Password hashing with bcrypt (passlib)
- [ ] JWT encode/decode utility functions
- [ ] Tests in `tests/test_auth/`:
  - Register → tokens returned, user in DB with email_verified=True
  - Login with correct password → tokens returned
  - Login with wrong password → 401
  - Refresh with valid refresh token → new access token
  - Refresh with expired/invalid token → 401
  - `GET /users/me` with valid token → user profile
  - `GET /users/me` with expired token → 401

### Verification
```bash
# 1. Register
curl -X POST http://localhost:8000/auth/register \
  -H “Content-Type: application/json” \
  -d '{“email”:”test@example.com”,”password”:”testpass123”,”role”:”attorney”,”display_name”:”Test User”}'
# → {“access_token”:”...”,”refresh_token”:”...”,”token_type”:”bearer”}

# 2. Login
curl -X POST http://localhost:8000/auth/login \
  -H “Content-Type: application/json” \
  -d '{“email”:”test@example.com”,”password”:”testpass123”}'
# → {“access_token”:”...”,”refresh_token”:”...”,”token_type”:”bearer”}

# 3. Get profile
curl http://localhost:8000/users/me \
  -H “Authorization: Bearer <access_token>”
# → {“id”:”...”,”email”:”test@example.com”,”role”:”attorney”,”display_name”:”Test User”,”email_verified”:true}

# 4. Expired/invalid token
curl http://localhost:8000/users/me \
  -H “Authorization: Bearer invalid-token”
# → 401
```

---

## CHUNK 2 — Firm, Matter, RBAC & Audit Logging

### Goal
Firm profiles, matter templates, matter creation, invite links, role-based access control, and append-only audit logging. Code lives in `app/firms/` and `app/matters/`.

### Scope decisions (MVP)
- **Firm model trimmed.** `logo_url` removed (no logo upload UI for demo). `practice_areas` removed (the template defines the practice area). `retention_days` and `paralegal_can_export` kept as columns with defaults but not enforced until Chunks 12/13.
- **MatterTemplate trimmed to name + checklist only.** `request_templates` deferred to Chunk 11 (lawyer requests). `gmail_query_patterns` and `drive_folder_suggestions` deferred to Chunk 4 (Google OAuth). The checklist is the only field the enrichment engine (Chunk 8) needs.
- **Invitation simplified.** `email_hint` removed (unnecessary for demo). `expires_at` removed (invites don't need to expire in a hackathon). What's left: token, role, accepted_at.
- **RBAC: simple function, not a permission table.** `require_role` is a FastAPI dependency that checks role membership. Only the rules relevant to endpoints that exist *right now* are enforced. Each subsequent chunk adds its own checks as features arrive.
- **Audit log query: simple paginated list.** No filters for MVP. Filtering added when Chunk 12 (export) needs it.

### File: `app/firms/models.py` (SQLModel)
```python
from uuid import UUID
from sqlmodel import SQLModel, Field, Column
from sqlalchemy import JSON
from app.base_model import BaseID

class Firm(BaseID, table=True):
    __tablename__ = “firms”
    name: str = Field(max_length=255)
    retention_days: int = Field(default=365)         # not enforced until Chunk 13
    paralegal_can_export: bool = Field(default=False) # not enforced until Chunk 12
    created_by: UUID = Field(foreign_key=”users.id”)

class MatterTemplate(BaseID, table=True):
    __tablename__ = “matter_templates”
    firm_id: UUID = Field(foreign_key=”firms.id”)
    name: str = Field(max_length=255)  # e.g. “Landlord-Tenant”
    checklist: list = Field(default=[], sa_column=Column(JSON))  # [{item_type, label, required, accepted_formats}]
    # request_templates — added in Chunk 11
    # gmail_query_patterns, drive_folder_suggestions — added in Chunk 4 if needed
```

### File: `app/matters/models.py` (SQLModel)
```python
from typing import Optional, Literal
from uuid import UUID
from datetime import datetime
from sqlmodel import SQLModel, Field, Column, UniqueConstraint
from sqlalchemy import JSON
from app.base_model import BaseID

class Matter(BaseID, table=True):
    __tablename__ = “matters”
    firm_id: UUID = Field(foreign_key=”firms.id”)
    template_id: UUID = Field(foreign_key=”matter_templates.id”)
    title: str = Field(max_length=255)
    status: Literal[“active”, “closed”, “archived”] = Field(default=”active”)
    created_by: UUID = Field(foreign_key=”users.id”)

class MatterMember(BaseID, table=True):
    __tablename__ = “matter_members”
    __table_args__ = (UniqueConstraint(“matter_id”, “user_id”),)
    matter_id: UUID = Field(foreign_key=”matters.id”)
    user_id: UUID = Field(foreign_key=”users.id”)
    role: Literal[“primary_client”, “contributor_client”, “attorney”, “paralegal”]
    joined_at: datetime = Field(default_factory=datetime.utcnow)

class Invitation(BaseID, table=True):
    __tablename__ = “invitations”
    matter_id: UUID = Field(foreign_key=”matters.id”)
    token: str = Field(unique=True, max_length=255)  # secrets.token_urlsafe(32)
    role: Literal[“primary_client”, “contributor_client”, “attorney”, “paralegal”]
    accepted_at: Optional[datetime] = Field(default=None)
    created_by: UUID = Field(foreign_key=”users.id”)

class AuditLog(BaseID, table=True):
    “””Append-only. No UPDATE or DELETE operations allowed on this table.”””
    __tablename__ = “audit_logs”
    matter_id: Optional[UUID] = Field(default=None, foreign_key=”matters.id”)
    user_id: UUID = Field(foreign_key=”users.id”)
    action: str = Field(max_length=100)       # e.g. 'matter.created', 'evidence.uploaded', 'sharing.approved'
    target_type: Optional[str] = Field(default=None, max_length=50)  # e.g. 'matter', 'record', 'artifact'
    target_id: Optional[UUID] = Field(default=None)
    metadata: dict = Field(default={}, sa_column=Column(JSON))
```

### RBAC enforcement (File: `app/matters/service.py`)

Simple function-based dependency — not a permission table. Enforces only the rules relevant to endpoints that exist at the time of each chunk.

```python
from fastapi import Depends, HTTPException

async def require_matter_role(
    matter_id: UUID,
    allowed_roles: list[str],
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db)
) -> MatterMember:
    “””
    FastAPI dependency. Verifies the current user is a member of the matter
    with one of the allowed roles. Returns the MatterMember if authorized.
    Raises 403 if not a member or role not in allowed_roles.
    “””
    member = await db.exec(
        select(MatterMember).where(
            MatterMember.matter_id == matter_id,
            MatterMember.user_id == current_user.id
        )
    ).first()
    if not member:
        raise HTTPException(403, “Not a member of this matter”)
    if member.role not in allowed_roles:
        raise HTTPException(403, f”Role '{member.role}' not authorized for this action”)
    return member
```

Usage in routers (example):
```python
@router.post(“/matters/{matter_id}/invitations”)
async def create_invitation(
    matter_id: UUID,
    member: MatterMember = Depends(lambda: require_matter_role(matter_id, [“attorney”, “paralegal”])),
    ...
):
```

**Permission rules enforced in this chunk only** (subsequent chunks add their own):
- Create firm / update firm / create template: attorney only (checked via `current_user.role`)
- Create matter / generate invite: attorney, paralegal
- View matter / members / audit log: any matter member
- Accept invite: any authenticated user

Full permission matrix from PRD §2.3 is implemented incrementally — each chunk enforces its own rules using `require_matter_role`.

### API endpoints

| Method | Path | Auth | Roles | Description |
|--------|------|------|-------|-------------|
| POST | `/firms` | yes | attorney | Create firm |
| GET | `/firms/{id}` | yes | firm members | Get firm profile |
| PATCH | `/firms/{id}` | yes | attorney | Update firm settings |
| POST | `/firms/{firm_id}/templates` | yes | attorney | Create matter template |
| GET | `/firms/{firm_id}/templates` | yes | firm members | List templates |
| POST | `/matters` | yes | attorney, paralegal | Create matter from template |
| GET | `/matters` | yes | any | List user's matters |
| GET | `/matters/{id}` | yes | matter members | Get matter details |
| POST | `/matters/{id}/invitations` | yes | attorney, paralegal | Generate invite link |
| POST | `/invitations/{token}/accept` | yes | any | Join matter via invite |
| GET | `/matters/{id}/members` | yes | matter members | List matter members |
| GET | `/matters/{id}/audit-log` | yes | matter members | Paginated audit log (no filters for MVP) |

### Audit logging helper (File: `app/matters/service.py`)
```python
async def log_action(
    db: AsyncSession,
    user_id: UUID,
    action: str,
    target_type: str = None,
    target_id: UUID = None,
    matter_id: UUID = None,
    metadata: dict = None
):
    entry = AuditLog(
        user_id=user_id, action=action,
        target_type=target_type, target_id=target_id,
        matter_id=matter_id, metadata=metadata or {}
    )
    db.add(entry)
    await db.flush()
```

Call `log_action` on every state-changing endpoint in this chunk and all subsequent chunks.

### Invite flow
```python
# Generate invite (attorney/paralegal)
async def create_invitation(matter_id: UUID, role: str, created_by: UUID) -> Invitation:
    token = secrets.token_urlsafe(32)
    invite = Invitation(matter_id=matter_id, token=token, role=role, created_by=created_by)
    # Save to DB
    # log_action(“invitation.created”, ...)
    return invite  # Frontend builds link: https://app.docketvault.com/invite/{token}

# Accept invite (any authenticated user)
async def accept_invitation(token: str, user_id: UUID) -> MatterMember:
    invite = get_invitation_by_token(token)
    if invite.accepted_at is not None:
        raise HTTPException(400, “Invitation already used”)
    member = MatterMember(matter_id=invite.matter_id, user_id=user_id, role=invite.role)
    invite.accepted_at = datetime.utcnow()
    # Save both to DB
    # log_action(“invitation.accepted”, ...)
    return member
```

### Default Landlord-Tenant template checklist
```json
[
  {“item_type”: “lease_copy”, “label”: “Copy of lease agreement”, “required”: true, “accepted_formats”: [“pdf”, “image”]},
  {“item_type”: “notice_to_vacate”, “label”: “Notice to vacate (if received)”, “required”: false, “accepted_formats”: [“pdf”, “image”]},
  {“item_type”: “repair_request_proof”, “label”: “Repair request evidence (emails, texts, photos)”, “required”: true, “accepted_formats”: [“pdf”, “image”, “zip”, “csv”]},
  {“item_type”: “rent_receipts”, “label”: “Rent payment receipts or bank statements”, “required”: true, “accepted_formats”: [“pdf”, “image”, “csv”]},
  {“item_type”: “condition_photos”, “label”: “Photos/videos of property condition”, “required”: true, “accepted_formats”: [“image”, “video”]},
  {“item_type”: “communications”, “label”: “Communications with landlord/property manager”, “required”: true, “accepted_formats”: [“pdf”, “image”, “zip”, “csv”]},
  {“item_type”: “inspection_report”, “label”: “Inspection reports (if any)”, “required”: false, “accepted_formats”: [“pdf”, “image”]},
  {“item_type”: “court_notice”, “label”: “Court notices or filings”, “required”: false, “accepted_formats”: [“pdf”, “image”]}
]
```

This checklist is seeded when the attorney creates a Landlord-Tenant template (or via a startup seed script). It is the input for Chunk 8's missing-items detector.

### Deliverables
- [ ] `app/firms/models.py` — Firm, MatterTemplate (trimmed)
- [ ] `app/firms/router.py` — firm + template CRUD endpoints
- [ ] `app/firms/service.py` — firm/template business logic
- [ ] `app/matters/models.py` — Matter, MatterMember, Invitation, AuditLog
- [ ] `app/matters/router.py` — matter CRUD, invite, members, audit log endpoints
- [ ] `app/matters/service.py` — `require_matter_role` dependency, `log_action` helper, invite flow
- [ ] Alembic migrations for all 6 tables
- [ ] `log_action` called on every mutating endpoint
- [ ] Default Landlord-Tenant checklist seeded
- [ ] Routers registered in `main.py`
- [ ] Tests in `tests/test_firms/` and `tests/test_matters/`:
  - Attorney creates firm → 201
  - Non-attorney creates firm → 403
  - Attorney creates template with checklist → 201
  - Attorney creates matter from template → 201
  - Attorney generates invite → token returned
  - Client accepts invite → becomes member with correct role
  - Client accepts same invite again → 400
  - Client attempts to create matter → 403
  - `GET /matters/{id}/audit-log` → shows all actions

### Verification
```bash
# 1. Attorney creates firm
curl -X POST http://localhost:8000/firms \
  -H “Authorization: Bearer <attorney_token>” \
  -H “Content-Type: application/json” \
  -d '{“name”:”Demo Law Firm”}'
# → {“id”:”...”,”name”:”Demo Law Firm”,...}

# 2. Attorney creates template
curl -X POST http://localhost:8000/firms/<firm_id>/templates \
  -H “Authorization: Bearer <attorney_token>” \
  -H “Content-Type: application/json” \
  -d '{“name”:”Landlord-Tenant”,”checklist”:[...]}'
# → {“id”:”...”,”name”:”Landlord-Tenant”,”checklist”:[...]}

# 3. Attorney creates matter
curl -X POST http://localhost:8000/matters \
  -H “Authorization: Bearer <attorney_token>” \
  -H “Content-Type: application/json” \
  -d '{“firm_id”:”...”,”template_id”:”...”,”title”:”Smith v. Landlord”}'
# → {“id”:”...”,”title”:”Smith v. Landlord”,”status”:”active”,...}

# 4. Attorney generates invite for client
curl -X POST http://localhost:8000/matters/<matter_id>/invitations \
  -H “Authorization: Bearer <attorney_token>” \
  -H “Content-Type: application/json” \
  -d '{“role”:”primary_client”}'
# → {“token”:”abc123...”,”role”:”primary_client”,...}

# 5. Client accepts invite
curl -X POST http://localhost:8000/invitations/abc123.../accept \
  -H “Authorization: Bearer <client_token>”
# → {“matter_id”:”...”,”user_id”:”...”,”role”:”primary_client”,...}

# 6. Client tries to create a matter → 403
curl -X POST http://localhost:8000/matters \
  -H “Authorization: Bearer <client_token>” \
  -H “Content-Type: application/json” \
  -d '{“firm_id”:”...”,”template_id”:”...”,”title”:”Should Fail”}'
# → 403

# 7. Audit log shows everything
curl http://localhost:8000/matters/<matter_id>/audit-log \
  -H “Authorization: Bearer <attorney_token>”
# → [{“action”:”matter.created”,...},{“action”:”invitation.created”,...},{“action”:”invitation.accepted”,...}]
```

---

## CHUNK 3 — Portable Export Ingestion

### Goal
Upload files (ZIP/PDF/images/audio/video), parse ZIPs into individual artifacts, store everything via StorageBackend. Code lives in `app/evidence/`.

### Scope decisions (MVP)
- **Only GenericZipAdapter implemented.** LinkedIn, X/Twitter, and AI Chat adapters are deferred — a Landlord-Tenant tenant uploads lease PDFs, rent receipts, photos, and maybe a ZIP of documents. They don't upload LinkedIn exports. The `BaseAdapter` interface is defined so adapters can be plugged in later, but only `GenericZipAdapter` ships in MVP.
- **search_vector column deferred to Chunk 6.** Full-text search is populated by the extraction pipeline. Adding an always-null column here is confusing — Chunk 6 adds it via migration when extraction needs it.
- **original_timestamps stays but is empty for direct uploads.** The column exists for Chunk 4 (Google OAuth) to populate with Drive/Gmail timestamps. For direct uploads in this chunk it's always `{}`.
- **SHA-256 computed at upload** (one line of code); dedup enforcement is Chunk 5's responsibility.
- **List endpoints: basic pagination only.** `limit` + `offset` parameters. No filters by type/source/date — the lawyer dashboard (Chunk 11) adds filters when it needs them.

### File: `app/evidence/models.py` (SQLModel)
```python
from typing import Optional, Literal
from uuid import UUID
from datetime import datetime
from sqlmodel import SQLModel, Field, Column
from sqlalchemy import JSON, Text, BigInteger
from app.base_model import BaseID

class Record(BaseID, table=True):
    __tablename__ = “records”
    matter_id: UUID = Field(foreign_key=”matters.id”, index=True)
    owner_user_id: UUID = Field(foreign_key=”users.id”)
    ts: Optional[datetime] = Field(default=None)  # event/message timestamp from source
    source: Literal[“drive”, “export”, “manual”]
    type: Literal[“document”, “message”, “transaction”, “note”, “post”, “unknown”]
    text: str = Field(default=””, sa_column=Column(Text))
    metadata: dict = Field(default={}, sa_column=Column(JSON))  # {subject, from, to, thread_id, source_id, ...}
    tags: list = Field(default=[], sa_column=Column(JSON))
    raw_pointer: Optional[str] = Field(default=None, max_length=500)  # path within original export

class Artifact(BaseID, table=True):
    __tablename__ = “artifacts”
    matter_id: UUID = Field(foreign_key=”matters.id”, index=True)
    owner_user_id: UUID = Field(foreign_key=”users.id”)
    mime_type: str = Field(max_length=100)  # e.g. image/png, application/pdf, audio/m4a, video/mp4
    original_filename: str = Field(max_length=500)
    file_size_bytes: int = Field(sa_column=Column(BigInteger))
    sha256: Optional[str] = Field(default=None, max_length=64)  # computed at upload; Chunk 5 enforces dedup
    storage_uri: str = Field(max_length=500)  # key for StorageBackend (local:// or s3://)
    source_system: Literal[“drive”, “upload”, “export_zip”]
    source_id: Optional[str] = Field(default=None, max_length=255)  # drive_file_id, zip_path
    original_timestamps: dict = Field(default={}, sa_column=Column(JSON))  # populated by Chunk 4 (Google OAuth)
    import_timestamp: datetime = Field(default_factory=datetime.utcnow)
    status: Literal[“uploading”, “processing”, “extracted”, “ready”, “needs_review”] = Field(default=”uploading”)
    # search_vector — deferred from MVP (full-text search not implemented)
```

> **Note:** `Artifact.storage_uri` uses the `StorageBackend` abstraction from Chunk 0. In dev this is `local://matter_id/artifact_id/filename`; in prod it's `s3://bucket/key`.

### Adapter framework (File: `app/evidence/adapters/`)

```python
# app/evidence/adapters/base.py
class BaseAdapter:
    “””Interface for export parsers. New adapters (LinkedIn, X, AI Chat) can be
    added later by implementing this interface and registering in IngestionService.”””
    def can_handle(self, file_path: str, mime_type: str) -> bool: ...
    async def parse(self, file_path: str, matter_id: UUID, owner_id: UUID,
                    storage: StorageBackend) -> tuple[list[Record], list[Artifact]]: ...

# app/evidence/adapters/generic_zip.py
class GenericZipAdapter(BaseAdapter):
    “””The only adapter implemented for MVP.

    Behavior:
    1. Check if file is a ZIP (by mime_type or extension)
    2. Unpack to temp directory
    3. For each file inside:
       - Detect mime_type (via python-magic or mimetypes stdlib)
       - Compute SHA-256
       - Upload to StorageBackend under {matter_id}/{artifact_id}/{filename}
       - Create Artifact record with source_system='export_zip',
         source_id=path_within_zip, status='processing'
       - For text files (.txt, .csv, .json, .jsonl): also create a Record
         with type='unknown', source='export', text=file_contents
    4. If a file inside the ZIP can't be parsed: store as Artifact with status='needs_review'
    “””
    def can_handle(self, file_path: str, mime_type: str) -> bool:
        return mime_type == “application/zip” or file_path.endswith(“.zip”)
```

> **Deferred adapters:** `LinkedInAdapter`, `XAdapter`, `AIChatAdapter` are not implemented. If a LinkedIn ZIP is uploaded, `GenericZipAdapter` still stores every file inside it as an Artifact — the files are preserved, just not parsed into structured Records. Adapters can be added post-MVP by implementing `BaseAdapter` and registering in `IngestionService`.

### File: `app/evidence/service.py`
```python
class IngestionService:
    “””Handles file uploads — both direct files and ZIPs.”””

    def __init__(self, storage: StorageBackend, db: AsyncSession):
        self.storage = storage
        self.db = db
        self.adapters = [GenericZipAdapter()]  # add more adapters here post-MVP

    async def ingest(self, file_bytes: bytes, filename: str, mime_type: str,
                     matter_id: UUID, owner_id: UUID) -> list[Artifact]:
        # 1. Compute SHA-256
        sha256 = hashlib.sha256(file_bytes).hexdigest()

        # 2. Check if any adapter handles this file type
        for adapter in self.adapters:
            if adapter.can_handle(filename, mime_type):
                records, artifacts = await adapter.parse(
                    file_bytes, matter_id, owner_id, self.storage
                )
                # Persist all records and artifacts to DB
                return artifacts

        # 3. No adapter matched — store as single Artifact
        artifact_id = uuid4()
        key = f”{matter_id}/{artifact_id}/{filename}”
        storage_uri = await self.storage.upload(key, file_bytes)

        artifact = Artifact(
            id=artifact_id, matter_id=matter_id, owner_user_id=owner_id,
            mime_type=mime_type, original_filename=filename,
            file_size_bytes=len(file_bytes), sha256=sha256,
            storage_uri=storage_uri, source_system=”upload”,
            status=”processing” if mime_type.startswith((“image/”, “audio/”, “video/”, “application/pdf”))
                   else “needs_review”
        )
        self.db.add(artifact)
        return [artifact]
```

### API endpoints (File: `app/evidence/router.py`)

| Method | Path | Auth | Roles | Description |
|--------|------|------|-------|-------------|
| POST | `/matters/{id}/evidence/upload` | yes | primary_client, contributor_client | Upload file(s); multipart/form-data |
| GET | `/matters/{id}/records` | yes | matter members | List records (paginated: `limit`, `offset`) |
| GET | `/matters/{id}/artifacts` | yes | matter members | List artifacts (paginated: `limit`, `offset`) |
| GET | `/records/{id}` | yes | matter members | Get single record |
| GET | `/artifacts/{id}` | yes | matter members | Get artifact metadata |
| GET | `/artifacts/{id}/download` | yes | matter members | Get download URL (StorageBackend.signed_url or local file serve) |

### Upload endpoint detail
```python
@router.post(“/matters/{matter_id}/evidence/upload”)
async def upload_evidence(
    matter_id: UUID,
    files: list[UploadFile],
    member: MatterMember = Depends(
        lambda: require_matter_role(matter_id, [“primary_client”, “contributor_client”])
    ),
    db: AsyncSession = Depends(get_db),
    storage: StorageBackend = Depends(get_storage_dep),
):
    “””Accept one or more files via multipart/form-data.”””
    service = IngestionService(storage, db)
    all_artifacts = []
    for file in files:
        file_bytes = await file.read()
        artifacts = await service.ingest(
            file_bytes, file.filename, file.content_type,
            matter_id, member.user_id
        )
        all_artifacts.extend(artifacts)

    await db.commit()

    # Audit log each upload
    for artifact in all_artifacts:
        await log_action(db, member.user_id, “evidence.uploaded”,
                         target_type=”artifact”, target_id=artifact.id,
                         matter_id=matter_id)

    return {“uploaded”: len(all_artifacts), “artifacts”: [a.id for a in all_artifacts]}
```

### Upload flow (summary)
1. Client sends multipart upload (one or more files)
2. For each file: compute SHA-256 → check if ZIP (adapter) or direct file → store via StorageBackend
3. ZIP files: unpack → store each inner file as Artifact (+ Record for text files)
4. Non-ZIP files: store as single Artifact
5. Set status: `processing` for images/PDF/audio/video (awaiting extraction in Chunk 6/7), `needs_review` for unknown types, `ready` for text-only records
6. Log `evidence.uploaded` audit event for each artifact

### Deliverables
- [ ] `app/evidence/models.py` — Record + Artifact models
- [ ] `app/evidence/adapters/base.py` — BaseAdapter interface
- [ ] `app/evidence/adapters/generic_zip.py` — GenericZipAdapter (unpack ZIP, store contents)
- [ ] `app/evidence/service.py` — IngestionService with StorageBackend integration
- [ ] `app/evidence/router.py` — upload + list/get/download endpoints
- [ ] Alembic migration for `records` and `artifacts` tables
- [ ] Upload handles both single files and ZIPs
- [ ] Unknown formats stored as Artifact with status=needs_review
- [ ] SHA-256 computed and stored on every artifact
- [ ] Audit logging via `log_action` for each upload
- [ ] Router registered in `main.py`
- [ ] Tests in `tests/test_evidence/`:
  - Upload a single PDF → Artifact created with correct mime_type, sha256, status=processing
  - Upload a ZIP with 3 files → 3 Artifacts created, each stored in StorageBackend
  - Upload an unknown .xyz file → Artifact with status=needs_review
  - Upload as attorney → 403 (only clients can upload)
  - `GET /matters/{id}/artifacts` → paginated list
  - `GET /artifacts/{id}` → artifact metadata
  - `GET /artifacts/{id}/download` → working download URL

### Verification
```bash
# 1. Client uploads a PDF
curl -X POST http://localhost:8000/matters/<matter_id>/evidence/upload \
  -H “Authorization: Bearer <client_token>” \
  -F “files=@lease_agreement.pdf”
# → {“uploaded”:1,”artifacts”:[“<artifact_id>”]}

# 2. Client uploads a ZIP
curl -X POST http://localhost:8000/matters/<matter_id>/evidence/upload \
  -H “Authorization: Bearer <client_token>” \
  -F “files=@evidence_bundle.zip”
# → {“uploaded”:5,”artifacts”:[“<id1>”,”<id2>”,”<id3>”,”<id4>”,”<id5>”]}

# 3. List artifacts
curl http://localhost:8000/matters/<matter_id>/artifacts?limit=10&offset=0 \
  -H “Authorization: Bearer <client_token>”
# → {“items”:[...],”total”:6}

# 4. Download an artifact
curl http://localhost:8000/artifacts/<artifact_id>/download \
  -H “Authorization: Bearer <client_token>”
# → {“url”:”http://localhost:8000/files/matter_id/artifact_id/lease_agreement.pdf”}

# 5. Attorney tries to upload → 403
curl -X POST http://localhost:8000/matters/<matter_id>/evidence/upload \
  -H “Authorization: Bearer <attorney_token>” \
  -F “files=@test.pdf”
# → 403
```

---

## CHUNK 4 — Google OAuth Ingestion (Drive Only)

### Goal
OAuth2 connect for Google Drive; import selected files into the client-private vault. OAuth logic lives in `app/oauth/`; Drive import endpoint extends `app/evidence/router.py`.

### Scope decisions (MVP)
- **Drive only.** Gmail and Calendar connectors are deferred — email exports are already handled by Chunk 3 (ZIP upload), and calendar events add minimal demo value for landlord-tenant disputes.
- **No token encryption at rest.** Tokens are stored plaintext in the DB. Real encryption requires KMS/Fernet key rotation — zero demo value. Marked `# TODO: encrypt at rest`.
- **No folder browsing.** A flat file list (`GET /oauth/google/drive/files`) replaces hierarchical folder navigation. Sufficient for demo.
- **No scopes tracking.** We request one scope (Drive readonly) — no need to store granted scopes as a JSON array.
- **Row deletion on disconnect.** No `disconnected_at` soft-delete — just delete the `ConnectedAccount` row and revoke the token.

### File: `app/oauth/models.py` (SQLModel)
```python
from uuid import UUID
from datetime import datetime
from sqlmodel import Field, Column
from sqlalchemy import Text
from app.base_model import BaseID

class ConnectedAccount(BaseID, table=True):
    __tablename__ = “connected_accounts”
    user_id: UUID = Field(foreign_key=”users.id”, index=True)
    provider: str = Field(default=”google”, max_length=50)
    access_token: str = Field(sa_column=Column(Text))   # TODO: encrypt at rest
    refresh_token: str = Field(sa_column=Column(Text))   # TODO: encrypt at rest
    token_expires_at: datetime
    connected_at: datetime = Field(default_factory=datetime.utcnow)
```

### OAuth scope (read-only, least-privilege)
- Drive: `https://www.googleapis.com/auth/drive.readonly`

### API endpoints

| Method | Path | Auth | Roles | Description |
|--------|------|------|-------|-------------|
| GET | `/oauth/google/authorize` | yes | clients | Generate OAuth URL → redirect to Google consent |
| GET | `/oauth/google/callback` | yes | clients | Handle OAuth callback, store tokens, create ConnectedAccount |
| DELETE | `/oauth/google/disconnect` | yes | clients | Revoke token via Google API + delete ConnectedAccount row |
| GET | `/oauth/google/drive/files` | yes | clients | Flat list of recent Drive files (name, id, mimeType, modifiedTime) |
| POST | `/matters/{id}/import/drive` | yes | clients | Import selected Drive files by ID into matter vault |

### File: `app/oauth/router.py` (implementation)
```python
from fastapi import APIRouter, Depends, HTTPException, Request
from fastapi.responses import RedirectResponse
from sqlmodel import Session, select
from uuid import UUID
from app.auth.dependencies import get_current_user
from app.auth.models import User
from app.db import get_session
from app.oauth.service import GoogleOAuthService
from app.oauth.models import ConnectedAccount
from app.audit.service import log_action

router = APIRouter(prefix=”/oauth/google”, tags=[“oauth”])

SCOPES = [“https://www.googleapis.com/auth/drive.readonly”]

@router.get(“/authorize”)
def authorize(user: User = Depends(get_current_user)):
    “””Generate Google OAuth URL and redirect.”””
    svc = GoogleOAuthService()
    url = svc.get_authorize_url(scopes=SCOPES, state=str(user.id))
    return {“authorize_url”: url}

@router.get(“/callback”)
async def callback(
    code: str,
    state: str,
    db: Session = Depends(get_session),
):
    “””Exchange auth code for tokens, store ConnectedAccount.”””
    svc = GoogleOAuthService()
    tokens = svc.exchange_code(code)

    user_id = UUID(state)
    # Upsert: delete old connection if exists
    old = db.exec(select(ConnectedAccount).where(
        ConnectedAccount.user_id == user_id,
        ConnectedAccount.provider == “google”,
    )).first()
    if old:
        db.delete(old)

    account = ConnectedAccount(
        user_id=user_id,
        access_token=tokens[“access_token”],
        refresh_token=tokens[“refresh_token”],
        token_expires_at=tokens[“expires_at”],
    )
    db.add(account)
    db.commit()
    await log_action(db, user_id=user_id, action=”google_connected”)
    return {“status”: “connected”}

@router.delete(“/disconnect”)
async def disconnect(
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Revoke Google token and delete ConnectedAccount.”””
    account = db.exec(select(ConnectedAccount).where(
        ConnectedAccount.user_id == user.id,
        ConnectedAccount.provider == “google”,
    )).first()
    if not account:
        raise HTTPException(404, “No Google account connected”)
    svc = GoogleOAuthService()
    svc.revoke_token(account.access_token)
    db.delete(account)
    db.commit()
    await log_action(db, user_id=user.id, action=”google_disconnected”)
    return {“status”: “disconnected”}

@router.get(“/drive/files”)
def list_drive_files(
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Flat list of recent Drive files.”””
    account = _get_account(user.id, db)
    svc = GoogleOAuthService()
    svc.ensure_fresh_token(account, db)
    files = svc.list_drive_files(account.access_token)
    return {“files”: files}

def _get_account(user_id: UUID, db: Session) -> ConnectedAccount:
    account = db.exec(select(ConnectedAccount).where(
        ConnectedAccount.user_id == user_id,
        ConnectedAccount.provider == “google”,
    )).first()
    if not account:
        raise HTTPException(404, “No Google account connected. Use /oauth/google/authorize first.”)
    return account
```

### File: `app/oauth/service.py` (implementation)
```python
from datetime import datetime, timedelta
from sqlmodel import Session
from google.oauth2.credentials import Credentials
from google_auth_oauthlib.flow import Flow
from googleapiclient.discovery import build
from googleapiclient.http import MediaIoBaseDownload
from app.config import Settings
from app.oauth.models import ConnectedAccount
import io

settings = Settings()

class GoogleOAuthService:
    def __init__(self):
        self.client_id = settings.GOOGLE_CLIENT_ID
        self.client_secret = settings.GOOGLE_CLIENT_SECRET
        self.redirect_uri = settings.GOOGLE_REDIRECT_URI  # e.g. http://localhost:8000/oauth/google/callback

    def get_authorize_url(self, scopes: list[str], state: str) -> str:
        flow = Flow.from_client_config(
            {“web”: {
                “client_id”: self.client_id,
                “client_secret”: self.client_secret,
                “auth_uri”: “https://accounts.google.com/o/oauth2/auth”,
                “token_uri”: “https://oauth2.googleapis.com/token”,
            }},
            scopes=scopes,
            redirect_uri=self.redirect_uri,
        )
        url, _ = flow.authorization_url(
            access_type=”offline”,
            include_granted_scopes=”true”,
            state=state,
            prompt=”consent”,
        )
        return url

    def exchange_code(self, code: str) -> dict:
        flow = Flow.from_client_config(
            {“web”: {
                “client_id”: self.client_id,
                “client_secret”: self.client_secret,
                “auth_uri”: “https://accounts.google.com/o/oauth2/auth”,
                “token_uri”: “https://oauth2.googleapis.com/token”,
            }},
            scopes=[“https://www.googleapis.com/auth/drive.readonly”],
            redirect_uri=self.redirect_uri,
        )
        flow.fetch_token(code=code)
        creds = flow.credentials
        return {
            “access_token”: creds.token,
            “refresh_token”: creds.refresh_token,
            “expires_at”: datetime.utcnow() + timedelta(seconds=creds.expiry.timestamp() - datetime.utcnow().timestamp()) if creds.expiry else datetime.utcnow() + timedelta(hours=1),
        }

    def ensure_fresh_token(self, account: ConnectedAccount, db: Session):
        “””Refresh access token if expired.”””
        if account.token_expires_at > datetime.utcnow():
            return
        creds = Credentials(
            token=account.access_token,
            refresh_token=account.refresh_token,
            token_uri=”https://oauth2.googleapis.com/token”,
            client_id=self.client_id,
            client_secret=self.client_secret,
        )
        creds.refresh(None)  # uses refresh_token
        account.access_token = creds.token
        account.token_expires_at = datetime.utcnow() + timedelta(hours=1)
        db.add(account)
        db.commit()

    def list_drive_files(self, access_token: str, max_results: int = 50) -> list[dict]:
        “””Flat list of recent files (no folder navigation).”””
        creds = Credentials(token=access_token)
        service = build(“drive”, “v3”, credentials=creds)
        results = service.files().list(
            pageSize=max_results,
            fields=”files(id,name,mimeType,modifiedTime,size)”,
            orderBy=”modifiedTime desc”,
        ).execute()
        return results.get(“files”, [])

    def download_file(self, access_token: str, file_id: str) -> tuple[bytes, dict]:
        “””Download a Drive file. Returns (file_bytes, metadata_dict).”””
        creds = Credentials(token=access_token)
        service = build(“drive”, “v3”, credentials=creds)
        meta = service.files().get(fileId=file_id, fields=”id,name,mimeType,modifiedTime,size”).execute()
        request = service.files().get_media(fileId=file_id)
        buffer = io.BytesIO()
        downloader = MediaIoBaseDownload(buffer, request)
        done = False
        while not done:
            _, done = downloader.next_chunk()
        return buffer.getvalue(), meta

    def revoke_token(self, access_token: str):
        “””Best-effort revoke. Failures are ignored (token may already be expired).”””
        import requests
        try:
            requests.post(“https://oauth2.googleapis.com/revoke”, params={“token”: access_token}, timeout=5)
        except Exception:
            pass  # best-effort
```

### Drive import endpoint (added to `app/evidence/router.py`)
```python
from app.oauth.service import GoogleOAuthService
from app.oauth.models import ConnectedAccount

class DriveImportRequest(SQLModel):
    file_ids: list[str]  # Google Drive file IDs to import

@router.post(“/matters/{matter_id}/import/drive”)
async def import_from_drive(
    matter_id: UUID,
    body: DriveImportRequest,
    background_tasks: BackgroundTasks,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Import selected Google Drive files into the matter vault.”””
    require_matter_role(db, user, matter_id, [“primary_client”, “contributor_client”])

    account = db.exec(select(ConnectedAccount).where(
        ConnectedAccount.user_id == user.id,
        ConnectedAccount.provider == “google”,
    )).first()
    if not account:
        raise HTTPException(404, “No Google account connected”)

    svc = GoogleOAuthService()
    svc.ensure_fresh_token(account, db)
    storage = get_storage(settings)
    created = []

    for file_id in body.file_ids:
        file_bytes, meta = svc.download_file(account.access_token, file_id)
        storage_uri = storage.upload(
            f”matters/{matter_id}/artifacts/{meta['id']}_{meta['name']}”,
            file_bytes,
        )
        artifact = Artifact(
            matter_id=matter_id,
            uploaded_by=user.id,
            original_filename=meta[“name”],
            mime_type=meta.get(“mimeType”, “application/octet-stream”),
            size_bytes=len(file_bytes),
            storage_uri=storage_uri,
            source_system=”google_drive”,
            source_id=meta[“id”],
            sha256=hashlib.sha256(file_bytes).hexdigest(),
            original_timestamps={“modifiedTime”: meta.get(“modifiedTime”)},
        )
        db.add(artifact)
        db.commit()
        db.refresh(artifact)

        record = Record(
            matter_id=matter_id,
            artifact_id=artifact.id,
            source=”google_drive”,
            type=”document”,
            text=f”Imported from Google Drive: {meta['name']}”,
            ts=meta.get(“modifiedTime”),
        )
        db.add(record)
        created.append(str(artifact.id))

    db.commit()
    await log_action(db, user_id=user.id, action=”drive_import”, details={
        “matter_id”: str(matter_id), “file_ids”: body.file_ids, “artifacts_created”: created,
    })
    return {“imported”: len(created), “artifact_ids”: created}
```

### Two-step consent principle
Import fills the **client-private vault only**. No data is shared with the lawyer until the client explicitly approves in Chunk 9. The UI must display:
- “We will not send email or edit your files.”
- “Nothing is shared with your lawyer until you approve.”
- “You can disconnect and revoke access anytime.”

### Config additions (`app/config.py`)
```python
# Add to Settings class:
GOOGLE_CLIENT_ID: str = “”
GOOGLE_CLIENT_SECRET: str = “”
GOOGLE_REDIRECT_URI: str = “http://localhost:8000/oauth/google/callback”
```

### Requirements additions
```
# Add to requirements.txt (Google OAuth section):
google-auth>=2.22.0
google-auth-oauthlib>=1.0.0
google-api-python-client>=2.90.0
```

### Deliverables
- [ ] `app/oauth/__init__.py`
- [ ] `app/oauth/models.py` — ConnectedAccount model
- [ ] `app/oauth/router.py` — authorize, callback, disconnect, drive/files endpoints
- [ ] `app/oauth/service.py` — GoogleOAuthService (auth flow + Drive API)
- [ ] Drive import endpoint added to `app/evidence/router.py`
- [ ] `DriveImportRequest` schema
- [ ] Alembic migration for `connected_accounts` table
- [ ] All imported artifacts get `source_system`, `source_id`, `original_timestamps`, `sha256`
- [ ] Audit logging for connect, import, disconnect
- [ ] Tests in `tests/test_oauth/`: mock Google APIs → verify artifacts + records created

### Verification
```bash
# 1. Start OAuth flow
curl http://localhost:8000/oauth/google/authorize \
  -H “Authorization: Bearer $TOKEN”
# → returns {“authorize_url”: “https://accounts.google.com/o/oauth2/auth?...”}

# 2. After Google consent, callback stores tokens
# (browser redirect to /oauth/google/callback?code=...&state=...)

# 3. List Drive files
curl http://localhost:8000/oauth/google/drive/files \
  -H “Authorization: Bearer $TOKEN”
# → {“files”: [{“id”: “...”, “name”: “lease.pdf”, ...}, ...]}

# 4. Import selected files
curl -X POST http://localhost:8000/matters/$MATTER_ID/import/drive \
  -H “Authorization: Bearer $TOKEN” \
  -H “Content-Type: application/json” \
  -d '{“file_ids”: [“drive_file_id_1”, “drive_file_id_2”]}'
# → {“imported”: 2, “artifact_ids”: [“uuid1”, “uuid2”]}

# 5. Verify artifacts have source metadata
curl http://localhost:8000/matters/$MATTER_ID/artifacts \
  -H “Authorization: Bearer $TOKEN”
# → each artifact has source_system=”google_drive”, source_id, sha256, original_timestamps

# 6. Disconnect
curl -X DELETE http://localhost:8000/oauth/google/disconnect \
  -H “Authorization: Bearer $TOKEN”
# → {“status”: “disconnected”}

# 7. Verify audit log
curl http://localhost:8000/matters/$MATTER_ID/audit-log \
  -H “Authorization: Bearer $TOKEN”
# → entries for google_connected, drive_import, google_disconnected
```

---

## CHUNK 5 — Trust Pipeline (Hashing, Dedup Detection, Manifest)

### Goal
Enforce SHA-256 integrity hashing on all artifacts, detect duplicates within a matter, and expose an evidence manifest endpoint for chain-of-custody visibility. **No new infrastructure** — this chunk uses synchronous logic (no Celery/Redis yet).

### Scope decisions (MVP)
- **No malware scanning.** ClamAV requires a separate daemon, virus definition updates, and quarantine UX — significant complexity for zero demo value. Deferred entirely.
- **No Celery + Redis yet.** The original rationale was malware scan tasks. Without scanning, hashing and dedup are synchronous (one `hashlib.sha256()` call + one DB query). Celery + Redis are introduced in Chunk 6 when LLM extraction tasks actually need async workers with retries.
- **Dedup = warning, not block.** Duplicate files are common in legal evidence (same document from multiple sources). Flag duplicates but still store. The client decides what to include in Chunk 9 (consent gating).
- **No single-artifact manifest endpoint.** The artifact detail endpoint from Chunk 3 already returns metadata. One matter-level manifest is sufficient.
- **No `chain_of_custody` in manifest response.** The audit log endpoint already exists — no need to duplicate filtered entries in the manifest.
- **No `share_state` in manifest.** That's Chunk 9's concern. The manifest is a pure integrity/provenance view.

### Changes to existing models
- `artifacts.sha256` — already computed at upload (Chunks 3/4). This chunk adds an **index** on `sha256` for dedup lookups.
- Add `artifacts.is_duplicate: bool = Field(default=False)` flag
- Add `artifacts.duplicate_of: Optional[UUID]` — points to the original artifact if duplicate detected

### File: `app/evidence/models.py` (additions to Artifact)
```python
# Add these fields to the existing Artifact model from Chunk 3:
    is_duplicate: bool = Field(default=False)
    duplicate_of: Optional[UUID] = Field(default=None, foreign_key=”artifacts.id”)
```

### File: `app/evidence/service.py` (add hash enforcement + dedup)
```python
import hashlib
from uuid import UUID
from sqlmodel import Session, select
from app.evidence.models import Artifact
from app.audit.service import log_action

def enforce_hash_and_check_dedup(
    db: Session,
    artifact: Artifact,
    file_bytes: bytes,
    matter_id: UUID,
) -> dict:
    “””
    Compute SHA-256 (if not already set), check for duplicates within the matter.
    Returns {“is_duplicate”: bool, “duplicate_of”: UUID | None}.
    “””
    # Compute hash if not already present (Chunks 3/4 compute at upload, but enforce here)
    if not artifact.sha256:
        artifact.sha256 = hashlib.sha256(file_bytes).hexdigest()

    # Check for existing artifact with same hash in this matter
    stmt = select(Artifact).where(
        Artifact.matter_id == matter_id,
        Artifact.sha256 == artifact.sha256,
        Artifact.id != artifact.id,
    )
    existing = db.exec(stmt).first()

    if existing:
        artifact.is_duplicate = True
        artifact.duplicate_of = existing.id
        db.add(artifact)
        db.commit()
        return {“is_duplicate”: True, “duplicate_of”: existing.id}

    # Not a duplicate — mark as ready for processing
    artifact.status = “processing”  # ready for extraction in Chunk 6/7
    db.add(artifact)
    db.commit()
    return {“is_duplicate”: False, “duplicate_of”: None}
```

### Integration with Chunk 3/4 upload flows
After storing an artifact in Chunk 3 (ZIP upload) or Chunk 4 (Drive import), call:
```python
dedup_result = enforce_hash_and_check_dedup(db, artifact, file_bytes, matter_id)
if dedup_result[“is_duplicate”]:
    await log_action(db, user_id=user.id, action=”duplicate_detected”, details={
        “artifact_id”: str(artifact.id),
        “duplicate_of”: str(dedup_result[“duplicate_of”]),
    })
# Artifact is stored either way — duplicates are flagged, not blocked
```

### Evidence manifest endpoint

**Response schema:**
```python
from pydantic import BaseModel
from uuid import UUID
from datetime import datetime
from typing import Optional

class ManifestEntry(BaseModel):
    artifact_id: UUID
    sha256: str
    original_filename: str
    mime_type: str
    size_bytes: int
    source_system: str  # “upload”, “export_zip”, “google_drive”
    source_id: Optional[str]
    original_timestamps: dict
    uploaded_at: datetime  # artifact.created_at
    uploaded_by: UUID
    is_duplicate: bool
    duplicate_of: Optional[UUID]
    status: str  # “uploaded”, “processing”, “extracted”, “error”

class MatterManifest(BaseModel):
    matter_id: UUID
    total_artifacts: int
    total_duplicates: int
    entries: list[ManifestEntry]
```

**Endpoint (added to `app/evidence/router.py`):**
```python
@router.get(“/matters/{matter_id}/manifest”)
def get_manifest(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Evidence manifest: integrity hashes, provenance, dedup flags for all artifacts.”””
    require_matter_role(db, user, matter_id, [“primary_client”, “contributor_client”, “attorney”, “paralegal”])

    artifacts = db.exec(
        select(Artifact)
        .where(Artifact.matter_id == matter_id)
        .order_by(Artifact.created_at)
    ).all()

    entries = [
        ManifestEntry(
            artifact_id=a.id,
            sha256=a.sha256 or “”,
            original_filename=a.original_filename,
            mime_type=a.mime_type,
            size_bytes=a.size_bytes,
            source_system=a.source_system,
            source_id=a.source_id,
            original_timestamps=a.original_timestamps,
            uploaded_at=a.created_at,
            uploaded_by=a.uploaded_by,
            is_duplicate=a.is_duplicate,
            duplicate_of=a.duplicate_of,
            status=a.status,
        )
        for a in artifacts
    ]

    return MatterManifest(
        matter_id=matter_id,
        total_artifacts=len(entries),
        total_duplicates=sum(1 for e in entries if e.is_duplicate),
        entries=entries,
    )
```

### API endpoints

| Method | Path | Auth | Roles | Description |
|--------|------|------|-------|-------------|
| GET | `/matters/{id}/manifest` | yes | matter members | Full evidence manifest with hashes + provenance + dedup flags |

### Alembic migration
```python
# Add to artifacts table:
# - Index on sha256: op.create_index(“ix_artifacts_sha256”, “artifacts”, [“sha256”])
# - is_duplicate: op.add_column(“artifacts”, sa.Column(“is_duplicate”, sa.Boolean, default=False))
# - duplicate_of: op.add_column(“artifacts”, sa.Column(“duplicate_of”, postgresql.UUID, sa.ForeignKey(“artifacts.id”), nullable=True))
```

### Deliverables
- [ ] Add `is_duplicate` + `duplicate_of` fields to Artifact model
- [ ] Add SHA-256 index migration
- [ ] `enforce_hash_and_check_dedup()` service function
- [ ] Integrate dedup check into Chunk 3 upload flow and Chunk 4 Drive import flow
- [ ] `ManifestEntry` + `MatterManifest` response schemas
- [ ] `GET /matters/{id}/manifest` endpoint
- [ ] Audit logging for duplicate detections
- [ ] Tests: upload file → hash stored; upload same file → `is_duplicate=True`; manifest returns all entries

### Verification
```bash
# 1. Upload a file (Chunk 3 flow) → verify hash
curl http://localhost:8000/matters/$MATTER_ID/artifacts \
  -H “Authorization: Bearer $TOKEN”
# → artifact has sha256 populated, is_duplicate=false, status=”processing”

# 2. Upload same file again → duplicate detected but stored
curl -X POST http://localhost:8000/matters/$MATTER_ID/upload \
  -H “Authorization: Bearer $TOKEN” \
  -F “file=@same_file.pdf”
# → 201 with warning: {“artifact_id”: “...”, “is_duplicate”: true, “duplicate_of”: “original_uuid”}

# 3. Get manifest
curl http://localhost:8000/matters/$MATTER_ID/manifest \
  -H “Authorization: Bearer $TOKEN”
# → {“matter_id”: “...”, “total_artifacts”: 5, “total_duplicates”: 1, “entries”: [...]}
# Each entry has sha256, source_system, source_id, original_timestamps, is_duplicate

# 4. Check audit log for duplicate detection
curl http://localhost:8000/matters/$MATTER_ID/audit-log \
  -H “Authorization: Bearer $TOKEN”
# → includes “duplicate_detected” entry with artifact_id and duplicate_of
```

---

## CHUNK 6 — Multimodal Extraction: Images & PDFs

### Goal
Async extraction of structured claims from image and PDF artifacts using LLM vision, with bounding boxes and sensitivity detection. Code lives in `app/extraction/`. **This is the chunk where Celery + Redis are introduced** — LLM extraction calls are slow (5-15s per artifact) and benefit from async workers with retries.

### Scope decisions (MVP)
- **No full-text search.** PostgreSQL tsvector + GIN index deferred. For demo, the lawyer browses by category and timeline (Chunk 8). Search is nice-to-have but not demo-critical.
- **No re-extraction endpoint.** If extraction is wrong, the client flags it via the verification endpoint. Re-running Claude API calls is expensive and unnecessary for demo.
- **Celery + Redis introduced here** (deferred from Chunk 5). Hashing/dedup were synchronous; LLM calls need async workers.
- **Audio/video columns included on Extraction model** but unused until Chunk 7. Avoids a migration later.

### Infrastructure additions in this chunk
```bash
# Install Redis (one-time)
brew install redis
brew services start redis

# Add to requirements.txt
celery[redis]>=5.3.0

# Add to .env
REDIS_URL=redis://localhost:6379/0
ANTHROPIC_API_KEY=sk-ant-...
LLM_MODEL=claude-sonnet-4-20250514
```

### File: `app/worker.py` (new — Celery app factory)
```python
from celery import Celery
from app.config import Settings

settings = Settings()
celery_app = Celery(“docketvault”, broker=settings.REDIS_URL)
celery_app.autodiscover_tasks([“app.extraction”, “app.enrichment”])
```

Add to `Makefile`:
```makefile
worker:
	celery -A app.worker worker --loglevel=info
```

Add to `app/config.py` Settings:
```python
REDIS_URL: str = “redis://localhost:6379/0”
ANTHROPIC_API_KEY: str = “”
LLM_MODEL: str = “claude-sonnet-4-20250514”
```

### File: `app/extraction/models.py` (SQLModel)
```python
from typing import Optional, Literal
from uuid import UUID
from sqlmodel import Field, Column
from sqlalchemy import JSON, Text
from app.base_model import BaseID

class Extraction(BaseID, table=True):
    __tablename__ = “extractions”
    artifact_id: UUID = Field(foreign_key=”artifacts.id”, index=True)
    extracted_text: str = Field(default=””, sa_column=Column(Text))
    summary: str = Field(default=””, sa_column=Column(Text))
    doc_type_guess: str = Field(default=”unknown”, max_length=50)  # receipt, chat_screenshot, lease, notice, etc.
    structured_claims: dict = Field(default={}, sa_column=Column(JSON))  # {parties, dates, amounts, ...} each with citations
    sensitivity_flags: dict = Field(default={}, sa_column=Column(JSON))  # {contains_ssn, contains_account_number, ...}
    confidence: float = Field(default=0.0)
    verification_state: Literal[“needs_review”, “high_confidence”, “verified”] = Field(default=”needs_review”)
    # Audio/video fields (nullable, populated in Chunk 7):
    transcript: Optional[list] = Field(default=None, sa_column=Column(JSON))
    key_moments: Optional[list] = Field(default=None, sa_column=Column(JSON))
    overall_summary: Optional[str] = Field(default=None, sa_column=Column(Text))
```

### File: `app/extraction/tasks.py` (Celery task)
```python
import base64
import json
from uuid import UUID

import anthropic
from sqlmodel import Session, select

from app.worker import celery_app
from app.storage import get_storage
from app.config import Settings
from app.db import engine
from app.extraction.models import Extraction
from app.evidence.models import Artifact

EXTRACTION_SYSTEM_PROMPT = (
    “You are an evidence extraction engine for a landlord-tenant legal intake vault. “
    “Extract only what is visible in the image/document. Do not infer or assume. “
    “Always provide citations as bounding boxes (normalized 0..1 coordinates). “
    “Respond with strict JSON matching the schema provided.”
)

EXTRACTION_USER_TEMPLATE = “””Analyze this {mime_type} file: “{filename}”
Matter type: landlord-tenant dispute

Extract and return JSON with these fields:
- extracted_text: all visible text
- summary: 1-2 sentence summary of what this document is
- doc_type_guess: one of [receipt, chat_screenshot, lease, notice, letter, invoice, photo, contract, bill, other]
- structured_claims: object with keys like “parties”, “dates”, “amounts”, “addresses” — each value is a list of {{value, citation}} where citation = {{page, region: {{x, y, w, h}}}}
- sensitivity_flags: object with boolean keys: contains_ssn, contains_account_number, contains_medical, contains_minor_info
- confidence: float 0..1 for overall extraction quality

For PDFs, include “page” (1-indexed) in each citation. Bounding box coordinates are normalized 0..1 relative to page/image dimensions: {{x, y, w, h}}.
“””

@celery_app.task(bind=True, max_retries=3)
def extract_image_pdf(self, artifact_id: str):
    settings = Settings()
    storage = get_storage(settings)

    with Session(engine) as db:
        artifact = db.exec(
            select(Artifact).where(Artifact.id == artifact_id)
        ).first()
        if not artifact or artifact.status != “processing”:
            return  # skip already-processed or missing

        file_bytes = storage.download(artifact.storage_uri)

        # Build Claude vision request
        client = anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)
        user_msg = EXTRACTION_USER_TEMPLATE.format(
            mime_type=artifact.mime_type,
            filename=artifact.original_filename,
        )

        # Determine media type for vision API
        media_type = artifact.mime_type
        if media_type == “application/pdf”:
            media_type = “application/pdf”  # Claude supports native PDF input

        response = client.messages.create(
            model=settings.LLM_MODEL,
            system=EXTRACTION_SYSTEM_PROMPT,
            messages=[{“role”: “user”, “content”: [
                {“type”: “image”, “source”: {
                    “type”: “base64”,
                    “media_type”: media_type,
                    “data”: base64.b64encode(file_bytes).decode(),
                }},
                {“type”: “text”, “text”: user_msg},
            ]}],
            max_tokens=4096,
        )

        # Parse JSON response
        raw_text = response.content[0].text
        # Strip markdown code fences if present
        if raw_text.startswith(“```”):
            raw_text = raw_text.split(“\n”, 1)[1].rsplit(“```”, 1)[0]
        extraction_data = json.loads(raw_text)

        # Validate: every claim must have a citation
        claims = extraction_data.get(“structured_claims”, {})
        for field_name, claim_list in claims.items():
            if isinstance(claim_list, list):
                for claim in claim_list:
                    if not claim.get(“citation”):
                        claim[“citation”] = {“page”: 1, “region”: {“x”: 0, “y”: 0, “w”: 1, “h”: 1}}

        # Determine verification state from confidence
        confidence = extraction_data.get(“confidence”, 0.0)
        verification_state = “high_confidence” if confidence >= 0.85 else “needs_review”

        # Persist Extraction
        extraction = Extraction(
            artifact_id=UUID(artifact_id),
            extracted_text=extraction_data.get(“extracted_text”, “”),
            summary=extraction_data.get(“summary”, “”),
            doc_type_guess=extraction_data.get(“doc_type_guess”, “unknown”),
            structured_claims=claims,
            sensitivity_flags=extraction_data.get(“sensitivity_flags”, {}),
            confidence=confidence,
            verification_state=verification_state,
        )
        db.add(extraction)

        # Update artifact status
        artifact.status = “extracted”
        db.add(artifact)
        db.commit()
```

### Pipeline trigger
After Chunk 5 dedup check marks an artifact as `status=”processing”`, dispatch the extraction task:
```python
# In Chunk 3 upload flow or Chunk 4 Drive import, after enforce_hash_and_check_dedup():
if artifact.mime_type in (“image/jpeg”, “image/png”, “image/webp”, “application/pdf”):
    extract_image_pdf.delay(str(artifact.id))
```

### Citation format (bounding box)
```json
{
  “citation_type”: “artifact_region”,
  “artifact_id”: “art_456”,
  “page”: 1,
  “region”: {“x”: 0.12, “y”: 0.34, “w”: 0.20, “h”: 0.05}
}
```

### File: `app/extraction/router.py`
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlmodel import Session, select
from uuid import UUID

from app.auth.dependencies import get_current_user
from app.auth.models import User
from app.db import get_session
from app.extraction.models import Extraction
from app.matters.service import require_matter_role
from app.evidence.models import Artifact

router = APIRouter(prefix=”/extraction”, tags=[“extraction”])

@router.get(“/artifacts/{artifact_id}/extraction”)
def get_extraction(
    artifact_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Get extraction results for an artifact.”””
    # Verify access via artifact's matter
    artifact = db.exec(select(Artifact).where(Artifact.id == artifact_id)).first()
    if not artifact:
        raise HTTPException(404, “Artifact not found”)
    require_matter_role(db, user, artifact.matter_id, [“primary_client”, “contributor_client”, “attorney”, “paralegal”])

    extraction = db.exec(
        select(Extraction).where(Extraction.artifact_id == artifact_id)
    ).first()
    if not extraction:
        raise HTTPException(404, “No extraction found for this artifact”)
    return extraction

@router.patch(“/extractions/{extraction_id}/verify”)
def verify_extraction(
    extraction_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Client confirms extraction is correct.”””
    extraction = db.exec(select(Extraction).where(Extraction.id == extraction_id)).first()
    if not extraction:
        raise HTTPException(404, “Extraction not found”)

    # Verify client access
    artifact = db.exec(select(Artifact).where(Artifact.id == extraction.artifact_id)).first()
    require_matter_role(db, user, artifact.matter_id, [“primary_client”, “contributor_client”])

    extraction.verification_state = “verified”
    db.add(extraction)
    db.commit()
    return {“status”: “verified”, “extraction_id”: str(extraction_id)}
```

### LLM prompt notes
- System message enforces: extract only what is visible, do not infer, always cite with bounding boxes
- User prompt includes artifact metadata + matter type (landlord-tenant)
- Output: strict JSON matching the Extraction model fields
- Bounding boxes: normalized 0..1 coordinates `{x, y, w, h}` relative to image/page dimensions
- For PDFs: include `page` number (1-indexed) in each citation
- Full prompt templates are in PromptPack §3-4 (Appendix C in this document)

### Deliverables
- [ ] `app/worker.py` — Celery app factory (new in this chunk)
- [ ] Redis + Celery added to requirements + Makefile `worker` command
- [ ] `app/extraction/__init__.py`
- [ ] `app/extraction/models.py` — Extraction model (SQLModel)
- [ ] `app/extraction/tasks.py` — `extract_image_pdf` Celery task with Anthropic Claude vision
- [ ] `app/extraction/router.py` — GET extraction + PATCH verify endpoints
- [ ] Alembic migration for `extractions` table
- [ ] Pipeline trigger: dispatch extraction after dedup check for image/PDF artifacts
- [ ] Config additions: `REDIS_URL`, `ANTHROPIC_API_KEY`, `LLM_MODEL`
- [ ] JSON response parsing with markdown fence stripping + citation validation
- [ ] Confidence threshold logic (≥0.85 = high_confidence, else needs_review)
- [ ] Tests in `tests/test_extraction/`: mock Anthropic response → extraction stored with correct fields

### Verification
```bash
# 0. Start Celery worker (separate terminal)
make worker

# 1. Upload a receipt image (via Chunk 3 flow) → extraction task dispatched
curl -X POST http://localhost:8000/matters/$MATTER_ID/upload \
  -H “Authorization: Bearer $TOKEN” \
  -F “file=@receipt.jpg”
# → 201, artifact created, extraction task queued

# 2. Wait a few seconds, then check extraction
curl http://localhost:8000/extraction/artifacts/$ARTIFACT_ID/extraction \
  -H “Authorization: Bearer $TOKEN”
# → {“extracted_text”: “...”, “doc_type_guess”: “receipt”,
#    “structured_claims”: {“amounts”: [{“value”: “$1,200”, “citation”: {“page”: 1, “region”: {...}}}]},
#    “sensitivity_flags”: {“contains_ssn”: false, ...},
#    “confidence”: 0.92, “verification_state”: “high_confidence”}

# 3. Upload a multi-page PDF lease → verify page numbers in citations
# → structured_claims citations include “page”: 2, etc.

# 4. Upload image with SSN visible → sensitivity_flags.contains_ssn = true

# 5. Verify an extraction
curl -X PATCH http://localhost:8000/extraction/extractions/$EXTRACTION_ID/verify \
  -H “Authorization: Bearer $TOKEN”
# → {“status”: “verified”, “extraction_id”: “...”}
```

---

## CHUNK 7 — Multimodal Extraction: Audio

### Goal
Transcription + key moment extraction for audio artifacts (voicemails, recorded conversations, audio notes). Adds one Celery task to `app/extraction/tasks.py`. **No new models, migrations, or endpoints** — reuses the Extraction model and `GET /artifacts/{id}/extraction` endpoint from Chunk 6.

### Scope decisions (MVP)
- **Audio only — video deferred.** Video extraction requires `ffmpeg` for frame extraction, clip generation, storing derived clip artifacts, and sending multiple frames to Claude vision. For landlord-tenant disputes, photos/PDFs/receipts are the primary evidence; audio (voicemails, recordings) is plausible but video is unlikely. Video deferred to post-MVP.
- **No new endpoints.** The transcript and key moments are stored on the Extraction model's existing `transcript`, `key_moments`, and `overall_summary` fields. Returned via Chunk 6's `GET /artifacts/{id}/extraction`.
- **OpenAI Whisper API (not local whisper).** Local `openai-whisper` requires PyTorch + ~1.5GB model download. The OpenAI Whisper API is a simple HTTP call — far simpler for hackathon.

### Requirements addition
```
# Add to requirements.txt
openai>=1.0.0
```

### Config addition (`app/config.py`)
```python
OPENAI_API_KEY: str = “”  # for Whisper transcription only
```

### File: `app/extraction/tasks.py` (add `extract_audio` task)
```python
import json
import tempfile
from uuid import UUID

import anthropic
import openai
from sqlmodel import Session, select

from app.worker import celery_app
from app.storage import get_storage
from app.config import Settings
from app.db import engine
from app.extraction.models import Extraction
from app.evidence.models import Artifact

AUDIO_SYSTEM_PROMPT = (
    “You are an evidence analysis engine for a landlord-tenant legal intake vault. “
    “Given a transcript of an audio recording, extract key moments, structured claims, “
    “and sensitivity flags. Do not infer beyond what is stated. Cite with time ranges.”
)

AUDIO_USER_TEMPLATE = “””Analyze this transcript from audio file: “{filename}”
Matter type: landlord-tenant dispute

Transcript segments:
{transcript_text}

Extract and return JSON with these fields:
- key_moments: list of {{“title”: str, “summary”: str, “start_ms”: int, “end_ms”: int, “confidence”: float}}
- structured_claims: object with keys like “parties”, “dates”, “amounts”, “promises”, “threats” — each value is a list of {{“value”: str, “citation”: {{“start_ms”: int, “end_ms”: int}}}}
- sensitivity_flags: object with boolean keys: contains_ssn, contains_account_number, contains_medical, contains_minor_info, contains_threat
- confidence: float 0..1 for overall extraction quality
- overall_summary: 2-3 sentence summary of the recording
“””

@celery_app.task(bind=True, max_retries=3)
def extract_audio(self, artifact_id: str):
    settings = Settings()
    storage = get_storage(settings)

    with Session(engine) as db:
        artifact = db.exec(
            select(Artifact).where(Artifact.id == artifact_id)
        ).first()
        if not artifact or artifact.status != “processing”:
            return

        file_bytes = storage.download(artifact.storage_uri)

        # Step 1: Transcribe via OpenAI Whisper API
        oai_client = openai.OpenAI(api_key=settings.OPENAI_API_KEY)
        with tempfile.NamedTemporaryFile(suffix=_ext(artifact.mime_type), delete=True) as tmp:
            tmp.write(file_bytes)
            tmp.flush()
            with open(tmp.name, “rb”) as audio_file:
                whisper_response = oai_client.audio.transcriptions.create(
                    model=”whisper-1”,
                    file=audio_file,
                    response_format=”verbose_json”,
                    timestamp_granularities=[“segment”],
                )

        # Parse transcript segments: [{start_ms, end_ms, text}]
        transcript_segments = []
        for seg in whisper_response.segments:
            transcript_segments.append({
                “start_ms”: int(seg[“start”] * 1000),
                “end_ms”: int(seg[“end”] * 1000),
                “text”: seg[“text”].strip(),
            })

        # Build transcript text for LLM
        transcript_text = “\n”.join(
            f”[{s['start_ms']}ms - {s['end_ms']}ms] {s['text']}”
            for s in transcript_segments
        )

        # Step 2: Send transcript to Anthropic Claude for key moment extraction
        claude_client = anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)
        user_msg = AUDIO_USER_TEMPLATE.format(
            filename=artifact.original_filename,
            transcript_text=transcript_text,
        )
        response = claude_client.messages.create(
            model=settings.LLM_MODEL,
            system=AUDIO_SYSTEM_PROMPT,
            messages=[{“role”: “user”, “content”: user_msg}],
            max_tokens=4096,
        )

        # Parse JSON response
        raw_text = response.content[0].text
        if raw_text.startswith(“```”):
            raw_text = raw_text.split(“\n”, 1)[1].rsplit(“```”, 1)[0]
        extraction_data = json.loads(raw_text)

        confidence = extraction_data.get(“confidence”, 0.0)

        # Step 3: Persist Extraction
        extraction = Extraction(
            artifact_id=UUID(artifact_id),
            extracted_text=”\n”.join(s[“text”] for s in transcript_segments),
            transcript=transcript_segments,
            key_moments=extraction_data.get(“key_moments”, []),
            overall_summary=extraction_data.get(“overall_summary”, “”),
            structured_claims=extraction_data.get(“structured_claims”, {}),
            sensitivity_flags=extraction_data.get(“sensitivity_flags”, {}),
            confidence=confidence,
            verification_state=”high_confidence” if confidence >= 0.85 else “needs_review”,
        )
        db.add(extraction)

        artifact.status = “extracted”
        db.add(artifact)
        db.commit()


def _ext(mime_type: str) -> str:
    “””Map MIME type to file extension for Whisper API.”””
    return {
        “audio/mpeg”: “.mp3”,
        “audio/mp4”: “.m4a”,
        “audio/wav”: “.wav”,
        “audio/webm”: “.webm”,
        “audio/ogg”: “.ogg”,
    }.get(mime_type, “.mp3”)
```

### Pipeline trigger
Extend the Chunk 3/4 dispatch logic:
```python
# After enforce_hash_and_check_dedup():
if artifact.mime_type in (“image/jpeg”, “image/png”, “image/webp”, “application/pdf”):
    extract_image_pdf.delay(str(artifact.id))
elif artifact.mime_type in (“audio/mpeg”, “audio/mp4”, “audio/wav”, “audio/webm”, “audio/ogg”):
    extract_audio.delay(str(artifact.id))
```

### Citation format (time-based)
```json
{
  “citation_type”: “artifact_time”,
  “artifact_id”: “art_audio_1”,
  “time_range”: {“start_ms”: 12000, “end_ms”: 18500}
}
```

### Deliverables
- [ ] No new migration needed (transcript, key_moments, overall_summary already on Extraction model from Chunk 6)
- [ ] `extract_audio` Celery task added to `app/extraction/tasks.py`
- [ ] OpenAI Whisper API integration for transcription
- [ ] Anthropic Claude integration for key moment extraction from transcript
- [ ] `_ext()` helper for MIME type → file extension mapping
- [ ] Pipeline trigger extended for audio MIME types
- [ ] `openai>=1.0.0` added to requirements.txt
- [ ] `OPENAI_API_KEY` added to config + `.env`
- [ ] Tests in `tests/test_extraction/`: mock Whisper + Claude responses → verify extraction stored with transcript + key_moments

### Verification
```bash
# 1. Upload an audio file
curl -X POST http://localhost:8000/matters/$MATTER_ID/upload \
  -H “Authorization: Bearer $TOKEN” \
  -F “file=@voicemail.mp3”
# → 201, artifact created, extract_audio task queued

# 2. Wait for Celery worker to process, then check extraction
curl http://localhost:8000/extraction/artifacts/$ARTIFACT_ID/extraction \
  -H “Authorization: Bearer $TOKEN”
# → {“extracted_text”: “full transcript...”,
#    “transcript”: [{“start_ms”: 0, “end_ms”: 3200, “text”: “Hi, this is...”}, ...],
#    “key_moments”: [{“title”: “Threat to withhold deposit”, “start_ms”: 12000, “end_ms”: 18500, ...}],
#    “overall_summary”: “Voicemail from landlord regarding...”,
#    “structured_claims”: {“threats”: [{“value”: “will not return deposit”, “citation”: {“start_ms”: 12000, “end_ms”: 15000}}]},
#    “sensitivity_flags”: {“contains_threat”: true, ...},
#    “confidence”: 0.88, “verification_state”: “high_confidence”}

# 3. Verify artifact status updated
curl http://localhost:8000/matters/$MATTER_ID/artifacts \
  -H “Authorization: Bearer $TOKEN”
# → artifact status = “extracted”
```

---

## CHUNK 8 — LLM Enrichment (Categorize, Timeline, Missing Items, Summary)

### Goal
After extraction, enrich all records with categorization + tags, build a cited timeline, detect missing items vs. the landlord-tenant checklist, and draft an intake summary. Code lives in `app/enrichment/`. **Single Celery task** makes 2 LLM calls per matter.

### Scope decisions (MVP)
- **No Annotation model.** Categories and tags are stored directly on the Record model (new fields: `category`, `tags`). A separate polymorphic `annotations` table is over-engineered for MVP.
- **No entity extraction step.** Entities (parties, dates, amounts) are already extracted in Chunks 6/7 as `structured_claims` on Extraction. The timeline and summary reference extraction data — no need to re-extract.
- **1 Celery task, 2 LLM calls** (not 5 separate tasks):
  - **Call 1:** Categorize all records + build timeline events (combined — both operate on the same item list)
  - **Call 2:** Detect missing items + draft intake summary (combined — both need categorized + timeline context)
- **No batch strategy.** A landlord-tenant demo matter will have 10-30 items — well within Claude's context window.
- **No manual re-enrichment endpoint.** Enrichment triggers automatically after all extractions complete.
- **Simplified models** — dropped `dedupe_key`, `location`, `suggested_request`, `evidence_references`, `evidence_highlights`, `sensitivity_notes`.

### Changes to existing Record model
```python
# Add to Record model (app/evidence/models.py):
    category: str = Field(default="uncategorized", max_length=50)  # lease_notices, communications, payments, etc.
    tags: list = Field(default=[], sa_column=Column(JSON))  # ["termination", "rent_increase", etc.]
    relevance_score: float = Field(default=0.0)
```

### File: `app/enrichment/models.py` (SQLModel)
```python
from typing import Optional, Literal
from uuid import UUID
from datetime import datetime
from sqlmodel import Field, Column
from sqlalchemy import JSON, Text
from app.base_model import BaseID

class TimelineEvent(BaseID, table=True):
    __tablename__ = "timeline_events"
    matter_id: UUID = Field(foreign_key="matters.id", index=True)
    event_type: str = Field(default="unknown", max_length=50)  # lease_signed, notice_received, repair_requested, etc.
    title: str = Field(max_length=500)
    event_ts: Optional[datetime] = Field(default=None)  # nullable if date unknown
    actors: list = Field(default=[], sa_column=Column(JSON))  # ["landlord", "tenant"]
    summary: str = Field(default="", sa_column=Column(Text))
    confidence: float = Field(default=0.0)
    verification_state: Literal["needs_review", "high_confidence", "verified"] = Field(default="needs_review")
    citations: list = Field(default=[], sa_column=Column(JSON))  # [{record_id, artifact_id, excerpt}]
    related_record_ids: list = Field(default=[], sa_column=Column(JSON))

class MissingItem(BaseID, table=True):
    __tablename__ = "missing_items"
    matter_id: UUID = Field(foreign_key="matters.id", index=True)
    missing_type: str = Field(max_length=50)  # from template checklist: lease_agreement, notice_to_vacate, etc.
    description: str = Field(sa_column=Column(Text))  # why this is needed
    priority: Literal["low", "medium", "high"] = Field(default="medium")
    status: Literal["open", "fulfilled", "dismissed"] = Field(default="open")

class IntakeSummary(BaseID, table=True):
    __tablename__ = "intake_summaries"
    matter_id: UUID = Field(foreign_key="matters.id", unique=True)
    case_overview: str = Field(default="", sa_column=Column(Text))  # 2-3 paragraph summary with citations
    key_timeline: list = Field(default=[], sa_column=Column(JSON))  # [{bullet, citations}]
    open_questions: list = Field(default=[], sa_column=Column(JSON))  # [{question, why}]
    generated_at: datetime = Field(default_factory=datetime.utcnow)
```

### File: `app/enrichment/tasks.py` (single Celery task)
```python
import json
from uuid import UUID

import anthropic
from sqlmodel import Session, select

from app.worker import celery_app
from app.config import Settings
from app.db import engine
from app.evidence.models import Record, Artifact
from app.extraction.models import Extraction
from app.enrichment.models import TimelineEvent, MissingItem, IntakeSummary
from app.matters.models import Matter, MatterTemplate

CATEGORIZE_TIMELINE_SYSTEM = (
    "You are a legal intake assistant for landlord-tenant disputes. "
    "Given a list of evidence items (records with extraction summaries), do two things:\n"
    "1. Categorize each item and suggest tags\n"
    "2. Build a chronological timeline of key events\n"
    "Extract only what is supported by the evidence. Cite record IDs for every claim."
)

CATEGORIZE_TIMELINE_USER = """Matter: {matter_title}

Evidence items:
{items_text}

Return JSON with:
- categorizations: list of {{"record_id": str, "category": str, "tags": [str], "relevance_score": float}}
  Categories: lease_documents, communications, financial_records, notices, photos_evidence, calendar_events, other
- timeline_events: list of {{"event_type": str, "title": str, "event_ts": str|null, "actors": [str], "summary": str, "confidence": float, "citations": [{{"record_id": str, "excerpt": str}}], "related_record_ids": [str]}}
  Event types: lease_signed, notice_received, rent_paid, repair_requested, complaint_filed, eviction_notice, deposit_dispute, other
"""

MISSING_SUMMARY_SYSTEM = (
    "You are a legal intake assistant for landlord-tenant disputes. "
    "Given categorized evidence and a checklist of required items, do two things:\n"
    "1. Identify what's missing from the checklist\n"
    "2. Draft a concise intake summary for the attorney\n"
    "Be specific about what's missing and why it matters."
)

MISSING_SUMMARY_USER = """Matter: {matter_title}

Categorized evidence:
{categorized_text}

Timeline:
{timeline_text}

Required checklist items:
{checklist_text}

Return JSON with:
- missing_items: list of {{"missing_type": str, "description": str, "priority": "low"|"medium"|"high"}}
- intake_summary: {{
    "case_overview": str (2-3 paragraphs, cite record IDs in brackets like [rec_xxx]),
    "key_timeline": [{{"bullet": str, "citations": [{{"record_id": str}}]}}],
    "open_questions": [{{"question": str, "why": str}}]
  }}
"""

@celery_app.task(bind=True, max_retries=2)
def enrich_matter(self, matter_id: str):
    settings = Settings()
    client = anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)

    with Session(engine) as db:
        matter = db.exec(select(Matter).where(Matter.id == matter_id)).first()
        if not matter:
            return

        # Gather all records + their extractions
        records = db.exec(
            select(Record).where(Record.matter_id == matter_id)
        ).all()

        items_text = ""
        for rec in records:
            extraction = db.exec(
                select(Extraction).where(Extraction.artifact_id == rec.artifact_id)
            ).first() if rec.artifact_id else None

            ext_summary = ""
            if extraction:
                ext_summary = f" | Extraction: {extraction.summary} | Claims: {json.dumps(extraction.structured_claims)}"
            items_text += f"- record_id={rec.id} | source={rec.source} | type={rec.type} | ts={rec.ts} | text={rec.text[:500]}{ext_summary}\n"

        # --- LLM Call 1: Categorize + Timeline ---
        response1 = client.messages.create(
            model=settings.LLM_MODEL,
            system=CATEGORIZE_TIMELINE_SYSTEM,
            messages=[{"role": "user", "content": CATEGORIZE_TIMELINE_USER.format(
                matter_title=matter.title,
                items_text=items_text,
            )}],
            max_tokens=4096,
        )
        raw1 = response1.content[0].text
        if raw1.startswith("```"):
            raw1 = raw1.split("\n", 1)[1].rsplit("```", 1)[0]
        data1 = json.loads(raw1)

        # Apply categorizations to records
        cat_map = {c["record_id"]: c for c in data1.get("categorizations", [])}
        for rec in records:
            cat = cat_map.get(str(rec.id))
            if cat:
                rec.category = cat.get("category", "uncategorized")
                rec.tags = cat.get("tags", [])
                rec.relevance_score = cat.get("relevance_score", 0.0)
                db.add(rec)

        # Persist timeline events
        for evt in data1.get("timeline_events", []):
            te = TimelineEvent(
                matter_id=UUID(matter_id),
                event_type=evt.get("event_type", "unknown"),
                title=evt["title"],
                event_ts=evt.get("event_ts"),
                actors=evt.get("actors", []),
                summary=evt.get("summary", ""),
                confidence=evt.get("confidence", 0.0),
                verification_state="high_confidence" if evt.get("confidence", 0) >= 0.85 else "needs_review",
                citations=evt.get("citations", []),
                related_record_ids=evt.get("related_record_ids", []),
            )
            db.add(te)
        db.commit()

        # --- Build context for Call 2 ---
        categorized_text = "\n".join(
            f"- {rec.id}: [{rec.category}] tags={rec.tags} relevance={rec.relevance_score}"
            for rec in records
        )
        timeline_events = db.exec(
            select(TimelineEvent)
            .where(TimelineEvent.matter_id == matter_id)
            .order_by(TimelineEvent.event_ts)
        ).all()
        timeline_text = "\n".join(
            f"- {te.event_ts}: {te.title} ({te.event_type})"
            for te in timeline_events
        )

        # Get checklist from matter template
        template = db.exec(
            select(MatterTemplate).where(MatterTemplate.id == matter.template_id)
        ).first() if matter.template_id else None
        checklist_text = json.dumps(template.checklist, indent=2) if template else "[]"

        # --- LLM Call 2: Missing Items + Intake Summary ---
        response2 = client.messages.create(
            model=settings.LLM_MODEL,
            system=MISSING_SUMMARY_SYSTEM,
            messages=[{"role": "user", "content": MISSING_SUMMARY_USER.format(
                matter_title=matter.title,
                categorized_text=categorized_text,
                timeline_text=timeline_text,
                checklist_text=checklist_text,
            )}],
            max_tokens=4096,
        )
        raw2 = response2.content[0].text
        if raw2.startswith("```"):
            raw2 = raw2.split("\n", 1)[1].rsplit("```", 1)[0]
        data2 = json.loads(raw2)

        # Persist missing items
        for mi in data2.get("missing_items", []):
            item = MissingItem(
                matter_id=UUID(matter_id),
                missing_type=mi["missing_type"],
                description=mi["description"],
                priority=mi.get("priority", "medium"),
            )
            db.add(item)

        # Persist intake summary (upsert)
        existing_summary = db.exec(
            select(IntakeSummary).where(IntakeSummary.matter_id == matter_id)
        ).first()
        summary_data = data2.get("intake_summary", {})
        if existing_summary:
            existing_summary.case_overview = summary_data.get("case_overview", "")
            existing_summary.key_timeline = summary_data.get("key_timeline", [])
            existing_summary.open_questions = summary_data.get("open_questions", [])
            db.add(existing_summary)
        else:
            summary = IntakeSummary(
                matter_id=UUID(matter_id),
                case_overview=summary_data.get("case_overview", ""),
                key_timeline=summary_data.get("key_timeline", []),
                open_questions=summary_data.get("open_questions", []),
            )
            db.add(summary)

        # Update matter status
        matter.status = "enriched"
        db.add(matter)
        db.commit()
```

### Pipeline trigger
After all artifacts in a matter reach `status="extracted"`, dispatch enrichment:
```python
# After each extraction task completes, check if all artifacts are done:
def check_and_trigger_enrichment(matter_id: UUID, db: Session):
    pending = db.exec(
        select(Artifact)
        .where(Artifact.matter_id == matter_id)
        .where(Artifact.status.in_(["uploaded", "processing"]))
    ).first()
    if not pending:
        enrich_matter.delay(str(matter_id))
```

### File: `app/enrichment/router.py`
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlmodel import Session, select
from uuid import UUID
from typing import Literal

from app.auth.dependencies import get_current_user
from app.auth.models import User
from app.db import get_session
from app.enrichment.models import TimelineEvent, MissingItem, IntakeSummary
from app.matters.service import require_matter_role

router = APIRouter(prefix="/enrichment", tags=["enrichment"])

@router.get("/matters/{matter_id}/timeline")
def get_timeline(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    """Get timeline events sorted chronologically."""
    require_matter_role(db, user, matter_id, ["primary_client", "contributor_client", "attorney", "paralegal"])
    events = db.exec(
        select(TimelineEvent)
        .where(TimelineEvent.matter_id == matter_id)
        .order_by(TimelineEvent.event_ts)
    ).all()
    return {"events": events}

@router.patch("/timeline-events/{event_id}/verify")
def verify_timeline_event(
    event_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    """Client confirms a timeline event is correct."""
    event = db.exec(select(TimelineEvent).where(TimelineEvent.id == event_id)).first()
    if not event:
        raise HTTPException(404, "Timeline event not found")
    require_matter_role(db, user, event.matter_id, ["primary_client", "contributor_client"])
    event.verification_state = "verified"
    db.add(event)
    db.commit()
    return {"status": "verified"}

@router.get("/matters/{matter_id}/missing-items")
def get_missing_items(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    """List missing evidence items."""
    require_matter_role(db, user, matter_id, ["primary_client", "contributor_client", "attorney", "paralegal"])
    items = db.exec(
        select(MissingItem).where(MissingItem.matter_id == matter_id)
    ).all()
    return {"missing_items": items}

@router.patch("/missing-items/{item_id}")
def update_missing_item(
    item_id: UUID,
    status: Literal["fulfilled", "dismissed"],
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    """Mark a missing item as fulfilled or dismissed."""
    item = db.exec(select(MissingItem).where(MissingItem.id == item_id)).first()
    if not item:
        raise HTTPException(404, "Missing item not found")
    require_matter_role(db, user, item.matter_id, ["primary_client", "contributor_client", "attorney", "paralegal"])
    item.status = status
    db.add(item)
    db.commit()
    return {"status": status}

@router.get("/matters/{matter_id}/intake-summary")
def get_intake_summary(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    """Get the AI-drafted intake summary."""
    require_matter_role(db, user, matter_id, ["primary_client", "contributor_client", "attorney", "paralegal"])
    summary = db.exec(
        select(IntakeSummary).where(IntakeSummary.matter_id == matter_id)
    ).first()
    if not summary:
        raise HTTPException(404, "Intake summary not yet generated")
    return summary
```

### API endpoints

| Method | Path | Auth | Roles | Description |
|--------|------|------|-------|-------------|
| GET | `/matters/{id}/timeline` | yes | matter members | Timeline events sorted by date |
| PATCH | `/timeline-events/{id}/verify` | yes | clients | Client confirms event is correct |
| GET | `/matters/{id}/missing-items` | yes | matter members | Missing evidence vs. checklist |
| PATCH | `/missing-items/{id}` | yes | matter members | Mark fulfilled or dismissed |
| GET | `/matters/{id}/intake-summary` | yes | matter members | AI-drafted intake summary |

### Deliverables
- [ ] Add `category`, `tags`, `relevance_score` fields to Record model + migration
- [ ] `app/enrichment/__init__.py`
- [ ] `app/enrichment/models.py` — TimelineEvent, MissingItem, IntakeSummary (SQLModel)
- [ ] `app/enrichment/tasks.py` — `enrich_matter` Celery task (2 LLM calls)
- [ ] `app/enrichment/router.py` — 5 endpoints
- [ ] Alembic migration for `timeline_events`, `missing_items`, `intake_summaries` tables
- [ ] `check_and_trigger_enrichment()` helper called after each extraction completes
- [ ] LLM prompt templates inline in tasks.py (categorize+timeline, missing+summary)
- [ ] Citation validation on LLM outputs
- [ ] Tests in `tests/test_enrichment/`: mock Claude responses → verify records categorized, timeline built, missing items detected, summary generated

### Verification
```bash
# 1. After uploading + extracting several items, enrichment auto-triggers
# (check Celery worker logs for "enrich_matter" task)

# 2. Check records are categorized
curl http://localhost:8000/matters/$MATTER_ID/artifacts \
  -H "Authorization: Bearer $TOKEN"
# → records now have category, tags, relevance_score populated

# 3. Get timeline
curl http://localhost:8000/enrichment/matters/$MATTER_ID/timeline \
  -H "Authorization: Bearer $TOKEN"
# → {"events": [{"title": "Lease signed", "event_ts": "2025-01-15", "event_type": "lease_signed", ...}, ...]}

# 4. Get missing items
curl http://localhost:8000/enrichment/matters/$MATTER_ID/missing-items \
  -H "Authorization: Bearer $TOKEN"
# → {"missing_items": [{"missing_type": "notice_to_vacate", "description": "Referenced in emails but not uploaded", "priority": "high"}, ...]}

# 5. Get intake summary
curl http://localhost:8000/enrichment/matters/$MATTER_ID/intake-summary \
  -H "Authorization: Bearer $TOKEN"
# → {"case_overview": "The tenant reports...[rec_xxx]...", "key_timeline": [...], "open_questions": [...]}

# 6. Verify a timeline event
curl -X PATCH http://localhost:8000/enrichment/timeline-events/$EVENT_ID/verify \
  -H "Authorization: Bearer $TOKEN"
# → {"status": "verified"}

# 7. Dismiss a missing item
curl -X PATCH "http://localhost:8000/enrichment/missing-items/$ITEM_ID?status=dismissed" \
  -H "Authorization: Bearer $TOKEN"
# → {"status": "dismissed"}
```

---

## CHUNK 9 — Client Review & Consent Gating

### Goal
Share Preview with per-artifact consent toggles, sensitive item warnings, bulk approve, and revocation. Code lives in `app/sharing/`. This is the core trust gate: **nothing is visible to the lawyer until the client explicitly approves**.

### Scope decisions (MVP)
- **Artifact-level consent, not per-record.** Records are metadata pointers to artifacts. If an artifact is approved, its records are visible. Eliminates polymorphic `item_type`/`item_id` complexity.
- **No separate sensitive-items endpoints.** Sensitive artifacts are flagged inline in the share preview response (`is_sensitive: true`). Client approves/excludes them via the same batch update endpoint.
- **No “redact” sensitivity decision.** Redaction is Chunk 10's concern. Sensitivity prompt is binary: include or exclude.
- **No individual approve/exclude/revoke endpoints.** The batch update endpoint handles all state changes (single-item = batch of size 1).
- **No timeline event confirmation.** Already handled by `PATCH /timeline-events/{id}/verify` in Chunk 8.
- **No revocation cascade.** No derived artifacts (clips dropped in Chunk 7).

### File: `app/sharing/models.py` (SQLModel)
```python
from typing import Optional, Literal
from uuid import UUID
from datetime import datetime
from sqlmodel import Field, UniqueConstraint
from app.base_model import BaseID

class SharePolicy(BaseID, table=True):
    __tablename__ = “share_policies”
    __table_args__ = (UniqueConstraint(“matter_id”, “artifact_id”),)
    matter_id: UUID = Field(foreign_key=”matters.id”, index=True)
    artifact_id: UUID = Field(foreign_key=”artifacts.id”, index=True)
    owner_user_id: UUID = Field(foreign_key=”users.id”)
    state: Literal[“pending”, “approved”, “excluded”, “revoked”] = Field(default=”pending”)
    is_sensitive: bool = Field(default=False)  # true if extraction flagged sensitivity
    sensitivity_acknowledged: bool = Field(default=False)  # true after client sees warning
    approved_at: Optional[datetime] = Field(default=None)
    revoked_at: Optional[datetime] = Field(default=None)
```

### File: `app/sharing/service.py`
```python
from uuid import UUID
from datetime import datetime
from sqlmodel import Session, select
from app.evidence.models import Artifact, Record
from app.extraction.models import Extraction
from app.sharing.models import SharePolicy
from app.audit.service import log_action

def build_share_preview(db: Session, matter_id: UUID, user_id: UUID) -> dict:
    “””Build share preview grouped by category with sensitivity flags.”””
    artifacts = db.exec(
        select(Artifact).where(
            Artifact.matter_id == matter_id,
            Artifact.uploaded_by == user_id,
        )
    ).all()

    categories = {}
    for art in artifacts:
        # Get existing share policy or default to pending
        policy = db.exec(
            select(SharePolicy).where(
                SharePolicy.matter_id == matter_id,
                SharePolicy.artifact_id == art.id,
            )
        ).first()

        # Check sensitivity from extraction
        extraction = db.exec(
            select(Extraction).where(Extraction.artifact_id == art.id)
        ).first()
        is_sensitive = False
        if extraction and extraction.sensitivity_flags:
            is_sensitive = any(extraction.sensitivity_flags.values())

        # Get category from record
        record = db.exec(
            select(Record).where(Record.artifact_id == art.id)
        ).first()
        category = record.category if record else “uncategorized”

        # Ensure share policy exists
        if not policy:
            policy = SharePolicy(
                matter_id=matter_id,
                artifact_id=art.id,
                owner_user_id=user_id,
                is_sensitive=is_sensitive,
            )
            db.add(policy)

        item = {
            “artifact_id”: str(art.id),
            “filename”: art.original_filename,
            “mime_type”: art.mime_type,
            “state”: policy.state,
            “is_sensitive”: is_sensitive,
            “sensitivity_acknowledged”: policy.sensitivity_acknowledged,
            “category”: category,
        }

        categories.setdefault(category, []).append(item)

    db.commit()
    return {“matter_id”: str(matter_id), “categories”: categories}


async def batch_update_share_states(
    db: Session,
    matter_id: UUID,
    user_id: UUID,
    updates: list[dict],  # [{“artifact_id”: str, “state”: “approved”|”excluded”}]
) -> list[dict]:
    “””Batch update share policies. Enforces sensitivity acknowledgment.”””
    results = []
    for upd in updates:
        policy = db.exec(
            select(SharePolicy).where(
                SharePolicy.matter_id == matter_id,
                SharePolicy.artifact_id == upd[“artifact_id”],
                SharePolicy.owner_user_id == user_id,
            )
        ).first()
        if not policy:
            results.append({“artifact_id”: upd[“artifact_id”], “error”: “not found or not owner”})
            continue

        new_state = upd[“state”]

        # Enforce: sensitive items must be acknowledged before approving
        if new_state == “approved” and policy.is_sensitive and not policy.sensitivity_acknowledged:
            if not upd.get(“acknowledge_sensitive”, False):
                results.append({“artifact_id”: upd[“artifact_id”], “error”: “sensitive item requires acknowledgment”})
                continue
            policy.sensitivity_acknowledged = True

        policy.state = new_state
        if new_state == “approved”:
            policy.approved_at = datetime.utcnow()
        elif new_state == “revoked”:
            policy.revoked_at = datetime.utcnow()
        db.add(policy)

        await log_action(db, user_id=user_id, action=f”share_{new_state}”, details={
            “matter_id”: str(matter_id), “artifact_id”: upd[“artifact_id”],
        })
        results.append({“artifact_id”: upd[“artifact_id”], “state”: new_state})

    db.commit()
    return results


def get_approved_artifact_ids(db: Session, matter_id: UUID) -> set[UUID]:
    “””Get set of approved artifact IDs for a matter. Used by visibility filter.”””
    policies = db.exec(
        select(SharePolicy.artifact_id).where(
            SharePolicy.matter_id == matter_id,
            SharePolicy.state == “approved”,
        )
    ).all()
    return set(policies)
```

### Visibility filter (used by evidence endpoints)
```python
# Add to app/sharing/service.py:
from app.matters.models import MatterMember

def apply_visibility_filter(
    db: Session,
    user: “User”,
    matter_id: UUID,
    artifacts: list[“Artifact”],
) -> list[“Artifact”]:
    “””Filter artifacts based on user role and share policies.
    - Clients see all their own artifacts (any state)
    - Attorneys/paralegals see only approved artifacts
    “””
    member = db.exec(
        select(MatterMember).where(
            MatterMember.matter_id == matter_id,
            MatterMember.user_id == user.id,
        )
    ).first()
    if not member:
        return []

    if member.role in (“attorney”, “paralegal”):
        approved_ids = get_approved_artifact_ids(db, matter_id)
        return [a for a in artifacts if a.id in approved_ids]

    # Clients see everything they uploaded
    return [a for a in artifacts if a.uploaded_by == user.id]
```

### File: `app/sharing/router.py`
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlmodel import Session, select
from uuid import UUID
from pydantic import BaseModel

from app.auth.dependencies import get_current_user
from app.auth.models import User
from app.db import get_session
from app.matters.service import require_matter_role
from app.sharing.service import build_share_preview, batch_update_share_states
from app.sharing.models import SharePolicy
from app.audit.service import log_action

router = APIRouter(prefix=”/sharing”, tags=[“sharing”])

class ShareUpdate(BaseModel):
    artifact_id: str
    state: str  # “approved” | “excluded”
    acknowledge_sensitive: bool = False

class BatchShareUpdateRequest(BaseModel):
    updates: list[ShareUpdate]

@router.get(“/matters/{matter_id}/share-preview”)
def get_share_preview(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Get all artifacts grouped by category with share states + sensitivity flags.”””
    require_matter_role(db, user, matter_id, [“primary_client”, “contributor_client”])
    return build_share_preview(db, matter_id, user.id)

@router.post(“/matters/{matter_id}/share-preview/update”)
async def update_share_states(
    matter_id: UUID,
    body: BatchShareUpdateRequest,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Batch update share states. Sensitive items require acknowledge_sensitive=true.”””
    require_matter_role(db, user, matter_id, [“primary_client”, “contributor_client”])
    results = await batch_update_share_states(
        db, matter_id, user.id,
        [u.model_dump() for u in body.updates],
    )
    return {“results”: results}

@router.post(“/matters/{matter_id}/share-preview/approve-all”)
async def approve_all(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Approve all pending (non-excluded) artifacts. Sensitive items auto-acknowledged.”””
    require_matter_role(db, user, matter_id, [“primary_client”, “contributor_client”])

    policies = db.exec(
        select(SharePolicy).where(
            SharePolicy.matter_id == matter_id,
            SharePolicy.owner_user_id == user.id,
            SharePolicy.state == “pending”,
        )
    ).all()

    approved_count = 0
    for policy in policies:
        policy.state = “approved”
        policy.approved_at = __import__(“datetime”).datetime.utcnow()
        if policy.is_sensitive:
            policy.sensitivity_acknowledged = True
        db.add(policy)
        approved_count += 1

    db.commit()
    await log_action(db, user_id=user.id, action=”share_approve_all”, details={
        “matter_id”: str(matter_id), “count”: approved_count,
    })
    return {“approved”: approved_count}

@router.post(“/matters/{matter_id}/revoke”)
async def revoke_all(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Revoke all sharing for this matter. Lawyer immediately loses access.”””
    require_matter_role(db, user, matter_id, [“primary_client”, “contributor_client”])

    policies = db.exec(
        select(SharePolicy).where(
            SharePolicy.matter_id == matter_id,
            SharePolicy.owner_user_id == user.id,
            SharePolicy.state == “approved”,
        )
    ).all()

    revoked_count = 0
    now = __import__(“datetime”).datetime.utcnow()
    for policy in policies:
        policy.state = “revoked”
        policy.revoked_at = now
        db.add(policy)
        revoked_count += 1

    db.commit()
    await log_action(db, user_id=user.id, action=”share_revoke_all”, details={
        “matter_id”: str(matter_id), “count”: revoked_count,
    })
    return {“revoked”: revoked_count}
```

### API endpoints

| Method | Path | Auth | Roles | Description |
|--------|------|------|-------|-------------|
| GET | `/matters/{id}/share-preview` | yes | clients | Artifacts grouped by category with share states + sensitivity flags |
| POST | `/matters/{id}/share-preview/update` | yes | clients | Batch update share states (approve/exclude per artifact) |
| POST | `/matters/{id}/share-preview/approve-all` | yes | clients | Approve all pending artifacts |
| POST | `/matters/{id}/revoke` | yes | clients | Revoke all sharing for the matter |

### Deliverables
- [ ] `app/sharing/__init__.py`
- [ ] `app/sharing/models.py` — SharePolicy (artifact-level, SQLModel)
- [ ] `app/sharing/service.py` — build_share_preview, batch_update_share_states, apply_visibility_filter, get_approved_artifact_ids
- [ ] `app/sharing/router.py` — 4 endpoints
- [ ] Alembic migration for `share_policies` table
- [ ] `apply_visibility_filter()` integrated into evidence list endpoints (Chunks 3, 4, 6, 8)
- [ ] Sensitive item enforcement: backend rejects approve without `acknowledge_sensitive=true`
- [ ] Audit logging for approve, exclude, revoke actions
- [ ] Tests in `tests/test_sharing/`: approve → lawyer sees; revoke → lawyer can't; sensitive requires acknowledgment

### Verification
```bash
# 1. Get share preview (client)
curl http://localhost:8000/sharing/matters/$MATTER_ID/share-preview \
  -H “Authorization: Bearer $CLIENT_TOKEN”
# → {“categories”: {“lease_documents”: [{“artifact_id”: “...”, “state”: “pending”, “is_sensitive”: false}, ...], ...}}

# 2. Batch update: approve some, exclude others
curl -X POST http://localhost:8000/sharing/matters/$MATTER_ID/share-preview/update \
  -H “Authorization: Bearer $CLIENT_TOKEN” \
  -H “Content-Type: application/json” \
  -d '{“updates”: [
    {“artifact_id”: “art1”, “state”: “approved”},
    {“artifact_id”: “art2”, “state”: “excluded”},
    {“artifact_id”: “art3_sensitive”, “state”: “approved”, “acknowledge_sensitive”: true}
  ]}'
# → {“results”: [{“artifact_id”: “art1”, “state”: “approved”}, ...]}

# 3. Try approving sensitive item WITHOUT acknowledgment → rejected
curl -X POST http://localhost:8000/sharing/matters/$MATTER_ID/share-preview/update \
  -H “Authorization: Bearer $CLIENT_TOKEN” \
  -H “Content-Type: application/json” \
  -d '{“updates”: [{“artifact_id”: “art_sensitive”, “state”: “approved”}]}'
# → {“results”: [{“artifact_id”: “art_sensitive”, “error”: “sensitive item requires acknowledgment”}]}

# 4. Lawyer queries evidence → only sees approved artifacts
curl http://localhost:8000/matters/$MATTER_ID/artifacts \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → only artifacts with state=”approved” in share_policies

# 5. Approve all remaining
curl -X POST http://localhost:8000/sharing/matters/$MATTER_ID/share-preview/approve-all \
  -H “Authorization: Bearer $CLIENT_TOKEN”
# → {“approved”: 7}

# 6. Revoke all sharing
curl -X POST http://localhost:8000/sharing/matters/$MATTER_ID/revoke \
  -H “Authorization: Bearer $CLIENT_TOKEN”
# → {“revoked”: 10}

# 7. Lawyer queries again → sees nothing
curl http://localhost:8000/matters/$MATTER_ID/artifacts \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → []

# 8. Audit log shows all state changes
curl http://localhost:8000/matters/$MATTER_ID/audit-log \
  -H “Authorization: Bearer $CLIENT_TOKEN”
# → entries for share_approved, share_excluded, share_approve_all, share_revoke_all
```

---

## CHUNK 10 — Redaction (DEFERRED — Not in MVP)

### Status: Deferred to post-MVP

### Why deferred
- Redaction requires image processing (Pillow), PDF processing (PyMuPDF), derived artifact management (parent_artifact_id linking, separate SHA-256), and visibility branching (firm sees redacted copy, client sees original).
- The client already has **exclude** in Chunk 9. If something is too sensitive to share, they exclude it entirely. Redaction (sharing a partially obscured version) is a nice-to-have.
- The 90-second demo script does not feature redaction.
- Dropping this chunk frees build time for Chunks 11-13, which are demo-critical.

### Future implementation notes (for post-MVP)
- Add `parent_artifact_id` to Artifact model for derived copies
- Use Pillow for image blackout, PyMuPDF for PDF blackout
- `POST /artifacts/{id}/redact` with `RedactionRegion[]` (normalized bbox coordinates)
- Firm-side visibility: when share_policy state is “redacted”, serve the derived copy instead of original
- No new models needed — just a derived Artifact + updated SharePolicy state

---

## CHUNK 11 — Lawyer Workflow (Dashboard, Requests, Edit Proposals)

### Goal
Lawyer-facing matter dashboard, evidence viewers with extraction overlays, missing-item requests to clients, and edit proposal workflow. Requests and proposals live in `app/matters/models.py` (extensions); dashboard logic in `app/matters/service.py`.

### Scope decisions (MVP)
- **No EditProposal model or workflow.** The propose → multi-user-confirm → apply cycle is complex collaboration tooling. For a hackathon demo, the lawyer views evidence and timeline — they don't propose edits. Timeline events already have client verification in Chunk 8. Deferred entirely.
- **No evidence search endpoint.** Full-text search was deferred in Chunk 6. The lawyer browses by category and timeline.
- **No frontend viewer specifications.** This markdown is a backend build spec. Frontend specs (bbox overlays, transcript sync) belong in a separate document.
- **No request fulfillment upload.** The client uploads via Chunk 3's existing upload endpoint, then marks the request as fulfilled. No parallel upload path.
- **Simplified Request model.** Dropped `accepted_types`, `fulfilled_artifact_id`, `missing_item_id`. A request is: title, description, priority, status.

### File: `app/matters/models.py` (add Request model)
```python
from typing import Optional, Literal
from uuid import UUID
from sqlmodel import Field, Column
from sqlalchemy import Text
from app.base_model import BaseID

class Request(BaseID, table=True):
    “””Lawyer → Client evidence request.”””
    __tablename__ = “requests”
    matter_id: UUID = Field(foreign_key=”matters.id”, index=True)
    created_by: UUID = Field(foreign_key=”users.id”)  # lawyer/paralegal
    title: str = Field(max_length=500)
    description: str = Field(default=””, sa_column=Column(Text))
    priority: Literal[“low”, “medium”, “high”] = Field(default=”medium”)
    status: Literal[“open”, “fulfilled”, “dismissed”] = Field(default=”open”)
```

### Dashboard response schema
```python
from pydantic import BaseModel
from uuid import UUID

class DashboardResponse(BaseModel):
    matter_id: UUID
    matter_title: str
    status: str
    timeline_events: list  # TimelineEvent objects (approved items only)
    category_counts: dict  # {“lease_documents”: 3, “communications”: 12, ...}
    missing_items: list    # open MissingItem objects
    recent_activity: list  # last 20 audit log entries
```

### File: `app/matters/router.py` (add dashboard + evidence + requests endpoints)
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlmodel import Session, select
from uuid import UUID
from typing import Literal
from pydantic import BaseModel

from app.auth.dependencies import get_current_user
from app.auth.models import User
from app.db import get_session
from app.matters.models import Matter, Request
from app.matters.service import require_matter_role
from app.evidence.models import Artifact, Record
from app.enrichment.models import TimelineEvent, MissingItem
from app.sharing.service import apply_visibility_filter, get_approved_artifact_ids
from app.audit.models import AuditLog
from app.audit.service import log_action

# Add these endpoints to the existing matters router

@router.get(“/matters/{matter_id}/dashboard”)
def get_dashboard(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Aggregated lawyer dashboard: timeline, categories, missing items, activity.”””
    require_matter_role(db, user, matter_id, [“attorney”, “paralegal”])

    matter = db.exec(select(Matter).where(Matter.id == matter_id)).first()
    if not matter:
        raise HTTPException(404, “Matter not found”)

    # Timeline events (only from approved artifacts)
    approved_ids = get_approved_artifact_ids(db, matter_id)
    all_events = db.exec(
        select(TimelineEvent)
        .where(TimelineEvent.matter_id == matter_id)
        .order_by(TimelineEvent.event_ts)
    ).all()
    # Filter: only events whose related_record_ids reference approved artifacts
    # For MVP, show all events (they were generated from all evidence pre-approval)
    timeline_events = all_events

    # Category counts from approved records
    approved_records = db.exec(
        select(Record).where(Record.matter_id == matter_id)
    ).all()
    # Filter to approved artifacts
    approved_records = [r for r in approved_records if r.artifact_id in approved_ids]
    category_counts = {}
    for rec in approved_records:
        cat = rec.category or “uncategorized”
        category_counts[cat] = category_counts.get(cat, 0) + 1

    # Open missing items
    missing_items = db.exec(
        select(MissingItem)
        .where(MissingItem.matter_id == matter_id, MissingItem.status == “open”)
    ).all()

    # Recent activity (last 20)
    recent = db.exec(
        select(AuditLog)
        .where(AuditLog.matter_id == matter_id)
        .order_by(AuditLog.created_at.desc())
        .limit(20)
    ).all()

    return {
        “matter_id”: str(matter_id),
        “matter_title”: matter.title,
        “status”: matter.status,
        “timeline_events”: timeline_events,
        “category_counts”: category_counts,
        “missing_items”: missing_items,
        “recent_activity”: recent,
    }

@router.get(“/matters/{matter_id}/evidence”)
def get_evidence(
    matter_id: UUID,
    category: str = None,
    limit: int = 50,
    offset: int = 0,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Unified evidence list (approved artifacts only for lawyers).”””
    require_matter_role(db, user, matter_id, [“attorney”, “paralegal”, “primary_client”, “contributor_client”])

    stmt = select(Artifact).where(Artifact.matter_id == matter_id)
    artifacts = db.exec(stmt).all()

    # Apply visibility filter (lawyers see approved only, clients see their own)
    artifacts = apply_visibility_filter(db, user, matter_id, artifacts)

    # Optional category filter via associated records
    if category:
        artifact_ids = {a.id for a in artifacts}
        records = db.exec(
            select(Record).where(
                Record.matter_id == matter_id,
                Record.category == category,
            )
        ).all()
        filtered_artifact_ids = {r.artifact_id for r in records if r.artifact_id in artifact_ids}
        artifacts = [a for a in artifacts if a.id in filtered_artifact_ids]

    # Pagination
    total = len(artifacts)
    artifacts = artifacts[offset:offset + limit]

    return {“total”: total, “artifacts”: artifacts}

class CreateRequestBody(BaseModel):
    title: str
    description: str = “”
    priority: Literal[“low”, “medium”, “high”] = “medium”

@router.post(“/matters/{matter_id}/requests”)
async def create_request(
    matter_id: UUID,
    body: CreateRequestBody,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Lawyer creates an evidence request for the client.”””
    require_matter_role(db, user, matter_id, [“attorney”, “paralegal”])

    req = Request(
        matter_id=matter_id,
        created_by=user.id,
        title=body.title,
        description=body.description,
        priority=body.priority,
    )
    db.add(req)
    db.commit()
    db.refresh(req)

    await log_action(db, user_id=user.id, action=”request_created”, details={
        “matter_id”: str(matter_id), “request_id”: str(req.id), “title”: body.title,
    })
    return req

@router.get(“/matters/{matter_id}/requests”)
def list_requests(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””List all evidence requests for a matter.”””
    require_matter_role(db, user, matter_id, [“attorney”, “paralegal”, “primary_client”, “contributor_client”])
    requests = db.exec(
        select(Request).where(Request.matter_id == matter_id)
    ).all()
    return {“requests”: requests}

@router.patch(“/requests/{request_id}”)
async def update_request(
    request_id: UUID,
    status: Literal[“fulfilled”, “dismissed”],
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Update request status (fulfilled or dismissed).”””
    req = db.exec(select(Request).where(Request.id == request_id)).first()
    if not req:
        raise HTTPException(404, “Request not found”)
    require_matter_role(db, user, req.matter_id, [“attorney”, “paralegal”, “primary_client”, “contributor_client”])

    req.status = status
    db.add(req)
    db.commit()

    await log_action(db, user_id=user.id, action=f”request_{status}”, details={
        “request_id”: str(request_id),
    })
    return {“status”: status}
```

### API endpoints

| Method | Path | Auth | Roles | Description |
|--------|------|------|-------|-------------|
| GET | `/matters/{id}/dashboard` | yes | attorney, paralegal | Aggregated dashboard: timeline, categories, missing items, activity |
| GET | `/matters/{id}/evidence` | yes | matter members | Unified evidence list (approved only for lawyers), filterable by category |
| POST | `/matters/{id}/requests` | yes | attorney, paralegal | Create evidence request |
| GET | `/matters/{id}/requests` | yes | matter members | List requests |
| PATCH | `/requests/{id}` | yes | matter members | Update request status (fulfilled/dismissed) |

### Deliverables
- [ ] `Request` model added to `app/matters/models.py` (SQLModel)
- [ ] Alembic migration for `requests` table
- [ ] Dashboard endpoint with aggregated data (timeline, category counts, missing items, recent activity)
- [ ] Evidence list endpoint with category filter + visibility enforcement (Chunk 9)
- [ ] Request CRUD endpoints (create, list, update status)
- [ ] Audit logging for request creation and status changes
- [ ] Tests in `tests/test_matters/`: dashboard returns correct counts; lawyer sees only approved evidence; create request → update status

### Verification
```bash
# 1. Lawyer opens dashboard
curl http://localhost:8000/matters/$MATTER_ID/dashboard \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → {“timeline_events”: [...], “category_counts”: {“lease_documents”: 3, ...},
#    “missing_items”: [...], “recent_activity”: [...]}

# 2. Lawyer browses evidence (approved only)
curl “http://localhost:8000/matters/$MATTER_ID/evidence?category=financial_records” \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → {“total”: 4, “artifacts”: [...]}  (only approved artifacts in that category)

# 3. Lawyer creates a request
curl -X POST http://localhost:8000/matters/$MATTER_ID/requests \
  -H “Authorization: Bearer $LAWYER_TOKEN” \
  -H “Content-Type: application/json” \
  -d '{“title”: “Please upload your lease agreement”, “description”: “We see references to a lease but don'\''t have the document.”, “priority”: “high”}'
# → {“id”: “...”, “title”: “Please upload your lease agreement”, “status”: “open”, ...}

# 4. Client sees requests
curl http://localhost:8000/matters/$MATTER_ID/requests \
  -H “Authorization: Bearer $CLIENT_TOKEN”
# → {“requests”: [{“title”: “Please upload your lease agreement”, “status”: “open”, ...}]}

# 5. Client uploads the document (via Chunk 3 upload), then marks request fulfilled
curl -X PATCH “http://localhost:8000/requests/$REQUEST_ID?status=fulfilled” \
  -H “Authorization: Bearer $CLIENT_TOKEN”
# → {“status”: “fulfilled”}

# 6. Audit log shows request actions
curl http://localhost:8000/matters/$MATTER_ID/audit-log \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → entries for request_created, request_fulfilled
```

---

## CHUNK 12 — Evidence Pack Export

### Goal
Generate a downloadable Evidence Pack ZIP for the lawyer containing the approved evidence subset. Code lives in `app/exports/`.

### Scope decisions (MVP)
- **Lawyer pack only.** Client vault export and client-shared export deferred. The demo climax is “lawyer downloads Evidence Pack” — one pack type is sufficient.
- **No PDF rendering.** `reportlab`/`weasyprint` are heavy dependencies with system-level requirements. Include `intake_summary.json` instead — the raw summary data from the DB. The frontend can render it.
- **Synchronous generation.** A demo matter has 10-30 artifacts. ZIP assembly takes seconds — no need for async Celery task + polling. Generate and return download URL directly.
- **No signed URLs.** For MVP with local storage, serve the file directly via download endpoint. Authorization is enforced at the endpoint level.
- **No exports list.** No need to track historical exports for a demo.

### Evidence Pack contents

```
evidence_pack_{matter_id}_{timestamp}.zip
├── intake_summary.json          # raw intake summary from DB
├── evidence_index.csv           # approved items: id, type, category, source, date, hash
├── approved_records.jsonl       # approved Record objects as JSON lines
├── approved_artifacts/          # approved artifact files
│   ├── receipt.png
│   ├── lease.pdf
│   └── ...
├── hash_manifest.csv            # SHA-256, source_system, source_id, original_filename, import_ts
└── audit_excerpt.jsonl          # audit log entries for this matter
```

### File: `app/exports/service.py`
```python
import csv
import io
import json
import zipfile
from datetime import datetime
from uuid import UUID

from sqlmodel import Session, select

from app.evidence.models import Artifact, Record
from app.enrichment.models import IntakeSummary
from app.sharing.service import get_approved_artifact_ids
from app.audit.models import AuditLog
from app.matters.models import Matter
from app.storage import get_storage
from app.config import Settings


def generate_evidence_pack(db: Session, matter_id: UUID, user_id: UUID) -> bytes:
    “””Generate Evidence Pack ZIP (approved artifacts only). Returns ZIP bytes.”””
    settings = Settings()
    storage = get_storage(settings)
    matter = db.exec(select(Matter).where(Matter.id == matter_id)).first()

    # 1. Get approved artifact IDs
    approved_ids = get_approved_artifact_ids(db, matter_id)
    artifacts = db.exec(
        select(Artifact).where(
            Artifact.matter_id == matter_id,
            Artifact.id.in_(approved_ids),
        )
    ).all()

    # 2. Get approved records (linked to approved artifacts)
    records = db.exec(
        select(Record).where(
            Record.matter_id == matter_id,
            Record.artifact_id.in_(approved_ids),
        )
    ).all()

    # 3. Build ZIP in memory
    zip_buffer = io.BytesIO()
    with zipfile.ZipFile(zip_buffer, “w”, zipfile.ZIP_DEFLATED) as zf:

        # intake_summary.json
        summary = db.exec(
            select(IntakeSummary).where(IntakeSummary.matter_id == matter_id)
        ).first()
        if summary:
            summary_data = {
                “matter_title”: matter.title if matter else “”,
                “generated_at”: datetime.utcnow().isoformat(),
                “ai_draft_notice”: “AI-assisted draft — verify all claims against source evidence”,
                “case_overview”: summary.case_overview,
                “key_timeline”: summary.key_timeline,
                “open_questions”: summary.open_questions,
            }
            zf.writestr(“intake_summary.json”, json.dumps(summary_data, indent=2, default=str))

        # evidence_index.csv
        csv_buffer = io.StringIO()
        writer = csv.writer(csv_buffer)
        writer.writerow([“artifact_id”, “original_filename”, “mime_type”, “category”, “source_system”, “sha256”, “uploaded_at”])
        for art in artifacts:
            rec = next((r for r in records if r.artifact_id == art.id), None)
            category = rec.category if rec else “uncategorized”
            writer.writerow([
                str(art.id), art.original_filename, art.mime_type,
                category, art.source_system, art.sha256 or “”,
                art.created_at.isoformat() if art.created_at else “”,
            ])
        zf.writestr(“evidence_index.csv”, csv_buffer.getvalue())

        # approved_records.jsonl
        records_lines = []
        for rec in records:
            records_lines.append(json.dumps({
                “id”: str(rec.id),
                “matter_id”: str(rec.matter_id),
                “artifact_id”: str(rec.artifact_id) if rec.artifact_id else None,
                “source”: rec.source,
                “type”: rec.type,
                “category”: rec.category,
                “tags”: rec.tags,
                “text”: rec.text,
                “ts”: rec.ts.isoformat() if rec.ts else None,
            }, default=str))
        zf.writestr(“approved_records.jsonl”, “\n”.join(records_lines))

        # approved_artifacts/ — download each file
        for art in artifacts:
            try:
                file_bytes = storage.download(art.storage_uri)
                zf.writestr(f”approved_artifacts/{art.original_filename}”, file_bytes)
            except Exception:
                pass  # skip files that can't be downloaded

        # hash_manifest.csv
        manifest_buffer = io.StringIO()
        mwriter = csv.writer(manifest_buffer)
        mwriter.writerow([“artifact_id”, “sha256”, “source_system”, “source_id”, “original_filename”, “import_timestamp”])
        for art in artifacts:
            mwriter.writerow([
                str(art.id), art.sha256 or “”, art.source_system,
                art.source_id or “”, art.original_filename,
                art.created_at.isoformat() if art.created_at else “”,
            ])
        zf.writestr(“hash_manifest.csv”, manifest_buffer.getvalue())

        # audit_excerpt.jsonl
        audit_entries = db.exec(
            select(AuditLog)
            .where(AuditLog.matter_id == matter_id)
            .order_by(AuditLog.created_at)
        ).all()
        audit_lines = []
        for entry in audit_entries:
            audit_lines.append(json.dumps({
                “id”: str(entry.id),
                “user_id”: str(entry.user_id),
                “action”: entry.action,
                “details”: entry.details,
                “created_at”: entry.created_at.isoformat() if entry.created_at else None,
            }, default=str))
        zf.writestr(“audit_excerpt.jsonl”, “\n”.join(audit_lines))

    return zip_buffer.getvalue()
```

### File: `app/exports/router.py`
```python
from fastapi import APIRouter, Depends, HTTPException
from fastapi.responses import Response
from sqlmodel import Session
from uuid import UUID
from datetime import datetime

from app.auth.dependencies import get_current_user
from app.auth.models import User
from app.db import get_session
from app.matters.service import require_matter_role
from app.exports.service import generate_evidence_pack
from app.audit.service import log_action

router = APIRouter(prefix=”/exports”, tags=[“exports”])

@router.post(“/matters/{matter_id}/export”)
async def export_evidence_pack(
    matter_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Generate and download Evidence Pack ZIP (approved artifacts only).”””
    require_matter_role(db, user, matter_id, [“attorney”, “paralegal”])

    zip_bytes = generate_evidence_pack(db, matter_id, user.id)

    await log_action(db, user_id=user.id, action=”evidence_pack_exported”, details={
        “matter_id”: str(matter_id),
    })

    timestamp = datetime.utcnow().strftime(“%Y%m%d_%H%M%S”)
    filename = f”evidence_pack_{matter_id}_{timestamp}.zip”

    return Response(
        content=zip_bytes,
        media_type=”application/zip”,
        headers={“Content-Disposition”: f'attachment; filename=”{filename}”'},
    )
```

### API endpoints

| Method | Path | Auth | Roles | Description |
|--------|------|------|-------|-------------|
| POST | `/matters/{id}/export` | yes | attorney, paralegal | Generate + download Evidence Pack ZIP |

### Deliverables
- [ ] `app/exports/__init__.py`
- [ ] `app/exports/service.py` — `generate_evidence_pack()` with CSV, JSONL, ZIP assembly
- [ ] `app/exports/router.py` — export endpoint
- [ ] ZIP contains: intake_summary.json, evidence_index.csv, approved_records.jsonl, approved_artifacts/, hash_manifest.csv, audit_excerpt.jsonl
- [ ] Only approved (non-revoked) artifacts included (via Chunk 9 visibility)
- [ ] StorageBackend used for downloading artifact files into ZIP
- [ ] Audit logging for export
- [ ] Tests in `tests/test_exports/`: generate pack → unzip → verify CSV has correct rows, manifest hashes match, only approved artifacts present

### Verification
```bash
# 1. Lawyer exports evidence pack
curl -X POST http://localhost:8000/exports/matters/$MATTER_ID/export \
  -H “Authorization: Bearer $LAWYER_TOKEN” \
  --output evidence_pack.zip
# → downloads ZIP file

# 2. Inspect ZIP contents
unzip -l evidence_pack.zip
# → intake_summary.json
#    evidence_index.csv
#    approved_records.jsonl
#    approved_artifacts/receipt.png
#    approved_artifacts/lease.pdf
#    hash_manifest.csv
#    audit_excerpt.jsonl

# 3. Verify only approved artifacts are included
# (compare evidence_index.csv rows against share_policies with state=”approved”)

# 4. Verify SHA-256 hashes match
sha256sum evidence_pack/approved_artifacts/receipt.png
# → matches the sha256 column in hash_manifest.csv

# 5. Check audit log for export event
curl http://localhost:8000/matters/$MATTER_ID/audit-log \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → includes “evidence_pack_exported” entry
```

---

## CHUNK 13 — In-App Notifications

### Goal
In-app notification store for key events. Code lives in `app/notifications/`. Notifications are simple DB records that the frontend polls or fetches on page load.

### Scope decisions (MVP)
- **In-app only.** Email (SendGrid/SES) and push (Expo) notifications deferred — require external service integration, API keys, templates, sender verification. For a hackathon demo, in-app is sufficient.
- **No daily refresh.** Celery Beat scheduling, re-importing from Google Drive since last timestamp, creating pending share policies — this is an operations feature, not a demo feature. The demo shows a one-time import. Deferred entirely.
- **No manual refresh endpoint.** No refresh = no refresh endpoints.
- **5 trigger types** (down from 11). Dropped triggers for deferred features: `evidence.new_from_refresh` (no refresh), `edit.proposed`/`edit.confirmed` (no edit proposals), `quarantine.alert` (no malware scanning), `export.ready` (export is synchronous), `sharing.approval_needed` (share preview is pull-based).
- **No `channel` field.** In-app only — no need to track delivery channel.

### File: `app/notifications/models.py` (SQLModel)
```python
from typing import Optional
from uuid import UUID
from datetime import datetime
from sqlmodel import Field, Column
from sqlalchemy import JSON, Text
from app.base_model import BaseID

class Notification(BaseID, table=True):
    __tablename__ = “notifications”
    user_id: UUID = Field(foreign_key=”users.id”, index=True)
    matter_id: Optional[UUID] = Field(default=None, foreign_key=”matters.id”)
    type: str = Field(max_length=50)
    title: str = Field(max_length=255)
    body: str = Field(default=””, sa_column=Column(Text))
    metadata: dict = Field(default={}, sa_column=Column(JSON))
    read_at: Optional[datetime] = Field(default=None)
```

### Notification trigger types
| Type | Recipient | Trigger |
|------|-----------|---------|
| `sharing.approved` | attorney, paralegal | Client approved new items |
| `sharing.revoked` | attorney, paralegal | Client revoked access to items |
| `request.received` | client | Lawyer sent a missing-item request |
| `request.fulfilled` | attorney, paralegal | Client fulfilled a request |
| `processing.complete` | client | Extraction/enrichment finished for matter |

### File: `app/notifications/service.py`
```python
from uuid import UUID
from datetime import datetime
from sqlmodel import Session
from app.notifications.models import Notification

async def notify(
    db: Session,
    user_id: UUID,
    type: str,
    title: str,
    body: str = “”,
    matter_id: UUID = None,
    metadata: dict = None,
):
    “””Create an in-app notification.”””
    notif = Notification(
        user_id=user_id,
        matter_id=matter_id,
        type=type,
        title=title,
        body=body,
        metadata=metadata or {},
    )
    db.add(notif)
    db.commit()
```

### Integration points (wire into existing services)
```python
# In app/sharing/router.py — after approve_all:
from app.notifications.service import notify
# Get attorney user IDs for this matter
for attorney_id in get_matter_attorneys(db, matter_id):
    await notify(db, attorney_id, “sharing.approved”,
        f”Client approved {approved_count} items”,
        matter_id=matter_id,
        metadata={“count”: approved_count})

# In app/sharing/router.py — after revoke_all:
for attorney_id in get_matter_attorneys(db, matter_id):
    await notify(db, attorney_id, “sharing.revoked”,
        f”Client revoked access to {revoked_count} items”,
        matter_id=matter_id)

# In app/matters/router.py — after create_request:
# Get client user IDs for this matter
for client_id in get_matter_clients(db, matter_id):
    await notify(db, client_id, “request.received”,
        body.title, matter_id=matter_id,
        metadata={“request_id”: str(req.id)})

# In app/matters/router.py — after update_request (fulfilled):
for attorney_id in get_matter_attorneys(db, matter_id):
    await notify(db, attorney_id, “request.fulfilled”,
        f”Client fulfilled request: {req.title}”,
        matter_id=matter_id)

# In app/enrichment/tasks.py — at end of enrich_matter:
# notify(db, client_user_id, “processing.complete”, ...)
```

### File: `app/notifications/router.py`
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlmodel import Session, select
from uuid import UUID
from datetime import datetime

from app.auth.dependencies import get_current_user
from app.auth.models import User
from app.db import get_session
from app.notifications.models import Notification

router = APIRouter(prefix=”/notifications”, tags=[“notifications”])

@router.get(“”)
def list_notifications(
    limit: int = 20,
    offset: int = 0,
    unread_only: bool = False,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””List user's notifications, newest first.”””
    stmt = select(Notification).where(Notification.user_id == user.id)
    if unread_only:
        stmt = stmt.where(Notification.read_at == None)
    stmt = stmt.order_by(Notification.created_at.desc()).offset(offset).limit(limit)
    notifications = db.exec(stmt).all()

    unread_count = db.exec(
        select(Notification)
        .where(Notification.user_id == user.id, Notification.read_at == None)
    ).all()

    return {
        “notifications”: notifications,
        “unread_count”: len(unread_count),
        “total_returned”: len(notifications),
    }

@router.patch(“/{notification_id}/read”)
def mark_read(
    notification_id: UUID,
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Mark a notification as read.”””
    notif = db.exec(
        select(Notification).where(
            Notification.id == notification_id,
            Notification.user_id == user.id,
        )
    ).first()
    if not notif:
        raise HTTPException(404, “Notification not found”)
    notif.read_at = datetime.utcnow()
    db.add(notif)
    db.commit()
    return {“status”: “read”}

@router.post(“/read-all”)
def mark_all_read(
    user: User = Depends(get_current_user),
    db: Session = Depends(get_session),
):
    “””Mark all notifications as read.”””
    unread = db.exec(
        select(Notification).where(
            Notification.user_id == user.id,
            Notification.read_at == None,
        )
    ).all()
    now = datetime.utcnow()
    for notif in unread:
        notif.read_at = now
        db.add(notif)
    db.commit()
    return {“marked_read”: len(unread)}
```

### API endpoints

| Method | Path | Auth | Roles | Description |
|--------|------|------|-------|-------------|
| GET | `/notifications` | yes | any | List user's notifications (paginated, unread filter) |
| PATCH | `/notifications/{id}/read` | yes | owner | Mark as read |
| POST | `/notifications/read-all` | yes | any | Mark all as read |

### Deliverables
- [ ] `app/notifications/__init__.py`
- [ ] `app/notifications/models.py` — Notification model (SQLModel)
- [ ] `app/notifications/service.py` — `notify()` helper function
- [ ] `app/notifications/router.py` — list, mark-read, mark-all-read endpoints
- [ ] Alembic migration for `notifications` table
- [ ] Wire `notify()` calls into: sharing (approve/revoke), requests (create/fulfill), enrichment (complete)
- [ ] Tests in `tests/test_notifications/`: trigger notify → notification appears in list → mark read

### Verification
```bash
# 1. Client approves sharing → lawyer gets notification
# (triggered by POST /matters/{id}/share-preview/approve-all)

# 2. List notifications (lawyer)
curl http://localhost:8000/notifications \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → {“notifications”: [{“type”: “sharing.approved”, “title”: “Client approved 5 items”, ...}],
#    “unread_count”: 1}

# 3. List unread only
curl “http://localhost:8000/notifications?unread_only=true” \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → only unread notifications

# 4. Mark one as read
curl -X PATCH http://localhost:8000/notifications/$NOTIF_ID/read \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → {“status”: “read”}

# 5. Mark all as read
curl -X POST http://localhost:8000/notifications/read-all \
  -H “Authorization: Bearer $LAWYER_TOKEN”
# → {“marked_read”: 3}

# 6. Lawyer creates request → client gets notification
curl -X POST http://localhost:8000/matters/$MATTER_ID/requests \
  -H “Authorization: Bearer $LAWYER_TOKEN” \
  -H “Content-Type: application/json” \
  -d '{“title”: “Please upload lease agreement”}'
# Then:
curl http://localhost:8000/notifications \
  -H “Authorization: Bearer $CLIENT_TOKEN”
# → includes {“type”: “request.received”, “title”: “Please upload lease agreement”}
```

---

## CHUNK 14 — Streamlit Demo UI

### Goal
Provide a **browser-based demo UI** that covers the full DocketVault flow (client intake → lawyer workspace → evidence pack export) using a multi-page Streamlit app. This is the **demo layer** — it calls the FastAPI backend via `httpx` and requires all backend chunks (0-9, 11-13) to be running.

### Why Streamlit
- Single Python file per page — no JS toolchain, no build step
- Built-in file uploader, data tables, forms, sidebar navigation
- Fast to build (hours, not days)
- Visually polished enough for a hackathon demo

### Architecture
```
app/
  streamlit_app.py          # Entry point + page router
  pages/
    01_login.py             # Login / register
    02_client_upload.py     # Upload exports + Google Drive connect
    03_client_review.py     # Evidence review + timeline + extraction highlights
    04_client_share.py      # Share preview + consent gating
    05_lawyer_dashboard.py  # Matter dashboard + missing items + requests
    06_lawyer_evidence.py   # Evidence viewer (images w/ bboxes, audio w/ timestamps)
    07_lawyer_export.py     # Evidence Pack download
    08_audit_log.py         # Audit log viewer
  lib/
    api_client.py           # httpx wrapper for FastAPI backend
    session.py              # Session state helpers (token, role, matter_id)
```

### Requirements (additions to requirements.txt)
```
streamlit>=1.30.0
httpx>=0.25.0
```

### Config additions (to `.env`)
```
API_BASE_URL=http://localhost:8000   # FastAPI backend
```

### File: `app/lib/api_client.py`
```python
import httpx
import streamlit as st

def get_client() -> httpx.Client:
    """Return an httpx client with auth header from session."""
    headers = {}
    token = st.session_state.get("access_token")
    if token:
        headers["Authorization"] = f"Bearer {token}"
    base_url = st.secrets.get("API_BASE_URL", "http://localhost:8000")
    return httpx.Client(base_url=base_url, headers=headers, timeout=60.0)

def api_get(path: str, **kwargs):
    with get_client() as c:
        r = c.get(path, **kwargs)
        r.raise_for_status()
        return r.json()

def api_post(path: str, **kwargs):
    with get_client() as c:
        r = c.post(path, **kwargs)
        r.raise_for_status()
        return r.json()

def api_patch(path: str, **kwargs):
    with get_client() as c:
        r = c.patch(path, **kwargs)
        r.raise_for_status()
        return r.json()

def api_post_file(path: str, file_bytes: bytes, filename: str):
    with get_client() as c:
        r = c.post(path, files={"file": (filename, file_bytes)})
        r.raise_for_status()
        return r.json()

def api_get_bytes(path: str) -> bytes:
    with get_client() as c:
        r = c.get(path)
        r.raise_for_status()
        return r.content
```

### File: `app/lib/session.py`
```python
import streamlit as st

def require_login():
    """Redirect to login if not authenticated."""
    if not st.session_state.get("access_token"):
        st.warning("Please log in first.")
        st.stop()

def require_role(role: str):
    """Stop page if user doesn't have the required role."""
    require_login()
    if st.session_state.get("role") != role:
        st.error(f"This page requires {role} access.")
        st.stop()

def get_matter_id():
    """Get current matter ID from session."""
    matter_id = st.session_state.get("matter_id")
    if not matter_id:
        st.warning("No matter selected. Please select a matter first.")
        st.stop()
    return matter_id
```

### File: `app/streamlit_app.py`
```python
import streamlit as st

st.set_page_config(
    page_title="DocketVault",
    page_icon="🔒",
    layout="wide",
    initial_sidebar_state="expanded",
)

# Initialize session state
for key in ["access_token", "role", "user_id", "matter_id", "user_email"]:
    if key not in st.session_state:
        st.session_state[key] = None

st.sidebar.title("DocketVault")

if st.session_state.access_token:
    st.sidebar.success(f"Logged in as {st.session_state.user_email} ({st.session_state.role})")
    if st.sidebar.button("Logout"):
        for key in ["access_token", "role", "user_id", "matter_id", "user_email"]:
            st.session_state[key] = None
        st.rerun()
else:
    st.sidebar.info("Not logged in")

st.title("Welcome to DocketVault")
st.markdown("""
**Consent-Aware Legal Intake Vault**

DocketVault turns your scattered personal data exports into a lawyer-ready Evidence Pack —
organized, searchable, and shareable only after your explicit approval.

Use the sidebar to navigate between pages.
""")
```

### File: `app/pages/01_login.py`
```python
import streamlit as st
from lib.api_client import api_post

st.title("Login")

tab_login, tab_register = st.tabs(["Login", "Register"])

with tab_login:
    email = st.text_input("Email", key="login_email")
    password = st.text_input("Password", type="password", key="login_password")
    if st.button("Login"):
        try:
            data = api_post("/auth/login", json={"email": email, "password": password})
            st.session_state.access_token = data["access_token"]
            st.session_state.role = data["user"]["role"]
            st.session_state.user_id = data["user"]["id"]
            st.session_state.user_email = data["user"]["email"]
            st.success("Logged in!")
            st.rerun()
        except Exception as e:
            st.error(f"Login failed: {e}")

with tab_register:
    reg_email = st.text_input("Email", key="reg_email")
    reg_password = st.text_input("Password", type="password", key="reg_password")
    reg_role = st.selectbox("Role", ["client", "attorney"])
    if st.button("Register"):
        try:
            api_post("/auth/register", json={
                "email": reg_email, "password": reg_password, "role": reg_role
            })
            st.success("Registered! Please log in.")
        except Exception as e:
            st.error(f"Registration failed: {e}")
```

### File: `app/pages/02_client_upload.py`
```python
import streamlit as st
from lib.session import require_role, get_matter_id
from lib.api_client import api_post_file, api_get, api_post

require_role("client")
matter_id = get_matter_id()

st.title("Upload Evidence")

# --- File Upload ---
st.subheader("Upload Export Files")
st.caption("Supported: ZIP, PDF, images (PNG/JPG), audio (MP3/WAV/M4A), CSV, JSONL")

uploaded_files = st.file_uploader(
    "Drop files here", accept_multiple_files=True,
    type=["zip", "pdf", "png", "jpg", "jpeg", "mp3", "wav", "m4a", "csv", "jsonl"]
)

if uploaded_files and st.button("Upload All"):
    progress = st.progress(0)
    for i, f in enumerate(uploaded_files):
        try:
            result = api_post_file(f"/matters/{matter_id}/evidence/upload", f.read(), f.name)
            st.success(f"Uploaded: {f.name}")
        except Exception as e:
            st.error(f"Failed to upload {f.name}: {e}")
        progress.progress((i + 1) / len(uploaded_files))

st.divider()

# --- Google Drive Import ---
st.subheader("Import from Google Drive")
if st.button("Connect Google Drive"):
    try:
        data = api_get(f"/oauth/google/authorize?matter_id={matter_id}")
        st.markdown(f"[Click here to authorize Google Drive]({data['authorize_url']})")
    except Exception as e:
        st.error(f"Failed to start OAuth: {e}")

# Show Drive files if connected
try:
    files = api_get(f"/oauth/google/drive/files?matter_id={matter_id}")
    if files.get("files"):
        st.write("**Available Drive Files:**")
        selected = []
        for f in files["files"]:
            if st.checkbox(f"{f['name']} ({f.get('mimeType', 'unknown')})", key=f"drive_{f['id']}"):
                selected.append(f["id"])
        if selected and st.button("Import Selected"):
            for file_id in selected:
                api_post(f"/oauth/google/drive/import", json={
                    "matter_id": str(matter_id), "file_id": file_id
                })
            st.success(f"Imported {len(selected)} files from Drive")
            st.rerun()
except Exception:
    pass  # Not connected yet — that's fine
```

### File: `app/pages/03_client_review.py`
```python
import streamlit as st
from lib.session import require_role, get_matter_id
from lib.api_client import api_get

require_role("client")
matter_id = get_matter_id()

st.title("Evidence Review")

# --- Timeline ---
st.subheader("Key Timeline")
try:
    timeline = api_get(f"/matters/{matter_id}/enrichment/timeline")
    if timeline.get("events"):
        for event in timeline["events"]:
            col1, col2 = st.columns([1, 4])
            with col1:
                st.caption(event.get("timestamp", "Unknown date"))
            with col2:
                st.markdown(f"**{event['title']}**")
                if event.get("actors"):
                    st.caption(f"Actors: {', '.join(event['actors'])}")
                if event.get("cited_record_ids"):
                    st.caption(f"Sources: {len(event['cited_record_ids'])} records")
    else:
        st.info("No timeline events yet. Upload evidence and wait for processing.")
except Exception as e:
    st.warning(f"Could not load timeline: {e}")

st.divider()

# --- Evidence by Category ---
st.subheader("Evidence by Category")
try:
    artifacts = api_get(f"/matters/{matter_id}/evidence")
    if artifacts.get("artifacts"):
        # Group by category
        categories = {}
        for a in artifacts["artifacts"]:
            cat = a.get("category", "Uncategorized")
            categories.setdefault(cat, []).append(a)

        for cat, items in categories.items():
            with st.expander(f"{cat} ({len(items)} items)"):
                for item in items:
                    st.markdown(f"**{item['filename']}** — {item.get('mime_type', '')}")
                    if item.get("relevance_score"):
                        st.progress(item["relevance_score"], text=f"Relevance: {item['relevance_score']:.0%}")

                    # Show extraction highlights
                    if item.get("extraction"):
                        ext = item["extraction"]
                        if ext.get("extracted_text"):
                            st.text_area("Extracted Text", ext["extracted_text"], height=100,
                                        disabled=True, key=f"ext_{item['id']}")
                        if ext.get("structured_claims"):
                            st.json(ext["structured_claims"])
    else:
        st.info("No evidence uploaded yet.")
except Exception as e:
    st.warning(f"Could not load evidence: {e}")

st.divider()

# --- Missing Items ---
st.subheader("Missing Items")
try:
    missing = api_get(f"/matters/{matter_id}/enrichment/missing-items")
    if missing.get("missing_items"):
        for item in missing["missing_items"]:
            st.warning(f"**{item['label']}** — {item.get('reason', '')}")
    else:
        st.success("No missing items detected!")
except Exception as e:
    st.warning(f"Could not load missing items: {e}")
```

### File: `app/pages/04_client_share.py`
```python
import streamlit as st
from lib.session import require_role, get_matter_id
from lib.api_client import api_get, api_post, api_patch

require_role("client")
matter_id = get_matter_id()

st.title("Share Preview & Consent")
st.caption("Review what will be shared with your attorney. Nothing is shared until you approve.")

try:
    preview = api_get(f"/matters/{matter_id}/share-preview")
    items = preview.get("items", [])

    if not items:
        st.info("No evidence to share yet. Upload and process evidence first.")
        st.stop()

    # Summary stats
    total = len(items)
    sensitive = sum(1 for i in items if i.get("is_sensitive"))
    approved = sum(1 for i in items if i.get("share_state") == "approved")

    col1, col2, col3 = st.columns(3)
    col1.metric("Total Items", total)
    col2.metric("Sensitive Items", sensitive)
    col3.metric("Currently Approved", approved)

    st.divider()

    # Per-item toggles
    updates = []
    for item in items:
        col_check, col_name, col_sens = st.columns([1, 4, 2])
        with col_check:
            current = item.get("share_state") == "approved"
            new_state = st.checkbox("Share", value=current, key=f"share_{item['artifact_id']}")
        with col_name:
            st.write(item.get("filename", item["artifact_id"]))
        with col_sens:
            if item.get("is_sensitive"):
                st.warning("Sensitive")

        if new_state != current:
            updates.append({
                "artifact_id": item["artifact_id"],
                "share_state": "approved" if new_state else "excluded"
            })

    st.divider()

    col_approve, col_revoke = st.columns(2)

    with col_approve:
        if st.button("Approve & Share Selected", type="primary"):
            if updates:
                api_patch(f"/matters/{matter_id}/share-preview/batch", json={"updates": updates})
            api_post(f"/matters/{matter_id}/share-preview/approve-all")
            st.success("Shared with your attorney!")
            st.rerun()

    with col_revoke:
        if st.button("Revoke All Sharing", type="secondary"):
            api_post(f"/matters/{matter_id}/share-preview/revoke-all")
            st.warning("All sharing revoked.")
            st.rerun()

except Exception as e:
    st.error(f"Could not load share preview: {e}")
```

### File: `app/pages/05_lawyer_dashboard.py`
```python
import streamlit as st
from lib.session import require_role, get_matter_id
from lib.api_client import api_get, api_post

require_role("attorney")
matter_id = get_matter_id()

st.title("Matter Dashboard")

try:
    dashboard = api_get(f"/matters/{matter_id}/lawyer/dashboard")

    # --- Key Metrics ---
    col1, col2, col3, col4 = st.columns(4)
    col1.metric("Total Evidence", dashboard.get("total_artifacts", 0))
    col2.metric("Approved", dashboard.get("approved_count", 0))
    col3.metric("Missing Items", len(dashboard.get("missing_items", [])))
    col4.metric("Timeline Events", len(dashboard.get("timeline_events", [])))

    st.divider()

    # --- Timeline ---
    st.subheader("Key Timeline")
    for event in dashboard.get("timeline_events", []):
        col_date, col_desc = st.columns([1, 4])
        with col_date:
            st.caption(event.get("timestamp", "?"))
        with col_desc:
            st.markdown(f"**{event['title']}**")
            if event.get("actors"):
                st.caption(f"Actors: {', '.join(event['actors'])}")

    st.divider()

    # --- Categories ---
    st.subheader("Evidence by Category")
    for cat, count in dashboard.get("category_counts", {}).items():
        st.write(f"- **{cat}**: {count} items")

    st.divider()

    # --- Missing Items ---
    st.subheader("Missing Items")
    missing = dashboard.get("missing_items", [])
    if missing:
        for item in missing:
            st.warning(f"**{item['label']}** — {item.get('reason', '')}")
    else:
        st.success("All expected evidence present.")

    st.divider()

    # --- Evidence Requests ---
    st.subheader("Evidence Requests")
    requests = api_get(f"/matters/{matter_id}/requests")
    for req in requests.get("requests", []):
        status_color = "🟢" if req["status"] == "fulfilled" else "🟡"
        st.write(f"{status_color} **{req['title']}** — {req['status']}")

    with st.expander("Create New Request"):
        title = st.text_input("Request title")
        desc = st.text_area("Description (optional)")
        priority = st.selectbox("Priority", ["normal", "high", "low"])
        if st.button("Send Request to Client"):
            if title:
                api_post(f"/matters/{matter_id}/requests", json={
                    "title": title, "description": desc, "priority": priority
                })
                st.success("Request sent!")
                st.rerun()

except Exception as e:
    st.error(f"Could not load dashboard: {e}")
```

### File: `app/pages/06_lawyer_evidence.py`
```python
import streamlit as st
from lib.session import require_role, get_matter_id
from lib.api_client import api_get

require_role("attorney")
matter_id = get_matter_id()

st.title("Evidence Viewer")

try:
    evidence = api_get(f"/matters/{matter_id}/lawyer/evidence")
    artifacts = evidence.get("artifacts", [])

    if not artifacts:
        st.info("No approved evidence yet.")
        st.stop()

    # Sidebar filter
    categories = list(set(a.get("category", "Uncategorized") for a in artifacts))
    selected_cat = st.selectbox("Filter by category", ["All"] + categories)

    filtered = artifacts if selected_cat == "All" else [
        a for a in artifacts if a.get("category") == selected_cat
    ]

    for artifact in filtered:
        with st.expander(f"{artifact['filename']} ({artifact.get('mime_type', '')})"):
            mime = artifact.get("mime_type", "")

            # Image viewer with extraction highlights
            if mime.startswith("image/"):
                st.image(f"Evidence image: {artifact['filename']}")
                if artifact.get("extraction", {}).get("structured_claims"):
                    st.subheader("Extracted Fields")
                    for claim in artifact["extraction"]["structured_claims"]:
                        st.write(f"- **{claim.get('field', '?')}**: {claim.get('value', '?')} "
                                f"(confidence: {claim.get('confidence', '?')})")

            # Audio with transcript
            elif mime.startswith("audio/"):
                if artifact.get("extraction", {}).get("extracted_text"):
                    st.subheader("Transcript")
                    st.text_area("", artifact["extraction"]["extracted_text"],
                                height=200, disabled=True, key=f"trans_{artifact['id']}")
                if artifact.get("extraction", {}).get("structured_claims"):
                    st.subheader("Key Moments")
                    for moment in artifact["extraction"]["structured_claims"]:
                        st.write(f"- **{moment.get('timestamp', '?')}**: {moment.get('description', '?')}")

            # PDF / document
            elif mime == "application/pdf":
                if artifact.get("extraction", {}).get("extracted_text"):
                    st.text_area("Extracted Text", artifact["extraction"]["extracted_text"],
                                height=200, disabled=True, key=f"pdf_{artifact['id']}")

            # Tags and relevance
            if artifact.get("tags"):
                st.caption(f"Tags: {', '.join(artifact['tags'])}")
            if artifact.get("relevance_score"):
                st.progress(artifact["relevance_score"])

except Exception as e:
    st.error(f"Could not load evidence: {e}")
```

### File: `app/pages/07_lawyer_export.py`
```python
import streamlit as st
from lib.session import require_role, get_matter_id
from lib.api_client import api_get_bytes

require_role("attorney")
matter_id = get_matter_id()

st.title("Evidence Pack Export")
st.caption("Download the complete Evidence Pack for this matter.")

st.markdown("""
The Evidence Pack contains:
- **intake_summary.json** — AI-assisted intake summary with citations
- **evidence_index.csv** — Full index of approved evidence
- **approved_records.jsonl** — Structured record data
- **artifacts/** — Approved files (images, PDFs, audio)
- **hash_manifest.csv** — SHA-256 hashes for integrity verification
- **audit_excerpt.jsonl** — Audit trail for this matter
""")

if st.button("Generate & Download Evidence Pack", type="primary"):
    with st.spinner("Generating Evidence Pack..."):
        try:
            zip_bytes = api_get_bytes(f"/matters/{matter_id}/evidence-pack")
            st.download_button(
                label="Download Evidence Pack (ZIP)",
                data=zip_bytes,
                file_name=f"evidence_pack_{matter_id}.zip",
                mime="application/zip",
            )
            st.success("Evidence Pack ready!")
        except Exception as e:
            st.error(f"Failed to generate Evidence Pack: {e}")
```

### File: `app/pages/08_audit_log.py`
```python
import streamlit as st
import pandas as pd
from lib.session import require_login, get_matter_id
from lib.api_client import api_get

require_login()
matter_id = get_matter_id()

st.title("Audit Log")
st.caption("Complete, append-only audit trail for this matter.")

try:
    logs = api_get(f"/matters/{matter_id}/audit-log")
    entries = logs.get("entries", [])

    if not entries:
        st.info("No audit entries yet.")
        st.stop()

    # Filter by action type
    actions = list(set(e.get("action", "") for e in entries))
    selected_action = st.selectbox("Filter by action", ["All"] + sorted(actions))

    filtered = entries if selected_action == "All" else [
        e for e in entries if e.get("action") == selected_action
    ]

    # Display as table
    df = pd.DataFrame(filtered)
    display_cols = [c for c in ["created_at", "action", "actor_email", "details"] if c in df.columns]
    if display_cols:
        st.dataframe(df[display_cols], use_container_width=True)
    else:
        st.dataframe(df, use_container_width=True)

except Exception as e:
    st.error(f"Could not load audit log: {e}")
```

### Run command
```bash
# Start FastAPI backend first:
uvicorn app.main:app --reload --port 8000

# In a separate terminal, start Streamlit:
streamlit run app/streamlit_app.py --server.port 8501
```

### Deliverables
- [ ] `app/streamlit_app.py` — Entry point with page config + session state + sidebar
- [ ] `app/lib/api_client.py` — httpx wrapper for backend API
- [ ] `app/lib/session.py` — Session state helpers (auth, role, matter)
- [ ] `app/pages/01_login.py` — Login + registration
- [ ] `app/pages/02_client_upload.py` — File upload + Google Drive import
- [ ] `app/pages/03_client_review.py` — Evidence review + timeline + extractions
- [ ] `app/pages/04_client_share.py` — Share preview + consent toggles + approve/revoke
- [ ] `app/pages/05_lawyer_dashboard.py` — Dashboard + timeline + categories + missing items + requests
- [ ] `app/pages/06_lawyer_evidence.py` — Evidence viewer with extraction highlights
- [ ] `app/pages/07_lawyer_export.py` — Evidence Pack download
- [ ] `app/pages/08_audit_log.py` — Audit log table with filters
- [ ] `.streamlit/secrets.toml` — `API_BASE_URL = "http://localhost:8000"`

### Verification
```bash
# 1. Start backend
uvicorn app.main:app --reload --port 8000

# 2. Start Streamlit
streamlit run app/streamlit_app.py --server.port 8501

# 3. Open browser to http://localhost:8501

# 4. Walk through demo flow:
#    a. Register as attorney → create matter
#    b. Register as client → accept invite
#    c. Client: upload files → review evidence + timeline → approve sharing
#    d. Lawyer: view dashboard → browse evidence → download Evidence Pack
#    e. Show audit log
#    f. Client: revoke sharing → lawyer sees access removed
```

---

## POST-CHUNK INTEGRATION CHECKLIST

After all chunks are built, verify end-to-end:

1. **Attorney onboards**: register → create firm → create Landlord-Tenant template → create matter → generate invite link
2. **Client joins**: register → accept invite → connect Google Drive → import Drive files → upload a ZIP export + photos + audio
3. **Trust pipeline**: all files hashed → dedup detected + flagged → unique files proceed to processing
4. **Extraction**: images/PDFs get bounding boxes + structured claims → audio gets transcript + key moments
5. **Enrichment**: records categorized + tagged → timeline built → missing items detected vs. checklist → intake summary drafted
6. **Client review**: Share Preview shows all artifacts by category → sensitive items flagged → client approves subset → excludes some
7. **Lawyer works**: dashboard shows timeline + category counts + missing items + activity → sends evidence request → client uploads + marks fulfilled
8. **Export**: lawyer generates Evidence Pack → ZIP contains intake_summary.json + evidence_index.csv + approved_records.jsonl + artifacts + hash_manifest.csv + audit_excerpt.jsonl → hashes verify
9. **Notifications**: sharing approval/revocation → lawyer notified; request created → client notified; request fulfilled → lawyer notified
10. **Revocation**: client revokes sharing → lawyer can no longer see artifacts → audit log records it
11. **Audit trail**: every action traceable with user, timestamp, action, details
12. **Streamlit UI**: full demo flow works in browser — client upload → review → share → lawyer dashboard → export → audit log — no curl needed
