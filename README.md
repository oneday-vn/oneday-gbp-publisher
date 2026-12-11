# OneDay GBP Publisher (AI Agent Skill)

> **AI Agent Skill tự động hóa quy trình soạn thảo & đăng bài Cập nhật (Updates) lên Google Business Profile (GBP) thông qua Browser Subagent, kèm nhật ký chống trùng lặp.**  
> Dùng được cho **mọi doanh nghiệp có hồ sơ Google Maps / GBP** — chia sẻ miễn phí bởi **[OneDay Software (oneday.vn)](https://oneday.vn/ai-skills-plugins/)**.

---

## 1. Dùng làm gì?
- **Duy trì hồ sơ Google Maps hoạt động đều đặn:** Tự động chọn bài viết/sản phẩm mới trên website của bạn để đăng thành bản **Cập nhật (Updates)** lên Google Business Profile (1–2 lần/tuần).
- **Tối ưu hiển thị trên Google Search & Maps:** Bài viết được viết ngắn gọn đúng chuẩn **`80–130` từ**, có nút CTA (**Tìm hiểu thêm / Đặt ngay**) trỏ thẳng về trang đích trên website.
- **Chống đăng trùng lặp:** Lưu lịch sử từng bài đã đăng vào `gbp-log.md` để các lần chạy sau không đăng lại nội dung cũ.

---

## 2. Cài đặt & Cấu hình

### Bước 1: Cài đặt Skill vào AI Agent
Copy thư mục `oneday-gbp-publisher` (chứa `SKILL.md`) vào dự án của bạn:
- **Antigravity / Gemini:** `<thu-muc-du-an>/.agents/skills/oneday-gbp-publisher/` (hoặc `~/.gemini/config/skills/oneday-gbp-publisher/`).

### Bước 2: Tạo file nhật ký & thư mục ảnh trong Workspace
1. Copy file `gbp-log.example.md` thành `gbp-log.md` ở thư mục gốc dự án.
2. Tạo thư mục `assets/gbp/` ngay trong workspace dự án và chép sẵn 3–5 ảnh sản phẩm/dịch vụ (`.webp`, `.png`, `.jpg`) vào đó.
   > *Mẹo quan trọng:* Browser Subagent chỉ được phép đọc/upload ảnh nằm **bên trong workspace dự án**, nên cần đặt ảnh trong `assets/gbp/`.

### Bước 3: Đăng nhập Google Business Profile trên Chrome
Mở Chrome và đăng nhập sẵn tài khoản Google quản trị tại `https://business.google.com/locations`.

---

## 3. Cách thực hiện & Ví dụ mẫu

### Bước thực hiện
1. Ra lệnh cho AI Agent đọc `SKILL.md`, kiểm tra `gbp-log.md`, chọn 1 URL sản phẩm/bài viết chưa từng đăng.
2. AI soạn nội dung `80–130` từ, chọn 1 ảnh trong `assets/gbp/`, mở `https://business.google.com/locations` qua Browser Subagent và bấm **Đăng (Post)**.
3. AI tự ghi thêm dòng mới vào `gbp-log.md`.

### Ví dụ Prompt mẫu (Chạy tay hoặc đặt lịch Cron)
```text
Hãy dùng skill oneday-gbp-publisher để đăng 1 bài Cập nhật mới lên Google Business Profile cho hồ sơ "Công ty ABC":
1. Kiểm tra file ./gbp-log.md để tránh trùng các bài đã đăng.
2. Chọn 1 bài mới trên website https://example.com/ và soạn nội dung 80-130 từ (đúng thông tin thật, không nhồi nhét hashtag).
3. Đính kèm ảnh ./assets/gbp/product-demo.webp, chọn nút "Tìm hiểu thêm" trỏ về URL bài viết.
4. Gọi Browser Subagent đăng lên https://business.google.com/locations và cập nhật kết quả vào ./gbp-log.md.
```

### Ví dụ Nội dung GBP Post Mẫu (~105 từ)
```text
Doanh nghiệp bạn vẫn đang tổng hợp đơn hàng và chấm công nhân viên thị trường qua nhóm chat và file Excel thủ công?

Giải pháp DMS giúp quản lý toàn bộ tuyến đi thị trường theo thời gian thực:
- Check-in GPS tại điểm bán kèm ảnh trưng bày.
- Lên đơn hàng trực tiếp trên App Mobile, đồng bộ tồn kho tức thì.
- Báo cáo doanh số theo nhân viên, khu vực và từng SKU.

Trải nghiệm miễn phí bản Demo phù hợp với quy trình thực tế của doanh nghiệp bạn!
Hotline/Zalo: 09xx.xxx.xxx | Website: https://example.com/dms/
```
- **Nút hành động:** `Tìm hiểu thêm (Learn more)` -> `https://example.com/dms/`
- **Ảnh đính kèm:** `assets/gbp/product-demo.webp`

---
Phát triển bởi **Công ty TNHH Giải pháp Doanh nghiệp OneDay** — [https://oneday.vn](https://oneday.vn)
