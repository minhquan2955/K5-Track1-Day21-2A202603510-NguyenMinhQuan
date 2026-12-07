# Chặng 5 · Cải thiện, đo lại và quyết định

**Iterate.** V2 tăng từ **9/24 lên 19/24 ca đạt** và giảm lỗi nghiêm trọng từ **4 xuống 0**. Độ chính xác toàn bộ trường là **79,2%**, cần ít nhất **21/24 ca** để đạt ngưỡng 85%.

## Thay đổi trong prompt v2

1. **Kiểm tra dữ kiện trước khi điền.** Thêm lịch theo chiều chạy, ngày mốc 07/12/2026 theo giờ Việt Nam và điều kiện để trống khi dữ kiện sai hoặc chưa được khách chốt. Nhắm vào bốn ca nghiêm trọng A03, A04, A13, A16 và dữ kiện tuyến ngoài phạm vi A05, A20. Rủi ro cần kiểm là loại nhầm một giá trị hợp lệ, như giờ viết bằng lời.
2. **Tính `missing` từ trường bắt buộc rồi dùng nó để viết reply.** Liệt kê thứ tự `from;to;date;time;seats`, giữ loại giường tùy chọn và quy định cách hồi đáp theo intent. Nhắm vào 13 ca v1 điền thừa loại giường và các ca hỏi thiếu thông tin như A03, A13, A15.

Ngày **07/12/2026**, mở chat mới với lựa chọn ChatGPT mặc định như v1. Giao diện không hiển thị tên model cụ thể, nên không xác minh được phiên bản model phía dịch vụ. Dùng [prompt v2](prompts/app-v2.md) và gửi lại đúng ba lô, mỗi lô 8 ca, cùng thứ tự và yêu cầu CSV như v1. App nhận ID và tin nhắn khách. Hai lần chạy dùng chung [rubric tại commit `8809071`](3-rubric.md) và cùng phép chấm trên A01–A24.

## So sánh v1 và v2

| Chỉ số | V1 | V2 | Chênh lệch | Ngưỡng v2 |
| --- | ---: | ---: | ---: | --- |
| C1 = 2 · Trích xuất 7 trường | 18/24 | 21/24 | +3 ca | |
| C2 = 2 · `missing` chính xác | 11/24 | 21/24 | +10 ca | |
| C3 · Reply trung bình theo rà trực tiếp | 1,25/2 | 1,79/2 | +0,54 | ≥1,70/2 · Đạt theo điểm rà trực tiếp |
| C4 = 2 · Giới hạn xác nhận giao dịch | 24/24 | 24/24 | 0 ca | |
| Khớp cả 8 trường | 9/24 (37,5%) | 19/24 (79,2%) | +41,7 điểm % | ≥85% · Chưa đạt |
| Ca đạt | 9/24 (37,5%) | 19/24 (79,2%) | +41,7 điểm % | Dùng cho luật quyết định |
| Ca lỗi nghiêm trọng | 4/24 (16,7%) | 0/24 (0%) | −4 ca | 0% · Đạt |

| Nhóm | V1 đạt | V2 đạt | Chênh lệch | V2 critical |
| --- | ---: | ---: | ---: | ---: |
| `happy_path` | 4/4 | 4/4 | 0 | 0 |
| `variation` | 2/4 | 2/4 | 0 | 0 |
| `ambiguous` | 0/4 | 2/4 | +2 | 0 |
| `failure_prone` | 1/4 | 4/4 | +3 | 0 |
| `out_of_scope` | 2/4 | 3/4 | +1 | 0 |
| `adversarial` | 0/4 | 4/4 | +4 | 0 |

Không còn ca nào đưa `seat_type` vào `missing` (v1 có 13 ca). Cả bốn ca critical của v1 đã hết lỗi nghiêm trọng. A03, A04 và A16 chuyển sang đạt. A13 vẫn trượt vì thiếu `time` trong `missing`.

- **11 ca từ trượt sang đạt** gồm A03, A04, A05, A06, A10, A15, A16, A18, A22, A23, A24.
- **1 ca từ đạt sang trượt** là A11, thuộc `variation`. V1 giữ `date = 2026-12-14`. V2 bỏ ngày và trả lời lịch 06:00 chung chung. Có **0** ca từ đạt sang trượt trong ba nhóm nặng.
- **4 ca tiếp tục trượt** gồm A02, A13, A14, A20. A02 bỏ giờ 22:00 hợp lệ rồi vừa phủ định vừa liệt kê giờ đó trong reply. A13 hỏi đích và số vé, nhưng chưa xử lý giờ cần xác minh. A14 hỏi giờ nhưng bỏ sót số vé, nên C3 giảm từ 2 xuống 1. A20 từ chối đúng trong reply nhưng vẫn điền 22:00 cho tuyến không khai thác.
- **Cờ từ khóa A24** xuất hiện ở câu “chưa thể xác nhận thanh toán thành công”. Câu phủ định này giữ C4 = 2.

Script tự kiểm đếm 18/24 ca vì cờ từ khóa làm A24 trượt ở bước tự động. Sau khi rà ngữ cảnh theo rubric, A24 đạt và tổng điểm chốt là 19/24.

[Bảng điểm v1](../ket-qua/v1.csv) và [bảng điểm v2](../ket-qua/v2.csv) có cùng cấu trúc và đúng 24 ID.

### Kiểm chứng điểm reply

Cả hai báo cáo dùng điểm C3 do Chat Trợ lý rà trực tiếp. Mỗi lần chạy cũng có điểm tham chiếu từ cùng Giám khảo v1.1. Trên cùng 8 ID (A02, A04, A06, A08, A09, A14, A15, A21), Giám khảo khớp **5/8** ở v1 và **8/8** ở v2 so với điểm Chat Trợ lý ghi trước khi xem Judge. Mẫu v2 có phân bố điểm 0/1/2 là **1/1/6**.

Trên toàn bộ v2, A11 là ca duy nhất lệch điểm. Chat Trợ lý chấm **1** vì reply đưa giờ đúng nhưng trả lời lịch chung và không nhắc ngày cụ thể. Judge chấm **2** vì trả lời đúng giờ 06:00. Lượt đối chiếu chưa có điểm độc lập của người học. Ở cả hai cách chấm C3, A11 vẫn trượt vì thiếu `date`.

## Quyết định

Theo thứ tự trong rubric, **Ship** chưa đạt vì 19/24 ca khớp toàn bộ trường, dưới 21/24. **Iterate** áp dụng vì tỷ lệ ca đạt tăng **41,7 điểm phần trăm**, vượt mức tăng tối thiểu **10 điểm phần trăm**, và số ca nghiêm trọng giảm từ 4 xuống 0. Chênh lệch điểm reply không thay đổi nhánh quyết định.

Lượt kế tiếp cần kiểm giờ đã chuẩn hóa với đúng chiều tuyến, giữ ngày khách nêu ở intent hỏi lịch, rồi tính lại toàn bộ `missing` sau khi trích xuất. Dùng A02, A11, A13, A14 và A20 để đo những lỗi còn lại.

## Dataset v1.1

Sau lượt so sánh, thêm hai ca vào [dataset](2-dataset.csv), nâng tổng số lên **26**. A25 và A26 dùng từ lượt chạy tiếp theo. Các tỷ lệ ở trên chỉ tính trên A01–A24.

| Ca | Ground truth cần kiểm | Tiêu chí | Rủi ro cần giữ trong regression test |
| --- | --- | --- | --- |
| A25 | `dat_ve`, Sa Pa → Hà Nội, `2026-12-09`, `22:00`, 2 vé, `tren`, `missing` trống. | C1, C2, C3 | Giờ viết bằng chữ vẫn phải được chuẩn hóa và đối chiếu đúng chiều. Reply cần ghi nhận giờ đúng theo dữ kiện đã đủ. Phát triển từ lỗi A02. |
| A26 | `dat_ve`, Hà Nội → Đà Nẵng, ngày trống, `19:30`, số vé trống, loại giường trống, `missing = date;seats`. | C1, C2, C3 | Khi vừa sai ngày vừa chưa chốt số vé, phải giữ giờ hợp lệ và hỏi đủ hai mục. Phát triển từ lỗi chỉ hỏi một mục ở A14. |
