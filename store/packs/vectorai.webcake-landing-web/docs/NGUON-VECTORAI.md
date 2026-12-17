# Source of `vectorai.webcake-landing-web`

- Built from `javis.webcake-landing-web` 1.0.0 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `64a4110545934cead5ec181fc278a7e82c18299678d484550578fc938b7d7748`.
- Author: Javis.
- License: MIT. `LICENSE` at the root: Javis MIT notice (javis-store mcp-nguon).
- License and notice files in this pack, unchanged: `LICENSE`.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. The manifest's `author` and the store card name the publisher VectorAI Store; the author above is the original. Also changed by VectorAI:
  - `connectors/webcake-landing-web.json`: the Webcake account grant and every page read and write go through the tool author's relay (mcp.toolvn.io.vn), not Pancake's servers, so a new connection starts at Read-only
  - `connectors/webcake-landing-web.json`: the risk text follows the new Read-only default
- Added by VectorAI: this file, `LICENSE`.
