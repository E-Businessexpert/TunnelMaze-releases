# AGENTS.md — for coding agents working in `E-Businessexpert/TunnelMaze-releases`

Machine-readable context for any agent (Claude Code, Qodo, Coder workspaces, Paperclip) that edits
this repository. Humans should read it too.

- **Repository:** `E-Businessexpert/TunnelMaze-releases` on **GitHub** · **Language:** none
- **Review contract:** [`REVIEW.md`](./REVIEW.md) — read it before proposing a change
- **Code quality:** SonarQube project `github.e-businessexpert.tunnelmaze-releases` — <https://codequality.lab.internal/dashboard?id=github.e-businessexpert.tunnelmaze-releases>

## Before you change anything

1. Read `REVIEW.md`. It states what must not regress here.
2. Prefer the existing pattern in this repository over a new one. Match the surrounding code's
   naming, error handling and comment density.
3. If a fix applies to one instance of a fault, check whether the same fault exists in the other
   instances — and say so if it does.

## Standing rules that apply to every repository in this estate

- **Prove it by content.** `up`, `healthy`, exit 0 and HTTP 200 have each been wrong here. Verify
  with a count, a checksum, a diff, or a control that can fail — and run the control.
- **Probe before planning.** Measure the current state before proposing a change to it.
- **Never print a raw secret**, never put one in `argv`, never commit one.
- **Do not report something done unless it was proven done.** Say plainly what is unverified.
- **Finish the set.** If a change applies to N places, do N, or state which one is blocked and why.

## Reporting findings so other agents and people can use them

Anything you discover that the next person would otherwise rediscover goes in a file, not in a chat
message:

| What you found | Where it goes |
|---|---|
| An invariant, a trap, a sensitive path in this repo | `REVIEW.md` in this repository |
| A fault that spans repositories or hosts | `mgmt/estate/` in the Gitea `mgmt` repository |
| A reusable rule about how to work | the estate SOPs under `mgmt/estate/sop/` |

State the evidence with the finding. "X is broken" is not usable; "X returns 401 for both a correct
and an incorrect password, so the check cannot discriminate" is.

## Build, test, run

<!-- Fill in the real commands for this repository. -->

```
# install:
# test:
# run:
# lint:
```

---
*Generated 2026-09-05. See `mgmt/estate/sop/SOP-CODE-QUALITY-CENTRALISATION.md`.*
