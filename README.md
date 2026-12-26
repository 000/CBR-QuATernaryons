# CBR-QuATernaryons

**When a memory looks relevant, what makes it safe to reuse?** A strong match can still fail a prerequisite. CBR-QuATernaryons combines similarity search with explicit rules and a fallback. We also study which keys and values in a transformer’s memory benefit most from higher precision.

[Explore the interactive lessons](https://quaternaryons.purposebuilt.app/lessons/) · [Read the math guide](https://quaternaryons.purposebuilt.app/guide/) · [Inspect the experiment costs](https://quaternaryons.purposebuilt.app/costs/)

## How the rule works

![In this teaching example, A scores 0.94 but fails the rule. B and C pass, and B ranks first with 0.81.](assets/eligible.png)

Imagine three past cases with similarity scores from 0 to 1. A score ranks a match. A separate rule determines whether the case can contribute.

| Case | Similarity | Prerequisite | Result |
| :--- | ---: | :--- | :--- |
| A | 0.94 | Fails | Excluded |
| B | 0.81 | Passes | Highest eligible score |
| C | 0.67 | Passes | Also eligible |

In this invented example, **B** ranks first among eligible cases. The full operator can combine eligible values. Every excluded case gets zero weight. If all cases fail, the null option routes attention back to the local window.

<details>
<summary>What happens if all three fail?</summary>

![All three cases fail the prerequisite. The model returns to recent context.](assets/fallback.png)

The scores still read 0.94, 0.81, and 0.67. None of the three cases contributes. The model uses its recent context.

</details>

[Watch the 10-second lesson on Figma](https://www.figma.com/riffs/c63f676d-1ca5-46b9-81dd-0c026a5c8ab0) · [View all three graphics on Pen](https://www.pen.dev/aiops/cbr-quaternaryons) · [Trace the decisions](assets/eligibility.png) · [Download the MP4](https://github.com/000/CBR-QuATernaryons/raw/refs/heads/main/assets/rule-shift.mp4)

## Project status

The current manuscript is **v1.0 RC3 Revision 1**. Preprint deposit is pending. This page covers the learning companion and previously public measurements. The manuscript, source archive, research code and supporting materials have separate release decisions.

## Earlier public benchmarks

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

## Learning companion

The [16 interactive lessons](https://quaternaryons.purposebuilt.app/lessons/) start with arithmetic and lead into embeddings, rotations, attention, and memory. The original companion posters show how a change in time affects throughput and how attention combines two values. [See the original arithmetic and attention lesson](https://www.figma.com/riffs/b0cab254-2434-446d-90c4-fc26d35ee34e)

## Related work

- Shreyan Dushyant Gondaliya’s **QuATernaryons** introduced the calibrated rotor butterfly. The independent implementation follows v0.2.0. The updated preprint describes the revised mixing analysis and additional methods. [v0.2.0](https://doi.org/10.5281/zenodo.23530592) · [v0.3.0](https://doi.org/10.5281/zenodo.25590315)
- Tanat Tonguthaisri’s **Enhancing Academic Advisement with Case-Based Reasoning** motivates checking prerequisites separately from similarity. [Digital edition](https://arxiv.org/abs/2611.08572)
- John D. Pope’s **RotorQuant** investigates rotor transforms for KV-cache compression. It motivates a concrete comparison of memory budgets and retrieval fidelity for this project. [Technical report](https://www.scrya.com/rotorquant/)
- Scrya’s **veloCity** offers a separate example of making system history inspectable through a small event format. It is relevant to the question of how to trace the decisions behind memory retrieval. [Repository](https://github.com/scrya-com/velocity)
