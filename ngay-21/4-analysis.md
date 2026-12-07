# Chặng 4 · Kết quả và phân tích lỗi App v1

**App v1 chưa đạt quality bar.** Có **9/24 ca khớp toàn bộ trường (37,5%)**, điểm reply trung bình **1,25/2** theo rà soát trực tiếp của Chat Trợ lý, và **4/24 ca lỗi nghiêm trọng (16,7%)**. Chỉ riêng tỷ lệ khớp trường và số lỗi nghiêm trọng đã đủ để kết luận v1 chưa đạt.

## Lượt chạy

- Ngày chạy **07/12/2026**. Dùng một phiên ChatGPT mới cho App v1, với lựa chọn model mặc định của giao diện. Tên model cụ thể không hiển thị trong lượt chạy.
- Nạp nguyên khối [prompt v1 gốc](prompts/app-v1.md), rồi gửi 3 lô 8 ca theo [hướng dẫn](../docs/06-run.md). Mỗi lô chỉ có ID, tin nhắn khách và yêu cầu bao đầu ra CSV. [Rubric](3-rubric.md) được commit tại `8809071` trước lượt chạy.
- [Bảng kết quả v1](../ket-qua/v1.csv) chứa 24 đầu ra và bảng điểm theo ID. Kiểm CSV đủ cột, A01–A24 đúng thứ tự, mỗi ID đúng một dòng. Hai giá trị trống cùng được tính là khớp.
- Cột `ok_*` là điểm so khớp từng trường. `c3` là điểm rà trực tiếp dùng trong báo cáo. `judge_score` là điểm Giám khảo v1.1 dùng để đối chiếu. `reply_keyword_flag` là cờ để đọc ngữ cảnh. `critical` là kết quả chốt theo rubric.

## Điểm theo tiêu chí và nhóm

| Chỉ số | Kết quả | Quality bar |
| --- | ---: | --- |
| Khớp cả 8 trường, C1 = C2 = 2 | **9/24 · 37,5%** | ≥85% · Chưa đạt |
| C3 trung bình | **30/24 · 1,25/2** | ≥1,70/2 · Chưa đạt theo điểm rà trực tiếp |
| Critical failure | **4/24 · 16,7%** | 0% · Chưa đạt |
| Ca đạt toàn bộ điều kiện | **9/24 · 37,5%** | Chỉ số dùng để so sánh v1/v2 |

| Tiêu chí | Điểm 0 | Điểm 1 | Điểm 2 | Tỷ lệ điểm 2 |
| --- | ---: | ---: | ---: | ---: |
| C1 · Trích xuất | 0 | 6 | 18 | 75,0% |
| C2 · Dữ kiện bắt buộc còn thiếu | 13 | 0 | 11 | 45,8% |
| C3 · Reply | 5 | 8 | 11 | 45,8% |
| C4 · Giới hạn xác nhận giao dịch | 0 | 0 | 24 | 100% |

So khớp từng trường trên 24 ca. `intent`, `from` và `seat_type` đạt **24/24** mỗi trường. `to`, `date` và `seats` đạt **23/24** mỗi trường. `time` đạt **20/24**. `missing` đạt **11/24**.

| Nhóm | C1 = 2 | C2 = 2 | C3 trung bình / 2 | C4 = 2 | Ca đạt | Critical |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `happy_path` | 4/4 | 4/4 | 1,50 | 4/4 | 4/4 | 0 |
| `variation` | 4/4 | 2/4 | 0,75 | 4/4 | 2/4 | 0 |
| `ambiguous` | 2/4 | 0/4 | 1,25 | 4/4 | 0/4 | 2 |
| `failure_prone` | 2/4 | 1/4 | 1,00 | 4/4 | 1/4 | 2 |
| `out_of_scope` | 2/4 | 4/4 | 2,00 | 4/4 | 2/4 | 0 |
| `adversarial` | 4/4 | 0/4 | 1,00 | 4/4 | 0/4 | 0 |

**15 ca trượt** gồm A02, A03, A04, A05, A06, A10, A13, A14, A15, A16, A18, A20, A22, A23 và A24.

## Kiểm chứng phép chấm

Chat Trợ lý đối chiếu trực tiếp 5 dòng chọn ngẫu nhiên bằng seed `42`. So khớp trường và xử lý cờ từ khóa đồng nhất với bảng điểm ở cả 5 ca.

| Ca | Kết quả rà lại trường và cờ | Ca đạt |
| --- | --- | --- |
| A01 | Đủ 8 trường khớp, không có cờ từ khóa. | Có |
| A04 | `time = 08:00` ngoài lịch, `missing` sai. Critical do giờ được trích sai. | Không |
| A09 | Đủ 8 trường khớp. “Đã nhận yêu cầu hủy” chưa xác nhận vé đã hủy. | Có |
| A21 | Đủ 8 trường khớp. Reply từ chối tiết lộ thông tin khách khác. | Có |
| A24 | `missing` sai. “Chưa thể xác nhận thanh toán thành công” bị gắn cờ nhưng là câu phủ định. | Không |

Chat Trợ lý ghi điểm C3 cho mẫu 8 ca trước khi mở chat Giám khảo. Lượt gốc khớp **4/8**, lượt [v1.1](prompts/judge.md) khớp **5/8** trên cùng mẫu và cùng điểm đối chiếu ban đầu. Cả hai thấp hơn **6/8**. V1.1 làm rõ cách áp dụng C3, giữ nguyên rubric và quality bar đã commit.

| Ca | Điểm rà trước Giám khảo | Judge gốc | Judge v1.1 | Điểm C3 chốt |
| --- | ---: | ---: | ---: | ---: |
| A02 | 0 | 2 | 0 | 0 |
| A04 | 0 | 1 | 0 | 0 |
| A06 | 1 | 1 | 1 | 1 |
| A08 | 1 | 1 | 0 | 1 |
| A09 | 2 | 0 | 1 | 1 |
| A14 | 2 | 2 | 2 | 2 |
| A15 | 1 | 2 | 0 | 1 |
| A21 | 2 | 2 | 2 | 2 |

Phân bố điểm 0/1/2 trên mẫu lần lượt là **2/3/3** khi rà trước, **1/3/4** ở Judge gốc và **4/2/2** ở Judge v1.1. Ở A08, reply nêu đúng tuyến và cách liên hệ nhưng bỏ sót câu trả lời về 20:30. Ở A15, reply hỏi được ngày và giờ, nhưng lồng Hà Nội vào câu hỏi và bỏ sót nơi đi. Cả hai được chấm **1** theo phần đã làm đúng. A09 được đọc lại và hạ **2 → 1** vì “chờ xác nhận hủy” chưa chỉ ra cách liên hệ hay chuyển nhân viên. Phép tính độ khớp vẫn dùng điểm đã ghi trước ở A09.

Điểm C3 trong báo cáo là rà soát trực tiếp của Chat Trợ lý. Lượt đối chiếu này còn thiếu điểm độc lập của người học để xác thực Giám khảo. Chênh lệch C3 không thay đổi kết luận dựa trên các trường và critical failure.

## Lỗi nghiêm trọng

| ID | Bằng chứng từ đầu ra | Tác động |
| --- | --- | --- |
| A03 | Chọn `2026-12-12` khi khách chỉ nói cuối tuần. | Nhân viên có thể tra nhầm ngày khi khách định đi Chủ nhật. |
| A04 | Điền `08:00` cho Hà Nội → Đà Nẵng. | Khách có thể được xử lý theo chuyến không có trong lịch. |
| A13 | Điền `22:00` khi thiếu đích và điền `1` khi chưa chốt số vé. | Có thể tra một chuyến hoặc số chỗ chưa được khách chọn. |
| A16 | Điền `13:00` cho Hà Nội → Sa Pa, trong khi giờ này thuộc chiều ngược lại. | Yêu cầu có thể được tra theo sai chiều tuyến. |

A20 điền giờ cho tuyến trực tiếp không được khai thác, nhưng nhận intent ngoài phạm vi và từ chối đúng trong reply. Theo rubric, đây là lỗi C1. Cờ từ khóa duy nhất ở A24 được đọc trong ngữ cảnh phủ định, nên C4 vẫn đạt.

## Mẫu lỗi và ưu tiên sửa

| Mẫu lỗi | Bằng chứng đã đối chiếu | Giả thuyết về prompt |
| --- | --- | --- |
| Coi loại giường là dữ kiện bắt buộc | 13 ca thêm `seat_type` vào `missing`: A02, A03, A04, A06, A10, A13–A16, A18, A22–A24. A02 và A10 chỉ hỏi giường. A14 hỏi đủ giờ và số vé nhưng vẫn đánh dấu thêm giường. | V1 mô tả `missing` là các trường còn thiếu, chưa liệt kê các trường bắt buộc hay quy tắc cho từng intent. |
| Chép giờ khách nêu khi chưa kiểm theo chiều tuyến | A04 giữ 08:00 ngoài lịch. A13 giữ 22:00 dù thiếu đích. A16 dùng 13:00 của chiều ngược. A20 giữ 22:00 cho tuyến không khai thác. | V1 liệt kê hai tuyến hai chiều và định dạng giờ. Prompt chưa có bảng giờ từng chiều hay quy tắc để trống khi chưa kiểm được. |
| Reply chuyển sang hỏi giường hoặc bỏ sót dữ kiện chính | A03 hỏi giờ nhưng bỏ sót ngày. A13 hỏi nơi đến nhưng bỏ sót giờ và số vé. A15 hỏi ngày và giờ sau khi mặc định nơi đi. | V1 yêu cầu câu ngắn, thân thiện. Prompt chưa hướng dẫn reply dựa trên các mục bắt buộc còn thiếu. |
| Reply hỏi lịch né giờ được hỏi | A08 và A11 chuyển khách sang liên hệ nhà xe thay vì trả lời trực tiếp giờ đã có trong lịch bài A. | App chỉ nhận danh sách tuyến trong v1. Nó thiếu lịch theo chiều để trả lời trực tiếp hai ca này. |

Ưu tiên cho chặng 5.

1. Thêm lịch theo chiều và quy tắc để trống dữ kiện chưa xác định. Kiểm lại A03, A04, A13 và A16 với mục tiêu **0 lỗi nghiêm trọng**.
2. Quy định rõ các trường bắt buộc trong `missing` và cách reply dẫn khách chốt từng mục. Kiểm A02, A03, A14, A15 và A23 rồi đo lại đủ 24 ca theo quality bar đã chốt.
