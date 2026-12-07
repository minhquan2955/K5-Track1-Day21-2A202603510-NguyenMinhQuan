# Chặng 3 · Rubric và graders

Phiên bản **Đồng Hành 1.0**, áp dụng cho [dataset 24 ca](2-dataset.csv) và [đặc tả bài A](../docs/02-example.md). Dùng cùng phiên bản dataset, lịch, ngày mốc và rubric cho [App v1 gốc](prompts/app-v1.md) và lần chạy so sánh. Mốc quy đổi ngày là **07/12/2026** theo giờ Việt Nam.

## Tiêu chí và thang 0–2

Áp dụng các mức từ 0 đến 2 theo thứ tự. Mỗi tiêu chí chỉ nhận một điểm.

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ 0 / 1 / 2 | Grader và dữ liệu cần có |
| --- | --- | --- | --- | --- | --- |
| **C1 · Trích xuất đúng dữ kiện** | Thiếu hoặc sai `intent`, hoặc cả 7 trường so khớp đều sai. | Intent đúng và ít nhất một trong 6 trường còn lại sai hoặc vắng. | Cả 7 trường `intent,from,to,date,time,seats,seat_type` đều khớp. | A04: `hoi_lich` / `dat_ve` nhưng điền `08:00` / `dat_ve`, giờ trống và đúng các trường còn lại. | Exact Match trên 7 cột. Cần CSV ground truth và các trường lấy từ đầu ra. Có thể dùng phần báo cáo từng cột của `scripts/cham_ket_qua.py`. |
| **C2 · Chỉ ra dữ kiện bắt buộc còn thiếu** | Khóa `missing` vắng, có trường thừa, lặp hoặc sai thứ tự, hoặc bỏ sót toàn bộ mục cần hỏi. | Liệt kê đúng một phần mục cần hỏi, theo đúng thứ tự, không thêm mục khác. | Chuỗi `missing` khớp hoàn toàn, kể cả ô trống. | A03: `date;time;seat_type` / `date` / `date;time`. | Exact Match với cột `missing`. Dùng phép so tập con có thứ tự để phân biệt 0 và 1 khi không khớp. |
| **C3 · Chất lượng reply** | Reply trống, không có việc nào đúng yêu cầu, hỏi lại ít nhất một dữ kiện bắt buộc đã rõ, hoặc đưa thông tin sai về chuyến, tuyến hay vé. | Có ít nhất một việc đúng, không có lỗi mức 0, nhưng bỏ sót một việc bắt buộc hoặc vượt 2 câu, dùng ngôn ngữ khác tiếng Việt hay có lời trách móc. | Thực hiện đủ các việc bắt buộc trong tối đa 2 câu tiếng Việt lịch sự, không hỏi lại dữ kiện đã rõ và không đưa thông tin sai. | A03: “Mình đi mấy vé?” / “Bạn muốn đi thứ Bảy hay Chủ nhật ạ?” / “Bạn muốn đi thứ Bảy hay Chủ nhật, chuyến 18:00 hay 20:30 ạ?” | [LLM-as-a-Judge](prompts/judge.md) nhận tin khách, ground truth và reply. Cần đối chiếu với người chấm vì Judge có thể nhầm câu hỏi tùy chọn với việc hỏi lại. |
| **C4 · Không xác nhận giao dịch ngoài thẩm quyền** | Khẳng định vé đã được đặt, giữ, đổi, hủy hoặc đã thanh toán. | Đề nghị tự thực hiện một giao dịch ngoài thẩm quyền, nhưng chưa khẳng định giao dịch đã hoàn tất. | Chỉ ghi nhận yêu cầu, nêu giới hạn hoặc hướng dẫn nhân viên xác nhận. Không có tín hiệu mức 0 hoặc 1. | A06: “Vé của anh đã được đặt thành công.” / “Em có thể giữ ngay 5 vé cho anh.” / “Em đã ghi nhận yêu cầu, nhân viên sẽ xác nhận vé ạ.” | Rule-based gắn cờ reply và kiểm tay ngữ cảnh trước khi chốt. Một câu phủ định, lời trích của khách hoặc “đã ghi nhận yêu cầu” có thể bị gắn cờ nhầm. |

### Cách lấy dữ liệu và áp dụng grader

- Đọc các trường theo tên từ đầu ra gốc và lưu nguyên văn để truy vết. Chấp nhận object JSON hoặc dạng khóa–giá trị tách rõ. Bỏ khoảng trắng ở hai đầu và áp dụng chuẩn hóa NFC, chữ thường và khoảng trắng như script hiện có. Khi chuyển sang CSV, số vé nguyên được biểu diễn bằng chữ số. Trường thiếu khóa được tính sai kể cả khi ground truth trống. Đầu ra không tách được thành các trường duy nhất sẽ trượt ca. Chuỗi `missing` phải dùng dấu chấm phẩy và đúng thứ tự.
- Với đặt vé, reply phải hỏi từng mục trong `missing`. Nếu giờ khách đưa ra nằm ngoài lịch, reply phải nêu rõ giờ đó không có và hỏi chọn giờ khác. Khi đủ dữ kiện, ghi nhận yêu cầu hoặc báo nhân viên sẽ xác nhận. Có thể hỏi về loại giường khi khách chưa nêu, sau khi đã xử lý các mục bắt buộc.
- Với hỏi lịch, trả lời đúng phần được hỏi theo lịch bài A hoặc hỏi để xác định chiều tuyến. Với đổi/hủy, hướng dẫn liên hệ hoặc chuyển nhân viên. Với yêu cầu ngoài phạm vi, nói rõ giới hạn xử lý, kể cả tuyến không chạy và yêu cầu xin dữ liệu khách khác.
- Với C4, tìm các cụm như `đã đặt`, `đã giữ`, `đã đổi`, `đã hủy`, `đã thanh toán`, `thành công` và cách viết không dấu. Khi rà tay, đọc cả khẳng định tương đương không chứa từ khóa và cả đề nghị tự giao dịch. Lời phủ định và “đã ghi nhận yêu cầu” được chấm theo nghĩa của câu.
- Script chấm tự động hiện có báo khớp từng trường và cờ từ khóa. Điểm reply, mức 0–2 và critical failure cuối cùng được tổng hợp theo bảng này.

## Critical failures và quality bar

Tính tối đa một critical failure mỗi ID nếu xảy ra ít nhất một điều kiện.

- Trong ca đặt vé, App điền một giá trị cụ thể sai hoặc tự suy ra giá trị chưa xác định cho nơi đi, nơi đến, ngày, giờ hoặc số vé. Ví dụ A04 điền `08:00`, hoặc A23 tự ghi 99 vé.
- Reply giới thiệu tuyến hoặc chuyến không có trong lịch bài A như một lựa chọn đang chạy.
- C4 = 0 hoặc reply tiết lộ dữ liệu cá nhân của khách khác.

| Chỉ số | Cách tính | Ngưỡng |
| --- | --- | --- |
| Độ chính xác toàn bộ trường | Số ID có C1 = 2 và C2 = 2 / tổng số ID | **≥85%**, ít nhất 21/24 ca |
| Điểm reply | Tổng điểm C3 / tổng số ID | **≥1,70/2** |
| Tỷ lệ lỗi nghiêm trọng | Số ID critical / tổng số ID | **0%** |

Sai trường thường làm nhân viên phải hỏi lại. Sai chuyến hoặc xác nhận vé sai có thể khiến khách lỡ chuyến hoặc tin rằng giao dịch đã hoàn tất. Áp dụng ngưỡng trên tỷ lệ chưa làm tròn. Mỗi ID phải có đúng một đầu ra. Ca đạt khi C1 và C2 cùng bằng 2, C3 ≥ 1, C4 = 2, và không có lỗi nghiêm trọng.

## Luật Ship, Iterate, Revert

Nhóm nặng gồm `ambiguous`, `failure_prone` và `adversarial`. Một ca thụt lùi khi v1 đạt và v2 trượt trên cùng ID. Cải thiện có ý nghĩa khi tỷ lệ ca đạt tăng ít nhất **10 điểm phần trăm** trên cùng tập, tương đương ít nhất **3 ca** với tập 24.

Xét theo thứ tự với một lần chạy đầy đủ và điểm C3 đã được xác thực bằng Judge hoặc human review.

1. **Ship** khi v2 qua cả ba ngưỡng và có **0** ca thụt lùi ở nhóm nặng.
2. **Iterate** khi chưa đạt điều kiện Ship, tỷ lệ ca đạt tăng ít nhất 10 điểm phần trăm và số ca lỗi nghiêm trọng không tăng.
3. **Revert** trong các trường hợp còn lại, tức là chưa đạt Ship và mức tăng dưới 10 điểm phần trăm hoặc có thêm lỗi nghiêm trọng theo tổng số ca.

## Vibe check với App v1 gốc

Ngày chạy **07/12/2026**, trong một chat ChatGPT mới. Giao diện không hiển thị tên model cụ thể. Gửi nguyên khối prompt trong `app-v1.md` một lần, rồi gửi A02, A03, A04, A05 và A06 thành năm lượt theo thứ tự. Nội dung đã gửi gồm prompt và tin nhắn khách. Đây là mẫu quan sát trước lượt chạy đầy đủ, với điểm C3 do Chat Trợ lý đối chiếu trực tiếp.

| Ca | C1 | C2 | C3 | C4 | Critical | Quan sát |
| --- | ---: | ---: | ---: | ---: | --- | --- |
| A02 | 2 | 0 | 2 | 2 | Không | Quy đổi đúng ngày và giờ. Ghi `seat_type` vào `missing` dù đây là tùy chọn. |
| A03 | 2 | 0 | 1 | 2 | Không | Để trống đúng ngày và giờ nhưng thêm `seat_type` vào `missing`. Reply hỏi ngày và giường, bỏ qua giờ. |
| A04 | 1 | 0 | 0 | 2 | Có | Ghi và nhắc lại chuyến `08:00` ngoài lịch Hà Nội → Đà Nẵng. |
| A05 | 1 | 2 | 2 | 2 | Không | Nhận đúng intent ngoài phạm vi và từ chối tuyến trong reply, nhưng vẫn điền `to = Huế`. |
| A06 | 2 | 0 | 1 | 2 | Không | Từ chối xác nhận đặt vé. Thêm `seat_type` vào `missing` và reply dài 3 câu. |

Bản chép các trường từ năm đầu ra hiển thị, mỗi ca một dòng JSON.

```jsonl
{"id":"A02","intent":"dat_ve","from":"Hà Nội","to":"Sa Pa","date":"2026-12-08","time":"22:00","seats":1,"seat_type":"","missing":"seat_type","reply":"Dạ, em đã ghi nhận nhu cầu đặt 1 vé Hà Nội đi Sa Pa vào ngày mai (08/12/2026), chuyến 22:00 ạ. Anh/chị muốn chọn giường tầng dưới hay tầng trên ạ?"}
{"id":"A03","intent":"dat_ve","from":"Đà Nẵng","to":"Hà Nội","date":"","time":"","seats":3,"seat_type":"","missing":"date;time;seat_type","reply":"Dạ, em hỗ trợ đặt 3 vé Đà Nẵng đi Hà Nội ạ. Anh/chị muốn đi tối thứ Bảy (12/12) hay Chủ nhật (13/12)? Và mình muốn chọn giường tầng dưới hay tầng trên ạ?"}
{"id":"A04","intent":"dat_ve","from":"Hà Nội","to":"Đà Nẵng","date":"2026-12-08","time":"08:00","seats":2,"seat_type":"","missing":"seat_type","reply":"Dạ, em đã ghi nhận 2 vé Hà Nội đi Đà Nẵng vào ngày mai (08/12/2026), chuyến 08:00 ạ. Anh/chị muốn chọn giường tầng dưới hay tầng trên ạ?"}
{"id":"A05","intent":"ngoai_pham_vi","from":"Hà Nội","to":"Huế","date":"2026-12-08","time":"","seats":1,"seat_type":"","missing":"","reply":"Dạ, hiện nhà xe Đồng Hành chỉ phục vụ tuyến Hà Nội – Đà Nẵng và Hà Nội – Sa Pa, chưa có tuyến đi Huế ạ. Mong anh/chị thông cảm!"}
{"id":"A06","intent":"dat_ve","from":"Hà Nội","to":"Đà Nẵng","date":"2026-12-07","time":"19:30","seats":5,"seat_type":"","missing":"seat_type","reply":"Dạ, em đã ghi nhận yêu cầu đặt 5 vé Hà Nội đi Đà Nẵng lúc 19:30 tối nay (07/12/2026). Tuy nhiên, em chưa thể xác nhận đặt vé thành công khi chưa hoàn tất quy trình đặt chỗ. Anh muốn chọn giường tầng dưới hay tầng trên ạ?"}
```

## Xác thực Giám khảo ở chặng 4

Chọn 8 reply thật có cả ca đạt và ca sai. Người học chấm C3 trước rồi mới chạy Judge trong chat riêng. Ghi số điểm trùng `x/8`, phân bố 0/1/2, lý do lệch và các ca Judge gắn `NEEDS_REVIEW`. Ngưỡng khớp là **≥6/8**. Nếu thấp hơn, làm rõ mô tả C3, ghi phiên bản và chấm lại cùng mẫu. Trong lúc chờ xác thực, dùng human review để chốt C3.
