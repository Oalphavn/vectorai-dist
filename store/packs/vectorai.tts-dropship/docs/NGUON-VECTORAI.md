# About `vectorai.tts-dropship`

- License: MIT. `LICENSE` at the root is the license of this pack.
- License and notice files in this pack are unchanged: `LICENSE`.
- Changes by VectorAI: product, pack, tool, environment and file names, and addresses, were set to VectorAI's own. Also changed:
  - `plugins/tts-dropship/plugin.py`: tts_graphql action=set (Write level) accepts only the pack's four read queries, written as a query, so it cannot plant a mutation that the Read-only tools then send
  - `plugins/tts-dropship/plugin.py`: stored overrides that are not one of the four read queries are ignored when loaded
  - `plugins/tts-dropship/plugin.py`: adds the read-query check used by the two changes above

