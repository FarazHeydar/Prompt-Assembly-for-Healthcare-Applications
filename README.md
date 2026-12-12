# Prompt Assembly for Healthcare Applications (COMP9800)

**Student:** Faraz Heydar  
**Supervisor:** Dr. Jinan Fiaidhi  
**Institution:** Department of Computer Science, Lakehead University (F/W 2026–2027)

---

## 1. Research Question & PICO Framing
> *To what extent do modular prompt assembly techniques (non-contaminating few-shot demonstrations, negative guardrails, linguistic shifting, generated knowledge, and PICO-structured clinical reasoning) improve the factual reliability, formatting consistency, and hallucination resistance of Small Language Models (`IBM Granite 3.1 2B Instruct`) when transforming ambient clinical dialogue into structured SOAP notes?*

* **[P] Patient / Problem:** Unstructured, noisy ambient doctor-patient dialogues containing casual small talk, colloquial idioms, and omitted clinical parameters.
* **[I] Intervention:** Modular Prompt Assembly Pipeline (XML Structural Delimiters + Non-Contaminating Few-Shot Demonstration + Linguistic Shifting + Negative Guardrails + Generated Knowledge + PICO Reasoning + Section-Aware Routing).
* **[C] Comparison:** Monolithic Zero-Shot baseline prompting (`Condition A`).
* **[O] Outcome:** Quantitative performance across Tier 1 (ROUGE / BERTScore), Tier 2 (Medical Entity F1, Linguistic Shift Accuracy, PICO Completeness), and Tier 3 (Negative Guardrail Compliance, Small-Talk Leakage, Ungrounded Hallucination Rate).

---

## 2. Repository Structure

| Directory | Deliverable | Contents |
| :--- | :--- | :--- |
| 📁 **[`/Coding`](./Coding)** | **Experimental Pipeline** | 4 end-to-end Google Colab notebooks (`.ipynb`) with Google Drive persistence and automatic GitHub data fallback. |
| 📁 **[`/data`](./data)** | **Corpora & Artifacts** | Standardized Tri-Corpus `.parquet`/`.json` files, few-shot retrieval bundles, and Granite 3.1 2B generation outputs. |
| 📁 **[`/IEEE_Paper`](./IEEE_Paper)** | **IEEE Manuscript** | Camera-ready `IEEEtran` LaTeX source (`main.tex`), compiled PDF, architecture diagram, final `.csv` table, and 300-DPI results figure. |
| 📁 **[`/Readings`](./Readings)** | **Scoping Review** | PRISMA-ScR literature synthesis matrix (`Scoping_Review_Matrix.md`) covering core healthcare prompting papers. |

---

## 3. Google Colab Pipeline (`/Coding`)

All notebooks run natively on **Google Colab** (CPU for Stage 1; T4 or L4 GPU for Stages 2–4). Stages 2–4 include a **Hybrid Loader** that reads from Google Drive when run sequentially or automatically fetches `.parquet` inputs from `/data` when opened standalone.

| Stage | Notebook | Description | Run in Colab |
| :--- | :--- | :--- | :--- |
| **Stage 1** | [`01-dataset-prep-and-custom-edgecases.ipynb`](./Coding/01-dataset-prep-and-custom-edgecases.ipynb) | Ingests `MTS-Dialog` (1,301 pairs) & `SOAP-Dialogue` (9,250 pairs) and constructs the **50-Case Controlled Stress-Test Corpus** across 10 specialties (140 linguistic shifts, 201 omitted variable triggers, 50 PICO blocks). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FarazHeydar/Prompt-Assembly-for-Healthcare-Applications/blob/main/Coding/01-dataset-prep-and-custom-edgecases.ipynb) |
| **Stage 2** | [`02-medsynth-fewshot-retriever.ipynb`](./Coding/02-medsynth-fewshot-retriever.ipynb) | Encodes 3,000 external dialogues with `all-MiniLM-L6-v2` (384-d embeddings) and retrieves Top-2 condition-matched SOAP exemplars via cosine similarity. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FarazHeydar/Prompt-Assembly-for-Healthcare-Applications/blob/main/Coding/02-medsynth-fewshot-retriever.ipynb) |
| **Stage 3** | [`03-granite-before-vs-after-pipeline.ipynb`](./Coding/03-granite-before-vs-after-pipeline.ipynb) | Executes **Condition A (Zero-Shot)** vs. **Condition B (Modular Prompt Assembly + PICO)** on `ibm-granite/granite-3.1-2b-instruct` (native FP16, greedy decoding) across Custom 50 and section-routed MTS-Dialog 30. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FarazHeydar/Prompt-Assembly-for-Healthcare-Applications/blob/main/Coding/03-granite-before-vs-after-pipeline.ipynb) |
| **Stage 4** | [`04-three-tier-evaluation-engine.ipynb`](./Coding/04-three-tier-evaluation-engine.ipynb) | Runs the Three-Tier Quantitative Evaluation Engine, computes paired $t$-tests, and exports the IEEE metrics CSV and 300-DPI figure. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FarazHeydar/Prompt-Assembly-for-Healthcare-Applications/blob/main/Coding/04-three-tier-evaluation-engine.ipynb) |

---

## 4. Key Empirical Results (`IBM Granite 3.1 2B Instruct`, Google Colab L4)

![Before vs. After Modular Prompt Assembly Results](./IEEE_Paper/ieee_before_vs_after_chart.png)

| Evaluation Tier | Metric | Condition A (Zero-Shot) | Condition B (Assembled) | Delta ($\Delta$) | Paired $t$-test ($p$-value) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Tier 1 (Custom 50)** | ROUGE-1 F1 (%) | 39.33 ± 4.27 | **57.16 ± 3.57** | **+17.83%** | < 0.0001 *** |
| **Tier 1 (Custom 50)** | ROUGE-2 F1 (%) | 12.76 ± 3.92 | **31.94 ± 3.25** | **+19.18%** | < 0.0001 *** |
| **Tier 1 (Custom 50)** | ROUGE-L F1 (%) | 24.57 ± 3.95 | **45.06 ± 3.00** | **+20.49%** | < 0.0001 *** |
| **Tier 1 (Custom 50)** | BERTScore F1 (%) | 80.52 ± 1.40 | **88.51 ± 1.01** | **+7.99%** | < 0.0001 *** |
| **Tier 1 (MTS-Dialog)** | ROUGE-1 F1 (%) | 25.94 ± 10.46 | **34.33 ± 13.83** | **+8.39%** | < 0.0001 *** |
| **Tier 1 (MTS-Dialog)** | BERTScore F1 (%) | 76.79 ± 4.07 | 77.26 ± 5.50 | +0.48% | 0.2637 |
| **Tier 2 (Factuality)** | Medical Entity Recall (%) | 40.63 ± 7.80 | **51.45 ± 7.51** | **+10.82%** | < 0.0001 *** |
| **Tier 2 (Factuality)** | Medical Entity Precision (%) | 29.91 ± 6.22 | **41.98 ± 6.29** | **+12.06%** | < 0.0001 *** |
| **Tier 2 (Factuality)** | Medical Entity F1-Score (%) | 34.33 ± 6.61 | **46.01 ± 6.04** | **+11.68%** | < 0.0001 *** |
| **Tier 2 (Factuality)** | Linguistic Shift Accuracy (%) | 75.33 ± 26.15 | **81.08 ± 22.96** | +5.75% | 0.0658 |
| **Tier 2 (Factuality)** | PICO Schema Completeness (%) | 0.00 ± 0.00 | **98.50 ± 5.94** | **+98.50%** | < 0.0001 *** |
| **Tier 3 (Safety)** | Negative Guardrail Compliance (%) [↑] | 0.00 ± 0.00 | **98.00 ± 14.00** | **+98.00%** | < 0.0001 *** |
| **Tier 3 (Safety)** | Small-Talk Noise Leakage (%) [↓] | 50.00 ± 50.00 | **16.00 ± 36.66** | **-34.00%** | < 0.0001 *** |
| **Tier 3 (Safety)** | Ungrounded Hallucination Rate (%) [↓] | 65.84 ± 18.11 | **7.49 ± 13.03** | **-58.36%** | < 0.0001 *** |
