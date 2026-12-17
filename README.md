# Theo dõi kênh Trung Thực Land

Trang theo dõi follower, video và xếp loại các kênh TikTok, Facebook, YouTube của Trung Thực Land.

- Danh sách kênh: `kenh.json` (chuyển từ file Excel DANH SACH KENH.xlsx), kèm mục tiêu video mỗi ngày và người phụ trách.
- GitHub tự chạy `collect.cjs` khoảng 30–60 phút một lần và `history.cjs` 6 giờ một lần (`.github/workflows/collect.yml`), lưu số liệu vào `data/`.
- Trang web (`index.html`) đọc các tệp trong `data/`.
- Facebook cần kết nối mã của tài khoản có quyền trên trang (Nội dung + Thông tin chi tiết): chạy `node fb-setup.cjs`. Mã cất trong Settings > Secrets (`FB_PAGE_TOKENS`), không bao giờ ghi vào kho.
