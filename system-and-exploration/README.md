# System & Exploration

Prompts that turn an agent into a safe, strictly read-only investigator to analyze local storage and produce reviewable reports.

- [drive-space-investigator-prompt.md](drive-space-investigator-prompt.md) - Strictly read-only drive space investigator that scans near-capacity disks, finds largest files and waste/regenerable items, and produces a comprehensive, review-only report.
- [drive-space-investigator-lite-prompt.md](drive-space-investigator-lite-prompt.md) - Lightweight read-only drive space investigator for quick scans: confirm scope, find largest files and regenerable waste, and produce a concise report.
- [dead-code-detection-prompt.md](dead-code-detection-prompt.md) - find dead code with proof: tool output as candidates only, reference search recorded, dynamic use ruled out before deletion.
- [entrypoints-discovery-prompt.md](entrypoints-discovery-prompt.md) - discover runtime entrypoints: servers, CLIs, workers, scheduled jobs, environment/config requirements, connection mapping.
- [impact-analysis-prompt.md](impact-analysis-prompt.md) - evaluate change impact before applying: scope, affected paths, risk, verification plan, rollback criteria.
- [dependency-graph-prompt.md](dependency-graph-prompt.md) - build the internal dependency graph: Mermaid output, edges with file:line, cycle detection, layer violations, minimal decoupling fixes.

[← Back to README](../README.md#system--exploration)
