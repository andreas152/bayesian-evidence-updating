---
name: bayesian-analysis
description: "Bayesian probability analysis for evidence evaluation, trust assessment, and decision-making under uncertainty. Integrates odds-form LR updates with causal Bayesian networks."
---

# Bayesian Analysis

**Based on:** Bayes' theorem and the odds-form likelihood-ratio method used in quantitative risk assessment and decision analysis.

## When to use

- Evidence evaluation with incomplete information
- Trust assessment of sources or persons
- Comparing hypotheses (A vs. B)
- "How confident are we?" questions
- Risk assessment and decision support

## Core principles

### Bayes' theorem
```
P(H|E) = P(E|H) × P(H) / P(E)

H = Hypothesis
E = Evidence
P(H|E) = Posterior (probability after evidence)
P(H) = Prior (probability before evidence)
P(E|H) = Likelihood (how probable is evidence if H is true)
```

### Extensions for practical use

1. **Conditional independence:** If evidence A and B are independent given H, they can be combined multiplicatively
2. **Odds form:** `O(H|E) = O(H) × LR(E)` — Likelihood-Ratio makes updates simpler
3. **Prior elicitation:** Document explicit prior probabilities with justification

## Workflow

### 1. Formulate the question
- What is the hypothesis H?
- What evidence E is available?
- What is the counter-hypothesis ¬H?

### 2. Set the prior
- Document prior knowledge
- Conservative estimate (when uncertain: 50%)
- Justify why this prior

### 3. Estimate likelihoods
- P(E|H) = How probable is this evidence if H is true?
- P(E|¬H) = How probable is this evidence if H is false?
- Likelihood-Ratio: LR = P(E|H) / P(E|¬H)

### 4. Compute posterior
- Odds form: `Posterior-Odds = Prior-Odds × LR`
- Or: `P(H|E) = LR × P(H) / (LR × P(H) + (1-P(H)))`

### 5. Integrate new evidence
- Posterior becomes the new prior
- Iterate until convergence or decision

## Worked example: Source trust evaluation

```
H = "Source is trustworthy"
¬H = "Source is compromised or unreliable"

E1 = Academic qualification present
E2 = No corporate/institutional funding
E3 = Has experienced platform restrictions or deplatforming
E4 = Absence from mainstream reference platforms

Prior: P(H) = 0.5 (neutral)

E1: P(E1|H) = 0.8, P(E1|¬H) = 0.3 → LR = 2.67
Posterior after E1: 0.73

E2: P(E2|H) = 0.7, P(E2|¬H) = 0.4 → LR = 1.75
Posterior after E2: 0.82

E3: P(E3|H) = 0.6, P(E3|¬H) = 0.2 → LR = 3.0
Posterior after E3: 0.93

E4: P(E4|H) = 0.5, P(E4|¬H) = 0.3 → LR = 1.67
Posterior after E4: 0.96

Result: 96% confidence that source is trustworthy
```

## Application areas

### Source / person trust evaluation
- Qualification → Prior
- Independence → Evidence
- Platform restrictions → Evidence (increases trust)
- Professional criticism → Counter-evidence

### Scoring
- Instead of binary (recommended/reserved) → probabilistic
- Confidence interval instead of fixed value
- Sensitivity analysis: what if the prior is wrong?

### General decision-making
- Job application: Fit vs. not-fit
- Vendor selection: Suitable vs. not-suitable
- Investment: Risk vs. opportunity

## Code snippets

### Node.js
```javascript
function bayesUpdate(prior, likelihood, negLikelihood) {
  const lr = likelihood / negLikelihood;
  const priorOdds = prior / (1 - prior);
  const posteriorOdds = priorOdds * lr;
  return posteriorOdds / (1 + posteriorOdds);
}
```

### Python
```python
def bayes_update(prior, p_e_h, p_e_not_h):
    lr = p_e_h / p_e_not_h
    prior_odds = prior / (1 - prior)
    posterior_odds = prior_odds * lr
    return posterior_odds / (1 + posterior_odds)
```

## Limitations

- **GIGO:** Wrong prior → wrong posterior
- **Subjectivity:** Likelihood estimates are judgments
- **Independence:** Evidence must be conditionally independent (or use causal BNs)
- **Overconfidence:** Convergence ≠ truth

## Sources

- Standard Bayesian probability theory (Bayes' theorem, odds form, likelihood ratios)
- Pearl, J. "Causality: Models, Reasoning and Inference" — for causal network structure
- General risk assessment literature on likelihood-ratio based evidence updating

---

## Likelihood-Ratio (LR) interpretation

| LR value | Meaning |
|---------|----------|
| LR > 3.0 | Strong positive evidence |
| LR 1.5-3.0 | Moderate positive evidence |
| LR 1.0-1.5 | Weak positive evidence |
| LR = 1.0 | Neutral (no update) |
| LR 0.67-1.0 | Weak negative evidence |
| LR 0.33-0.67 | Moderate negative evidence |
| LR < 0.33 | Strong negative evidence |

---

## Sensitivity analysis

### Why it matters

The prior is subjective. Sensitivity analysis shows how stable the conclusion is across different priors.

### Example: High-confidence source

| Prior | Posterior |
|-------|-----------|
| 30% | 95.3% |
| 50% | 98.2% |
| 70% | 99.2% |

**Result:** Robust. Confidence >95% across all realistic priors.

### Example: Low-confidence source

| Prior | Posterior |
|-------|-----------|
| 30% | 7.0% |
| 50% | 14.8% |
| 70% | 30.7% |

**Result:** Not robust. Strong prior dependency, but even at 70% prior only 31% confidence.

---

## Workflow: Evaluate a new source

### Step 1: Set prior
- Neutral: 50%
- Positive prior knowledge: 60-70%
- Negative prior knowledge: 30-40%
- **Document why!**

### Step 2: Collect evidence
For each piece of evidence:
1. Estimate P(E|H): How probable is this evidence if the source is trustworthy?
2. Estimate P(E|¬H): How probable is this evidence if the source is not trustworthy?
3. Calculate LR: LR = P(E|H) / P(E|¬H)

### Step 3: Compute posterior
- Iterative update: posterior becomes the new prior
- Maintain a table for transparency

### Step 4: Sensitivity analysis
- Test with priors 30%, 50%, 70%
- Assess robustness

### Step 5: Verdict
- **>90%:** ⭐ RECOMMENDED
- **70-90%:** ⭐ RECOMMENDED (with documentation)
- **50-70%:** ⚠️ WITH RESERVATIONS
- **<50%:** ⚠️ MIXED EVIDENCE or NOT RECOMMENDED

---

## Causal Bayesian Networks (BNs)

**Based on:** Pearl, J. and general Bayesian network literature for causal structure and multi-state reasoning.

### Difference: Simple Bayes updates vs. causal BNs

| Aspect | Simple Bayes update | Causal BN |
|--------|----------------------|------------|
| Structure | Flat evidence list | Directed graph (node → node) |
| Dependencies | Conditionally independent (assumption) | Explicitly modeled |
| Node type | Binary (H / ¬H) | Multi-state possible |
| Causal direction | Evidence → hypothesis | Cause → effect |
| Process factors | Not captured | Integrated as causal nodes |

### When to use causal BNs

- When evidence is **not independent** (e.g. company size affects both salary and job security)
- When **process factors** influence the assessment (e.g. team experience → code quality → defect rate)
- When **multi-state decisions** are needed (not just yes/no)
- When **cause-effect chains** should be modeled

---

## Multi-state nodes

### Concept

Instead of binary nodes (H / ¬H), nodes can have multiple states:

| Node | States |
|------|--------|
| Care home quality | good / acceptable / critical |
| Job security | high / medium / low |
| Buy signal | buy / wait / sell |
| Staffing ratio | 1:4 / 1:6 / 1:8+ |

### Calculation with multi-state

For 3 states (A, B, C), probabilities sum across all states:
```
P(State=A|E) = P(E|A) × P(A) / [P(E|A)×P(A) + P(E|B)×P(B) + P(E|C)×P(C)]
```

Each state has its own LR:
```
LR_A = P(E|A) / P(E|B or C)
```

---

## Application model: Care home selection

### Causal structure

```
Staffing ratio ──┐
                  ├──→ Care quality ──┐
Staff stability ──┘                     ├──→ RECOMMENDATION
                                         │
Cost/own contribution ──→ Affordability ─┤
                                         │
Distance ──→ Visit frequency ────────────┤
                                         │
Facilities ──→ Quality of life ──────────┘
```

### Nodes and states

| Node | Type | States | Data source |
|------|------|--------|-------------|
| Staffing ratio | Causal | good (≤1:5) / medium (1:6-1:8) / poor (>1:8) | Care finder / inquiry |
| Staff stability | Causal | high / medium / low | Turnover, reviews |
| Care quality | Mediator | good / acceptable / critical | Derived from staffing + stability |
| Cost/own contribution | Causal | affordable (<700€) / borderline (700-1000€) / unaffordable (>1000€) | Calculation |
| Affordability | Mediator | given / tight / not given | Derived from cost + income |
| Distance | Causal | near (<15min) / medium (15-30min) / far (>30min) | Maps |
| Visit frequency | Mediator | often / occasional / rare | Derived from distance |
| Facilities | Causal | good / basic / poor | Visit / prospectus |
| Quality of life | Mediator | high / medium / low | Derived |
| **RECOMMENDATION** | **Target** | **⭐ Recommended / ⚠️ With reservations / ❌ Not recommended** | **BN result** |

---

## Application model: Job evaluation

### Causal structure

```
Company size ──┐
                ├──→ Team stability ──┐
Industry ──────┘                      ├──→ Job security ──┐
                                      │                    │
Tech stack ──→ Learning potential ────┤                    ├──→ RECOMMENDATION
                                      │                    │
Salary ──────→ Satisfaction ──────────┘                    │
                                                           │
Commute time ──→ Work-life balance ────────────────────────┘
```

---

## Application model: Investment timing

### Causal structure

```
Spot price ──────────────────────────────┐
                                         ├──→ BUY SIGNAL
Season (wedding season) ──→ Demand ──────┤
                                         │
FX rate ──→ Price trend ─────────────────┤
                                         │
Interest rate environment ──→ Opportunity cost ──┘
```

### Buy signal thresholds

| Signal | Condition |
|--------|----------|
| 🚀 Buy | Spot falling + off-season + downward trend |
| ⏳ Wait | Spot sideways OR season neutral |
| 📉 Hold | Spot rising OR peak season (Q4) |

---

## Causal BN calculation (Python)

```python
class CausalBN:
    """Simple causal Bayesian Network with multi-state nodes"""
    
    def __init__(self, nodes, states, cpt):
        self.nodes = nodes        # List of nodes
        self.states = states     # {node: [state1, state2, ...]}
        self.cpt = cpt           # Conditional Probability Tables
    
    def predict(self, evidence):
        """Compute posterior for target node given evidence"""
        target = self.nodes[-1]  # Last node = target
        results = {}
        for s in self.states[target]:
            prob = self.cpt[target].get(s, 1.0 / len(self.states[target]))
            for node, obs in evidence.items():
                if node == target:
                    continue
                lr = self.cpt[node].get((s, obs), 1.0)
                prob *= lr
            results[s] = prob
        total = sum(results.values())
        return {s: p/total for s, p in results.items()}
```

---

## Sequential evidence logging

### Format: `evidence-log/[decision].md`

```markdown
# Evidence Log: [Decision]

## Initial
- Prior: 50% (neutral)
- Justification: No prior knowledge

## E1: [Evidence 1]
- Date: 2026-06-19
- Source: [source]
- P(E|H): 0.80
- P(E|¬H): 0.30
- LR: 2.67
- Posterior: 73%
- Note: [optional]

## E2: [Evidence 2]
- Prior: 73% (posterior from E1)
- ...
- Posterior: 88%

## Result
- Confidence: 88%
- Verdict: ⭐ Recommended
- Robustness: [sensitivity analysis]
```

### Benefits

- Full auditability
- New evidence can be added at any time
- Sensitivity analysis possible automatically
- On new information: continue the log, update posterior

---

## Sources (extended)

- Standard Bayesian probability theory (Bayes' theorem, odds form, likelihood ratios)
- Pearl, J. "Causality: Models, Reasoning and Inference" — for causal network structure
- General risk assessment literature on likelihood-ratio based evidence updating
