# Scope: Death of borrower during mortgage term. Monthly granularity. UI may summarize yearly.

──────────────────────────────────────────────────────────────────────────────
0) Time, Units
──────────────────────────────────────────────────────────────────────────────
- Use monthly index m = 0..N
- N = loanYears * 12
- Year index t = 0..loanYears maps to month m = t*12
- All amounts in TWD (unit: 元). Display formatting handled by UI layer.

──────────────────────────────────────────────────────────────────────────────
1) Mortgage Schedule (Amortization) — ONLY Equal Payment (本息均攤)
──────────────────────────────────────────────────────────────────────────────
Inputs:
- P0: principal (元)
- APR: annual interest rate (decimal, e.g. 0.0225)
- Y: loan term in years (integer)

Derived:
- r = APR / 12
- N = Y * 12

Monthly payment:
- if r > 0:
  PMT = P0 * r * (1+r)^N / ((1+r)^N - 1)
- else (r == 0):
  PMT = P0 / N

Balance recursion:
- Balance_0 = P0
- For m in 1..N:
  Interest_m  = Balance_{m-1} * r
  Principal_m = PMT - Interest_m
  Balance_m   = max(0, Balance_{m-1} - Principal_m)

Output series:
- Balance_m for m = 0..N

──────────────────────────────────────────────────────────────────────────────
2) Base Gap (MRCU before any coverage)
──────────────────────────────────────────────────────────────────────────────
Definition (worst-case cash needed to eliminate mortgage burden at time m):
- BaseGap_m = Balance_m

Yearly view:
- BaseGap_year(t) = BaseGap_{t*12} = Balance_{t*12}

──────────────────────────────────────────────────────────────────────────────
3) Coverage Curves (All coverages are time-series; sum then cap by BaseGap)
──────────────────────────────────────────────────────────────────────────────

3.1) Mortgage Decreasing Life Insurance (遞減型房貸壽險)
Inputs:
- MI.face: max coverage cap (元)
- MI.termYears: coverage years (integer), termMonths = termYears*12
- MI.startMonth: start month (default 0)
- MI.gender: 'M' | 'F'

Coverage:
- For each month m:
  if m in [MI.startMonth, MI.startMonth + termMonths]:
    Coverage_MI_m = min(MI.face, Balance_m)
  else:
    Coverage_MI_m = 0

Notes:
- MI.gender is used by pricing spec (#4), not coverage math.

3.2) Level Term Life Insurance (平準定期壽險) — multiple policies allowed
Each policy i inputs:
- LT_i.face: coverage amount (元)
- LT_i.termYears: coverage years (integer), termMonths = termYears*12
- LT_i.startMonth: start month (integer, default 0)
- LT_i.gender: 'M' | 'F'

Coverage:
- For each policy i and month m:
  if m in [LT_i.startMonth, LT_i.startMonth + termMonths]:
    Coverage_LT_i_m = LT_i.face
  else:
    Coverage_LT_i_m = 0

Aggregate:
- Coverage_LT_m = Σ_i Coverage_LT_i_m

Notes:
- LT_i.gender is used by pricing spec (#4), not coverage math.

3.3) Self-retained Capital (自留資產) with yearly contributions
Inputs:
- A0: initial liquid capital at m=0 (元)
- g: annual growth rate (decimal), selectable {0.04, 0.06, 0.08}
- contribAnnual: fixed annual contribution at each year boundary (元/year)
- liquidityHaircut: constant in (0,1], default 0.8
- startMonth: default 0 (assume contributions start at year 1 boundary)

Growth model (modified formula):
- Use simple monthly compounding derived from annual rate:
  rg = g / 12

Contribution model:
- At each year boundary (m = 12, 24, 36, ...), add contribAnnual
  (i.e., contribMonthlyPulse_m = contribAnnual if m % 12 == 0 and m>0 else 0)

Asset recursion:
- Asset_0 = A0 * liquidityHaircut
- For m in 1..N:
  Asset_m = (Asset_{m-1} * (1 + rg) + contribMonthlyPulse_m) * 1
  (liquidityHaircut already applied to Asset_0; keep Asset series as "liquid-available")

If you prefer haircut applied at use-time instead:
- AssetRaw recursion without haircut, then Asset_m = AssetRaw_m * liquidityHaircut
(choose ONE approach; default = haircut at initialization)

Output:
- Asset_m for m=0..N

──────────────────────────────────────────────────────────────────────────────
4) Combine Coverage and Compute Residual Gap
──────────────────────────────────────────────────────────────────────────────
Total coverage:
- CoverageTotal_m = Coverage_MI_m + Coverage_LT_m + Asset_m

Residual gap:
- ResidualGap_m = max(0, BaseGap_m - CoverageTotal_m)

Yearly view:
- ResidualGap_year(t) = ResidualGap_{t*12}

Standard yearly dataset row at year t:
- year: t
- balance: Balance_{t*12}
- baseGap: BaseGap_{t*12}
- cov_mi: Coverage_MI_{t*12}
- cov_lt: Coverage_LT_{t*12}
- asset: Asset_{t*12}
- cov_total: CoverageTotal_{t*12}
- residual: ResidualGap_{t*12}

──────────────────────────────────────────────────────────────────────────────
5) Risk Boundary (S4 Commitment Line)
──────────────────────────────────────────────────────────────────────────────
Input:
- Boundary: max acceptable residual gap (元)

Consistency:
- consistent = ∀t in [0..Y], ResidualGap_year(t) <= Boundary
- violations = { t | ResidualGap_year(t) > Boundary }

Output fields (yearly row):
- overBoundary = (residual > Boundary) if Boundary is defined

──────────────────────────────────────────────────────────────────────────────
6) Explicit Non-Goals for this spec (do not implement here)
──────────────────────────────────────────────────────────────────────────────
- No disability/unemployment modeling
- No tax, claim delay, underwriting, payout conditions
- No asset liquidation frictions beyond liquidityHaircut
- No insurance pricing in this spec (handled in #4)

