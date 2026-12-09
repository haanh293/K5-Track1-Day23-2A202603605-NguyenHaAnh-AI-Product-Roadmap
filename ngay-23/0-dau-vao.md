# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | Chưa có (chọn sản phẩm làm mới ở Lab 23) | Ước lượng chi phí mô hình, hạ tầng, thời gian kế toán duyệt và giá trị mỗi hóa đơn cho mục B (NV3); để mức tự tin thấp (0,5) ở NV2 và đưa việc đo chi phí thực tế trong thử nghiệm vào tầng Bây giờ |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Chưa | Chưa có (chọn sản phẩm làm mới ở Lab 23) | Liệt kê danh sách việc và giả thuyết từ mô tả sản phẩm hiện tại; đưa việc phỏng vấn nhanh 10 đại lý kế toán SME về lỗi hóa đơn hay gặp nhất để chốt phạm vi tầng Bây giờ |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Chưa | Chưa có (chọn sản phẩm làm mới ở Lab 23) | Tạo việc chìm "lập bộ bằng chứng chạy thử gồm nhật ký lỗi, danh sách rủi ro sai thuế và báo cáo đo thử" trong danh sách NV1 và đưa vào tầng Bây giờ |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Chưa | Chưa có (chọn sản phẩm làm mới ở Lab 23) | Tạo việc chìm "xây bộ đề chuẩn 200 hóa đơn đầu vào có nhãn lỗi (trùng, sai MST, sai thuế suất) kèm tiêu chí chấm" trong danh sách NV1 và đưa vào tầng Bây giờ; chấm Sẵn sàng đánh giá ≤ 0,3 ở NV2 |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Chưa có (chọn sản phẩm làm mới ở Lab 23) | Tạo việc chìm "phân loại rủi ro tài chính–thuế, gắn nhãn tương tác với AI từ Mức 0 và quy trình ẩn danh/bảo vệ dữ liệu hóa đơn" trong danh sách NV1, bắt buộc hoàn tất trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | Chưa có (chọn sản phẩm làm mới ở Lab 23) | Áp dụng lịch rà soát mẫu theo mốc ngày 30/60/90 và 4 sự kiện trong file `4-ra-soat.md` (NV4); không cần thêm việc riêng ở NV1 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số hóa đơn đầu vào của khách hàng được đối chiếu đơn mua hàng (PO) và hạch toán nháp đúng quy định thuế trong vòng 2 phút mỗi tuần (đơn vị: hóa đơn/tuần).
- Chỉ số đầu vào 1: Tỷ lệ hóa đơn đầu vào được AI trích xuất và đối chiếu PO hoàn chỉnh mà kế toán không phải sửa tay (%).
- Chỉ số đầu vào 2: Tỷ lệ phát hiện đúng các lỗi nghiêm trọng trên hóa đơn (sai mã số thuế, sai tiền thuế GTGT, hóa đơn trùng lặp) trên bộ đề chuẩn (%).
- Chỉ số đầu vào 3: Thời gian trung bình từ lúc nhận hóa đơn XML/PDF đến khi hoàn tất đối chiếu và tạo bút toán nháp (giây/hóa đơn).
