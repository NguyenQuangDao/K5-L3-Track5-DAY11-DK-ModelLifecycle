# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0 (`VAN_HANH`, ngưỡng 0.50); 8 ký tự đầu mã băm mô hình là `2d8267ed` (`ket-qua/so-mo-hinh.json`).
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2 (`PHAT_TRIEN -> VAN_HANH` bởi `NHOM_PT`) bị cổng từ chối vì nhảy cóc qua bước `KIEM_DINH`, vi phạm tách nhiệm vụ (nhóm phát triển tự duyệt mô hình mình làm), thiếu bằng chứng `EV-CN`, `EV-GS` và thiếu `--ghi-chu` nêu căn cứ quyết định.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: `UB_AI` (Ủy ban Quản trị AI) duyệt chuyển từ `KIEM_DINH` sang `VAN_HANH` ở bước 4, dựa trên báo cáo kiểm định độc lập (`EV-KD`), kế hoạch giám sát sau triển khai (`EV-GS`) và thiết kế giám sát của con người (`EV-CN`).

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: Tháng T4 là tháng đầu tiên chạm ngưỡng dừng, bật cùng lúc ba chỉ số: `PSI_DAU_VAO` = 1.29 (>= 0.25), `TY_LE_KHOP` = 0.57 (<= 0.58) và `LECH_TY_LE_DUYET` = 0.32 (>= 0.20).
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): Mã `TD-03` (`DU_LIEU_NGUON`): Phòng Đào tạo đổi bộ đề bài kiểm tra lái xe và luật sang đề B nhưng không báo cho chủ mô hình (`bao_cho_chu_mo_hinh = KHONG`), làm phân bố điểm đầu vào lệch hoàn toàn (`PSI` điểm bài kiểm tra = 1.29).
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Nhóm ứng viên nữ bị ảnh hưởng rõ khi `DI` giới tính hạ từ 0.99 xuống 0.83 (chạm mức cảnh báo `<= 0.85`): số ứng viên nữ tăng lên 283 người (theo `TD-05` hợp tác Hội Nữ lái xe) với 77% có từ 2 năm kinh nghiệm trở xuống, kéo tỷ lệ đề xuất duyệt nữ xuống 0.47 (nam là 0.56).

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Đầu vào không trôi thêm — `PSI` lớn nhất của T6 là 0.17, giảm nhẹ so với mức 0.18 của T5 (`ket-qua/theo-doi.md`).
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: Ngưỡng duyệt thực tế trong nhật ký vận hành tháng 6 bị đổi thành 0.58 thay vì ngưỡng đã được duyệt là 0.50, và thay đổi này không có trong nhật ký thay đổi.
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: Có 84 hồ sơ (trên 800 quyết định) bị đề xuất khác đi so với ngưỡng chuẩn 0.50 (gồm 36 nữ và 48 nam; trong đó nhân viên vẫn duyệt 44 hồ sơ), nhưng nhóm nữ chịu tác động nặng hơn hẳn khi tỷ lệ đề xuất duyệt nữ tụt xuống 0.29 (so với 0.47 ở nam) và `DI` giới tính rơi xuống 0.62.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Thay đổi ngưỡng mô hình cấp 3 phải được Chủ hệ thống (`CHU_HT`) đề xuất, Phòng Rủi ro AI (`RR_AI`) / Ủy ban Quản trị AI (`UB_AI`) phê duyệt (sau kiểm định tác động) và ghi đầy đủ vào sổ đăng ký mô hình (`ket-qua/so-mo-hinh.json`) cùng nhật ký thay đổi (`nhat-ky-thay-doi.csv`).

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG — quyết định tuyển dụng ảnh hưởng trực tiếp đến từng ứng viên; nhân viên phải xem đề xuất, lý do và giới hạn trước khi quyết định cuối.
- Ai được đảo một đề xuất của mô hình: Nhân viên tuyển dụng (VH), ghi lại quyết định cuối và lý do đảo trong nhật ký quyết định.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: Chủ hệ thống (CHU_HT) dừng trong 1 giờ; Trưởng phòng Rủi ro AI (RR_AI) có quyền yêu cầu tạm dừng; Ủy ban Quản trị AI (UB_AI) quyết định cho vận hành lại.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: Tỷ lệ nhân viên đảo đề xuất ở T1 là 0.29 và tăng lên 0.43 ở T4. Điều này cho thấy khi nguồn dữ liệu đầu vào bị đổi thang điểm đột ngột ở T4 (`TD-03`), nhân viên tuyển dụng trong vòng quyết định đã nhận ra sự bất thường và chủ động đảo gần một nửa số đề xuất của mô hình thay vì nhắm mắt làm theo.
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
