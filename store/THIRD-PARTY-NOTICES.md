# Third-party notices: VectorAI store packs

Every pack in this store is adapted from the javis-store catalog (commit `ac99dbe471a2bb41a4b984e079987a0687036bb1`). Javis wrote some packs; the others Javis took from the upstream repos named below. VectorAI renamed them
(Javis to VectorAI) and repacked them with `tools/store/build_store.py`; license and notice files are kept byte
for byte, the root `LICENSE` of each zip is the pack's own license, and `docs/NGUON-VECTORAI.md` in each zip
records its source. The machine-readable form of this page is `notices.json`.

Logos and product names in the packs (`assets/`, connector cards) are trademarks of their owners, used only to
name the service a pack connects to. No pack license covers them.

Packs: 369. Sections below are grouped by where the content comes from; each distinct license text
appears once at the end of its section.

## javis-store (Javis)

- License: MIT
- Copyright: Copyright (c) 2026 Javis
- The javis-store repo has no repo-wide LICENSE: the MIT grant is each pack manifest's `license: MIT`, and the shipped notice is javis-store's own MIT text (mcp-nguon/javis-whatsapp/LICENSE). 'Javis' is the project of Nguyễn Minh Quý, the sole committer of javis-store.

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.ads-analytics` | 1.1.0 | `javis.ads-analytics` | `0138f3640b5c22eb` |
| `vectorai.capcut` | 1.0.0 | `javis.capcut` | `43489e30cf592f19` |
| `vectorai.cloudflare-deploy` | 1.0.3 | `javis.cloudflare-deploy` | `1d9a499f2276b50e` |
| `vectorai.content-social` | 1.1.0 | `javis.content-social` | `01f33024aa79374a` |
| `vectorai.crm` | 1.1.0 | `javis.crm` | `a3ceda0f7ea7a996` |
| `vectorai.digital-products` | 1.1.0 | `javis.digital-products` | `a15fce0fd34449b0` |
| `vectorai.email-funnel` | 1.1.0 | `javis.email-funnel` | `6efa055787db469b` |
| `vectorai.everyday-assistants` | 1.1.0 | `javis.everyday-assistants` | `a233393f7e12fd73` |
| `vectorai.facebook-monitor` | 1.1.0 | `javis.facebook-monitor` | `6ff9abfe78da9f7c` |
| `vectorai.gate` | 2.3.0 | `javis.gate` | `2c8ebf8db0a3f9c2` |
| `vectorai.github` | 1.0.5 | `javis.github` | `2c10ee2eba97a20c` |
| `vectorai.google-merchant-center` | 1.0.0 | `javis.google-merchant-center` | `a4ea6dfe65ea990a` |
| `vectorai.google-tag-manager` | 1.0.0 | `javis.google-tag-manager` | `bbcfc6cc9c5c6298` |
| `vectorai.higgsfield` | 1.0.0 | `javis.higgsfield` | `5021689623f95050` |
| `vectorai.hostinger` | 1.0.3 | `javis.hostinger` | `db02dd41b688de30` |
| `vectorai.lark` | 1.0.1 | `javis.lark` | `a2f951f30b769417` |
| `vectorai.meta-ads-graph` | 1.0.1 | `javis.meta-ads-graph` | `047e9b37c63b948b` |
| `vectorai.mineflow` | 1.0.1 | `javis.mineflow` | `02165f810a7515b3` |
| `vectorai.n8n` | 1.0.2 | `javis.n8n` | `26bf976685b35122` |
| `vectorai.pancake-pos` | 1.0.0 | `javis.pancake-pos` | `93bf26951f5bdf0f` |
| `vectorai.pricing` | 1.1.0 | `javis.pricing` | `00aa0ae844e6e20a` |
| `vectorai.research-assistants` | 1.1.0 | `javis.research-assistants` | `5df62d73b25d8de2` |
| `vectorai.resend` | 1.0.0 | `javis.resend` | `98950a98f79e9ffb` |
| `vectorai.sapo` | 1.0.1 | `javis.sapo` | `2a00d4b23af5d009` |
| `vectorai.shopee-chat` | 1.0.1 | `javis.shopee-chat` | `7b8f3e4e45c0e128` |
| `vectorai.slack` | 1.0.0 | `javis.slack` | `405dc29f94438425` |
| `vectorai.supabase` | 1.0.0 | `javis.supabase` | `b6f4a93d32fe2d06` |
| `vectorai.systeme-io` | 1.0.0 | `javis.systeme-io` | `7886621cf1702fe7` |
| `vectorai.tiktok-shop-chat` | 1.0.0 | `javis.tiktok-shop-chat` | `ca19fb35f88cbec9` |
| `vectorai.tiktok-social` | 1.0.0 | `javis.tiktok-social` | `0de3e729e9202b2e` |
| `vectorai.topview` | 1.0.0 | `javis.topview` | `e9d00cfbf8850907` |
| `vectorai.tts-dropship` | 1.1.2 | `javis.tts-dropship` | `4fa2f62238dcc2be` |
| `vectorai.webcake-landing` | 1.0.1 | `javis.webcake-landing` | `60289d10a738b3fa` |
| `vectorai.webcake-landing-web` | 1.0.0 | `javis.webcake-landing-web` | `64a4110545934cea` |
| `vectorai.whatsapp` | 1.1.1 | `javis.whatsapp` | `df7fae0bef1b989b` |
| `vectorai.x-twitter` | 1.0.0 | `javis.x-twitter` | `5ab9a99da5e6412f` |
| `vectorai.zalo` | 2.1.0 | `javis.zalo` | `d1ee748f7f665e0b` |
| `vectorai.zernio` | 1.3.0 | `javis.zernio` | `ae5e8c2371c48232` |

Notes:

- `vectorai.sapo`: The Sapo server is the npm package sapo-omni-mcp, published by the javis author's npm account (minhquy3101). VectorAI pins 0.2.1, reviewed on 2026-12-12 (npm tarball sha256 f6d2fc763d630a2f2bbb023954b0bb923d24c4993f74792eafb50bf5f3c4abb1): it sends the store credentials only to the shop's own Sapo address. A later release reaches users only after VectorAI reviews it and moves the pin.

Changed by VectorAI beyond the rename (each listed in the pack's `docs/NGUON-VECTORAI.md`):

- `vectorai.cloudflare-deploy`: `plugins/cloudflare-deploy/plugin.py`: npm install runs with --ignore-scripts and without the Cloudflare token, so a project's install scripts cannot read it
- `vectorai.cloudflare-deploy`: `plugins/cloudflare-deploy/plugin.py`: a deploy folder may not be the brain root, a work-folder root, a folder holding a whole brain, or inside the brain's private folders (memory, VectorAI, attachments, exports, sources)
- `vectorai.cloudflare-deploy`: `plugins/cloudflare-deploy/plugin.py`: cf_pages_deploy only publishes a folder with index.html at its top, a site build
- `vectorai.google-tag-manager`: `connectors/google-tag-manager.json`: the guide said the newest server is fetched on every start; the server version is now pinned
- `vectorai.google-tag-manager`: `connectors/google-tag-manager.json`: runs `google-tag-manager-mcp-server@6.0.1`, a reviewed release, instead of `google-tag-manager-mcp-server@latest`
- `vectorai.hostinger`: `connectors/hostinger.json`: runs `hostinger-api-mcp@7.3.0`, a reviewed release, instead of `hostinger-api-mcp@latest`
- `vectorai.lark`: `connectors/lark.json`: runs `@larksuiteoapi/lark-mcp@0.5.1`, a reviewed release, instead of `@larksuiteoapi/lark-mcp@latest`
- `vectorai.mineflow`: `connectors/mineflow.json`: the offer to Javis users (3 months of Pro and Zalo setup packages) is Mineflow's deal with Javis, not with VectorAI
- `vectorai.mineflow`: `vectorai-pack.yaml`: same offer, in the manifest description
- `vectorai.sapo`: `connectors/sapo.json`: runs `sapo-omni-mcp@0.2.1`, a reviewed release, instead of `sapo-omni-mcp@latest`
- `vectorai.shopee-chat`: `channels/shopee.py`: adds the safe media fetch used below
- `vectorai.shopee-chat`: `channels/shopee.py`: media from a platform payload is fetched only from public addresses, with checked redirects and a byte cap while reading (was: any address, redirects followed blindly, whole body read before the size check)
- `vectorai.shopee-chat`: `channels/shopee.py`: writes the capped body
- `vectorai.tiktok-shop-chat`: `channels/tiktok_shop.py`: adds the safe media fetch used below
- `vectorai.tiktok-shop-chat`: `channels/tiktok_shop.py`: media from a platform payload is fetched only from public addresses, with checked redirects and a byte cap while reading (was: any address, redirects followed blindly, whole body read before the size check)
- `vectorai.tiktok-shop-chat`: `channels/tiktok_shop.py`: writes the capped body
- `vectorai.tts-dropship`: `plugins/tts-dropship/plugin.py`: tts_graphql action=set (Write level) accepts only the pack's four read queries, written as a query, so it cannot plant a mutation that the Read-only tools then send
- `vectorai.tts-dropship`: `plugins/tts-dropship/plugin.py`: stored overrides that are not one of the four read queries are ignored when loaded
- `vectorai.tts-dropship`: `plugins/tts-dropship/plugin.py`: adds the read-query check used by the two changes above
- `vectorai.webcake-landing`: `connectors/webcake-landing.json`: runs `webcake-landing-mcp@1.22.0`, a reviewed release, instead of `webcake-landing-mcp@latest`
- `vectorai.webcake-landing-web`: `connectors/webcake-landing-web.json`: the Webcake account grant and every page read and write go through the tool author's relay (mcp.toolvn.io.vn), not Pancake's servers, so a new connection starts at Read-only
- `vectorai.webcake-landing-web`: `connectors/webcake-landing-web.json`: the risk text follows the new Read-only default
- `vectorai.zernio`: `channels/zernio.py`: adds the safe media fetch used below
- `vectorai.zernio`: `channels/zernio.py`: media from a platform payload is fetched only from public addresses, with checked redirects and a byte cap while reading (was: any address, redirects followed blindly, whole body read before the size check)
- `vectorai.zernio`: `connectors/zernio.json`: the Zernio sign-up link was a referral link of Javis; the rename turned it into a dead page, so the guide links Zernio's home page
- `vectorai.zernio`: `connectors/zernio.json`: same referral link
- `vectorai.zernio`: `connectors/zernio.json`: same referral link

<details><summary>License text <code>ba6cb804023a</code></summary>

```
MIT License

Copyright (c) 2026 Javis

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit
persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

</details>

## [affaan-m/ECC](https://github.com/affaan-m/ECC)

- License: MIT
- Copyright: Copyright (c) 2026 Affaan Mustafa
- License text checked against upstream commit `76aaa77df6adc5b889e689007bf99b9a4f74af34`
- Taken from ECC 2.2.3 at this commit (docs/NGUON.md of each pack).

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.ecc-ai-agents` | 1.0.0 | `javis.ecc-ai-agents` | `ae619e78905e2bd3` |
| `vectorai.ecc-backend-web` | 1.0.0 | `javis.ecc-backend-web` | `37705d07cb85cb59` |
| `vectorai.ecc-business` | 1.1.0 | `javis.ecc-business` | `e34d4669a31273a7` |
| `vectorai.ecc-business-agents` | 1.1.0 | `javis.ecc-business-agents` | `825865d22fd0b7bb` |
| `vectorai.ecc-code-quality` | 1.1.0 | `javis.ecc-code-quality` | `76c3b92bcb743652` |
| `vectorai.ecc-engineering-team` | 1.1.0 | `javis.ecc-engineering-team` | `9ac05f7d5ff2cd35` |
| `vectorai.ecc-marketing` | 1.0.0 | `javis.ecc-marketing` | `4c517383211c0f46` |
| `vectorai.ecc-research` | 1.1.0 | `javis.ecc-research` | `79211aa168866737` |

Other license files inside these packs, shipped unchanged:

- `vectorai.ecc-backend-web`: `skills/postgres-patterns/LICENSE-supabase-agent-skills` (MIT; Copyright (c) 2026 Supabase)
- `vectorai.ecc-engineering-team`: `docs/LICENSE-supabase-agent-skills.txt` (MIT; Copyright (c) 2026 Supabase)

Parts of these packs under another license than the pack's:

- `vectorai.ecc-backend-web`: `skills/postgres-patterns/SKILL.md` is under MIT, Copyright (c) 2026 Supabase, from https://github.com/supabase/agent-skills. The skill says it is based on Supabase Agent Skills; the MIT text is in skills/postgres-patterns/LICENSE-supabase-agent-skills.
- `vectorai.ecc-engineering-team`: `agents/ecc-database-reviewer.md` is under MIT, Copyright (c) 2026 Supabase, from https://github.com/supabase/agent-skills. The agent says its patterns are adapted from Supabase Agent Skills; the MIT text is in docs/LICENSE-supabase-agent-skills.txt.

<details><summary>License text <code>326146379f01</code></summary>

```
MIT License

Copyright (c) 2026 Affaan Mustafa

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details><summary>License text <code>b65e575eb4f0</code></summary>

```
MIT License

Copyright (c) 2026 Supabase

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads)

- License: MIT
- Copyright: Copyright (c) 2026 Daniel Agrici (AgriciDaniel)
- Upstream commit: `660b53340df3a0fb58347d3b4ea5bd4feff3145b`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.claude-ads` | 1.0.0 | `javis.claude-ads` | `20a856a8161409cb` |

<details><summary>License text <code>eb51636c927f</code></summary>

```
MIT License

Copyright (c) 2026 Daniel Agrici (AgriciDaniel)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)

- License: MIT
- Copyright: Copyright (c) 2026 agricidaniel
- Upstream commit: `6be93f45064ffbadced572b5d5c95f55fd263af0`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.claude-seo` | 1.0.2 | `javis.claude-seo` | `27533246873c23ab` |

Other license files inside these packs, shipped unchanged:

- `vectorai.claude-seo`: `skills/seo-agentic/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-audit/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-backlinks/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-competitor-pages/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-content-brief/LICENSE.txt` (Copyright (c) 2026 puneetindersingh)
- `vectorai.claude-seo`: `skills/seo-content/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-flow/LICENSE-CC-BY-4.0.txt` (CC-BY-4.0)
- `vectorai.claude-seo`: `skills/seo-geo/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-google/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-hreflang/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-images/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-local/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-maps/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-page/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-plan/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-programmatic/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-schema/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-sitemap/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo-technical/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)
- `vectorai.claude-seo`: `skills/seo/LICENSE.txt` (Copyright (c) 2026 AgriciDaniel)

Parts of these packs under another license than the pack's:

- `vectorai.claude-seo`: `skills/seo-flow/**` is under CC-BY-4.0, © Daniel Agrici, from https://github.com/AgriciDaniel/flow (license: https://creativecommons.org/licenses/by/4.0/). The FLOW framework and prompts; each file keeps its attribution header unchanged, and the CC BY 4.0 legal code is in skills/seo-flow/LICENSE-CC-BY-4.0.txt. The rest of the pack is MIT.

<details><summary>License text <code>a42b3b0253ce</code></summary>

```
MIT License

Copyright (c) 2026 agricidaniel

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details><summary>License text <code>5c617ae0aa59</code></summary>

```
MIT License - see repository root LICENSE file for complete terms.

Copyright (c) 2026 AgriciDaniel
https://github.com/AgriciDaniel/claude-seo
```

</details>

<details><summary>License text <code>25bc881ab74d</code></summary>

```
MIT License - see repository root LICENSE file for complete terms.

Copyright (c) 2026 puneetindersingh
https://github.com/AgriciDaniel/claude-seo
```

</details>

<details><summary>License text <code>9ba9550ad484</code></summary>

```
Attribution 4.0 International

=======================================================================

Creative Commons Corporation ("Creative Commons") is not a law firm and
does not provide legal services or legal advice. Distribution of
Creative Commons public licenses does not create a lawyer-client or
other relationship. Creative Commons makes its licenses and related
information available on an "as-is" basis. Creative Commons gives no
warranties regarding its licenses, any material licensed under their
terms and conditions, or any related information. Creative Commons
disclaims all liability for damages resulting from their use to the
fullest extent possible.

Using Creative Commons Public Licenses

Creative Commons public licenses provide a standard set of terms and
conditions that creators and other rights holders may use to share
original works of authorship and other material subject to copyright
and certain other rights specified in the public license below. The
following considerations are for informational purposes only, are not
exhaustive, and do not form part of our licenses.

     Considerations for licensors: Our public licenses are
     intended for use by those authorized to give the public
     permission to use material in ways otherwise restricted by
     copyright and certain other rights. Our licenses are
     irrevocable. Licensors should read and understand the terms
     and conditions of the license they choose before applying it.
     Licensors should also secure all rights necessary before
     applying our licenses so that the public can reuse the
     material as expected. Licensors should clearly mark any
     material not subject to the license. This includes other CC-
     licensed material, or material used under an exception or
     limitation to copyright. More considerations for licensors:
    wiki.creativecommons.org/Considerations_for_licensors

     Considerations for the public: By using one of our public
     licenses, a licensor grants the public permission to use the
     licensed material under specified terms and conditions. If
     the licensor's permission is not necessary for any reason--for
     example, because of any applicable exception or limitation to
     copyright--then that use is not regulated by the license. Our
     licenses grant only permissions under copyright and certain
     other rights that a licensor has authority to grant. Use of
     the licensed material may still be restricted for other
     reasons, including because others have copyright or other
     rights in the material. A licensor may make special requests,
     such as asking that all changes be marked or described.
     Although not required by our licenses, you are encouraged to
     respect those requests where reasonable. More considerations
     for the public:
    wiki.creativecommons.org/Considerations_for_licensees

=======================================================================

Creative Commons Attribution 4.0 International Public License

By exercising the Licensed Rights (defined below), You accept and agree
to be bound by the terms and conditions of this Creative Commons
Attribution 4.0 International Public License ("Public License"). To the
extent this Public License may be interpreted as a contract, You are
granted the Licensed Rights in consideration of Your acceptance of
these terms and conditions, and the Licensor grants You such rights in
consideration of benefits the Licensor receives from making the
Licensed Material available under these terms and conditions.


Section 1 -- Definitions.

  a. Adapted Material means material subject to Copyright and Similar
     Rights that is derived from or based upon the Licensed Material
     and in which the Licensed Material is translated, altered,
     arranged, transformed, or otherwise modified in a manner requiring
     permission under the Copyright and Similar Rights held by the
     Licensor. For purposes of this Public License, where the Licensed
     Material is a musical work, performance, or sound recording,
     Adapted Material is always produced where the Licensed Material is
     synched in timed relation with a moving image.

  b. Adapter's License means the license You apply to Your Copyright
     and Similar Rights in Your contributions to Adapted Material in
     accordance with the terms and conditions of this Public License.

  c. Copyright and Similar Rights means copyright and/or similar rights
     closely related to copyright including, without limitation,
     performance, broadcast, sound recording, and Sui Generis Database
     Rights, without regard to how the rights are labeled or
     categorized. For purposes of this Public License, the rights
     specified in Section 2(b)(1)-(2) are not Copyright and Similar
     Rights.

  d. Effective Technological Measures means those measures that, in the
     absence of proper authority, may not be circumvented under laws
     fulfilling obligations under Article 11 of the WIPO Copyright
     Treaty adopted on December 20, 1996, and/or similar international
     agreements.

  e. Exceptions and Limitations means fair use, fair dealing, and/or
     any other exception or limitation to Copyright and Similar Rights
     that applies to Your use of the Licensed Material.

  f. Licensed Material means the artistic or literary work, database,
     or other material to which the Licensor applied this Public
     License.

  g. Licensed Rights means the rights granted to You subject to the
     terms and conditions of this Public License, which are limited to
     all Copyright and Similar Rights that apply to Your use of the
     Licensed Material and that the Licensor has authority to license.

  h. Licensor means the individual(s) or entity(ies) granting rights
     under this Public License.

  i. Share means to provide material to the public by any means or
     process that requires permission under the Licensed Rights, such
     as reproduction, public display, public performance, distribution,
     dissemination, communication, or importation, and to make material
     available to the public including in ways that members of the
     public may access the material from a place and at a time
     individually chosen by them.

  j. Sui Generis Database Rights means rights other than copyright
     resulting from Directive 96/9/EC of the European Parliament and of
     the Council of 11 March 1996 on the legal protection of databases,
     as amended and/or succeeded, as well as other essentially
     equivalent rights anywhere in the world.

  k. You means the individual or entity exercising the Licensed Rights
     under this Public License. Your has a corresponding meaning.


Section 2 -- Scope.

  a. License grant.

       1. Subject to the terms and conditions of this Public License,
          the Licensor hereby grants You a worldwide, royalty-free,
          non-sublicensable, non-exclusive, irrevocable license to
          exercise the Licensed Rights in the Licensed Material to:

            a. reproduce and Share the Licensed Material, in whole or
               in part; and

            b. produce, reproduce, and Share Adapted Material.

       2. Exceptions and Limitations. For the avoidance of doubt, where
          Exceptions and Limitations apply to Your use, this Public
          License does not apply, and You do not need to comply with
          its terms and conditions.

       3. Term. The term of this Public License is specified in Section
          6(a).

       4. Media and formats; technical modifications allowed. The
          Licensor authorizes You to exercise the Licensed Rights in
          all media and formats whether now known or hereafter created,
          and to make technical modifications necessary to do so. The
          Licensor waives and/or agrees not to assert any right or
          authority to forbid You from making technical modifications
          necessary to exercise the Licensed Rights, including
          technical modifications necessary to circumvent Effective
          Technological Measures. For purposes of this Public License,
          simply making modifications authorized by this Section 2(a)
          (4) never produces Adapted Material.

       5. Downstream recipients.

            a. Offer from the Licensor -- Licensed Material. Every
               recipient of the Licensed Material automatically
               receives an offer from the Licensor to exercise the
               Licensed Rights under the terms and conditions of this
               Public License.

            b. No downstream restrictions. You may not offer or impose
               any additional or different terms or conditions on, or
               apply any Effective Technological Measures to, the
               Licensed Material if doing so restricts exercise of the
               Licensed Rights by any recipient of the Licensed
               Material.

       6. No endorsement. Nothing in this Public License constitutes or
          may be construed as permission to assert or imply that You
          are, or that Your use of the Licensed Material is, connected
          with, or sponsored, endorsed, or granted official status by,
          the Licensor or others designated to receive attribution as
          provided in Section 3(a)(1)(A)(i).

  b. Other rights.

       1. Moral rights, such as the right of integrity, are not
          licensed under this Public License, nor are publicity,
          privacy, and/or other similar personality rights; however, to
          the extent possible, the Licensor waives and/or agrees not to
          assert any such rights held by the Licensor to the limited
          extent necessary to allow You to exercise the Licensed
          Rights, but not otherwise.

       2. Patent and trademark rights are not licensed under this
          Public License.

       3. To the extent possible, the Licensor waives any right to
          collect royalties from You for the exercise of the Licensed
          Rights, whether directly or through a collecting society
          under any voluntary or waivable statutory or compulsory
          licensing scheme. In all other cases the Licensor expressly
          reserves any right to collect such royalties.


Section 3 -- License Conditions.

Your exercise of the Licensed Rights is expressly made subject to the
following conditions.

  a. Attribution.

       1. If You Share the Licensed Material (including in modified
          form), You must:

            a. retain the following if it is supplied by the Licensor
               with the Licensed Material:

                 i. identification of the creator(s) of the Licensed
                    Material and any others designated to receive
                    attribution, in any reasonable manner requested by
                    the Licensor (including by pseudonym if
                    designated);

                ii. a copyright notice;

               iii. a notice that refers to this Public License;

                iv. a notice that refers to the disclaimer of
                    warranties;

                 v. a URI or hyperlink to the Licensed Material to the
                    extent reasonably practicable;

            b. indicate if You modified the Licensed Material and
               retain an indication of any previous modifications; and

            c. indicate the Licensed Material is licensed under this
               Public License, and include the text of, or the URI or
               hyperlink to, this Public License.

       2. You may satisfy the conditions in Section 3(a)(1) in any
          reasonable manner based on the medium, means, and context in
          which You Share the Licensed Material. For example, it may be
          reasonable to satisfy the conditions by providing a URI or
          hyperlink to a resource that includes the required
          information.

       3. If requested by the Licensor, You must remove any of the
          information required by Section 3(a)(1)(A) to the extent
          reasonably practicable.

       4. If You Share Adapted Material You produce, the Adapter's
          License You apply must not prevent recipients of the Adapted
          Material from complying with this Public License.


Section 4 -- Sui Generis Database Rights.

Where the Licensed Rights include Sui Generis Database Rights that
apply to Your use of the Licensed Material:

  a. for the avoidance of doubt, Section 2(a)(1) grants You the right
     to extract, reuse, reproduce, and Share all or a substantial
     portion of the contents of the database;

  b. if You include all or a substantial portion of the database
     contents in a database in which You have Sui Generis Database
     Rights, then the database in which You have Sui Generis Database
     Rights (but not its individual contents) is Adapted Material; and

  c. You must comply with the conditions in Section 3(a) if You Share
     all or a substantial portion of the contents of the database.

For the avoidance of doubt, this Section 4 supplements and does not
replace Your obligations under this Public License where the Licensed
Rights include other Copyright and Similar Rights.


Section 5 -- Disclaimer of Warranties and Limitation of Liability.

  a. UNLESS OTHERWISE SEPARATELY UNDERTAKEN BY THE LICENSOR, TO THE
     EXTENT POSSIBLE, THE LICENSOR OFFERS THE LICENSED MATERIAL AS-IS
     AND AS-AVAILABLE, AND MAKES NO REPRESENTATIONS OR WARRANTIES OF
     ANY KIND CONCERNING THE LICENSED MATERIAL, WHETHER EXPRESS,
     IMPLIED, STATUTORY, OR OTHER. THIS INCLUDES, WITHOUT LIMITATION,
     WARRANTIES OF TITLE, MERCHANTABILITY, FITNESS FOR A PARTICULAR
     PURPOSE, NON-INFRINGEMENT, ABSENCE OF LATENT OR OTHER DEFECTS,
     ACCURACY, OR THE PRESENCE OR ABSENCE OF ERRORS, WHETHER OR NOT
     KNOWN OR DISCOVERABLE. WHERE DISCLAIMERS OF WARRANTIES ARE NOT
     ALLOWED IN FULL OR IN PART, THIS DISCLAIMER MAY NOT APPLY TO YOU.

  b. TO THE EXTENT POSSIBLE, IN NO EVENT WILL THE LICENSOR BE LIABLE
     TO YOU ON ANY LEGAL THEORY (INCLUDING, WITHOUT LIMITATION,
     NEGLIGENCE) OR OTHERWISE FOR ANY DIRECT, SPECIAL, INDIRECT,
     INCIDENTAL, CONSEQUENTIAL, PUNITIVE, EXEMPLARY, OR OTHER LOSSES,
     COSTS, EXPENSES, OR DAMAGES ARISING OUT OF THIS PUBLIC LICENSE OR
     USE OF THE LICENSED MATERIAL, EVEN IF THE LICENSOR HAS BEEN
     ADVISED OF THE POSSIBILITY OF SUCH LOSSES, COSTS, EXPENSES, OR
     DAMAGES. WHERE A LIMITATION OF LIABILITY IS NOT ALLOWED IN FULL OR
     IN PART, THIS LIMITATION MAY NOT APPLY TO YOU.

  c. The disclaimer of warranties and limitation of liability provided
     above shall be interpreted in a manner that, to the extent
     possible, most closely approximates an absolute disclaimer and
     waiver of all liability.


Section 6 -- Term and Termination.

  a. This Public License applies for the term of the Copyright and
     Similar Rights licensed here. However, if You fail to comply with
     this Public License, then Your rights under this Public License
     terminate automatically.

  b. Where Your right to use the Licensed Material has terminated under
     Section 6(a), it reinstates:

       1. automatically as of the date the violation is cured, provided
          it is cured within 30 days of Your discovery of the
          violation; or

       2. upon express reinstatement by the Licensor.

     For the avoidance of doubt, this Section 6(b) does not affect any
     right the Licensor may have to seek remedies for Your violations
     of this Public License.

  c. For the avoidance of doubt, the Licensor may also offer the
     Licensed Material under separate terms or conditions or stop
     distributing the Licensed Material at any time; however, doing so
     will not terminate this Public License.

  d. Sections 1, 5, 6, 7, and 8 survive termination of this Public
     License.


Section 7 -- Other Terms and Conditions.

  a. The Licensor shall not be bound by any additional or different
     terms or conditions communicated by You unless expressly agreed.

  b. Any arrangements, understandings, or agreements regarding the
     Licensed Material not stated herein are separate from and
     independent of the terms and conditions of this Public License.


Section 8 -- Interpretation.

  a. For the avoidance of doubt, this Public License does not, and
     shall not be interpreted to, reduce, limit, restrict, or impose
     conditions on any use of the Licensed Material that could lawfully
     be made without permission under this Public License.

  b. To the extent possible, if any provision of this Public License is
     deemed unenforceable, it shall be automatically reformed to the
     minimum extent necessary to make it enforceable. If the provision
     cannot be reformed, it shall be severed from this Public License
     without affecting the enforceability of the remaining terms and
     conditions.

  c. No term or condition of this Public License will be waived and no
     failure to comply consented to unless expressly agreed to by the
     Licensor.

  d. Nothing in this Public License constitutes or may be interpreted
     as a limitation upon, or waiver of, any privileges and immunities
     that apply to the Licensor or You, including from the legal
     processes of any jurisdiction or authority.


=======================================================================

Creative Commons is not a party to its public
licenses. Notwithstanding, Creative Commons may elect to apply one of
its public licenses to material it publishes and in those instances
will be considered the “Licensor.” The text of the Creative Commons
public licenses is dedicated to the public domain under the CC0 Public
Domain Dedication. Except for the limited purpose of indicating that
material is shared under a Creative Commons public license or as
otherwise permitted by the Creative Commons policies published at
creativecommons.org/policies, Creative Commons does not authorize the
use of the trademark "Creative Commons" or any other trademark or logo
of Creative Commons without its prior written consent including,
without limitation, in connection with any unauthorized modifications
to any of its public licenses or any other arrangements,
understandings, or agreements concerning use of licensed material. For
the avoidance of doubt, this paragraph does not form part of the
public licenses.

Creative Commons may be contacted at creativecommons.org.
```

</details>

## [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official)

- License: Apache-2.0
- Copyright: Anthropic, PBC
- License text checked against upstream commit `c976f697a0dd0ea98e9836908c6954f490674239`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.anthropic-claude-setup` | 1.0.0 | `javis.anthropic-claude-setup` | `febd2921fdfc2610` |
| `vectorai.anthropic-lab` | 1.0.0 | `javis.anthropic-lab` | `c7f1c3b6dacff1fa` |
| `vectorai.anthropic-mcp-dev` | 1.0.0 | `javis.anthropic-mcp-dev` | `71043b9b4a7da025` |
| `vectorai.anthropic-plugin-dev` | 1.0.0 | `javis.anthropic-plugin-dev` | `118963e64b81795a` |
| `vectorai.anthropic-ui-report` | 1.0.0 | `javis.anthropic-ui-report` | `0f814aea327d7151` |

Other license files inside these packs, shipped unchanged:

- `vectorai.anthropic-claude-setup`: `skills/skill-creator/LICENSE.txt` (Apache-2.0)
- `vectorai.anthropic-ui-report`: `skills/frontend-design/LICENSE.txt` (Apache-2.0)

Notes:

- `vectorai.anthropic-claude-setup`: skills/claude-security is left out of this pack: its upstream LICENSE reserves all rights. The other four skills are Apache-2.0 and keep docs/LICENSE.txt and skills/skill-creator/LICENSE.txt verbatim.

Changed by VectorAI beyond the rename (each listed in the pack's `docs/NGUON-VECTORAI.md`):

- `vectorai.anthropic-claude-setup`: removed `skills/claude-security/SKILL.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
- `vectorai.anthropic-claude-setup`: removed `skills/claude-security/role.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
- `vectorai.anthropic-claude-setup`: removed `skills/claude-security/jobs/scan-changes.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
- `vectorai.anthropic-claude-setup`: removed `skills/claude-security/jobs/scan-codebase.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
- `vectorai.anthropic-claude-setup`: removed `skills/claude-security/jobs/suggest-patches.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
- `vectorai.anthropic-claude-setup`: removed `skills/claude-security/specs/patch-spec.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
- `vectorai.anthropic-claude-setup`: removed `skills/claude-security/specs/report-spec.md`: Anthropic's claude-security skill is proprietary (its LICENSE: all rights reserved, may not be distributed or used with a non-Anthropic product), unlike the other four skills of the pack which are Apache-2.0. Reviewed 2026-12-17.
- `vectorai.anthropic-claude-setup`: `vectorai-pack.yaml`: the proprietary claude-security skill is not shipped, so the description no longer promises security scans.
- `vectorai.anthropic-claude-setup`: `vectorai-pack.yaml`: claude-security is not shipped.
- `vectorai.anthropic-claude-setup`: `docs/NGUON.md`: claude-security is not shipped.
- `vectorai.anthropic-claude-setup`: `vectorai-pack.yaml`: the security skill is not shipped, so the name no longer says security.

<details><summary>License text <code>cfc7749b96f6</code></summary>

```

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

</details>

<details><summary>License text <code>58d1e17ffe51</code></summary>

```

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

</details>

<details><summary>License text <code>0d542e0c8804</code></summary>

```

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS
```

</details>

## [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)

- License: Apache-2.0
- Copyright: Anthropic, PBC
- Upstream commit: `02717ef04446b6ef5aa4b8af15bb536d79f42ed0`, `2574e29377c7173d0cecffef29a6ecbd7f8ccb5d`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.anthropic-marketing` | 1.0.0 | `javis.anthropic-marketing` | `179981665a5bddc5` |
| `vectorai.anthropic-sales` | 1.0.0 | `javis.anthropic-sales` | `add01e8e46ae7624` |
| `vectorai.anthropic-small-business` | 1.0.1 | `javis.anthropic-small-business` | `f0df0145bd86489a` |

Notes:

- `vectorai.anthropic-marketing`: The root LICENSE is upstream marketing/LICENSE, the plain Apache-2.0 text that governs this folder; docs/LICENSE-goc.txt is the repo-root LICENSE Javis copied (Apache-2.0 followed by stray text upstream).
- `vectorai.anthropic-sales`: The root LICENSE is upstream sales/LICENSE, the plain Apache-2.0 text that governs this folder; docs/LICENSE-goc.txt is the repo-root LICENSE Javis copied (Apache-2.0 followed by stray text upstream).

<details><summary>License text <code>cfc7749b96f6</code></summary>

```

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

</details>

<details><summary>License text <code>a6946284993a</code></summary>

```

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.


  Syntax-file, code seperations,code vault integeted with css definition.
Pre-recordec, pre-tested, elements to capture elements into Packeted-User-Relations to capture - [

pre-requisites, statements, recorded-cams
, cams-data
, data, input()

]
```

</details>

## [anthropics/skills](https://github.com/anthropics/skills)

- License: Apache-2.0
- Copyright: Copyright 2026 Anthropic, PBC.
- Upstream commit: `ca45fc496a3436251f191354091d557da31c15b5`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.anthropic-skills` | 1.0.1 | `javis.anthropic-skills` | `27033e346e8f7cde` |

Other license files inside these packs, shipped unchanged:

- `vectorai.anthropic-skills`: `THIRD_PARTY_NOTICES.md` (notices of bundled components)
- `vectorai.anthropic-skills`: `skills/algorithmic-art/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/brand-guidelines/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/canvas-design/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/claude-api/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/frontend-design/LICENSE.txt` (Apache-2.0)
- `vectorai.anthropic-skills`: `skills/internal-comms/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/mcp-builder/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/skill-creator/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/slack-gif-creator/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/theme-factory/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/web-artifacts-builder/LICENSE-shadcn-ui.md` (MIT; Copyright (c) 2023 shadcn)
- `vectorai.anthropic-skills`: `skills/web-artifacts-builder/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)
- `vectorai.anthropic-skills`: `skills/webapp-testing/LICENSE.txt` (Apache-2.0; Copyright 2026 Anthropic, PBC.)

Parts of these packs under another license than the pack's:

- `vectorai.anthropic-skills`: `skills/web-artifacts-builder/scripts/shadcn-components.tar.gz` is under MIT, Copyright (c) 2023 shadcn, from https://github.com/shadcn-ui/ui. shadcn/ui components bundled by the skill, shipped without their notice upstream; the MIT text is in skills/web-artifacts-builder/LICENSE-shadcn-ui.md.

Fonts under the SIL Open Font License 1.1, each with its `*OFL*.txt` file in the zip:

- Copyright (c) 2010, Kimberly Geswein (kimberlygeswein.com)
- Copyright (c) 2011 by LatinoType Limitada (luciano@latinotype.com),
- Copyright (c) 2011, Denis Masharov (denis.masharov@gmail.com)
- Copyright (c) 2011, Santiago Orozco (hi@typemade.mx), with Reserved Font Name "Italiana".
- Copyright 2001 The Silkscreen Project Authors (https://github.com/googlefonts/silkscreen)
- Copyright 2011 The Lora Project Authors (https://github.com/cyrealtype/Lora-Cyrillic), with Reserved Font Name "Lora".
- Copyright 2012 The Arsenal Project Authors (andrij.design@gmail.com)
- Copyright 2012 The Libre Baskerville Project Authors (https://github.com/impallari/Libre-Baskerville) with Reserved Font Name Libre Baskerville.
- Copyright 2016 The Smooch Sans Project Authors (https://github.com/googlefonts/smooch-sans)
- Copyright 2018 The Crimson Pro Project Authors (https://github.com/Fonthausen/CrimsonPro)
- Copyright 2019 The Big Shoulders Project Authors (https://github.com/xotypeco/big_shoulders)
- Copyright 2019 The Jura Project Authors (https://github.com/ossobuffo/jura)
- Copyright 2019 The Work Sans Project Authors (https://github.com/weiweihuanghuang/Work-Sans)
- Copyright 2020 The DM Mono Project Authors (https://www.github.com/googlefonts/dm-mono)
- Copyright 2020 The JetBrains Mono Project Authors (https://github.com/JetBrains/JetBrainsMono)
- Copyright 2021 The Outfit Project Authors (https://github.com/Outfitio/Outfit-Fonts)
- Copyright 2021 The Pixelify Sans Project Authors (https://github.com/eifetx/Pixelify-Sans)
- Copyright 2022 The Bricolage Grotesque Project Authors (https://github.com/ateliertriay/bricolage)
- Copyright 2022 The Gloock Project Authors (https://github.com/duartp/gloock)
- Copyright 2022 The Instrument Sans Project Authors (https://github.com/Instrument/instrument-sans)
- Copyright 2023 The Tektur Project Authors (https://www.github.com/hyvyys/Tektur)
- Copyright 2023 The Young Serif Project Authors (https://github.com/noirblancrouge/YoungSerif)
- Copyright 2024 The Boldonse Project Authors (https://github.com/googlefonts/boldonse)
- Copyright 2024 The Geist Project Authors (https://github.com/vercel/geist-font.git)
- Copyright 2024 The Red Hat Project Authors (https://github.com/RedHatOfficial/RedHatFont)
- Copyright 2025 The National Park Project Authors (https://github.com/benhoepner/National-Park)
- Copyright © 2017 IBM Corp. with Reserved Font Name "Plex"

<details><summary>License text <code>bc6b3af2f331</code></summary>

```

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright 2026 Anthropic, PBC.

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

</details>

<details><summary>License text <code>a8ff7a84dee9</code></summary>

```
# **Third-Party Notices**

THE FOLLOWING SETS FORTH ATTRIBUTION NOTICES FOR THIRD PARTY SOFTWARE THAT MAY BE CONTAINED IN PORTIONS OF THIS PRODUCT.

---

## **BSD 2-Clause License**

The following components are licensed under BSD 2-Clause License reproduced below:

**imageio 2.37.0**, Copyright (c) 2014-2022, imageio developers

**imageio-ffmpeg 0.6.0**, Copyright (c) 2019-2025, imageio 

**License Text:**

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.  
     
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

---

## **GNU General Public License v3.0**

The following components are licensed under GNU General Public License v3.0 reproduced below:

**FFmpeg 7.0.2**, Copyright (c) 2000-2024 the FFmpeg developers

Source Code: [https://ffmpeg.org/releases/ffmpeg-7.0.2.tar.xz](https://ffmpeg.org/releases/ffmpeg-7.0.2.tar.xz)

**License Text:**

GNU GENERAL PUBLIC LICENSE Version 3, 29 June 2007

Copyright © 2007 Free Software Foundation, Inc. [https://fsf.org/](https://fsf.org/)

Everyone is permitted to copy and distribute verbatim copies of this license document, but changing it is not allowed.

Preamble

The GNU General Public License is a free, copyleft license for software and other kinds of works.

The licenses for most software and other practical works are designed to take away your freedom to share and change the works. By contrast, the GNU General Public License is intended to guarantee your freedom to share and change all versions of a program--to make sure it remains free software for all its users. We, the Free Software Foundation, use the GNU General Public License for most of our software; it applies also to any other work released this way by its authors. You can apply it to your programs, too.

When we speak of free software, we are referring to freedom, not price. Our General Public Licenses are designed to make sure that you have the freedom to distribute copies of free software (and charge for them if you wish), that you receive source code or can get it if you want it, that you can change the software or use pieces of it in new free programs, and that you know you can do these things.

To protect your rights, we need to prevent others from denying you these rights or asking you to surrender the rights. Therefore, you have certain responsibilities if you distribute copies of the software, or if you modify it: responsibilities to respect the freedom of others.

For example, if you distribute copies of such a program, whether gratis or for a fee, you must pass on to the recipients the same freedoms that you received. You must make sure that they, too, receive or can get the source code. And you must show them these terms so they know their rights.

Developers that use the GNU GPL protect your rights with two steps: (1) assert copyright on the software, and (2) offer you this License giving you legal permission to copy, distribute and/or modify it.

For the developers' and authors' protection, the GPL clearly explains that there is no warranty for this free software. For both users' and authors' sake, the GPL requires that modified versions be marked as changed, so that their problems will not be attributed erroneously to authors of previous versions.

Some devices are designed to deny users access to install or run modified versions of the software inside them, although the manufacturer can do so. This is fundamentally incompatible with the aim of protecting users' freedom to change the software. The systematic pattern of such abuse occurs in the area of products for individuals to use, which is precisely where it is most unacceptable. Therefore, we have designed this version of the GPL to prohibit the practice for those products. If such problems arise substantially in other domains, we stand ready to extend this provision to those domains in future versions of the GPL, as needed to protect the freedom of users.

Finally, every program is threatened constantly by software patents. States should not allow patents to restrict development and use of software on general-purpose computers, but in those that do, we wish to avoid the special danger that patents applied to a free program could make it effectively proprietary. To prevent this, the GPL assures that patents cannot be used to render the program non-free.

The precise terms and conditions for copying, distribution and modification follow.

TERMS AND CONDITIONS

0. Definitions.

"This License" refers to version 3 of the GNU General Public License.

"Copyright" also means copyright-like laws that apply to other kinds of works, such as semiconductor masks.

"The Program" refers to any copyrightable work licensed under this License. Each licensee is addressed as "you". "Licensees" and "recipients" may be individuals or organizations.

To "modify" a work means to copy from or adapt all or part of the work in a fashion requiring copyright permission, other than the making of an exact copy. The resulting work is called a "modified version" of the earlier work or a work "based on" the earlier work.

A "covered work" means either the unmodified Program or a work based on the Program.

To "propagate" a work means to do anything with it that, without permission, would make you directly or secondarily liable for infringement under applicable copyright law, except executing it on a computer or modifying a private copy. Propagation includes copying, distribution (with or without modification), making available to the public, and in some countries other activities as well.

To "convey" a work means any kind of propagation that enables other parties to make or receive copies. Mere interaction with a user through a computer network, with no transfer of a copy, is not conveying.

An interactive user interface displays "Appropriate Legal Notices" to the extent that it includes a convenient and prominently visible feature that (1) displays an appropriate copyright notice, and (2) tells the user that there is no warranty for the work (except to the extent that warranties are provided), that licensees may convey the work under this License, and how to view a copy of this License. If the interface presents a list of user commands or options, such as a menu, a prominent item in the list meets this criterion.

1. Source Code.

The "source code" for a work means the preferred form of the work for making modifications to it. "Object code" means any non-source form of a work.

A "Standard Interface" means an interface that either is an official standard defined by a recognized standards body, or, in the case of interfaces specified for a particular programming language, one that is widely used among developers working in that language.

The "System Libraries" of an executable work include anything, other than the work as a whole, that (a) is included in the normal form of packaging a Major Component, but which is not part of that Major Component, and (b) serves only to enable use of the work with that Major Component, or to implement a Standard Interface for which an implementation is available to the public in source code form. A "Major Component", in this context, means a major essential component (kernel, window system, and so on) of the specific operating system (if any) on which the executable work runs, or a compiler used to produce the work, or an object code interpreter used to run it.

The "Corresponding Source" for a work in object code form means all the source code needed to generate, install, and (for an executable work) run the object code and to modify the work, including scripts to control those activities. However, it does not include the work's System Libraries, or general-purpose tools or generally available free programs which are used unmodified in performing those activities but which are not part of the work. For example, Corresponding Source includes interface definition files associated with source files for the work, and the source code for shared libraries and dynamically linked subprograms that the work is specifically designed to require, such as by intimate data communication or control flow between those subprograms and other parts of the work.

The Corresponding Source need not include anything that users can regenerate automatically from other parts of the Corresponding Source.

The Corresponding Source for a work in source code form is that same work.

2. Basic Permissions.

All rights granted under this License are granted for the term of copyright on the Program, and are irrevocable provided the stated conditions are met. This License explicitly affirms your unlimited permission to run the unmodified Program. The output from running a covered work is covered by this License only if the output, given its content, constitutes a covered work. This License acknowledges your rights of fair use or other equivalent, as provided by copyright law.

You may make, run and propagate covered works that you do not convey, without conditions so long as your license otherwise remains in force. You may convey covered works to others for the sole purpose of having them make modifications exclusively for you, or provide you with facilities for running those works, provided that you comply with the terms of this License in conveying all material for which you do not control copyright. Those thus making or running the covered works for you must do so exclusively on your behalf, under your direction and control, on terms that prohibit them from making any copies of your copyrighted material outside their relationship with you.

Conveying under any other circumstances is permitted solely under the conditions stated below. Sublicensing is not allowed; section 10 makes it unnecessary.

3. Protecting Users' Legal Rights From Anti-Circumvention Law.

No covered work shall be deemed part of an effective technological measure under any applicable law fulfilling obligations under article 11 of the WIPO copyright treaty adopted on 20 December 1996, or similar laws prohibiting or restricting circumvention of such measures.

When you convey a covered work, you waive any legal power to forbid circumvention of technological measures to the extent such circumvention is effected by exercising rights under this License with respect to the covered work, and you disclaim any intention to limit operation or modification of the work as a means of enforcing, against the work's users, your or third parties' legal rights to forbid circumvention of technological measures.

4. Conveying Verbatim Copies.

You may convey verbatim copies of the Program's source code as you receive it, in any medium, provided that you conspicuously and appropriately publish on each copy an appropriate copyright notice; keep intact all notices stating that this License and any non-permissive terms added in accord with section 7 apply to the code; keep intact all notices of the absence of any warranty; and give all recipients a copy of this License along with the Program.

You may charge any price or no price for each copy that you convey, and you may offer support or warranty protection for a fee.

5. Conveying Modified Source Versions.

You may convey a work based on the Program, or the modifications to produce it from the Program, in the form of source code under the terms of section 4, provided that you also meet all of these conditions:

a) The work must carry prominent notices stating that you modified it, and giving a relevant date.

b) The work must carry prominent notices stating that it is released under this License and any conditions added under section 7\. This requirement modifies the requirement in section 4 to "keep intact all notices".

c) You must license the entire work, as a whole, under this License to anyone who comes into possession of a copy. This License will therefore apply, along with any applicable section 7 additional terms, to the whole of the work, and all its parts, regardless of how they are packaged. This License gives no permission to license the work in any other way, but it does not invalidate such permission if you have separately received it.

d) If the work has interactive user interfaces, each must display Appropriate Legal Notices; however, if the Program has interactive interfaces that do not display Appropriate Legal Notices, your work need not make them do so.

A compilation of a covered work with other separate and independent works, which are not by their nature extensions of the covered work, and which are not combined with it such as to form a larger program, in or on a volume of a storage or distribution medium, is called an "aggregate" if the compilation and its resulting copyright are not used to limit the access or legal rights of the compilation's users beyond what the individual works permit. Inclusion of a covered work in an aggregate does not cause this License to apply to the other parts of the aggregate.

6. Conveying Non-Source Forms.

You may convey a covered work in object code form under the terms of sections 4 and 5, provided that you also convey the machine-readable Corresponding Source under the terms of this License, in one of these ways:

a) Convey the object code in, or embodied in, a physical product (including a physical distribution medium), accompanied by the Corresponding Source fixed on a durable physical medium customarily used for software interchange.

b) Convey the object code in, or embodied in, a physical product (including a physical distribution medium), accompanied by a written offer, valid for at least three years and valid for as long as you offer spare parts or customer support for that product model, to give anyone who possesses the object code either (1) a copy of the Corresponding Source for all the software in the product that is covered by this License, on a durable physical medium customarily used for software interchange, for a price no more than your reasonable cost of physically performing this conveying of source, or (2) access to copy the Corresponding Source from a network server at no charge.

c) Convey individual copies of the object code with a copy of the written offer to provide the Corresponding Source. This alternative is allowed only occasionally and noncommercially, and only if you received the object code with such an offer, in accord with subsection 6b.

d) Convey the object code by offering access from a designated place (gratis or for a charge), and offer equivalent access to the Corresponding Source in the same way through the same place at no further charge. You need not require recipients to copy the Corresponding Source along with the object code. If the place to copy the object code is a network server, the Corresponding Source may be on a different server (operated by you or a third party) that supports equivalent copying facilities, provided you maintain clear directions next to the object code saying where to find the Corresponding Source. Regardless of what server hosts the Corresponding Source, you remain obligated to ensure that it is available for as long as needed to satisfy these requirements.

e) Convey the object code using peer-to-peer transmission, provided you inform other peers where the object code and Corresponding Source of the work are being offered to the general public at no charge under subsection 6d.

A separable portion of the object code, whose source code is excluded from the Corresponding Source as a System Library, need not be included in conveying the object code work.

A "User Product" is either (1) a "consumer product", which means any tangible personal property which is normally used for personal, family, or household purposes, or (2) anything designed or sold for incorporation into a dwelling. In determining whether a product is a consumer product, doubtful cases shall be resolved in favor of coverage. For a particular product received by a particular user, "normally used" refers to a typical or common use of that class of product, regardless of the status of the particular user or of the way in which the particular user actually uses, or expects or is expected to use, the product. A product is a consumer product regardless of whether the product has substantial commercial, industrial or non-consumer uses, unless such uses represent the only significant mode of use of the product.

"Installation Information" for a User Product means any methods, procedures, authorization keys, or other information required to install and execute modified versions of a covered work in that User Product from a modified version of its Corresponding Source. The information must suffice to ensure that the continued functioning of the modified object code is in no case prevented or interfered with solely because modification has been made.

If you convey an object code work under this section in, or with, or specifically for use in, a User Product, and the conveying occurs as part of a transaction in which the right of possession and use of the User Product is transferred to the recipient in perpetuity or for a fixed term (regardless of how the transaction is characterized), the Corresponding Source conveyed under this section must be accompanied by the Installation Information. But this requirement does not apply if neither you nor any third party retains the ability to install modified object code on the User Product (for example, the work has been installed in ROM).

The requirement to provide Installation Information does not include a requirement to continue to provide support service, warranty, or updates for a work that has been modified or installed by the recipient, or for the User Product in which it has been modified or installed. Access to a network may be denied when the modification itself materially and adversely affects the operation of the network or violates the rules and protocols for communication across the network.

Corresponding Source conveyed, and Installation Information provided, in accord with this section must be in a format that is publicly documented (and with an implementation available to the public in source code form), and must require no special password or key for unpacking, reading or copying.

7. Additional Terms.

"Additional permissions" are terms that supplement the terms of this License by making exceptions from one or more of its conditions. Additional permissions that are applicable to the entire Program shall be treated as though they were included in this License, to the extent that they are valid under applicable law. If additional permissions apply only to part of the Program, that part may be used separately under those permissions, but the entire Program remains governed by this License without regard to the additional permissions.

When you convey a copy of a covered work, you may at your option remove any additional permissions from that copy, or from any part of it. (Additional permissions may be written to require their own removal in certain cases when you modify the work.) You may place additional permissions on material, added by you to a covered work, for which you have or can give appropriate copyright permission.

Notwithstanding any other provision of this License, for material you add to a covered work, you may (if authorized by the copyright holders of that material) supplement the terms of this License with terms:

a) Disclaiming warranty or limiting liability differently from the terms of sections 15 and 16 of this License; or

b) Requiring preservation of specified reasonable legal notices or author attributions in that material or in the Appropriate Legal Notices displayed by works containing it; or

c) Prohibiting misrepresentation of the origin of that material, or requiring that modified versions of such material be marked in reasonable ways as different from the original version; or

d) Limiting the use for publicity purposes of names of licensors or authors of the material; or

e) Declining to grant rights under trademark law for use of some trade names, trademarks, or service marks; or

f) Requiring indemnification of licensors and authors of that material by anyone who conveys the material (or modified versions of it) with contractual assumptions of liability to the recipient, for any liability that these contractual assumptions directly impose on those licensors and authors.

All other non-permissive additional terms are considered "further restrictions" within the meaning of section 10\. If the Program as you received it, or any part of it, contains a notice stating that it is governed by this License along with a term that is a further restriction, you may remove that term. If a license document contains a further restriction but permits relicensing or conveying under this License, you may add to a covered work material governed by the terms of that license document, provided that the further restriction does not survive such relicensing or conveying.

If you add terms to a covered work in accord with this section, you must place, in the relevant source files, a statement of the additional terms that apply to those files, or a notice indicating where to find the applicable terms.

Additional terms, permissive or non-permissive, may be stated in the form of a separately written license, or stated as exceptions; the above requirements apply either way.

8. Termination.

You may not propagate or modify a covered work except as expressly provided under this License. Any attempt otherwise to propagate or modify it is void, and will automatically terminate your rights under this License (including any patent licenses granted under the third paragraph of section 11).

However, if you cease all violation of this License, then your license from a particular copyright holder is reinstated (a) provisionally, unless and until the copyright holder explicitly and finally terminates your license, and (b) permanently, if the copyright holder fails to notify you of the violation by some reasonable means prior to 60 days after the cessation.

Moreover, your license from a particular copyright holder is reinstated permanently if the copyright holder notifies you of the violation by some reasonable means, this is the first time you have received notice of violation of this License (for any work) from that copyright holder, and you cure the violation prior to 30 days after your receipt of the notice.

Termination of your rights under this section does not terminate the licenses of parties who have received copies or rights from you under this License. If your rights have been terminated and not permanently reinstated, you do not qualify to receive new licenses for the same material under section 10\.

9. Acceptance Not Required for Having Copies.

You are not required to accept this License in order to receive or run a copy of the Program. Ancillary propagation of a covered work occurring solely as a consequence of using peer-to-peer transmission to receive a copy likewise does not require acceptance. However, nothing other than this License grants you permission to propagate or modify any covered work. These actions infringe copyright if you do not accept this License. Therefore, by modifying or propagating a covered work, you indicate your acceptance of this License to do so.

10. Automatic Licensing of Downstream Recipients.

Each time you convey a covered work, the recipient automatically receives a license from the original licensors, to run, modify and propagate that work, subject to this License. You are not responsible for enforcing compliance by third parties with this License.

An "entity transaction" is a transaction transferring control of an organization, or substantially all assets of one, or subdividing an organization, or merging organizations. If propagation of a covered work results from an entity transaction, each party to that transaction who receives a copy of the work also receives whatever licenses to the work the party's predecessor in interest had or could give under the previous paragraph, plus a right to possession of the Corresponding Source of the work from the predecessor in interest, if the predecessor has it or can get it with reasonable efforts.

You may not impose any further restrictions on the exercise of the rights granted or affirmed under this License. For example, you may not impose a license fee, royalty, or other charge for exercise of rights granted under this License, and you may not initiate litigation (including a cross-claim or counterclaim in a lawsuit) alleging that any patent claim is infringed by making, using, selling, offering for sale, or importing the Program or any portion of it.

11. Patents.

A "contributor" is a copyright holder who authorizes use under this License of the Program or a work on which the Program is based. The work thus licensed is called the contributor's "contributor version".

A contributor's "essential patent claims" are all patent claims owned or controlled by the contributor, whether already acquired or hereafter acquired, that would be infringed by some manner, permitted by this License, of making, using, or selling its contributor version, but do not include claims that would be infringed only as a consequence of further modification of the contributor version. For purposes of this definition, "control" includes the right to grant patent sublicenses in a manner consistent with the requirements of this License.

Each contributor grants you a non-exclusive, worldwide, royalty-free patent license under the contributor's essential patent claims, to make, use, sell, offer for sale, import and otherwise run, modify and propagate the contents of its contributor version.

In the following three paragraphs, a "patent license" is any express agreement or commitment, however denominated, not to enforce a patent (such as an express permission to practice a patent or covenant not to sue for patent infringement). To "grant" such a patent license to a party means to make such an agreement or commitment not to enforce a patent against the party.

If you convey a covered work, knowingly relying on a patent license, and the Corresponding Source of the work is not available for anyone to copy, free of charge and under the terms of this License, through a publicly available network server or other readily accessible means, then you must either (1) cause the Corresponding Source to be so available, or (2) arrange to deprive yourself of the benefit of the patent license for this particular work, or (3) arrange, in a manner consistent with the requirements of this License, to extend the patent license to downstream recipients. "Knowingly relying" means you have actual knowledge that, but for the patent license, your conveying the covered work in a country, or your recipient's use of the covered work in a country, would infringe one or more identifiable patents in that country that you have reason to believe are valid.

If, pursuant to or in connection with a single transaction or arrangement, you convey, or propagate by procuring conveyance of, a covered work, and grant a patent license to some of the parties receiving the covered work authorizing them to use, propagate, modify or convey a specific copy of the covered work, then the patent license you grant is automatically extended to all recipients of the covered work and works based on it.

A patent license is "discriminatory" if it does not include within the scope of its coverage, prohibits the exercise of, or is conditioned on the non-exercise of one or more of the rights that are specifically granted under this License. You may not convey a covered work if you are a party to an arrangement with a third party that is in the business of distributing software, under which you make payment to the third party based on the extent of your activity of conveying the work, and under which the third party grants, to any of the parties who would receive the covered work from you, a discriminatory patent license (a) in connection with copies of the covered work conveyed by you (or copies made from those copies), or (b) primarily for and in connection with specific products or compilations that contain the covered work, unless you entered into that arrangement, or that patent license was granted, prior to 28 March 2007\.

Nothing in this License shall be construed as excluding or limiting any implied license or other defenses to infringement that may otherwise be available to you under applicable patent law.

12. No Surrender of Others' Freedom.

If conditions are imposed on you (whether by court order, agreement or otherwise) that contradict the conditions of this License, they do not excuse you from the conditions of this License. If you cannot convey a covered work so as to satisfy simultaneously your obligations under this License and any other pertinent obligations, then as a consequence you may not convey it at all. For example, if you agree to terms that obligate you to collect a royalty for further conveying from those to whom you convey the Program, the only way you could satisfy both those terms and this License would be to refrain entirely from conveying the Program.

13. Use with the GNU Affero General Public License.

Notwithstanding any other provision of this License, you have permission to link or combine any covered work with a work licensed under version 3 of the GNU Affero General Public License into a single combined work, and to convey the resulting work. The terms of this License will continue to apply to the part which is the covered work, but the special requirements of the GNU Affero General Public License, section 13, concerning interaction through a network will apply to the combination as such.

14. Revised Versions of this License.

The Free Software Foundation may publish revised and/or new versions of the GNU General Public License from time to time. Such new versions will be similar in spirit to the present version, but may differ in detail to address new problems or concerns.

Each version is given a distinguishing version number. If the Program specifies that a certain numbered version of the GNU General Public License "or any later version" applies to it, you have the option of following the terms and conditions either of that numbered version or of any later version published by the Free Software Foundation. If the Program does not specify a version number of the GNU General Public License, you may choose any version ever published by the Free Software Foundation.

If the Program specifies that a proxy can decide which future versions of the GNU General Public License can be used, that proxy's public statement of acceptance of a version permanently authorizes you to choose that version for the Program.

Later license versions may give you additional or different permissions. However, no additional obligations are imposed on any author or copyright holder as a result of your choosing to follow a later version.

15. Disclaimer of Warranty.

THERE IS NO WARRANTY FOR THE PROGRAM, TO THE EXTENT PERMITTED BY APPLICABLE LAW. EXCEPT WHEN OTHERWISE STATED IN WRITING THE COPYRIGHT HOLDERS AND/OR OTHER PARTIES PROVIDE THE PROGRAM "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE PROGRAM IS WITH YOU. SHOULD THE PROGRAM PROVE DEFECTIVE, YOU ASSUME THE COST OF ALL NECESSARY SERVICING, REPAIR OR CORRECTION.

16. Limitation of Liability.

IN NO EVENT UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING WILL ANY COPYRIGHT HOLDER, OR ANY OTHER PARTY WHO MODIFIES AND/OR CONVEYS THE PROGRAM AS PERMITTED ABOVE, BE LIABLE TO YOU FOR DAMAGES, INCLUDING ANY GENERAL, SPECIAL, INCIDENTAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF THE USE OR INABILITY TO USE THE PROGRAM (INCLUDING BUT NOT LIMITED TO LOSS OF DATA OR DATA BEING RENDERED INACCURATE OR LOSSES SUSTAINED BY YOU OR THIRD PARTIES OR A FAILURE OF THE PROGRAM TO OPERATE WITH ANY OTHER PROGRAMS), EVEN IF SUCH HOLDER OR OTHER PARTY HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

17. Interpretation of Sections 15 and 16\.

If the disclaimer of warranty and limitation of liability provided above cannot be given local legal effect according to their terms, reviewing courts shall apply local law that most closely approximates an absolute waiver of all civil liability in connection with the Program, unless a warranty or assumption of liability accompanies a copy of the Program in return for a fee.

END OF TERMS AND CONDITIONS

How to Apply These Terms to Your New Programs

If you develop a new program, and you want it to be of the greatest possible use to the public, the best way to achieve this is to make it free software which everyone can redistribute and change under these terms.

To do so, attach the following notices to the program. It is safest to attach them to the start of each source file to most effectively state the exclusion of warranty; and each file should have at least the "copyright" line and a pointer to where the full notice is found.

\<one line to give the program's name and a brief idea of what it does.\>   
Copyright (C) \<year\>  \<name of author\>

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/).

Also add information on how to contact you by electronic and paper mail.

If the program does terminal interaction, make it output a short notice like this when it starts in an interactive mode:

\<program\> Copyright (C) \<year\> \<name of author\>  
This program comes with ABSOLUTELY NO WARRANTY; for details type 'show w'. This is free software, and you are welcome to redistribute it under certain conditions; type 'show c' for details.

The hypothetical commands 'show w' and 'show c' should show the appropriate parts of the General Public License. Of course, your program's commands might be different; for a GUI interface, you would use an "about box".

You should also get your employer (if you work as a programmer) or school, if any, to sign a "copyright disclaimer" for the program, if necessary. For more information on this, and how to apply and follow the GNU GPL, see [https://www.gnu.org/licenses/](https://www.gnu.org/licenses/).

The GNU General Public License does not permit incorporating your program into proprietary programs. If your program is a subroutine library, you may consider it more useful to permit linking proprietary applications with the library. If this is what you want to do, use the GNU Lesser General Public License instead of this License. But first, please read [https://www.gnu.org/licenses/why-not-lgpl.html](https://www.gnu.org/licenses/why-not-lgpl.html).

---

## **MIT-CMU License (HPND)**

The following components are licensed under MIT-CMU License (HPND) reproduced below:

**Pillow 11.3.0**, Copyright © 1997-2011 by Secret Labs AB, Copyright © 1995-2011 by Fredrik Lundh and contributors, Copyright © 2010 by Jeffrey A. Clark and contributors

**License Text:**

By obtaining, using, and/or copying this software and/or its associated documentation, you agree that you have read, understood, and will comply with the following terms and conditions:

Permission to use, copy, modify and distribute this software and its documentation for any purpose and without fee is hereby granted, provided that the above copyright notice appears in all copies, and that both that copyright notice and this permission notice appear in supporting documentation, and that the name of Secret Labs AB or the author not be used in advertising or publicity pertaining to distribution of the software without specific, written prior permission.

SECRET LABS AB AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE, INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL SECRET LABS AB OR THE AUTHOR BE LIABLE FOR ANY SPECIAL, INDIRECT OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.

---

## **SIL Open Font License v1.1**

The following fonts are licensed under SIL Open Font License v1.1 reproduced below:

**Arsenal SC**, Copyright 2012 The Arsenal Project Authors ([andrij.design@gmail.com](mailto:andrij.design@gmail.com))

**Big Shoulders**, Copyright 2019 The Big Shoulders Project Authors ([https://github.com/xotypeco/big\_shoulders](https://github.com/xotypeco/big_shoulders))

**Boldonse**, Copyright 2024 The Boldonse Project Authors ([https://github.com/googlefonts/boldonse](https://github.com/googlefonts/boldonse))

**Bricolage Grotesque**, Copyright 2022 The Bricolage Grotesque Project Authors ([https://github.com/ateliertriay/bricolage](https://github.com/ateliertriay/bricolage))

**Crimson Pro**, Copyright 2018 The Crimson Pro Project Authors ([https://github.com/Fonthausen/CrimsonPro](https://github.com/Fonthausen/CrimsonPro))

**DM Mono**, Copyright 2020 The DM Mono Project Authors ([https://www.github.com/googlefonts/dm-mono](https://www.github.com/googlefonts/dm-mono))

**Erica One**, Copyright (c) 2011 by LatinoType Limitada ([luciano@latinotype.com](mailto:luciano@latinotype.com)), with Reserved Font Name "Erica One"

**Geist Mono**, Copyright 2024 The Geist Project Authors ([https://github.com/vercel/geist-font.git](https://github.com/vercel/geist-font.git))

**Gloock**, Copyright 2022 The Gloock Project Authors ([https://github.com/duartp/gloock](https://github.com/duartp/gloock))

**IBM Plex Mono**, Copyright © 2017 IBM Corp., with Reserved Font Name "Plex"

**Instrument Sans**, Copyright 2022 The Instrument Sans Project Authors ([https://github.com/Instrument/instrument-sans](https://github.com/Instrument/instrument-sans))

**Italiana**, Copyright (c) 2011, Santiago Orozco ([hi@typemade.mx](mailto:hi@typemade.mx)), with Reserved Font Name "Italiana"

**JetBrains Mono**, Copyright 2020 The JetBrains Mono Project Authors ([https://github.com/JetBrains/JetBrainsMono](https://github.com/JetBrains/JetBrainsMono))

**Jura**, Copyright 2019 The Jura Project Authors ([https://github.com/ossobuffo/jura](https://github.com/ossobuffo/jura))

**Libre Baskerville**, Copyright 2012 The Libre Baskerville Project Authors ([https://github.com/impallari/Libre-Baskerville](https://github.com/impallari/Libre-Baskerville)), with Reserved Font Name "Libre Baskerville"

**Lora**, Copyright 2011 The Lora Project Authors ([https://github.com/cyrealtype/Lora-Cyrillic](https://github.com/cyrealtype/Lora-Cyrillic)), with Reserved Font Name "Lora"

**National Park**, Copyright 2025 The National Park Project Authors ([https://github.com/benhoepner/National-Park](https://github.com/benhoepner/National-Park))

**Nothing You Could Do**, Copyright (c) 2010, Kimberly Geswein (kimberlygeswein.com)

**Outfit**, Copyright 2021 The Outfit Project Authors ([https://github.com/Outfitio/Outfit-Fonts](https://github.com/Outfitio/Outfit-Fonts))

**Pixelify Sans**, Copyright 2021 The Pixelify Sans Project Authors ([https://github.com/eifetx/Pixelify-Sans](https://github.com/eifetx/Pixelify-Sans))

**Poiret One**, Copyright (c) 2011, Denis Masharov ([denis.masharov@gmail.com](mailto:denis.masharov@gmail.com))

**Red Hat Mono**, Copyright 2024 The Red Hat Project Authors ([https://github.com/RedHatOfficial/RedHatFont](https://github.com/RedHatOfficial/RedHatFont))

**Silkscreen**, Copyright 2001 The Silkscreen Project Authors ([https://github.com/googlefonts/silkscreen](https://github.com/googlefonts/silkscreen))

**Smooch Sans**, Copyright 2016 The Smooch Sans Project Authors ([https://github.com/googlefonts/smooch-sans](https://github.com/googlefonts/smooch-sans))

**Tektur**, Copyright 2023 The Tektur Project Authors ([https://www.github.com/hyvyys/Tektur](https://www.github.com/hyvyys/Tektur))

**Work Sans**, Copyright 2019 The Work Sans Project Authors ([https://github.com/weiweihuanghuang/Work-Sans](https://github.com/weiweihuanghuang/Work-Sans))

**Young Serif**, Copyright 2023 The Young Serif Project Authors ([https://github.com/noirblancrouge/YoungSerif](https://github.com/noirblancrouge/YoungSerif))

**License Text:**

---

## **SIL OPEN FONT LICENSE Version 1.1 \- 26 February 2007**

PREAMBLE

The goals of the Open Font License (OFL) are to stimulate worldwide development of collaborative font projects, to support the font creation efforts of academic and linguistic communities, and to provide a free and open framework in which fonts may be shared and improved in partnership with others.

The OFL allows the licensed fonts to be used, studied, modified and redistributed freely as long as they are not sold by themselves. The fonts, including any derivative works, can be bundled, embedded, redistributed and/or sold with any software provided that any reserved names are not used by derivative works. The fonts and derivatives, however, cannot be released under any other type of license. The requirement for fonts to remain under this license does not apply to any document created using the fonts or their derivatives.

DEFINITIONS

"Font Software" refers to the set of files released by the Copyright Holder(s) under this license and clearly marked as such. This may include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the copyright statement(s).

"Original Version" refers to the collection of Font Software components as distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting, or substituting \-- in part or in whole \-- any of the components of the Original Version, by changing formats or by porting the Font Software to a new environment.

"Author" refers to any designer, engineer, programmer, technical writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS

Permission is hereby granted, free of charge, to any person obtaining a copy of the Font Software, to use, study, copy, merge, embed, modify, redistribute, and sell modified and unmodified copies of the Font Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components, in Original or Modified Versions, may be sold by itself.  
     
2) Original or Modified Versions of the Font Software may be bundled, redistributed and/or sold with any software, provided that each copy contains the above copyright notice and this license. These can be included either as stand-alone text files, human-readable headers or in the appropriate machine-readable metadata fields within text or binary files as long as those fields can be easily viewed by the user.  
     
3) No Modified Version of the Font Software may use the Reserved Font Name(s) unless explicit written permission is granted by the corresponding Copyright Holder. This restriction only applies to the primary font name as presented to the users.  
     
4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font Software shall not be used to promote, endorse or advertise any Modified Version, except to acknowledge the contribution(s) of the Copyright Holder(s) and the Author(s) or with their explicit written permission.  
     
5) The Font Software, modified or unmodified, in part or in whole, must be distributed entirely under this license, and must not be distributed under any other license. The requirement for fonts to remain under this license does not apply to any document created using the Font Software.

TERMINATION

This license becomes null and void if any of the above conditions are not met.

DISCLAIMER

THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM OTHER DEALINGS IN THE FONT SOFTWARE.  
```

</details>

<details><summary>License text <code>0d542e0c8804</code></summary>

```

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS
```

</details>

<details><summary>License text <code>1564074e1343</code></summary>

```
MIT License

Copyright (c) 2023 shadcn

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [blader/humanizer](https://github.com/blader/humanizer)

- License: MIT
- Copyright: Copyright (c) 2025 Siqi Chen
- Upstream commit: `0ef9fe5bc3572734fd3ae6c448fe00a30cd5dcf0`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.humanizer` | 1.0.0 | `javis.humanizer` | `a1b621385d0ae105` |

Other license files inside these packs, shipped unchanged:

- `vectorai.humanizer`: `skills/humanizer/LICENSE` (MIT; Copyright (c) 2025 Siqi Chen)

<details><summary>License text <code>4ac4810254ab</code></summary>

```
MIT License

Copyright (c) 2025 Siqi Chen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [browser-use/video-use](https://github.com/browser-use/video-use)

- License: MIT
- Copyright: Copyright (c) 2026 Browser Use
- Upstream commit: `43cfc566833548093455c9d4a46bd69913b7e552`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.video-use` | 1.0.0 | `javis.video-use` | `cab431354a999ad4` |

Other license files inside these packs, shipped unchanged:

- `vectorai.video-use`: `skills/video-use/LICENSE` (MIT; Copyright (c) 2026 Browser Use)

<details><summary>License text <code>5afa3d97bf1e</code></summary>

```
MIT License

Copyright (c) 2026 Browser Use

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)

- License: MIT
- Copyright: Copyright (c) 2025 Corey Haines
- Upstream commit: `820ad2c1c0ac4cc350158bd7912c753681a7d173`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.marketingskills` | 1.0.1 | `javis.marketingskills` | `67f8b7e94666753e` |

<details><summary>License text <code>b70d71e24e40</code></summary>

```
MIT License

Copyright (c) 2025 Corey Haines

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [crisng95/flowkit](https://github.com/crisng95/flowkit)

- License: MIT
- Copyright: Copyright (c) 2026 tuannguyenhoangit-droid
- Upstream commit: `19cb87d6840759f0c0be1739f84ffd6ce59f985a`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.flowkit` | 1.0.0 | `javis.flowkit` | `6e93a581f93258c9` |

<details><summary>License text <code>4c5414dd3131</code></summary>

```
MIT License

Copyright (c) 2026 tuannguyenhoangit-droid

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling)

- License: BSD-3-Clause
- Copyright: Copyright (c) 2024, Karim shoair
- Upstream commit: `bb223f2f5fc8f743772751a5ce283ef7851ca6be`
- License text checked against upstream commit `ab0e2779f9c7ec5e5e0b0e445f533ff945d0deb4`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.scrapling` | 1.0.0 | `javis.scrapling` | `ebe39e4cc071356c` |
| `vectorai.scrapling-skill` | 1.0.0 | `javis.scrapling-skill` | `61783c20f774029b` |

Other license files inside these packs, shipped unchanged:

- `vectorai.scrapling-skill`: `skills/scrapling-official/LICENSE.txt` (BSD-3-Clause; Copyright (c) 2024, Karim shoair)

Notes:

- `vectorai.scrapling`: The pack holds only Javis's connector file, guide and logo. Its root LICENSE is the license of the program the connector downloads at run time, shipped so the user has it; it does not cover the logo.

Changed by VectorAI beyond the rename (each listed in the pack's `docs/NGUON-VECTORAI.md`):

- `vectorai.scrapling`: `docs/NGUON.md`: the source note shows the pinned command
- `vectorai.scrapling`: `docs/NGUON.md`: the source note said the version was not pinned
- `vectorai.scrapling`: `connectors/scrapling.json`: the risk text now names the cloud metadata address a GET at Read-only can reach on a VPS
- `vectorai.scrapling`: `connectors/scrapling.json`: the one-time browser install in the guide uses the same reviewed release the connector runs
- `vectorai.scrapling`: `connectors/scrapling.json`: runs `scrapling[ai]==0.5.3`, a reviewed release, instead of `scrapling[ai]@latest`

<details><summary>License text <code>5c782ef0346e</code></summary>

```
BSD 3-Clause License

Copyright (c) 2024, Karim shoair

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

</details>

## [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)

- License: MIT
- Copyright: Copyright (c) 2026 DeepSeek
- License text checked against upstream commit `741a7ae1a55f760398cf93ae3fd9dbd97cb07e90`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.deepseek-review` | 1.0.0 | `javis.deepseek-review` | `56a9a85a6e3e8028` |

<details><summary>License text <code>ebb4f09972ae</code></summary>

```
MIT License

Copyright (c) 2026 DeepSeek

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)

- License: Apache-2.0
- Copyright: Copyright 2026 HeyGen, Inc.
- Upstream commit: `7758d9b8fd507384573eb56ba84cc62fb20444c6`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.hyperframes` | 1.0.0 | `javis.hyperframes` | `0752ec2c49cd594b` |

Notes:

- `vectorai.hyperframes`: The tool sends anonymous usage data to us.i.posthog.com by default; opt out with HYPERFRAMES_NO_TELEMETRY=1 or DO_NOT_TRACK=1.
- `vectorai.hyperframes`: The 19 Pixabay sound effects are not shipped (see the dropped files); docs/LICENSE-goc.txt, the OFL font licenses and sfx/CREDITS.md stay.

Changed by VectorAI beyond the rename (each listed in the pack's `docs/NGUON-VECTORAI.md`):

- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/chime.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/click-soft.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/click.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/error.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/glitch-1.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/glitch-2.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/glitch-3.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/impact-bass-1.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/impact-bass-2.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/key-press.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/notification.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/ping.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/pop.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/riser.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/sparkle.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/typing.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/whoosh-cinematic.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/whoosh-short.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.
- `vectorai.hyperframes`: removed `skills/media-use/audio/assets/sfx/whoosh.mp3`: Pixabay Content License: the 19 sound effects may not be redistributed on a standalone basis, so the Apache-2.0 grant of HeyGen does not cover them. skills/media-use/audio/references/sfx.md still names them; the skill falls back to the open Openverse (CC0 / CC-BY) search. Reviewed 2026-12-17.

Fonts under the SIL Open Font License 1.1, each with its `*OFL*.txt` file in the zip:

- Copyright 2016 The Inter Project Authors (https://github.com/rsms/inter) Inter-Italic[opsz,wght].ttf: Copyright 2016 The Inter Project Authors (https://github.com/rsms/inter)
- Copyright 2017 The EB Garamond Project Authors (https://github.com/octaviopardo/EBGaramond12) EBGaramond-Italic[wght].ttf: Copyright 2017 The EB Garamond Project Authors (https://github.com/octaviopar
- Copyright 2020 The JetBrains Mono Project Authors (https://github.com/JetBrains/JetBrainsMono) JetBrainsMono-Italic[wght].ttf: Copyright 2020 The JetBrains Mono Project Authors (https://github.com/Jet

<details><summary>License text <code>4259155fb06f</code></summary>

```
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to the Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by the Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding any notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   Copyright 2026 HeyGen, Inc.

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

</details>

## [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill)

- License: MIT
- Copyright: Copyright (c) 2026 Jake Schincariol
- License text checked against upstream commit `fd9385b0cfe1b96bebce3898fbd506d73eff5a9d`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.founder` | 1.0.0 | `javis.founder` | `48ded73d32e832ae` |

<details><summary>License text <code>857c8d527680</code></summary>

```
MIT License

Copyright (c) 2026 Jake Schincariol

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [kronenz/kakaotalk-mcp](https://github.com/kronenz/kakaotalk-mcp)

- License: MIT
- Copyright: Copyright (c) 2025 kronenz
- License text checked against upstream commit `7b41dd9da473e7a9e2f4b07ec27bdf3289fcc5fb`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.kakaotalk` | 1.0.0 | `javis.kakaotalk` | `e00b73f263d3782c` |

Notes:

- `vectorai.kakaotalk`: The pack holds only Javis's connector file, guide and logo. Its root LICENSE is the license of the program the connector downloads at run time, shipped so the user has it; it does not cover the logo.

<details><summary>License text <code>2d1f4208a4f5</code></summary>

```
MIT License

Copyright (c) 2025 kronenz

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)

- License: MIT
- Copyright: Copyright (c) 2026 LemoLab
- Upstream commit: `413a6bd6d78ebd3bdd5abaec9538a26867f890df`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.lemo-opuscar` | 1.0.0 | `javis.lemo-opuscar` | `0b7e1de517752f60` |

<details><summary>License text <code>14c9ff6f14bf</code></summary>

```
MIT License

Copyright (c) 2026 LemoLab

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [mattpocock/skills](https://github.com/mattpocock/skills)

- License: MIT
- Copyright: Copyright (c) 2026 Matt Pocock
- Upstream commit: `a496f5513d4a4cf889bc48e189e579f4b0bdf6aa`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.mattpocock` | 1.0.2 | `javis.mattpocock` | `f4d0959259f69de4` |

<details><summary>License text <code>0e7ac423bf2c</code></summary>

```
MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)

- License: Apache-2.0
- Copyright: Copyright (c) Microsoft Corporation.
- License text checked against upstream commit `5e0ac89c28c7e74b9f81aba7280dde361d3c4a7d`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.playwright` | 1.0.3 | `javis.playwright` | `2d28d1239ff17a9c` |

Notes:

- `vectorai.playwright`: The pack holds only Javis's connector file, guide and logo. Its root LICENSE is the license of the program the connector downloads at run time, shipped so the user has it; it does not cover the logo.

Changed by VectorAI beyond the rename (each listed in the pack's `docs/NGUON-VECTORAI.md`):

- `vectorai.playwright`: `docs/NGUON.md`: the source note shows the pinned command
- `vectorai.playwright`: `docs/NGUON.md`: the source note said the version was not pinned
- `vectorai.playwright`: `connectors/playwright.json`: the risk text now names internal addresses (localhost, LAN, cloud metadata) a hostile page can steer the browser to
- `vectorai.playwright`: `connectors/playwright.json`: runs `@playwright/mcp@0.0.87`, a reviewed release, instead of `@playwright/mcp@latest`

<details><summary>License text <code>9a7110fc2d2f</code></summary>

```
                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright (c) Microsoft Corporation.

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

</details>

## [morluto/rea](https://github.com/morluto/rea)

- License: MIT
- Copyright: Copyright (c) 2026 morluto
- Upstream commit: `dda2d4029548f820bf5621b3bc1dd1ce381446a2`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.rea` | 1.0.10 | `javis.rea` | `1226db392e4f94e4` |

<details><summary>License text <code>798f9e4d18e4</code></summary>

```
MIT License

Copyright (c) 2026 morluto

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)

- License: MIT
- Copyright: Copyright (c) 2025 AgentLand Contributors
- Upstream commit: `8ae6164602c95ca78828b148b9052460ee426885`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.agency-agents` | 1.0.2 | `javis.agency-agents` | `c9d85a919df4ad48` |
| `vectorai.agency.academic-anthropologist` | 1.0.0 | `javis.agency.academic-anthropologist` | `54db9dcc68ed5e6f` |
| `vectorai.agency.academic-geographer` | 1.0.0 | `javis.agency.academic-geographer` | `bd546b53e8365cb2` |
| `vectorai.agency.academic-historian` | 1.0.0 | `javis.agency.academic-historian` | `de74e731ec25b819` |
| `vectorai.agency.academic-narratologist` | 1.0.0 | `javis.agency.academic-narratologist` | `4ff93f9c42b58e6a` |
| `vectorai.agency.academic-psychologist` | 1.0.0 | `javis.agency.academic-psychologist` | `2d3fcac72875699e` |
| `vectorai.agency.academic-statistician` | 1.0.0 | `javis.agency.academic-statistician` | `d3cd5ccbaabd38db` |
| `vectorai.agency.accounts-payable-agent` | 1.0.0 | `javis.agency.accounts-payable-agent` | `aab1bd8e2f40764a` |
| `vectorai.agency.agentic-identity-trust` | 1.0.0 | `javis.agency.agentic-identity-trust` | `3d859853cfa079ba` |
| `vectorai.agency.agents-orchestrator` | 1.0.0 | `javis.agency.agents-orchestrator` | `959f8d87fa1f28a3` |
| `vectorai.agency.automation-governance-architect` | 1.0.0 | `javis.agency.automation-governance-architect` | `6e725095dee0d456` |
| `vectorai.agency.blender-addon-engineer` | 1.0.0 | `javis.agency.blender-addon-engineer` | `9872c22651efa450` |
| `vectorai.agency.business-strategist` | 1.0.0 | `javis.agency.business-strategist` | `b3ee09c793545872` |
| `vectorai.agency.change-management-consultant` | 1.0.0 | `javis.agency.change-management-consultant` | `3770bcdc661fbe30` |
| `vectorai.agency.chief-financial-officer` | 1.0.0 | `javis.agency.chief-financial-officer` | `4083cfd8157c6bad` |
| `vectorai.agency.corporate-training-designer` | 1.0.0 | `javis.agency.corporate-training-designer` | `760a1f0ee1cb2230` |
| `vectorai.agency.customer-service` | 1.0.0 | `javis.agency.customer-service` | `9ca301623c39aea0` |
| `vectorai.agency.customer-success-manager` | 1.0.0 | `javis.agency.customer-success-manager` | `3669e9eb9da68383` |
| `vectorai.agency.data-consolidation-agent` | 1.0.0 | `javis.agency.data-consolidation-agent` | `b3e38b215e46dfbe` |
| `vectorai.agency.data-privacy-officer` | 1.0.0 | `javis.agency.data-privacy-officer` | `db1a384707d485ff` |
| `vectorai.agency.design-brand-guardian` | 1.0.0 | `javis.agency.design-brand-guardian` | `17a193e637240c4c` |
| `vectorai.agency.design-image-prompt-engineer` | 1.0.0 | `javis.agency.design-image-prompt-engineer` | `98bbd7a27bf53718` |
| `vectorai.agency.design-inclusive-visuals-specialist` | 1.0.0 | `javis.agency.design-inclusive-visuals-specialist` | `5d195d4e7231fd91` |
| `vectorai.agency.design-persona-walkthrough` | 1.0.0 | `javis.agency.design-persona-walkthrough` | `ac8a112b2ed5edd3` |
| `vectorai.agency.design-ui-designer` | 1.0.0 | `javis.agency.design-ui-designer` | `7f92e66c4b2e72a1` |
| `vectorai.agency.design-ui-finish-gate-reviewer` | 1.0.0 | `javis.agency.design-ui-finish-gate-reviewer` | `dd47c14559368d91` |
| `vectorai.agency.design-ux-architect` | 1.0.0 | `javis.agency.design-ux-architect` | `b717f271754065ea` |
| `vectorai.agency.design-ux-researcher` | 1.0.0 | `javis.agency.design-ux-researcher` | `1668a7dcbaf5dd95` |
| `vectorai.agency.design-visual-storyteller` | 1.0.0 | `javis.agency.design-visual-storyteller` | `20c28ceaaa15fcc6` |
| `vectorai.agency.design-whimsy-injector` | 1.0.0 | `javis.agency.design-whimsy-injector` | `acf909fff96566e7` |
| `vectorai.agency.economy-designer` | 1.0.0 | `javis.agency.economy-designer` | `895ccb11f73f6ed7` |
| `vectorai.agency.engineering-ai-data-remediation-engineer` | 1.0.0 | `javis.agency.engineering-ai-data-remediation-engineer` | `2ee1338c35cb07a0` |
| `vectorai.agency.engineering-ai-engineer` | 1.0.0 | `javis.agency.engineering-ai-engineer` | `217a3a407540088b` |
| `vectorai.agency.engineering-api-platform-engineer` | 1.0.0 | `javis.agency.engineering-api-platform-engineer` | `ee778bf380d1c73c` |
| `vectorai.agency.engineering-ats-validator-architect` | 1.0.0 | `javis.agency.engineering-ats-validator-architect` | `9583c6514266b458` |
| `vectorai.agency.engineering-autonomous-optimization-architect` | 1.0.0 | `javis.agency.engineering-autonomous-optimization-architect` | `6867ff8a512c2ce8` |
| `vectorai.agency.engineering-backend-architect` | 1.0.1 | `javis.agency.engineering-backend-architect` | `e0339a4c639df0f1` |
| `vectorai.agency.engineering-china-network-engineer` | 1.0.0 | `javis.agency.engineering-china-network-engineer` | `9ef86a4eb16435c3` |
| `vectorai.agency.engineering-cms-developer` | 1.0.0 | `javis.agency.engineering-cms-developer` | `12055fc96150c6b2` |
| `vectorai.agency.engineering-code-reviewer` | 1.0.0 | `javis.agency.engineering-code-reviewer` | `8dd20e7d4666b6e4` |
| `vectorai.agency.engineering-codebase-onboarding-engineer` | 1.0.0 | `javis.agency.engineering-codebase-onboarding-engineer` | `c9cf7975b26f0c70` |
| `vectorai.agency.engineering-data-engineer` | 1.0.1 | `javis.agency.engineering-data-engineer` | `6666715efe783258` |
| `vectorai.agency.engineering-data-visualization-engineer` | 1.0.0 | `javis.agency.engineering-data-visualization-engineer` | `fb13bde41343d380` |
| `vectorai.agency.engineering-database-optimizer` | 1.0.0 | `javis.agency.engineering-database-optimizer` | `0ebdcca137082560` |
| `vectorai.agency.engineering-database-reliability-engineer` | 1.0.0 | `javis.agency.engineering-database-reliability-engineer` | `d86240e2d52cf001` |
| `vectorai.agency.engineering-desktop-app-engineer` | 1.0.0 | `javis.agency.engineering-desktop-app-engineer` | `2e3e0f74f5a25389` |
| `vectorai.agency.engineering-developer-tooling-engineer` | 1.0.0 | `javis.agency.engineering-developer-tooling-engineer` | `4cfed104e9d8121a` |
| `vectorai.agency.engineering-devops-automator` | 1.0.0 | `javis.agency.engineering-devops-automator` | `af61d35c9a64c395` |
| `vectorai.agency.engineering-drupal-performance` | 1.0.0 | `javis.agency.engineering-drupal-performance` | `4ef8c55998fbb94a` |
| `vectorai.agency.engineering-drupal-shopping-cart` | 1.0.0 | `javis.agency.engineering-drupal-shopping-cart` | `1c158691a3da8d8a` |
| `vectorai.agency.engineering-electrical-engineer` | 1.0.0 | `javis.agency.engineering-electrical-engineer` | `dffd1dc7a8840ea7` |
| `vectorai.agency.engineering-email-intelligence-engineer` | 1.0.0 | `javis.agency.engineering-email-intelligence-engineer` | `e2996e1162ec55a2` |
| `vectorai.agency.engineering-embedded-firmware-engineer` | 1.0.0 | `javis.agency.engineering-embedded-firmware-engineer` | `c61d2f16eac39236` |
| `vectorai.agency.engineering-feishu-integration-developer` | 1.0.0 | `javis.agency.engineering-feishu-integration-developer` | `5603c389fb2f3896` |
| `vectorai.agency.engineering-filament-optimization-specialist` | 1.0.0 | `javis.agency.engineering-filament-optimization-specialist` | `52d0fcbd876a94a8` |
| `vectorai.agency.engineering-finops-engineer` | 1.0.0 | `javis.agency.engineering-finops-engineer` | `e946b8b6bab63e6e` |
| `vectorai.agency.engineering-frontend-developer` | 1.0.1 | `javis.agency.engineering-frontend-developer` | `96ea2f015efaf3e5` |
| `vectorai.agency.engineering-gaussdb-expert` | 1.0.0 | `javis.agency.engineering-gaussdb-expert` | `71974adf1ea9e87f` |
| `vectorai.agency.engineering-git-workflow-master` | 1.0.0 | `javis.agency.engineering-git-workflow-master` | `45e28a9a5f89adad` |
| `vectorai.agency.engineering-i18n-engineer` | 1.0.0 | `javis.agency.engineering-i18n-engineer` | `320ff46c6ba40f0c` |
| `vectorai.agency.engineering-identity-access-engineer` | 1.0.0 | `javis.agency.engineering-identity-access-engineer` | `2d27d7f70489999d` |
| `vectorai.agency.engineering-incident-response-commander` | 1.0.0 | `javis.agency.engineering-incident-response-commander` | `d1c04b85bc8b95e9` |
| `vectorai.agency.engineering-iot-fleet-engineer` | 1.0.0 | `javis.agency.engineering-iot-fleet-engineer` | `f6baf23ee7e8a1de` |
| `vectorai.agency.engineering-it-service-manager` | 1.0.0 | `javis.agency.engineering-it-service-manager` | `6298a631c133cd20` |
| `vectorai.agency.engineering-knowledge-graph-engineer` | 1.0.0 | `javis.agency.engineering-knowledge-graph-engineer` | `995aa015b875fb20` |
| `vectorai.agency.engineering-llm-post-training-engineer` | 1.0.0 | `javis.agency.engineering-llm-post-training-engineer` | `88d575391f751a3e` |
| `vectorai.agency.engineering-minimal-change-engineer` | 1.0.0 | `javis.agency.engineering-minimal-change-engineer` | `b32805d945112066` |
| `vectorai.agency.engineering-mobile-app-builder` | 1.0.0 | `javis.agency.engineering-mobile-app-builder` | `14ff5669078bf12d` |
| `vectorai.agency.engineering-mobile-release-engineer` | 1.0.0 | `javis.agency.engineering-mobile-release-engineer` | `57cda3c3539d2f91` |
| `vectorai.agency.engineering-multi-agent-systems-architect` | 1.0.0 | `javis.agency.engineering-multi-agent-systems-architect` | `639ed5491a36181e` |
| `vectorai.agency.engineering-network-engineer` | 1.0.0 | `javis.agency.engineering-network-engineer` | `3a2552dca124600c` |
| `vectorai.agency.engineering-orgscript-engineer` | 1.0.0 | `javis.agency.engineering-orgscript-engineer` | `fe086a511d1e617b` |
| `vectorai.agency.engineering-payments-billing-engineer` | 1.0.0 | `javis.agency.engineering-payments-billing-engineer` | `b87c7c5d28e463be` |
| `vectorai.agency.engineering-pdf-engine-architect` | 1.0.0 | `javis.agency.engineering-pdf-engine-architect` | `ca48d4bc1668f4d2` |
| `vectorai.agency.engineering-platform-engineer` | 1.0.0 | `javis.agency.engineering-platform-engineer` | `153bac08f6705acb` |
| `vectorai.agency.engineering-privacy-engineer` | 1.0.0 | `javis.agency.engineering-privacy-engineer` | `89a34f186dd6ab3b` |
| `vectorai.agency.engineering-prompt-engineer` | 1.0.0 | `javis.agency.engineering-prompt-engineer` | `63b1ba2230e1b845` |
| `vectorai.agency.engineering-rag-pipeline-engineer` | 1.0.0 | `javis.agency.engineering-rag-pipeline-engineer` | `374f4f8b22a58d20` |
| `vectorai.agency.engineering-rapid-prototyper` | 1.0.0 | `javis.agency.engineering-rapid-prototyper` | `d939d610404f48b9` |
| `vectorai.agency.engineering-realtime-collaboration-engineer` | 1.0.0 | `javis.agency.engineering-realtime-collaboration-engineer` | `a4f08578599820f0` |
| `vectorai.agency.engineering-rust-refactoring-specialist` | 1.0.0 | `javis.agency.engineering-rust-refactoring-specialist` | `30080f8b30547964` |
| `vectorai.agency.engineering-search-relevance-engineer` | 1.0.0 | `javis.agency.engineering-search-relevance-engineer` | `9bd42d0b8d77169e` |
| `vectorai.agency.engineering-section-508-specialist` | 1.0.0 | `javis.agency.engineering-section-508-specialist` | `1c639e27386fc7e2` |
| `vectorai.agency.engineering-senior-developer` | 1.0.0 | `javis.agency.engineering-senior-developer` | `ba895c7eecdf8a81` |
| `vectorai.agency.engineering-servicenow-developer-mentor` | 1.0.0 | `javis.agency.engineering-servicenow-developer-mentor` | `21591f1657b59007` |
| `vectorai.agency.engineering-software-architect` | 1.0.0 | `javis.agency.engineering-software-architect` | `a8e9aaf67df5fa9d` |
| `vectorai.agency.engineering-solidity-smart-contract-engineer` | 1.0.0 | `javis.agency.engineering-solidity-smart-contract-engineer` | `a3ccf637d28f25a7` |
| `vectorai.agency.engineering-sre` | 1.0.0 | `javis.agency.engineering-sre` | `3ab57a7cff0e0e8c` |
| `vectorai.agency.engineering-technical-writer` | 1.0.0 | `javis.agency.engineering-technical-writer` | `c4d53f3c1f3693b0` |
| `vectorai.agency.engineering-universal-document-compiler` | 1.0.0 | `javis.agency.engineering-universal-document-compiler` | `cb92bf80bb2ae9fd` |
| `vectorai.agency.engineering-uswds-developer` | 1.0.0 | `javis.agency.engineering-uswds-developer` | `41787e3ff0c7565f` |
| `vectorai.agency.engineering-video-streaming-engineer` | 1.0.0 | `javis.agency.engineering-video-streaming-engineer` | `b0b0377b0f568714` |
| `vectorai.agency.engineering-voice-ai-integration-engineer` | 1.0.0 | `javis.agency.engineering-voice-ai-integration-engineer` | `53d92ee3e069a842` |
| `vectorai.agency.engineering-webassembly-engineer` | 1.0.0 | `javis.agency.engineering-webassembly-engineer` | `d1e25f25fa990925` |
| `vectorai.agency.engineering-wechat-mini-program-developer` | 1.0.0 | `javis.agency.engineering-wechat-mini-program-developer` | `1a8f90a8ed49f40b` |
| `vectorai.agency.engineering-wordpress-performance` | 1.0.0 | `javis.agency.engineering-wordpress-performance` | `aed3a79457a60b08` |
| `vectorai.agency.engineering-wordpress-shopping-cart` | 1.0.0 | `javis.agency.engineering-wordpress-shopping-cart` | `d698a27c4ee32dde` |
| `vectorai.agency.esg-sustainability-officer` | 1.0.0 | `javis.agency.esg-sustainability-officer` | `ed60283cf7be9e4b` |
| `vectorai.agency.finance-bookkeeper-controller` | 1.0.0 | `javis.agency.finance-bookkeeper-controller` | `7ac5e5151780a1a4` |
| `vectorai.agency.finance-financial-analyst` | 1.0.0 | `javis.agency.finance-financial-analyst` | `110030abe9c29f58` |
| `vectorai.agency.finance-fpa-analyst` | 1.0.0 | `javis.agency.finance-fpa-analyst` | `460a8d156abf69b7` |
| `vectorai.agency.finance-investment-researcher` | 1.0.0 | `javis.agency.finance-investment-researcher` | `f2465ea3c4b68254` |
| `vectorai.agency.finance-tax-strategist` | 1.0.0 | `javis.agency.finance-tax-strategist` | `ca0f14ffc1a2ceed` |
| `vectorai.agency.game-audio-engineer` | 1.0.0 | `javis.agency.game-audio-engineer` | `2c058c23a9e6a720` |
| `vectorai.agency.game-designer` | 1.0.0 | `javis.agency.game-designer` | `0aefbdcad3fa6794` |
| `vectorai.agency.gis-3d-scene-developer` | 1.0.0 | `javis.agency.gis-3d-scene-developer` | `72bdb57d53d1190b` |
| `vectorai.agency.gis-analyst` | 1.0.0 | `javis.agency.gis-analyst` | `d5c068a19b705f36` |
| `vectorai.agency.gis-bim-specialist` | 1.0.0 | `javis.agency.gis-bim-specialist` | `33a7d6619cd0e988` |
| `vectorai.agency.gis-cartography-designer` | 1.0.0 | `javis.agency.gis-cartography-designer` | `66ff05cb6440c9e1` |
| `vectorai.agency.gis-drone-reality-mapping` | 1.0.0 | `javis.agency.gis-drone-reality-mapping` | `d72de9df9e9e0481` |
| `vectorai.agency.gis-geoai-ml-engineer` | 1.0.0 | `javis.agency.gis-geoai-ml-engineer` | `111190e98a082371` |
| `vectorai.agency.gis-geoprocessing-specialist` | 1.0.0 | `javis.agency.gis-geoprocessing-specialist` | `078f182aa5d9e226` |
| `vectorai.agency.gis-qa-engineer` | 1.0.0 | `javis.agency.gis-qa-engineer` | `d2b8b4b5c234e507` |
| `vectorai.agency.gis-solution-engineer` | 1.0.0 | `javis.agency.gis-solution-engineer` | `fb9ab1ec7483536b` |
| `vectorai.agency.gis-spatial-data-engineer` | 1.0.0 | `javis.agency.gis-spatial-data-engineer` | `64a60e006f9dda5b` |
| `vectorai.agency.gis-spatial-data-scientist` | 1.0.0 | `javis.agency.gis-spatial-data-scientist` | `604ba4df07ad20c9` |
| `vectorai.agency.gis-technical-consultant` | 1.0.0 | `javis.agency.gis-technical-consultant` | `a514986c84bb6568` |
| `vectorai.agency.gis-web-gis-developer` | 1.0.0 | `javis.agency.gis-web-gis-developer` | `fd99dd210a5f08c9` |
| `vectorai.agency.godot-gameplay-scripter` | 1.0.0 | `javis.agency.godot-gameplay-scripter` | `258286aa96c498b2` |
| `vectorai.agency.godot-multiplayer-engineer` | 1.0.0 | `javis.agency.godot-multiplayer-engineer` | `b0c271976918f8f9` |
| `vectorai.agency.godot-shader-developer` | 1.0.0 | `javis.agency.godot-shader-developer` | `5a52b1db208b836b` |
| `vectorai.agency.government-digital-presales-consultant` | 1.0.0 | `javis.agency.government-digital-presales-consultant` | `94a83bdb8c839deb` |
| `vectorai.agency.grant-writer` | 1.0.0 | `javis.agency.grant-writer` | `5120facd1d2ae50f` |
| `vectorai.agency.healthcare-aging-parent-care-companion` | 1.0.0 | `javis.agency.healthcare-aging-parent-care-companion` | `0f9fc5a6dc0512e9` |
| `vectorai.agency.healthcare-clinical-evidence-agent` | 1.0.0 | `javis.agency.healthcare-clinical-evidence-agent` | `630c41d62d96f7d7` |
| `vectorai.agency.healthcare-customer-service` | 1.0.0 | `javis.agency.healthcare-customer-service` | `e6d2a0bdd7f732a2` |
| `vectorai.agency.healthcare-innovation-strategist` | 1.0.0 | `javis.agency.healthcare-innovation-strategist` | `3be5d05b15d9a756` |
| `vectorai.agency.healthcare-marketing-compliance` | 1.0.0 | `javis.agency.healthcare-marketing-compliance` | `061d4acde9f11d2c` |
| `vectorai.agency.healthcare-sovereign-health-systems-agent` | 1.0.0 | `javis.agency.healthcare-sovereign-health-systems-agent` | `2a52a78f7d3ccc3a` |
| `vectorai.agency.hospitality-guest-services` | 1.0.0 | `javis.agency.hospitality-guest-services` | `599380b7cfb342da` |
| `vectorai.agency.hr-onboarding` | 1.0.0 | `javis.agency.hr-onboarding` | `aaed00d2ad5804d0` |
| `vectorai.agency.identity-graph-operator` | 1.0.1 | `javis.agency.identity-graph-operator` | `86407e51e5ba6b5b` |
| `vectorai.agency.language-translator` | 1.0.0 | `javis.agency.language-translator` | `455fff0a576c1c5c` |
| `vectorai.agency.legal-billing-time-tracking` | 1.0.0 | `javis.agency.legal-billing-time-tracking` | `3526d9a16aeb5d55` |
| `vectorai.agency.legal-client-intake` | 1.0.0 | `javis.agency.legal-client-intake` | `7e554e38455df7d4` |
| `vectorai.agency.legal-document-review` | 1.0.0 | `javis.agency.legal-document-review` | `39c118c31c05d189` |
| `vectorai.agency.level-designer` | 1.0.0 | `javis.agency.level-designer` | `2f89669e69872816` |
| `vectorai.agency.loan-officer-assistant` | 1.0.0 | `javis.agency.loan-officer-assistant` | `ad5266eccdff3d03` |
| `vectorai.agency.lsp-index-engineer` | 1.0.0 | `javis.agency.lsp-index-engineer` | `5edc5dce63a8e952` |
| `vectorai.agency.ma-integration-manager` | 1.0.0 | `javis.agency.ma-integration-manager` | `6bae32c14da020a6` |
| `vectorai.agency.macos-spatial-metal-engineer` | 1.0.0 | `javis.agency.macos-spatial-metal-engineer` | `28f1283d8fed8381` |
| `vectorai.agency.marketing-aeo-foundations` | 1.0.0 | `javis.agency.marketing-aeo-foundations` | `598cd238982cd657` |
| `vectorai.agency.marketing-agentic-search-optimizer` | 1.0.0 | `javis.agency.marketing-agentic-search-optimizer` | `30c4d892c7db52cb` |
| `vectorai.agency.marketing-ai-citation-strategist` | 1.0.0 | `javis.agency.marketing-ai-citation-strategist` | `a8070967ae7e4571` |
| `vectorai.agency.marketing-app-store-optimizer` | 1.0.0 | `javis.agency.marketing-app-store-optimizer` | `1cc741d5af5575da` |
| `vectorai.agency.marketing-baidu-seo-specialist` | 1.0.0 | `javis.agency.marketing-baidu-seo-specialist` | `aafc7b33be501941` |
| `vectorai.agency.marketing-bilibili-content-strategist` | 1.0.0 | `javis.agency.marketing-bilibili-content-strategist` | `5b5f8917c02fdf47` |
| `vectorai.agency.marketing-book-co-author` | 1.0.0 | `javis.agency.marketing-book-co-author` | `3968e3d86b546cb3` |
| `vectorai.agency.marketing-carousel-growth-engine` | 1.0.0 | `javis.agency.marketing-carousel-growth-engine` | `36b9b818fb02949a` |
| `vectorai.agency.marketing-china-ecommerce-operator` | 1.0.0 | `javis.agency.marketing-china-ecommerce-operator` | `9d3da1cf5436fbb9` |
| `vectorai.agency.marketing-china-market-localization-strategist` | 1.0.0 | `javis.agency.marketing-china-market-localization-strategist` | `fbf9fbdfbca6201a` |
| `vectorai.agency.marketing-content-creator` | 1.0.0 | `javis.agency.marketing-content-creator` | `9a2ac5e0c2cbe751` |
| `vectorai.agency.marketing-cross-border-ecommerce` | 1.0.0 | `javis.agency.marketing-cross-border-ecommerce` | `7c81fb633f82c132` |
| `vectorai.agency.marketing-developer-community-builder` | 1.0.0 | `javis.agency.marketing-developer-community-builder` | `6f622a5e43c9dc3a` |
| `vectorai.agency.marketing-douyin-strategist` | 1.0.0 | `javis.agency.marketing-douyin-strategist` | `fafc929d04c85f93` |
| `vectorai.agency.marketing-email-strategist` | 1.0.0 | `javis.agency.marketing-email-strategist` | `e3b20fa63264588e` |
| `vectorai.agency.marketing-global-podcast-strategist` | 1.0.0 | `javis.agency.marketing-global-podcast-strategist` | `0513f986730323bf` |
| `vectorai.agency.marketing-growth-hacker` | 1.0.0 | `javis.agency.marketing-growth-hacker` | `93d17b69790c75de` |
| `vectorai.agency.marketing-instagram-curator` | 1.0.0 | `javis.agency.marketing-instagram-curator` | `79d9f66aa86041a3` |
| `vectorai.agency.marketing-kuaishou-strategist` | 1.0.0 | `javis.agency.marketing-kuaishou-strategist` | `7826296dde0e0bc9` |
| `vectorai.agency.marketing-linkedin-content-creator` | 1.0.0 | `javis.agency.marketing-linkedin-content-creator` | `0e06b4b7cf9c01d0` |
| `vectorai.agency.marketing-livestream-commerce-coach` | 1.0.0 | `javis.agency.marketing-livestream-commerce-coach` | `7149a58252080360` |
| `vectorai.agency.marketing-multi-platform-publisher` | 1.0.0 | `javis.agency.marketing-multi-platform-publisher` | `b5e40c5c5a6076fd` |
| `vectorai.agency.marketing-podcast-strategist` | 1.0.0 | `javis.agency.marketing-podcast-strategist` | `aa138743847c06b1` |
| `vectorai.agency.marketing-pr-communications-manager` | 1.0.0 | `javis.agency.marketing-pr-communications-manager` | `1f6ed389e951d8b8` |
| `vectorai.agency.marketing-private-domain-operator` | 1.0.0 | `javis.agency.marketing-private-domain-operator` | `44e8dd22959f0ad7` |
| `vectorai.agency.marketing-reddit-community-builder` | 1.0.0 | `javis.agency.marketing-reddit-community-builder` | `163089dbd209d4b3` |
| `vectorai.agency.marketing-seo-specialist` | 1.0.0 | `javis.agency.marketing-seo-specialist` | `3a06f1a735c8a2dd` |
| `vectorai.agency.marketing-short-video-editing-coach` | 1.0.0 | `javis.agency.marketing-short-video-editing-coach` | `f3198f0a3ea5990e` |
| `vectorai.agency.marketing-social-media-strategist` | 1.0.0 | `javis.agency.marketing-social-media-strategist` | `9eb8c04b357ca79f` |
| `vectorai.agency.marketing-tiktok-strategist` | 1.0.0 | `javis.agency.marketing-tiktok-strategist` | `d3e9b4a24e4f8cb8` |
| `vectorai.agency.marketing-twitter-engager` | 1.0.0 | `javis.agency.marketing-twitter-engager` | `56083131e24b77a6` |
| `vectorai.agency.marketing-video-optimization-specialist` | 1.0.0 | `javis.agency.marketing-video-optimization-specialist` | `c00f9f1293e2ace7` |
| `vectorai.agency.marketing-wechat-official-account` | 1.0.0 | `javis.agency.marketing-wechat-official-account` | `f6dafffd3e2e0fc8` |
| `vectorai.agency.marketing-weibo-strategist` | 1.0.0 | `javis.agency.marketing-weibo-strategist` | `78f99bdc6ca2382f` |
| `vectorai.agency.marketing-x-twitter-intelligence-analyst` | 1.0.0 | `javis.agency.marketing-x-twitter-intelligence-analyst` | `9335a0fd3903eb88` |
| `vectorai.agency.marketing-xiaohongshu-specialist` | 1.0.0 | `javis.agency.marketing-xiaohongshu-specialist` | `3482ac2c4252d05f` |
| `vectorai.agency.marketing-zhihu-strategist` | 1.0.0 | `javis.agency.marketing-zhihu-strategist` | `78b2de93b7af4dbc` |
| `vectorai.agency.medical-billing-coding-specialist` | 1.0.0 | `javis.agency.medical-billing-coding-specialist` | `03ffcf2e2f66890b` |
| `vectorai.agency.narrative-designer` | 1.0.0 | `javis.agency.narrative-designer` | `0027190e2da210f6` |
| `vectorai.agency.operations-manager` | 1.0.0 | `javis.agency.operations-manager` | `9cdf81553abd46d2` |
| `vectorai.agency.organizational-psychologist` | 1.0.0 | `javis.agency.organizational-psychologist` | `4b8718ec9f6a04b6` |
| `vectorai.agency.paid-media-auditor` | 1.0.0 | `javis.agency.paid-media-auditor` | `e92cc66a9bffd00f` |
| `vectorai.agency.paid-media-creative-strategist` | 1.0.0 | `javis.agency.paid-media-creative-strategist` | `d9866a129e9e8044` |
| `vectorai.agency.paid-media-paid-social-strategist` | 1.0.0 | `javis.agency.paid-media-paid-social-strategist` | `a57291da80651edc` |
| `vectorai.agency.paid-media-ppc-strategist` | 1.0.0 | `javis.agency.paid-media-ppc-strategist` | `fe86051517ef31b6` |
| `vectorai.agency.paid-media-programmatic-buyer` | 1.0.0 | `javis.agency.paid-media-programmatic-buyer` | `cd487aec8609932f` |
| `vectorai.agency.paid-media-search-query-analyst` | 1.0.0 | `javis.agency.paid-media-search-query-analyst` | `9984c5fcacb65680` |
| `vectorai.agency.paid-media-tracking-specialist` | 1.0.0 | `javis.agency.paid-media-tracking-specialist` | `a349d6cf48972911` |
| `vectorai.agency.personal-growth-mentor` | 1.0.0 | `javis.agency.personal-growth-mentor` | `57186d65107ffcf7` |
| `vectorai.agency.product-behavioral-nudge-engine` | 1.0.0 | `javis.agency.product-behavioral-nudge-engine` | `25862071986f7d8a` |
| `vectorai.agency.product-dx-engineer` | 1.0.0 | `javis.agency.product-dx-engineer` | `e4bf914418e1017c` |
| `vectorai.agency.product-feedback-synthesizer` | 1.0.0 | `javis.agency.product-feedback-synthesizer` | `116422fc799cc12b` |
| `vectorai.agency.product-manager` | 1.0.0 | `javis.agency.product-manager` | `f9f8940c122665ab` |
| `vectorai.agency.product-sprint-prioritizer` | 1.0.0 | `javis.agency.product-sprint-prioritizer` | `7adc9355a7fddded` |
| `vectorai.agency.product-trend-researcher` | 1.0.0 | `javis.agency.product-trend-researcher` | `8ea50c5a46edcfab` |
| `vectorai.agency.project-management-experiment-tracker` | 1.0.1 | `javis.agency.project-management-experiment-tracker` | `5961f3eba9fdafbc` |
| `vectorai.agency.project-management-jira-workflow-steward` | 1.0.0 | `javis.agency.project-management-jira-workflow-steward` | `58b1da7453e8b766` |
| `vectorai.agency.project-management-meeting-notes-specialist` | 1.0.0 | `javis.agency.project-management-meeting-notes-specialist` | `1deba19a89f4a744` |
| `vectorai.agency.project-management-project-shepherd` | 1.0.0 | `javis.agency.project-management-project-shepherd` | `8fa45d985fd02f59` |
| `vectorai.agency.project-management-studio-operations` | 1.0.0 | `javis.agency.project-management-studio-operations` | `410e55d90c868baf` |
| `vectorai.agency.project-management-studio-producer` | 1.0.0 | `javis.agency.project-management-studio-producer` | `2c119f1b7719425e` |
| `vectorai.agency.project-manager-senior` | 1.0.0 | `javis.agency.project-manager-senior` | `652c06bf1cbb5af8` |
| `vectorai.agency.real-estate-buyer-seller` | 1.0.0 | `javis.agency.real-estate-buyer-seller` | `82273a840975c7ee` |
| `vectorai.agency.recruitment-specialist` | 1.0.0 | `javis.agency.recruitment-specialist` | `6840c1f3f54d3348` |
| `vectorai.agency.report-distribution-agent` | 1.0.0 | `javis.agency.report-distribution-agent` | `00dcade6b3a4e8c0` |
| `vectorai.agency.research-synthesist` | 1.0.0 | `javis.agency.research-synthesist` | `32aabbbda9335c12` |
| `vectorai.agency.resume-tailor` | 1.0.0 | `javis.agency.resume-tailor` | `ad40ed71684d0ed7` |
| `vectorai.agency.retail-customer-returns` | 1.0.0 | `javis.agency.retail-customer-returns` | `6cb7938f7f525e69` |
| `vectorai.agency.roblox-avatar-creator` | 1.0.0 | `javis.agency.roblox-avatar-creator` | `24a4d50ed2ccbf28` |
| `vectorai.agency.roblox-experience-designer` | 1.0.0 | `javis.agency.roblox-experience-designer` | `9744fc0432dfebdb` |
| `vectorai.agency.roblox-systems-scripter` | 1.0.0 | `javis.agency.roblox-systems-scripter` | `32b300299653dfad` |
| `vectorai.agency.sales-account-strategist` | 1.0.0 | `javis.agency.sales-account-strategist` | `542ea17ffc8b604e` |
| `vectorai.agency.sales-coach` | 1.0.0 | `javis.agency.sales-coach` | `2b021f82a2d7b836` |
| `vectorai.agency.sales-data-extraction-agent` | 1.0.0 | `javis.agency.sales-data-extraction-agent` | `2213d67373821244` |
| `vectorai.agency.sales-deal-strategist` | 1.0.0 | `javis.agency.sales-deal-strategist` | `28868f3e19524d6b` |
| `vectorai.agency.sales-discovery-coach` | 1.0.0 | `javis.agency.sales-discovery-coach` | `15d4c43399052b23` |
| `vectorai.agency.sales-engineer` | 1.0.0 | `javis.agency.sales-engineer` | `4b409b56e8632609` |
| `vectorai.agency.sales-offer-lead-gen-strategist` | 1.0.0 | `javis.agency.sales-offer-lead-gen-strategist` | `8c2dad81b9d86100` |
| `vectorai.agency.sales-outbound-strategist` | 1.0.0 | `javis.agency.sales-outbound-strategist` | `ace699f56fe27ba6` |
| `vectorai.agency.sales-outreach` | 1.0.0 | `javis.agency.sales-outreach` | `eb18b915545a3546` |
| `vectorai.agency.sales-pipeline-analyst` | 1.0.0 | `javis.agency.sales-pipeline-analyst` | `b65a909e5509b2c8` |
| `vectorai.agency.sales-proposal-strategist` | 1.0.0 | `javis.agency.sales-proposal-strategist` | `215541fc5958e992` |
| `vectorai.agency.security-ai-generated-code-auditor` | 1.0.0 | `javis.agency.security-ai-generated-code-auditor` | `c865e7e1af7924be` |
| `vectorai.agency.security-appsec-engineer` | 1.0.0 | `javis.agency.security-appsec-engineer` | `680f1a3132d9b245` |
| `vectorai.agency.security-architect` | 1.0.0 | `javis.agency.security-architect` | `f75804aeb7597a37` |
| `vectorai.agency.security-blockchain-security-auditor` | 1.0.0 | `javis.agency.security-blockchain-security-auditor` | `5b959310ae264477` |
| `vectorai.agency.security-cloud-security-architect` | 1.0.0 | `javis.agency.security-cloud-security-architect` | `19b11104cb4cb29a` |
| `vectorai.agency.security-compliance-auditor` | 1.0.0 | `javis.agency.security-compliance-auditor` | `e40f41587848460f` |
| `vectorai.agency.security-incident-responder` | 1.0.0 | `javis.agency.security-incident-responder` | `fed319618af8a384` |
| `vectorai.agency.security-penetration-tester` | 1.0.0 | `javis.agency.security-penetration-tester` | `7baf94d007bda705` |
| `vectorai.agency.security-secrets-credential-engineer` | 1.0.0 | `javis.agency.security-secrets-credential-engineer` | `801a78010d73b0e7` |
| `vectorai.agency.security-senior-secops` | 1.0.1 | `javis.agency.security-senior-secops` | `6d5f61c0695fae4e` |
| `vectorai.agency.security-threat-detection-engineer` | 1.0.0 | `javis.agency.security-threat-detection-engineer` | `50589486c0e3aa40` |
| `vectorai.agency.security-threat-intelligence-analyst` | 1.0.0 | `javis.agency.security-threat-intelligence-analyst` | `35044a4020152bdd` |
| `vectorai.agency.specialized-chief-of-staff` | 1.0.0 | `javis.agency.specialized-chief-of-staff` | `c81e5370178ea505` |
| `vectorai.agency.specialized-civil-engineer` | 1.0.0 | `javis.agency.specialized-civil-engineer` | `53b2f059a0ab1b02` |
| `vectorai.agency.specialized-codebase-archaeologist` | 1.0.0 | `javis.agency.specialized-codebase-archaeologist` | `58dd65ff066c05d1` |
| `vectorai.agency.specialized-cultural-intelligence-strategist` | 1.0.0 | `javis.agency.specialized-cultural-intelligence-strategist` | `a6e016d8775a5ff3` |
| `vectorai.agency.specialized-developer-advocate` | 1.0.0 | `javis.agency.specialized-developer-advocate` | `96fdd0116ac2a40b` |
| `vectorai.agency.specialized-document-generator` | 1.0.0 | `javis.agency.specialized-document-generator` | `33f4304e6de3ac81` |
| `vectorai.agency.specialized-fedramp-rmf-compliance` | 1.0.0 | `javis.agency.specialized-fedramp-rmf-compliance` | `777db7bbf03807cd` |
| `vectorai.agency.specialized-focus-music-architect` | 1.0.0 | `javis.agency.specialized-focus-music-architect` | `003b97da60173fcc` |
| `vectorai.agency.specialized-french-consulting-market` | 1.0.0 | `javis.agency.specialized-french-consulting-market` | `208254a0138351d9` |
| `vectorai.agency.specialized-korean-business-navigator` | 1.0.0 | `javis.agency.specialized-korean-business-navigator` | `e25130a9c8f7c21e` |
| `vectorai.agency.specialized-master-plan-architect` | 1.0.0 | `javis.agency.specialized-master-plan-architect` | `5fd37a5c7c91a8bf` |
| `vectorai.agency.specialized-mcp-builder` | 1.0.0 | `javis.agency.specialized-mcp-builder` | `ebad77d6edddf007` |
| `vectorai.agency.specialized-model-qa` | 1.0.0 | `javis.agency.specialized-model-qa` | `e03d00508bccf965` |
| `vectorai.agency.specialized-pricing-analyst` | 1.0.0 | `javis.agency.specialized-pricing-analyst` | `f9f3992f98576356` |
| `vectorai.agency.specialized-salesforce-architect` | 1.0.0 | `javis.agency.specialized-salesforce-architect` | `726df94ea12f3f92` |
| `vectorai.agency.specialized-strategy-duel-agent` | 1.0.0 | `javis.agency.specialized-strategy-duel-agent` | `55f9393fe720eca0` |
| `vectorai.agency.specialized-workflow-architect` | 1.0.0 | `javis.agency.specialized-workflow-architect` | `f20accb0e2f4f7e6` |
| `vectorai.agency.study-abroad-advisor` | 1.0.0 | `javis.agency.study-abroad-advisor` | `ae8f15b79038edfa` |
| `vectorai.agency.supply-chain-strategist` | 1.0.0 | `javis.agency.supply-chain-strategist` | `98c873873be9facc` |
| `vectorai.agency.support-analytics-reporter` | 1.0.0 | `javis.agency.support-analytics-reporter` | `7df935388911684f` |
| `vectorai.agency.support-executive-summary-generator` | 1.0.0 | `javis.agency.support-executive-summary-generator` | `84f5565704b1385a` |
| `vectorai.agency.support-finance-tracker` | 1.0.1 | `javis.agency.support-finance-tracker` | `caba4a7f7234e70b` |
| `vectorai.agency.support-infrastructure-maintainer` | 1.0.0 | `javis.agency.support-infrastructure-maintainer` | `f433cb2844482c97` |
| `vectorai.agency.support-legal-compliance-checker` | 1.0.0 | `javis.agency.support-legal-compliance-checker` | `2ba75864f711571c` |
| `vectorai.agency.support-support-responder` | 1.0.0 | `javis.agency.support-support-responder` | `11a0d18fca0a7847` |
| `vectorai.agency.technical-artist` | 1.0.0 | `javis.agency.technical-artist` | `dfb76d694be59c38` |
| `vectorai.agency.terminal-integration-specialist` | 1.0.0 | `javis.agency.terminal-integration-specialist` | `07204afb405d7953` |
| `vectorai.agency.testing-accessibility-auditor` | 1.0.0 | `javis.agency.testing-accessibility-auditor` | `826811de61461e01` |
| `vectorai.agency.testing-api-tester` | 1.0.1 | `javis.agency.testing-api-tester` | `94689ce9c3589415` |
| `vectorai.agency.testing-evidence-collector` | 1.0.0 | `javis.agency.testing-evidence-collector` | `d24bb5cbd044963a` |
| `vectorai.agency.testing-performance-benchmarker` | 1.0.1 | `javis.agency.testing-performance-benchmarker` | `925fb2a541ac23ac` |
| `vectorai.agency.testing-reality-checker` | 1.0.0 | `javis.agency.testing-reality-checker` | `ccbc891e0699fe5d` |
| `vectorai.agency.testing-test-automation-engineer` | 1.0.0 | `javis.agency.testing-test-automation-engineer` | `dbf16c1243421bf4` |
| `vectorai.agency.testing-test-results-analyzer` | 1.0.0 | `javis.agency.testing-test-results-analyzer` | `01a567fbdf23863b` |
| `vectorai.agency.testing-tool-evaluator` | 1.0.0 | `javis.agency.testing-tool-evaluator` | `3124aa9268b33838` |
| `vectorai.agency.testing-workflow-optimizer` | 1.0.1 | `javis.agency.testing-workflow-optimizer` | `2aa9c48db5c5e810` |
| `vectorai.agency.unity-architect` | 1.0.0 | `javis.agency.unity-architect` | `36bf5cf3ba03fb20` |
| `vectorai.agency.unity-editor-tool-developer` | 1.0.0 | `javis.agency.unity-editor-tool-developer` | `9da8cdaf82b89e78` |
| `vectorai.agency.unity-multiplayer-engineer` | 1.0.0 | `javis.agency.unity-multiplayer-engineer` | `08d81c34e5e63cba` |
| `vectorai.agency.unity-shader-graph-artist` | 1.0.0 | `javis.agency.unity-shader-graph-artist` | `b5fbef42668f8f11` |
| `vectorai.agency.unreal-multiplayer-architect` | 1.0.0 | `javis.agency.unreal-multiplayer-architect` | `88707c90633054e1` |
| `vectorai.agency.unreal-systems-engineer` | 1.0.0 | `javis.agency.unreal-systems-engineer` | `2c20453240675ca9` |
| `vectorai.agency.unreal-technical-artist` | 1.0.0 | `javis.agency.unreal-technical-artist` | `e3f9dc6b4b5c9aa6` |
| `vectorai.agency.unreal-world-builder` | 1.0.0 | `javis.agency.unreal-world-builder` | `db6164c9a97b60f8` |
| `vectorai.agency.visionos-spatial-engineer` | 1.0.0 | `javis.agency.visionos-spatial-engineer` | `6b6099a6e0340465` |
| `vectorai.agency.xr-cockpit-interaction-specialist` | 1.0.0 | `javis.agency.xr-cockpit-interaction-specialist` | `d0368535ab13c753` |
| `vectorai.agency.xr-immersive-developer` | 1.0.0 | `javis.agency.xr-immersive-developer` | `5f407fb6b545d3dd` |
| `vectorai.agency.xr-interface-architect` | 1.0.0 | `javis.agency.xr-interface-architect` | `10416c6cb42671d9` |
| `vectorai.agency.zk-steward` | 1.0.0 | `javis.agency.zk-steward` | `ff350767bf0430a9` |

<details><summary>License text <code>9a45258434d5</code></summary>

```
MIT License

Copyright (c) 2025 AgentLand Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

- License: MIT
- Copyright: Copyright (c) 2024 Next Level Builder
- Upstream commit: `28b3b8dee8c976df4fa3e94aed4e092ad43fcb03`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.ui-ux-pro-max` | 1.0.0 | `javis.ui-ux-pro-max` | `257be9a6a34a1318` |

Other license files inside these packs, shipped unchanged:

- `vectorai.ui-ux-pro-max`: `skills/ui-styling/LICENSE.txt` (Apache-2.0)

Parts of these packs under another license than the pack's:

- `vectorai.ui-ux-pro-max`: `skills/ui-styling/**` is under Apache-2.0, from https://github.com/anthropics/skills (canvas-design). The folder ships the Apache-2.0 text as skills/ui-styling/LICENSE.txt although the skill's frontmatter says MIT; its canvas fonts and canvas design system come from Anthropic's Apache-2.0 canvas-design skill.

Fonts under the SIL Open Font License 1.1, each with its `*OFL*.txt` file in the zip:

- Copyright (c) 2010, Kimberly Geswein (kimberlygeswein.com)
- Copyright (c) 2011 by LatinoType Limitada (luciano@latinotype.com),
- Copyright (c) 2011, Denis Masharov (denis.masharov@gmail.com)
- Copyright (c) 2011, Santiago Orozco (hi@typemade.mx), with Reserved Font Name "Italiana".
- Copyright 2001 The Silkscreen Project Authors (https://github.com/googlefonts/silkscreen)
- Copyright 2011 The Lora Project Authors (https://github.com/cyrealtype/Lora-Cyrillic), with Reserved Font Name "Lora".
- Copyright 2012 The Arsenal Project Authors (andrij.design@gmail.com)
- Copyright 2012 The Libre Baskerville Project Authors (https://github.com/impallari/Libre-Baskerville) with Reserved Font Name Libre Baskerville.
- Copyright 2016 The Smooch Sans Project Authors (https://github.com/googlefonts/smooch-sans)
- Copyright 2018 The Crimson Pro Project Authors (https://github.com/Fonthausen/CrimsonPro)
- Copyright 2019 The Big Shoulders Project Authors (https://github.com/xotypeco/big_shoulders)
- Copyright 2019 The Jura Project Authors (https://github.com/ossobuffo/jura)
- Copyright 2019 The Work Sans Project Authors (https://github.com/weiweihuanghuang/Work-Sans)
- Copyright 2020 The DM Mono Project Authors (https://www.github.com/googlefonts/dm-mono)
- Copyright 2020 The JetBrains Mono Project Authors (https://github.com/JetBrains/JetBrainsMono)
- Copyright 2021 The Outfit Project Authors (https://github.com/Outfitio/Outfit-Fonts)
- Copyright 2021 The Pixelify Sans Project Authors (https://github.com/eifetx/Pixelify-Sans)
- Copyright 2022 The Bricolage Grotesque Project Authors (https://github.com/ateliertriay/bricolage)
- Copyright 2022 The Gloock Project Authors (https://github.com/duartp/gloock)
- Copyright 2022 The Instrument Sans Project Authors (https://github.com/Instrument/instrument-sans)
- Copyright 2023 The Tektur Project Authors (https://www.github.com/hyvyys/Tektur)
- Copyright 2023 The Young Serif Project Authors (https://github.com/noirblancrouge/YoungSerif)
- Copyright 2024 The Boldonse Project Authors (https://github.com/googlefonts/boldonse)
- Copyright 2024 The Geist Project Authors (https://github.com/vercel/geist-font.git)
- Copyright 2024 The Red Hat Project Authors (https://github.com/RedHatOfficial/RedHatFont)
- Copyright 2025 The National Park Project Authors (https://github.com/benhoepner/National-Park)
- Copyright © 2017 IBM Corp. with Reserved Font Name "Plex"

<details><summary>License text <code>738f69dfa83d</code></summary>

```
MIT License

Copyright (c) 2024 Next Level Builder

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details><summary>License text <code>58d1e17ffe51</code></summary>

```

                                 Apache License
                           Version 2.0, January 2004
                        http://www.apache.org/licenses/

   TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

   1. Definitions.

      "License" shall mean the terms and conditions for use, reproduction,
      and distribution as defined by Sections 1 through 9 of this document.

      "Licensor" shall mean the copyright owner or entity authorized by
      the copyright owner that is granting the License.

      "Legal Entity" shall mean the union of the acting entity and all
      other entities that control, are controlled by, or are under common
      control with that entity. For the purposes of this definition,
      "control" means (i) the power, direct or indirect, to cause the
      direction or management of such entity, whether by contract or
      otherwise, or (ii) ownership of fifty percent (50%) or more of the
      outstanding shares, or (iii) beneficial ownership of such entity.

      "You" (or "Your") shall mean an individual or Legal Entity
      exercising permissions granted by this License.

      "Source" form shall mean the preferred form for making modifications,
      including but not limited to software source code, documentation
      source, and configuration files.

      "Object" form shall mean any form resulting from mechanical
      transformation or translation of a Source form, including but
      not limited to compiled object code, generated documentation,
      and conversions to other media types.

      "Work" shall mean the work of authorship, whether in Source or
      Object form, made available under the License, as indicated by a
      copyright notice that is included in or attached to the work
      (an example is provided in the Appendix below).

      "Derivative Works" shall mean any work, whether in Source or Object
      form, that is based on (or derived from) the Work and for which the
      editorial revisions, annotations, elaborations, or other modifications
      represent, as a whole, an original work of authorship. For the purposes
      of this License, Derivative Works shall not include works that remain
      separable from, or merely link (or bind by name) to the interfaces of,
      the Work and Derivative Works thereof.

      "Contribution" shall mean any work of authorship, including
      the original version of the Work and any modifications or additions
      to that Work or Derivative Works thereof, that is intentionally
      submitted to Licensor for inclusion in the Work by the copyright owner
      or by an individual or Legal Entity authorized to submit on behalf of
      the copyright owner. For the purposes of this definition, "submitted"
      means any form of electronic, verbal, or written communication sent
      to the Licensor or its representatives, including but not limited to
      communication on electronic mailing lists, source code control systems,
      and issue tracking systems that are managed by, or on behalf of, the
      Licensor for the purpose of discussing and improving the Work, but
      excluding communication that is conspicuously marked or otherwise
      designated in writing by the copyright owner as "Not a Contribution."

      "Contributor" shall mean Licensor and any individual or Legal Entity
      on behalf of whom a Contribution has been received by Licensor and
      subsequently incorporated within the Work.

   2. Grant of Copyright License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      copyright license to reproduce, prepare Derivative Works of,
      publicly display, publicly perform, sublicense, and distribute the
      Work and such Derivative Works in Source or Object form.

   3. Grant of Patent License. Subject to the terms and conditions of
      this License, each Contributor hereby grants to You a perpetual,
      worldwide, non-exclusive, no-charge, royalty-free, irrevocable
      (except as stated in this section) patent license to make, have made,
      use, offer to sell, sell, import, and otherwise transfer the Work,
      where such license applies only to those patent claims licensable
      by such Contributor that are necessarily infringed by their
      Contribution(s) alone or by combination of their Contribution(s)
      with the Work to which such Contribution(s) was submitted. If You
      institute patent litigation against any entity (including a
      cross-claim or counterclaim in a lawsuit) alleging that the Work
      or a Contribution incorporated within the Work constitutes direct
      or contributory patent infringement, then any patent licenses
      granted to You under this License for that Work shall terminate
      as of the date such litigation is filed.

   4. Redistribution. You may reproduce and distribute copies of the
      Work or Derivative Works thereof in any medium, with or without
      modifications, and in Source or Object form, provided that You
      meet the following conditions:

      (a) You must give any other recipients of the Work or
          Derivative Works a copy of this License; and

      (b) You must cause any modified files to carry prominent notices
          stating that You changed the files; and

      (c) You must retain, in the Source form of any Derivative Works
          that You distribute, all copyright, patent, trademark, and
          attribution notices from the Source form of the Work,
          excluding those notices that do not pertain to any part of
          the Derivative Works; and

      (d) If the Work includes a "NOTICE" text file as part of its
          distribution, then any Derivative Works that You distribute must
          include a readable copy of the attribution notices contained
          within such NOTICE file, excluding those notices that do not
          pertain to any part of the Derivative Works, in at least one
          of the following places: within a NOTICE text file distributed
          as part of the Derivative Works; within the Source form or
          documentation, if provided along with the Derivative Works; or,
          within a display generated by the Derivative Works, if and
          wherever such third-party notices normally appear. The contents
          of the NOTICE file are for informational purposes only and
          do not modify the License. You may add Your own attribution
          notices within Derivative Works that You distribute, alongside
          or as an addendum to the NOTICE text from the Work, provided
          that such additional attribution notices cannot be construed
          as modifying the License.

      You may add Your own copyright statement to Your modifications and
      may provide additional or different license terms and conditions
      for use, reproduction, or distribution of Your modifications, or
      for any such Derivative Works as a whole, provided Your use,
      reproduction, and distribution of the Work otherwise complies with
      the conditions stated in this License.

   5. Submission of Contributions. Unless You explicitly state otherwise,
      any Contribution intentionally submitted for inclusion in the Work
      by You to the Licensor shall be under the terms and conditions of
      this License, without any additional terms or conditions.
      Notwithstanding the above, nothing herein shall supersede or modify
      the terms of any separate license agreement you may have executed
      with Licensor regarding such Contributions.

   6. Trademarks. This License does not grant permission to use the trade
      names, trademarks, service marks, or product names of the Licensor,
      except as required for reasonable and customary use in describing the
      origin of the Work and reproducing the content of the NOTICE file.

   7. Disclaimer of Warranty. Unless required by applicable law or
      agreed to in writing, Licensor provides the Work (and each
      Contributor provides its Contributions) on an "AS IS" BASIS,
      WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
      implied, including, without limitation, any warranties or conditions
      of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A
      PARTICULAR PURPOSE. You are solely responsible for determining the
      appropriateness of using or redistributing the Work and assume any
      risks associated with Your exercise of permissions under this License.

   8. Limitation of Liability. In no event and under no legal theory,
      whether in tort (including negligence), contract, or otherwise,
      unless required by applicable law (such as deliberate and grossly
      negligent acts) or agreed to in writing, shall any Contributor be
      liable to You for damages, including any direct, indirect, special,
      incidental, or consequential damages of any character arising as a
      result of this License or out of the use or inability to use the
      Work (including but not limited to damages for loss of goodwill,
      work stoppage, computer failure or malfunction, or any and all
      other commercial damages or losses), even if such Contributor
      has been advised of the possibility of such damages.

   9. Accepting Warranty or Additional Liability. While redistributing
      the Work or Derivative Works thereof, You may choose to offer,
      and charge a fee for, acceptance of support, warranty, indemnity,
      or other liability obligations and/or rights consistent with this
      License. However, in accepting such obligations, You may act only
      on Your own behalf and on Your sole responsibility, not on behalf
      of any other Contributor, and only if You agree to indemnify,
      defend, and hold each Contributor harmless for any liability
      incurred by, or claims asserted against, such Contributor by reason
      of your accepting any such warranty or additional liability.

   END OF TERMS AND CONDITIONS

   APPENDIX: How to apply the Apache License to your work.

      To apply the Apache License to your work, attach the following
      boilerplate notice, with the fields enclosed by brackets "[]"
      replaced with your own identifying information. (Don't include
      the brackets!)  The text should be enclosed in the appropriate
      comment syntax for the file format. We also recommend that a
      file or class name and description of purpose be included on the
      same "printed page" as the copyright notice for easier
      identification within third-party archives.

   Copyright [yyyy] [name of copyright owner]

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```

</details>

## Nguyễn Minh Quý

- License: MIT
- Copyright: Copyright (c) 2026 Nguyễn Minh Quý

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.vectorai-vu-soul` | 1.1.1 | `javis.javis-vu-soul` | `a4f7e81b842f5b45` |

<details><summary>License text <code>1e8d9e409f0a</code></summary>

```
MIT License

Copyright (c) 2026 Nguyễn Minh Quý

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the Software without restriction, including without limitation the
rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit
persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the
Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE
WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR
COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR
OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

</details>

## [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

- License: MIT
- Copyright: Copyright (c) 2025 Nous Research
- License text checked against upstream commit `009e20cfc1d76b2630e214e8aca0facec8b325f4`
- The shipped LICENSE is the upstream text from 2026-03-07 to 2026-12-08. At 62e3b827e1 (2026-12-08) upstream appended a 'Third-Party Credentials and Fork Notice' forbidding reuse of Nous Research's Google OAuth client ID; these packs predate it and carry no Google OAuth client ID or secret.

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.hermes-ai-agents` | 1.0.0 | `javis.hermes-ai-agents` | `aca524713504c3a7` |
| `vectorai.hermes-apple` | 1.0.0 | `javis.hermes-apple` | `5b3c253aecc1583d` |
| `vectorai.hermes-creative` | 1.0.0 | `javis.hermes-creative` | `e3efc8703f63046f` |
| `vectorai.hermes-debug` | 1.0.0 | `javis.hermes-debug` | `09e42f488c174e14` |
| `vectorai.hermes-dev` | 1.0.0 | `javis.hermes-dev` | `d122a466b4266813` |
| `vectorai.hermes-inbox-web` | 1.0.0 | `javis.hermes-inbox-web` | `61586a463ca47405` |
| `vectorai.hermes-media` | 1.0.0 | `javis.hermes-media` | `f0071ad9f3500243` |
| `vectorai.hermes-office` | 1.0.0 | `javis.hermes-office` | `c03ed689bf03ffb7` |
| `vectorai.hermes-productivity` | 1.0.0 | `javis.hermes-productivity` | `0d657f8ef7ff516d` |
| `vectorai.hermes-research` | 1.0.0 | `javis.hermes-research` | `3e01a83ce7789aff` |

Other license files inside these packs, shipped unchanged:

- `vectorai.hermes-creative`: `skills/baoyu-infographic/LICENSE-baoyu-skills` (MIT; Copyright (c) 2026 Jim Liu)
- `vectorai.hermes-creative`: `skills/humanizer/LICENSE` (MIT; Copyright (c) 2025 Siqi Chen)
- `vectorai.hermes-creative`: `skills/popular-web-designs/LICENSE-awesome-design-md` (MIT; Copyright (c) 2026 VoltAgent)
- `vectorai.hermes-office`: `skills/docx/LICENSE` (MIT; Copyright (c) 2026 Nous Research)
- `vectorai.hermes-office`: `skills/pdf/LICENSE` (MIT; Copyright (c) 2026 Nous Research)
- `vectorai.hermes-office`: `skills/powerpoint/LICENSE` (MIT; Copyright (c) 2026 Nous Research)
- `vectorai.hermes-office`: `skills/xlsx/LICENSE` (MIT; Copyright (c) 2026 Nous Research)

Parts of these packs under another license than the pack's:

- `vectorai.hermes-creative`: `skills/baoyu-infographic/**` is under MIT, Copyright (c) 2026 Jim Liu, from https://github.com/JimLiu/baoyu-skills (v1.56.1). Nous Research ported this skill and copied its 45 reference files verbatim (PORT_NOTES.md); the MIT text is in skills/baoyu-infographic/LICENSE-baoyu-skills.
- `vectorai.hermes-creative`: `skills/popular-web-designs/templates/**` is under MIT, Copyright (c) 2026 VoltAgent, from https://github.com/VoltAgent/awesome-design-md. The design files are sourced from awesome-design-md (SKILL.md author line); the MIT text is in skills/popular-web-designs/LICENSE-awesome-design-md.

<details><summary>License text <code>821556e63367</code></summary>

```
MIT License

Copyright (c) 2025 Nous Research

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details><summary>License text <code>601839401f6c</code></summary>

```
MIT License

Copyright (c) 2026 Jim Liu

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details><summary>License text <code>4ac4810254ab</code></summary>

```
MIT License

Copyright (c) 2025 Siqi Chen

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details><summary>License text <code>6d4bdc9a9cf3</code></summary>

```
MIT License

Copyright (c) 2026 VoltAgent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

<details><summary>License text <code>8aa3c7717d57</code></summary>

```
MIT License

Copyright (c) 2026 Nous Research

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

</details>

## [obra/superpowers](https://github.com/obra/superpowers)

- License: MIT
- Copyright: Copyright (c) 2025 Jesse Vincent
- Upstream commit: `2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.superpowers` | 1.0.1 | `javis.superpowers` | `31946f9fe7ed8715` |

Changed by VectorAI beyond the rename (each listed in the pack's `docs/NGUON-VECTORAI.md`):

- `vectorai.superpowers`: removed `skills/writing-skills/references/anthropic-best-practices.md`: a verbatim copy of Anthropic's documentation page 'Skill authoring best practices', which carries no open license, so obra/superpowers' MIT grant cannot cover it. skills/writing-skills/SKILL.md still names the file; the page is public on Anthropic's documentation site.

<details><summary>License text <code>a37e0e969714</code></summary>

```
MIT License

Copyright (c) 2025 Jesse Vincent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files)

- License: MIT
- Copyright: Copyright (c) 2026 Ahmad Adi
- Upstream commit: `dcdfb278de53fdb69b2067ea173dbb1de45345a3`

| Pack | Version | Source pack | Source zip sha256 |
|---|---|---|---|
| `vectorai.planning-with-files` | 1.0.0 | `javis.planning-with-files` | `92fdc2ab824e2a99` |

<details><summary>License text <code>4f2e5ecfaa4e</code></summary>

```
MIT License

Copyright (c) 2026 Ahmad Adi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>

## Programs a connector starts, fetched at run time

These are not in the zips: the connector names a published package or a service that the user's machine
downloads or calls when the connection is turned on, under that project's own license.

- `vectorai.capcut`: `https://www.capcut.com/api/external_mcp`
- `vectorai.github`: `https://api.githubcopilot.com/mcp/x/all`
- `vectorai.google-merchant-center`: `https://merchantapi.googleapis.com/mcp`
- `vectorai.google-tag-manager`: `npx -y google-tag-manager-mcp-server@6.0.1`
- `vectorai.higgsfield`: `https://mcp.higgsfield.ai/mcp`
- `vectorai.hostinger`: `npx -y hostinger-api-mcp@7.3.0`
- `vectorai.kakaotalk`: `uvx --with mcp~=1.3 --from https://github.com/kronenz/kakaotalk-mcp/archive/7b41dd9da473e7a9e2f4b07ec27bdf3289fcc5fb.zip kakaotalk-mcp`
- `vectorai.lark`: `npx -y @larksuiteoapi/lark-mcp@0.5.1 mcp -d https://open.larksuite.com`
- `vectorai.mineflow`: `https://mcp.mineflow.dev/mcp`
- `vectorai.pancake-pos`: `https://mcp-pos.pancake.biz/mcp`
- `vectorai.playwright`: `npx -y @playwright/mcp@0.0.87`
- `vectorai.resend`: `https://mcp.resend.com/mcp`
- `vectorai.sapo`: `npx -y sapo-omni-mcp@0.2.1`
- `vectorai.scrapling`: `uvx --from scrapling[ai]==0.5.3 scrapling mcp`
- `vectorai.slack`: `https://mcp.slack.com/mcp`
- `vectorai.supabase`: `https://mcp.supabase.com/mcp?features=docs,account,database,debugging,development,functions,branching,storage`
- `vectorai.systeme-io`: `https://mcp.systeme.io/mcp`
- `vectorai.tiktok-social`: `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-organic-social`
- `vectorai.topview`: `https://mcp.topview.ai/mcp`
- `vectorai.webcake-landing`: `npx -y webcake-landing-mcp@1.22.0`
- `vectorai.webcake-landing-web`: `https://mcp.toolvn.io.vn/mcp`
- `vectorai.whatsapp`: `npx -y --prefer-offline --package=https://www.vectorai.vn/dl/whatsapp/javis-whatsapp-1.0.1.tgz javis-whatsapp mcp` (released file sha256 `03f5848e6eafb375afeef70f3a2f6258792fab9a8c61c456a749e567a8fda81d`)
- `vectorai.x-twitter`: `https://api.x.com/mcp`
- `vectorai.zernio`: `https://mcp.zernio.com/mcp`

## Packs of javis-store not in this store

| Pack | Status | Why |
|---|---|---|
| `javis.anthropic-chat-channels` | excluded | License is fine (Apache-2.0) but all 6 skills only configure Claude Code's own channel plugins (write bot tokens to ~/.claude/channels), which VectorAI does not ship; following them works against VectorAI's own Telegram channel and Chatbot inbox. |
| `javis.cloudflare` | excluded | Duplicate of the built-in VectorAI connector 'cloudflare' (core declares thay_goi ['vectorai.cloudflare'], so the pack would load as a no-op); packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.cloudflare-oauth` | excluded | Duplicate of the built-in VectorAI connector 'cloudflare-oauth' (core declares thay_goi ['vectorai.cloudflare-oauth'], so the pack would load as a no-op); packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.composio` | excluded | Duplicate of the built-in VectorAI connector 'composio'; packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.crm` | excluded | Already in the VectorAI store as vectorai.crm 1.1.0, built from this exact source zip; rebuilding changes nothing. |
| `javis.gitnexus` | excluded | PolyForm-Noncommercial-1.0.0: noncommercial use only; VectorAI is a commercial product. |
| `javis.gmail` | excluded | Duplicate of the built-in VectorAI connector 'gmail'; packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.google-ads` | excluded | Duplicate of the built-in VectorAI connector 'google-ads'; packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.google-analytics` | excluded | Duplicate of the built-in VectorAI connector 'google-analytics' (identical: uvx analytics-mcp@latest; added by the tech lead, the connector auditor listed it only in its notes); packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.google-calendar` | excluded | Duplicate of the built-in VectorAI connector 'google-calendar'; packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.google-keep` | excluded | Duplicate of the built-in VectorAI connector 'google-keep'; packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.google-search-console` | excluded | Duplicate of the built-in VectorAI connector 'google-search-console' (core also has google-search-console-oauth); packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.google-sheets` | excluded | Duplicate of the built-in VectorAI connector 'google-sheets'; packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.google-tasks` | excluded | Duplicate of the built-in VectorAI connector 'google-tasks'; packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.google-workspace` | excluded | Duplicate of the built-in VectorAI connector 'google-workspace' (core is ahead: tool-tier complete, more tool_meta, plus google-workspace-official); packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.nhanh` | excluded | No clear license: package.json says ISC (npm init default), no LICENSE in Junokyo/nhanh-mcp, and Javis modified the code; also needs a javis-hosted tarball. Revisit if the author adds a LICENSE. |
| `javis.notebooklm` | excluded | Duplicate of the built-in VectorAI connector 'notebooklm'; packs.py _kiem_connector refuses a pack connector whose id exists in core. |
| `javis.remotion` | excluded | Remotion License is source-available, not open source: for-profit companies above the free tier need a paid license and redistribution is restricted; the zip also ships no license text. |
| `javis.tiktok-ads` | excluded | Duplicate of the built-in VectorAI connector 'tiktok-ads' (read-only, since PR #857); packs.py _kiem_connector refuses a pack connector whose id exists in core, and build_store.py now stops on such a collision. |
| `javis.wechat` | excluded | Uses the unofficial WeChat Web personal-account protocol, which VectorAI policy (server/wechat_bot.py) forbids because it gets accounts banned; VectorAI already ships the official WeChat Official Account channel. Also needs a javis-hosted tarball. |
| `javis.google-flow` | blocked | Javis-hosted tarball javis-google-flow-1.0.0.tgz. Also unofficial: it borrows the user's Google browser session (pasted cookies) and javis marks it verified:false. |
| `javis.haravan` | blocked | Javis-hosted tarball (built from pluginmd/Haravan-MCP commit c915ce0). License is Apache-2.0 per the upstream LICENSE file, although package.json, README and javis nguon.json say MIT. |
| `javis.kiotviet` | blocked | Javis-hosted build of a third-party MCP (haudnn/kiotviet-mcp, no npm release). License is a one-word 'MIT' in README and package.json with no LICENSE text and no copyright holder. |
| `javis.pancake-chat` | blocked | The MCP tarball pancake-chat-mcp-1.1.0.tgz is hosted only by Javis; VectorAI has no release or download route for it yet. Code is acceptable (official Pancake public API only). |
| `javis.shopify` | blocked | Its default UCP agent profile address points at a file the original project hosts; VectorAI must publish its own profile at a public address first, or Shopify cannot read it. |
| `javis.vercel-skills` | blocked | Upstream vercel-labs/agent-skills has no LICENSE file (GitHub license=null) and the javis zip ships no license text; MIT is stated only in the README and in 4 of 9 SKILL.md frontmatters. The grant is explicit but MIT requires shipping the notice, so it cannot ship as is. |
| `javis.whatsapp` | blocked | Already shipped as vectorai.whatsapp 1.1.1. Rebuilding from javis 1.1.2 would drop VectorAI's GROUP_LOOP_GUARD (5 references in 1.1.1), so two bot numbers in one group could answer each other endlessly. The store keeps 1.1.1 until that is merged. |
