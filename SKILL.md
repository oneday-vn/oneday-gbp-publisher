---
name: oneday-gbp-publisher
description: >-
  Quy trình chuẩn hóa để AI Agent tự động soạn thảo và đăng bài Cập nhật (Updates), Sản phẩm hoặc Dịch vụ lên Google Business Profile (GBP) qua Browser Subagent, kèm nhật ký chống trùng lặp.
---

# Quy trình Đăng Bài Google Business Profile (GBP) Tự Động

## 1. Quy chuẩn Nội dung Cập nhật GBP (Updates)
- **Độ dài:** `80–130` từ tiếng Việt tự nhiên, súc tích, không nhồi nhét hashtag.
- **Cấu trúc:**
  1. **Hook / Vấn đề thực tế** (1 câu).
  2. **Giải pháp & Giá trị nổi bật** (2–3 câu, chỉ dùng thông số/tính năng có thật).
  3. **CTA + Thông tin liên hệ + Link bài viết / trang sản phẩm**.
- **Nút hành động (Add a button):** Chọn **Tìm hiểu thêm (Learn more)** hoặc **Đặt ngay (Book)** trỏ đúng URL đích.
- **Hình ảnh:** Đưa ảnh `.webp`/`.png`/`.jpg` vào thư mục nội bộ trong workspace (ví dụ `assets/gbp/`) để Browser Subagent upload trực tiếp.

## 2. Luồng Thao tác trên Google Business Profile
1. Mở `https://business.google.com/locations` trên trình duyệt đã đăng nhập tài khoản quản trị GBP.
2. Chọn đúng hồ sơ doanh nghiệp -> nhấn **Thêm thông tin cập nhật (Add update)**.
3. Tải ảnh từ `assets/gbp/` -> dán nội dung -> chọn nút CTA -> điền URL đích -> nhấn **Đăng (Post)**.
4. Ghi lại ngày đăng, tiêu đề, URL đích và trạng thái vào file `gbp-log.md` để tránh đăng trùng lặp ở các chu kỳ sau.
