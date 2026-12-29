# Capability pipeline

The conductor spawns every stage. A stage is a fresh subagent. It does not fork the conductor transcript. An empty queue predicate means wait.

## Queue predicate

```
queue predicate:
```

The slot above is empty until the human writes the mark that means queued for implementation. Selection waits while it is empty.

## Stage table

| stage | thinking | tools | reads |
|---|---|---|---|
| select | minimal | read, bash | the project query and the Uses tickets for one candidate |
| analyze | medium | read, bash | that ticket and its Uses tickets |
| explore | high | read, bash | the capability section and the Akka page named on the ticket |
| propose | high | read, bash | openspec-propose and the accepted analysis |
| plan-review | medium | read | the four change artifacts |
| implement | high | read, edit, bash | openspec-apply-change, the current task, allow.txt, and the one standards file that task names |
| code-review | medium | read, bash | the specs, the diff, and the check log |
| archive | low | bash | the review verdict |
| land | low | bash | the rebase status |

The conflict subagent is not a row. The conductor spawns it from land only, thinking medium, fresh, tools limited to the conflicted files.

## Allowlist

`openspec/changes/<name>/allow.txt` is one repo-relative prefix per line. Implement must not edit `allow.txt`. A missing prefix returns the stage to `plan-review`. The allowlist file stays byte-identical.

Land runs `agent/pipeline/check-allowlist` before merge. A conflict path outside the list blocks land and is not edited.
