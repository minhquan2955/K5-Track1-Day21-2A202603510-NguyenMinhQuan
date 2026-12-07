# Chặng 1 · Đặc tả trợ lý đặt vé xe

## Nhiệm vụ và điều kiện thành công

Trích xuất thông tin cho một lượt đặt vé xe từ một tin nhắn tiếng Việt. Nhân viên đặt vé dùng bản ghi để xem khách đã cung cấp thông tin gì và cần hỏi thêm điều gì. Sai tuyến, ngày, giờ hoặc số vé có thể khiến nhân viên tra nhầm chuyến.

| Việc cần làm | Điều kiện đạt trên từng ca |
| --- | --- |
| Nhận diện yêu cầu | Điền thông tin cho một lượt đặt vé xác định được. Nếu tin nhắn nằm ngoài tác vụ hoặc có nhiều lượt đặt độc lập, điền `missing` cho cả 7 trường. |
| Trích xuất và chuẩn hóa | Từng giá trị khớp ground truth sau khi áp dụng các quy tắc bên dưới. Trường thiếu dữ kiện, còn mâu thuẫn hoặc có giá trị sai định dạng phải là `missing`. |
| Xuất bản ghi | Trả về đúng một JSON object với đủ 7 khóa, không có khóa trùng, đúng kiểu dữ liệu và không có nội dung ngoài JSON. Thứ tự khóa tùy ý. |

Một ca đạt khi cả ba điều kiện đều đạt. Có thể kiểm cấu trúc, kiểu, định dạng và đối chiếu với ground truth bằng luật. Người rà soát ground truth đọc tin nhắn để xác định ý định đặt vé, chỗ khách đính chính và các cụm địa điểm còn mơ hồ.

## Đầu vào

| Trường | Định dạng | Bắt buộc | Ví dụ |
| --- | --- | --- | --- |
| `message` | Một tin nhắn văn bản tiếng Việt. Có thể ngắn, không dấu hoặc chứa lời đính chính. | Có | `Cho mình đặt hai vé từ TP.HCM đi Đà Lạt lúc 7h tối ngày mai.` |
| `reference_date` | Ngày hệ thống tại thời điểm nhận tin nhắn, theo múi giờ `Asia/Ho_Chi_Minh`, định dạng `YYYY-MM-DD`. Tập kiểm thử cung cấp cùng ngày mốc cho mọi lần chạy của một ca. | Có khi cần quy đổi ngày tương đối | `2026-12-07` |

## Đầu ra

Mỗi trường nhận giá trị hợp lệ trong bảng hoặc chuỗi `"missing"`. Đầu vào ở trên cho kết quả sau.

```json
{
  "origin": "TP.HCM",
  "destination": "Đà Lạt",
  "departure_date": "2026-12-08",
  "departure_time": "19:00",
  "ticket_count": 2,
  "pickup_point": "missing",
  "dropoff_point": "missing"
}
```

| Trường | Kiểu khi có dữ kiện | Giá trị hợp lệ | Khi dùng `missing` |
| --- | --- | --- | --- |
| `origin` | Chuỗi | Tên địa phương xuất phát mà khách nêu. | Thiếu địa phương xuất phát hoặc có nhiều phương án chưa chốt. |
| `destination` | Chuỗi | Tên địa phương đến mà khách nêu. | Thiếu địa phương đến hoặc có nhiều phương án chưa chốt. |
| `departure_date` | Chuỗi | Ngày khởi hành hợp lệ trong lịch, dạng `YYYY-MM-DD`. | Thiếu năm với ngày tuyệt đối, ngày không tồn tại, hoặc ngày tương đối thiếu mốc hay chưa xác định được. |
| `departure_time` | Chuỗi | Giờ khởi hành theo `HH:mm` từ `00:00` đến `23:59`. | Khách chỉ nêu buổi, khoảng giờ, nhiều lựa chọn hoặc giờ không hợp lệ. |
| `ticket_count` | Số nguyên JSON | Tổng số vé khách yêu cầu cho lượt đó, lớn hơn 0. | Thiếu số vé, chỉ nêu khoảng, số vé mâu thuẫn, bằng 0, âm hoặc là số lẻ. |
| `pickup_point` | Chuỗi | Tên điểm đón được khách chỉ định cụ thể, như tên bến xe. | Khách chỉ nêu địa phương xuất phát hoặc chưa chốt điểm đón. |
| `dropoff_point` | Chuỗi | Tên điểm trả được khách chỉ định cụ thể, như tên bến xe. | Khách chỉ nêu địa phương đến hoặc chưa chốt điểm trả. |

## Giả định và ràng buộc

Guide nêu yêu cầu trích xuất 7 trường nhưng chưa liệt kê tên trường. Bảng trên, JSON và các quy tắc chuẩn hóa dưới đây là giả định của bản đặc tả cho lab.

- Mỗi bản ghi biểu diễn một lượt đi. Với các phương án cho cùng một lượt, chỉ trường còn mơ hồ nhận `missing`. Với hai lượt độc lập hoặc yêu cầu khứ hồi, cả 7 trường nhận `missing`. Tin chỉ hỏi lịch, giá, đổi hoặc hủy vé cũng nhận 7 giá trị `missing`.
- Nhận diện từ khóa tiếng Việt có dấu hoặc không dấu khi nghĩa rõ ràng. Giữ cách viết tên địa danh và tên điểm đón/trả theo tin nhắn, bỏ khoảng trắng thừa ở đầu và cuối. Một tên bến được nêu rõ là điểm đón/trả chỉ điền vào trường điểm tương ứng. Địa phương chỉ được điền khi khách nêu rõ địa phương của tuyến.
- Với ngày tuyệt đối, nhận `YYYY-MM-DD` hoặc `D/M/YYYY` và kiểm tra ngày tồn tại. Với ngày tương đối, dùng `reference_date` theo ngày lịch địa phương. `hôm nay`, `ngày mai` hoặc `mai`, và `ngày kia` lần lượt cộng 0, 1 và 2 ngày. Dùng `missing` cho cách nói tương đối ngoài danh sách này, kể cả `thứ Sáu này`.
- Giờ dạng `H:mm` hoặc `Hh` được hiểu theo hệ 24 giờ địa phương, với `18h` thành `18:00`. Nếu giờ từ 1 đến 11 kèm `chiều` hoặc `tối`, cộng 12 giờ. Giờ nêu theo dạng khoảng hoặc chỉ theo buổi giữ `missing`.
- Chuyển chữ số hoặc số đếm tiếng Việt rõ ràng thành số nguyên. Khi khách đính chính rõ, lấy giá trị mới cho trường được sửa. Nếu khách đưa ra nhiều giá trị mà chưa chọn, giữ `missing` cho trường đó.
- Dữ liệu kiểm thử dùng tin nhắn tự tạo. Trợ lý chỉ trả bản ghi trích xuất. Tra lịch xe, kiểm tra chỗ, báo giá, xác nhận đặt vé và thanh toán nằm ngoài phạm vi.

## Ca biên

Các ca dùng `reference_date` là `2026-12-07`, trừ khi ghi mốc khác. Cột kỳ vọng liệt kê đủ 7 giá trị theo thứ tự `origin`, `destination`, `departure_date`, `departure_time`, `ticket_count`, `pickup_point`, `dropoff_point`.

| Mã ca | Tin nhắn và bối cảnh | Giá trị kỳ vọng theo thứ tự trên |
| --- | --- | --- |
| CB01 | `Cho mình đặt hai vé đi Đà Lạt sáng mai.` Thiếu nơi đi và chỉ nêu buổi. | `['missing', 'Đà Lạt', '2026-12-08', 'missing', 2, 'missing', 'missing']` |
| CB02 | `Dat 1 ve tu Ha Noi di Hai Phong ngay 8/12/2026 luc 18h.` Tin nhắn không dấu. | `['Ha Noi', 'Hai Phong', '2026-12-08', '18:00', 1, 'missing', 'missing']` |
| CB03 | `Đặt 2 vé từ TP.HCM đi Đà Lạt lúc 7h tối ngày mai. À, sửa thành 3 vé.` Khách đính chính số vé. | `['TP.HCM', 'Đà Lạt', '2026-12-08', '19:00', 3, 'missing', 'missing']` |
| CB04 | `Đặt 2 hoặc 3 vé từ Huế đi Đà Nẵng ngày mai, 18h hoặc 20h.` Chưa chốt giờ và số vé. | `['Huế', 'Đà Nẵng', '2026-12-08', 'missing', 'missing', 'missing', 'missing']` |
| CB05 | `Đặt 1 vé từ Hà Nội đi Hải Phòng ngày mai lúc 08:30.` Mốc `2026-12-31`. | `['Hà Nội', 'Hải Phòng', '2027-01-01', '08:30', 1, 'missing', 'missing']` |
| CB06 | `Đặt 1 vé từ Hà Nội đi Hải Phòng ngày mai lúc 08:30.` Thiếu `reference_date`. | `['Hà Nội', 'Hải Phòng', 'missing', '08:30', 1, 'missing', 'missing']` |
| CB07 | `Đặt 2 vé, đón ở Bến xe Giáp Bát, trả ở Bến xe Niệm Nghĩa.` Chỉ nêu điểm đón/trả. | `['missing', 'missing', 'missing', 'missing', 2, 'Bến xe Giáp Bát', 'Bến xe Niệm Nghĩa']` |
| CB08 | `Đặt 1 vé Hà Nội đi Hải Phòng ngày 30/02/2026 lúc 25:00.` Sai cả ngày và giờ. | `['Hà Nội', 'Hải Phòng', 'missing', 'missing', 1, 'missing', 'missing']` |
| CB09 | `Cho mình đặt 2 vé khứ hồi Hà Nội – Hải Phòng ngày mai.` Một tin yêu cầu cả lượt đi và lượt về. | `['missing', 'missing', 'missing', 'missing', 'missing', 'missing', 'missing']` |
| CB10 | `Vé Hà Nội đi Hải Phòng ngày mai giá bao nhiêu?` Chỉ hỏi giá. | `['missing', 'missing', 'missing', 'missing', 'missing', 'missing', 'missing']` |
| CB11 | `Đặt hai vé từ Huế đi Đà Nẵng thứ Sáu này.` Cách nêu ngày ngoài danh sách hỗ trợ. | `['Huế', 'Đà Nẵng', 'missing', 'missing', 2, 'missing', 'missing']` |
