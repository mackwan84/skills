# Planning review

Read the complete relevant baseline, spec and task descriptions when available. A decision may cover multiple capabilities. Map the obligations before reading how the plan paraphrases them.

## Specification

- Locate the chosen approach, responsibilities, data ownership and exclusions wherever stated. Check that proposed options have not silently become approved work.
- Look for lost qualifiers, especially offline behavior, compatibility, scope and which existing component owns a capability. Equivalent wording is sufficient.
- Check that the spec describes observable outcomes separately from implementation constraints. A functional test can pass even when an unapproved replacement was used.

## Tickets

For each affected slice, inspect exactly what an isolated implementer can read, including any precise, accessible linked decision. A generic instruction to follow the architecture is insufficient if the governing choice cannot be recovered.

- Identify missing obligations, incompatible provider choices and tasks that recreate capabilities already assigned to a dependency.
- Verify coverage across affected tickets. Do not require every decision on every ticket. Distinguish the case of a complete plan missing a required task from a partial export of the tracker.
- Report the smallest clarification that would unblock a correct implementation. Preserve the approved division of responsibilities.

If D1 delegates pagination to the report engine, a plan to write a second paginator conflicts even if both plans produce identical PDFs. If only the ticket is missing D1, fix that handoff without reopening the approved design.
