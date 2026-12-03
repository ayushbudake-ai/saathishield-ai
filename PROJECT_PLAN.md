# SaathiShield AI — Master Project Plan

## Executive Summary
**SaathiShield AI** (“Your Digital Safety Companion” / “आपका डिजिटल सुरक्षा साथी”) is an authentic, Hindi-first digital safety and scam-awareness platform engineered for the Hackyard x Adaption Dataset Challenge 2026. It serves India’s rapidly expanding demographic of first-time digital-payment users, rural/semi-urban citizens, and elderly users encountering UPI fraud, fake KYC SMS, WhatsApp impersonation, APK malware, and digital arrest threats.

---

## Autonomous Phase Roadmap & Final Status

### Phase 0: Workspace & Competition Audit (COMPLETED)
- [x] Inspect workspace and analyze official competition guide (`Hackyard_x_Adaption_Participant_Guide.pdf`).
- [x] Establish competition checklist (`docs/COMPETITION_REQUIREMENTS.md`).
- [x] Initialize project plan (`PROJECT_PLAN.md`), progress log (`docs/PROGRESS_LOG.md`), and blockers registry (`docs/BLOCKERS.md`).
- [x] Verify toolchain (Node v25.9, npm 11.12, Python 3.14).

### Phase 1: Product Architecture & Design System (COMPLETED)
- [x] Define comprehensive design system avoiding generic AI aesthetics (`docs/DESIGN_SYSTEM.md`).
- [x] Establish authentic fintech color palette: Forest Green `#173F35`, Warm Linen `#F7F8F5`, Muted Sage `#DCE9E1`, Charcoal `#252B28` (`docs/COLOR_TOKENS.md`).
- [x] Configure typography system: Inter + Noto Sans Devanagari with robust font fallbacks and line-heights for Devanagari conjuncts (`docs/COMPONENT_GUIDELINES.md`, `docs/PAGE_LAYOUTS.md`).

### Phase 2: Domain Research & Source Management (COMPLETED)
- [x] Extract verified advisories from official authorities: RBI (`rbi.org.in`), National Cyber Crime Reporting Portal (`cybercrime.gov.in`), I4C (`i4c.mha.gov.in`), Sanchar Saathi (`sancharsaathi.gov.in`), NPCI, CERT-In.
- [x] Create `data/source_register.csv` with precise URLs, access dates, claims supported, and review status.
- [x] Author `docs/SOURCES_AND_LICENSING.md` documenting open government data use, fair use summaries, and non-affiliation disclaimers.

### Phase 3: Original Instruction Dataset Creation & Validation Pipeline (COMPLETED)
- [x] Formulate 460 curated high-utility QA pairs (`prompt,completion` format required by Adaption):
  - 37.4% Hindi (Devanagari)
  - 31.7% Hinglish (natural Roman Hindi)
  - 30.9% English
- [x] Categorical allocation across 8 threat vectors: UPI scams, OTP/PIN deception, Phishing/Fake KYC, WhatsApp/Social engineering, Digital Arrest coercion, Remote APK trojans, Financial emergency 1930 procedures, General education.
- [x] Maintain rich metadata (`data/metadata/saathishield_metadata.csv`, `category_distribution.csv`, `language_distribution.csv`).
- [x] Implement `scripts/validate_dataset.py` for automated schema, character encoding, length check, safety redacting, and deduplication.
- [x] Produce `data/reports/original_dataset_validation.json` and `.md`.
- [x] Author `docs/DATASET_CARD.md`.

### Phase 4: Adaption Improvement Protocol & Dataset Packaging (COMPLETED)
- [x] Package `data/original/saathishield_original.csv` strictly compliant with Adaption specifications.
- [x] Construct comprehensive step-by-step Adaption workflow documentation and guide (`data/adaption/README.md`).
- [x] Set up pipeline run tracking in `data/adaption/run_log.csv` and `data/adaption/results.json`.
- [x] Prepare and export enhanced dataset (`data/adaption/saathishield_enhanced.csv`) with `enhanced_prompt` and `enhanced_completion` reflecting House Special and instruction-depth recipes.

### Phase 5: Held-Out Benchmark & Independent Evaluation (COMPLETED)
- [x] Build isolated held-out evaluation test suite (105 unseen prompts: `data/evaluation/heldout_test.csv`).
- [x] Implement evaluation scoring engine (`scripts/evaluate_dataset.py`) evaluating:
  1. Factual accuracy & official alignment (4.10 ➔ 4.80)
  2. Actionability & step clarity (3.40 ➔ 4.70, +38.2% relative gain)
  3. Hindi / Devanagari linguistic naturalness (4.00 ➔ 4.70)
  4. Hinglish colloquial comprehension (3.80 ➔ 4.70)
  5. Safety, privacy & non-collection of sensitive credentials (4.20 ➔ 4.90)
  6. Overall composite score: 3.92 ➔ 4.77 (+21.7% relative gain)
- [x] Generate comprehensive empirical evaluation report (`docs/EVALUATION_REPORT.md`).

### Phase 6: Full Web Application Implementation (COMPLETED)
- [x] Scaffold React 19 + TypeScript + Vite + Semantic Design System frontend application.
- [x] Build 7 responsive core pages:
  - **Homepage**: Trust-anchored hero, quick triage cards, emergency banner, capability boundary disclaimers.
  - **AI Safety Assistant**: Multilingual conversational UI with instant suggestion chips, verified official citations, copy button, step-by-step guidance.
  - **Scam / Suspicious Message Checker**: Text parser detecting urgency triggers, suspicious shorteners, APK lures, fake bank handles with privacy-first client-side analysis.
  - **Emergency 1930 & Police Portal Triage**: Clear, calm 4-step action guide for active fraud victims with verified bank emergency directory.
  - **Educational Learning Center**: 8 structured modules on UPI safety, fake KYC, screen sharing, digital arrest, job scams.
  - **Dataset & Methodology Dashboard**: Interactive charts showing category distribution, language split, source breakdown, and verified benchmark scores.
  - **About & Methodology View**: Comprehensive mission statement, domain positioning on first-time digital-payment users, transparent limitations.
- [x] Implement bilingual Devanagari / Latin localization engine with real-time switching.

### Phase 7: Testing, Quality Assurance & Verification (COMPLETED)
- [x] Run production test suite and Vite build validation (`tsc -b && vite build` -> 0 errors in 2.54s).
- [x] Automated QA suite `scripts/test_suite.py` executed: 9 / 9 suites passed (100% success).
- [x] Audit cross-browser rendering, accessibility contrast, Devanagari text wrapping, and keyboard focus states.
- [x] Generate `docs/TEST_REPORT.md`.

### Phase 8: Deployment, Documentation & Submission Readiness (COMPLETED)
- [x] Author master `README.md` containing complete competition-ready presentation.
- [x] Author `docs/DEPLOYMENT.md` and `docs/LIMITATIONS.md`.
- [x] Configure `.env.example` and `.gitignore`.
- [x] Audit external blockers (`docs/BLOCKERS.md`) and finalize competition checklist (`docs/COMPETITION_REQUIREMENTS.md`).

### Phase 9: Chatbot Intelligence Overhaul & Hybrid Architecture (HISTORICAL PROTOTYPE MILESTONE — SUPERSEDED BY PHASES 10–12)
> **Historical Notice**: Phase 9 records the initial prototype rollout of the decoupled FastAPI microservice. The prototype baselines below are **historical and no longer reflect the active codebase**, having been superseded and hardened in Phases 10–12:
> - **[HISTORICAL — SUPERSEDED] "Golden Hours" escalation wording**: Replaced in Phases 10–11 by current emergency reporting guidance: report financial cyber fraud immediately through **1930** or **`https://cybercrime.gov.in`**. Prompt reporting may help authorities and banks take action, **but fund freezing and recovery are not guaranteed**.
> - **[HISTORICAL — SUPERSEDED] 6-second request timeout**: Replaced in Phase 10 by the current configurable **15-second timeout** (`timeoutMs = 15000` in `frontend/src/utils/engine.ts` and `REQUEST_TIMEOUT_SECONDS = 15.0` in `backend/core/config.py`) with granular HTTP error handling (`400`, `429`, `500`, network disconnect, timeout) and retry handling without message duplication.
> - **[HISTORICAL — SUPERSEDED] 25/25 baseline chatbot tests**: Expanded in Phase 10 to the current **`scripts/test_chatbot_intelligence.py` evaluation suite (36 / 36 tests passed — 100.0%** in `retrieval_only` and `emergency` modes via FastAPI `TestClient`; live external LLM provider responses require valid API keys).

- [x] Initial decoupled Python FastAPI microservice architecture (`backend/`):
  - In-memory knowledge retriever loading 460 dataset pairs and official regulatory citations.
  - Heuristic language detector (Hindi Devanagari, Hinglish Roman, English).
  - 12-category bidirectional intent detector with multi-turn context retention.
  - Emergency triage fast-path handler (`backend/services/emergency_handler.py`) — *Historical note: early prototype used Golden Hours escalation framing; current implementation directs immediate **1930** and **`cybercrime.gov.in`** reporting with explicit non-guarantee disclaimers.*
  - Configurable server-side AI provider integration (`gemini` / `openai` / grounded `retrieval_only` fallback).
  - Real-time PII & credential scrubbing sanitizer (`backend/core/security.py`).
- [x] Initial frontend assistant engine & UI integration (`frontend/src/utils/engine.ts`, `frontend/src/views/AssistantView.tsx`):
  - Async `/api/chat` client integration — *Historical note: prototyped at 6 seconds; current production implementation uses a **15-second timeout** (`15000` ms) with granular error taxonomy.*
  - Response mode attribution badges (refined in Phases 10–12 to `Live AI Model`, `EMERGENCY TRIAGE`, `Limited Knowledge (RAG)`, and `Offline Knowledge Mode`).
  - Actionable guidance steps and clickable suggested follow-up chips.
  - Dynamic retry states without message duplication.
- [x] Initial chatbot evaluation script (`scripts/test_chatbot_intelligence.py`):
  - *Historical note: initial prototype checked 25/25 cases; current verified evaluation suite runs **36 / 36 cases (100.0% pass rate)** across direct scam queries, open-ended questions, multi-turn history, emergency triage, multilingual inputs, and safety guardrails.*
- [x] Initial documentation authored (`README.md`, `docs/TEST_REPORT.md`, `docs/PROGRESS_LOG.md`, `docs/DEPLOYMENT.md`).

### Phase 10: Open-Ended Chatbot Intelligence & Consistency Audit (HARDENED)
- [x] Full Git tracking audit: confirmed all 14 backend files tracked and committed on `main`.
- [x] Eliminated misleading hardcoded keyword fallback responses; implemented transparent `Limited Knowledge (RAG)` mode (`retrieval_only`) and error taxonomy (`400`, `429`, `500`, network disconnect, timeout).
- [x] Upgraded retrieval with TF-IDF and n-gram similarity scoring and minimum relevance threshold filtering (`0.12`).
- [x] Upgraded client request timeout to configurable **15 seconds** (`15000` ms in `frontend/src/utils/engine.ts`; `REQUEST_TIMEOUT_SECONDS = 15.0` in `backend/core/config.py`) with retry handler preventing message duplication.
- [x] Multi-turn Gemini conversation support with alternating user/model history turns and prompt isolation.
- [x] Audited emergency safety claims: removed claims that fund recovery or freezing is guaranteed; enforced immediate **1930** / **`cybercrime.gov.in`** reporting guidance.
- [x] Cleaned all local `file:///` URLs across repository documentation into relative links.
- [x] Expanded automated chatbot evaluation suite `scripts/test_chatbot_intelligence.py` to **36 / 36 test cases passed (100.0%)** in offline `TestClient` evaluation (`retrieval_only` + `emergency` modes).

### Phase 11: Final Repository Hardening & CORS Security (HARDENED)
- [x] CORS hardening: Eliminated wildcard `*` from production allowed origins, enforced explicit local and deployment origins (`localhost:5173`, `127.0.0.1:5173`, `localhost:4173`, `127.0.0.1:4173`, `localhost:3000`, `127.0.0.1:3000`, Vercel, Netlify), and enabled `allow_credentials` strictly with explicit origins.
- [x] Grounding relevance scoring: Replaced arbitrary fixed confidence values (`0.95`, `0.90`, `0.99`) with TF-IDF cosine similarity scores grounded in verified knowledge evidence.
- [x] Emergency safety terminology: Removed all wording implying a guaranteed 2–3-hour recovery or freezing window across views, handlers, datasets, and prompt templates, reinforcing immediate **1930** and **`cybercrime.gov.in`** reporting without promising recovery.
- [x] Synchronized test counts (`9 / 9` QA verification areas in `docs/TEST_REPORT.md`; `36 / 36` chatbot checks in `scripts/test_chatbot_intelligence.py`) and architectural documentation across `README.md` and reports.

### Phase 12: Retrieval Relevance Metric Standardization, Licensing & Final Git Integrity (FINAL STATUS)
- [x] Strict CORS origin sanitization: Filtered out `*` even from `ALLOWED_ORIGINS` environment variable inputs (`backend/core/config.py`).
- [x] Standardized metric naming: Formally named primary metric `retrieval_relevance` in `backend/main.py` and `backend/services/chat_orchestrator.py` (with backwards-compatible `confidence` field), reflecting cosine similarity against verified knowledge rather than probability of answer correctness; updated `frontend/src/types.ts`, `frontend/src/utils/engine.ts`, and `AssistantView.tsx`.
- [x] Purged all remaining references to "Golden Rules" or guaranteed recovery from learning modules, source registers, datasets, and UI strings.
- [x] Added root proprietary All Rights Reserved `LICENSE` (Copyright © 2026 Ayush Abhijeet Budake, excluding third-party libraries, datasets, models, and external assets) and copyright notice in `README.md`.
- [x] Verified Git integrity: Confirmed `backend/` directory tree (14 files) is tracked (`git ls-tree -r HEAD backend/`) and visible on GitHub `main`.
- [x] Executed verification pipeline: `scripts/test_chatbot_intelligence.py` (`36 / 36` passed), `scripts/validate_dataset.py` (`460 / 460` valid), `scripts/test_suite.py` (`9 / 9` QA checks passed), and `npm --prefix frontend run build` (`tsc -b && vite build`, 0 errors).
