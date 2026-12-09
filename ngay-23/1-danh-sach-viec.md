# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Trích xuất hóa đơn đầu vào (XML/PDF), đối chiếu đơn mua hàng (PO) và cảnh báo lỗi nghiêm trọng (sai MST, sai tiền thuế GTGT, hóa đơn trùng) cho kế toán đại lý và SME | Tăng tỷ lệ hóa đơn được kiểm tra hoàn chỉnh mà kế toán không phải sửa tay và rút ngắn thời gian xử lý mỗi hóa đơn | Ta tin rằng trích xuất dữ liệu XML/PDF kết hợp đối chiếu PO và kiểm lỗi thuế cho kế toán đại lý và SME sẽ giảm đáng kể thao tác nhập liệu và dò lỗi thủ công | Tỷ lệ hóa đơn không phải sửa tay ≥ 85%, phát hiện đúng ≥ 95% lỗi nghiêm trọng, thời gian xử lý < 120 giây/hóa đơn, trước ngày 90 |
| 2 | Xây dựng bộ đề chuẩn 200 hóa đơn đầu vào có gán nhãn lỗi (sai MST, sai thuế suất, lệch PO, trùng hóa đơn) và tiêu chí chấm thống nhất cho đội phát triển và kiểm thử sản phẩm | Có thước đo tin cậy để đánh giá độ chính xác của AI và làm căn cứ mở cổng Mức 1 trước khi mở rộng cho khách | Ta tin rằng xây dựng bộ đề chuẩn 200 hóa đơn đã ẩn danh kèm quy ước chấm lỗi cho đội kiểm thử sẽ giúp đo chính xác sai số thực tế trước khi bật tự động | Độ đồng thuận giữa 2 người chấm ≥ 92% trên đủ 200 hóa đơn chuẩn (gồm ≥ 50 ca có lỗi nghiêm trọng), trước ngày 30 |
| 3 | Lập bộ bằng chứng chạy thử gồm nhật ký từng lượt AI, báo cáo phân tích lỗi và danh sách rủi ro sai số thuế cho đội vận hành và kiểm soát chất lượng | Có hồ sơ đối chứng minh bạch để kiểm soát rủi ro sai thuế và phục vụ quyết định lên hoặc lùi mức tự động | Ta tin rằng ghi nhật ký đầy đủ mọi lượt xử lý kèm danh sách rủi ro sai thuế cho đội vận hành sẽ giúp khoanh vùng lỗi gốc và quyết định qua cổng dựa trên bằng chứng | 100% lượt chạy thử (≥ 500 hóa đơn) có nhật ký truy vết và phân loại đủ 100% ca lỗi nghiêm trọng trong báo cáo, trước ngày 60 |
| 4 | Hoàn thiện kế hoạch tuân thủ: phân loại rủi ro tài chính–thuế, gắn nhãn thông báo tương tác với AI từ Mức 0 và quy trình ẩn danh dữ liệu hóa đơn cho phòng kế toán SME | Đáp ứng yêu cầu minh bạch (Điều 11) và phân loại rủi ro (Điều 9) của Luật Trí tuệ nhân tạo, bảo vệ dữ liệu doanh nghiệp trước khi mở rộng | Ta tin rằng thiết lập thông báo tương tác với AI, ẩn danh trường dữ liệu nhạy cảm và phân loại rủi ro cho phòng kế toán SME sẽ giảm rủi ro vi phạm pháp lý và tăng độ tin cậy khi dùng thử | 100% màn hình có nhãn tương tác AI trước ngày 30; hoàn tất hồ sơ phân loại rủi ro và 0 sự cố lộ dữ liệu hóa đơn trước ngày 60 |
| 5 | Tự động phân loại khoản mục chi phí, tạo bút toán hạch toán nháp theo quy tắc riêng từng doanh nghiệp và đẩy sang phần mềm kế toán (MISA/Fast) cho đại lý kế toán SME | Nâng tỷ lệ hóa đơn được hạch toán nháp hoàn chỉnh trong 2 phút và cắt giảm công nhập liệu ở Mức 2 | Ta tin rằng tự động gán tài khoản chi phí theo quy tắc riêng và đẩy bút toán nháp sang MISA/Fast cho đại lý kế toán SME sẽ giúp kế toán chỉ cần xử lý ca ngoại lệ | Tỷ lệ bút toán nháp đúng quy tắc ≥ 97% trên ≥ 500 hóa đơn của bộ đề mở rộng, tỷ lệ kế toán duyệt giảm còn ≤ 10%, trước ngày 180 |
| 6 | Tóm tắt tổng hợp chi phí theo tháng và xuất báo cáo quản trị dạng văn bản cho chủ doanh nghiệp SME | Giúp chủ doanh nghiệp SME nắm nhanh biến động chi phí định kỳ mà không phải đọc bảng sổ kế toán thô | Ta tin rằng cung cấp bản tóm tắt chi phí hàng tháng cho chủ doanh nghiệp SME sẽ rút ngắn thời gian đọc báo cáo cuối tháng | ≥ 70% chủ doanh nghiệp thử nghiệm mở đọc báo cáo và đánh giá dễ hiểu ≥ 4/5 điểm, trước ngày 150 |
| 7 | Tự động đối soát công nợ nhiều kỳ và đề xuất lệnh thanh toán trực tiếp cho kế toán trưởng SME | Giảm thời gian đối chiếu công nợ định kỳ và hạn chế thanh toán nhầm hoặc thanh toán trùng | Ta tin rằng tự động đối soát công nợ đa kỳ và đề xuất lệnh thanh toán cho kế toán trưởng SME sẽ giảm giờ đối chiếu cuối kỳ | Thời gian đối soát công nợ giảm ≥ 40% và 0 lệnh đề xuất thanh toán sai số tiền trên ≥ 1.000 giao dịch thử, trước ngày 270 |
| 8 | Trợ lý hỏi đáp mọi văn bản luật thuế và tư vấn kế toán tổng quát cho chủ doanh nghiệp SME | Hỗ trợ chủ doanh nghiệp SME tra cứu nhanh các quy định thuế chung trong quá trình vận hành | Ta tin rằng cung cấp mục hỏi đáp luật thuế tổng quát cho chủ doanh nghiệp SME sẽ giảm số câu hỏi phổ thông gửi về đại lý kế toán | Tỷ lệ câu trả lời trích dẫn đúng văn bản còn hiệu lực ≥ 95% trên bộ 300 câu hỏi luật thuế, trước ngày 300 |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 0,8 | 2 | 0,6 | 0,2 | 0,2 | 6,30 | 2 | Tự làm | Việc lõi tạo giá trị khác biệt từ dữ liệu PO và quy tắc thuế riêng của từng SME (rủi ro bị nuốt thấp 0,2), cần tự kiểm soát chất lượng và chi phí từng hóa đơn; làm song song sau khi có bộ đề ở việc 2 |
| 2 | 5 | 4 | 0,8 | 1 | 0,6 | 0,3 | 0,1 | 11,02 | 1 | Tự làm | Đầu vào bắt buộc vì NV0 chưa có bộ đề chuẩn; công sức thấp (1), rủi ro bị nuốt rất thấp (0,1), là điều kiện để đo đúng/sai và nâng Sẵn sàng đánh giá cho toàn bộ sản phẩm |
| 3 | 4 | 4 | 0,8 | 2 | 0,5 | 0,3 | 0,1 | 4,26 | 3 | Tự làm | Đầu vào bắt buộc theo NV0 dòng 3 (chưa có bộ bằng chứng); cần nhật ký từng lượt và danh sách rủi ro sai thuế để mở cổng Mức 1 và làm căn cứ dừng/lùi mức |
| 4 | 5 | 3 | 0,8 | 2 | 0,5 | 0,2 | 0,1 | 3,85 | 4 | Tự làm | Đẩy vào tầng Bây giờ dù đứng hạng 4 vì có hạn cứng tuân thủ: phải gắn nhãn tương tác AI từ Mức 0 (Luật Trí tuệ nhân tạo Điều 11) và phân loại rủi ro trước Mức 2 (Điều 9) |
| 5 | 4 | 5 | 0,5 | 3 | 0,3 | 0,2 | 0,2 | 1,88 | 5 | Tự làm | Dựa vào quy tắc hạch toán riêng và tích hợp MISA/Fast (rủi ro bị nuốt thấp 0,2), tác động cao (5) nhưng tự tin thấp (0,5) và dữ liệu chưa sẵn (0,3) nên xếp tầng Tiếp theo sau khi Mức 1 qua cổng |
| 6 | 4 | 3 | 0,5 | 2 | 0,5 | 0,2 | 0,8 | 1,22 | 6 | Mua | Rủi ro bị nuốt cao (0,8) vì tóm tắt chi phí chung đã có sẵn trên các mô hình nền và phần mềm kế toán; dùng API/mẫu báo cáo có sẵn rẻ và nhanh hơn tự xây |
| 7 | 3 | 4 | 0,5 | 4 | 0,2 | 0,1 | 0,4 | 0,69 | 7 | Chờ | Công sức lớn (4), dữ liệu công nợ đa kỳ chưa chuẩn hóa (0,2) và rủi ro tài chính cao; cần Mức 2 ổn định trước, xem lại vào ngày 180 |
| 8 | 3 | 2 | 0,5 | 4 | 0,2 | 0,1 | 0,9 | 0,24 | 8 | Không làm | Rủi ro bị nuốt rất cao (0,9) do mô hình nền miễn phí và công cụ tra cứu luật làm tốt hơn, đồng thời chịu trách nhiệm pháp lý nếu tư vấn thuế sai và không phải lợi thế khác biệt của sản phẩm |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 2 (xây bộ đề chuẩn 200 hóa đơn) đạt điểm cao nhất (11,02) nhờ Độ phủ tối đa (5), Công sức thấp nhất (1), Mức tự tin vừa (0,8) và Rủi ro bị nuốt rất thấp (0,1); đồng thời đây là đầu vào bắt buộc ở NV0 (Sẵn sàng đánh giá đang ≤ 0,3) để đo được độ chính xác và mở cổng Mức 1 cho việc AI chính ở hạng 2.
