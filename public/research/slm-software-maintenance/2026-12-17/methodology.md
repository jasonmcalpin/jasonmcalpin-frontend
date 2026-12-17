# Native GGUF software-maintenance study — December 17, 2026

Companion to [Can Small Language Models Actually Maintain Software?](https://jasonmcalpin.com/bytes/can-small-language-models-actually-maintain-software). This is the corrected v3 native comparison, not a revision of the December 15 historical data.

## Scope and reproduction

13 candidates (10 small-model candidates paired with/without guidance, plus 3 reference models), 26 primary trajectories, 234 planned stages, 57 completed (20 pass, 37 measured failures), 17 partial and 160 unexecuted. 20 conditional 4,096-output trajectories were planned; none ran. The BML source retains all 414 slots and 409 native request records. Each primary request reserves 8,192 output tokens within 32,768 context; thinking disabled. Actual token totals are not allocations. Inputs are not truncated.

The BML → ArcanAI OpenAI-compatible → llama.cpp/Vulkan path ran on the Radeon 780M Mini. The model cards and runtime settings are descriptive; configure your own authorized endpoint. The source repository retains artifact hashes, pre-inference freezes, exact plans, operation journals, and per-request/operational measurements. The website copies the primary matrix and totals only, with no rescoring.

- Single fixed-order trial per condition; one correlated project. No population intervals or causal guidance claims.
- Historical December 15 results are not pooled or rescored; corrected v3 acceptance differs.
- Only S1 is a blocking prerequisite; subsequent ordinary stage failures retain flawed state and continue, unless execution cannot safely continue.
- Partial and unexecuted stages are unmeasured; null is not false. Gemma3 and Gemma4 input-count mismatches are adapter limitations, not demonstrated task failures.
- Quantization, template, runtime, cache history and order differ. Gemma4 E2B instruction was added after prior results with its own freeze; not the inaccessible roleplay checkpoint.
- The Qwen3-8B guided reference briefly overlapped a preview compiler; timing confounded. Resource samples are shared/lifetime, not stage-exclusive.
- Node/ONNX GPU queue faults remain unresolved; ONNX results are excluded. No engineering or security qualification.

## Authoritative evidence

- [Complete native report](https://github.com/jasonmcalpin/browser-model-lab/blob/85c5ed795c17f70e83595c85acdde06614cb668d/docs/benchmarks/engineering-supplemental-native-2026-12-17.md)
- [Full machine-readable projection (including per-request timing, usage, resource samples, conditional slots and evidence references)](https://github.com/jasonmcalpin/browser-model-lab/blob/85c5ed795c17f70e83595c85acdde06614cb668d/docs/benchmarks/engineering-supplemental-native-2026-12-17.generated.json)
- [Generated comparison table](https://github.com/jasonmcalpin/browser-model-lab/blob/85c5ed795c17f70e83595c85acdde06614cb668d/docs/benchmarks/engineering-supplemental-native-2026-12-17.generated.md)
- [Generated stage matrix](https://github.com/jasonmcalpin/browser-model-lab/blob/85c5ed795c17f70e83595c85acdde06614cb668d/docs/benchmarks/engineering-supplemental-native-2026-12-17.generated.svg)
- [Small-model freeze](https://github.com/jasonmcalpin/browser-model-lab/blob/59d948543036c9251e0a02abf61c14b442691d00/experiments/engineering-supplemental-gguf/manifest.json)
- [Gemma4 addendum freeze](https://github.com/jasonmcalpin/browser-model-lab/blob/a021e1f8d72ced06973b1b5cac948f03f23ccdd2/experiments/engineering-supplemental-gemma4/manifest.json)
- [Earlier supplemental/reference freeze](https://github.com/jasonmcalpin/browser-model-lab/blob/85c5ed795c17f70e83595c85acdde06614cb668d/experiments/engineering-supplemental/manifest.json)
- [Deferred ONNX evidence](https://github.com/jasonmcalpin/browser-model-lab/blob/85c5ed795c17f70e83595c85acdde06614cb668d/docs/benchmarks/engineering-supplemental-2026-12-16.md)
- [Historical December 15 methodology](/research/slm-software-maintenance/2026-12-15/methodology.md)
