# Source of `vectorai.scrapling`

- Built from `javis.scrapling` 1.0.0 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `ebe39e4cc071356c3cf73278099be8f7eb97b01c5b8bd3ba290503377b9a8a52`.
- Author: Karim Shoair (D4Vinci) (https://github.com/D4Vinci/Scrapling).
- License: BSD-3-Clause. `LICENSE` at the root: added from the upstream repo.
- License and notice files in this pack, unchanged: `LICENSE`.
- The pack holds only Javis's connector file, guide and logo. Its root LICENSE is the license of the program the connector downloads at run time, shipped so the user has it; it does not cover the logo.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. Also changed by VectorAI:
  - `docs/NGUON.md`: the source note shows the pinned command
  - `docs/NGUON.md`: the source note said the version was not pinned
  - `connectors/scrapling.json`: the risk text now names the cloud metadata address a GET at Read-only can reach on a VPS
  - `connectors/scrapling.json`: the one-time browser install in the guide uses the same reviewed release the connector runs
  - `connectors/scrapling.json`: runs `scrapling[ai]==0.5.3`, a reviewed release, instead of `scrapling[ai]@latest`
- Added by VectorAI: this file, `LICENSE`.
