# Source of `vectorai.playwright`

- Built from `javis.playwright` 1.0.3 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `2d28d1239ff17a9cd7dde4718424c14628b406a12890db522832605885e464ed`.
- Author: Microsoft (https://github.com/microsoft/playwright-mcp).
- License: Apache-2.0. `LICENSE` at the root: added from the upstream repo.
- License and notice files in this pack, unchanged: `LICENSE`.
- The pack holds only Javis's connector file, guide and logo. Its root LICENSE is the license of the program the connector downloads at run time, shipped so the user has it; it does not cover the logo.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. Also changed by VectorAI:
  - `docs/NGUON.md`: the source note shows the pinned command
  - `docs/NGUON.md`: the source note said the version was not pinned
  - `connectors/playwright.json`: the risk text now names internal addresses (localhost, LAN, cloud metadata) a hostile page can steer the browser to
  - `connectors/playwright.json`: runs `@playwright/mcp@0.0.87`, a reviewed release, instead of `@playwright/mcp@latest`
- Added by VectorAI: this file, `LICENSE`.
