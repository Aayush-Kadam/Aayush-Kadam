<picture>
  <source media="(max-width: 600px)" srcset="assets/hero/observatory-mobile.svg">
  <img src="assets/hero/observatory.svg" width="1200" alt="Aayush Kadam: Ideas meet evidence. An original luminous faceted instrument sits within fine orbital rings against a dark field.">
</picture>

# Aayush Kadam

I build software and computational research that makes difficult claims **inspectable**. My work sits between developer tools and economics: record what happened, make an assumption explicit, and look for the smallest result that could prove it wrong. I'm a Computer Science undergraduate at MIT ADT University, Pune.

## Selected engineering

<a href="https://github.com/Aayush-Kadam/ghostframe"><img src="assets/projects/ghostframe.svg" width="1200" alt="GhostFrame: a branching execution diagram with original and changed continuations."></a>

**[GhostFrame ↗](https://github.com/Aayush-Kadam/ghostframe)** — Record supported deterministic AI-agent executions, replace one observation, and inspect the resulting continuation against the preserved original. **Pre-release:** arbitrary SDK functions support playback only; general agent resumption and live-model replay are not implemented.

<a href="https://github.com/Aayush-Kadam/economic-protocol-verifier"><img src="assets/projects/epv.svg" width="1200" alt="Economic Protocol Verifier: finite states and a checked path through the model."></a>

**[Economic Protocol Verifier ↗](https://github.com/Aayush-Kadam/economic-protocol-verifier)** — Check selected economic protocols in finite domains with explicit semantics, replayable counterexamples, and scoped certificate checks. **Research preview:** translation from economics to logic remains trusted; the external checker is required for the strongest assurance level.

<a href="https://github.com/Aayush-Kadam/incentive-fuzzer"><img src="assets/projects/incentive-fuzzer.svg" width="1200" alt="Incentive Fuzzer: a bounded search field highlighting a possible counterexample."></a>

**[Incentive Fuzzer ↗](https://github.com/Aayush-Kadam/incentive-fuzzer)** — Search feasible behavior for a counterexample, replay its witness exactly, and regression-test a proposed repair. **Research preview:** bounded component tests are not forecasts or real-world audit accuracy.

## Project index

### AI and software engineering

- **[GhostFrame](https://github.com/Aayush-Kadam/ghostframe)** — Replay a deterministic agent run and change one observation to trace its effects. Release candidate. [Evidence](https://github.com/Aayush-Kadam/ghostframe/releases/tag/v0.1.0-rc.1)
- **[BlackBox Twin](https://github.com/Aayush-Kadam/blackbox-twin)** — Infer a state machine from experiments and shrink disagreements into replayable examples. Development build. [Evidence](https://github.com/Aayush-Kadam/blackbox-twin/tree/main/tests)
- **[Mandate OS](https://github.com/Aayush-Kadam/mandate-os)** — Check a proposed trade against spending and concentration limits, then verify the execution record. Local simulator. [Evidence](https://github.com/Aayush-Kadam/mandate-os/releases/tag/v0.1.0)
- **[RailStorm](https://github.com/Aayush-Kadam/railstorm)** — Inject payment outages and reconcile pending obligations after recovery. Synthetic research preview. [Evidence](https://github.com/Aayush-Kadam/railstorm/releases/tag/v0.9.0)

### Finance, economics and mechanism design

<img src="assets/graphics/research-atlas.svg" width="1200" alt="Matching, memory, information and mechanisms">

- **[Economic Protocol Verifier](https://github.com/Aayush-Kadam/economic-protocol-verifier)** — Test finite mechanisms with solver witnesses and scoped proof certificates. Research preview. [Evidence](https://github.com/Aayush-Kadam/economic-protocol-verifier/tree/main/tests)
- **[Incentive Fuzzer](https://github.com/Aayush-Kadam/incentive-fuzzer)** — Search bounded rules for profitable deviations and replay each witness. Research preview. [Evidence](https://github.com/Aayush-Kadam/incentive-fuzzer/releases/tag/v0.1.0-research-preview)
- **[Delegation-Proof Market Design](https://github.com/Aayush-Kadam/delegation-proof-market-design)** — Compare auction revenue and allocation under adaptive bidding. Finite-horizon research package. [Evidence](https://github.com/Aayush-Kadam/delegation-proof-market-design/releases/tag/v1.1.2)
- **[Economic War Room](https://github.com/Aayush-Kadam/economic-war-room)** — Explore monetary policy through historical scenarios and explicit model assumptions. Simulator preview. [Evidence](https://github.com/Aayush-Kadam/economic-war-room/releases/tag/v0.9.0-research-preview)
- **[WaitLab](https://github.com/Aayush-Kadam/WaitLab)** — Model how strategic delays change a matching pool and test recovery on synthetic responses. Research lab. [Evidence](https://github.com/Aayush-Kadam/WaitLab/releases/tag/v1.0.0)
- **[The Economics of Forgetting](https://github.com/Aayush-Kadam/economics-of-forgetting)** — Study when reputation records discourage rehabilitation in finite-horizon models. Working paper. [Evidence](https://github.com/Aayush-Kadam/economics-of-forgetting/releases/tag/v0.1.0)
- **[VERITAS](https://github.com/Aayush-Kadam/veritas-computational-lab)** — Simulate trade when evidence is cheap and test which model parameters can be recovered. Experimental lab. [Evidence](https://github.com/Aayush-Kadam/veritas-computational-lab/releases/tag/v0.1-computational-lab)

### Astrophysics and computational science

- **[ExoValidate RV](https://github.com/Aayush-Kadam/exovalidate-rv)** — Measure how removing an observing day changes radial-velocity rankings. Exploratory analysis. [Evidence](https://github.com/Aayush-Kadam/exovalidate-rv/releases/tag/v2.1.0)
- **[Gravity on Trial](https://github.com/Aayush-Kadam/gravity-on-trial)** — Compare galaxy rotation-curve fits and inspect residuals after a local data bootstrap. Source release. [Evidence](https://github.com/Aayush-Kadam/gravity-on-trial/releases/tag/v1.0.1)
- **[Apophis 2029](https://github.com/Aayush-Kadam/apophis-2029)** — Explore an analytic flyby and separately reconstruct an encounter from local JPL inputs. Educational release. [Evidence](https://github.com/Aayush-Kadam/apophis-2029/releases/tag/v0.2.0)

[ORCID](https://orcid.org/0009-0004-8771-1864) · [Incentive Fuzzer archive](https://doi.org/10.5281/zenodo.22982554)

Public software releases and archive records do not establish peer review or independent replication.

## Technical practice

**Build:** Python, TypeScript, React, SQLite, CLI and API design.<br>
**Check:** Pytest, Hypothesis, exact arithmetic, finite models, Z3/cvc5, counterexample replay.<br>
**Explain:** explicit assumptions, reproducible artifacts, evidence boundaries, and preserved negative results.

## Connect

For thoughtful discussion about agent infrastructure, software evidence, or computational economics, [connect with me on LinkedIn ↗](https://www.linkedin.com/in/aayush-kadam-18545a217).

<sub>[Public-source claim ledger](docs/SOURCES.md) · [Counter and artwork notes](docs/MAINTENANCE.md)</sub>
