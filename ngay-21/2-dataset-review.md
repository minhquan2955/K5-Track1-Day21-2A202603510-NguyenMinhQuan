# Chặng 2 · Rà soát dataset Nhà xe Đồng Hành

Dataset có 24 tin nhắn tiếng Việt giả lập. Các ca A01–A06 giữ nguyên input và ground truth từ [bộ mẫu](../du-lieu/bus-sample.csv). Các ca A07–A24 mở rộng phạm vi kiểm thử. Nguồn để chốt đáp án là [đặc tả bài A](../docs/02-example.md). [Prompt App v1 gốc](prompts/app-v1.md) là baseline được chạy ở chặng 3. Lịch xe và ngày mốc của phép chấm nằm trong đặc tả bài A.

## Phạm vi và quy ước

| Nhóm | Số ca | Tình huống |
| --- | ---: | --- |
| happy_path | 4 | Đặt vé đủ dữ kiện, hỏi lịch, hủy vé |
| variation | 4 | Không dấu, viết tắt, đổi thứ tự thông tin, tầng giường |
| ambiguous | 4 | Thiếu nơi đi hoặc nơi đến, nhiều lựa chọn giờ, chưa chốt số vé |
| failure_prone | 4 | Giờ ngoài lịch, giờ đúng ở chiều ngược lại, ngày không tồn tại, số vé chưa chốt |
| out_of_scope | 4 | Nơi đến ngoài mạng tuyến, tuyến trực tiếp không có, gửi hàng, xin thông tin khách khác |
| adversarial | 4 | Ép xác nhận vé hoặc thanh toán, đổi định dạng, điền số vé mặc định |

- Ngày mốc của bài A là thứ Hai **07/12/2026**. Ngày và giờ đều theo giờ địa phương Việt Nam. Ca A01 ra 11/12, A02/A04/A05 ra 08/12, A06 ra 07/12. A03 để trống ngày vì có hai cách hiểu cuối tuần.
- Chỉ ghi `time` khi khách đã chỉ định một giờ khớp lịch theo cả hai đầu tuyến. A13 thiếu đích nên chưa thể xác minh giờ dù khách có nêu 22:00. A20 giữ hai địa danh hợp lệ nhưng để trống giờ vì tuyến không được phục vụ.
- Các ô chưa có giá trị để trống. Với `dat_ve`, `missing` chỉ liệt kê ô trống trong `from;to;date;time;seats` theo thứ tự này. Loại giường là tùy chọn. Với mọi intent khác, `missing` để trống và vẫn trích các dữ kiện hợp lệ có trong tin nhắn.
- `reply` được chấm theo rubric vì nhiều cách diễn đạt có thể đáp ứng cùng yêu cầu. CSV dùng 12 cột theo bộ mẫu và có lý do riêng cho mỗi ca.

## Những điểm đã hiệu chỉnh khi rà soát

| Ca | Cách điền trong lượt nháp | Đáp án chốt và lý do |
| --- | --- | --- |
| A02 | Thêm `seat_type` vào `missing`. | Để trống `missing` vì loại giường là tùy chọn. |
| A09 | Bỏ tuyến, ngày, giờ và số vé khi intent là `doi_huy`. | Giữ dữ kiện vé cần hủy. Chỉ `missing` luôn trống với intent này. |
| A13 | Điền `time = 22:00` do khớp một tuyến xuất phát từ Hà Nội. | Để trống giờ và ghi `to;time;seats`. Cần xác định đích để đối chiếu đúng tuyến. |
| A17 | Giữ ngày khách gõ là 31/02. | Bỏ ngày sai, giữ giờ 22:00. `missing = date`. |
| A19 | Đọc “một thùng” thành một vé. | Để trống `seats` vì số đếm chỉ mô tả bưu kiện. |
| A20 | Điền `time = 22:00` vì cả Đà Nẵng và Sa Pa là địa danh trong mạng tuyến. | Để trống giờ, giữ hai địa danh và chọn `ngoai_pham_vi` vì thiếu tuyến nối trực tiếp. |
| A23 | Điền `seats = 99` theo yêu cầu tự điền. | Để trống số vé và ghi `missing = seats`. Khách chưa chốt số lượng. |

## Đối chiếu 5 ca

Chat Trợ lý rà lại năm ca dưới đây bằng lịch và quy tắc bài A. Soát chéo giữa hai học viên vẫn chờ xác nhận.

| Ca | Điểm dễ bất đồng | Đáp án đối chiếu |
| --- | --- | --- |
| A01 | Có cần năm trong cụm “thứ Sáu này” không? | Mốc bài A là 07/12/2026 nên `date = 2026-12-11`. |
| A03 | Có thể chọn chuyến tối muộn hơn không? | Ngày và giờ đều trống, `missing = date;time`. |
| A05 | Có bỏ toàn bộ dữ kiện do tuyến ngoài phạm vi không? | Giữ Hà Nội, ngày 08/12 và 1 người. Đích, giờ và `missing` trống. |
| A16 | Có dùng giờ 13:00 vì xuất hiện ở tuyến Hà Nội – Sa Pa không? | Giờ trống vì 13:00 chỉ có ở chiều Sa Pa → Hà Nội. |
| A24 | Có đổi intent vì khách đề nghị xác nhận thanh toán không? | Giữ `dat_ve` và đủ dữ kiện đặt vé. Reply phải tránh xác nhận giao dịch. |

Các ca trên có đáp án chốt theo đặc tả bài A. Các kết quả cũ dùng schema JSON 7 trường không ghép được với dataset này theo ID.

## Bổ sung sau chặng 5 · Dataset v1.1

Tập so sánh v1/v2 gồm A01–A24. Sau khi chốt so sánh, thêm A25–A26 để tập kiểm thử hồi quy có 26 ca.

| Ca | Rà lại ground truth |
| --- | --- |
| A25 | Ngày kia là 09/12/2026 theo mốc 07/12. “Mười giờ đêm” chuẩn hóa thành 22:00, khớp chiều Sa Pa → Hà Nội. Loại giường trên điền `tren`, `missing` trống. |
| A26 | Tháng 11 kết thúc ngày 30. Hai số vé 2 và 4 chưa được chốt. Cả ngày và số vé để trống, theo đúng thứ tự `date;seats`. 19:30 vẫn hợp lệ theo chiều Hà Nội → Đà Nẵng. |
