# Deviations from the pre-registered plan

The paper claims a pre-registered design. This file is the index to the record that lets a reader
check that claim rather than take it on trust. The **full log, verbatim and untranslated** (it is
kept in the working language of the project), is at
[`../artifact/configs/deviations.md`](../artifact/configs/deviations.md); the supplementary PDF
reproduces it byte-for-byte alongside an English index.

Three kinds of entry appear there, and the distinction matters when reading the paper:

- **Corrections** — a defect the authors found in their own procedure and fixed. Each names the
  review round that found it. Several were found by independent review of an earlier release of this
  work, and two were defects in the validity gate itself.
- **Registrations** — something done after a design decision had already been made, recorded rather
  than backdated. The two arms of the second experiment that were dropped on pilot evidence are the
  clearest case.
- **Route decisions** — where an experiment was re-scoped rather than completed. The AppWorld
  portability attempt is recorded as a *negative result* with a stated boundary, not as a
  failed validation that has been quietly dropped.

## The convention that governs all of it

A superseded result is **kept beside its replacement**, never overwritten. Where a pre-fix number
appears in an analysis output, both the pre-fix and post-fix files ship. This is why
`results/summary/` contains both `b_validity_pre_r1fix.csv` and `b_validity_r1fix.csv` in the
archives, and why the paper reports the miss in the detector matrix rather than the cleaner summary
that would have hidden it.

## Model access channel

All model calls reported in the paper — the v1.0 main matrix, E1, E2, E3 and the translation of
the airline task instructions — were made through the Alibaba Cloud Bailian (Model Studio) API.
[`../artifact/configs/models.yaml`](../artifact/configs/models.yaml) also defines a `dmxapi`
channel. It was configured as a fallback in case the Bailian quota ran out and was not used for any
reported run. The file is kept byte-identical to the archived original, so the entry remains.

## The two entries to read first

If you read only two, read the ones where the pre-registered hypothesis was **contradicted**:

1. The component effects **do not add** — the pre-registered mechanism account predicted they would.
   The paper reports the disagreement rather than reconstructing a story that fits both, and states
   the power at which that contrast is decididable (17 %).
2. The detector set is **not** blind-spot-free. The full suite misses one combination on all three
   targets, and the paper says so in §4.1 rather than reporting the class-level summary that conceals
   it.

## Post-freeze correction: alias table path (2026-12-20)

Two scripts in the public repository resolved the pre-registered alias table as
`data/output_aliases.json` — the path it has in the frozen working tree. In this repository the
table sits at `artifact/configs/output_aliases.json`, so the lookup missed and `load_aliases()`
returned an empty map instead of failing. `artifact/harness/scoring.py` and
`artifact/analysis/scripts/scorer_variants.py` now look under `data/` first and `configs/` second,
and raise `FileNotFoundError` if neither exists rather than scoring with an empty table.

This is a packaging defect, not a change to any result: the language study that used the alias
table is not part of the paper submitted to Software Quality Journal. `manifests/provenance.json`
records the new hashes of the two files under `corrections`; the hashes of the files as archived
in `v1.0` remain the ones on the `v1.0.0` tag.
