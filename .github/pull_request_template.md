## Summary
<!-- What changed and why, in a few lines. -->

Closes #
<!-- or: Small change, no ticket -->

## Evidence
<!-- Output from running something. Reasoning is not evidence. -->

## Merge danger
**Door:** Two-way | One-way
<!-- Two-way: reverting and delivering again restores everything. One-way: anything else. Keep one. -->

**Blast radius:** Isolated | Service | Cross-service | Platform-wide | Fleet | Installed clients
<!-- The widest group that is hit if this is wrong, from one screen to software already installed elsewhere. Keep one. Add the reason, and any downtime over 3 minutes. -->

**Revert cannot restore:** nothing | ...
<!-- What stays changed after a revert: deleted data, a removed API field, a sent message, a published release. -->
