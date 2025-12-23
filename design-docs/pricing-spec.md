# Pricing Spec
# Sources:
# - Level Term Life (LT): Taiwan Life official rate table (provided separately / already accepted)
# - Mortgage-related product (FIL): 台新人壽「家用保障定期保險」費率表 (uploaded PDF)
#   IMPORTANT: FIL benefit is ANNUAL PAYOUT (年給付), NOT lump-sum.
#   Total max benefit after death = annualBenefit * remainingYears (per user rule of thumb).

──────────────────────────────────────────────────────────────────────────────
0) Common Inputs
──────────────────────────────────────────────────────────────────────────────
Global:
- issueAgeYears: integer age at m=0
- loanYears: integer
- N = loanYears * 12

Gender:
- 'M' | 'F'
- For each policy, gender is required and is used for premium rate lookup.

Money units:
- All amounts in TWD (元).

──────────────────────────────────────────────────────────────────────────────
1) Level Term Life (LT) Pricing (台灣人壽定期壽險)
──────────────────────────────────────────────────────────────────────────────
Source file: data/taiwanlife_term_rate_table_2016.json

Per LT policy i inputs:
- LT_i.face: coverage amount (元)  (NOTE: in #3 this was treated as lump-sum coverage cap)
- LT_i.termYears: integer
- LT_i.startMonth: integer (default 0)
- LT_i.gender: 'M'|'F' (required)

Rate table abstraction:
- LT_RATE_TABLE unit: "TWD per 10,000 sum assured per year" (年繳 / 每萬元保額)
- LT_rate(g, ageYears, termYears) -> annualPremiumPer10k

Issue age at policy start:
- age0 = issueAgeYears + floor(LT_i.startMonth / 12)

Annual premium:
- annualPremium = (LT_i.face / 10,000) * LT_rate(LT_i.gender, age0, LT_i.termYears)

Monthly premium series:
- monthlyPremium = annualPremium / 12
- premium_m = monthlyPremium if m in [startMonth, startMonth + termYears*12) else 0

──────────────────────────────────────────────────────────────────────────────
2) FIL Pricing (家用保障定期保險, FIL55A/FIL60A/FIL65A/FIL70A)
──────────────────────────────────────────────────────────────────────────────
Source file: data/fila_rate_table.json

FIL product features (for THIS TOOL):
- Benefit is ANNUAL PAYOUT (年給付), not lump sum.
- For a death occurring at year t (0-based), remaining benefit years:
  remainingYears = max(0, targetAge - (issueAgeAtStart + t))
- Total max benefit after death (rule-of-thumb, ignoring discounting):
  totalBenefitAfterDeath = annualBenefit * remainingYears

Per FIL policy inputs:
- FIL.annualBenefit: annual payout amount per year (元/年)
- FIL.targetAge: one of {55, 60, 65, 70}
- FIL.startMonth: integer (default 0)
- FIL.gender: 'M'|'F' (required)

Policy termYears derived:
- age0 = issueAgeYears + floor(FIL.startMonth / 12)
- FIL.termYears = FIL.targetAge - age0
- Validate: FIL.termYears > 0, else reject (issue age already >= targetAge)

FIL annual premium rate table:
- Unit in PDF: "每十萬元保額之年繳保險費" (TWD per 100,000 annualBenefit per year)
- Columns are by targetAge (保障至55/60/65/70) and by gender.
- Rate is indexed by "投保年齡" (issue age).

Normalize rate unit:
- FIL_rate(g, issueAge, targetAge) -> annualPremiumPer100k

Annual premium:
- annualPremium_FIL =
    (FIL.annualBenefit / 100,000) * FIL_rate(FIL.gender, age0, FIL.targetAge)

Monthly premium series:
- monthlyPremium_FIL = annualPremium_FIL / 12
- premium_FIL_m = monthlyPremium_FIL if m in [startMonth, startMonth + FIL.termYears*12) else 0

──────────────────────────────────────────────────────────────────────────────
3) Mapping FIL (annual payout) into Coverage for #3 (mortgage gap model)
──────────────────────────────────────────────────────────────────────────────
IMPORTANT: #3 currently defines BaseGap_m = remaining mortgage balance at time m (lump-sum cash to eliminate mortgage).
FIL does NOT pay a lump sum. To integrate FIL into the same "gap" space, use an approximation.

POC approximation (must implement exactly; document in UI disclaimer):
- Treat FIL "total benefit after death" as a cash-equivalent pool available to cover the mortgage principal.
- At year t (month m=t*12), cash-equivalent FIL coverage is:
    FIL_cashEq_year(t) = FIL.annualBenefit * remainingYears(t)
  where:
    remainingYears(t) = max(0, FIL.targetAge - (age0 + t))

Convert to monthly coverage series aligned to #3:
- Coverage_FIL_m = FIL_cashEq_year(t) for m in [t*12 .. (t+1)*12-1] (piecewise constant per year)
- Coverage_FIL_m is 0 when remainingYears(t)=0 or before policy start.

Cap behavior (optional but recommended):
- Coverage_FIL_year(t) = min(BaseGap_year(t), FIL_cashEq_year(t))
- If implementing cap at monthly level:
  Coverage_FIL_m = min(Balance_m, FIL_cashEq_year(t))

Note:
- This approximation ignores discounting and payout timing within a year.
- It intentionally matches the user's rule-of-thumb: total benefit ≈ annualBenefit * remainingYears.

──────────────────────────────────────────────────────────────────────────────
4) Total Premium Outputs for S5
──────────────────────────────────────────────────────────────────────────────
Monthly totals:
- premium_lt_m = Σ_i premium_LT_i_m
- premium_fil_m = premium_FIL_m (if FIL is enabled; else 0)
- premium_total_m = premium_lt_m + premium_fil_m

Yearly totals:
- premium_total_year(t) = Σ premium_total_m over months [t*12 .. (t+1)*12-1]
- premium_cum_to_year(t) = Σ premium_total_year(k) for k=0..t

Breakdown outputs (yearly table):
- premium_lt_year
- premium_fil_year
- premium_total_year
- premium_cum_to_year

──────────────────────────────────────────────────────────────────────────────
5) Validation / Constraints
──────────────────────────────────────────────────────────────────────────────
- issueAgeYears must be integer.
- Gender required for all policies.
- FIL.targetAge must be one of {55,60,65,70}.
- FIL.termYears = targetAge - age0 must be > 0.
- annualBenefit / face must be >= 0.
- startMonth must be within [0, N).

──────────────────────────────────────────────────────────────────────────────
6) Rate Table Encoding (FIL)
──────────────────────────────────────────────────────────────────────────────
Embed the PDF table into static JSON:
FIL_RATE_TABLE = {
  unit: "TWD_per_100k_annualBenefit_per_year",
  supportedTargetAges: [55,60,65,70],
  rates: {
    M: { issueAge: { 55:rate, 60:rate, 65:rate, 70:rate }, ... },
    F: { issueAge: { 55:rate, 60:rate, 65:rate, 70:rate }, ... }
  },
  effectiveDateNote: "自111年05月09日起適用"
}

Data comes from data/fila_rate_table.json
