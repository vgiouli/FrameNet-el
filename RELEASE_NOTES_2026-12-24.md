# FrameNet-el — 24 December 2026 snapshot

**Proposed release tag:** `v0.2.0-draft`

This update brings the machine-readable repository export into alignment with the public FrameNet-el frame inventory of 24 December 2026.

## Highlights

- 155 frames, 1,933 listed LU entries, 1,400 FEs (512 core, 888 non-core).
- 155 frame definitions and 1,282 supplied FE definitions are now represented in JSON; 118 missing FE definitions are explicitly null.
- 1,908 distinct LU–frame pairs, 1,731 distinct normalised LU forms, and a mean of 12.47 LU entries per frame.
- MWE labels: 115 NIDs, 38 LVCs, 36 VIDs and 2 CONJIDs; no legacy NMWE or VMWE labels remain.
- Published BFN references, relation descriptions, FE constraints and illustrative example strings are included with source provenance.
- Repeated LU forms and explicitly marked candidates are preserved, rather than silently deduplicated.
- A searchable LU index and a consistency validator accompany the data.

Compared with the 23 December snapshot, the inventory has 28 additional listed LU entries and 34 additional distinct LU–frame pairs, while the numbers of frames and FEs remain unchanged. The November draft export listed 108 frames and 1,479 LU–frame assignments; counting conventions differed, so the lexical totals should not be interpreted as a directly comparable number of senses.

## Review and compatibility

This is a published-page snapshot, not a fully adjudicated release. The published examples are not a new annotated corpus. Existing `data/annotations.jsonl` is intentionally untouched. The release tag, dataset creator attribution and third-party material rights should be confirmed by the maintainer before formal publication.
