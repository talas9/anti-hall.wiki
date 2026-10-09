> **How to use this template:** for a decision too small for a full [[Template: Design note]], copy the block below into a new row of the [[Decision log]] (or into an issue or discussion comment). Use one row per decision. A decision that replaces an earlier one says so in its own row; the old row stays.

---

## Row for the decision log table

```markdown
| YYYY-MM-DD | <Decision, one sentence in the present tense> | <Why: the problem it solves and the evidence> | <Source: issue #n, commit sha, or a repo file> |
```

## Longer form (issue or discussion comment)

```markdown
### Decision: <one sentence>

- **Date:** YYYY-MM-DD
- **Context:** <the problem, and the evidence that it is real>
- **Options considered:** <A>, <B>, <do nothing>
- **Decision:** <what we do>
- **Why:** <why this option beat the others>
- **Consequences:** <what changes for users and contributors; what we give up>
- **Supersedes:** <earlier decision, or "none">
- **Source:** <issue #n / commit sha / file>
```

## Rules

- Write it when the decision is made, not later.
- Cite the source: an issue, a commit, or a file in the repository.
- Public wiki: no private paths, emails, or names of people or projects.
