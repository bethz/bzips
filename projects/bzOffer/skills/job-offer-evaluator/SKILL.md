---
name: job-offer-evaluator
description: "Use for job offers; compare cash, equity, benefits, risk."
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [career, compensation, finance, equity, job-offers]
    related_skills: [document-to-action-items]
---

# Job Offer Evaluator

## Purpose

Compare a current job with one or more offers on a decision-useful financial basis. Treat grant headlines, target bonuses, private-company equity, and perks as distinct risk classes. Show guaranteed cash, probable compensation, risk-adjusted upside, forfeited compensation, timing, and assumptions.

This is decision support, not tax, legal, investment, or fiduciary advice. Route material ISO, AMT, 83(b), estate, cross-border tax, or securities-law decisions to qualified advisers.

## When to Use

Use for current-role comparisons, competing offers, public or private equity, base/bonus/signing cash, retirement benefits, health costs, leave, insurance, education, relocation, and negotiation targets. Confirm geography and employment type; do not silently apply U.S. assumptions elsewhere.

## Never do this

- Do not call a multi-year grant “annual pay” unless the full amount vests that year and is realizable.
- Do not compare gross pay as if it were after-tax cash or treat target bonus as guaranteed.
- Do not value private shares from a headline 409A or preferred price without class, seniority, liquidity, and dilution analysis.
- Do not treat 409A fair market value as a prediction of exit value.
- Do not ignore strike cost, expiration, taxes, post-termination windows, trading restrictions, or forfeiture.
- Do not apply an 83(b) election to ordinary RSU grants; RSUs generally do not transfer property at grant.
- Do not calculate personal AMT without complete tax inputs.
- Do not manufacture tax rates, plan terms, valuations, bonus history, or funding status.

## 1. Intake

Use `references/intake-and-model.md`. Ask only for fields needed for the next useful analysis. Accept pasted offer letters and plan documents, and mark missing fields unknown rather than estimating silently.

For current role and each offer collect:

- employer/title/level, location/work arrangement, start date, employment type
- base, target bonus, historical payout, commission, signing/retention/relocation cash, payment dates and clawbacks
- RSUs, ISOs, NSOs, restricted stock, performance awards, ESPP, phantom equity or profit interests
- units, grant/strike/409A/FMVs and dates, vesting, expiry, exercise cost, post-termination window, lockup, transfer restrictions and withholding
- public ticker/price or private fully diluted ownership, security class, preferred stack, financings and liquidity path
- current equity/bonus forfeited by leaving
- 401(k) or pension, exact match formula, eligibility and vesting
- medical/dental/vision premiums, deductible, copay, coinsurance, out-of-pocket maximum, HSA/HRA/FSA funding
- leave, disability/life insurance, education, commute, meals, childcare, wellness and other used benefits
- decision horizon, tenure likelihood, risk posture, tax jurisdiction/rates, discount rate, and low/base/high assumptions

## 2. Normalize compensation

Build a month-by-month or year-by-year schedule. Separate:

1. **Guaranteed cash**
2. **Probable cash and vested benefits**
3. **Market-dependent public equity**
4. **Illiquid/private equity upside**
5. **Costs and forfeitures**

For each year calculate:
- start-date-adjusted base and scheduled raises
- low/base/high variable pay from stated payout assumptions
- signing/retention cash and expected clawback exposure
- expected employer retirement dollars, subject to exact eligibility and vesting
- employer-funded benefits and actual expected employee use
- public RSU value: shares vesting × scenario stock price
- option value: exercisable shares × max(share price − strike, 0), less exercise cost, before tax
- private-equity scenarios using ownership, class rights, dilution and liquidity probabilities, including a zero-liquidity case
- health premiums and expected care costs, commute/relocation/job costs, and forfeited current compensation

## 3. Equity methodology

### Public RSUs
Value each vest tranche at the reference or scenario price, not original grant-date face value. Explain share withholding and concentration risk. Do not count refreshers as committed value unless written or supported as a stable historical pattern; otherwise label them uncommitted upside.

### Options
Calculate vested/exercisable count, exercise cost, gross spread, after-tax value if inputs support it, break-even price, expiry, and post-termination exercise window. For ISOs, flag possible AMT and holding-period consequences. For private options, add fully diluted ownership, class/rights, liquidation stack, secondary/IPO/acquisition timing and probability, lockup, dilution, and funding feasibility.

Use at least downside/base/upside and a complete-loss scenario. Do not use grant-date option expense as the employee’s expected cash value. SEC guidance treats that accounting fair value as an estimate dependent on model inputs, not a realized-value forecast.[4]

### 409A and 83(b)
Ask for the current 409A report date, common-share class and valuation method. A 409A value is not an exit forecast, and a discounted strike can create special Section 409A concerns. An 83(b) election generally concerns transferred property, not ordinary RSU grants; if restricted shares or early-exercised options exist, identify the 30-day deadline immediately and recommend qualified tax/legal review.[3][8]

### Taxes
Default to gross comparison when rates are unknown. If rates are known, estimate federal, payroll, state/provincial/local, ordinary income and capital gains separately. ISOs and NSOs have different tax treatment, and ISO exercise may create AMT exposure.[1][2] Never give a personal AMT result without complete tax inputs.

## 4. Benefits valuation

Healthcare is annual employee premium plus expected deductible, copays/coinsurance and prescriptions—not premium alone.[6] Run low/normal/high medical-use scenarios.

For 401(k), use the exact formula, eligible compensation, delay, true-up, contribution limits and vesting. Track employee deferrals separately from employer dollars. Employee contributions vest immediately, while employer matches can vest over time.[5] Re-check current-year limits because they change.[7]

Use material perks at expected replacement value or net avoided cost, not retail sticker price. Set unused perks to zero and explain. Do not convert PTO to cash unless policy or replacement-income evidence supports it.

## 5. Risk and timing scenarios

Use at minimum:
- **Downside:** under-target bonus, flat/down stock, private equity zero/illiquid, shorter tenure
- **Base:** historical payout, neutral stock case, planned tenure
- **Upside:** above-target payout, positive equity, full tenure/liquidity

Report years 1, 3 and 4 where relevant, plus totals and discounted present value. Add an explicit IPO/acquisition/liquidity scenario rather than hiding it in expected value.

Calculate annual/cumulative guaranteed and total compensation gaps, departure forfeitures, offer equity needed to offset current compensation, break-even dates, equity-zero result, expected-value gap, present value, and concentration exposure.

## 6. Transition checks

Include current bonus eligibility/payment, vested and unvested equity, signing clawback, PTO payout, start-date compensation gaps, benefit/retirement waiting periods, relocation/commute/tax changes, immigration impact, blackout windows, lockups, insider restrictions, and expected exercise funding.

## 7. Required output

1. **Recommendation and confidence** — winner under each scenario, confidence, and condition that changes the answer
2. **Year-by-year comparison** — guaranteed, probable, equity, benefits, costs, and net/after-tax if calculable
3. **Equity vesting and waterfall** — tranche, strike, exercise cost, scenario values, liquidity and expiry
4. **Forfeiture/transition table**
5. **Benefits comparison**
6. **Sensitivity table** for bonus, stock, tenure, tax and healthcare use
7. **Negotiation targets** with base floor, signing cash bridge, equity, bonus guarantee, title/level and severance
8. **Unknowns and requested documents**
9. **Assumptions and professional-review flags**

Show inputs. Do not conceal uncertainty inside a single “total comp” figure.

## 8. Negotiation

Convert shortfalls into asks. A $X forfeiture supports a $X signing/guaranteed cash bridge, adjusted for timing and tax. For credible current unvested public equity, ask for matching annual RSUs or a larger first-year grant. For illiquid private equity, prefer more cash unless true ownership risk is wanted. For weak historical bonus payouts, model actual history and request a guaranteed first-year amount. Prioritize base, guaranteed cash and vesting over low-value perks.

## Verification

- Every figure is sourced or marked as an assumption.
- Cash, public equity, private equity and benefits are distinct.
- Face, vested, realizable and after-tax values are distinct.
- Forfeitures and clawbacks are included.
- Option exercise cost, tax type, expiry and post-termination window are shown.
- Healthcare and retirement use exact plan terms.
- A zero-equity scenario exists.
- Annual limits and time-sensitive rules were rechecked.

## References

Load `references/research-basis.md` for official tax, valuation, retirement and healthcare sources used by this methodology.