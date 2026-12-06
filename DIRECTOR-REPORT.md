# HCR-01 Director report

This preserves the HCR-01 disposition at recovery close. [HCR-02 publication and reader entry](README.md).

**Processed all six source recordings. Transcript recovery remains partial.** The 71m03.75s source survives unchanged in its original ZIP. This archive preserves the machine reconstruction, exact source and frame identifiers, checked readings and repository cross-references as separate evidence. No recovered historical prompts were executed.

## Scope and preservation

- Source ZIP SHA-256 `cc122f9492754470398e591970e835619493733f38cb88e72b4091e34dabd9a4`. Each of the six extracted copies matches its source hash and original ZIP member checks. [Intake manifest](SOURCE-MANIFEST.json) · [Source integrity](18-Recovery-Quality/PUBLICATION-PROVENANCE.json)
- Original working checkout `feature/f1-flow-silt-circuit` at `d7517ee78361bed2c50dc726472b9a2aa099331a` remains clean with the same index hash. Named branch, tag and remote-tracking refs were equal at comparison. CONNECTION-61 remains `26e8cda5e8237252a822cba271849076252da1da`. The comparison recorded app checkpoint and stash refs outside the protected namespaces. Internal identifiers stay with the original local evidence. The HCR workflow issued no Git writes, pruning, commits or pushes. [Preservation evidence](18-Recovery-Quality/PUBLICATION-PROVENANCE.json)
- Local archive the local HCR-01 archive. Scratch the private recovery workspace holds 2.77 GB including the 1.27 GB byte-exact source copies, cached local tools, raw crop frames and resumable evidence. The original ZIP is a further 1.21 GB. The knowledge pack measured about 24.8 MB before the final report and index digest.

## Coverage

| Source | Duration (s) | Retained | Windows text | Tesseract supplement | Linked text frames |
|---|---:|---:|---:|---:|---:|
| V01 | 692.67 | 157 | 155 | 12 | 131 |
| V02 | 618.63 | 129 | 129 | 14 | 106 |
| V03 | 653.16 | 209 | 209 | 14 | 177 |
| V04 | 1001.36 | 541 | 541 | 13 | 483 |
| V05 | 660.82 | 299 | 299 | 14 | 270 |
| V06 | 637.11 | 377 | 377 | 14 | 322 |

Decoded 12,792 frames at 3 fps. The Windows engine found text in 1,710/1,712 selected crops (99.9%). The assembler linked 1,489/1,710 readable crops to corresponding text (87.1%), and emitted 27,005 assembled line records, 1,621 provisional blocks and 220 missing-continuity markers. There are 41 checked source crops and three visually verified adjacent recording joins. Frame OCR coverage and continuity are measured estimates. True word and message recall cannot be estimated from screen sampling and collapsed content. The unique complete message count is undetermined. 10 distinct Director approvals were visually identified with varying transcript completeness. [Transcript](01-Original-Transcripts/INDEX.md) · [Joins](02-Chronological-History/RECONSTRUCTION-ORDER.md) · [Quality assessment](18-Recovery-Quality/TRANSCRIPTION-LIMITATIONS.md)

The decoder stage total was 1046.71 s. Windows OCR recognition total was 1268.43 s. These stage measurements do not sum to end-to-end wall time. A pilot phrase comparison preserves how the engines handle small glyphs. [Processing receipt](18-Recovery-Quality/PROCESS-RECEIPT.json) · [Pilot phrase check](18-Recovery-Quality/PILOT-PHRASE-CHECK.json)

## Recovered decisions and design evidence

- The v7 and v8 user bubbles document isolated IN06 admission, specifically divided mechanical responsibility and frozen interval/error bounds, including 12.5 ms and a minimum 50 ms v8 observation. The v14–v18 decisions continue separating environmental placement from calibrated energy and preserving failures and restrictions. v18 was expressly scoped to separate candidates and evidence. [Authority register](03-Approved-Decisions/AUTHORITY-REGISTER.md)
- CX02 shows alignment going from 0.4491 to 0.4090 across the 0.42 threshold while steering was neutral. Intent lock was an opt-in trial. The proposed combined verb/Anchor grammar and audio vocabulary carry design provenance. Extracted data does not approve a remap. [CX02](01-Original-Transcripts/V03-VERIFIED-WITNESSES.md#v03-w01) · [Control record](05-Controller-Configurations/MAPPINGS-AND-ALTERNATIVES.md)
- FE-S01 reports open versus closed planar behavior with equal stock. FL-I02 separates accounted source/receiver output and capacity from operational reserve. AR-05 separates authority, source references, qualified evidence and open decisions. Act V retains three continuity paths and voluntary completion. [Physical/energy witness](01-Original-Transcripts/V03-VERIFIED-WITNESSES.md#v03-w02) · [Acts](09-Regions-and-Acts/INDEX.md)
- Gaps include startup scroll, two unconfirmed joins, collapsed approvals, unreadable mixed-case IDs and code, legacy controller alternatives, source-authority originals and downstream runtime/human qualification. No exact historical originals were recreated from interpretation. [Open register](15-Unresolved-and-Superseded/RECONCILIATION-REGISTER.md)

## FC03 handoff

The independently reviewed repository leads are PI02 directed release, PI03 accepted free-grain contact, FC03-P route-local interaction publications, FC03-C rejected launch/trace-gap evidence, v18 route-contract preflight and commissioned receiver metering. The history supplies a concrete replay criterion and an ownership boundary for each. FC03-I1 has shared route and telemetry source edges. FC03-P2 still needs mounted generality, custody and qualification for new physical or energy interactions. The original Windows build failure and successful retry stay separate. No gameplay tests were rerun during this historical recovery. [Repository evidence](12-Implementation-Cross-Reference/REPOSITORY-EVIDENCE.md) · [FC03 notes](16-FC03-Development-Relevance/DIRECTOR-NOTES.md)

## Publication proposal

Keep this recovery local pending review. With future explicit authorization, register a reviewed version under `docs/history/hcr-01/` on an isolated evidence branch of the private BLOB-DEVELOPMENT-ARCHIVE repository. Candidate publication should contain the dated Director report, selected authority/cross-reference items, release manifest and reviewed source citations. Keep raw video, screenshots with account content, local workspace paths, unreconciled OCR and session internals in restricted local storage. Require a case-by-case disclosure review before any excerpt, image or transcript leaves private local storage. No publication was performed.
