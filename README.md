# Minh Tuấn & Minh Tâm · Thiệp báo hỷ nhà trai

Website HTML/CSS/JavaScript tĩnh, không cần cài package, build hay backend. Có thể mở [index.html](index.html) trực tiếp để xem nội dung; để phát nhạc, hãy chạy trang qua HTTP hoặc mở bản đã deploy vì một số trình duyệt chặn media trên `file://`.

Thông tin nhà trai: **10:30, Chủ nhật 03/01/2027**, tại **Nhà hàng Phố Mới, Đường Tình Yêu, xã Tứ Kỳ, TP. Hải Phòng**. Nội dung trích tại [content/reference-content.md](content/reference-content.md).

## Cấu trúc

- [config.js](config.js): dữ liệu cặp đôi, bố mẹ, ngày giờ, địa điểm, Maps, ảnh mở đầu, nhạc và endpoint RSVP.
- [index.html](index.html): nội dung HTML đầy đủ để vẫn đọc được khi JavaScript không chạy. Khi đổi thông tin sự kiện, cập nhật cả nội dung dự phòng và metadata tại đây.
- [styles.css](styles.css) và [reference-theme.css](reference-theme.css): giao diện burgundy, Times New Roman, responsive, hỗ trợ giảm chuyển động.
- [app.js](app.js): đếm ngược, mở lời mời, phát/tạm dừng nhạc, tự cuộn, hiệu ứng và Google Calendar.
- [rsvp.js](rsvp.js) và [google-apps-script/Groom.gs](google-apps-script/Groom.gs): gửi xác nhận tham dự tới Google Sheets sau khi cấu hình theo [hướng dẫn](google-apps-script/SETUP.md).
- [images/](images/): ảnh cưới và tài nguyên hiển thị.
- [music/le-duong-music.m4a](music/le-duong-music.m4a): nhạc lễ đường, có nút bật/tắt riêng.

Website này chỉ dành cho tiệc nhà trai; thông tin nhà gái không được dùng cho lịch sự kiện này.

## Kiểm tra

Chạy từ thư mục này, cần Node.js:

```sh
node --check config.js
node --check app.js
node tests/config.test.cjs
node tests/behavior.test.cjs
node tests/rsvp.test.cjs
```

## Deploy

Đẩy toàn bộ thư mục này lên repository. Với GitHub Pages, chọn **Settings → Pages → Deploy from a branch → main → / (root)**. Các đường dẫn tương đối hoạt động trên cả URL repo và custom domain. Chỉ cấu hình domain `tamtuan.love` trong Pages/DNS khi sẵn sàng xuất bản; chưa thêm CNAME hoặc thay đổi DNS.

## Lưu ý

- Ảnh, nhạc, biểu tượng và font Great Vibes đều được lưu cục bộ; giấy phép font tại [vendor/GREAT-VIBES-OFL.txt](vendor/GREAT-VIBES-OFL.txt).
- Nút chỉ đường dùng URL Maps nhà trai cung cấp.
- Nút lịch mở sự kiện điền sẵn trên Google Calendar; giờ kết thúc sau 3 giờ là ước tính, không phải thông tin trong thiệp.
- Mục quà mừng sử dụng hai ảnh QR do gia đình cung cấp trong `images/QR/`; khách có thể mở từng mã riêng.
- RSVP nhà trai lưu vào tab `RSVP_GROOM`. Cần triển khai Apps Script riêng theo [hướng dẫn](google-apps-script/SETUP.md) và điền URL deployment nhà trai vào `RSVP_ENDPOINT`; không sử dụng endpoint của nhà gái.
- Lucide v0.468.0 trong `vendor/` dùng ISC License; giấy phép đi kèm tại [vendor/LICENSE](vendor/LICENSE).