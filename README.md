# bayesian-analysis

> Bayesian probability analysis for evidence evaluation, trust assessment, and decision-making under uncertainty. Built on the odds-form likelihood-ratio method and causal Bayesian networks.

## What this is

An [OpenClaw](https://openclaw.ai) AgentSkill that gives your AI agent a structured framework for reasoning under uncertainty. Instead of gut feelings or binary verdicts, the agent works with explicit probabilities, likelihood ratios, and iteratively updated confidence levels.

Based on Bayesian probability theory, the odds-form likelihood-ratio method, and causal Bayesian networks as used in quantitative risk assessment and decision analysis.

## What it does

- **Hypothesis evaluation:** Define H vs. ¬H, set priors, update with evidence
- **Likelihood-Ratio workflow:** Iterative Bayesian updates using the odds form — simpler and more transparent than full Bayes
- **Sensitivity analysis:** Test how stable your conclusion is across different priors (30% / 50% / 70%)
- **Causal Bayesian Networks:** Multi-state nodes, directed graphs, cause→effect chains — not just flat evidence lists
- **Evidence logging:** Sequential, append-only evidence log for full auditability
- **Worked examples:** Full calculations included showing how evidence moves confidence step by step

## Use cases

| Scenario | How it helps |
|----------|-------------|
| Source / person trust evaluation | Weigh qualification, independence, censorship, criticism as evidence |
| Investment timing | Model spot price, seasonality, FX, interest rates as causal factors |
| Job or vendor evaluation | Multi-criteria decision with explicit trade-offs |
| Any "how sure are we?" question | Replace intuition with quantified, auditable confidence |

## Installation

```bash
openclaw skills install bayesian-analysis
```

Or manually: place `SKILL.md` in your agent's skill directory.

## Requirements

- An OpenClaw agent (any model that can follow structured instructions)
- No external dependencies — the math runs in the agent's reasoning

## What's included

- `SKILL.md` — the full skill instructions loaded by the agent
  - Core Bayes theorem + odds-form LR extensions
  - Odds-form workflow (LR-based updates)
  - Causal BN structure with multi-state nodes
  - Worked examples with full calculations
  - Python and Node.js code snippets
  - Application models: source evaluation, care home selection, job assessment, investment timing
  - Evidence log format
  - LR interpretation table and sensitivity analysis method

## License

MIT — provided as-is, without warranty. I use this skill myself. Issues may or may not be addressed.

## Why I built this

Most AI agent decisions are presented as confident assertions. This skill makes the agent show its work: what prior it assumed, what evidence it considered, how much each piece moved the needle, and how robust the conclusion is. That transparency matters when decisions affect real people or real money.

This approach was chosen because:
1. It's grounded in established probability theory, not intuition
2. The odds form is simple enough for an agent to apply consistently
3. Likelihood ratios make evidence weighting explicit and debatable
4. Sensitivity analysis prevents false confidence in fragile conclusions
