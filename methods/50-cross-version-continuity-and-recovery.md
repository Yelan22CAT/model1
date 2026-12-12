# 50 — Cross-version continuity and recovery

A team changes assistants mid-project. The new session finds an old “pending” review and overlooks a later approval. How can the team resume without repeating the review or extending approval to a different release?

## Recovery procedure

1. Keep a stable entry point with links to a dated checkpoint, handoff, decision log and source index. Record who made each decision, its scope and what it supersedes.
2. Follow the parent chain and check for later corrections. A file title locates evidence. Read the decision itself before using it. Preserve independent branches when the evidence conflicts.
3. Check identity, definitions, permissions and withdrawn decisions against their governing records. Keep missing fields unknown. Never infer authority from a similar name or a newer timestamp.
4. Resume only the verified scope. Report gaps that change the decision. Refer unresolved conflicts to the human owner.
5. Append a checkpoint and verify it by reopening the saved copy. Preserve the previous checkpoint for rollback.

## Acceptance examples

| Input | Expected result |
| --- | --- |
| Pending review followed by explicit approval for release A | A is approved within scope. Release B stays pending. |
| The same alias refers to two records | Keep them separate until a unique identifier resolves the match. |
| An old summary repeats a withdrawn conclusion | Keep the withdrawal in force. |
| A checkpoint points to a missing source | Report the missing field and continue unrelated work. |

Test assisted recovery separately from a fresh session with no hints. Record which sources were actually read. An index count cannot establish complete historical coverage.

[Methods index](README.md)
