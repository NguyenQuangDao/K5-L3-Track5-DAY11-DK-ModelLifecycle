# TEAM · Track 5 · Day 11

- **Tên nhóm:** DK
- **Lớp:** K5-L3-Track5
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi:** Theo phân công dưới đây

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Vai chính | Phân công |
|---:|---|---|---|---|---|
| 1 | `Nguyenvantung04` | Nguyễn Văn Tùng | `2A202603471` | Phụ trách kỹ thuật Lab và dữ liệu đầu ra | Chạy huấn luyện/đăng ký; chạy giám sát và áp ngưỡng; kiểm tra mọi số trong `ket-qua/`; chuẩn bị mục 1 và mục 2 của báo cáo vòng đời |
| 2 | `uscalurn` | Nguyễn Minh Nhân | `2A202603723` | Kiểm định thống kê và ngưỡng giám sát | Đăng ký trước và chạy Phần B; phụ trách ba ngưỡng đầu ở A3; rà kiểm soát thay đổi TD |
| 3 | `NguyenQuangDao` | Nguyễn Quang Đạo | `2A202603614` | **Nhóm trưởng; điều phối và capstone** | Tổ chức phân công, đối chiếu rubric, làm chu trình tái hiện, capstone ma trận kiểm soát và Charter, kiểm tra cổng/người duyệt, tổng hợp cuối và chạy `labkit` |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | Nguyễn Minh Nhân | Nguyễn Quang Đạo | Nguyễn Văn Tùng |
| Chu trình 2 · Tái hiện quyết định | Nguyễn Quang Đạo | Nguyễn Văn Tùng | Nguyễn Minh Nhân |
| Chu trình 3 · Ngưỡng | Nguyễn Văn Tùng | Nguyễn Minh Nhân | Nguyễn Quang Đạo |
| Lab 11 · Bước 1–3 | Nguyễn Văn Tùng | Nguyễn Minh Nhân | Nguyễn Quang Đạo |
| Lab 11 · Bước 4–6 | Nguyễn Minh Nhân | Nguyễn Quang Đạo | Nguyễn Văn Tùng |
| Capstone | Nguyễn Quang Đạo | Nguyễn Văn Tùng | Nguyễn Minh Nhân |
| Phần B · Kiểm định giả thuyết | Nguyễn Minh Nhân | Nguyễn Quang Đạo (B5) | Nguyễn Minh Nhân |

## Phân công song song theo đầu ra

| Luồng | Người làm chính | Đầu ra/tiến độ | Điều kiện hoàn thành |
|---|---|---|---|
| A · Cổng và sổ đăng ký | Nguyễn Văn Tùng | `ngay-11/cong-phe-duyet.csv`; `ket-qua/so-mo-hinh.json`; mục 1 báo cáo | Chạy `kiem_cong.py`; 2.0 ở `VAN_HANH`; còn lịch sử lần bị từ chối; mã băm khớp |
| B · Tái hiện và ngưỡng | Nguyễn Quang Đạo (tái hiện); Nguyễn Minh Nhân (ba ngưỡng đầu); Nguyễn Văn Tùng (dòng 4) | `ngay-11/tai-hien.csv`; `ngay-11/nguong.csv` | Chạy `kiem_tai_hien.py`, `kiem_nguong.py --du`; ngưỡng bắt T4 và T6 |
| C · Giám sát và điều tra | Nguyễn Văn Tùng + Nguyễn Minh Nhân | `ket-qua/theo-doi.*`, `canh-bao.md`, `nhat-ky-giam-sat.csv`, kết quả tháng 6 | Mức sáu tháng khớp ngưỡng; có hành động dừng và người quyết; điều tra ngưỡng/thay đổi tháng 6 |
| D · Capstone | Nguyễn Quang Đạo | `ma-tran-kiem-soat.csv`; mục “Vòng đời mô hình” trong Charter | Đủ 8 kiểm soát; chủ là chức danh nghiệp vụ/tuyến 2; không có một người giữ mọi chủ kiểm soát |
| E · Phần B | Nguyễn Minh Nhân (B0–B4, B6 và ghép B5); Nguyễn Quang Đạo (phân tích B5) | `ket-qua/phan-b-*.md`; `ngay-11/lab-11-phan-b/tra-loi.md` | Commit B0 trước khi chạy; đối chiếu bốn kết quả và chạy `labkit --phan-b` |
| F · Tổng hợp và nộp | Nguyễn Quang Đạo | `lab-11.md`; kiểm tra fork/nhánh; thư mục `ket-qua/` | Chạy `labkit`, `labkit --capstone`; sửa toàn bộ lỗi `✗`; đẩy đủ file và kết quả lên `main` |

## Quy tắc giao bàn giao

- Không sửa `du-lieu/` và `scripts/`.
- Mỗi luồng độc lập làm trên các file của mình trước, không ghi đè file người khác.
- Người tạo số ghi nguồn file/kết quả; Nguyễn Quang Đạo xác nhận số trước khi đưa vào báo cáo.
- Nguyễn Minh Nhân rà rubric Phần A/Phần B; Nguyễn Văn Tùng rà tính nhất quán lệnh–kết quả; Nguyễn Quang Đạo chốt bản nộp.
- Nếu một luồng bị chặn: gắn lỗi cụ thể trong file bàn giao và chuyển cho nhóm trưởng điều phối, không sửa dữ liệu hay script để che lỗi.

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @NguyenQuangDao

- Việc đã làm: Hoàn thành chu trình tái hiện V1–V8; tích hợp 8 kiểm soát vào ma trận và mục Vòng đời mô hình trong Charter; viết phần giám sát con người, đề xuất cho Ủy ban và đối chiếu ca thật trong báo cáo; phân tích B5 và bàn giao các đoạn lỗi cho Nhân; kiểm tra lại các checker và trạng thái nộp.
- Điều học được: Muốn giải thích một quyết định cũ cần lưu đúng phiên bản mô hình, đầu vào, code đặc trưng, ngưỡng được duyệt và người ra quyết định. Tỷ lệ khớp với nhân viên chỉ là chỉ báo, không thay thế nhãn kết quả độc lập để xác nhận mô hình đúng.

### @Nguyenvantung04

- Việc đã làm: Hoàn thiện cổng phê duyệt (`ngay-11/cong-phe-duyet.csv`), huấn luyện và đăng ký `DriverFast 2.0` (`ket-qua/so-mo-hinh.json`, thử cổng từ chối `NHOM_PT`), thiết lập ngưỡng và chạy giám sát 6 tháng (`nguong.csv`, `nhat-ky-giam-sat.csv`), chạy điều tra tháng 5–6 (`tai_hien.py`), điền mục 1–3 báo cáo vòng đời và `ngay-11/lab-11.md`.
- Điều học được: Sổ đăng ký mô hình kèm mã băm và nhật ký thay đổi giúp tách bạch nhanh giữa trôi dữ liệu đầu vào (`TD-03` ở T4) và thay đổi cấu hình không qua duyệt (`0.58` ở T6), tránh huấn luyện lại sai hướng.

### @uscalurn

- Việc đã làm: Đăng ký trước bốn giả thuyết, chạy Phần B và đối chiếu kết quả với nhật ký thay đổi. Rà ba ngưỡng PSI, tỷ lệ khớp và DI; T4 và T6 đều chạm ngưỡng dừng trên bản nhóm.
- Điều học được: T4 và T6 có cùng p-value bootstrap nhỏ nhất, nhưng PSI lệch rất khác nhau: 1.286 so với 0.173. Vì vậy phải báo cả p-value lẫn độ lớn của thay đổi.
