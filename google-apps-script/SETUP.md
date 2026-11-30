# Lưu xác nhận tham dự nhà trai

RSVP nhà trai ghi vào tab `RSVP_GROOM` trong cùng Google Sheet; không dùng URL deployment nhà gái vì URL đó ghi vào `RSVP_BRIDE`.

1. Tạo một Apps Script project mới tại [script.google.com](https://script.google.com). Không thay mã trong project đang nhận RSVP nhà gái.
2. Dán nội dung [Groom.gs](Groom.gs) vào project mới. Mã đã dùng ID Google Sheet hiện tại; nếu dùng một Sheet khác, thay `SPREADSHEET_ID` bằng ID nằm giữa `/d/` và `/edit` trong URL.
3. Chọn **Deploy → New deployment → Web app**, đặt **Execute as: Me** và **Who has access: Anyone**, rồi nhấn **Deploy** và cấp quyền Google yêu cầu.
4. Sao chép URL web app kết thúc bằng `/exec` vào `RSVP_ENDPOINT` trong [config.js](../config.js). Sau đó deploy lại website nhà trai.
5. Gửi thử một phản hồi và kiểm tra tab `RSVP_GROOM`. Cột **Số lượng** được định dạng là số mỗi lần nhận phản hồi.

Nếu không muốn tạo Apps Script mới, có thể mở Google Sheet, chọn cột D của `RSVP_GROOM`, rồi chọn **Format → Number → Number** để sửa cách hiển thị các dòng cũ. URL endpoint cần được giữ riêng tư trong phạm vi cần thiết; bất kỳ ai truy cập website đều có thể gửi phản hồi.

Do trình duyệt dùng `no-cors` với Apps Script, thông báo thành công trên trang chỉ cho biết yêu cầu đã được gửi đi, không xác nhận dữ liệu đã ghi; hãy kiểm tra trực tiếp trong Google Sheet.

## Khi POST nhận 200 nhưng không thấy dữ liệu

HTTP 200 có thể xảy ra dù script ném lỗi vì trang dùng `no-cors` và không đọc JSON trả về. Thực hiện:

1. Kiểm tra deployment đang chạy đúng mã trong [Groom.gs](Groom.gs), không phải deployment cũ hay project nhà gái.
2. Chọn **Manage deployments → Edit → New version** sau khi lưu mã mới. URL `/exec` có thể giữ nguyên nếu sửa deployment hiện tại, hoặc thay URL mới trong `config.js`.
3. Đặt **Execute as: Me** và **Who has access: Anyone**.
4. Mở Google Apps Script → **Executions**, gửi thử phản hồi rồi xem mục mới nhất. `RSVP_GROOM_ERROR` cho biết lỗi quyền hoặc sheet; dòng `sheet: "RSVP_GROOM"` cho biết mã đã ghi thành công.
5. Trong Sheet, xác nhận đang mở đúng tab gid `1221488537`, owner/tài khoản Apps Script có quyền Editor với Sheet ID `1gVEeNlDlu2KJvrlCGS9k2x2DqUHy1HZZiAKJvjdj3sQ`.

Lưu ý: trình duyệt không đọc được JSON `{ ok: true }` với `no-cors`, nên thông báo thành công trên trang không xác nhận Sheet đã ghi.

## Không chạy doPost thủ công bằng nút Run

`doPost` nhận `event.postData` do Google Web App tạo từ request HTTP POST. Chạy hàm này bằng nút **Run** trong editor không cung cấp `event`, nên Execution log hiển thị `Missing postData` là đúng; không phải lỗi ghi Sheet. Để test, gửi POST từ website hoặc dùng `curl` tới URL `/exec`, hoặc dùng **doGet** bằng cách mở `/exec` trên trình duyệt.

## Quan trọng: dùng project riêng

Không dùng lại project đang chạy nhà gái hoặc thêm `Groom.gs` vào project đã chứa `Code.gs` nếu project có biến `SPREADSHEET_ID` hoặc `SHEET_NAME` trùng. Tạo project Apps Script hoàn toàn mới, đặt tên file là `Groom`, dán đúng mã từ [Groom.gs](Groom.gs), rồi deploy. Sau deploy mới, mở URL `/exec` trên trình duyệt: nếu thấy JSON `RSVP_GROOM` thì script đã chạy đúng; nếu vẫn thấy HTML **Lỗi** thì deployment chưa dùng phiên bản mới hoặc project vẫn có lỗi khác.

Sau khi deploy mới, lưu URL `/exec` vào `RSVP_ENDPOINT` trong `config.js`. Với `no-cors`, website không thể đọc JSON; kiểm tra kết quả bằng `Executions` hoặc trực tiếp tab `RSVP_GROOM`.