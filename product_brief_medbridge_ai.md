# Product Brief: MedBridge AI

## (a) Product Name and One-Line Description

**Product Name:** **MedBridge AI**  
**One-Line Description:** MedBridge AI synthesizes fragmented hospital discharge summaries, outpatient retail pharmacy dispensing logs, and unstructured patient pill-bottle notes into an auditable, citation-grounded medication reconciliation plan for inpatient and transitions-of-care clinicians.

---

## (b) Target Users

Medication discrepancies during care transitions account for over 40% of hospital medication errors and drive preventable 30-day readmissions. MedBridge AI is built for three distinct clinical personas operating across the acute-to-ambulatory transition continuum:

### 1. Inpatient Transitions-of-Care (TOC) Clinical Pharmacist
* **Role & Clinical Context:** Board-certified pharmacotherapy specialist embedded on general internal medicine, cardiology, and telemetry wards. Manages discharge medication reconciliation for 15–25 high-risk polypharmacy patients (typically taking $\ge 8$ chronic medications) per shift under strict 2:00 PM bed-turnover deadlines.
* **Technical Context:** Works primarily inside an Electronic Health Record (EHR) discharge navigator while simultaneously toggling across external Surescripts retail fill histories, state Prescription Drug Monitoring Program (PDMP) portals, and scanned outside-hospital transfer packets.
* **Specific Pain Point:** Prior-to-admission (PTA) medication profiles are polluted with duplicate brand/generic entries, stale dosages from outside specialists, and free-text patient-reported entries (e.g., *"takes small white oval pill when ankles swell"*). Manually cross-referencing PTA fills against inpatient formulary substitutions and discharge orders takes 25–40 minutes per complex patient, creating severe cognitive fatigue and risking missed therapeutic duplications or unintentional omissions of high-alert maintenance drugs (e.g., anticoagulants, basal insulin, antiplatelets).

### 2. Hospitalist Attending Physician
* **Role & Clinical Context:** Acute-care internal medicine physician responsible for managing inpatient admissions, synthesizing multidisciplinary specialist recommendations, and signing final discharge orders and e-prescriptions.
* **Technical Context:** Authors discharge summaries and signs computerized provider order entry (CPOE) discharge regimens while reviewing unstructured daily progress notes and consult notes from nephrology, cardiology, endocrinology, and infectious disease.
* **Specific Pain Point:** Specialists frequently document medication adjustments in narrative prose (e.g., *"hold lisinopril until $\text{SCr} < 1.8\text{ mg/dL}$, then resume at $10\text{ mg}$ daily"*) without modifying the structured inpatient medication profile. During discharge order signing, the hospitalist lacks a consolidated audit trail explaining *why* home drugs were held, substituted, or dose-adjusted—leading to inadvertent continuation of temporary inpatient prophylactic drugs (e.g., stress-ulcer proton pump inhibitors) or failure to provide conditional restart instructions for held chronic therapies.

### 3. Outpatient Clinic Care-Transition Nurse (RN)
* **Role & Clinical Context:** Ambulatory care manager conducting mandatory 48-to-72-hour post-discharge telephone outreach for a primary care medical home.
* **Technical Context:** Works from routed HL7 discharge summaries or faxed hospital PDFs in an ambulatory EHR while interviewing recently discharged patients or family caregivers who are reading directly off home medicine cabinets.
* **Specific Pain Point:** Patients routinely retain pre-admission prescription bottles alongside newly filled hospital discharge medications and describe regimens using tablet color, partial brand names, or colloquial symptoms. Within a 15-minute phone call, the nurse must determine whether a patient is inadvertently double-dosing an inpatient therapeutic interchange (e.g., taking home metoprolol tartrate alongside newly prescribed discharge carvedilol) without direct access to inpatient progress notes.

---

## (c) Jobs-to-Be-Done (JTBD)

### Persona 1: Inpatient TOC Clinical Pharmacist
> **Job Statement:** *"When preparing a discharge medication list for a polypharmacy patient with fragmented outside fill records and specialist consult notes, I want every prior-to-admission drug automatically mapped to its inpatient equivalent and cross-checked against narrative clinical intent, so I can resolve discrepancies and sign off on a safe discharge regimen before bed-turnover deadlines."*

* **Why the AI Layer is Load-Bearing (Not Merely Convenient):** Deterministic RxNorm or NDC code-matching breaks down whenever a home medication is captured as noisy free text, misspelled, described by tablet imprint/appearance, or substituted across distinct chemical classes via hospital formulary therapeutic interchange (e.g., home pantoprazole switched to inpatient famotidine, or home apixaban held in favor of inpatient enoxaparin). Furthermore, determining whether a missing PTA medication was *intentionally discontinued* due to acute kidney injury versus *accidentally omitted* requires contextual semantic synthesis across unstructured clinical progress notes, lab trajectories, and order timestamps—a reasoning task impossible for static lookup tables or rule engines.

### Persona 2: Hospitalist Attending Physician
> **Job Statement:** *"When signing final discharge orders after a multi-specialty inpatient stay, I want a structured, evidence-linked explanation of every home medication change and conditional restart instruction buried in consult notes, so I can issue unambiguous discharge prescriptions and prevent post-discharge therapeutic omissions."*

* **Why the AI Layer is Load-Bearing (Not Merely Convenient):** The clinical rationale behind medication modifications lives inside heterogeneous narrative prose (e.g., *"stopped metformin due to iodinated contrast load; okay to resume 48h post-catheterization if $\text{eGFR} > 45$"*). A deterministic parser cannot reliably resolve clinical negation, extract multi-clause temporal or laboratory conditions, bind those conditions to specific drug entities, or distinguish permanent contraindications from temporary inpatient holds across diverse physician writing styles.

### Persona 3: Outpatient Clinic Care-Transition Nurse (RN)
> **Job Statement:** *"When a recently discharged patient reads conflicting pill bottle labels and reports early side effects over a 15-minute follow-up call, I want immediate semantic triage comparing what the patient is physically taking against the hospital discharge intent, so I can intercept dangerous duplicate therapies and escalate an actionable clinical summary to the primary care provider."*

* **Why the AI Layer is Load-Bearing (Not Merely Convenient):** Patients do not communicate in standardized SNOMED CT or RxNorm concepts; they report combinations of partial brand names, physical tablet descriptions, and symptom-driven self-dosing. Mapping noisy conversational descriptions onto a structured discharge medication schedule while inferring pharmacologic class overlap requires clinical language understanding and contextual domain grounding that regex patterns or static decision trees cannot deliver.

---

## (d) Core AI Use Cases

Each use case below is designed to be modularly built, evaluated, and extended across the course using synthetic/de-identified clinical discharge packets (e.g., MIMIC-IV-Note style discharge summaries paired with mock PTA fill logs) and open terminology APIs (NLM RxNorm and OpenFDA).

### Use Case 1: Unstructured PTA Medication Normalization & Therapeutic Interchange Mapping
* **Triggering User Action:** The TOC pharmacist imports or pastes a raw PTA medication list, retail pharmacy fill log, and active inpatient Medication Administration Record (MAR), then clicks **"Reconcile Regimen."**
* **AI Capability Involved:** **Structured Output Generation + Domain Tool Calling** (iteratively querying NLM RxNorm and OpenFDA NDC/Drug-Class endpoints).
* **Expected Output / UI Change:** Populates a side-by-side **Reconciliation Matrix** aligning every PTA entry to its corresponding inpatient order, classified into one of four mutually exclusive statuses (`Continued`, `Therapeutic Interchange`, `Held / Discontinued`, `Unaccounted Omission`), accompanied by normalized generic drug name, strength, frequency, RxCUI, and confidence badge.
* **Why Deterministic Rules Fail:** Free-text PTA records (*"Lasix 40 half tab mornings"*, *"water pill"*, *"atorvstatin 20"*) and cross-class inpatient formulary interchanges (e.g., rosuvastatin $\rightarrow$ atorvastatin, or budesonide/formoterol $\rightarrow$ fluticasone/salmeterol) defeat exact string matching and 1:1 RxNorm crosswalks. The model must resolve lexical ambiguity, infer intended dosing, and invoke terminology tools to verify pharmacologic class equivalence.

### Use Case 2: Narrative Note Rationale & Conditional Hold Extraction
* **Triggering User Action:** Prior to signing discharge orders, the hospitalist or pharmacist selects any `Held / Discontinued` or `Dose Modified` row in the Reconciliation Matrix (or clicks **"Audit Consult Notes"**).
* **AI Capability Involved:** **Retrieval-Augmented Generation (RAG) with Strict Span-Level Citation Grounding** over chunked inpatient progress notes, consult notes, and lab summaries.
* **Expected Output / UI Change:** Opens an **Evidence & Rationale Drawer** displaying a concise clinical summary of *why* the medication was altered, any conditional restart parameters (e.g., laboratory thresholds or post-procedure timeframes), and clickable verbatim quotes linked to the exact source note type, author role, and timestamp.
* **Why Deterministic Rules Fail:** Keyword search or regex cannot distinguish active clinical reasoning from templated past-medical-history boilerplate, nor can rules reliably bind causal clinical events (e.g., *hyperkalemia* or *orthostatic hypotension*) and conditional restart logic across multi-sentence narrative prose.

### Use Case 3: Post-Discharge Patient Pill-Bottle & Symptom Triage
* **Triggering User Action:** During a 48-hour follow-up call, the outpatient transition nurse enters the patient's verbal report of home pill bottles and symptoms into the **Outpatient Triage Console** and clicks **"Evaluate Home Regimen."**
* **AI Capability Involved:** **Multi-Step Agentic Workflow** (1. Entity & appearance extraction $\rightarrow$ 2. Semantic alignment against approved discharge list $\rightarrow$ 3. Pharmacologic class duplication & symptom-side-effect check $\rightarrow$ 4. SBAR summary synthesis).
* **Expected Output / UI Change:** Renders a prioritized **Discrepancy Alert Card** (e.g., *High-Risk Therapeutic Duplication: Patient taking home Metoprolol Tartrate $25\text{ mg}$ BID alongside discharge Carvedilol $12.5\text{ mg}$ BID*) and pre-populates a structured **SBAR (Situation, Background, Assessment, Recommendation)** escalation note ready for primary care provider review.
* **Why Deterministic Rules Fail:** Patients describe medications imprecisely (*"two of my old heart pills plus the new hospital bottle, and I feel dizzy standing up"*). A static decision tree cannot connect vague lay medication descriptions, discharge regimen changes, and reported adverse symptoms into an actionable clinical risk assessment.

### Use Case 4: Plain-Language Patient Discharge Medication Calendar
* **Triggering User Action:** Once all discrepancies are resolved and signed off by the pharmacist, the clinician clicks **"Generate Patient Medication Guide."**
* **AI Capability Involved:** **Schema-Constrained Generation** conditioned strictly on the clinician-approved reconciliation JSON object (zero unapproved clinical facts permitted).
* **Expected Output / UI Change:** Generates a clean, printable **Time-of-Day Medication Schedule** (`Morning`, `Midday`, `Evening`, `Bedtime`) translating Latin medical abbreviations (`BID`, `qHS`, `PRN`) into plain 6th-grade English, featuring an explicit **"STOP TAKING (Do Not Combine)"** callout box that names the exact obsolete home bottle replaced by each new discharge prescription.
* **Why Deterministic Rules Fail:** Static mail-merge templates fail to synthesize comparative stop-warnings (explaining *which* old home bottle corresponds to a newly named generic discharge drug) or convert complex multi-phase tapering regimens (e.g., steroid or diuretic tapers) into unambiguous daily patient instructions.

---

## (e) System Boundary & Safety Architecture

MedBridge AI enforces a strict architectural separation between **deterministic clinical guardrails** and **probabilistic AI reasoning**, ensuring that no AI-generated output reaches a patient or EHR order set without explicit human clinician verification.

```mermaid
flowchart LR
    subgraph EXT_IN["External Actors & Clinical Inputs"]
        U["Clinical Users<br/>(TOC Pharmacist, Hospitalist, RN)"]
        SRC["Clinical Data Sources<br/>(Discharge Summary, MAR, Consult Notes, PTA Fills)"]
        API["External Reference APIs<br/>(NLM RxNorm & OpenFDA)"]
    end

    subgraph SYS["MEDBRIDGE AI SYSTEM BOUNDARY"]
        direction TB
        L1["1. Deterministic Ingestion & PHI Guardrail Layer<br/>• Structured JSON/Text Parser & Note Chunker<br/>• Safe-Harbor PHI Redaction & Pydantic Schema Validation<br/>• Deterministic Drug-Allergy & Exact-Duplicate Check"]
        L2["2. Probabilistic AI Reasoning Core (Load-Bearing)<br/>• Semantic Med Normalizer & Interchange Mapper (UC-1)<br/>• Citation-Grounded RAG Rationale Extractor (UC-2)<br/>• Outpatient Pill-Bottle Triage Agent (UC-3)<br/>• Constrained Patient Schedule Generator (UC-4)"]
        L3["3. Human-in-the-Loop (HITL) Verification Gate<br/>• Mandatory Clinician Sign-Off per Discrepancy<br/>• Immutable Provenance & Audit Trail Logger"]

        L1 --> L2
        L2 --> L3
    end

    subgraph EXT_OUT["Verified Outputs & Hard Boundaries"]
        OUT["Verified Clinical Artifacts<br/>• Reconciled Med Matrix<br/>• Cited Note Rationales<br/>• PCP SBAR Escalation<br/>• Patient Med Calendar"]
        OOS["Explicitly Out of Scope<br/>• Autonomous e-Prescribing<br/>• Direct EHR Write-Back<br/>• Unsupervised Patient Chat"]
    end

    U --> L1
    SRC --> L1
    API <--> L2
    L3 --> OUT
    L3 -.->|"Audit Feedback"| U
```

### Architectural Boundary Rules
1. **Deterministic Ingestion & Validation First:** All raw inputs pass through deterministic parsers, PHI redaction filters, and strict Pydantic schema validators before reaching any LLM prompt.
2. **Grounded Tool Use Over Parametric Memory:** Drug codes (RxCUI), NDCs, and pharmacologic class memberships must be verified via NLM RxNorm / OpenFDA tool calls rather than relying solely on model weights.
3. **Zero Autonomous Clinical Action:** Autonomous e-prescribing, direct EHR write-back, and unsupervised patient-facing medical advice are strictly out of scope. Every AI-proposed status, rationale, or triage alert remains in a `PROPOSED` state until explicitly approved or overridden by a licensed clinician.