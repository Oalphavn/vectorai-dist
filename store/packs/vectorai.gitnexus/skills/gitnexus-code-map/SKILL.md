---
name: "gitnexus-code-map"
description: "Use the GitNexus code map to understand a repository: where something is defined, who calls it, what a change would affect. Use before editing unfamiliar code when the GitNexus connector is on and the repo has been indexed. Non-commercial use only (PolyForm Noncommercial); for business work use VectorAI's built-in code search instead."
group: "Công cụ"
tags: ["code", "gitnexus", "codebase"]
---

# Bản đồ mã nguồn với GitNexus

GitNexus lập chỉ mục một kho code thành đồ thị (hàm, lớp, ai gọi ai) để hỏi nhanh thay vì đọc từng tệp.

## Giấy phép trước hết

GitNexus chỉ được dùng phi thương mại (PolyForm Noncommercial 1.0.0). Nếu việc đang làm là công việc kinh doanh, **không dùng nó**: dùng tìm kiếm mã có sẵn trong VectorAI và nói rõ lý do với chủ.

## Quy trình

1. `list_repos`: xem kho nào đã lập chỉ mục. Chưa có thì bảo chủ chạy `npx gitnexus@1.6.12 analyze` trong thư mục kho (việc này ghi chỉ mục cạnh kho, bạn không tự chạy nếu chưa được phép).
2. `query`: hỏi bằng ngôn ngữ thường ("đâu xử lý đăng nhập") để ra các điểm vào.
3. `context`: với một hàm hay lớp cụ thể, xem nó là gì và ai dùng nó.
4. `impact` rồi `detect_changes`: trước khi sửa, xem thay đổi chạm tới đâu; sau khi sửa, xem tập thay đổi có đúng ý không.
5. Chỉ khi chủ yêu cầu rõ mới dùng `rename` (sửa tệp thật, cần quyền Toàn quyền).

## Lưu ý

- Chỉ mục có thể cũ so với mã vừa sửa. Nghi ngờ thì đọc lại tệp thật.
- Đừng dán mã của kho riêng tư vào chỗ khác: chỉ mục nằm trên máy này.
