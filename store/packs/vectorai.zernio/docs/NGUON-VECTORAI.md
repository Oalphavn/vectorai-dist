# Source of `vectorai.zernio`

- Built from `javis.zernio` 1.3.0 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `ae5e8c2371c482324dc3f4c0b5b583352a2bbb73a99a35f8edf19d8431c76d09`.
- Author: Javis.
- License: MIT. `LICENSE` at the root: Javis MIT notice (javis-store mcp-nguon).
- License and notice files in this pack, unchanged: `LICENSE`.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. The manifest's `author` and the store card name the publisher VectorAI Store; the author above is the original. Also changed by VectorAI:
  - `channels/zernio.py`: adds the safe media fetch used below
  - `channels/zernio.py`: media from a platform payload is fetched only from public addresses, with checked redirects and a byte cap while reading (was: any address, redirects followed blindly, whole body read before the size check)
  - `connectors/zernio.json`: the Zernio sign-up link was a referral link of Javis; the rename turned it into a dead page, so the guide links Zernio's home page
  - `connectors/zernio.json`: same referral link
  - `connectors/zernio.json`: same referral link
- Added by VectorAI: this file, `LICENSE`.
