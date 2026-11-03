# Annotation design for FrameNet-el

## Recommended canonical representation

Use JSONL (UTF-8), **one frame-target annotation per line**, with stable identifiers and offsets. This supports multiple target frames per sentence, discontinuous arguments (future `spans` arrays), and separate annotation layers. Keep the original sentence unmodified.

### Required layers

1. `target`: lexical unit realization and its start/end offsets.
2. `frame_id` and `lu`: evoked frame and lexicographic entry.
3. `frame_elements`: semantic role name, start/end offsets and surface text.
4. `provenance`: corpus source, rights, document ID, annotator and adjudication status (recommended).

### Optional layers for compatibility

- `gf`: grammatical function, e.g. Ext/Obj/Dep where appropriate to the annotation scheme.
- `pt`: phrase type, e.g. NP/PP/VP; define inventory explicitly.
- `null_instantiation`: FE omission types, e.g. DNI/INI/CNI, only when applicable and documented.
- `annotators`, `review_status`, `confidence`, `frame_version`.

Offsets are zero-based and **end-exclusive**, counted in Unicode code points (Python string indexing), not bytes. For example, `text[start:end]` must equal the stored surface string. Store discontiguous FE spans as an array of segments in a future schema revision; do not silently flatten them.

### Annotation example

`examples/annotation_example.json` contains a **constructed demonstration**, not a corpus sentence. Its FE labels are illustrative and have not been checked against the current live FrameNet-el frame definition.

### Recommended pipeline

1. Collect Greek sentences with a documented reuse license.
2. Identify lexical targets and assign an FN-el frame.
3. Annotate FE spans and FE types according to the frame definition.
4. Add GF/PT layers if needed; record omitted FEs with null-instantiation codes.
5. Double-annotate a subset, adjudicate disagreements, preserve revision history.
6. Validate offsets, frame/LU references and FE membership; export JSONL.

### Tooling and interchange

- **INCEpTION**: useful for multi-layer span annotation and adjudication; plan a conversion layer.
- **WebAnno TSV**: practical interchange for span-based annotations, but may not preserve every FrameNet-specific distinction without custom mapping.
- **Berkeley FrameNet XML**: valuable for interoperability, especially target/FE/GF/PT annotation sets; requires an explicit, tested converter.
- **CoNLL-U**: not sufficient as the canonical semantic-frame annotation format on its own; can be a supplementary syntactic layer.
