# CAMPUS FINDER AI
### *"Lost on Campus? AI Finds Your Way Back."*

**CAMPUS FINDER AI** is a full-stack, AI-powered campus lost-and-found ecosystem featuring multimodal image intelligence, weighted semantic matching, five collaborating autonomous AI agents, private ownership verification, automated notifications, and end-to-end recovery coordination.

---

## 1. Problem Statement
Universities and educational campuses rely on fragmented notice boards, manual paper registers, and informal chat groups to manage lost items (student IDs, laptops, chargers, headphones, wallets, water bottles, notebooks, keys). This causes slow recovery times, duplicate posts, and insecure ownership verification.

## 2. Project Objectives & Solution
- **Automate intake & visual understanding** of every lost and found report.
- **Score cross-report compatibility** across visual characteristics, semantic descriptions, campus locations, timestamps, categories, and brands.
- **Protect user privacy** by isolating serial numbers, private verification clues, and storage vault locations from public feeds.
- **Coordinate 5 specialized AI agents** from report submission through verified campus handover.

---

## 3. Multi-Agent Architecture

| Agent | Responsibility | Structured Output |
| :--- | :--- | :--- |
| **1. Campus Report Analysis Agent** | Analyzes uploaded photos & descriptions, categorizes items, normalizes campus buildings | `ImageAnalysis` + normalized location |
| **2. Image Intelligence & Matching Agent** | Evaluates opposite-type reports using configurable weighted scoring | Ranked `PotentialMatch` records (0–100) |
| **3. Ownership Verification Agent** | Generates private ownership questions, scores claimant answers, flags inconsistencies, escalates sensitive items | `VerificationQuestionSet` & recommendation |
| **4. Notification & Communication Agent** | Dispatches deduplicated in-app alerts on matches, verifications, and handovers | `AppNotification` records |
| **5. Campus Recovery Coordination Agent** | Opens recovery requests, generates handover codes, coordinates Campus Administrator sign-off | `RecoveryRequest` & `RecoveryHistory` |

---

## 4. Weighted AI Matching Methodology

| Signal | Default Weight | Method |
| :--- | :---: | :--- |
| Image & Visual Characteristics | **35%** | Server-side Gemini Vision traits + dominant color sampling fallback |
| Description Similarity | **25%** | Token cosine similarity with campus item synonym normalization |
| Campus Location Similarity | **15%** | Exact building match, same campus zone, and map coordinate proximity |
| Timestamp Compatibility | **10%** | Chronological alignment & day-difference decay |
| Category Similarity | **10%** | Exact & semantic category alignment |
| Brand & Item Attributes | **5%** | Brand/model matching |

**Confidence Tiers:**
- **85–100:** Very Strong Potential Match
- **70–84:** Strong Potential Match
- **50–69:** Possible Match
- **Below 50:** Low Confidence

*Note: Scores are recommendations only and never constitute proof of ownership.*

---

## 5. Technology Stack
- **Frontend:** React 19, Vite, TypeScript, Tailwind CSS v4, Lucide React, Recharts, React Router
- **Backend & Database:** Supabase (PostgreSQL, Auth, Storage, Edge Functions, Row Level Security)
- **AI Integration:** Google Gemini API (`gemini-2.5-flash` via server-side Supabase Edge Functions) + Honest Local Canvas & Heuristic Fallback when API keys are absent

---

## 6. Database Design (`supabase/migrations/`)
14 core tables (plus isolated `report_private_details` & `matching_config`) with UUID primary keys, foreign keys, indexes, constraints, and Row Level Security:
`profiles`, `campus_locations`, `lost_reports`, `found_reports`, `item_images`, `image_analyses`, `potential_matches`, `agent_executions`, `verification_questions`, `verification_responses`, `notifications`, `recovery_requests`, `recovery_history`, `admin_audit_logs`.

---

## 7. Installation & Setup

### Prerequisites
- Node.js 20+
- npm 10+

### Quick Start (Zero-Config Demo & Local Heuristic Mode)
```bash
npm install
npm run dev
```
Open the local URL printed by Vite and click **Demo Student**, **Demo Finder**, or **Demo Administrator** to explore the complete pre-seeded campus workflow.

### Live Supabase + Gemini Setup
1. Copy `.env.example` to `.env` and fill in `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
2. Apply SQL migrations in `supabase/migrations/` (`001_initial_schema.sql`, `002_seed_campus_locations.sql`, `003_storage_and_auth_triggers.sql`).
3. Deploy Edge Functions in `supabase/functions/` and configure server-side secrets:
   ```bash
   supabase secrets set GEMINI_API_KEY=your_key_here
   ```

---

## 8. Testing & Verification
Run the automated Vitest suite covering matching accuracy, privacy sanitization, file validation, role-based access control, notification deduplication, and the full 13-step Lost-to-Recovery lifecycle:
```bash
npm test
npm run lint
npm run build
```

---

## 9. Future Enhancements
- Real-time campus push notifications via WebSockets / email digests
- Vector pgvector embeddings for large-scale multi-campus visual similarity search
- QR-code luggage/ID tag scanning at campus security desks
