# adaptMLLM v2

*A modernised fine-tuning and evaluation pipeline for Multilingual Language Models (MLLMs) on low-resource neural machine translation — with a Colab-first hardware profile toggle, integrated BLEU/ChrF/TER metrics, stronger decoding, and built-in explainability.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Transformers 4.46+](https://img.shields.io/badge/🤗%20Transformers-4.46+-orange.svg)](https://github.com/huggingface/transformers)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/adaptNMT/adaptMLLM/blob/v2-bablu/adaptMLLM_en2ga.ipynb)

---

## About this branch

adaptMLLM v2 is a major update to the [adaptMLLM](https://github.com/adaptNMT/adaptMLLM) framework originally developed by Séamus Lankford ([Lankford et al., 2023](https://doi.org/10.3390/info14120638)). It targets the same workflow — fine-tuning NLLB-200 on low-resource parallel corpora such as **gaHealth** (Irish ↔ English) — but rebuilt around the current Hugging Face Transformers stack (4.46+) and extended with score-boosting techniques, richer evaluation, and explainability.

Both directions (EN → GA and GA → EN) are covered by the **same notebook** — set `s_lang` / `t_lang` to switch.

---

## What's new in v2

### 🔧 Modernised dependency stack
- **`transformers>=4.46,<5.0`** — v1 pinned `4.24`; Transformers 5.x broke `processing_class` / `eval_strategy` and is guarded against
- **DeepSpeed removed** — no longer needed on Transformers 4.41+, and its single-GPU launcher was error-prone on Colab
- **Version-locking cell** — capture exact working versions to Drive after a good run, restore on future runs, so a Colab package refresh can't silently break the environment

### ⚙️ Hardware Profile toggle
A single dropdown drives model size, precision, LoRA/DoRA, batch size, gradient accumulation, and optimiser choice — no more hunting through cells to reconcile settings:

| Profile     | GPU                   | Model                 | Precision           | Purpose                                    |
| ----------- | --------------------- | --------------------- | ------------------- | ------------------------------------------ |
| `Free_T4`   | T4 (~15 GB VRAM)      | NLLB-200 600M         | 8-bit + LoRA        | Free-tier smoke test                       |
| `Pro_Plus`  | A100 / L4 (40 GB+)    | NLLB-200 1.3B (or 3.3B) | FP16 / BF16, full FT | Full-accuracy run (paper methodology)    |

Recommended workflow: smoke-test on `Free_T4`, then switch to `Pro_Plus` for the paper run.

### 📊 Full evaluation harness in `compute_metrics`
- **BLEU + ChrF + TER** reported jointly — matches the gaHealth and adaptMLLM paper conventions (BLEU in points, ChrF and TER on 0–1 scale)
- **Early stopping** with `load_best_model_at_end` — keeps the best epoch, halts once BLEU plateaus
- **Label smoothing** slider (0.00–0.20) — small reliable gain, curbs overfitting
- **Beam search + length penalty** configurable at both eval and inference time
- **LoRA / DoRA** parameter-efficient fine-tuning (DoRA = weight-decomposed LoRA, ICML'24)

### 🎯 Decoding & post-training
- **MBR / QE-reranked decoding** *(optional, novel)* — sample an n-best list and pick the sentence with the highest ChrF against the others; a stronger baseline than single-beam
- **Checkpoint averaging (SWA-style)** *(optional)* — average the last N checkpoints and **persist to disk** (an earlier in-memory-only version was silently discarded by the next `from_pretrained` reload)
- **Back-translation augmentation** *(optional, Tier 3)* — corpus expansion via the reverse-direction NLLB model

### 🔬 Rigor & explainability
- **COMET** *(optional)* — neural quality metric on its own 0–1 scale, reported in a separate column
- **Bootstrap significance testing** *(optional)* — 95% confidence intervals via paired bootstrap resampling
- **Cross-attention heatmap** *(XAI)* — which source tokens the model attended to for each generated target token

### 💾 Reliability
- **Verified Drive-save** — asserts model weights actually landed in Drive after copy, so a crash during the long save can't silently lose the run
- **Compute-usage log** — lightweight record for Colab-credit accounting

---

## Validated results

Reference runs on the **gaHealth** health-domain test set. Both directions were fine-tuned on `facebook/nllb-200-distilled-600M` (full fine-tune, no LoRA, 5 epochs) using the `Free_T4` profile:

| Direction | Base model                          | Fine-tune       | Epochs             | Test BLEU | Test ChrF | Test TER |
| --------- | ----------------------------------- | --------------- | ------------------ | --------- | --------- | -------- |
| EN → GA   | `facebook/nllb-200-distilled-600M`  | Full (no LoRA)  | 5 (best: epoch 4)  | **29.71** | **0.5601**| **0.5492**|
| GA → EN   | `facebook/nllb-200-distilled-600M`  | Full (no LoRA)  | 5 (final epoch)    | **49.98** | **0.7080**| **0.3731**|

> ChrF and TER are on the 0–1 scale to match the gaHealth and adaptMLLM paper conventions; BLEU is in points.

The GA → EN direction reports substantially higher scores than EN → GA, consistent with the pattern reported in the original adaptMLLM paper ([Lankford et al., 2023](https://doi.org/10.3390/info14120638)) — English is the higher-resource target and Irish morphology makes GA generation harder than GA comprehension.

---

## Quick start

1. Open the notebook in Colab (badge above) or upload it manually
2. Mount Google Drive and set `results_dir` (default: `exp/LLM/gaHealth`)
3. Choose a **Hardware Profile** — start with `Free_T4`, promote to `Pro_Plus` for the full run
4. Set the language codes:
   - **EN → GA**: `s_lang="eng_Latn"`, `t_lang="gle_Latn"`
   - **GA → EN**: `s_lang="gle_Latn"`, `t_lang="eng_Latn"`
5. Upload `train.json`, `validation.json`, `test.json` (a built-in CSV → JSON converter is provided)
6. Run cells top-to-bottom

> ⚠️ **Irish language code**: FLORES+ and NLLB use `gle_Latn` for Irish. `gla_Latn` is Scottish Gaelic — a different language.

---

## Data format

Each line in `train.json` / `validation.json` / `test.json` is a translation record:

```json
{"translation": {"eng_Latn": "Wash your hands regularly.", "gle_Latn": "Nigh do lámha go rialta."}}
```

For CSV sources, use the built-in [`hone`](https://pypi.org/project/hone/) converter cell.

---

## Repository structure

```
adaptMLLM/
├── adaptMLLM_en2ga.ipynb    # v2 notebook — direction-agnostic, both EN↔GA covered
├── README.md                # this file
└── (existing v1 files preserved on the main branch)
```

---

## Citation

If you use adaptMLLM v2 in your research, please cite **both** the original framework and this update.

**Original framework:**
```bibtex
@article{lankford2023adaptmllm,
  title     = {adaptMLLM: Fine-Tuning Multilingual Language Models on Low-Resource Languages with Integrated LLM Playgrounds},
  author    = {Lankford, S{\'e}amus and Afli, Haithem and Way, Andy},
  journal   = {Information},
  volume    = {14},
  number    = {12},
  pages     = {638},
  year      = {2023},
  publisher = {MDPI},
  doi       = {10.3390/info14120638}
}
```

**v2 update:**
```bibtex
@misc{saad2026adaptmllmv2,
  title        = {adaptMLLM v2: A modernised fine-tuning pipeline for low-resource neural machine translation},
  author       = {Saad, Muhammad Muneeb and Lankford, S{\'e}amus and Afli, Haithem},
  year         = {2026},
  month        = aug,
  publisher    = {ADAPT Centre, Munster Technological University},
  howpublished = {\url{https://github.com/adaptNMT/adaptMLLM/tree/v2-bablu}}
}
```

---

## Authors & acknowledgements

- **Original author**: Séamus Lankford (ADAPT Centre, MTU)
- **v2 author / maintainer**: Muhammad Muneeb Saad (ADAPT Centre, MTU) — [muhammadmuneeb.saad@mtu.ie](mailto:muhammadmuneeb.saad@mtu.ie)
- **Supervisors**: Dr. Séamus Lankford, Dr. Haithem Afli

This work is part of ongoing research at the [ADAPT Centre](https://www.adaptcentre.ie/), Munster Technological University, on low-resource neural machine translation for **Gaeilge** (Irish).

---

## License

Released under the [MIT License](https://opensource.org/licenses/MIT) — see the notebook header for the full text.

---

<sub>*© 2021–2026 ADAPT Centre, DCU / MTU, Ireland.*</sub>
