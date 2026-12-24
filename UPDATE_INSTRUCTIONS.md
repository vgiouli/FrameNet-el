# Applying this update

1. Extract the ZIP into a temporary directory.
2. Copy the contained paths into the root of your existing FrameNet-el Git checkout, replacing the matching machine-readable data and documentation files. Review any local custom README or citation changes first. Keep your existing `.git`, `LICENSE`, `LICENSE-NOTICE.md`, `data/annotations.jsonl`, annotation guidelines/schema and other unrelated files.
3. Review the new README, release notes, citation creator field, release tag and rights in adapted source/example material. `v0.2.0-draft` is a proposed version, not an officially assigned one. This package intentionally does not contain an empty annotations.jsonl that could overwrite a real corpus.
4. From the repository root run `python scripts/validate.py .`. If existing corpus annotations refer to legacy labels or forms, review those errors; the script never edits annotations.
5. Inspect `git status` and `git diff` and stage the intended update. Suggested commit message: `Update FrameNet-el inventory and frame-element data (2026-12-24)`.
6. Push the commit. If desired, create a GitHub Release from the confirmed tag and paste the release notes. You can omit this instruction file from the commit.

The package follows the previous November export structure, not an inspected live GitHub checkout. No GitHub commit or tag is created automatically.
