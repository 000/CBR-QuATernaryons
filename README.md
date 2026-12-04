# CBR-QuATernaryons

A close match in episodic memory can still violate a rule. This project explores how quaternion rotor attention could retrieve useful precedents while giving ineligible cases exactly zero weight. It combines projective retrieval, a deterministic rule mask, fractional rotor adaptation of values, and a null option that returns attention to the local window when the episodic bank has no admissible case.

## Where the work stands

This is a pre-submission research project. The review packet contains an eight-page manuscript, its LaTeX source, and a PyTorch operator with synthetic tests. The paper and code are in author review. This repository will be the versioned home for the release and follow-up experiments.

The CPU pilot used 500 generated queries. With the rule mask enabled, the operator found 400 of 400 planted eligible targets and abstained on all 100 queries with no eligible case. With the mask disabled, it selected an ineligible case in every fixture. A separate test compared rotor adaptation with an independent rotation formula. These fixtures isolate the mechanics of the operator. End-to-end long-context accuracy, calibrated abstention, and inference speed are open experiments.

## Questions worth testing

| Question | A small first contribution |
| --- | --- |
| How much does low-bit cache storage change which cases rank highest? | Propose a matched-memory comparison between an uncompressed bank and an independently implemented low-bit baseline. A small CPU experiment could report top-k agreement and changes in null mass. |
| When do repeated cases make the null score too eager to reuse memory? | Construct a bank with both duplicate and genuinely independent evidence, then specify what a useful abstention score should do in each case. |
| Which failures can a reviewer trace back to a single decision? | Sketch a minimal trace that records retrieval rank, failed rule, admitted mass, and fallback. A few rows with a worked example are enough. |

If one question overlaps with your work, an issue with a counterexample, a link to a baseline, or a small reproducibility plan is a useful first step. The initial experiments can use synthetic inputs and a local CPU. Participation is voluntary, and the proposed tasks require no paid compute, consulting, or proprietary dependencies. [Open a research issue](https://github.com/000/CBR-QuATernaryons/issues/new)

A contribution that develops into study design, implementation or analysis, and interpretation or writing can become a co-author collaboration. We would agree on scope and credit together and ask everyone named as an author to review and approve the manuscript.

## Related work

- Shreyan Dushyant Gondaliya’s **QuATernaryons** preprint is the precursor for the quaternion rotor direction. [Versioned record](https://doi.org/10.5281/zenodo.23530592)
- Tanat Tonguthaisri’s **Enhancing Academic Advisement with Case-Based Reasoning** motivates checking prerequisites separately from similarity. [Digital edition](https://arxiv.org/abs/2611.08572)
- John D. Pope’s **RotorQuant** investigates rotor transforms for KV-cache compression. It motivates a concrete comparison of memory budgets and retrieval fidelity for this project. [Technical report](https://www.scrya.com/rotorquant/)
- Scrya’s **veloCity** offers a separate example of making system history inspectable through a small event format. It is relevant to the question of how to trace the decisions behind memory retrieval. [Repository](https://github.com/scrya-com/velocity)
