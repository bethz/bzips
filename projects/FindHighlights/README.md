# bz FindHighlights

<sub>**bz** · part of [BZiPS](https://github.com/bethz/bzips)</sub>

FindHighlights packages BZ's workflow for finding every documented highlight of a working relationship between your company and a partner or customer. It reads the Outlook email and Teams activity you choose and returns a sourced report of what each side contributed, what access or insight was provided, and what is still open.

It is one of several projects in [BZiPS home](https://github.com/bethz/bzips).

**Status: Draft skill available.** One skill is included. It has not been tested across agents, and each agent's access to Outlook and Teams still needs checking.

## More than a status summary

1. **Capture everything, not just the best stories.** No top-N limit. Every supported highlight is returned, including small and non-financial ones.
2. **Keep evidence and claims apart.** Requests, approvals, deliveries, and verified outcomes are labeled separately.
3. **See funding clearly.** Proposed, approved, committed, claimed, paid, and used amounts stay distinct and are never double counted.
4. **Track access and influence.** Product team interactions, previews, early access, and product guidance are included even when no money changed hands.
5. **Update since the last report.** Search forward from an earlier report's cutoff instead of starting over.
6. **Share the search.** Get a copy-ready prompt that partner contacts can run against their own sources.

## What does it search for?

| Category | Examples |
|---|---|
| Funding and investment | Co-investment funds, incentives, credits, marketplace programs, co-sell support |
| Funded technical work | Assessments, pilots, proofs of concept, migrations |
| People and technical resources | Engineers, architects, workshops, training, design reviews, escalations |
| Product team interactions | Introductions, consultations, roadmap talks, feature requests, feedback |
| Previews and early access | Private or public previews, allowlisting, validation cohorts, testing and feedback |
| Delivery progress | Launches, capacity, quota, regional availability, support |
| Joint market engagement | Events, sponsorships, papers, case studies |
| Product insights | Documented guidance on capabilities, limits, roadmap direction, and architecture options |

## Simple setup

You may use Copilot, Teams Copilot, Claude, or another agent that can read your Outlook and/or Teams. The skill does not add missing access. If the agent cannot read a source, it must say so and not imply it searched it.

## Start here

You do not need to edit code.

### 1. Download the skill file

Download this file and note where you saved it:

- [FindHighlights skill (`findhighlights`)](https://github.com/bethz/bzips/blob/main/projects/FindHighlights/skills/findhighlights/SKILL.md)

### 2. Ask your agent

```
Create a skill from this file: `findhighlights`. Use it whenever I ask for FindHighlights or for highlights of a partner relationship.
```

### 3. Run a small first search

Pick a short period, for example the last four weeks:

```
Run FindHighlights for [partner name] from [start date]. Search my Outlook and Teams. Show the period, the sources you could and could not read, and every highlight with its date, status, and source link.
```

Answer any questions about scope, timezone, and named projects or contacts.

### 4. Review the report

Check dates, amounts, statuses, and links. Tell the agent what to fix.

### 5. Run a longer period

```
Run FindHighlights for [partner name] from [start date] to today. Process it week by week and show the dates before you start.
```

Week-by-week processing keeps large mailboxes from overloading the agent.

### 6. Update later

```
Run FindHighlights since the last report for [partner name].
```

The agent finds the earlier report's cutoff, searches forward with a small overlap, and separates new items from changed and carried-forward ones.

## What prompts are included?

Replace words in brackets with your own names or dates.

| Task | Draft prompt |
|---|---|
| First search | "Run FindHighlights for [partner] from [start date]. Search my Outlook and Teams and show every highlight with date, status, and source." |
| Long period | "Run FindHighlights for [partner] from [start date] to today, week by week. Show the dates before you start." |
| Since last report | "Run FindHighlights since the last report for [partner]." |
| One workstream | "Run FindHighlights for [partner] limited to [project or contact] from [start date]." |
| Share with partner contacts | "Give me a FindHighlights prompt I can send to [partner] contacts so they can search their own sources." |

## What is included?

| Item | Purpose |
|---|---|
| **[Skill: `findhighlights`](https://github.com/bethz/bzips/blob/main/projects/FindHighlights/skills/findhighlights/SKILL.md)** | Search the chosen Outlook and Teams sources in weekly batches and return a sourced project-level report. |

## All the details you do NOT need to know unless interested

### What does the report look like?

It starts with the exact period, scope, sources searched, and coverage limits. Then it shows a table:

| Project | What each side provided and the outcome | Funding / credits | Reference links |
|---|---|---|---|

Every highlight has a date, a status, and a source. If evidence conflicts, a second table shows both statements, their dates and sources, and what is needed to resolve it. The report ends with open items and who can verify them.

### How does it treat evidence?

- A request, offer, invitation, approval, forecast, or meeting is not a delivery or a result.
- Preview access is not general availability, a production commitment, or proof of success.
- Roadmap targets are not completed releases.
- Being copied on a message does not prove ownership or attendance.
- Cash, credits, and non-cash resources are never added together, and engineering time is never given a dollar value.
- "Not found in the searched sources" does not mean nothing happened.

## What should I know before using it?

- **Some information may be missing.** Ranked search does not prove every message was read, and the agent must report what it could not read.
- **Check important details.** Amounts, dates, and statuses should link to the message or document they came from.
- **Conflicts stay visible.** The skill does not silently pick one amount, date, or owner.
- **It only searches.** It does not send messages, create a schedule, or write to a notes folder unless you ask.
- **Use sources you are allowed to use.** Run it only on your own authorized mailbox and Teams data, and share the output only where you have the right to.

## More detail

Feedback and pull requests are welcome. See the [contribution guide](https://github.com/bethz/bzips/blob/main/CONTRIBUTING.md) and [MIT license](https://github.com/bethz/bzips/blob/main/LICENSE).

---

<sub>bz · FindHighlights · BZiPS · MIT</sub>
