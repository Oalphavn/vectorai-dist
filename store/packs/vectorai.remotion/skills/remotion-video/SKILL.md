---
name: "remotion-video"
description: "Make a video from React code with Remotion: create a project, list its compositions, render an mp4 or a still image. Use when the user wants a data-driven or templated video (titles, captions, charts, product cards) built from code. Needs the Remotion connector and, for companies above 3 people, a Remotion Company License."
group: "Sáng tạo"
tags: ["video", "remotion", "react"]
---

# Làm video bằng code với Remotion

Remotion dựng video từ các thành phần React: mỗi khung hình là một trang web ở một thời điểm. Hợp với video có dữ liệu thay đổi (tiêu đề, phụ đề, biểu đồ, thẻ sản phẩm), không hợp với video quay thật cần dựng tay.

## Trước khi bắt đầu

- Kết nối **Remotion** phải đã bật (trang Kết nối). Nếu chưa, bảo chủ cài gói và đọc giấy phép.
- Hỏi chủ một câu về giấy phép nếu chưa rõ: Remotion miễn phí cho cá nhân, công ty vì lợi nhuận tới 3 nhân viên, tổ chức phi lợi nhuận và người đang dùng thử. Công ty lớn hơn cần Company License của Remotion. Không tự quyết thay chủ.

## Quy trình

1. **Tạo dự án** (một lần), bằng lệnh shell, đúng bản đã ghim: `npx create-video@4.0.550`. Chọn mẫu trống. Bản `@remotion/cli` trong dự án phải là 4.0.550.
2. **Viết cảnh** trong `src/`: mỗi video là một `Composition` có `id`, `width`, `height`, `fps`, `durationInFrames`. Dữ liệu động đưa qua `defaultProps`.
3. **Liệt kê** bằng công cụ `remotion_compositions` (thư mục dự án) để chắc id đúng.
4. **Xem thử một khung** bằng `remotion_still` (ảnh png) trước khi dựng cả video: rẻ và bắt lỗi bố cục sớm.
5. **Dựng** bằng `remotion_render` (composition, đường dẫn đầu ra trong dự án, ví dụ `out/video.mp4`). Báo chủ biết việc dựng tốn CPU và có thể mất vài phút.

## Lưu ý

- Đường dẫn đầu ra luôn nằm trong thư mục dự án. Đừng đòi ghi ra ngoài.
- Lần dựng đầu Remotion tự tải trình duyệt Chrome riêng: cần mạng và vài trăm MB.
- Phông chữ tiếng Việt: dùng phông có dấu (ví dụ phông Google tải về dự án), kiểm bằng ảnh một khung.
- Đừng hứa "dựng xong sẽ báo": dựng là một lần gọi công cụ, trả kết quả ngay khi xong hoặc lỗi.

## Khi lỗi

Đọc nguyên văn lỗi công cụ trả về. Lỗi thường gặp: sai id composition, thiếu `package.json`, bản Remotion trong dự án khác 4.0.550, hết thời gian vì video quá dài.
