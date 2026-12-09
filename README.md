# vectorai-dist

Kho công khai chứa các gói mã nguồn mở mà VectorAI tải về khi cài trên máy. Mục Releases chứa bản phát hành của gói bên thứ ba, giữ nguyên bản gốc. Thư mục `store/` là kho gói mở rộng của trang Store trong VectorAI: các gói MIT lấy từ javis-store, đã đổi tên cho VectorAI. Không có mã của VectorAI OS ở đây.

Public home of the open-source packages VectorAI downloads when it installs on a machine. Releases hold unmodified releases of third-party packages. The `store/` folder is the pack store behind the Store page in VectorAI: MIT packs taken from javis-store, renamed for VectorAI. No VectorAI OS code lives here.

## Gói hiện có / Packages

| Gói / Package | Bản / Version | Giấy phép / License | Nguồn gốc / Origin |
|---|---|---|---|
| javis-zalo (Zalo CLI và MCP) | 1.15.0 | MIT | [blogminhquy/javis-zalo](https://github.com/blogminhquy/javis-zalo) |
| javis-whatsapp (WhatsApp CLI và MCP) | 1.0.1 | MIT | javis-store, thư mục `mcp-nguon/javis-whatsapp` (tác giả Javis) |

Mỗi bản nằm ở mục Releases, kèm tệp `LICENSE` gốc và `SHA256SUMS` để kiểm tra tệp tải về.

Each release sits under Releases with the original `LICENSE` and a `SHA256SUMS` file to check the download.

## Kho gói / Pack store

Thư mục `store/` (chỉ mục `store/index.json`) do công cụ `tools/store/build_store.py` của VectorAI OS dựng, không sửa tay. Nguồn và giấy phép từng gói: [store/THIRD-PARTY-NOTICES.md](store/THIRD-PARTY-NOTICES.md).

The `store/` folder (index `store/index.json`) is built by VectorAI OS's `tools/store/build_store.py`, never edited by hand. Source and license of each pack: [store/THIRD-PARTY-NOTICES.md](store/THIRD-PARTY-NOTICES.md).

Ghi công và giấy phép: xem [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
