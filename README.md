# Benchmarking Open-Weight LLMs for Structuring Unstructured Stroke Imaging Reports

Repository for: *"[FILL IN: full paper title]"*
[FILL IN: venue / journal / year]

**NOTE ON CODE RELEASE:** the inference and evaluation scripts that integrate the components below will be made available in this repository upon publication of the paper. What is provided now is the prompt, the quality-check web tool, and dummy example data so the workflow can be inspected and reproduced end-to-end on non-clinical inputs.

**EMAIL ME AT:** <kaue.duarte@ucalgary.ca>

---

## INTRODUCTION

Diagnostic imaging reports accumulate as large repositories of unstructured free text. The content is clinically rich but hard to search, aggregate, or reuse retrospectively, because hospitals do not share a template or a controlled vocabulary.

This work benchmarks five publicly available, open-weight LLMs on the task of converting unstructured stroke care reports into structured, indexed metadata. All models were evaluated **zero-shot** — no fine-tuning, no few-shot examples — using a single shared, clinician-validated prompt template and a fixed set of **45 clinically relevant tags**. Evaluation was done both at the **tag level** (recall, F1 against expert-annotated references) and at the **report level** (ROUGE-1/2/L, BERTScore, global cosine similarity), which prior work in this area rarely combines.

The dataset used in the paper consists of 364 unstructured reports from 299 patients, extracted from DICOM headers of non-contrast CT after routine clinical care (ACT Trial). **That data is not in this repository** — see [DATA & PRIVACY NOTE](#data--privacy-note).

## METHOD (brief)

Each unstructured report is passed to an LLM together with a shared instruction template that (1) assigns a clinical role and expertise, (2) instructs de-identification of identifying fields, (3) applies explicit anti-hallucination constraints (models must emit `Not stated` rather than invent content), and (4) fixes the output structure to the 45-tag schema. The structured output is then flattened to CSV for inspection and scoring, and reviewed through the quality-check web tool included here.

Inference settings were held identical across all models: **temperature = 0.4, top-p = 0.9, max tokens = 4000**.

### Evaluated models

| Model | Size | Architecture notes |
|---|---|---|
| Meta Llama 3.2 | 11B | Dense transformer, RoPE |
| Meta Llama 4-Scout | 190B total / 17B active, 16 experts | Mixture-of-experts, iRoPE, grouped-query attention |
| Mistral Small 3.2 | 24B | Instruction-tuned, long context (128k) |
| DeepSeek R1 8B | 8B | Chain-of-thought distillation from DeepSeek-R1-0528 (685B) |
| OpenAI OSS-20B | 20B | Decoder-only, gpt-oss family |

Model weights are not redistributed here; all five are publicly available from their respective providers, and the exact variants are named in the paper.

## REPOSITORY CONTENTS & EXPLANATION

```
.
├── prompt.txt
├── llm_scv_report_classifier/
├── text_report/
├── text-reports-LLM-csvs/
├── patient.txt
├── quality_check_report.png
└── README.md
```

- **`prompt.txt`**
  The single shared instruction template used to reorganize the clinical reports, identical across all five models. This is the prompt referenced in the paper (Section: *Prompt Engineering and Template Design*) and corresponds to Online Resource 1. It encodes the role assignment, the de-identification instructions, the hallucination constraints (including the `Not stated` fallback for missing information), and the 45-tag output schema. Reproducing the benchmark means using this file verbatim — the fair-comparison claim depends on the prompt being unchanged between models.

- **`llm_scv_report_classifier/`**
  A local web application for reviewing and quality-checking the structured outputs. It loads the LLM-generated reports and lets a reviewer step through them tag by tag, which is how the qualitative error analysis in the paper (empty fields, misplaced content, hallucinated content) was carried out. See [QUICK START](#quick-start) for how to run it, and `quality_check_report.png` for a screenshot of the interface.

- **`text_report/`**
  Three **dummy** example reports in the format the pipeline expects as input. These were AI-generated to resemble the style and structure of previously seen reports. **They are synthetic test fixtures only — they are not real patient reports and contain no real patient information.** Their purpose is to let anyone run the tool and confirm the pipeline works without access to the clinical dataset.

- **`text-reports-LLM-csvs/`**
  The structured outputs organized into CSV, one row/column layout per report, which is the format used for readability and for downstream scoring. These correspond to the dummy reports above.

- **`patient.txt`**
  A dummy list of three patient names used to link the example reports. **Fictitious names only.**

- **`quality_check_report.png`**
  Screenshot of the review interface produced by `llm_scv_report_classifier`.

![Quality check interface](quality_check_report.png)

## REQUIREMENTS & RECOMMENDED ENVIRONMENT

**Web review tool**

- Node.js 18+ and npm

**Inference and evaluation** (scripts released on publication)

- Python 3.12
- PyTorch
- `transformers`, `rouge-score`, `bert-score`, `scikit-learn`, `numpy`, `pandas`
- `microsoft/deberta-xlarge-mnli` as the embedding backbone for BERTScore and global cosine
- GPU strongly recommended. Experiments in the paper were run on [FILL IN: cluster name], across V100 (2× Tesla V100-16GB, 754 GB RAM), A100 (2× A100-80GB or 4× A100-40GB), and H100 nodes (up to 8× H100-80GB with NVLink, 1.5 TB RAM). The smaller models (DeepSeek R1 8B, Llama 3.2 11B) run on a single mid-range GPU; Llama 4-Scout needs substantially more memory.

Pin exact versions in a `requirements.txt` before reproducing.

## QUICK START

**1. Run the quality-check web tool**

```bash
cd llm_scv_report_classifier
npm install
npm run dev
```

Then open the URL printed in the terminal (typically `http://localhost:5173`). Point the tool at the dummy reports in `text_report/` to see the review workflow.

**2. Inspect the prompt**

```bash
cat prompt.txt
```

**3. Reproduce structuring on your own reports**

Serve one of the five models locally (via your preferred runtime — vLLM, Ollama, Hugging Face `transformers`, etc.), send `prompt.txt` as the instruction together with the raw report text, and use `temperature=0.4`, `top_p=0.9`, `max_tokens=4000`. Write the structured output to CSV following the layout in `text-reports-LLM-csvs/`, then load it into the web tool for review.

## USAGE NOTES

- The prompt is the controlled variable in this benchmark. Editing it invalidates comparison against the reported numbers.
- Reports in the study were used **as-is**: no spell-checking, no grammar correction, no template normalization. Preprocessing your inputs will change results.
- Model behaviour on partially empty inputs differed sharply and is worth checking first on your own data: Mistral and OpenAI OSS returned empty fields, Llama 4-Scout correctly emitted `Not stated`, and Llama 3.2 and DeepSeek tended to fabricate plausible clinical detail (e.g. a patient age and sex that appeared nowhere in the input). Treat empty-input behaviour as a smoke test.
- The anonymization tag was unreliable across all five models. **Zero-shot prompting is not a de-identification mechanism** — do not rely on it as a privacy control.
- Tag-level correctness in the paper was decided by expert annotation, not by token overlap or a semantic similarity threshold. A tag counted as incorrect if real information landed in the wrong tag, if the tag was empty when it should not have been, or if the meaning was inverted (e.g. "no infarct" vs "infarct"). Automated scoring will not reproduce those numbers exactly.
- ROUGE and BERTScore diverge meaningfully here. High BERTScore with low ROUGE-2 indicates the model reworded the narrative while preserving meaning — acceptable for search and retrieval, but consider whether terminology changes matter for your regulatory or billing context.

## DATA & PRIVACY NOTE

The 364 clinical reports evaluated in the paper are **not** included in this repository. [FILL IN: state whether the reports can be shared and, if not, why.]

Everything under `text_report/`, `text-reports-LLM-csvs/`, and `patient.txt` is synthetic. The reports were AI-generated to imitate the format of real ones, and the patient names are invented. No real patient data is present anywhere in this repository.

## CITATION

If you use this prompt, tool, or benchmark, please cite:

```bibtex
@article{FILL_IN,
  title   = {FILL IN},
  author  = {FILL IN},
  journal = {FILL IN},
  year    = {FILL IN}
}
```

## LICENSE

[FILL IN: e.g. MIT — see `LICENSE`.]

## CONTACT

For questions about the paper or the code, e-mail <kaue.duarte@ucalgary.ca>
