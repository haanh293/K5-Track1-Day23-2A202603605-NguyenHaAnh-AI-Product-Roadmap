# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Thử nghiệm trợ lý AI đối chiếu hóa đơn đầu vào (Mức 0→1) với 15 đại lý kế toán SME, mục tiêu sửa < 15%, 0 lỗi nghiêm trọng trên ≥ 500 ca và ≥ 60% đại lý ký gói 1,25 triệu/tháng, để quyết định lên Mức 2 (biên 72%) vào ngày 90. |
| 2. Ba việc chính | Bây giờ (giao ngày 60): Bộ đề 200 ca, tuân thủ AI và đối chiếu hóa đơn Mức 0→1.<br>Tiếp theo (chốt ngày 90): Hạch toán nháp đẩy MISA/Fast Mức 2 (biên 72%), mua báo cáo tháng.<br>Sau này: Hóa đơn định kỳ Mức 3 khi đạt 0 lỗi/3.000 ca và biên ≥ 70%. |
| 3. Cần gì | Nhân sự: 1 Trưởng sản phẩm, 1 kỹ sư AI, 1 kế toán chuyên môn (40 giờ gán nhãn 200 ca và rà ca lệch). Ngân sách thử nghiệm tối đa 35 triệu đồng (khống chế lỗ Mức 0–1). Dữ liệu: 200 hóa đơn XML/PDF ẩn danh và danh mục PO từ 15 đại lý. |
| 4. Rủi ro lớn nhất | Rủi ro lớn nhất: AI đọc sai PDF scan mờ hoặc lọt lỗi thuế suất khiến kế toán phải sửa ≥ 20% và không ký gói trả phí. Kiểm chứng sớm: chấm bộ đề 200 ca (đồng thuận ≥ 92% ngày 30) và chạy ≥ 500 ca Mức 0 trước ngày 60. |
| 5. Khi nào xem lại | Định kỳ: Ngày 30 (bộ đề 200 ca, nhãn AI), Ngày 60 (cổng lên Mức 1 trên 500 ca), Ngày 90 (quyết định lên Mức 2 hoặc dừng). Theo sự kiện: khi có mô hình mới/báo ngừng (≤ 90 ngày), giá đổi ≥ 20%, MISA/Fast ra tính năng tương tự hoặc luật thuế/AI mới. |

## B · Slide

- Link hoặc file slide: [ngay-23/slide-lanh-dao.pdf](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ có ngày giao cụ thể: ngày 60 bàn giao bản thử Mức 0 (kèm bộ đề 200 ca, nhật ký truy vết và nhãn tuân thủ AI), hoàn tất đo Mức 1 vào ngày 90. Tầng Tiếp theo (tích hợp MISA/Fast ở Mức 2) chưa hứa ngày giao mà cam kết ngày ra quyết định là ngày 90 dựa trên kết quả cổng Mức 1 (sửa < 15%, 0 lỗi nghiêm trọng trên ≥ 500 ca). Tầng Sau này (hóa đơn định kỳ Mức 3) không hứa ngày; chỉ triển khai khi đạt điều kiện 0 lỗi trên ≥ 3.000 ca Mức 2 và giữ biên ≥ 70%. |
| Nếu sai thì sao? | Hệ thống có hai chốt chặn rủi ro. Thứ nhất, mốc cảnh báo sớm ở ngày 60: nếu chạy thử 500 ca Mức 0 mà tỷ lệ sửa ≥ 15% hoặc phát sinh lỗi sai tiền thuế, tôi báo lãnh đạo ngay và giữ Mức 0 để sửa lỗi gốc, không lên Mức 1. Thứ hai, điều kiện dừng bắt buộc ở ngày 90: nếu tỷ lệ sửa vẫn ≥ 20%, còn lỗi nghiêm trọng trên 500 ca hoặc dưới 60% (dưới 9/15) đại lý đồng ý dùng tiếp gói 1,25 triệu đ/tháng, ta dừng mở rộng hoặc dừng dự án; mức lỗ tối đa toàn giai đoạn thử nghiệm được khống chế không quá 35 triệu đồng. |
