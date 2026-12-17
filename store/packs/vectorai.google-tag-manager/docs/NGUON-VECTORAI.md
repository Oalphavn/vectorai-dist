# Source of `vectorai.google-tag-manager`

- Built from `javis.google-tag-manager` 1.0.0 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `bbcfc6cc9c5c6298fd85a84aa6d68952ebc6e5912710b133bcbc5e1515f5bd0e`.
- Author: Javis.
- License: MIT. `LICENSE` at the root: Javis MIT notice (javis-store mcp-nguon).
- License and notice files in this pack, unchanged: `LICENSE`.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. The manifest's `author` and the store card name the publisher VectorAI Store; the author above is the original. Also changed by VectorAI:
  - `connectors/google-tag-manager.json`: the guide said the newest server is fetched on every start; the server version is now pinned
  - `connectors/google-tag-manager.json`: runs `google-tag-manager-mcp-server@6.0.1`, a reviewed release, instead of `google-tag-manager-mcp-server@latest`
- Added by VectorAI: this file, `LICENSE`.
