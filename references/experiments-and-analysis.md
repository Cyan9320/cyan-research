# Scientific experiments and data analysis

Use for computational experiments, scientific data processing, statistics, model evaluation, replication and evidence-based optimization. Match the methods to the discipline and study design. If a specialized skill is installed, load its relevant package or domain-specific guidance.

## Establish the input and target

Identify the research question, data provenance and schema, experimental units, measurement definitions, the comparison or estimand, the intended metric or evidence, and available compute and toolchain. Inspect data for missingness, duplicates, units, unexpected ranges, inconsistent labels, and potential selection bias or leakage. Preserve originals. Document justified transformations and exclusion decisions; keep raw and processed data distinguishable.

For a planned empirical or computational study, choose controls, comparison baselines, train/validation/test strategy and uncertainty measures that match the design. For observational studies, identify confounding and distinguish association from causal claims. For inferential statistics, check assumptions, sample independence, multiple comparisons and sensitivity where relevant. Avoid arbitrary outlier removal, chasing significance, or changing evaluation after seeing outcomes without recording the exploratory nature of the change.

## Execute and reproduce

Reuse established project code, analysis scripts and scientific libraries. Record runnable commands, inputs, parameters, environment or package versions, seeds when relevant, and output locations. Validate important intermediate calculations using a small known case, reference implementation, or domain sanity check. Where the result depends on an inaccessible instrument, dataset, GPU, licensed software or experiment, document what could be executed, prepare the reproducible procedure if useful, and leave the unobserved result as pending.

Compare the real outputs to the research question. For statistical results, use justified summaries and effect estimates with uncertainty where appropriate, alongside actual sample sizes, missingness, and model checks. For computational models, compare appropriate baselines under comparable conditions, and check generalization and reproducibility. Avoid causal or practical claims that exceed the data.

## Measured iteration (AutoResearch)

Use only when the user requests an experiment loop or measurable optimization. Agree on or infer a bounded objective, fixed evaluation command and data split, allowed edit surface, baseline, independent invariants, compute/time/iteration budget and stopping condition. If scientifically consequential parameters are unclear, resolve them before making changes.

1. Run and preserve the baseline, including metric definitions, noise and reproducibility conditions.
2. Propose a falsifiable hypothesis and change one coherent variable or clearly-defined group. Keep evaluation and holdout boundaries stable.
3. Run the actual measurement and record the configuration, metric, artifact, elapsed time, and whether the checks passed.
4. Keep improvements only when evidence meets the stated criterion and guardrails. Preserve failed and inconclusive attempts in the experiment history. Use isolated versioned work when available and authorized; respect git and mutation permissions.
5. Stop on verified target, budget, a genuine blocker or user request. Report baseline, best observed result, uncertainty and remaining limitations. A repeat-run test or genuinely untouched validation set can be necessary to evaluate apparent improvements.

For sustained work, record each run with an identifier, hypothesis, code/data versions, parameters or seed, execution outcome, measured outputs, artifact path, and decision rationale. Never turn trial results that were never run into evidence. If changing the experimental plan is necessary, document the reason and keep prior results traceable.

Optional upstream resources: [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills), [Codex Autoresearch](https://github.com/leo-lilinxiao/codex-autoresearch), [Codex Claude Academic Skills](https://github.com/zLanqing/codex-claude-academic-skills).
