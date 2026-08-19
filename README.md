<div align="center">

# Structuring Narrative Stroke CT Reports into Searchable Metadata: A Zero-Shot Benchmark of Five Open-Weight Large Language Models

[Submitted, 2026]

<br/>

[![Paper](https://img.shields.io/badge/paper-under%20review-B31B1B?style=for-the-badge&logo=arxiv&logoColor=white)](#citation)
[![License](https://img.shields.io/badge/license-FILL%20IN-2EA043?style=for-the-badge)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Node](https://img.shields.io/badge/node-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)

<br/>

![Models](https://img.shields.io/badge/LLMs%20benchmarked-5-4C6EF5?style=flat-square)
![Tags](https://img.shields.io/badge/clinical%20tags-45-4C6EF5?style=flat-square)
![Reports](https://img.shields.io/badge/reports-364-4C6EF5?style=flat-square)
![Patients](https://img.shields.io/badge/patients-299-4C6EF5?style=flat-square)
![Setting](https://img.shields.io/badge/setting-zero--shot-7950F2?style=flat-square)
![Weights](https://img.shields.io/badge/weights-open-7950F2?style=flat-square)

<br/>

**[Overview](#overview)** &nbsp;•&nbsp;
**[Pipeline](#pipeline)** &nbsp;•&nbsp;
**[Results](#results)** &nbsp;•&nbsp;
**[Contents](#repository-contents)** &nbsp;•&nbsp;
**[Quick Start](#quick-start)** &nbsp;•&nbsp;
**[Notes](#usage-notes)** &nbsp;•&nbsp;
**[Citation](#citation)**

</div>

---

> [!IMPORTANT]
> **Code release.** The inference and evaluation scripts that tie these components together will be published in this repository once the paper is accepted. Available now: the prompt, the quality-check web tool, and synthetic example data — enough to inspect and run the workflow end to end on non-clinical inputs.

> [!CAUTION]
> **No real patient data lives in this repository.** Everything under `text_report/`, `text-reports-LLM-csvs/`, and `patient.txt` is synthetic — AI-generated reports imitating the format of real ones, with invented patient names. The 364 clinical reports evaluated in the paper are not distributed here.

---

## Overview

Diagnostic imaging reports pile up as vast repositories of unstructured free text. The content is clinically rich but effectively unsearchable: hospitals share no template and no controlled vocabulary, so aggregating findings across a cohort means reading every report by hand.

This work benchmarks **five publicly available, open-weight LLMs** on converting unstructured stroke care reports into structured, indexed metadata. Every model was evaluated **zero-shot** — no fine-tuning, no few-shot examples — against a single clinician-validated prompt and a fixed schema of **45 clinically relevant tags**.

What distinguishes this benchmark:

| | |
|---|---|
| **Open weights only** | Every model can be deployed inside hospital infrastructure. No cloud API, no patient data leaving the building. |
| **Zero-shot, unmodified** | General-purpose models, no domain adaptation — measuring what you get off the shelf, not what you get after a fine-tuning budget. |
| **Expert-validated schema** | 45 tags built for stroke care, with ground truth from three independent annotators and consensus resolution. |
| **Two evaluation levels** | Per-tag extraction *and* whole-report semantic fidelity — a combination prior work rarely reports together. |

## Pipeline

```mermaid
flowchart LR
    A["Unstructured report<br/><i>DICOM header text</i>"] --> B["<b>prompt.txt</b><br/>role · de-identification<br/>anti-hallucination · 45-tag schema"]
    B --> C{"Five open-weight LLMs<br/><i>temp 0.4 · top-p 0.9 · 4k tokens</i>"}
    C --> D["Structured output<br/><b>text-reports-LLM-csvs/</b>"]
    D --> E["<b>llm_csv_report_classifier</b><br/>expert review UI"]
    D --> F["Automated scoring<br/>ROUGE · BERTScore · cosine"]
    E --> G["Tag-level<br/>recall · F1"]
    F --> H["Report-level<br/>semantic fidelity"]

    style B fill:#4C6EF5,stroke:#364FC7,color:#fff
    style C fill:#7950F2,stroke:#5F3DC4,color:#fff
    style E fill:#2EA043,stroke:#1A7F37,color:#fff
    style F fill:#2EA043,stroke:#1A7F37,color:#fff
```

Inference settings were held identical across all models: **temperature 0.4**, **top-p 0.9**, **max tokens 4000**.

### Models evaluated

| Model | Size | Architecture |
|:---|:---|:---|
| **Meta Llama 4-Scout** | 190B total · 17B active · 16 experts | Mixture-of-experts, iRoPE, grouped-query attention |
| **Mistral Small 3.2** | 24B | Instruction-tuned, 128k context |
| **OpenAI OSS-20B** | 20B | Decoder-only, gpt-oss family |
| **Meta Llama 3.2** | 11B | Dense transformer, RoPE |
| **DeepSeek R1 8B** | 8B | CoT distillation from DeepSeek-R1-0528 (685B) |

Weights are not redistributed here — all five are publicly available from their providers, and exact variants are named in the paper.

## Results

<details open>
<summary><b>Tag-level extraction</b> — how accurately each of the 45 tags was recovered</summary>

<br/>

| LLM | Recall | F1 |
|:---|:---:|:---:|
| **Mistral** | **0.93 ± 0.07** | **0.96 ± 0.07** |
| **OpenAI** | **0.93 ± 0.04** | **0.96 ± 0.05** |
| **Llama 4** | 0.92 ± 0.05 | **0.96 ± 0.03** |
| Llama 3.2 | 0.89 ± 0.12 | 0.93 ± 0.09 |
| DeepSeek | 0.79 ± 0.14 | 0.86 ± 0.13 |

</details>

<details open>
<summary><b>Report-level semantic fidelity</b> — how much of the original meaning survived restructuring</summary>

<br/>

| LLM | BERTScore F1 | Cosine | ROUGE-1 | ROUGE-2 | ROUGE-L |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Llama 4** | **0.92 ± 0.03** | **0.90 ± 0.07** | **0.70 ± 0.15** | 0.60 ± 0.17 | 0.65 ± 0.17 |
| **Mistral** | 0.91 ± 0.03 | 0.89 ± 0.10 | **0.70 ± 0.15** | **0.64 ± 0.16** | **0.67 ± 0.16** |
| Llama 3.2 | 0.90 ± 0.04 | 0.86 ± 0.09 | 0.63 ± 0.20 | 0.58 ± 0.20 | 0.60 ± 0.20 |
| OpenAI | 0.90 ± 0.02 | 0.89 ± 0.08 | 0.63 ± 0.12 | 0.45 ± 0.14 | 0.55 ± 0.15 |
| DeepSeek | 0.88 ± 0.03 | 0.85 ± 0.10 | 0.52 ± 0.14 | 0.39 ± 0.15 | 0.43 ± 0.15 |

</details>

> [!NOTE]
> **Mistral and Llama 4 take the top two positions on both evaluations.** DeepSeek trails throughout despite the full DeepSeek-R1-0528 having 685B parameters — the distilled 8B variant is in fact the smallest model in the comparison, which is a caution against assuming distillation preserves clinical text-structuring ability.

## Repository Contents

```
.
├── prompt.txt                     # the shared instruction template (the controlled variable)
├── llm_csv_report_classifier/     # web app for expert review of structured output
├── text_report/                   # 3 SYNTHETIC example reports (pipeline input)
├── text-reports-LLM-csvs/         # structured output in CSV form
├── patient.txt                    # 3 fictitious patient names
├── quality_check_report.png       # screenshot of the review UI
└── README.md
```

### `prompt.txt`

The single shared instruction template, identical across all five models — the prompt referenced in the paper's *Prompt Engineering and Template Design* section (Online Resource 1). It encodes four elements: role and expertise assignment, de-identification instructions, hallucination constraints (including the `Not stated` fallback when information is absent), and the 45-tag output structure.

> [!WARNING]
> The prompt is the controlled variable of this benchmark. Editing it invalidates any comparison against the reported numbers.

### `llm_csv_report_classifier/`

A local web application for reviewing and quality-checking structured outputs. A reviewer steps through each report tag by tag, which is how the paper's qualitative error analysis — empty fields, content in the wrong tag, fabricated content — was carried out.

<div align="center">
  <img src="quality_check_report.png" alt="Quality check review interface" width="85%"/>
  <br/>
  <sub><b>The review interface</b> — <code>quality_check_report.png</code></sub>
</div>

### `text_report/` &nbsp;·&nbsp; `text-reports-LLM-csvs/` &nbsp;·&nbsp; `patient.txt`

Three synthetic reports in the format the pipeline expects, their structured CSV counterparts, and a dummy name list linking them. These are test fixtures: they let anyone verify the workflow runs without access to the clinical dataset. They are **not real reports and contain no real patient information**.

## Quick Start

**1 — Run the review tool**

```bash
cd llm_csv_report_classifier
npm install
npm run dev
```

Open the URL printed in the terminal (typically `http://localhost:5173`) and point the tool at `text_report/` to see the review workflow.

**2 — Inspect the prompt**

```bash
cat prompt.txt
```

**3 — Structure your own reports**

Serve any of the five models locally (vLLM, Ollama, Hugging Face `transformers`), send `prompt.txt` as the instruction alongside the raw report text, and use `temperature=0.4`, `top_p=0.9`, `max_tokens=4000`. Write output to CSV following the layout in `text-reports-LLM-csvs/`, then load it into the review tool.

### Environment

<table>
<tr><td width="50%" valign="top">

**Review tool**

- Node.js 18+
- npm

</td><td width="50%" valign="top">

**Inference & evaluation** *(released on publication)*

- Python 3.12 · PyTorch
- `transformers`, `rouge-score`, `bert-score`
- `scikit-learn`, `numpy`, `pandas`
- `microsoft/deberta-xlarge-mnli` backbone

</td></tr>
</table>

Experiments ran on **[FILL IN: cluster name]** across V100 (2× Tesla V100-16GB, 754 GB RAM), A100 (2× A100-80GB or 4× A100-40GB), and H100 nodes (up to 8× H100-80GB with NVLink, 1.5 TB RAM). The smaller models run on a single mid-range GPU; Llama 4-Scout needs considerably more memory. Pin exact versions in a `requirements.txt` before reproducing.

## Usage Notes

> [!CAUTION]
> **Zero-shot prompting is not a de-identification mechanism.** The anonymization tag was unreliable across all five models — only Mistral and Llama 4 populated it correctly, and only occasionally. Do not rely on it as a privacy control.

**Behaviour on empty or partial inputs differs sharply between models**, and is the first thing worth testing on your own data:

| Model | Behaviour on a partially empty report |
|:---|:---|
| Llama 4 | Correctly emitted `Not stated`, as instructed |
| Mistral · OpenAI | Returned empty fields instead of the `Not stated` fallback |
| Llama 3.2 · DeepSeek | **Fabricated plausible clinical detail** — e.g. a patient age and sex appearing nowhere in the input |

Also worth knowing:

- **Reports were used as-is.** No spell-checking, no grammar correction, no template normalization — preserving the authenticity of real clinical documentation. Preprocessing your inputs will change results.
- **Tag correctness was decided by expert annotation**, not token overlap or a similarity threshold. A tag counted as incorrect if real information landed in the wrong tag, if it was empty when it should not have been, or if the meaning inverted (`no infarct` vs `infarct`). Automated scoring will not reproduce these numbers exactly.
- **ROUGE and BERTScore diverge meaningfully here.** High BERTScore with low ROUGE-2 means the model reworded the narrative while preserving meaning — fine for search and retrieval, but consider whether terminology shifts matter in your regulatory or billing context.

## Data Availability

The 364 clinical reports (299 patients, ACT Trial) are not included in this repository. [FILL IN: state plainly whether they can be shared; if privacy restrictions prevent it, say so and say why.]

## Citation

```bibtex
@article{Waiting for approval}
```

---

<div align="center">

**Questions about the paper or the code?**

[![Email](https://img.shields.io/badge/kaue.duarte@ucalgary.ca-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kaue.duarte@ucalgary.ca)

</div>
