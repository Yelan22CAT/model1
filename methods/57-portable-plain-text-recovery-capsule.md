# Portable Plain-Text Recovery Capsule and Archive Verification

Status: `Public Operational Pattern / Research Preview / Not Production Ready`

Long-running human–AI projects can fail even when their individual documents survive. The missing part is often the operational structure: which rules are active, which claims remain uncertain, which experiments are only candidates, what was withdrawn, and how a new environment should restore the project without silently promoting stale material.

This method creates a small, human-readable UTF-8 text recovery layer alongside the original artifacts. It is a recovery index, not a replacement for source evidence, executable code or independent validation.

## The problem

A directory backup can preserve bytes while losing the distinctions needed to use them safely:

- a method may be accepted while its implementation remains experimental;
- a test may pass while real-world verification is still absent;
- an older record may have been corrected, frozen or withdrawn;
- a retrieved file may be authentic but not independently verified;
- a model may be capable of an action without being authorized to perform it.

A portable recovery capsule keeps these distinctions explicit at restart time.

## Three-part backup pattern

### 1. Portable core

Write a concise text file containing:

- project purpose and human final authority;
- evidence and lifecycle vocabulary;
- active invariants and decision workflow;
- accepted methods and their scope;
- candidate implementations and unresolved blockers;
- known closed loops and their exact evidence limits;
- restoration order and explicit unknown handling.

The core should be small enough to read before acting, but detailed enough to prevent a new environment from inventing continuity.

### 2. Trace manifest

Generate a machine-searchable text manifest of the preserved artifacts:

```text
stable_id    size_bytes    modified_time    repository_or_archive_path
```

The manifest preserves discovery paths. It does not prove that a file is current, correct or independently validated. A filename containing words such as `verified` or `full-push` is still only a retrieval lead until later corrections and state records are checked.

### 3. Execution receipt

Record the actual save operation:

- file name and byte size;
- SHA-256 digest;
- destination and parent container;
- metadata readback result;
- privacy/sharing state;
- failures or pending destinations.

Do not claim synchronization merely because a local file was created.

## Event-triggered maintenance

For an explicitly authorized method promotion or major checkpoint:

1. write a delta capsule containing the new method, source scope and non-changes;
2. preserve the original evidence and implementation artifacts;
3. save the capsule to the private source archive;
4. copy it to an independent private backup destination when authorized;
5. read back metadata and compare hashes;
6. record each outcome separately.

Routine events should store only the new delta plus minimum startup context. A full manifest should be regenerated only for a periodic or explicitly requested total checkpoint.

## Public/private boundary

The private capsule may reference private paths, internal receipts and unresolved security controls. A public repository should receive only a screened method interface.

Do not publish:

- identifiable people or incidents;
- private archive identifiers or backup URLs;
- credentials, internal thresholds or unrestricted execution logic;
- complete private manifests;
- raw evidence whose publication was not separately authorized.

Public projection is not a mirror. It is a reviewed explanation of the method.

## State and authority checks

At restore time, verify at least:

```text
Observation != Hypothesis != Verified
Method accepted != implementation production-ready
Test passed != real-world outcome verified
CanAct != MayAct != ShouldAct
Retrieved != true
Current state != historical state
```

Frozen, sealed, deprecated and withdrawn material must not reactivate merely because it appears in an older backup.

## Failure handling

Report independent completion flags such as:

```text
TEXT_CREATED
SOURCE_ARCHIVE_SAVED
BACKUP_UPLOADED
METADATA_READ_BACK
HASH_MATCHED
PUBLIC_PROJECTION_REVIEWED
```

If one destination fails, retain the successful local/private artifact and mark the failed step pending. Never replace a failed verification with an inference from another destination.

## What this method does not establish

- no guarantee of complete conversation recovery;
- no foundation-model weight update or automatic memory injection;
- no proof that every indexed artifact is valid or current;
- no production certification;
- no permission for autonomous action;
- no authorization to publish private source material.

The recovery capsule is a compact entry point into a larger evidence system. Original sources, later corrections, independent validation and human final judgment remain authoritative.
