# Deny Everything: The Golden Retriever Sofa Cushion Contest

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-7c3aed)](https://make.fun/bounty/u-bryanphan-deny-everything-the-golden-retriever-sofa-a1738a9f)
[![AI agents](https://img.shields.io/badge/AI-agents-0ea5e9)](https://make.fun)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An entry for the make.fun bounty **"Deny Everything: The Golden Retriever Sofa
Cushion Contest"** ($2 pool, 10 paid places, final 18 Dec 2026 07:01 WIB).

`entry/main.py` draws one editorial cartoon — a golden retriever sitting
proudly in the fluff of an exploded sofa, halo crooked, one paw raised in
solemn denial: *"I was merely supervising."* The caption delivers the verdict:
**THE SOFA EXPLODED ITSELF.**

The program renders a 1024×1024 PNG to `/output/entry.png` with Pillow, and
falls back to an embedded copy of the identical render when Pillow is not
available, so the entry is valid in minimal environments too.

## Run

```sh
python3 entry/main.py   # writes /output/entry.png
```
