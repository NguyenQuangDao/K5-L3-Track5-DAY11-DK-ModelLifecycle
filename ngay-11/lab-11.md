# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: Ở tháng 3, PSI lớn nhất là 0.17 (ở biến số năm kinh nghiệm) do chiến dịch tuyển tài xế mới `TD-02` nên các chỉ số đầu ra vẫn ổn định (tỷ lệ khớp 0.69, `DI` = 0.99), chỉ ở mức `CANH_BAO` để điều tra nghiệp vụ. Ngược lại, ở tháng 4, PSI vọt lên 1.29 ở điểm bài kiểm tra do đổi sang đề B không báo trước (`TD-03`), kéo tỷ lệ khớp tụt còn 0.57 và lệch duyệt lên 0.32 nên chạm ngưỡng `DUNG` và buộc phải tạm dừng mô hình ngay.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: Kết quả đối chiếu bằng `tai_hien.py --thang T6` cho thấy ngưỡng chạy thực tế trong nhật ký đã bị sửa từ 0.50 lên 0.58 mà không có trong nhật ký thay đổi, làm 84 hồ sơ bị đề xuất khác đi và kéo `DI` giới tính xuống 0.62 (PSI chỉ là 0.17). Nếu không có sổ đăng ký mô hình lưu bản chuẩn (`2.0`, ngưỡng 0.50, mã băm `2d8267ed`) để tái hiện, nhóm sẽ không có mốc đối chiếu và dễ chẩn đoán nhầm sang trôi dữ liệu hoặc huấn luyện lại vô ích.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: Sau Lab, nhóm muốn hạ ngưỡng cảnh báo của `LECH_TY_LE_DUYET` từ 0.10 xuống 0.08 và giữ `DI_GIOI_TINH` cảnh báo ở 0.85 nhưng bổ sung theo dõi riêng `DI` theo từng nhóm kinh nghiệm. Ở T5, dù `DI` còn 0.83 và `LECH_TY_LE_DUYET` mới 0.02, cơ cấu ứng viên nữ mới vào nghề đã thay đổi mạnh (77% có từ 2 năm kinh nghiệm trở xuống); bắt sớm tín hiệu lệch kết hợp sẽ giúp đội vận hành kiểm tra nguyên nhân trước khi `DI` rơi xuống 0.62 ở T6.

## Nguồn đã kiểm lại

- `ket-qua/so-mo-hinh.json`
- `ket-qua/theo-doi.md` và `ket-qua/theo-doi.csv`
- `ket-qua/canh-bao.md`
- `du-lieu/nhat-ky-thay-doi.csv`
- `ngay-11/ca-that.md`
