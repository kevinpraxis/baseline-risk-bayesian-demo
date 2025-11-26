# **Baseline Risk & Measurement Reliability Framework**

## Intuition

In a previous project, I encountered heavy structural missingness and inconsistent data quality across regions. That experience made it clear that for an alert or monitoring system, **a stable and interpretable baseline is often more valuable than a high-accuracy predictor**—especially when observations are noisy, unevenly distributed, or partially observed.
This project builds such a baseline: instead of predicting individual outcomes, it aims to **separate structural signal from sampling noise** and identify which cohorts merit attention despite imperfect measurement.

A hierarchical Bayesian model is a natural fit for this pattern. Partial pooling stabilizes estimates for low-coverage cohorts, while posterior uncertainty quantifies measurement reliability—an element classical ML does not provide. With this structure, the analysis focuses on **decision-oriented questions**: which cohorts have credible high risk, which appear high-risk only because of weak coverage, and how stable these conclusions remain under jitter, threshold changes, or shifts in observability.

---

# **What the project does**

### 1. **Simulates a partially-observed panel (ZIP × year)**

The simulation introduces realistic structural variation:

* latent ZIP-level risk (α_zip)
* year-level shifts (μ_year)
* heterogeneous exposure and missingness

---

### 2. **Fits a hierarchical Bayesian model (PyMC)**

The model estimates:

* per-ZIP risk trajectories: **θ_zip_year = logistic(α_zip + μ_year)**
* posterior uncertainty
* full posterior draws for stress testing and ranking

Partial pooling provides stability even when coverage varies strongly across cohorts.

---

### 3. **Constructs a cohort-level baseline**

For each ZIP:

* **mean posterior θ** → structural baseline risk
* **posterior CI width** → measurement reliability

These two metrics form a **decision surface** that separates actionable signals from unreliable ones.

---

### 4. **Defines four decision-oriented cohort groups**

Using 80th-percentile cutoffs:

| Quadrant                         | Meaning                                                             |
| -------------------------------- | ------------------------------------------------------------------- |
| **High-risk & High-reliability** | Credible hotspots; candidates for early mitigation.                 |
| **High-risk & Low-reliability**  | Suspected risk; require measurement strengthening before action.    |
| **Low-risk & High-reliability**  | Stable baseline population for long-term monitoring and guardrails. |
| **Low-risk & Low-reliability**   | Measurement blind spots; target for coverage improvement.           |

---

# **Stress Tests**

The baseline is evaluated under realistic operational perturbations:

### **(1) Posterior jitter robustness**

Small perturbations within each cohort’s posterior uncertainty almost never change high-risk identification.
→ distinguishes structural hotspots from noise-driven ones.

### **(2) Threshold sensitivity**

High-risk cohorts remain stable across reasonable quantile / top-K choices.
→ ensures prioritization is not an artifact of cutoffs.

### **(3) Missing-20% observability stress test**

Randomly removing 20% of data leaves rankings essentially unchanged.
→ verifies resilience under partial observability.

### **(4) Equal-coverage stress test**

Downsampling high-coverage ZIPs to match the lowest-coverage cohort yields identical ranking.
→ confirms coverage heterogeneity is not driving the baseline.

---

# **Key Insight**

Across all stress tests, the same ZIPs consistently emerge as credible high-risk cohorts.
Wide posterior intervals in other ZIPs arise from scarce or uneven measurement—not necessarily low risk.

This clear separation between **risk** and **measurability** is the core value of the framework and forms a reliable foundation for downstream alerting, monitoring, and policy-aligned escalation.
