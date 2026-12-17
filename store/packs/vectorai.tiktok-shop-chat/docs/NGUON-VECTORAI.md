# Source of `vectorai.tiktok-shop-chat`

- Built from `javis.tiktok-shop-chat` 1.0.0 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `ca19fb35f88cbec9fc3ba17f3563b17c46e6b4c1cba496412a036509c7738e1b`.
- Author: Javis.
- License: MIT. `LICENSE` at the root: Javis MIT notice (javis-store mcp-nguon).
- License and notice files in this pack, unchanged: `LICENSE`.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. The manifest's `author` and the store card name the publisher VectorAI Store; the author above is the original. Also changed by VectorAI:
  - `channels/tiktok_shop.py`: adds the safe media fetch used below
  - `channels/tiktok_shop.py`: media from a platform payload is fetched only from public addresses, with checked redirects and a byte cap while reading (was: any address, redirects followed blindly, whole body read before the size check)
  - `channels/tiktok_shop.py`: writes the capped body
- Added by VectorAI: this file, `LICENSE`.
