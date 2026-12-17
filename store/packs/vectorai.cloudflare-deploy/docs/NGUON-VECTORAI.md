# About `vectorai.cloudflare-deploy`

- License: MIT. `LICENSE` at the root is the license of this pack.
- License and notice files in this pack are unchanged: `LICENSE`.
- Changes by VectorAI: product, pack, tool, environment and file names, and addresses, were set to VectorAI's own. Also changed:
  - `plugins/cloudflare-deploy/plugin.py`: npm install runs with --ignore-scripts and without the Cloudflare token, so a project's install scripts cannot read it
  - `plugins/cloudflare-deploy/plugin.py`: a deploy folder may not be the brain root, a work-folder root, a folder holding a whole brain, or inside the brain's private folders (memory, VectorAI, attachments, exports, sources)
  - `plugins/cloudflare-deploy/plugin.py`: cf_pages_deploy only publishes a folder with index.html at its top, a site build

