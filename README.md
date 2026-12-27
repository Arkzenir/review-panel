# review-panel

A code review by several fresh agents, each with **one question**, and nothing reported to you as fact until it has been
**made to happen a second time**.

It is an [Agent Skill](https://agentskills.io): plain Markdown, no dependencies. It works best in an agent that can start other
agents, such as Claude Code.

## Why another review skill

Most multi-agent reviews hand you whatever the agents wrote. This one differs in four ways:

- **Findings are reproduced.** The agent that merges the reports reruns every serious finding itself. What it could not
  reproduce is listed as such, with what it tried.
- **Tests are tested.** The `tests` lens breaks your code on purpose, in a copy, and reports each break that no test noticed.
- **It looks for work that only seems finished:** options nobody passes, settings nobody reads, comments that promise more than
  the code does.
- **You decide.** It stops after the report. Nothing in your project changes until you say which findings to fix.

## Install

```
npx skills add Arkzenir/review-panel
```

Or copy `skills/review-panel/` into your agent's skills folder: for Claude Code, `~/.claude/skills/` for every project or
`.claude/skills/` for one.

## Use

Ask for it in your own words:

- "Run a review panel on this branch."
- "Review panel on `src/billing`, only correctness and tests."
- "Would the tests catch it if the login check broke?"
- "What is half-finished in here?"

If you don't name the scope or the lenses, it proposes them and waits for your answer.

| Lens | Its question |
|---|---|
| `correctness` | Does it do what it claims when things go wrong, at the edges, in any order? |
| `tests` | If this broke, would a check fail? |
| `patchwork` | What is half-connected, doing nothing, unable to do its job, or partly built? |
| `simplicity` | What could be deleted or made smaller with nothing lost? |
| `redundancy` | Does every fact, rule and helper have one home? |
| `architecture` | Does each piece sit where it belongs and depend the right way? |
| `legibility` | Could a developer new to this find their way and change it safely? |
| `product` | Can the people this is for do what they came to do? |

## What a report looks like

An invented example, shortened:

```
# Review: feature/refunds against main
Sound, except that a refund can be paid twice when the first try times out.
3 lenses, 6 findings: 3 confirmed, 1 not confirmed, 2 wrong and left out.

## Confirmed
### 1. A retried refund is paid twice (high, `correctness`)
`billing/refund.py:88`
What happens: made the payment stub time out after paying, then ran the retry. Two refunds recorded for one order.
Smallest fix: save the refund's id before the call, and send it again on a retry.

### 2. Nothing notices when the refund limit is removed (medium, `tests`)
`billing/limits.py:21`
What happens: deleted the limit in a copy and ran the suite. 212 passed.
Smallest fix: a test that asks for one cent over the limit.
```

## Before you run it

- **It costs a full agent run per lens.** Three lenses on one branch is a sensible start. Keep all eight for a milestone.
- **It runs your code and your tests.** Use it on code you trust.
- **It can miss things.** An empty report means these questions found nothing, not that nothing is there.
- **An agent that cannot start others takes the lenses in turn.** That works, but it is a weaker review, and the report says so.

## Licence

MIT, see `LICENSE`.
