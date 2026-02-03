# FrameNet-EL (Beta)

**FrameNet-EL** is an initial, experimental dataset of semantic frames for the Greek language, inspired by the **Berkeley FrameNet** project.

The goal of FrameNet-EL is to provide:
- core semantic frames,
- their Frame Elements,
- and associated Lexical Units (LUs),
in a **clean, structured, machine-readable JSON format**.

This release constitutes the **first public version** of the resource.

---

## Contents

This release includes two main data files:

### 1. Frames file (`frames.json`)
For each semantic frame, the following information is provided:

- `id`: unique identifier
- `frame`: frame name
- `slug`: URL-friendly identifier
- `definition`: textual definition of the frame
- `frame_elements`: list of Frame Elements, each with:
  - `name`
  - `type` (`Core` / `Non-core`)
  - `desc`
- `lexical_units`: list of Lexical Units in `lemma.pos` format
- `examples`: usage examples (where available)
- `version`: version information (where available)

### 2. Lexical Units file (`LUs.json`)
A flat list of all Lexical Units appearing in the frames.

Each LU entry contains:
- `id`: unique identifier
- `name`: LU form as it appears in the frame (e.g. `αφήνω.v`)
- `lemma`: lemma (e.g. `αφήνω`)
- `pos`: part of speech (e.g. `v`, `n`, `adj`)
- `frame`: name of the frame in which the LU appears

---

## Statistics (v0.2)

- Language: Greek (`el`)
- Number of Frames: **90**
- Number of Lexical Units: **2517**
- Data format: JSON
- Status: **beta / experimental**

---

## Data Origin

The data were derived from:
- curated FrameNet-EL content published via Google Sites,
- HTML extraction and parsing,
- manual and automated cleaning,
- frame and LU deduplication,
- identifier normalization.

This dataset is **not** an official translation nor a complete alignment of the Berkeley FrameNet.

---

## Current Limitations

Version v0.2 **does not yet include**:
- full alignment with Berkeley FrameNet frame IDs,
- inter-frame relations (Inheritance, Using, Subframe, etc.),
- alignment of Frame Elements with English FrameNet FEs,
- sense disambiguation of Lexical Units,
- comprehensive example coverage.

These aspects are planned for future releases.

## Contributors

Voula Giouli, Aristotle University of Thessaloniki and Institute for Language & Speech Processing, ATHENA RC, Greece
Vera Pitsilidou, National & Kapodistrian University of Athens, Greece
Hephestion Christopoulos, Aristotle University of Thessaloniki, Greece

---

## Contact
Voula Giouli pgiouli@del.auth.gr



---

## Example Usage

```python
import json

with open("frames.json", encoding="utf-8") as f:
    data = json.load(f)

frames = data["frames"]
print(frames[0]["frame"])

---

