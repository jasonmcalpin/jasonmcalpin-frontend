# Engineering model maintenance — research methodology

This snapshot accompanies [Can Small Language Models Actually Maintain Software?](https://jasonmcalpin.com/bytes/can-small-language-models-actually-maintain-software). It contains the four historical embedded-baseline longitudinal trajectories, not all 78 planned campaign observations. There are two model cards and 36 planned stage outcomes (34 completed, one partial, one unexecuted). Completed does not mean passed.

## Reproduction

Use the [frozen BML repository revision](https://github.com/jasonmcalpin/browser-model-lab/blob/64399b37adfb27225a6888ceae9c841fce1f0889/experiments/engineering-lab/reference-manifest.json), the declared model cards, runtime settings, test scenario, trusted execution policy and guidance definitions in this package. The frozen plans are linked in the result records. This package is descriptive, not an executable benchmark bundle: use the BML isolation and runtime tooling from source and configure an authorized local endpoint. The later corrected acceptance contract is not equivalent to the historical acceptance contract.

All four original conditions used 8,192 output tokens per assistant request, allocated 32,768 context tokens, disabled thinking, deterministic sampling and one request at a time. The project state is carried between stages, including defects. The recorded input/output token totals cover the full trajectories, including failed work; unavailable accounting is retained as null.

## Interpretation and evidence limits

- Historical scores are as recorded, not rescored under the corrected v3 acceptance contract. Loader-only negatives were separately identified by the failure-semantics audit; unknown functional measurements must not be interpreted as zero or demonstrated failures.
- Call reports are cooperative-process observations, not authenticated returns against adversarial JavaScript. Historical per-call cleanup lacks affirmative evidence under the corrected lifecycle contract.
- No engineering qualification is supported. One project domain, correlated stages, no independent project sample. Guidance order and cache reuse confound causal comparisons.
- A partial or unexecuted stage retains null for passed. Unavailable token accounting remains null.

## Authoritative sources

- [Full campaign report](https://github.com/jasonmcalpin/browser-model-lab/blob/6746b41e960aac830d52525034f42a743e282b3f/docs/benchmarks/engineering-lab-mini-2026-12-15.md)
- [Full generated result projection](https://github.com/jasonmcalpin/browser-model-lab/blob/6746b41e960aac830d52525034f42a743e282b3f/docs/benchmarks/engineering-lab-mini-2026-12-15.generated.json)
- [Engineering lab documentation](https://github.com/jasonmcalpin/browser-model-lab/blob/6746b41e960aac830d52525034f42a743e282b3f/docs/ENGINEERING-LAB.md)
- [Failure-semantics audit](https://github.com/jasonmcalpin/browser-model-lab/blob/6746b41e960aac830d52525034f42a743e282b3f/docs/benchmarks/verification/engineering-failure-semantics-2026-12-15/README.md)
- [Result-integrity and cleanup review](https://github.com/jasonmcalpin/browser-model-lab/blob/6746b41e960aac830d52525034f42a743e282b3f/docs/benchmarks/verification/engineering-lab-review-2026-12-15/README.md)

The source repository, not the website, owns the benchmark definitions and evidence. A future campaign requires its own versioned snapshot; this publication is not updated in place to mix scoring contracts.
