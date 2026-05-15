# HEAT: Heterogeneous Entity-Aware Transformer for Cloze-Style Machine Reading Comprehension

[![Paper](https://img.shields.io/badge/Paper-Springer-blue)](https://link.springer.com/article/10.1007/s11042-026-21221-w)
[![Based on LUKE-Graph](https://img.shields.io/badge/Based%20on-LUKE-orange)](https://github.com/studio-ousia/luke)

<p align="center">
  <img src="figures/HEAT_flowchart.JPG" alt="HEAT Architecture" width="80%"/>
</p>

> **HEAT: A Heterogeneous Entity-Aware Transformer for Efficient and Accurate Cloze-style Machine Reading Comprehension**  
> Shima Foolad, Kourosh Kiani  
> *Multimedia Tools and Applications*, 2026  
> Semnan University, Department of Electrical & Computer Engineering

---

## Overview

Transformer models have achieved strong results in machine reading comprehension (MRC), yet they struggle with complex reasoning tasks due to the absence of explicit relational knowledge in input sequences. Existing solutions often rely on external knowledge graphs, which introduce challenges in knowledge selection, availability, and processing overhead.

**HEAT** addresses this by integrating reasoning knowledge from a *document-derived heterogeneous graph* directly into the transformer's self-attention mechanism — eliminating any external dependencies.

HEAT employs a **fusion attention pattern** composed of three components:

- **Global-Local Attention** — for word tokens
- **Graph-Based Attention** — prioritising entity tokens connected in the heterogeneous graph
- **Relationship-Aware Attention** — between entity and word tokens

These components are enhanced by relative position labels integrated into LUKE's entity-aware self-attention framework.

---

## Results

HEAT is evaluated on three cloze-style MRC benchmarks requiring different reasoning skills.

### ReCoRD (Commonsense Reasoning)

| Group | Model | Dev F1 | Dev EM | Test F1 | Test EM |
|---|---|---|---|---|---|
| Human | Human | 91.64 | 91.28 | 91.69 | 91.31 |
| BERT-based | BERT-Large | 72.2 | 70.2 | 72.0 | 71.3 |
| BERT-based | RoBERTa | 89.5 | 89.0 | 90.6 | 90.0 |
| Graph-based | KELM | 75.6 | 75.1 | 76.7 | 76.2 |
| LLM | T5-11B | 93.8 | 93.2 | 94.1 | 93.4 |
| LUKE-based | LUKE | 91.4 | 90.8 | 91.2 | 90.6 |
| LUKE-based | LUKE-Graph | 91.36 | 90.95 | 91.5 | 91.2 |
| **Ours** | **HEAT-500M** | **92.14** | **91.61** | **92.2** | **91.7** |

### WikiHop (Multi-Hop Reasoning)

| Group | Model | Dev ACC | Test ACC |
|---|---|---|---|
| Human | Human | — | 74.1 |
| Attention-based | ETC-large | 79.8 | 82.3 |
| Graph-based | HDEGraph | 68.1 | 70.9 |
| LUKE-based | LUKE | 73.2 | 77.1 |
| LUKE-based | LUKE-Graph | 77.8 | 81.0 |
| **Ours** | **HEAT** | **79.1** | **82.7** |

### CliCR (Clinical Reasoning)

| Model | Test F1 | Test EM |
|---|---|---|
| Human Expert | 53.7 | 35.0 |
| Gated-Attention Reader | 33.9 | 14.9 |
| LUKE | 38.72 | 29.3 |
| LUKE-Graph | 39.53 | 30.1 |
| **HEAT** | **43.62** | **31.5** |

HEAT surpasses LUKE by **+1.1%**, **+5.6%**, and **+2.2%** (Test F1/ACC) on ReCoRD, WikiHop, and CliCR respectively, and consistently outperforms LUKE-Graph across all benchmarks.

---

## Comparison with Large Language Models

HEAT-500M was benchmarked against three large language models on ReCoRD: T5-11B (11B parameters), PaLM-540B (540B parameters), and DeBERTa-1.5B (1.5B parameters). These models outperform HEAT by modest margins of +1.7 EM, +1.6 EM, and +2.4 EM respectively — but at a dramatically higher computational cost.

| Model | Architecture | Parameters | Test EM | ΔEM vs HEAT |
|---|---|---|---|---|
| **HEAT (Ours)** | Encoder-only | 500M | 91.7 | — |
| T5-Large | Encoder-Decoder | 770M | 85.9 | −5.8 |
| DeBERTa-1.5B | Encoder-Decoder | 1.5B | **94.1** | +2.4 |
| T5-11B | Encoder-Decoder | 11B | 93.4 | +1.7 |
| PaLM-540B | Decoder-only | 540B | 93.3 | +1.6 |
| ST-MoE-32B | MoE | 269B | 95.1 | +3.4 |
| Turing NLR v5 XXL | — | 5.4B | **95.9** | +4.2 |

**Key takeaways:**

- **Efficiency vs. scale.** HEAT-500M outperforms T5-Large (770M parameters) by +5.4 F1 and +5.8 EM on ReCoRD, demonstrating that a smaller, task-specific model can surpass a larger general-purpose one.
- **Competitive with billion-parameter models.** The gap between HEAT and the LLMs above (T5-11B, PaLM-540B) is narrow — just 1–2 EM points — despite those models having 2× to over 1000× more parameters.
- **Architecture fit matters.** HEAT's encoder-only design is particularly well-suited to commonsense and cloze-style reasoning. Encoder-decoder models like T5 and DeBERTa are more versatile across NLP tasks but carry significant overhead. Decoder-only models like PaLM demand even greater compute, limiting their accessibility for researchers and practitioners without large-scale infrastructure.
- **Graph-based reasoning as a lightweight alternative.** Rather than scaling parameters, HEAT leverages graph-based reasoning and relative position embeddings to handle multi-hop reasoning and entity relationships. This makes it interpretable, lightweight, and practical for resource-constrained deployments.

In summary, HEAT offers a strong efficiency–performance trade-off: competitive accuracy on complex reasoning benchmarks, with far lower training and inference costs than frontier LLMs.

---

## Datasets

This work uses three cloze-style reading comprehension datasets, each designed to probe a different reasoning capability:

| Dataset | Task | Domain |
|---|---|---|
| [ReCoRD](https://sheng-z.github.io/ReCoRD-explorer/) | Commonsense reasoning | News articles |
| [WikiHop](https://qangaroo.cs.ucl.ac.uk/) | Multi-hop reasoning | Wikipedia |
| [CliCR](https://github.com/clips/clicr) | Clinical reasoning | Medical case reports |

All three are cloze-style tasks where answers are selected from candidate entities within the document, making them well-suited for evaluating entity-aware reasoning methods.

---

## Citation

If you use HEAT in your research, please cite:

```bibtex
@article{foolad2026heat,
  title     = {HEAT: A Heterogeneous Entity-Aware Transformer for Efficient and Accurate Cloze-style Machine Reading Comprehension},
  author    = {Foolad, Shima and Kiani, Kourosh},
  journal   = {Multimedia Tools and Applications},
  year      = {2026},
  publisher = {Springer}
}
```

---

## Contact

| Author | Role | Email |
|---|---|---|
| Kourosh Kiani | Corresponding Author | kourosh.kiani@semnan.ac.ir |
| Shima Foolad | Contributing Author | sh.foolad@semnan.ac.ir |

Department of Electrical & Computer Engineering, Semnan University, Semnan, Iran.
