# Implementation and continued fit

Establish the requested revision and scope. For current work, include staged, unstaged and relevant new files. For a branch review, identify the comparison point and inspect the appropriate changes plus surrounding callers. Never assume a committed diff includes pending edits.

1. Trace the real entry point to the implementation serving the user. Verify configuration, package identity, selected version and active providers where relevant. A manifest entry alone is insufficient.
2. Compare actual ownership of each capability with the baseline. Distinguish a necessary adapter or test fixture from a second production implementation. Flag new commitments only when they conflict with an approved constraint or require an unresolved decision.
3. Separate behavior from mechanism. Inspect tests and existing results. Run only authorized, non-mutating checks or use an isolated copy when allowed. State whether evidence came from reading code, existing results or a check you ran.
4. Look for concrete changes to the assumptions that justified the choice, such as a failed compatibility check, a measured resource overrun or a permanent fork introduced to bridge a missing feature. Explain which original premise is affected and suggest the smallest experiment or decision needed.

Stay within solution-level scope. Leave general style, naming and unrelated code quality findings to the project's normal review. An implementation can faithfully follow a decision whose original premise now fails. Preserve that distinction in the report.
