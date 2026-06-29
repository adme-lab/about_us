# Navexis — Investor & Partner Materials Pack

## Product Overview

**The problem.** Predicting how a drug-like molecule will behave — specifically its lipophilicity (logP) and aqueous solubility (logS) — is foundational to early drug design, but existing tools struggle when the chemistry in question doesn't closely resemble their training data, and most don't tell you how much to trust a given prediction.

**What Navexis does.** Navexis combines several modeling approaches into a layered prediction system that produces a logP/logS estimate alongside a calibrated confidence interval for every molecule — so a chemist knows not just the predicted value, but how much to trust it for their specific compound. The system is explicitly designed to handle multiple, non-overlapping data sources at once, which is the normal real-world situation (different labs, different assay conditions, different chemical series) rather than the clean single-source benchmark most published tools are validated on.

**Beyond prediction — agentic design mode.** Built on top of the prediction engine, Navexis's agentic design mode closes the loop between prediction and synthesis: given a target property objective, it proposes the next compounds worth making, prioritized by predicted improvement and uncertainty, and accounts for what's actually feasible to synthesize from available reagents. Each round of real synthesis-and-test data sharpens that lab's own local model in place — reducing the number of compounds a team needs to make to hit a target property, without that data ever needing to leave the lab.

**Why this is hard** The core technical challenge isn't fitting a model to known chemistry — it's knowing when a prediction is *outside* known chemistry and degrading gracefully, with honest uncertainty, rather than confidently wrong. That, combined with a closed feedback loop tied to real synthesis, is what differentiates this from a static prediction tool. This combination is not available on the market, and requires chemists to manually run different tools together, each with an individual subscription.

## Where things stand

- Core prediction engine: built and validated across multiple independent logP/logS data sources
- Agentic design mode: retrospective validation methodology in place; live build underway
- Actively engaging design partner labs and CRO/industry contacts for the first real closed-loop deployment

## Where We're Heading

**Near-term:** proving the design loop fully on historical data Navexis already owns — before any partner's real chemistry is involved — so the mechanics are derisked independent of partner timing.

**Mid-term:** standing up the first real local deployment, where a partner's own data trains their own model in their own environment, and tracking convergence — fewer compounds needed per design cycle over repeated rounds — as the core, quantifiable proof of value.

**Long-term:** Demonstrating the differentiation and value inherent in creating a secure-product model where data never has to leave the team that made it. The goal is to have Navexis create a widely available triage-to-leaddev tool, that can surpass accuracy of huge industrial tools in niche chemical spaces, and that benefits from already-available internal lab data. 
