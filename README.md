# vectorai-dist

Kho công khai chứa các gói mã nguồn mở mà VectorAI tải về khi cài trên máy. Mục Releases chứa bản phát hành của gói bên thứ ba, giấy phép giữ nguyên bản gốc. Thư mục `store/` là kho gói mở rộng của trang Store trong VectorAI: các gói mã nguồn mở, đã đổi tên cho VectorAI. Không có mã của VectorAI OS ở đây.

Public home of the open-source packages VectorAI downloads when it installs on a machine. Releases hold releases of third-party packages with their licenses unchanged. The `store/` folder is the pack store behind the Store page in VectorAI: open-source packs renamed for VectorAI. No VectorAI OS code lives here.

## Gói hiện có / Packages

| Gói / Package | Bản / Version | Giấy phép / License | Nguồn gốc / Origin |
|---|---|---|---|
| vectorai-zalo (Zalo CLI và MCP) | 1.15.0 | MIT | Gói của VectorAI Store, giấy phép MIT giữ nguyên trong tệp `LICENSE` |
| vectorai-whatsapp (WhatsApp CLI và MCP) | 1.0.1 | MIT | Gói của VectorAI Store, giấy phép MIT giữ nguyên trong tệp `LICENSE` |

Mỗi bản nằm ở mục Releases, kèm tệp `LICENSE` gốc và `SHA256SUMS` để kiểm tra tệp tải về.

Each release sits under Releases with the original `LICENSE` and a `SHA256SUMS` file to check the download.

## Kho gói / Pack store

Thư mục `store/` (chỉ mục `store/index.json`) do công cụ `tools/store/build_store.py` của VectorAI OS dựng, không sửa tay. Nguồn và giấy phép từng gói: [store/THIRD-PARTY-NOTICES.md](store/THIRD-PARTY-NOTICES.md).

The `store/` folder (index `store/index.json`) is built by VectorAI OS's `tools/store/build_store.py`, never edited by hand. Source and license of each pack: [store/THIRD-PARTY-NOTICES.md](store/THIRD-PARTY-NOTICES.md).

<!-- vectorai-store:start (tools/store/build_store.py writes this block) -->

| Loại / Kind | Số gói / Packs |
|---|---|
| Trợ lý / Agents | 289 |
| Kỹ năng / Skills | 41 |
| Quy trình / Workflows | 4 |
| Công cụ / Tools | 6 |
| Kết nối / Connectors | 28 |
| Gói gộp / Bundles | 1 |
| **Tổng / Total** | **369** |

| Giấy phép / License | Số gói / Packs |
|---|---|
| Apache-2.0 | 11 |
| BSD-3-Clause | 2 |
| MIT | 356 |

Kỹ năng cùng tên ở nhiều gói / Skills with the same name in several packs. Cài cả hai thì gói cài sau đặt kỹ năng vào thư mục `<tên>-2`, hai kỹ năng cùng tên hiển thị. / Installing both puts the later one in `<name>-2`, with the same display name.

| Kỹ năng / Skill | Gói / Packs |
|---|---|
| `content-strategy` | `vectorai.anthropic-small-business`, `vectorai.marketingskills` |
| `frontend-design` | `vectorai.anthropic-skills`, `vectorai.anthropic-ui-report` |
| `humanizer` | `vectorai.hermes-creative`, `vectorai.humanizer` |
| `lead-triage` | `vectorai.anthropic-sales`, `vectorai.anthropic-small-business` |
| `manim-video` | `vectorai.hermes-creative`, `vectorai.video-use` |
| `seo` | `vectorai.claude-seo`, `vectorai.ecc-marketing` |
| `seo-audit` | `vectorai.anthropic-marketing`, `vectorai.claude-seo`, `vectorai.marketingskills` |
| `skill-creator` | `vectorai.anthropic-claude-setup`, `vectorai.anthropic-skills` |

<!-- vectorai-store:end -->

Ghi công và giấy phép: xem [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
