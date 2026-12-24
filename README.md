# FrameNet-el

FrameNet-el is a developing frame-semantic lexical resource for Modern Greek, inspired by Berkeley FrameNet and developed within the Global FrameNet initiative. It describes lexical units and the semantic frames they evoke, together with frame definitions, frame elements (semantic roles), frame relations and illustrative examples.

The machine-readable data in this repository are an export of the publicly available FrameNet-el resource.

- **Resource website:** [FrameNet-el](https://sites.google.com/view/framenet-el/home)
- **Frame index:** [Frame Index](https://sites.google.com/view/framenet-el/data/frame-index)
- **Lexical unit index:** [LU Index](https://sites.google.com/view/framenet-el/data/lu-index)
- **Data snapshot:** 24 December 2026
- **Proposed release tag:** `v0.2.0-draft` (subject to maintainer confirmation)
- **License:** CC BY 4.0, subject to third-party rights and attribution

## Coverage

| Metric | Count |
| --- | ---: |
| Semantic frames | 155 |
| Frame definitions | 155 |
| Listed lexical unit (LU) entries | 1,933 |
| Distinct normalised LU–frame pairs | 1,908 |
| Distinct normalised lexical forms (lemma–type) | 1,731 |
| Mean LU entries per frame | 12.47 |
| Frame elements (FEs) | 1,400 |
| Core FEs | 512 |
| Non-core FEs (including 3 explicitly extra-thematic FEs) | 888 |
| FEs with a published definition | 1,282 |
| FEs without a supplied definition | 118 |
| Explicitly marked candidate LU entries | 5 |

The count of LU entries includes separate published records for homographic forms in the same frame (e.g. distinct genders or senses). It is not a count of independently verified sense identifiers. Distinct-pair and form counts additionally treat spaces and underscores as equivalent, apply Unicode NFC and case folding, and treat `a` and `adj` as equivalent. Source forms and tags remain unchanged. Candidate entries are included in the counts and identified by a status field.

### Lexical units by part of speech and MWE type

| Tag | Description | Entries |
| --- | --- | ---: |
| `v` | Verb | 895 |
| `n` | Noun | 708 |
| `a` / `adj` | Adjective | 120 (108 + 12) |
| `nid` | Nominal idiom | 115 |
| `lvc` | Light verb construction | 38 |
| `vid` | Verbal idiom | 36 |
| `adv` | Adverb | 18 |
| `conjid` | Conjunction idiom | 2 |
| `conj` | Conjunction | 1 |
| **Total** | | **1,933** |

The 191 explicitly categorised multiword entries (NID, LVC, VID and CONJID) constitute 9.88% of all listed entries. These labels reflect the resource's published inventory; the NID, LVC and VID terminology follows PARSEME conventions. No legacy `vmwe` or `nmwe` tags remain in the snapshot.

## Repository data

| File | Contents |
| --- | --- |
| [`data/frames.json`](data/frames.json) | All 155 frame entries, including definitions, nested LUs and FEs, published BFN references, relations, example strings, notes and source version text |
| [`data/lexical_units.json`](data/lexical_units.json) | Flat lexical inventory (1,933 records) |
| [`data/frame_elements.json`](data/frame_elements.json) | Flat FE inventory (1,400 records), including source text and core-type labels |
| [`data/lus_source.csv`](data/lus_source.csv) | Tabular LU inventory in UTF-8 |
| [`data/frame_elements.csv`](data/frame_elements.csv) | Tabular FE inventory in UTF-8 |
| [`data/frame_status.csv`](data/frame_status.csv) | Per-frame extraction and coverage statistics |
| [`data/metadata.json`](data/metadata.json) | Snapshot date, source, release metadata, coverage and limitations |
| [`data/editorial_audit.csv`](data/editorial_audit.csv) | Remaining repeated forms and review items |
| [`docs/lu-index.html`](docs/lu-index.html) | Standalone, searchable lexical unit index |
| [`scripts/validate.py`](scripts/validate.py) | Consistency and optional annotation-span validation |
| [`examples/annotation_example.json`](examples/annotation_example.json) | A constructed, illustrative example; not a corpus gold annotation |
| [`RELEASE_NOTES_2026-12-24.md`](RELEASE_NOTES_2026-12-24.md) | Release notes for this snapshot |

The previous annotation schema, guidelines and any existing `data/annotations.jsonl` should be retained separately. This data update does not replace the annotated corpus.

### Data model

- **Frames:** `id`, `name`, `published_name`, `definition`, `source_url`, nested `lexical_units` and `frame_elements`, `bfn_reference`, `relations`, `examples`, `notes` and extraction status fields. IDs continue to use frame names from the earlier export. The current published spelling `Judgement_direct_address` is exposed in `published_name`; the machine-readable ID is `Judgment_direct_address`, consistent with the updated LU index and BFN spelling.
- **LUs:** `frame_id`, `lu`, `lemma`, `pos`, `source_url`, `status`, `source_lu`, `occurrence_in_frame` and `occurrences_of_form_in_frame`. Occurrence numbers disambiguate rows within this snapshot, not senses or genders; they are not permanent LU IDs.
- **FEs:** `frame_id`, `name`, `core_type`, `definition`, `published_name`, `published_core_type`, `core_type_detail`, `constraint_text`, `definition_status`, `source_text`, `source_url`. Explicit *requires/excludes* notation is separated from the FE label and preserved in the source field. For aggregate statistics, explicitly extra-thematic FEs are counted in the non-core total while their more specific classification is retained. A null FE definition means that the published page supplies no definition.
- **Frame relations and BFN alignment:** Published relation descriptions and reference strings are preserved. They are **not** asserted to be validated typed graph edges or independently established interlingual equivalences. Missing or template references are represented as absent.
- **Examples:** Published example strings, including informal FE markup when present, are retained as illustrative source material. They are neither a new offset-annotated corpus nor independent gold annotations. Page provenance is retained; individual example rights and provenance should be reviewed before redistribution.

## Use and validation

The JSON files are UTF-8. For example, to retrieve the lexical units and semantic roles of a frame:

```python
import json

with open("data/frames.json", encoding="utf-8") as f:
    frames = {frame["id"]: frame for frame in json.load(f)}

frame = frames["Behind_the_scenes"]
print(frame["definition"])
print([lu["name"] for lu in frame["lexical_units"]])
print([(fe["name"], fe["core_type"]) for fe in frame["frame_elements"]])
```

From the repository root:

```bash
python scripts/validate.py .
```

The validator checks cross-file references, counts, LU occurrence numbering, FE inventory consistency, and CSV–JSON consistency. If `data/annotations.jsonl` exists, it also checks frame, LU and FE references and 0-based, end-exclusive Unicode character spans. Existing annotations are never changed by the script. Legacy annotation references may require separate editorial migration. The old enrichment script is not required for this export and should not be run over the new data unless reviewed first.

## Status and limitations

This is a machine-readable snapshot of editorially developing public pages, not an independently adjudicated complete FrameNet release. Five explicitly marked LU candidates are retained and labelled. The resource lists 1,400 FEs, 118 of which do not yet have a published definition. Some repeated forms need editorial review; some intentionally encode different senses or gender. No persistent sense IDs, verified valency patterns, typed inter-frame graph or newly validated sentence annotations are claimed in this release.

## License and attribution

FrameNet-el is made available under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license to the extent that the resource's rights holder can grant those rights. See the [license deed](https://creativecommons.org/licenses/by/4.0/) and [legal code](https://creativecommons.org/licenses/by/4.0/legalcode). Retain the repository's `LICENSE` and `LICENSE-NOTICE.md`. A redistribution should credit FrameNet-el, link to the license, identify modifications, and respect applicable third-party rights, including those in adapted Berkeley FrameNet material and corpus examples.

## How to cite

Please cite the specific FrameNet-el dataset snapshot or release and the relevant scholarly publication(s). Final dataset creator metadata, release tag and any DOI remain subject to maintainer confirmation.

1. Giouli, V., Pilitsidou, V., & Christopoulos, H. (2020). **Greek within the Global FrameNet Initiative: Challenges and Conclusions so Far.** *Proceedings of the International FrameNet Workshop 2020: Towards a Global, Multilingual FrameNet*, 48–55. https://aclanthology.org/2020.framenet-1.7/
2. Pilitsidou, V., & Giouli, V. (2021). **Frame semantics in the specialized domain of finance: Building a termbase to aid translation.** *Proceedings of the XIX EURALEX International Congress (EURALEX XIX).* [Proceedings PDF](https://www.researchgate.net/profile/Zoe-Gavriilidou/publication/346085030_XIX_Euralex_Proceedings_Lexicography_for_Inclusion/links/5fbab6b3a6fdcc6cc65c70a7/XIX-Euralex-Proceedings-Lexicography-for-Inclusion.pdf#page=265).
3. Giouli, V., Pilitsidou, V., & Christopoulos, H. (2024). **A FrameNet approach to deep semantics for MWEs.** In *Multiword Expressions in Lexical Resources: Linguistic, Lexicographic, and Computational Perspectives*, 147–168. [Open-access book PDF](https://library.oapen.org/bitstream/handle/20.500.12657/93377/1/external_content.pdf#page=163).

The bibliographic information follows the preceding repository package; verify publication metadata and official dataset credits before a formally tagged release.
