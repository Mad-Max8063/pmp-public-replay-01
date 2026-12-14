# PMP Public Replay 01

**A public ChatGPT → Codex → ChatGPT handoff experiment using Project Memory Protocol.**

This repository preserves a documented experiment in transferring operational
decisions through versioned repository state. The original experiment reached
its final verification stage.

## Recorded outcome

The final experimental commit was `a4e6469a4257f32809b9405946b07fd2ef3e8416`.
The [final GitHub Actions run](https://github.com/Mad-Max8063/pmp-public-replay-01/actions/runs/32791128976)
succeeded on August 24, 2026. It recorded seven passing acceptance tests and
`REPLAY STAGE VERIFIED: chatgpt-verification`.

The [verification report](evidence/03-chatgpt-verification.md) reviews the
[implementation run](https://github.com/Mad-Max8063/pmp-public-replay-01/actions/runs/32790159996).
The final run checked the commit that added that report.

## Research question

Can a new participant implement a decision using only repository evidence
and a short prompt? Can another reconstruct the result without access to
either earlier conversation?

## Protocol source

The replay uses [PMP Core 0.2.1 at `365e48c`](https://github.com/Mad-Max8063/project-memory-protocol-public/tree/365e48c7b8480f339b622b1f22eb30c8f93a6da8).
[PMP_SOURCE.md](PMP_SOURCE.md) identifies the adopted conventions and validator.

## Experimental design

The human supplied [requirements](TASK.md) and [seven locked tests](test_normalize_status.py)
for `normalize_status`. The baseline contained only a stub that raised
`NotImplementedError`. There was no decision evidence or Codex session yet.
Direct tests were expected to fail at both the baseline and decision stages.
The stage verifier treats that specific failure as part of the design.

## Original experimental history

Each stage occupied one focused commit on `main`.

| Stage | Commit | Recorded change |
| --- | --- | --- |
| Human baseline | [`69573d2`](https://github.com/Mad-Max8063/pmp-public-replay-01/commit/69573d2350327400d4c894ffd253beb10644174a) | Requirements, tests, stub and verification rules |
| ChatGPT decision | [`4d35d08`](https://github.com/Mad-Max8063/pmp-public-replay-01/commit/4d35d087eb8dd32e33b81754ff497e5adc8957ff) | [Decision record](evidence/01-chatgpt-decision.md) and canonical decisions |
| Codex implementation | [`7cf1712`](https://github.com/Mad-Max8063/pmp-public-replay-01/commit/7cf171277fd33f7e7d24207b356cbb3210132f5c) | [Implementation](normalize_status.py), memory update and [session record](.project-memory/sessions/2026-08-24-codex-normalize-status.md) |
| ChatGPT verification | [`a4e6469`](https://github.com/Mad-Max8063/pmp-public-replay-01/commit/a4e6469a4257f32809b9405946b07fd2ef3e8416) | Final reconstruction and return to human review |

Later README edits can advance `main` without adding experimental stages.
Use the four revisions above to reconstruct the original history.

## Reproduce the recorded artifact

In a fresh clone, use Python 3.12 to match the workflow. Pin the final
revision before comparing your output with the historical result.

```bash
git switch --detach a4e6469a4257f32809b9405946b07fd2ef3e8416
python scripts/validate_memory.py PROJECT_MEMORY.md
python verify_replay.py
```

The [stage verifier](verify_replay.py) checks memory structure, locked file
hashes, stage evidence and test output. At the baseline commit the expected
marker is `REPLAY STAGE VERIFIED: baseline`. Inspect Git history separately
to verify commit order and scope.

## Repeat the agent experiment

Start a disposable repository from the baseline alone. Keep later commits,
answers and prior chats out of each fresh session. Supply only the repository
and a short stage prompt. Follow the [phase contract](AGENTS.md) and
[canonical memory](PROJECT_MEMORY.md) **from the stage being repeated**.
Keep the task and tests fixed. Record one commit per stage, the exact CI
revision and any controls used to isolate participants.

## What the evidence supports

A reviewer can trace a decision into code, compare the original requirements
and tests across commits, and check the recorded outcome against CI.

## Evidence limitations

Rechecking files cannot recreate the original sessions. ChatGPT and Codex
are attributed roles. Git alone cannot establish model identity, hidden
reasoning, session freshness or participant independence. A new live trial
produces separate evidence.

## Reporting a reproduction

Include the exact revision, OS, Python version, commands, expected and
observed results, discrepancies and limitations. For a live trial, describe
session isolation and the basis for attribution. Remove sensitive data.

## Related project

[Project Memory Protocol](https://github.com/Mad-Max8063/project-memory-protocol-public)
maintains the current specification. The replay retains its original version.

## License

MIT. See [LICENSE](LICENSE).
