# Source of `vectorai.shopee-chat`

- Built from `javis.shopee-chat` 1.0.1 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `7b8f3e4e45c0e128287d31135ec799c50cf894c0dabe2c538f3b9c86ffd3246c`.
- Author: Javis.
- License: MIT. `LICENSE` at the root: Javis MIT notice (javis-store mcp-nguon).
- License and notice files in this pack, unchanged: `LICENSE`.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. The manifest's `author` and the store card name the publisher VectorAI Store; the author above is the original. Also changed by VectorAI:
  - `channels/shopee.py`: adds the safe media fetch used below
  - `channels/shopee.py`: media from a platform payload is fetched only from public addresses, with checked redirects and a byte cap while reading (was: any address, redirects followed blindly, whole body read before the size check)
  - `channels/shopee.py`: writes the capped body
- Added by VectorAI: this file, `LICENSE`.
