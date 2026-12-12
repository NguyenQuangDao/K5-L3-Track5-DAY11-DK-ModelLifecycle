# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: …
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: …
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: …

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: …
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): …
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: …

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): …
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: …
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: …
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: …

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG — quyết định tuyển dụng ảnh hưởng trực tiếp đến từng ứng viên; nhân viên phải xem đề xuất, lý do và giới hạn trước khi quyết định cuối.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (VH), ghi lại quyết định cuối và lý do đảo trong nhật ký quyết định.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: Chủ hệ thống (CHU_HT) dừng trong 1 giờ; Trưởng phòng Rủi ro AI (RR_AI) có quyền yêu cầu tạm dừng; Ủy ban Quản trị AI (UB_AI) quyết định cho vận hành lại.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: …
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Chỉ huấn luyện lại khi nguyên nhân trôi đã rõ, có nhãn kết quả hợp lệ và phiên bản mới đi lại qua G2–G4; ngừng dùng nếu mục đích hoặc quyền dùng dữ liệu không còn, hay không thể khắc phục vi phạm ngưỡng an toàn.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): TAM_DUNG
- Lý do: ngừng dùng ngưỡng 0.58; chỉ khôi phục sau khi xác nhận ngưỡng được duyệt và rà soát các quyết định bị ảnh hưởng.
- Ba việc phải làm, mỗi việc có người chịu và hạn:
  1. **Chủ hệ thống (CHU_HT):** khôi phục ngưỡng đã duyệt 0.50 hoặc giữ mô hình tạm dừng; hoàn thành trong **1 giờ**, ghi quyết định vào nhật ký thay đổi và báo Ủy ban.
  2. **Trưởng phòng Rủi ro AI (RR_AI):** bảo toàn nhật ký, đối chiếu 84 hồ sơ bị đề xuất khác đi với ngưỡng được duyệt, chuyển hồ sơ cần xem lại cho nhân viên tuyển dụng; hoàn thành trong **1 ngày làm việc**.
  3. **Ủy ban Quản trị AI (UB_AI):** quyết định cho vận hành lại sau khi có xác nhận kiểm định độc lập, kiểm tra phân quyền thay đổi và kế hoạch giám sát; hoàn thành trong **5 ngày làm việc**.

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.

- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: **THAY_DOI_KHONG_DUYET; T6**, vì thay đổi triển khai không được kiểm soát làm hệ thống chạy sai cấu hình, tương tự ngưỡng không được duyệt.
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: **97 email**; không có quy trình yêu cầu người nhận phải xác minh, phối hợp leo thang và dừng hệ thống, nên cảnh báo không thành hành động.
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): **hơn 400.000 hồ sơ; KHONG_VI_PHAM** theo kết luận điều tra về vi phạm luật cho vay công bằng. Một khiếu nại cá nhân cần được xem xét nhưng tự nó không chứng minh có phân biệt đối xử mang tính hệ thống.
- SR 11-7: ba thành phần của thẩm định mô hình: **tính hợp lý về khái niệm; giám sát liên tục; phân tích kết quả**.
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: **TY_LE_KHOP** là chỉ báo gần nhất vì so đề xuất với quyết định cuối của nhân viên; đây không phải nhãn kết quả độc lập, có thể bị thiên lệch tự động hóa và phản hồi vòng kín, còn nhãn kết quả thật đến muộn nên chưa xác nhận được chất lượng dự đoán.

Nguồn sơ cấp: lệnh SEC số 34-70694 (Knight Capital); báo cáo điều tra NYDFS về Apple Card (3/2021); hướng dẫn Federal Reserve SR 11-7 (4/4/2011), các liên kết trong `ngay-11/ca-that.md`.
