# About `vectorai.zernio`

- License: MIT. `LICENSE` at the root is the license of this pack.
- License and notice files in this pack are unchanged: `LICENSE`.
- Changes by VectorAI: product, pack, tool, environment and file names, and addresses, were set to VectorAI's own. Also changed:
  - `channels/zernio.py`: adds the safe media fetch used below
  - `channels/zernio.py`: media from a platform payload is fetched only from public addresses, with checked redirects and a byte cap while reading (was: any address, redirects followed blindly, whole body read before the size check)
  - `connectors/zernio.json`: the Zernio sign-up link was a partner referral link that does not apply here; the rename turned it into a dead page, so the guide links Zernio's home page
  - `connectors/zernio.json`: same referral link
  - `connectors/zernio.json`: same referral link

