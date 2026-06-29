# Navexis — Technical Approach (For Scientific Evaluators)

## The core problem, stated precisely

Most logP/logS prediction tools are validated on a single, relatively clean dataset, then quietly assumed to generalize. In practice, every lab's data comes from its own assay conditions, quantification method, chemical series, and the chemical space often doesn't overlap at all with the chemistry another lab cares about. A tool that's accurate on its training distribution and silent about everything else isn't actually useful for a real design decision — you need to know when to trust it as much as what it predicts.

## Data stays where it's generated

This is the core constraint the architecture is built around, not an add-on policy. The base prediction model is trained on Navexis's own curated, non-overlapping datasets — never on any partner's proprietary chemistry. When a lab adopts the system, it runs a local correction layer that adapts to that lab's own real structure-property data, in that lab's own environment. That adaptation never has to leave the lab — and just as importantly, it never gets combined with another lab's local adaptation. There's no shared pool of local signal across labs: relying on one partner's local model to answer a different partner's question would reintroduce exactly the problem this approach exists to avoid in the first place — treating different chemistries and different assay conditions as if they were comparable when they aren't.

## How predictions are built

Predictions draw on multiple independent datasets, using both the overall structure-property relationship within each dataset and the relative difference between pairs of known structure/property measurements. In other words, the system learns not only "what value does this kind of structure tend to have" but also "how much does this specific structural change tend to shift the value" — closer to how a medicinal chemist actually reasons through a series.

## How uncertainty is handled

Because different models are built from different data subsets and different representations of the same chemistry, they don't always agree — and that disagreement is itself the signal. When independently-derived models converge on a similar answer, that's treated as higher confidence; when they diverge, that's flagged as genuine uncertainty rather than smoothed over. This is paired with statistically calibrated confidence intervals, so a stated confidence level holds up empirically rather than just sounding reassuring. Confidence also reflects whether a molecule sits inside chemistry any of the underlying models have actually seen, so genuinely novel scaffolds get flagged as less certain rather than predicted with false confidence.

## Interpretability

Predictions can be decomposed to the substructure level — showing which parts of a molecule are driving a given prediction — which matters for a chemist deciding whether a model's reasoning is chemically sensible, not just numerically accurate. This also allows to focus structure-property studies to whether introduction of particular modifications introduces a particular liability without requiring extra predictions.

## Where this is heading: agentic design and synthetic planning

Navexis is extending the prediction engine into a closed-loop design tool. Given a target property objective, the system will propose which compounds are worth making next — not just based on predicted improvement and uncertainty, but accounting for whether a compound is actually synthesizable given a lab's real reagent availability and preferred routes. The goal is for synthetic planning to be a first-class part of compound selection rather than a downstream filter — a compound that looks great on paper but needs a five-step novel route isn't actually a good suggestion. Before this is trusted on real decisions, the selection strategy will be validated against historical data, comparing it against simpler baselines (random selection, always-pick-best-prediction) to confirm any improvement is coming from the strategy itself rather than just data accumulating over time, the way any strategy would benefit from.

## Getting data in: lab ingestion

Bringing a lab's own measurements into its local model isn't meant to require manual re-entry into some external format. Raw lab outputs — HPLC traces, qualitative precipitation observations, and similar everyday lab data — can be uploaded directly and parsed automatically into usable structure-property data points. The aim is for feeding real-world results back into the local model to be as close to "drop in what you already have" as possible, since friction here is the main thing that would stop a lab from actually using this day to day.

## Active learning: scientists stay in the loop

Compound selection in the design loop uses a Bayesian active-learning approach. Rather than optimizing against a single hard-coded objective, the relative weight placed on competing goals — how much to prioritize predicted improvement versus reducing uncertainty versus synthetic feasibility, for instance — is something the scientist sets directly, not something baked in by default. That keeps domain judgment in the loop, rather than asking a chemist to trust an opaque ranking they had no say in shaping.

## What's intentionally not covered here

The specific model architecture, feature engineering choices, and the exact selection criteria used in the design loop are reserved for deeper technical conversations once there's a confidentiality agreement in place. What's above is enough, we think, to evaluate whether the underlying approach is rigorous — without handing over the specifics that make it work.
