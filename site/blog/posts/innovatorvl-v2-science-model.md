---
date: 2026-12-24
slug: innovatorvl-v2-science-model
short: "A 9B model that reads charts"
categories: [Research, Evaluation, AI governance]
tags: [multimodal, document extraction, open models, benchmarks, research claims, AutoPublished]
audience: [CTOs and heads of technology, Heads of data, AI and ML engineers, "Risk, compliance and legal"]
section: AI insight
---

# InnovatorVL-v2: A Small Open Model That Reads Charts, and What to Check Before Trusting It

I’ve spent 25 years in financial data and trading technology, so I’m always looking for tools that can turn unstructured documents into clean, usable data. InnovatorVL-v2 is a 9B-parameter multimodal model that takes images of charts, tables and document pages, plus text, and answers in text. In this post I’ll explain what it does, why it could matter outside research labs, what risks you should watch for, and what I’d try next before putting it into production.

<!-- more -->

## What it is

InnovatorVL-v2 is a dense 9B-parameter model that takes an image, or an image with text, and answers in text. It is built on Qwen3.5-9B-Base by researchers at Shanghai Jiao Tong University and DP Technology, and [the paper (arXiv 2612.21257)](https://huggingface.co/papers/2612.21257) appeared on December 14, 2026.

The interesting part for me is less the architecture than the data discipline. The team trained mostly on curated public image-text collections, kept only 7M of the instruction examples they started with, and generated science questions from figures that can't be answered from the caption alone. Their reinforcement step, VEC-RL, spreads the credit for a right or wrong answer towards the parts of it that depend on the image. [A longer summary of the method](https://hyper.ai/en/papers/2612.21257) covers the details.

[The model card](https://huggingface.co/InnovatorLab/InnovatorVL-v2) reports 22 benchmarks, run by the authors with thinking disabled: averages of 80.18 on general tasks, 59.71 on science and 61.56 on spatial reasoning. Against Qwen3.5-9B it wins on 21 of 22 (the exception is SimpleVQA) and gains 17.70 points on the science average. Against the strongest other baseline in each category the margins are smaller: +3.32, +12.46 and +1.17. The scores closest to my world are document and chart reading: DocVQA 96.76, ChartQA 89.24, InfographicVQA 87.69 and OCRBench 88.20. None of those benchmarks is made of financial documents.

[Version 1](https://huggingface.co/papers/2601.19325) (January 2026) was described as fully reproducible. For v2, [one paper summary](https://www.opentrain.ai/papers/innovatorvl-v2-a-multimodal-large-language-model-for-scientific-discovery-and-in--arxiv-2612.21257/) found no maintained training code. The model card lists the weights, quantized versions and an evaluation harness on GitHub, and says no inference provider hosts it.

The licence is listed as "other", and the card says the field is a placeholder the owner must set before anyone relies on the model commercially. The card has no intended-uses or limitations section.

## Why it matters beyond AI labs

Many industries rely on documents that mix text, tables and figures—financial research reports, clinical trial PDFs, engineering drawings, chemical reaction schemes, insurance claims with embedded charts. A model that can read these images and return structured data could save analysts hours of manual extraction.

### Worked example: investment research team

An equity research desk receives hundreds of broker PDFs and company presentations each week. The key financial figures are often buried in chart images or scanned tables. This is an illustration, not something I've built. With a model like InnovatorVL-v2, the team could run a local pipeline that pulls the values out of chart images and tables into a spreadsheet, tagging each entry with its source page. Code then recomputes totals and flags mismatches, and a human reviewer checks a sample before any report uses the data. Because the weights are published, with quantized versions, the team could in principle run it in-house so documents need not leave the building. I haven't tested what hardware that needs, what it costs or how accurate it is on broker research, and the sources don't say.

### Other sectors

* **Health care**: extracting results tables from clinical study reports. The failure to test for is a unit or decimal misread that still looks plausible.
* **Pharmaceuticals and chemicals**: reading molecule structures (MolParse 75.40) or reaction diagrams (OpenRxn 56.50). The reaction score is the weakest of the ones listed, so expect a high review rate.
* **Manufacturing and energy**: pulling figures from inspection or audit reports with embedded charts. No benchmark here covers engineering drawings, so this one is pure speculation.

In each case the same pattern applies: automated extraction, programmatic validation against source pages, and human sign-off before downstream use.

## What I'd watch out for

| Issue | Why it matters | Control |
|-------|----------------|----------------------------------------|
| **Licence placeholder** | The licence is listed as "other" and the card says the owner must set it before anyone relies on the model commercially. Until then it is a research tool only. | Registry and provenance, MODEL-01 and SEC-06 ([the governance standard](../../blog/posts/governance.md)) |
| **Benchmark reliability** | Benchmarks were run with “thinking disabled” and the number of first-place rankings differs between sources (17 vs 18). These are the authors' own results; performance on real financial or clinical documents is unknown. | Golden set and eval gate, EVAL-01 and MODEL-02 |
| **No published limitations** | The model card has no intended-uses or limitations section, and one summary of the paper found no specific industrial use cases, despite the title mentioning “Industry”. | Use-case card, HITL-04 ([the governance standard](../../blog/posts/governance.md)) |
| **Extraction errors** | A misread axis can produce a plausible but incorrect value. Errors are silent unless checked against the source page. | Traceability and human approval, OBS-02 and HITL-02 |
| **Training data provenance** | The training corpora are public web datasets; each dataset’s licence must be reviewed to ensure compliance with corporate policy. | Usage rights, DATA-04 |

A practical approach is to run the model on a small, representative set of your own documents, compare its output against ground truth, and establish an error-rate threshold before scaling up.

## What I'd try next

1. **Commercial licence**: Contact the model owners to confirm that a commercial licence can be granted and what terms apply.
2. **Training data provenance**: ask for the v2 data mix and training code, so the licences of the public corpora can go through legal review.
3. **Domain-specific fine-tuning**: Even though the model already includes 7M instruction examples, a small domain-specific fine-tune (e.g., financial statements) could reduce extraction errors on your documents.
4. **Speed and cost profiling**: Measure inference latency and GPU utilisation on typical hardware to determine whether the model can run in real-time or batch mode for your use case.
5. **Robustness testing**: Create a test suite of charts, tables and scanned pages that reflect the variety you encounter (different fonts, colours, noise levels) and evaluate the model’s performance across them.

If any of these steps reveal significant gaps—licence restrictions, poor domain accuracy, or prohibitive inference costs—I would drop InnovatorVL-v2 from the shortlist. If they don't, it is a reasonable candidate for a carefully governed extraction pilot of my own.

*Drafted with AI agents: a local model on my own server wrote the first draft from a topic my scout found, Claude reviewed and edited it, it passed every automated check, and I approved it for publishing.*
