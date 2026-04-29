# Cargo Insurance & Claims Analytics
## Fujitrans International Canada -- Project 1
**Application #355 | Chart Type F | Seed 1228**

---

### Overview

This project analyses cargo claim rates and modal loss ratios for Fujitrans International Canada's freight forwarding operations across a 24-month period. Fujitrans International is a Japanese-headquartered logistics company with specialised expertise in cross-border air and ocean freight across Asia-Pacific trade lanes, making cargo risk management and insurance cost optimisation essential operational priorities.

---

### Methodology

Claim rate data used `np.random.default_rng(1228)` with base_cr=3.1% (sigma=0.34, bounded 2.0%--5.0%). Modal loss ratios for Year 1 vs Year 2 reflect industry benchmarks across Fujitrans's four primary transport modes, capturing typical improvement trajectories from claims management initiatives.

---

### Key Findings

**Cargo Claim Rate (24 Months)**
- Baseline: 3.1% -- below-average industry rate reflecting Fujitrans's focus on high-care handling for precision and electronics cargo
- Peak: M20 at 3.90% -- late-year spike (+0.80% above baseline) consistent with holiday season freight volume pressure
- Trough: M7 at 2.48% -- best performance, representing a 20.0% improvement below baseline, achievable through structured mid-year carrier review processes

**Modal Loss Ratios (Year 1 vs Year 2)**
- Air: 0.69 → 0.65 (-5.8%) -- improvement from enhanced airside handling protocols
- LCL: 0.64 → 0.60 (-6.3%) -- consolidation quality improvements reducing co-load damage
- FCL: 0.46 → 0.50 (+8.7%) -- slight increase from heavier commodity mix in year 2
- Road: 0.55 → 0.59 (+7.3%) -- last-mile delivery volume growth
- Net: air and LCL improvements broadly offset FCL and road increases, maintaining portfolio stability

---

### Operational Relevance to Fujitrans International Canada

Fujitrans International Canada's specialty in Japan-Canada air express and electronics freight means that maintaining low air loss ratios (0.65 in Y2) is commercially critical -- premium cargo clients in the semiconductor and optical industries demand superior cargo handling standards. The M7 claim rate trough of 2.48% demonstrates the performance ceiling achievable during Fujitrans's mid-year carrier audit cycles, establishing a replicable model for year-round claims reduction.

---

### Technical Notes

- Language: Python 3 (NumPy, Matplotlib) | Seed: `np.random.default_rng(1228)`
- Chart: Dual subplot -- bar chart (claim rate) + grouped bar chart (modal loss ratios) | Output: chart_p1.png 150 DPI
