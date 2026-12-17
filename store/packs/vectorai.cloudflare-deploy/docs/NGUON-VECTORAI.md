# Source of `vectorai.cloudflare-deploy`

- Built from `javis.cloudflare-deploy` 1.0.3 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `1d9a499f2276b50e8b092104698437c592041da2e070dbd5289f78f24bcc1bff`.
- Author: Javis.
- License: MIT. `LICENSE` at the root: Javis MIT notice (javis-store mcp-nguon).
- License and notice files in this pack, unchanged: `LICENSE`.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. The manifest's `author` and the store card name the publisher VectorAI Store; the author above is the original. Also changed by VectorAI:
  - `plugins/cloudflare-deploy/plugin.py`: npm install runs with --ignore-scripts and without the Cloudflare token, so a project's install scripts cannot read it
  - `plugins/cloudflare-deploy/plugin.py`: a deploy folder may not be the brain root, a work-folder root, a folder holding a whole brain, or inside the brain's private folders (memory, VectorAI, attachments, exports, sources)
  - `plugins/cloudflare-deploy/plugin.py`: cf_pages_deploy only publishes a folder with index.html at its top, a site build
- Added by VectorAI: this file, `LICENSE`.
