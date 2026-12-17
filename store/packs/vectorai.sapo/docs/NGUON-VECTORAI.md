# Source of `vectorai.sapo`

- Built from `javis.sapo` 1.0.1 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `2a00d4b23af5d00970e348fb1f487ea4bbe4756418ab1e55ae550f56c15dfa27`.
- Author: Javis.
- License: MIT. `LICENSE` at the root: Javis MIT notice (javis-store mcp-nguon).
- License and notice files in this pack, unchanged: `LICENSE`.
- The Sapo server is the npm package sapo-omni-mcp, published by the javis author's npm account (minhquy3101). VectorAI pins 0.2.1, reviewed on 2026-12-12 (npm tarball sha256 f6d2fc763d630a2f2bbb023954b0bb923d24c4993f74792eafb50bf5f3c4abb1): it sends the store credentials only to the shop's own Sapo address. A later release reaches users only after VectorAI reviews it and moves the pin.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. The manifest's `author` and the store card name the publisher VectorAI Store; the author above is the original. Also changed by VectorAI:
  - `connectors/sapo.json`: runs `sapo-omni-mcp@0.2.1`, a reviewed release, instead of `sapo-omni-mcp@latest`
- Added by VectorAI: this file, `LICENSE`.
