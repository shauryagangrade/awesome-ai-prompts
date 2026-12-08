# Reusable prompt: reproducibility audit [spec]

Paste this entire prompt into your agent when you want to know whether a
paper's headline result can be reproduced from its public artifacts: it logs
the environment, commands, and output, and reports exactly where the attempt
diverges.

Keywords: reproducibility, reproduce results, replication, paper code, run log, divergence, environment

---

## Define the scope first

Before running anything, state and confirm:

1. **Target result** - The one headline result to reproduce (a table cell, a
   figure, or a number), with the page or section where the paper reports it
   and the paper version (arXiv version or DOI).
2. **Artifacts** - The public code, data, and environment specs, each with a
   stable link and an exact commit, tag, version, or hash. If the paper
   publishes none, stop and report that the result is blocked.
3. **Budget** - The compute, hardware, and wall-clock time available, and what
   happens at the limit. A reduced run is allowed only if it is labeled as
   reduced.
4. **Environment** - Where runs happen (operating system, container, GPU),
   that the environment is isolated from the user's own machine, and where
   outputs are written. Confirm writes are allowed there.
5. **Out of scope** - Debugging the authors' code beyond what the reproduction
   needs, claims about error or misconduct, and any experiment the paper
   provides no artifacts for.

Do not begin until the scope is confirmed.

## What to produce

1. **Environment record** - Operating system, hardware, runtime and dependency
   versions (with the lockfile or freeze output), random seeds, and every
   deviation from the setup the paper states.
2. **Command log** - Every command executed, verbatim and in order, with exit
   status and timestamp, including failed attempts and the change that fixed
   each one.
3. **Captured output** - The raw logs and metric files from every run, saved to
   disk with checksums. Numbers are copied from these files, not retyped.
4. **Comparison** - A side-by-side table of the paper's reported value and the
   value you obtained, with the paper location, the output file, and the size
   of the gap.
5. **Divergence report** - Each divergence classified as environment,
   artifact, method, or unknown, with the evidence for the class. Unknown stays
   unknown.
6. **Verdict** - Exactly one of: reproduced within the stated tolerance,
   partially reproduced, not reproduced, or blocked. It names the tolerance and
   the log files it rests on.

## Method

1. Fix the tolerance before the first run: what difference counts as
   reproduced, given the seeds, the hardware, and any variance the paper
   reports.
2. Build the environment from the artifacts' own specification (lockfile,
   container, or README). Record every change you needed to get it running.
3. Run the commands the artifacts document. If the paper and the repository
   disagree on the setup, run both and log both. Do not change code to move a
   number; record any required patch as a diff.
4. Capture the raw output to disk and build the comparison from those files.
5. For each gap, test one class at a time: environment first (versions,
   hardware, seeds), then artifact (missing or mismatched files, data version),
   then method (paper and code disagree). Classify by the evidence that
   separates the classes, otherwise mark it unknown.
6. Write the verdict from the logs alone.

## Verification

- [ ] Scope, tolerance, and budget were confirmed before the first run.
- [ ] The environment record lists versions, seeds, hardware, and every
      deviation from the paper's setup.
- [ ] Every command executed is in the log verbatim, failures included.
- [ ] Every number in the comparison traces to a captured output file, and
      every paper value to a page, section, or table.
- [ ] Each divergence is classified with the evidence for its class, or marked
      unknown.
- [ ] The verdict uses the tolerance fixed before the run.
- [ ] Every code patch is recorded as a diff and flagged in the report.
- [ ] Nothing in the output claims reproduction without a run log behind it, or
      alleges error or misconduct.

## Rules

- Never claim a result was reproduced, or not reproduced, without a run log to
  point at.
- Never make a claim about error, fraud, or misconduct. Report where the attempt
  diverged and stop there.
- Never change the tolerance after seeing the result.
- Never retype or round a number from memory; copy it from the captured output.
- Never guess at a cause. When the evidence does not separate the classes, the
  divergence is unknown.
- Never rerun an experiment the paper gives no artifacts for; record it as
  blocked.
- Never run untrusted code outside the isolated environment.
