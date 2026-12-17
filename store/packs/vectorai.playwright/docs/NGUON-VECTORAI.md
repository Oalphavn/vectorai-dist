# About `vectorai.playwright`

- License: Apache-2.0. `LICENSE` at the root is the license of this pack.
- Original author: Microsoft (https://github.com/microsoft/playwright-mcp).
- License and notice files in this pack are unchanged: `LICENSE`.
- The pack holds only the connector file, guide and logo. Its root LICENSE is the license of the program the connector downloads at run time, shipped so the user has it; it does not cover the logo.
- Changes by VectorAI: product, pack, tool, environment and file names, and addresses, were set to VectorAI's own. Also changed:
  - `docs/NGUON.md`: the source note shows the pinned command
  - `docs/NGUON.md`: the source note said the version was not pinned
  - `connectors/playwright.json`: the risk text now names internal addresses (localhost, LAN, cloud metadata) a hostile page can steer the browser to
  - `connectors/playwright.json`: runs `@playwright/mcp@0.0.87`, a reviewed release, instead of `@playwright/mcp@latest`

