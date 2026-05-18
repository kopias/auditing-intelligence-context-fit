# Auditing Intelligence-Context Fit

**A Claude Code skill — audit whether a model's reasoning tier matches the complexity of the context it's being fed.**

> Good retrieval, bad answers? The bug may be a mismatch between reasoning
> capability and context complexity. This skill audits that fit and prescribes
> whether to upgrade the model or fix the context pipeline.

---

## What it does

Applies the multiplicative model (output = reasoning tier × context quality),
the degradation curve, and a fit matrix; runs a four-step audit (classify
context complexity → assess model tier → identify mismatch → prescribe fix)
and emits a Fit-Audit Report.

## When to use it

When an AI system underperforms despite good retrieval, when a team is unsure
whether to upgrade the model or improve context, or when diagnosing the
"long context + weak reasoning = harmful output" pattern.

## When NOT to use

- To diagnose a **retrieval-architecture** mismatch instead → use [`diagnosing-rag-failure-modes`](https://github.com/kopias/diagnosing-rag-failure-modes).
- To design the context architecture itself → use [`designing-hybrid-context-layers`](https://github.com/kopias/designing-hybrid-context-layers).

## Related skills

- [`diagnosing-rag-failure-modes`](https://github.com/kopias/diagnosing-rag-failure-modes) — the retrieval-axis diagnostic counterpart
- [`designing-hybrid-context-layers`](https://github.com/kopias/designing-hybrid-context-layers) — fix context complexity at the architecture level
- [`benchmarking-ai-agents-beyond-models`](https://github.com/kopias/benchmarking-ai-agents-beyond-models) — separate model vs harness when results look off

## Install

The skill lives in the [`auditing-intelligence-context-fit/`](auditing-intelligence-context-fit)
folder (this README is for humans and is **not** part of the skill).

```bash
git clone https://github.com/kopias/auditing-intelligence-context-fit.git
cp -r auditing-intelligence-context-fit/auditing-intelligence-context-fit ~/.claude/skills/
```

Claude Code picks the skill up automatically on relevant tasks.
