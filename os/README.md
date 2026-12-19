# os/

Tệp phát hành mà mọi bản cài VectorAI OS đọc không cần đăng nhập: số phiên bản, nhật ký cập nhật, thông báo, số
phiên bản giao diện plugin (chỉ hai con số, không có mã), công cụ đồng bộ lịch sử chạy trên máy người dùng, và các
tệp Docker Compose mà hướng dẫn cài dẫn tới. Do `tools/publish_public_files.py` của VectorAI OS chép sang mỗi lần
phát hành, không sửa tay.

Release files every VectorAI OS install reads without signing in: the version number, release notes, announcements,
the plugin API numbers (two numbers, no code), the history sync helper that runs on the user's own machine, and the
Docker Compose files the install guides link to. Copied here by VectorAI OS's `tools/publish_public_files.py` for
each release; never edited by hand.
