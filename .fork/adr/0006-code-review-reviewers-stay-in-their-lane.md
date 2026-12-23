# `code-review` reviewers stay in their lane

Two fork edits:

1. Both `code-review` sub-agent briefs end with: "Do not invoke `/code-review` or spawn more agents: do this review directly."
2. The Standards prompt list gains one bullet: pass nothing else, not the user's request, the spec, or the caller's notes.

## Why the briefs forbid more reviews

A sub-agent that finds the skill can start its own review and fan out. Upstream's docs page reports a run that reached 50-plus agents. In this fork the risk is higher: a reviewer reads the same done rule (skilly's `workflow-done.md`) that started the review.

Upstream rejects this guard on purpose (`.out-of-scope/subagent-recursion.md`): loops are the harness's job. The fork keeps it anyway. The harnesses this fork runs in do not stop the fan-out, and this fork has hit it in real sessions. One sentence per brief is cheaper than one runaway review.

## Why the Standards reviewer gets nothing but the standards

The agent that wrote the code also writes the reviewer's prompt. In one test run it told the Standards reviewer that the code had to stay "exactly as written", and the reviewer reported 0 blocking findings. The same task without that hint gave blocking findings.

In this fork's setup the coding agent does not carry the detailed coding guidelines. The Standards reviewer is the only place they are applied, so a softened reviewer leaves nothing. This edit is not tested on its own: it comes from that one run.

## Files this governs

| File | Fork edit |
| --- | --- |
| `skills/engineering/code-review/SKILL.md` | One sentence in each brief and one bullet in the Standards list in step 4 |
| `docs/engineering/code-review.md` | Prerequisites, and the answer on sub-agents that spawn more agents |
| `docs/engineering/implement.md` | Step 5 and the neighbours line: commit, then review, as `implement/SKILL.md` does |

Provenance: timschoch/mattpocock-skills#26 (2026-10-02): 16 of 16 subagent runs on a fixture repo reviewed with two review agents and no more.

## Resolving a conflict here

- Brief sentence: additive. If upstream adds its own guard against recursion, take upstream's wording and drop the fork's sentence.
- Standards bullet: additive, keep it.
- Docs pages: take upstream's text, then make the answers match the skill again.
