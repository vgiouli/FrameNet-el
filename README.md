# FrameNet-el — lexical and frame-semantic data (draft release)

FrameNet-el is a developing frame-semantic lexical resource for Modern Greek. This repository is a **draft machine-readable export** from its public Google Sites frame index, not yet a complete FrameNet-style release.

**Source:** https://sites.google.com/view/framenet-el/data/frame-index  
**Extraction snapshot:** 2026-11-03  
**Release tag proposed:** `v0.1.0-draft` (not yet officially assigned)

## Contents and coverage

| Metric | Count | Meaning |
|---|---:|---|
| Frames with extracted LUs | 108 | Excludes `Copy of Frame`, an apparent template requiring editorial confirmation |
| LU–frame assignments | 1,479 | One lexical unit string linked to one frame |
| Distinct LU strings | 1,342 | Not the number of distinct senses |
| Mean assignments/frame | 13.69 | 1,479 / 108 |
| Frame definitions | Not yet extracted | `null` denotes missing extraction, not absent definition |
| Frame elements | Not yet extracted | Empty arrays denote pending extraction, **not zero FEs** |
| Annotated corpus examples | Not supplied | Example in `examples/` is constructed and not part of the dataset |

**Important:** A lemma can evoke multiple frames. Do not deduplicate LU–frame assignments based on the LU string. LU IDs and sense IDs are not yet assigned.

## Files

```text
frameNet-el-release/
├── README.md
├── CITATION.cff
├── LICENSE
├── LICENSE-NOTICE.md
├── data/
│   ├── metadata.json
│   ├── frames.json
│   ├── lexical_units.json
│   ├── frame_elements.json
│   ├── annotations.jsonl
│   ├── frame_status.csv
│   └── lus_source.csv
├── examples/
│   └── annotation_example.json
├── schemas/
│   └── annotation.schema.json
├── scripts/
│   ├── enrich_from_site.py
│   └── validate.py
└── docs/
    └── ANNOTATION_GUIDELINES.md
```

### Data model

- `frames.json`: `id`, `name`, `definition`, `source_url`, `lexical_units`, `frame_elements`, `relations`, extraction-status fields.
- `lexical_units.json`: one record per LU–frame assignment, with `frame_id`, `lu`, `lemma`, `pos`, `source_url`.
- `frame_elements.json`: reserved for **reviewed** FE records with `frame_id`, `name`, `core_type`, `definition`. Initially empty because the supplied exports contain no FE data.
- `annotations.jsonl`: one JSON object per sentence/frame-target annotation. Initially empty.
- `data/frame_element_candidates.json` (generated later): raw FE section text for human review; not authoritative FE records.

## Re-extracting frame definitions and frame elements

The supplied CSV files contain LU assignments, but **not frame definitions or FE inventories**. The extraction script below attempts to retrieve those sections from the public pages; it has not been verified against the live site in this environment. Run it in Google Colab or on a computer with internet access:

```bash
pip install requests beautifulsoup4
python scripts/enrich_from_site.py --root . --limit 5
```

Inspect `data/enrichment_qa.json` and `data/frame_element_candidates.json`. Review each definition and FE name/type/description against its source page. Then run without `--limit` to attempt all pages. **Do not interpret raw FE text candidates as validated FEs.** Google Sites page structure may require adjustments to the parser.

## Sentence annotation format

The canonical draft representation is **UTF-8 JSON Lines**, one record per target-frame instance, with:

- sentence text, stable annotation ID, frame ID, LU;
- target span and FE spans using **0-based, end-exclusive Unicode character offsets**;
- optional GF (grammatical function), PT (phrase type), null-instantiation and provenance layers.

See `docs/ANNOTATION_GUIDELINES.md` and `examples/annotation_example.json`. A sentence containing two frame targets can appear as two annotation records, linked by a shared sentence ID in future releases. Span-based JSON is convenient for Greek text and round-trip conversion. A future converter can provide Berkeley FrameNet XML and/or WebAnno TSV; compatibility is not claimed yet.

## Validation

```bash
python scripts/validate.py .
```

## Publication checklist

- [ ] Verify all 108 frame pages and confirm whether `Copy of Frame` is a template.
- [ ] Extract and manually verify definitions and FEs (including Core/Peripheral/Extra-thematic status).
- [ ] Add relation types, target frame IDs, and version fields if available.
- [ ] Check LU/POS normalization and sense identity policy.
- [ ] Add authentic, licensed and reviewed annotated sentences.
- [x] Specify CC BY 4.0 as the intended resource license.
- [ ] Confirm rights in third-party material and complete citation metadata.
- [ ] Tag a release only after editorial QA.

## Rights and citation

**License: Creative Commons Attribution 4.0 International (CC BY 4.0).** See [`LICENSE`](LICENSE), [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md), and https://creativecommons.org/licenses/by/4.0/. Attribution is required. Confirm ownership and reuse rights for definitions, annotations and imported FrameNet-derived content before public distribution; the stated license cannot override third-party rights.


## How to cite FrameNet-el

Please cite the specific dataset release used (including its version and permanent DOI once assigned) **and** the relevant scholarly publication(s) below. The draft `CITATION.cff` contains dataset metadata only; dataset creators and a permanent identifier must be confirmed before the public release.

1. Giouli, V., Pilitsidou, V., & Christopoulos, H. (2020). **Greek within the Global FrameNet Initiative: Challenges and Conclusions so Far.** *Proceedings of the International FrameNet Workshop 2020: Towards a Global, Multilingual FrameNet*, 48–55. https://aclanthology.org/2020.framenet-1.7/
2. Pilitsidou, V., & Giouli, V. (2021). **Frame semantics in the specialized domain of finance: Building a termbase to aid translation.** *Proceedings of the XIX EURALEX International Congress (EURALEX XIX).* [Proceedings PDF](https://www.researchgate.net/profile/Zoe-Gavriilidou/publication/346085030_XIX_Euralex_Proceedings_Lexicography_for_Inclusion/links/5fbab6b3a6fdcc6cc65c70a7/XIX-Euralex-Proceedings-Lexicography-for-Inclusion.pdf#page=265).
3. Giouli, V., Pilitsidou, V., & Christopoulos, H. (2024). **A FrameNet approach to deep semantics for MWEs.** In *Multiword Expressions in Lexical Resources: Linguistic, Lexicographic, and Computational Perspectives*, 147–168. [Open-access book PDF](https://library.oapen.org/bitstream/handle/20.500.12657/93377/1/external_content.pdf#page=163).

*Bibliographic metadata above is based on the references provided by the resource maintainer; verify final proceedings details, spelling, and publication metadata before public release.*
