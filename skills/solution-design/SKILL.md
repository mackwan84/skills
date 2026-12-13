---
name: solution-design
description: "On explicit request for solution-design, compare existing solutions, decide what to reuse or build, and prepare a technical decision for the project."
license: MIT
---

# Solution Design

Run when the user selects this skill or explicitly asks to use it. If the client only suggested it based on the topic, leave it inactive. Resolve supporting files relative to this SKILL.md. Use the available project, research and verification tools within the user's permissions. When access is limited, state which conclusions remain unverified.

Answer in the user's language. Start from the outcome the user needs. Finish with a recommendation the user can challenge and a precise account of which work remains for the team.

## Establish the decision

Read the current conversation, applicable project instructions, relevant glossary, accepted decisions, specs, manifests, lockfiles and the affected call paths. Use only what bears on this choice. For a new project, work from the brief. For a reassessment, identify what changed and compare keeping the current solution against replacing it, including migration effort.

- Separate hard requirements from preferences, examples and assumptions. Preserve the source of every constraint that eliminates an option.
- Carry forward settled choices. Investigate facts yourself. Ask one plain-language question at a time only when the answer could change the choice. Explain the practical trade-off and wait for the answer before deciding that branch.
- If a material choice remains open, label recommendations as proposals. Only explicit approval or an authoritative existing decision establishes acceptance. Observe project approval rules.

## Find the smallest adequate solution

1. List the capabilities that drive the decision. Check existing code, installed dependencies and platform features first. If an existing capability demonstrably covers a small request, cite the evidence and stop the search.
2. For a new system, substantial capability or uncertain ecosystem, use [Ecosystem](references/ecosystem.md). Explore complete products and reference implementations before choosing individual components. Respect a user-limited shortlist.
3. When plausible routes differ, apply [Selection](references/selection.md). Compare end-to-end approaches on the same requirements. Identify who owns each integration and each piece of custom work.
4. If a factual uncertainty could reverse the result, use [Validation](references/validation.md). Revisit any conclusion contradicted by the evidence.

Stop when further research is unlikely to change the choice. Return an unresolved decision with the smallest discriminating check if evidence is missing. Keep research separate from implementation. Do not install project dependencies, change production code, publish issues or start the next workflow stage as part of selection.

## Hand off

Follow [Decision handoff](references/decisions.md). Lead with the recommended route and the strongest reason to reject it. For every material capability, state the provider, custom work, exclusions and observable checks. Distinguish confirmed decisions, proposals and unverified claims. For a small choice, a few lines suffice.

This skill works alone. It hands decisions to the user's existing workflow through ordinary text and links. It needs no plugins, shared state or automatic follow-up.
