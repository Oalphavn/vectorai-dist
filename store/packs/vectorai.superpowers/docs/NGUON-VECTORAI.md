# Source of `vectorai.superpowers`

- Built from `javis.superpowers` 1.0.1 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `31946f9fe7ed8715c280cd4a7524663c9b15de9d9b9b085d747d6caeee03d176`.
- Author: Jesse Vincent (https://github.com/obra/superpowers).
- Upstream: https://github.com/obra/superpowers at commit `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`. VectorAI updates the pack when it imports a newer javis-store, not daily.
- License: MIT. `LICENSE` at the root: copy of docs/LICENSE-goc.txt.
- License and notice files in this pack, unchanged: `LICENSE`, `docs/LICENSE-goc.txt`.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. Also changed by VectorAI:
  - removed `skills/writing-skills/references/anthropic-best-practices.md`: a verbatim copy of Anthropic's documentation page 'Skill authoring best practices', which carries no open license, so obra/superpowers' MIT grant cannot cover it. skills/writing-skills/SKILL.md still names the file; the page is public on Anthropic's documentation site.
- Added by VectorAI: this file, `LICENSE`.
