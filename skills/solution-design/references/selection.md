# Compare complete routes

Start with a realistic baseline. For existing systems, include keeping or simplifying the current implementation. For new work, consider whether a smaller scope still delivers the agreed outcome.

1. Eliminate routes that demonstrably violate hard constraints. A missing fact remains unknown. Identify the evidence that would settle it.
2. Compare viable routes on the same user scenario. Use only dimensions that can change the choice, such as integration effort, runtime compatibility, operating burden, release cadence, data portability, licensing, upgrade path and cost of leaving.
3. Describe how the components work together. Identify the system of record, the extension points and the owner of each conversion. Look for hidden commitments such as a second service, duplicated state, a permanent fork or a new file format.
4. Recommend a route. Explain the most credible alternative, the cost accepted and the condition under which the alternative would win. Use measurements with comparable workloads. Leave unmeasured costs qualitative. Avoid arbitrary candidate quotas or scores.
5. Assign each capability to existing code, a platform feature, direct adoption, extension, composition, a maintained fork, custom work or deferral. Show why any proposed custom infrastructure earns its upkeep and what existing functionality it would replace.

If a single option meets all constraints, explain the decisive evidence briefly. If no route fits, identify the conflicting requirements and ask for the smallest user decision necessary.
