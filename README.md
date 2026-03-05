# Marketing Budget Allocation

Integer programming model to optimally allocate a $10M marketing budget across 10 advertising platforms with tiered ROI structures. Handles both concave (LP) and non-concave (MIP) ROI profiles, business constraints, and a 12-month dynamic reinvestment model.

## Author
Arturo Juarez Jr.

## Problem Setup
- **Budget:** $10M across 10 platforms (TV, Print, Facebook, Instagram, Email, LinkedIn, AdWords, SEO, etc.)
- **ROI Structure:** Piecewise tiers — each platform has 3–4 spend tiers with different returns
- **Constraints:**
  - Per-platform cap ≤ $3M
  - Print + TV ≤ Facebook + Email (digital-first strategy)
  - Social media ≥ 2× (SEO + AdWords)
  - Minimum spend if a platform is active

## Models Implemented

| Question | Model | Description |
|---|---|---|
| Q1–Q3 | LP | Company 1: concave ROI, piecewise linear |
| Q4–Q6 | MIP | Company 2: non-concave ROI with binary tier activation |
| Q7 | Rolling MIP | 12-month reinvestment (50% profit reinvested monthly) |
| Q8 | Stability | Month-to-month allocation change analysis |

## Key Results
- **Company 1 (LP):** Optimal return $543.6K — allocates to TV, AdWords, Instagram, Email
- **Company 2 (MIP):** Optimal return $452.8K — Print, AdWords, Facebook, LinkedIn
- **Annual reinvestment model:** Total return $7.08M over 12 months (5.12% overall ROI); budget grows from $10M → $13.23M
- **Stability:** Allocations not stable under $1M threshold — joint multi-month optimization recommended

## Repository Structure
```
├── Optimization_Project2_Final.ipynb   # Full implementation (Q1–Q8)
└── project-overview.pdf                # Problem specification and data description
```

> **Note:** ROI data files (`roi_company1.csv`, `roi_company2.csv`, etc.) not included.

## Technologies
- Python, Gurobi (`gurobipy`), pandas, NumPy

## Course
Optimization (OPT) — UT Austin McCombs School of Business, Fall 2025
