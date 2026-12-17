# Source of `vectorai.anthropic-claude-setup`

- Built from `javis.anthropic-claude-setup` 1.0.0 of the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`), source zip sha256 `febd2921fdfc2610ab68c3f885668606f3ded32e44d0fc1e5cf3d8f9f853fc0d`.
- Author: Anthropic (https://github.com/anthropics/claude-plugins-official).
- License: Apache-2.0. `LICENSE` at the root: copy of docs/LICENSE.txt.
- License and notice files in this pack, unchanged: `LICENSE`, `docs/LICENSE.txt`, `skills/skill-creator/LICENSE.txt`.
- skills/claude-security is left out of this pack: its upstream LICENSE reserves all rights. The other four skills are Apache-2.0 and keep docs/LICENSE.txt and skills/skill-creator/LICENSE.txt verbatim.
- Changes: `tools/store/build_store.py` of VectorAI OS renamed Javis to VectorAI (product name, pack id, tool, environment and file names) and moved javis addresses to VectorAI's homes. License and notice files are byte for byte the originals. Also changed by VectorAI:
  - removed `skills/claude-security/SKILL.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
  - removed `skills/claude-security/role.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
  - removed `skills/claude-security/jobs/scan-changes.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
  - removed `skills/claude-security/jobs/scan-codebase.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
  - removed `skills/claude-security/jobs/suggest-patches.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
  - removed `skills/claude-security/specs/patch-spec.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
  - removed `skills/claude-security/specs/report-spec.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
  - `vectorai-pack.yaml`: the proprietary claude-security skill is not shipped, so the description no longer promises security scans.
  - `vectorai-pack.yaml`: claude-security is not shipped.
  - `docs/NGUON.md`: claude-security is not shipped.
  - `vectorai-pack.yaml`: the security skill is not shipped, so the name no longer says security.
- Added by VectorAI: this file, `LICENSE`.
