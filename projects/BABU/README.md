# BABU — Be A Better yoU

A communication coaching skill for AI assistants that evaluates speaking patterns, executive presence, influence, and behavioral habits from authorized meeting transcripts.

BABU is a growth tool, not a performance score. It grounds coaching in the speaker's own words, celebrates strengths, and gives specific reframes to practice.

**BZiPS project page:** https://www.bethz.com/bzips/projects/BABU/  
**Standalone repository:** https://github.com/bethz/BABU  
**Skill:** [`SKILL.md`](SKILL.md)  
**Sample report:** [`examples/sample-report.md`](examples/sample-report.md)

## Start Here

You do not need Git or a cloned repository to use BABU. Downloading the skill is the portable, cross-agent method.

1. **Download the skill.** Open [`SKILL.md`](SKILL.md), choose **Download raw file**, or copy its contents and save the file as `SKILL.md`. Keep the filename in uppercase.

2. **Choose how to use it.**
   - **One conversation:** Attach or upload `SKILL.md` to an agent and ask it to follow the file for the current chat.
   - **Ongoing use:** Put the skill in the folder where that agent discovers skills. GitHub Copilot supports project skills under `.github/skills/babu/` or `.agents/skills/babu/`; Copilot CLI personal skills use `~/.copilot/skills/babu/` or `~/.agents/skills/babu/`. Other agents may use a different location or a UI for installing instructions.

   If the agent cannot install skills, paste this request with the downloaded file:

   ```text
   Follow the attached SKILL.md for this conversation and future requests in this chat. Use BABU whenever I ask for communication coaching, meeting feedback, executive-presence evaluation, or a BABU report.
   ```

3. **Try BABU.** Confirm that the agent has authorized access to meeting transcripts or provide transcripts you are allowed to share, then say:

   ```text
   Run BABU on my last two weeks of meetings. Use only meetings with transcripts that I am authorized to access. Pull at least three meetings across different contexts, cite the meeting and date for every quote, and give me the complete report with reframes and practice assignments.
   ```

If a newly installed skill is not recognized immediately, start a fresh agent session. BABU’s `SKILL.md` is portable, but skill discovery and transcript access differ by agent.

If you find BABU useful, please **star the repository** so others can discover it.

## Please Star It — If You Can

Downloading `SKILL.md` is enough to get started and ask your agent to use it.
If you like it, please log into Github and put a star on it so I know someone liked it.
If you have feedback, please provide that too.



## Requirements

- An AI assistant that supports skill or instruction files
- Authorized access to meeting transcripts, such as Microsoft 365 Copilot or WorkIQ
- At least 3–5 transcripted meetings across varied contexts for a useful baseline

BABU does not add access to meeting data. If transcripts are unavailable, the assistant should say so rather than reconstructing dialogue.

## What BABU evaluates

1. Power Language
2. Specificity
3. Tense Orientation
4. Speaking Dynamics
5. Influence and Framing
6. Executive Presence
7. CEO vs. CTO Voice
8. Audience Calibration
9. Behavioral Awareness

It also performs a 13-pattern behavioral scan, tracks progress over time, and creates a mandatory “What I Say / What I Could Say” reframe table.

## More ways to try it

```text
How do I sound with my manager?
```

```text
Evaluate my executive presence across partner and leadership meetings.
```

```text
Am I improving at recommendation-first language and clear closes?
```

```text
Analyze only my concision, specificity, and power language this week.
```

## What a report contains

Every full report includes:

1. Warm welcome and encouragement
2. Report card with evidence and trend arrows when prior data exists
3. Wins with source-attributed quotes
4. Required reframe table
5. 13-behavior scan
6. Executive presence scorecard
7. CEO vs. CTO voice analysis
8. Strongest moments to repeat
9. Three practice assignments
10. Forward-looking coach's note

## Privacy and responsible use

- Analyze only transcripts you are authorized to access.
- Do not publish confidential quotes, customer information, personnel data, or private meeting content.
- Treat speech-to-text errors and speaker attribution as uncertain.
- Do not infer intent, attendance, or conduct from invitations, CC lists, or job titles.
- Use BABU as self-coaching, not as a hidden evaluation system for another person.
- Recommend professional coaching, HR, legal, or mental-health support where the situation calls for it.

## Customize

You can adapt the report cadence, score scale, transcript source, category definitions, and save location. Keep the evidence rules and coaching tone intact so feedback remains useful and fair.

## Repository contents

- [`SKILL.md`](SKILL.md): installable BABU skill
- [`examples/sample-report.md`](examples/sample-report.md): fictional example output
- [`index.html`](index.html): project landing page
- [`CONTRIBUTING.md`](CONTRIBUTING.md): contribution guide
- [`LICENSE`](LICENSE): MIT license

## Contributing

Contributions are welcome. Improve the evaluation framework, report format, installation guidance, accessibility, or fictional examples. See [CONTRIBUTING.md](CONTRIBUTING.md).

If BABU helps you, please **star the repository** and share it with others.

## License

MIT. See [LICENSE](LICENSE).
