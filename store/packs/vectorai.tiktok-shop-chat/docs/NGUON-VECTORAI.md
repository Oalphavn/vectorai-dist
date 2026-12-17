# About `vectorai.tiktok-shop-chat`

- License: MIT. `LICENSE` at the root is the license of this pack.
- License and notice files in this pack are unchanged: `LICENSE`.
- Changes by VectorAI: product, pack, tool, environment and file names, and addresses, were set to VectorAI's own. Also changed:
  - `channels/tiktok_shop.py`: adds the safe media fetch used below
  - `channels/tiktok_shop.py`: media from a platform payload is fetched only from public addresses, with checked redirects and a byte cap while reading (was: any address, redirects followed blindly, whole body read before the size check)
  - `channels/tiktok_shop.py`: writes the capped body

