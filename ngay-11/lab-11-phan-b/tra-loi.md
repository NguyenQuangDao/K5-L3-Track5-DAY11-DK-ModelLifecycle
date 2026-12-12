# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Phân phối đầu vào tháng t giống tập kiểm định cố định | Ít nhất một trong bốn đặc trưng đổi phân phối | 0,01 mỗi tháng. Dùng phân vị 99% của PSI lớn nhất trong bốn đặc trưng qua bootstrap | Một phía: PSI lớn bất thường |
| Đặc trưng × tháng | Tỷ trọng ở từng khoảng giống tập kiểm định | Ít nhất một tỷ trọng khác | 0,05 khi chưa hiệu chỉnh; Bonferroni 0,05/24; Benjamini–Hochberg với FDR 5% | Không đặt trước chiều lệch; χ² lấy đuôi trên |
| Tỷ lệ duyệt theo thời gian | Xác suất mô hình đề xuất duyệt không đổi so với nền T1–T2 | Xác suất đề xuất duyệt tăng hoặc giảm so với nền | Không đặt α chung cho cả chuỗi. CUSUM dùng k = 0,5 và h = 5; ARL₀ khoảng 465 quan sát mỗi phía theo thiết kế của lab | Hai phía: theo dõi cả tăng và giảm |
| DI giới tính tháng t | So với ngưỡng: DI = 0,80. Tính cỡ mẫu: DI = 0,91 | So với ngưỡng: DI ≠ 0,80. Tính cỡ mẫu: DI < 0,91, xét trường hợp DI thật = 0,80 | α = 0,05. Khoảng tin cậy bootstrap phân tầng 95% khi so ngưỡng; lực 80% khi tính cỡ mẫu | Hai phía khi so ngưỡng; một phía giảm khi tính cỡ mẫu |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: **0.019**.
- Các tháng bác bỏ H0 ở α đã đăng ký: **T3, T4, T5 và T6** (mỗi tháng p bootstrap = 0.0005). Không bác bỏ ở T1 (0.1059) và T2 (0.3018).
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: 0,10 cao hơn nhiều so với phân vị 99 là 0.019. Dùng 0,10 thì khó phát cảnh báo hơn và có thể bỏ qua thay đổi nhỏ. Đây là ngưỡng vận hành, không phải mức ý nghĩa 1%.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Có. Với điểm bài kiểm tra, cả hai đều cho 0.017 ở độ chính xác hiển thị; ba đặc trưng còn lại cũng khớp. Tập kiểm định được giữ cố định; chỉ mẫu tháng có nhiễu lấy mẫu. Hệ số 1/M + 1/N dành cho trường hợp cả hai mẫu đều thay đổi.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không. Hai p-value cùng chạm sàn 1/2001, nhưng PSI ở T4 là 1.286 (điểm bài kiểm tra), cao hơn nhiều so với 0.173 ở T6 (số năm kinh nghiệm). So độ lớn bằng PSI và điều tra tác động riêng; p-value không xếp mức độ nghiêm trọng.

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: **6/24, 5/24, 5/24**.
- Ô bị loại sau hiệu chỉnh: **T5 × loại xe** (χ² = 7.0, p = 3.06e-02). Cả Bonferroni và BH đều không giữ ô này.
- Vì sao ô đó nhiều khả năng là báo động sai: p = 0.0306 chỉ vừa qua ngưỡng thô 0,05, cao hơn ngưỡng Bonferroni 0.00208 và không qua BH. Nếu cả 24 H0 đều đúng, kỳ vọng có 1,2 báo động sai khi chưa hiệu chỉnh; ô này đáng kiểm tra lại chứ chưa đủ căn cứ kết luận có trôi.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): **Q02406**, phía tăng; báo tại Q02421. Nhật ký ghi TD-03 đổi sang đề B trong T4.
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): **Q04107**, phía giảm; báo tại Q04116. Nhật ký quyết định cho thấy ngưỡng chạy là 0.58 thay vì 0.50 đã duyệt.
- Báo động không nối được với thay đổi nào trong nhật ký: **T2, phía giảm, báo tại Q01503** (bắt đầu ước lượng Q01494). Không có sự kiện T2 trong nhật ký thay đổi.
- Giải thích bằng ARL0: Khi quá trình ổn định, thiết kế CUSUM của lab có ARL₀ khoảng 465 quan sát mỗi phía. Với 4.800 quyết định, có báo động ngẫu nhiên là chuyện có thể xảy ra. Không kết luận T2 có sự cố chỉ từ CUSUM.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: **T4 [0.91, 1.00]** nằm trên ngưỡng; **T6 [0.50, 0.75]** nằm dưới ngưỡng. T1, T2, T3 và T5 chưa đủ bằng chứng để kết luận DI khác 0,80.
- Số ứng viên nữ cần để phát hiện DI = 0,80: **362 ứng viên nữ**, tương đương khoảng 4 tháng nếu có 100 người mỗi tháng. Đây là cận dưới với lực 80%, α = 0,05 một phía và tỷ lệ đề xuất duyệt của nam được coi là cố định.
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: Báo DI, cỡ mẫu từng nhóm và khoảng tin cậy mỗi tháng. Nếu mẫu ít, bổ sung cửa sổ lũy kế khoảng 4 tháng hoặc đến khi có ít nhất 362 hồ sơ nữ. Giữ cảnh báo theo tháng để không che mất sự cố đột ngột như T6.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 2, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu:
  - **1:** Gộp sáu tháng có thể che một đợt trôi mạnh ở một tháng, như T4.
  - **2:** Ghi ngưỡng trước khi có dữ liệu là hợp lý, nhưng báo cáo chỉ nêu chữ ký của Nhóm Kiểm định mà không cho thấy ai có thẩm quyền đã phê duyệt ngưỡng để áp dụng.
  - **3:** Không hiệu chỉnh 240 phép kiểm thì hai p-value dưới 0,05 chưa đủ để kết luận có trôi và huấn luyện lại.
  - **5:** Chênh DI từ 0,91 lên 0,99 chưa cho biết mức tăng có vượt nhiễu lấy mẫu hay có phải do bản cập nhật.
  - **6:** Chọn ngưỡng sau khi nhìn dữ liệu để chỉ báo đúng một tháng là chỉnh theo kết quả, không còn là đánh giá độc lập.
  - **8:** Không thấy đầu vào vượt ngưỡng không chứng minh độ chính xác giữ nguyên; phải kiểm tra nhãn độc lập và cấu hình đã chạy.
  - **10:** p = 0,03 chưa qua hiệu chỉnh và không đo độ lớn của thay đổi, nên không đủ căn cứ dừng mô hình.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): TP = **843**, FP = **6.128**, FN = **1.709**, TN = **29.775** lượt nhập viện.
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: **33,03% / 12,09% / 82,93% / 8,27** lượt cảnh báo cho một ca thật được phát hiện.
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: Nếu dữ liệu đầu vào đã có dấu vết bác sĩ nghi ngờ hoặc can thiệp, mô hình có thể học dấu hiệu liên quan đến chính cách gắn nhãn thay vì dự báo nhiễm khuẩn huyết trước khi bác sĩ nhận ra.
- Một lý do AUC theo khung giờ bị lệch: Một lượt nhập viện dài sinh nhiều khung giờ, nên được tính nhiều hơn lượt ngắn. Các dự báo cùng bệnh nhân cũng không độc lập; AUC theo giờ trả lời câu hỏi khác AUC theo lượt nhập viện.
- Giai đoạn COVID hiện ra ở kiểm định nào: CUSUM trên chuỗi tỷ lệ cảnh báo: cộng dồn phần tăng so với giai đoạn nền để báo thay đổi kéo dài. Tín hiệu này không tự chứng minh chất lượng dự báo giảm.

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: 9,38% ở tuần −21 và 20,55% ở tuần +21. Chênh **11,16 điểm phần trăm**; KTC Wald 95% **[10,04; 12,29] điểm phần trăm**, không chứa 0 nếu tạm coi các bệnh-nhân-ngày là độc lập.
- Tuần CUSUM báo động: **+14 ngày** nếu chuẩn hóa bằng trung bình và độ lệch chuẩn mẫu của tỷ lệ ở sáu tuần đầu (8,99% và 0,434 điểm phần trăm). Với k = 0,5, h = 5, tổng dồn ở +7 là 3,60 và ở +14 là 17,39. Tín hiệu trong bảng gộp phù hợp với việc cần rà cảnh báo; không xác định ngày Michigan tạm dừng.
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: Nếu các ngày của cùng một người tương quan dương, cỡ mẫu hiệu dụng nhỏ hơn. KTC theo giả định độc lập sẽ quá hẹp và p-value thường nhỏ hơn so với phân tích có tính cụm bệnh nhân.
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: Các số này cho thấy tải và tỷ lệ cảnh báo đổi, chưa đủ để phân biệt thay đổi cơ cấu bệnh nhân với thay đổi quan hệ giữa đầu vào và sepsis. Cần nhãn đã đối soát theo giai đoạn mới kết luận được độ nhạy hoặc PPV có giảm không.

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: Là ngưỡng sàng lọc. DI ở T6 là 0.62 và cả KTC [0.50, 0.75] dưới 0,80; T5 có DI 0.83 nhưng KTC [0.71, 0.96] còn cắt ngưỡng. Chỉ nhìn DI điểm sẽ bỏ qua độ bất định.
- Rủi ro còn lại nếu bỏ báo cáo DI: Theo tình huống của đề, bỏ hướng dẫn 4/5 không làm mất rủi ro tác động bất lợi theo Title VII. Bỏ đo DI còn làm mất bằng chứng để điều tra chênh lệch; các nghĩa vụ kiểm toán hoặc giám sát ở nơi áp dụng vẫn phải kiểm tra riêng.
- Câu gửi Ủy ban: Giữ 0,80 làm ngưỡng sàng lọc nội bộ, xem cùng cỡ mẫu, khoảng tin cậy và tác động lên hồ sơ trước khi quyết định can thiệp.
