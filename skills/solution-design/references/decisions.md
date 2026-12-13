# Decision handoff

Keep the confirmed baseline distinguishable from the recommendation. A reviewer should be able to tell what was agreed, by whom or from which authority, before looking at implementation.

For a choice spanning tickets, assign short stable IDs if useful. Keep the meaning intact without the IDs. For each decision give its status and source, scope, provider or approach, custom responsibilities, exclusions and verification method. Link supporting evidence when it matters. Keep unresolved choices separate.

## Where decisions go

- Keep small choices in the conversation. Save a research note only if the investigation has independent future value, such as expensive comparison results, reproducible measurements or unfinished work crossing sessions.
- Propose an architecture decision record only when the decision is costly to reverse, surprising without context **and** the result of a real trade-off. A deliberate decision to avoid a framework can qualify. Follow the project's existing ADR process.
- Carry every implementation constraint into the spec and the affected tickets regardless of whether a note or ADR exists. A cross-session review of the spec itself needs an independent original. Reuse an approved record or a retrievable conversation. If neither is durable, offer a compact baseline for the user to retain.
- Respect write scope. When authorized to persist, follow the project's conventions and link to existing records. When working read-only, return the text inline and explain how to supply it to a future reviewer. Never represent a proposed note as saved.

## With Matt Pocock's workflow

Prepare text ready for the next user-invoked step. Use the spec's **Implementation Decisions** for provider choices and responsibilities, **Testing Decisions** for observable outcomes, **Out of Scope** for exclusions and **Further Notes** for evidence and uncertainties.

For each affected vertical slice, give a concise clause for **What to build** and an independently checkable acceptance condition. Include enough context for an isolated implementer. Keep library choices as design constraints checked by review. Test behavior through the public interface. Avoid binding the spec to temporary source paths.

Example for an approved export decision, D1

- Implementation Decisions — the existing report engine handles pagination. Billing supplies invoice fields.
- Testing Decisions — the last line and total appear exactly once across a page break.
- Out of Scope — a second pagination engine.
- Export ticket — render invoice lines with the report engine. Verify the final line and total on a multi-page invoice.

The user can continue to a spec, directly to a small task, or to a separate review. No downstream action is implied by the handoff.
