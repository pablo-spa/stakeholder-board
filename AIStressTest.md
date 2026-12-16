# AI Stress Test – Round 2: Communication Plan, RACI Matrix and Conflict Strategy

> AI-generated findings (Claude). The group decides whether to accept, edit or reject each finding and records the decision in the AI collaboration log.

**Scope:** conflict strategy (`conflictstrategy.md`, issues #25–27), engagement actions (#14–19), decisions (#20–22) and the RACI Matrix view. The RACI Matrix column is still empty, so findings F1–F13 from Round 1 remain open.

---

## 1. Stakeholders with no meaningful engagement action

### C1. The people most affected by the conflicts don't appear in any row
Employees assessed by the system (#10) and job applicants (#11) are the ones affected by "automation vs human oversight", but row 2 only lists "HR, union reps". Neither group has an engagement action either.

- **Risk:** the conflict gets resolved between HR and the union while the people actually judged by the AI stay invisible.
- **Question:** Who represents employees and applicants when this conflict is decided, and how will their view reach #21?

### C2. No action tells the "losing" side about each trade-off
Every row has someone who gives something up: Legal accepts a pilot, the ML lead accepts lower accuracy, the sponsor accepts a slower or narrower launch. No engagement action explains the trade-off to them.

- **Risk:** a stakeholder who loses the trade-off without having it explained can move from Supportive to Skeptical. That's especially true for the ML lead, who is currently Supportive.
- **Question:** For each row, who gives something up, and which action explains the trade-off to them?

## 2. Messages that don't address the audience's real concern

### C3. The "underlying concerns" are the team's guesses, written as facts
"Market timing", "employee rights" and "performance vs trust" are generic labels. Nearly all ratings on the board have Low confidence, and the table has no source or confidence column.

- **Risk:** your briefing argues against concerns the stakeholders don't actually have.
- **Question:** Which of these concerns has a real stakeholder actually stated, and which should be checked in the #16 interviews?

## 3. Unclear ownership or multiple accountable roles

### C4. In row 1 the sponsor is both a party to the conflict and its judge
"Fast launch vs compliance" puts the sponsor on the speed side, but the sponsor is also Accountable for #20, the decision that settles it.

- **Risk:** the person who wants the fast launch decides the trade-off, so Legal can reasonably question whether the decision was neutral.
- **Question:** How do you make sure Legal's position is properly weighed when the accountable person is the one pushing for speed?

### C5. The same content lives in two places, and they don't match
The md table is filled in, but issues #25–27 are empty templates with the same headings. Nothing says which one is the official version.

- **Risk:** they drift apart, and reviewers read the empty one.
- **Question:** Is the md file or the conflict issues the single source of truth, and how does the other one point to it?

### C6. The table doesn't say who resolves each conflict
It has no owner column, and the linked decisions only have "(hypothesis)" accountables.

- **Risk:** conflicts stay open because everyone assumes someone else is handling them.
- **Question:** Who is responsible for bringing each conflict to a decision, and by when?

## 4. Conflicts hidden by vague wording

### C7. Rows 2 and 3 depend on each other, but the table treats them as separate
"AI recommends, humans decide" only works if people can understand the recommendation, and that depends on row 3 choosing the explainable baseline. Row 3 only says "prefer", which isn't a decision.

- **Risk:** if row 3 goes the other way, row 2's promise to the union quietly fails.
- **Question:** What would make the group drop the explainable baseline, and what happens to row 2 if it does?

### C8. The trade-offs leave out what matters most
"Approved data" doesn't say approved by whom or what counts as approved. "Humans decide" doesn't guard against reviewers just accepting whatever the AI suggests (automation bias). "HR", "ML" and "business users" don't name specific stakeholders from your register.

- **Risk:** every party reads the line their own way and believes they agreed to their version.
- **Question:** How would you check, during the pilot, that humans are really deciding and not just approving the AI's output?

### C9. A known conflict is missing from the table
Finance's compensation insights (#17) vs row 1's "approved data only / no employee personal data" (#20). This was F5 in Round 1.

- **Risk:** the biggest conflict a Finance stakeholder will raise isn't in your strategy.
- **Question:** Does the "approved data only" pilot still produce anything Finance needs, and if not, should this be row 4?

## 5. Recommendations that need stronger evidence

### C10. The evidence column lists outputs, but nobody owns them and some aren't really evidence
The data-flow diagram and DPIA still have no issue that produces them (same as F13). Row 2's "human-in-the-loop workflow" is a design, not proof it works. Proof would be something like override rates or examples of humans correcting the AI.

- **Risk:** the recommended trade-offs are accepted on intention rather than evidence.
- **Question:** For each row, what result would prove the trade-off works, and who will produce it before the decision is closed?

---

## Suggested priorities

1. **C4**, because Legal will raise it.
2. **C7 + C9**, because they're gaps a stakeholder could use to challenge the whole strategy.
3. **C5**, a quick fix the group can sort out right away.

## Group decisions

| Finding | Accept / Edit / Reject | Reason | Follow-up issue |
| --- | --- | --- | --- |
| C1 |  |  |  |
| C2 |  |  |  |
| C3 |  |  |  |
| C4 |  |  |  |
| C5 |  |  |  |
| C6 |  |  |  |
| C7 |  |  |  |
| C8 |  |  |  |
| C9 |  |  |  |
| C10 |  |  |  |
