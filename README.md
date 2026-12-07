# CBR-QuATernaryons

A close match in episodic memory can still violate a rule. This project explores how quaternion rotor attention could retrieve useful precedents while giving ineligible cases exactly zero weight. It combines projective retrieval, a deterministic rule mask, fractional rotor adaptation of values, and a null option that returns attention to the local window when the episodic bank has no admissible case.

## Where the work stands

Version 0.2.3 is a 12-page pre-submission manuscript in co-author review. The PDF and LaTeX source ZIP are private pending Shreyan Gondaliya’s approval for public release.

The CPU pilot used 500 generated queries. With the rule mask enabled, the operator found 400 of 400 planted eligible targets and abstained on all 100 queries with no eligible case. With the mask disabled, it selected an ineligible case in every fixture. A separate test compared rotor adaptation with an independent rotation formula. These fixtures isolate the mechanics of the operator. End-to-end long-context accuracy, abstention calibration, and the inference speed of the proposed episodic operator remain open questions.

### Stock llama.cpp decode on Metal

On an Apple M3 Ultra, `llama-bench` build `b12977` decoded more slowly with a stock Q4_0 KV cache at both tested depths. Both runs used the same SmolLM2-135M-Instruct Q4_K_M model weights. Only the key and value cache formats changed. Each entry is the median of six 32-token decode measurements.

| Starting depth (tokens) | FP16 KV (tokens/s) | Q4_0 KV (tokens/s) | Q4_0 change from FP16 |
| ---: | ---: | ---: | ---: |
| 128 | 348.6 | 277.3 | −20.5% |
| 1,024 | 334.1 | 277.9 | −16.8% |

### Matched NVIDIA CUDA test on a Colab Tesla T4

The T4 ran the same stock llama.cpp build, model weights, cache formats, and starting depths as the Metal control. Each table entry is the median of six measurements: 128-token prefill or 32-token decode. The four blocks ran in FP16, Q4_0, Q4_0, FP16 order, for 48 timed samples overall. Checks confirmed that all 31 model layers were offloaded and that CUDA held the KV and compute buffers for both formats.

| Starting depth (tokens) | Phase | FP16 KV (tokens/s) | Q4_0 KV (tokens/s) | Q4_0 change from FP16 |
| ---: | --- | ---: | ---: | ---: |
| 128 | Prefill | 11,699.8 | 10,822.5 | −7.5% |
| 128 | Decode | 454.9 | 410.7 | −9.7% |
| 1,024 | Prefill | 8,473.3 | 7,761.6 | −8.4% |
| 1,024 | Decode | 430.2 | 389.4 | −9.5% |

In a separate allocation check at 1,280 cache cells, the T4's KV buffer shrank from 28.12 MiB with FP16 to 7.92 MiB with Q4_0. Stock Q4_0 saved cache memory and decoded more slowly at both tested depths. The RotorQuant comparison on the same case bank and queries remains open.

## Questions worth testing

| Question | A small first contribution |
| --- | --- |
| How does RotorQuant compare with FP16 KV on the same case bank and queries? | Suggest a RotorQuant configuration, including key and value bit widths. Keep the bank entries, queries, and rule masks fixed. Compare top-five retrieval agreement and fallback decisions against FP16, then measure prefill and decode throughput separately in llama.cpp on the same hardware. |
| When do repeated cases make the null score too eager to reuse memory? | Construct a bank with both duplicate and genuinely independent evidence, then specify what a useful abstention score should do in each case. |
| Which failures can a reviewer trace back to a single decision? | Sketch a minimal trace that records retrieval rank, failed rule, admitted mass, and fallback. A few rows with a worked example are enough. |

If one question overlaps with your work, an issue with a counterexample, a link to a baseline, or a small reproducibility plan is a useful first step. The initial experiments can use synthetic inputs and a local CPU. Participation is voluntary, and the proposed tasks require no paid compute, consulting, or proprietary dependencies. [Open a research issue](https://github.com/000/CBR-QuATernaryons/issues/new)

A contribution that develops into study design, implementation or analysis, and interpretation or writing can become a co-author collaboration. We would agree on scope and credit together and ask everyone named as an author to review and approve the manuscript.

## Related work

- Shreyan Dushyant Gondaliya’s **QuATernaryons** preprint is the precursor for the quaternion rotor direction. [Versioned record](https://doi.org/10.5281/zenodo.23530592)
- Tanat Tonguthaisri’s **Enhancing Academic Advisement with Case-Based Reasoning** motivates checking prerequisites separately from similarity. [Digital edition](https://arxiv.org/abs/2611.08572)
- John D. Pope’s **RotorQuant** investigates rotor transforms for KV-cache compression. It motivates a concrete comparison of memory budgets and retrieval fidelity for this project. [Technical report](https://www.scrya.com/rotorquant/)
- Scrya’s **veloCity** offers a separate example of making system history inspectable through a small event format. It is relevant to the question of how to trace the decisions behind memory retrieval. [Repository](https://github.com/scrya-com/velocity)
