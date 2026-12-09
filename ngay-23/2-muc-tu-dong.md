# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Áp dụng cho **việc AI chính có hạng cao nhất** (Việc 1 · Hạng 2, vì Hạng 1 là việc chìm xây bộ đề): *Trích xuất hóa đơn đầu vào (XML/PDF), đối chiếu đơn mua hàng (PO), kiểm lỗi thuế và tiến tới tạo bút toán nháp*. Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Trích xuất thông tin hóa đơn XML/PDF, điền sẵn bảng đối chiếu PO và đánh dấu trường nghi sai (MST, thuế suất, hóa đơn trùng) | Kế toán viên đọc toàn bộ, tự đối chiếu lại 100% hóa đơn, tự sửa sai lệch và tự bấm xác nhận nhập sổ | Không cần: điểm xuất phát | Dữ liệu: quyền dùng hóa đơn mẫu đã ẩn danh và bộ quy tắc lỗi thuế cơ bản; Hạ tầng: lưu nhật ký từng lượt AI; Tuân thủ: gắn nhãn thông báo người dùng đang tương tác với AI (Luật Trí tuệ nhân tạo, Điều 11); Con người: chỉ định kế toán viên duyệt 100% và có quyền tắt gợi ý AI | 100% | Kế toán viên phụ trách hồ sơ |
| Mức 1 · Hỗ trợ có duyệt | Tự chốt đối chiếu nhóm hóa đơn chuẩn từ nhà cung cấp quen (khớp PO 100%, giá trị < 5 triệu đồng); chuyển toàn bộ ca lệch hoặc nghi lỗi sang hàng chờ | Kế toán viên duyệt 100% ca AI không chắc/lệch PO/giá trị ≥ 5 triệu (~15%) và kiểm mẫu ngẫu nhiên 10% nhóm hóa đơn chuẩn | Tỷ lệ hóa đơn kế toán phải sửa < 15% trên ≥ 500 ca hóa đơn chạy thử (độ tin cậy > 95%); 0 lỗi nghiêm trọng (sai MST, sai tiền thuế GTGT, duyệt trùng) trên ≥ 500 ca hóa đơn (chứng minh tỷ lệ lỗi thật < 0,6% theo Quy tắc ba); điểm đánh giá của kế toán ≥ 4/5; Trưởng sản phẩm và Kế toán trưởng chất lượng ký xác nhận (đường lùi: có lỗi sai thuế → lùi Mức 0) | Dữ liệu: bộ đề chuẩn ≥ 200 ca có nhãn lỗi và danh mục PO chuẩn hóa; Hạ tầng: hàng chờ duyệt ca không chắc và bảng đo tỷ lệ sửa; Tuân thủ: quy trình ẩn danh dữ liệu cá nhân trên chứng từ và lưu vết đối chiếu; Con người: phân công kế toán viên trực hàng chờ và kế toán tổng hợp xử lý ca lệch PO | 25% | Kế toán viên (mẫu chuẩn) và Kế toán tổng hợp (ca lệch PO/thuế) |
| Mức 2 · Tự động một phần | Tự đối chiếu, kiểm lỗi thuế và tạo bút toán hạch toán nháp theo quy tắc riêng cho phần lớn hóa đơn (< 20 triệu đồng), tự chuyển ca ngoại lệ lên người | Kế toán tổng hợp chỉ xử lý các ca chuyển lên (~5%) và kiểm tra ngẫu nhiên 5% hóa đơn AI tự thông qua (kèm ca lỗi mồi chống thiên lệch tự động) | Tỷ lệ đối chiếu và hạch toán nháp đúng ≥ 97% trên ≥ 500 ca hóa đơn bộ đề mở rộng (chắc > 95%); 0 lỗi nghiêm trọng sai tiền thuế hoặc duyệt trùng trên ≥ 1.000 ca hóa đơn ở Mức 1 (chứng minh tỷ lệ lỗi thật < 0,3% theo Quy tắc ba); tỷ lệ người duyệt bắt trúng ca lỗi mồi ≥ 90%; Trưởng sản phẩm và Phụ trách tuân thủ ký xác nhận (đường lùi: khiếu nại sai lệch > 1% → lùi Mức 1) | Dữ liệu: bộ đề mở rộng ≥ 500 ca và quy tắc hạch toán tự cập nhật theo từng SME; Hạ tầng: bảng giám sát thời gian thực, cơ chế cài ca lỗi mồi và công tắc lùi Mức 1; Tuân thủ: hoàn tất hồ sơ phân loại rủi ro tài chính–thuế trước Mức 2 (Luật Trí tuệ nhân tạo, Điều 9); Con người: kế toán tổng hợp trực ngoại lệ và lịch rà soát giữ kỹ năng kiểm lỗi | 10% | Kế toán tổng hợp |
| Mức 3 · Tự động có giám sát | Tự đối chiếu, kiểm lỗi và đẩy trọn quy trình bút toán nháp vào phần mềm kế toán cho nhóm hóa đơn định kỳ có hợp đồng trong hạn mức | Kế toán trưởng theo dõi bảng chỉ số sai lệch hàng ngày, xử lý ngoại lệ bất thường và kích hoạt lùi mức ngay khi vượt ngưỡng | Tỷ lệ đúng ≥ 99% và ngoại lệ cần can thiệp < 3% trên ≥ 1.000 ca hóa đơn định kỳ so sánh song song với nhóm đối chứng làm tay; 0 lỗi nghiêm trọng sai tiền thuế trên ≥ 3.000 ca hóa đơn liên tiếp ở Mức 2 (chứng minh tỷ lệ lỗi thật < 0,1% theo Quy tắc ba); Giám đốc vận hành và Kế toán trưởng ký xác nhận (đường lùi: phát sinh lỗi nghiêm trọng hoặc ngoại lệ > 5% → lùi Mức 2) | Dữ liệu: tập kiểm thử hồi quy ≥ 1.000 ca cập nhật hàng quý theo văn bản thuế mới; Hạ tầng: cảnh báo bất thường giá trị/tần suất và tự ngắt đẩy sổ khi vượt ngưỡng; Tuân thủ: kiểm toán định kỳ nhật ký AI theo quý và lưu trữ bằng chứng kế toán; Con người: kế toán trưởng nắm quyền dừng hệ thống ngay lập tức và kiểm mẫu 5% kiểm soát nội bộ | 5% | Kế toán trưởng (giám sát ngoại lệ và kiểm soát nội bộ) |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 120
- Chi phí hạ tầng, công cụ khác mỗi việc: 280
- Số phút mỗi lần duyệt: 2
- Chi phí một giờ của người duyệt: 90.000
- Doanh thu hoặc giá trị mỗi việc: 2.500
- Nguồn các số trên: Ước lượng độc lập (chưa có CS9), đơn vị đồng cho 1 hóa đơn đầu vào: mô hình 120 đ (~1.900 token đọc XML/PDF và xuất JSON bằng mô hình tầm trung); hạ tầng 280 đ (OCR PDF, lưu nhật ký kiểm toán và API phần mềm kế toán chia trên 10.000 hóa đơn/tháng); thời gian duyệt 2 phút/hóa đơn; chi phí giờ 90.000 đ (lương và bảo hiểm kế toán viên SME ~15,8 triệu đ/176 giờ, giả định tính gộp công duyệt trong gói dịch vụ có đội QA hỗ trợ); doanh thu 2.500 đ/hóa đơn (gói 1.250.000 đ/tháng cho hạn mức 500 hóa đơn, thấp hơn ~67% so với chi phí kế toán nhập tay 5 phút là 7.500 đ/hóa đơn).

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 3.400 | -36% |
| Mức 1 | 25% | 1.150 | 54% |
| Mức 2 | 10% | 700 | 72% |
| Mức 3 | 5% | 550 | 78% |

- Kết luận từ bảng C: Biên lợi nhuận chỉ vượt ngưỡng mục tiêu ≥ 60% từ Mức 2 (biên 72%, chi phí 700 đ/hóa đơn) và đạt 78% ở Mức 3. Mức 0 lỗ (-36%, chi phí 3.400 đ) và Mức 1 chưa đạt biên 60% (54%, chi phí 1.150 đ), nên Mức 0–1 phải triển khai quy mô nhỏ và ngắn hạn (chỉ thử 15 đại lý kế toán/SME) để gom đủ dữ liệu qua cổng, lấy Mức 2 làm đích mở rộng thương mại.
