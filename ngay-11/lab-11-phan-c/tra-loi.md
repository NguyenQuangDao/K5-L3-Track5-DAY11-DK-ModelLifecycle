# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân. Số ngoài Phần C có ghi file nguồn. "Thật" ở đây là khớp với quyết định cuối của nhân viên, tức nhãn thay thế, không phải kết quả lái xe.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: **T4**, chênh **+0.214** (tháng lệch thứ hai là T5, +0.071).
- Độ chính xác ước lượng và thật của tháng đó: ước lượng **0.780**, thật **0.566**. Ước lượng của T4 cao nhất trong sáu tháng, đúng vào tháng độ chính xác thật thấp nhất.
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: Giả định **không có trôi khái niệm**. **TD-03** đổi bài kiểm tra sang đề B trong T4 mà không báo chủ mô hình. Cùng một điểm bài kiểm tra không còn mang nghĩa như ở đề A, nên quan hệ giữa điểm mô hình và nhãn khác với T1. CBPE vẫn dùng bảng hiệu chỉnh của T1 nên tin vào các điểm bị đẩy cao. PSI điểm bài kiểm tra cũng lên 1.29 (`ket-qua/theo-doi.md`), nên dữ liệu có thể còn rơi vào vùng mô hình ít gặp, là giả định thứ hai cần nghi ngờ.
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: **Không**. T6 ước lượng 0.698, thật 0.664, chênh chỉ +0.034. Ước lượng có giảm nhẹ so với 0.711 ở T5, nhưng mức đó không đủ để báo động và không chỉ ra nguyên nhân. Đổi ngưỡng từ 0.50 lên 0.58 không làm đổi điểm hay quan hệ điểm với nhãn; nó chỉ lật đề xuất của các hồ sơ có điểm trong khoảng 0.50–0.58, nơi mô hình vốn gần như không chắc, nên độ chính xác kỳ vọng thay đổi ít. CBPE đo độ chính xác chung, không kiểm ngưỡng có được duyệt không và không thấy DI đã tụt còn 0.62 (`ket-qua/theo-doi.md`).

## 2 · Conformal

- q̂: **0.6767** (giá trị thứ 721 trong 800 điểm của T1, α = 0.1).
- Tháng độ phủ thấp nhất và độ phủ: **T4**, độ phủ **0.741**, so với mức bảo đảm 0.90.
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: **Nữ**, 0.848 so với Nam 0.911. Độ phủ chung của T1 là 0.902 nên vẫn "đạt 90%" mà che mất nhóm Nữ. Nữ thấp hơn Nam ở cả sáu tháng, thấp nhất là 0.657 ở T4. Có thể hiệu chuẩn riêng từng nhóm (Mondrian), nhưng T1 chỉ có 112 ứng viên nữ (`ket-qua/theo-doi.md`) nên q̂ của nhóm Nữ sẽ kém ổn định hơn.
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: Bảo đảm chỉ đúng khi hồ sơ mới **hoán đổi được** với hồ sơ hiệu chuẩn T1. TD-03 đổi sang đề B làm hồ sơ T4 đến từ phân phối khác và quan hệ điểm với nhãn cũng khác, nên q̂ tính trên T1 không còn phù hợp.
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: **Số ca có tập hai nhãn {DUYET, TU_CHOI}**, tức số ca cần chuyển người xét. Độ phủ thì phải chờ nhãn. Không được đọc "ít ca chuyển người" là tin tốt: ở T4 số này **giảm** từ 379 (T1) xuống 257, mô hình tỏ ra chắc chắn hơn đúng lúc sai nhiều nhất. Vì vậy cần báo động khi số ca lệch khỏi nền theo **cả hai chiều**.

## 3 · Ký số

- Tháng bị từ chối chạy: **T6**, vì ngưỡng đang chạy là 0.58 còn ngưỡng đã ký là 0.50 (UB_AI duyệt ở TD-01). T1–T5 được chấp nhận.
- Số quyết định bị lật: **84** trên 800 quyết định của T6.
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: Nhóm đổi `0.50` thành `0.58` trên một bản sao của `chu-ky-van-hanh.json` rồi chạy lại `ky`. Chữ ký báo **SAI (tuyên bố bị sửa sau khi ký, hoặc sai khóa)** và **cả sáu tháng đều bị TỪ CHỐI chạy**, kể cả T6 dù ngưỡng 0.58 lúc này trùng với file. Người sửa không có khóa thì không tạo lại được HMAC khớp với nội dung mới. Xóa file rồi chạy lại thì script ký lại từ đầu với ngưỡng 0.50 và chỉ còn T6 bị từ chối. File trong `ket-qua/` là bản chưa sửa.
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: HMAC dùng **khóa bí mật chung**, nên ai kiểm được chữ ký thì cũng ký được, và không chứng minh được ai đã ký. Sigstore cấp chứng thư ngắn hạn (Fulcio) gắn với **danh tính** người hoặc hệ thống ký, rồi ghi lần ký vào nhật ký minh bạch Rekor. Bên kiểm không cần giữ khóa bí mật, và một lần ký lại trái phép sẽ để lại dấu vết công khai.

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: Đặt ba kỹ thuật ở ba thời điểm, vì mỗi kỹ thuật im lặng ở một chỗ khác nhau.
  - **Trước khi chạy · ký số:** Hệ thống chỉ nạp mô hình và ngưỡng có chữ ký hợp lệ sau khi UB_AI duyệt; sai chữ ký, sai mã băm hoặc sai ngưỡng thì không chạy và báo CHU_HT. Cách này chặn T6 ngay từ quyết định đầu tiên thay vì để 84 đề xuất bị lật. *Giới hạn:* chữ ký chỉ chứng minh đúng thứ đã duyệt, không chứng minh mô hình còn tốt; T4 vẫn được "chấp nhận" dù độ chính xác thật chỉ 0.566.
  - **Khi chưa có nhãn · CBPE và số ca chuyển người:** Theo dõi hằng tháng cùng với PSI; ca có tập hai nhãn thì chuyển nhân viên xét. Khi PSI chạm ngưỡng dừng 0.25 của nhóm (`ngay-11/nguong.csv`) thì không dùng CBPE làm bằng chứng để tiếp tục chạy. *Giới hạn:* CBPE sai khi có trôi khái niệm (T4 báo 0.780, thật 0.566), và số ca chuyển người cũng có thể giảm khi mô hình sai nhiều hơn.
  - **Khi nhãn về · độ phủ conformal:** So độ phủ với 0.90, tách Nam và Nữ; tụt rõ thì RR_AI điều tra, và chỉ hiệu chuẩn lại sau khi biết nguyên nhân. *Giới hạn:* tín hiệu đến muộn theo nhãn, chỉ bảo đảm trung bình chung khi dữ liệu còn hoán đổi được, và nhãn hiện tại là quyết định của nhân viên nên có thể mang sẵn thiên lệch của họ.
  - **Kết luận:** Ba kỹ thuật bổ sung chứ không thay thế PSI, DI, nhật ký thay đổi và việc lấy mẫu nhãn độc lập. Trong sáu tháng này, ký số bắt T6, còn T4 chỉ lộ ra nhờ PSI (sớm) và độ phủ (khi có nhãn). Đề nghị Ủy ban ưu tiên ký số trước vì nó chặn được sự cố, hai kỹ thuật còn lại chỉ phát hiện.
