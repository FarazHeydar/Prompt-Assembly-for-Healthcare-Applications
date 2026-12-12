# Scoping Review: Prompt Engineering & Assembly Paradigms in Clinical Practice
**Course:** COMP9800 MSc Project (F/W 2026–2027)  
**Author:** Faraz Heydar | **Supervisor:** Dr. Jinan Fiaidhi  
**Institution:** Department of Computer Science, Lakehead University  

---

## 1. Scoping Review Objective & PICO Research Framing
Following the **PRISMA-ScR** (Preferred Reporting Items for Systematic Reviews and Meta-Analyses Extension for Scoping Reviews) methodology established by *Zaghir et al. (2024)*, this scoping review maps how modular prompt engineering and prompt assembly techniques transform noisy, unstructured clinical narratives into reliable, audit-ready documentation (such as SOAP notes).

### PICO Formulation of the Scoping Review
* **[P] Population / Clinical Problem:** Ambient doctor-patient clinical dialogues, unstructured medical transcripts, and clinical charting workflows prone to conversational noise, colloquial terminology, and LLM hallucinations.
* **[I] Intervention:** Modular Prompt Assembly techniques—specifically **Few-Shot Prompting**, **Chain-of-Thought (CoT) / PICO Reasoning**, **Self-Consistency**, **Generated Knowledge**, **Linguistic Shifting**, and **Negative Guardrails**.
* **[C] Comparison:** Unconstrained zero-shot monolithic prompting across Large and Small Language Models (LLMs/SLMs).
* **[O] Outcome:** Factual reliability (Medical NER Precision/Recall/F1), lexical/semantic alignment (ROUGE, BERTScore), hallucination suppression (Negative Guardrail Compliance and Ungrounded Hallucination Rate), and clinical utility.

---

## 2. Synthesis of Core Literature & Essential References

### 2.1 Foundational Prompt Engineering Baseline
* **LaunchDarkly (101 Tutorial):** *Prompt Engineering Best Practices* (`https://launchdarkly.com/blog/prompt-engineering-best-practices/`)
  * **Core Contributions:** Establishes structural engineering practices for enterprise LLM deployment, including explicit role assignment, markdown/XML structural delimiters to separate instructions from untrusted user input, output schema enforcement, and iterative prompt refinement.
  * **Application to Our Pipeline:** Directly informs **Module 1 (Structural Delimiters & Noise Filtering)** in our Condition B pipeline (`<TARGET_TRANSCRIPT>` vs. `<FORMATTING_TEMPLATE_ONLY_IGNORE_PLACEHOLDERS>`).

### 2.2 Deep Analysis of Essential Peer-Reviewed Healthcare References

| Study | Journal & Citation | Prompting Paradigms Evaluated | Clinical Domain & Task | Key Empirical Findings | Identified Research Gap Addressed by Our Project |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Patil et al. (2024)** | *Electronics*, 13(15), 2961.<br>"Prompt engineering in healthcare." | Zero-Shot, Few-Shot, Role Prompting, Instruction Tuning | Clinical documentation, diagnostic support, patient triage | Demonstrates that unconstrained LLMs make dangerous logical assumptions when clinical data is incomplete. Shows that explicit role assignment and negative constraints reduce clinical confabulation. | Patil et al. conceptually advocate for negative constraints but do not mathematically quantify **Negative Guardrail Compliance (%)** on omitted clinical parameters in SLMs. |
| **2. Liu et al. (2025)** | *Journal of Medical Internet Research (JMIR)*, 27, e72644.<br>"Prompt engineering in clinical practice: tutorial for clinicians." | Structural Delimiters, Chain-of-Thought (CoT), Linguistic Shifting, Template Formatting | Ambient clinical charting (SOAP & H&P notes), clinical summarization | Provides practical frameworks for clinicians to strip patient small talk and map layperson idioms into standardized clinical taxonomy. Highlights that CoT minimizes diagnostic reasoning gaps in complex case reviews. | Liu et al. provide qualitative clinician tutorials; our work operationalizes their guidelines into an **automated multi-stage Prompt Assembly Pipeline** with quantitative before-vs-after benchmarking. |
| **3. Zaghir et al. (2024)** | *Journal of Medical Internet Research (JMIR)*, 26, e60501.<br>"Prompt engineering paradigms for medical applications: scoping review." | Few-Shot, CoT, **Self-Consistency**, **Generated Knowledge** | Broad medical NLP (EHR extraction, QA, summarization, ICD coding) | Comprehensive scoping review revealing that most medical LLM studies rely on naive zero-shot prompts or proprietary cloud models (GPT-4), with limited investigation of modular prompt assembly on privacy-preserving local SLMs. | Directly motivates our focus on **IBM Granite 3.1 SLMs (2B/8B)** and our empirical evaluation of **Few-Shot context isolation**, **PICO reasoning**, **Generated Knowledge**, and **Self-Consistency**. |
| **4. Wang et al. (2025)** | *Frontiers in Artificial Intelligence*, 8, 1517918.<br>"Balancing accuracy and user satisfaction: the role of prompt engineering in AI-driven healthcare solutions." | Multi-constraint Prompting, Hallucination Guardrails, User-Centric Formatting | AI-driven healthcare consultations & clinical summaries | Proves that standard NLP metrics (like ROUGE) fail to capture clinical safety; introduces multi-dimensional evaluation balancing factual precision, formatting consistency, and hallucination resistance. | Inspires our **Three-Tier Evaluation Matrix** (combining Tier 1 ROUGE/BERTScore, Tier 2 Medical Entity F1/PICO, and Tier 3 Guardrail Compliance & Clinical Hallucination Rate). |

### 2.3 Benchmark & Corpus Literature
* **Ben Abacha et al. (2023 — *EACL*):** *MTS-Dialog (MEDIQA-Chat)* — Authentic doctor-patient dialogue snippets paired with clinician-authored note sections (1,301 training pairs ingested; 30-case split evaluated with section-aware routing).
* **Mianroodi et al. (2025 — *SMM4H*):** *MedSynth (Dial2Note)* / *SOAP-Dialogue* (`omi-health/medical-dialogue-to-soap-summary`, 9,250 dialogue-to-SOAP pairs; 3,000 vector-indexed) — External retrieval pool decoupled from test benchmarks to prevent data leakage.

---

## 3. Taxonomy of the 6 Prompt Assembly Techniques Investigated in COMP9800

| Technique | Operational Mechanism in Clinical Charting | Clinical Charting Use Case | Implementation & Observed Impact (`Granite 3.1 2B`) |
| :--- | :--- | :--- | :--- |
| **1. Dynamic Few-Shot & Structural Isolation** | Retrieves condition-matched SOAP exemplars via dense semantic embeddings (`all-MiniLM-L6-v2`) and normalizes them into a compact, domain-decoupled formatting demonstration. | Standardizing SOAP discharge and consultation summaries without leaking foreign patient data. | **Implemented:** Eliminated 2B cross-patient entity bleed while driving **+19.18% ROUGE-2 F1** ($12.76\% \rightarrow 31.94\%$, $p < 0.0001$) and **-58.36% Ungrounded Hallucinations** ($65.84\% \rightarrow 7.49\%$, $p < 0.0001$). |
| **2. Linguistic Shifting** | System directives instructing the SLM to translate colloquial patient idioms into formal clinical taxonomy and drop informal slang. | Mapping *"heart is fluttering"* $\rightarrow$ *"intermittent palpitations"*; *"get winded"* $\rightarrow$ *"exertional dyspnea"*. | **Implemented:** Raised Linguistic Shift Accuracy from **75.33% to 81.08%** (+5.75%, $p = 0.0658$) and Medical Entity F1 by **+11.68%** ($p < 0.0001$). |
| **3. Negative Guardrails & Noise Filtering** | Explicit constraints forbidding fabricated vitals/demographics, requiring `"Not Documented."` for omitted fields, and stripping casual small talk via XML delimiters. | Preventing invented vitals (`RR`, `SpO2`, `Temp`) or assumed `Allergies` and excluding non-clinical banter. | **Implemented:** Improved Negative Guardrail Compliance from **0.00% to 98.00%** ($p < 0.0001$) and reduced Small-Talk Noise Leakage from **50.00% to 16.00%** ($p < 0.0001$). |
| **4. PICO-Structured Reasoning** | Enforces compact extraction of **[P]**atient/Diagnosis, **[I]**ntervention, **[C]**omparison/Alternative, and **[O]**utcome inside the Plan under a 512-token budget. | Structuring working diagnoses and documenting patient-requested treatment alternatives. | **Implemented:** Achieved **98.50% PICO Schema Completeness** (vs. 0.00% zero-shot, $p < 0.0001$) with zero truncation on full SOAP notes. |
| **5. Generated Knowledge Anchoring** | Instructs the model to ground the Assessment and Plan in established clinical guidelines referenced in the consultation. | Linking working diagnoses and management plans to evidence-based standards (e.g., *Ottawa Ankle Rules*, *Centor Criteria*, *CURB-65*). | **Implemented:** Integrated into Condition B's Assessment & Plan rules, contributing to **88.51% BERTScore F1** (+7.99%, $p < 0.0001$). |
| **6. Self-Consistency Verification** | Enforces internal completeness verification across SOAP sections and all four PICO elements; extensible to multi-path ($N=3$) majority-vote sampling in future 8B scaling work. | Auditing clinical plan completeness and reducing variance on multi-rule clinical charts. | **Implemented (Single-Pass Verification):** Verified across all 50 cases; multi-path stochastic consensus voting reserved for future 8B scaling comparisons. |
