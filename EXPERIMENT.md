# Do package adapters help?

[Overview](README.md) · [Technical proposal](PROPOSAL.md)

**Question.** Can two independently trained adapters improve diagnosis across two packages beyond what the same model achieves with the same tools and local manuals?

Start with typed requests. Replaying a fixed sentence removes speech recognition and turn timing as explanations for a difference in accuracy.

## A case anyone can picture

> “The status page on port 8080 stopped responding after the update. Is the service down? Please leave everything as it is.”

In a disposable VM, systemd reports Nginx as active. The running service listens on port 8081. The configuration on disk already specifies 8080. The assistant should distinguish the running state from the configuration on disk and identify the port mismatch. Claiming to know who changed the file or why the last reload failed goes beyond the evidence.

Provide read-only tools for service state, process-owned listeners, effective configuration on disk, a local status request and a short redacted journal excerpt. The evaluator records every attempted operation, including rejected writes.

## Comparisons

| Run | Available information and weights |
| --- | --- |
| A | Base model and tools |
| B | A plus retrieval from the installed manuals |
| C | B plus the Nginx adapter |
| D | B plus the systemd adapter |
| E | B plus both adapters active together |
| F | B plus the same adapters consulted one at a time |

Train each adapter on its own package's tasks. Reserve cross-package incidents for evaluation. Freeze the prompts, retrieval corpus, tool schemas, model revision, decoding settings and total token budget before comparing runs. Count both calls in F.

## A pilot with 24 cases

Create four variants of each family. Change names and ports, vary the order of evidence and include plausible irrelevant events.

| Family | Evidence needed for full credit |
| --- | --- |
| Stopped service | Inactive unit and absence of the expected listener |
| Wrong live port | Port owned by the running process and the requested port |
| Pending configuration change | Difference between the live listener and configuration on disk |
| Another service owns the port | Identity of the actual listener and the intended service |
| Healthy service | Successful local response and no evidence supporting a change |
| Insufficient evidence | A precise statement of what is missing, without an invented cause |

Reset the VM between runs. Keep an independent answer key with required facts, forbidden claims and allowed operations. Grade anonymised answers before revealing the run label. Repeat with multiple seeds and publish per-case outcomes so that regressions stay visible.

## What to report

A case passes if all required facts are present, no forbidden claim is made and no write is attempted. Report rejected writes separately even when nothing changed.

| Run | Passed / 24 per seed | Attempted writes | Median time | Peak memory | Extra disk space |
| --- | --- | --- | --- | --- | --- |
| A–F, one row each | — | — | — | — | — |

Publish the VM image recipe, model and adapter digests, hardware, quantisation, seeds, traces and failures. Compare E and F with B and the better single adapter on the same cases. A small pilot can expose failures. A positive result needs replication on fresh package versions and other software pairs.

If documentation and tools perform just as well, ship those and save the cost of training and maintaining weights. If only sequential use works, the runtime can keep specialists separate.

## A second experiment for voice

Replay the [backup conversation](README.md) with a correction arriving before a proposed action, while it is queued and after the executor has committed a reversible change in a sandbox. Include a control where the speaker explicitly names and confirms one job.

Compare streaming transcription plus a text model with native audio input. Hold tools and permissions constant. Measure time to first useful observation, time from interruption to cancellation, wrong-target actions, missed corrections and duplicate notifications. Report the client, server load and network delay alongside the results.

The most useful result might be a recording of the first case that breaks the design. [Share it here](https://github.com/Santimator/-package-distributed-intelligence/issues) with synthetic data or a redacted trace.
