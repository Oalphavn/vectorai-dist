# Source of `vectorai.tts-dropship`

- Built from `javis.tts-dropship` 1.1.2 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `4fa2f62238dcc2be38f6dbf226cf8992aac66444860bbc803d782db4a8d13982`.
- Author: Javis.
- License: MIT. `LICENSE` at the root: Javis MIT notice (javis-store mcp-nguon).
- License and notice files in this pack, unchanged: `LICENSE`.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. The manifest's `author` and the store card name the publisher VectorAI Store; the author above is the original. Also changed by VectorAI:
  - `plugins/tts-dropship/plugin.py`: tts_graphql action=set (Write level) accepts only the pack's four read queries, written as a query, so it cannot plant a mutation that the Read-only tools then send
  - `plugins/tts-dropship/plugin.py`: stored overrides that are not one of the four read queries are ignored when loaded
  - `plugins/tts-dropship/plugin.py`: adds the read-query check used by the two changes above
- Added by VectorAI: this file, `LICENSE`.
