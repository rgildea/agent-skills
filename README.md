# Agent skills

Portable workflow skills for AI coding agents. They hold the method only: short sprints with a review and a kickoff,
one story per branch and PR, an approved mockup before a visible change is ready, spikes that end in a decision, and
agents that watch their own PRs. Each project keeps its own names (labels, branch pattern, verify commands, who the
lead is) in its agent file (AGENTS.md or similar) and the docs it links; every skill reads them there first, and the
project's docs win where they differ.

Drafts: treat them as stable only after a sprint or two with no process rule changes.

## Skills
| Skill | Use it to |
|---|---|
| `start-story` | pick the next ready story, check it is really ready, branch, draft PR, build in small steps, story note |
| `pr-watch` | mark ready at the right time, confirm CI ran, fix confirmed review findings in one push, stay current with main |
| `spike-to-decision` | answer an open question with no app code; questions with recommendations; ADRs with value and cost first |
| `sprint-review` | count what shipped, retro with one rule per miss, triage until the filters are empty, sprint notes |
| `sprint-kickoff` | one goal, decision records, stories, design gate, Definition of Ready, cut line by heavy work |

## Install

Claude Code (this repo is a plugin marketplace):

```sh
claude plugin marketplace add rgildea/agent-skills
claude plugin install workflow@rgildea-agent-skills
```

The skills then run as `/workflow:start-story` and so on, or on their own when a task matches. The repo is private,
so the machine needs git access to it.

Other agents: each skill is a plain folder with a `SKILL.md` (`plugins/workflow/skills/<name>/`). Copy or link the
folders into wherever that tool reads skills, or point the agent at the file.
