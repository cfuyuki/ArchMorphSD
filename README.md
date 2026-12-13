# ArchMorphSD

*A research-oriented ComfyUI workflow for generative architectural prototyping, biomimetic morphogenesis, and the comparative evaluation of PEFT strategies using Stable Diffusion XL (SDXL).*

---

## Overview

ArchMorphSD is a custom ComfyUI workflow developed by **Chie Fuyuki** for computational design research on generative architectural prototyping and biomimetic morphogenesis.

It investigates how parameter-efficient fine-tuning (PEFT) and image conditioning, including LoRA and IP-Adapter, adapt Stable Diffusion XL to architectural design tasks.

The workflow supports research on:
- Generative architectural prototyping
- Biomimetic morphogenesis
- Morphological internalization
- Designer agency and control
- Human–AI co-creation
- Morphological diversity and fidelity

ArchMorphSD was used in the published study:

**[PEFT Strategies for Human–AI Co-Creation in Architectural Morphogenesis (AHFE 2026)](https://doi.org/10.54941/ahfe1007968)**

---

## Generative Framework

The workflow integrates:

- Architectural-outline conditioning via **ControlNet**
- LoRA and IP-Adapter modules on top of SDXL
- Hierarchical prompt/token structures for morphogenetic translation
- Consistent sampling and inference settings for comparative evaluation

The workflow enables controlled comparison of four configurations:

| Configuration | Adaptation Strategy |
|---|---|
| A. Baseline | Zero-shot generation |
| B. Shared LoRA | External module transfer |
| C. IP-Adapter | Image-referenced conditioning |
| D. Fine-tuned LoRA | Tafoni-specific internal adaptation |

---

## Repository Contents

- `ArchMorphSD_workflow.json` — ComfyUI workflow file
- `README.md` — Documentation
- `sample_outline/` — Example architectural outline silhouettes

> The biomimetic dataset (Tafoni textures) and the fine-tuned LoRA weights used in the study are not included for ethical and research-integrity reasons.
>
> Users can substitute their own datasets and trained models.

---

## Requirements

- ComfyUI
- Stable Diffusion XL (SDXL) base model
- ControlNet conditioning model (lineart)

Optional modules:

- LoRA loader
- IP-Adapter (Standard version)

---

## How to Use

1. Install ComfyUI.
2. Place the SDXL checkpoint and ControlNet model into the appropriate folders.
3. Load `ArchMorphSD_workflow.json` inside ComfyUI.
4. Replace:
   - `[USER_OUTLINE]` with your architectural silhouette.
   - `[USER_PROMPT]` with your design prompt.
   - `[IPADAPTER_IMAGE]` with an optional natural reference image.
5. Adjust:
   - LoRA strength
   - IP-Adapter weight
   - ControlNet influence schedule

---

## Inference Settings

The following settings were used in the original experimental workflow:

| Parameter | Value |
|---|---|
| Resolution | 1024 × 784 px |
| Sampling steps | 30 |
| Sampler | Euler ancestral |
| Scheduler | SGM Uniform |
| CFG | 3.0 |
| ControlNet strength | 1.0 |
| ControlNet influence schedule | 0.0–1.0 |

---

## Related Research

### AHFE 2026

**PEFT Strategies for Human–AI Co-Creation in Architectural Morphogenesis**

Fuyuki, C., Nagao, S., Grigorev, V., El Filali, R., & Du, J. (2026).

*Human Factors, Architecture, Sustainable Urban Planning and Infrastructure*, Vol. 229, pp. 202–208.

DOI: [10.54941/ahfe1007968](https://doi.org/10.54941/ahfe1007968)

The study examines how different PEFT and conditioning strategies influence morphological fidelity, diversity, prompt responsiveness, and designer control in architectural design.

---

## Related Tools

### MorphEvalBench

A perceptual evaluation toolkit for benchmarking morphological fidelity and diversity in generative architectural design.

[GitHub — MorphEvalBench](https://github.com/cfuyuki/MorphEvalBench)

---

## Citation

If you use ArchMorphSD in academic work, please cite:

Fuyuki, C. (2025). *ArchMorphSD: A custom ComfyUI workflow for architectural morphogenesis* [Computer software]. GitHub.

https://github.com/cfuyuki/ArchMorphSD

---

## Notes on Reproducibility

The workflow is intentionally modular to support:

- Consistent cross-method comparison
- Controlled PEFT parameter variation
- Hierarchical prompting
- Domain-specific morphological exploration

The public repository provides the experimental workflow structure. Exact reproduction of published results requires the original datasets, model weights, and software environment.

---

## License

This repository is released under an academic-use license.

Commercial use requires prior permission from the author.

---

## Author and Contact

**Chie Fuyuki**

Research interests:
Computational Design, Generative AI, Architectural Prototyping, Biomimetic Morphogenesis, and Architectural Phylogenesis.

Email: cfuyuki@gmail.com

GitHub: https://github.com/cfuyuki
