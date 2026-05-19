# clawpatch internals

Deep-dive docs on how clawpatch works under the hood. These explain the implementation, not the workflow.

---

## Documentation

| Doc | What's inside |
|-----|--------------|
| [How it works](how-it-works.md) | Full architecture: mapping phases, review pipeline, fix flow, state machine |
| [Prompt design](prompt-design.md) | The secret sauce — how every AI prompt is constructed, constrained, and why it produces accurate findings |

---

## Quick orientation

clawpatch has two novel ideas:

**Semantic slicing.** Rather than reviewing files or directories, it reviews *features* — controllers, CLI commands, jobs, services. Each feature carries metadata (trust boundaries, entrypoints, associated tests) that tells the reviewer what to look for. See [How it works § Stage 2](how-it-works.md).

**Prompt discipline.** The review prompt embeds the feature's files, constrains output to structured JSON, mandates evidence at line level, and explicitly instructs the AI not to report speculative findings or duplicate root causes. This is what separates clawpatch findings from generic AI commentary. See [Prompt design](prompt-design.md).
