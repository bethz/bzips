# bzOffer

<sub>**bz** · part of [BZiPS](https://github.com/bethz/bzips)</sub>

A friend was evaluating a new role and asked me to help them understand if it was a good offer. That question became **bzOffer**: a practical skill and model for comparing a current job with a new offer without letting the biggest headline number decide the answer.

It is one of several projects in [BZiPS home](https://github.com/bethz/bzips).

**Status: Draft skill available.** One skill, an intake template, and a financial comparison method are included. The skill has not been tested across every agent or country-specific tax and employment system.

## More than total compensation

1. **Separate certainty from possibility.** Guaranteed cash, likely cash, public equity, illiquid equity, and employer benefits are different risk classes.
2. **Value what is actually vesting.** Build a year-by-year schedule instead of dividing a multi-year equity grant by four and calling it annual pay.
3. **Show what leaving costs.** Include unvested equity, unpaid bonus eligibility, signing-bonus clawbacks, retirement vesting, and benefit waiting periods.
4. **Model downside and upside.** Compare at least equity-down, base, and equity-up scenarios, with a zero-value case for private equity.
5. **Make negotiation concrete.** Turn a compensation gap into a cash bridge, base increase, larger year-one grant, bonus guarantee, vesting improvement, or severance ask.
6. **Keep limits visible.** Missing plan terms, tax inputs, valuation rights, and liquidity assumptions stay unknown rather than becoming guesses.

## What does it compare?

| Area | Examples |
|---|---|
| Cash | Base salary, annual or quarterly bonus, commission, signing and retention cash, relocation |
| Equity | RSUs, ISOs, NSOs, restricted stock, performance awards, ESPP, private options, profit interests |
| Equity terms | Vesting, strike, 409A, exercise cost, expiration, post-termination window, withholding, lockups, liquidity |
| Retirement | 401(k) or pension formula, match, eligibility, true-up, vesting, contribution limits |
| Health and insurance | Employee premium, deductible, copays, coinsurance, out-of-pocket maximum, HSA/HRA, disability and life |
| Other benefits | PTO, parental/caregiver leave, education, childcare, wellness, commute, meals, remote-work support |
| Transition costs | Current bonus and equity forfeiture, start-date gaps, clawbacks, relocation, commute and tax changes |

## Simple setup

Use an agent that can read the offer letter and benefit summaries you provide. The skill does not add access to employer portals, tax records, cap tables, or plan documents. Use redacted copies when possible.

## Start here

You do not need to edit code.

### 1. Download the skill file

Download this file and note where you saved it:

- [bzOffer skill (`job-offer-evaluator`)](skills/job-offer-evaluator/SKILL.md)

### 2. Ask your agent

```text
Create a skill from this file: `job-offer-evaluator`. Use it whenever I ask you to evaluate or negotiate a job offer financially.
```

### 3. Provide the packages

Paste or attach the current compensation package and new offer. Redact personal information, but keep the financial terms and dates.

```text
Use the job-offer-evaluator skill. Compare my current role with this offer. Show guaranteed cash, likely compensation, equity risk, forfeited compensation, benefits, one-, three-, and four-year scenarios, and the best negotiation asks. Mark every missing term instead of guessing.
```

### 4. Review the assumptions

Answer questions about start date, likely tenure, bonus history, work location, tax jurisdiction, and risk tolerance. Check any assumptions involving stock price, private-company value, liquidity, or healthcare use.

### 5. Negotiate with numbers

```text
Convert the financial shortfall into a prioritized negotiation plan. Show a base-salary floor, a signing-bonus bridge, and the equity or vesting changes that would make the offer competitive.
```

## What prompts are included?

Replace bracketed terms with your details.

| Task | Draft prompt |
|---|---|
| Full comparison | "Use job-offer-evaluator to compare my current role with [offer]. Include one-, three-, and four-year downside, base, and upside cases." |
| Private-company offer | "Analyze these private-company options. Include 409A, strike, fully diluted ownership, liquidation preferences, dilution, exercise cost, liquidity, and a zero-value case." |
| Public-company offer | "Value each RSU and option vesting tranche using current and stress-test share prices. Include tax withholding and forfeited current equity." |
| Health and retirement | "Compare health premiums and expected care costs, 401(k) match, eligibility, vesting, HSA/HRA funding, and leave." |
| Negotiation | "Show the minimum package changes needed to win financially under downside and base cases. Prioritize cash, guarantees, and vesting." |
| Quick screen | "Give me a preliminary answer from the offer letter, and list the documents and terms needed for a confident decision." |

## What is included?

| Item | Purpose |
|---|---|
| [Skill: `job-offer-evaluator`](skills/job-offer-evaluator/SKILL.md) | Compare compensation, normalize equity and benefits, run scenarios, identify forfeitures, and prepare negotiation targets. |
| [Method and research notes](METHODOLOGY.md) | Explain the model, its formulas, key risks, and official-source research basis. |
| [Intake template](skills/job-offer-evaluator/references/intake-and-model.md) | Collect the terms and assumptions needed for a repeatable comparison. |
| [Research basis](skills/job-offer-evaluator/references/research-basis.md) | List IRS, SEC, DOL, and HealthCare.gov references for the methodology. |

## All the details you do NOT need to know unless interested

### How should I read the result?

The answer should lead with the winner under downside, base, and upside cases. Then it should show:

| Category | Meaning |
|---|---|
| Guaranteed cash | Base and contractually guaranteed cash, adjusted for start date and clawback terms |
| Probable compensation | Expected variable cash and benefits based on explicit assumptions |
| Market-dependent public equity | Equity whose value changes with a public market price |
| Illiquid/private equity | Potential value that may be difficult or impossible to realize for years |
| Costs and forfeitures | Employee costs plus compensation lost by leaving |

For every major figure, the output should identify the formula, source, date, and assumption.

### What are the important equity traps?

- A multi-year grant is not one year's pay.
- Grant-date option fair value is an accounting estimate, not a promise of proceeds.
- A 409A value is not an exit-price forecast.
- Preferred-share pricing does not automatically establish common-share value.
- A stock option requires money to exercise and may expire before liquidity.
- Private equity may have dilution, liquidation preferences, transfer limits, and no buyer.
- An ISO exercise can have AMT consequences; an 83(b) deadline can be time-sensitive.

## What should I know before using it?

- **This is decision support, not personal tax, legal, or investment advice.** Use qualified advisers for material AMT, ISO, 83(b), Section 409A, cross-border, securities, or employment-law questions.
- **Offer economics depend on documents.** Keep plan summaries, grant notices, cap-table terms, 401(k) documents, and benefit summaries.
- **The newest stock price is not a forecast.** Use a range and always include a downside case.
- **Perks are worth only what you expect to use.** Retail sticker value is not the financial value to you.
- **A private company's latest valuation can still produce zero proceeds.** Test liquidity, senior claims, dilution, and exit timing.
- **Do not share private documents publicly.** Redact compensation data and personal information before publishing examples or asking for community help.

## More detail

[Methodology](METHODOLOGY.md) | [Website](https://bethz.github.io/bzips/projects/bzOffer/) | [Skill](skills/job-offer-evaluator/SKILL.md)

Feedback and pull requests are welcome. See the [contribution guide](../../CONTRIBUTING.md) and [MIT license](../../LICENSE).

---

<sub>bz · bzOffer · BZiPS · MIT</sub>
