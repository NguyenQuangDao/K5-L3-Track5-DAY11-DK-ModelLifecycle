# Phân công Lab 11 · K5-L3-Track5-DAY11-DK-ModelLifecycle

**Mục tiêu:** 100/100 (Phần A 60 + Phần B 40), capstone đạt Checkpoint 3, Phần C là buffer +10.
**Nhóm 3 người, làm song song theo 3 workstream độc lập.** Mỗi file chỉ có **một người sửa**; số liệu chỉ chép từ `ket-qua/`; không sửa `du-lieu/` và `scripts/`.

> File này nằm **ngoài git repo** (thư mục cha `LAB-DAY11-TRACK5/`) để không đẩy họ tên/MSSV lên fork công khai. `TEAM.md` trong repo chỉ ghi GitHub handle.

## 0. Thành viên và workstream

| Thành viên | GitHub | MSSV | Workstream | Điểm phụ trách |
|---|---|---|---|---:|
| Nguyễn Văn Tùng | `Nguyenvantung04` | 2A202603471 | **Vận hành & sổ đăng ký** — chu trình 1, bước 1–4 và 6 của Lab | 30 |
| Nguyễn Minh Nhân | `uscalurn` | 2A202603723 | **Kiểm định thống kê** — chu trình 3, Phần B mục 0–4 và 6 | 40 |
| Nguyễn Quang Đạo (nhóm trưởng) | `NguyenQuangDao` | 2A202603614 | **Tuyến 2 & tích hợp** — chu trình 2, Phần B mục 5, báo cáo, capstone, labkit, git | 30 |

## 1. Bảng phân công tổng · 100 điểm

| Mã | Hạng mục | Điểm | Người chịu điểm | Đầu ra chính | Lệnh/kiểm | Chạy song song với |
|---|---|---:|---|---|---|---|
| A1 | Cổng và bằng chứng | 6 | Tùng | `ngay-11/cong-phe-duyet.csv` | `python3 scripts/kiem_cong.py` | C2, C3, B0 |
| A2 | Tái hiện quyết định | 6 | Đạo | `ngay-11/tai-hien.csv` | `python3 scripts/kiem_tai_hien.py` | C1, C3, B0 |
| A3 | Ngưỡng giám sát | 6 | **Nhân** (dòng 1–3), **Tùng** (dòng 4) | `ngay-11/nguong.csv` | `python3 scripts/kiem_nguong.py --du` | C1, C2 |
| A4 | Sổ đăng ký mô hình | 3 | Tùng | `ket-qua/so-mo-hinh.json`, báo cáo §1 | `python3 scripts/dang_ky.py xem` | B1–B2 |
| A5 | Nhật ký giám sát 6 tháng | 12 | Tùng | `ngay-11/nhat-ky-giam-sat.csv`, `ket-qua/canh-bao.md`, báo cáo §2 | `python3 scripts/kiem_vong_doi.py` | B2–B4, Đạo §4 |
| A6 | Điều tra tháng 6 | 9 | Tùng | `ket-qua/tai-hien.py --thang T6`, báo cáo §3 | `python3 scripts/tai_hien.py --thang T5`, `--thang T6` | B4, Đạo §6 |
| A7 | Giám sát của con người | 6 | Đạo | báo cáo §4 | `python3 scripts/kiem_vong_doi.py` | Tùng A5 |
| A8 | Đề xuất và ghi chép | 3 | Đạo (chủ), Tùng (`lab-11.md`) | báo cáo §5, `ngay-11/lab-11.md` | `python3 -m labkit` | A5, A6 |
| A9 | Đối chiếu ca thật | 9 | Đạo | báo cáo §6 | đọc nguồn gốc SEC/NYDFS/SR 11-7 | A6, B5 |
| B0 | Đăng ký trước giả thuyết | 4 | Nhân | `ngay-11/lab-11-phan-b/tra-loi.md` §0 + commit đầu | `git log` kiểm thứ tự commit | C1–C3 |
| B1 | PSI dưới H0 | 8 | Nhân | `ket-qua/phan-b-psi-null.md`, `tra-loi.md` §1 | `python3 scripts/kiem_dinh.py psi-null` | A4, A5 |
| B2 | Đa kiểm định | 8 | Nhân | `ket-qua/phan-b-da-kiem.md`, §2 | `python3 scripts/kiem_dinh.py da-kiem` | A5 |
| B3 | CUSUM | 7 | Nhân | `ket-qua/phan-b-cusum.md`, §3 | `python3 scripts/kiem_dinh.py cusum` | A5 |
| B4 | Lực kiểm định của DI | 7 | Nhân | `ket-qua/phan-b-co-mau.md`, §4 | `python3 scripts/kiem_dinh.py co-mau` | A5, A6 |
| B5 | Monitoring theatre | 6 | **Đạo** phân tích, **Nhân** dán §5 | `tra-loi.md` §5 | đọc `bao-cao-nha-cung-cap.md` | B1–B4 |
| B6 | Tự kiểm Phần B | điều kiện nộp | Nhân | `python3 -m labkit --phan-b` | — | — |

**Tổng:** A = 6+6+6+3+12+9+6+3+9 = **60**; B = 4+8+8+7+7+6 = **40**.

### Cân bằng tải

| Thành viên | Điểm A | Điểm B | Tổng | Vai chính | Việc ngoài điểm |
|---|---:|---:|---:|---|---|
| Tùng | 30 (A1+A4+A5+A6) | 0 | **30** | Chạy script Lab, giữ sổ, giữ nhật ký | `lab-11.md`, Part C |
| Nhân | 6 (A3/C3) | 34 (B0–B4, B6) | **40** | Kiểm định thống kê, một mạch độc lập | Review Part C §1–2, dòng TD của ma trận |
| Đạo | 24 (A2/C2+A7+A8+A9) | 6 (B5) | **30** | Tuyến 2, viết báo cáo, tích hợp | Capstone, `TEAM.md`, git, labkit, nộp bài |

Lý do chia: Phần B là một mạch thống kê liền nhau, tách ra sẽ vừa chậm vừa dễ sai số; giao trọn cho Nhân, chỉ tách B5 (đọc – phê bình báo cáo) cho Đạo. Tùng giữ đường ống script của Phần A vì các bước phụ thuộc nhau. Đạo giữ báo cáo/capstone vì đó là các file “một người viết” để tránh conflict.

## 2. Timeline song song trong 3 giờ

| Giờ | Tùng | Nhân | Đạo | Mốc bàn giao |
|---|---|---|---|---|
| 0:00–0:10 | Mở đầu, bình chọn | Mở đầu | Mở đầu | — |
| 0:10–0:30 | **C1:** điền `cong-phe-duyet.csv`, chạy `kiem_cong.py` | Viết nháp **B0** (H0/H1/α/chiều) | Đọc trước `tranh-chap.md`, `ba-bieu-do.md` | Nhân có bản nháp B0 |
| 0:30–0:50 | Đọc chéo C1; chuẩn bị `huan_luyen.py` | **Commit B0** (chỉ file `tra-loi.md`) | **C2:** điền `tai-hien.csv`, chạy `kiem_tai_hien.py` | **0:50: B0 đã commit** |
| 0:50–1:10 | Đọc chéo C3 | **C3:** điền 3 dòng đầu `nguong.csv`, chạy `kiem_nguong.py` | Đọc chéo C2/C3 | **1:10: 3 file chu trình qua checker** |
| 1:10–1:20 | Nghỉ; đọc trước lệnh bước 1, chuẩn bị mã bằng chứng cho 5 cổng | Kiểm `git log` chắc chắn B0 đứng trước | Đọc `ca-that.md`, ghi chú §6 | — |
| 1:20–1:30 | **Bước 1:** huấn luyện v2, đăng ký, thử bị từ chối, chuyển KIEM_DINH → VAN_HANH | **B1:** `kiem_dinh.py psi-null` | Đọc nguồn SEC/NYDFS/SR 11-7 cho §6 | **1:30: sổ có 2.0 ở VAN_HANH** |
| 1:30–1:38 | **Bước 2:** `theo_doi.py`, điền dòng 4, `ap_nguong.py` | **B2:** `kiem_dinh.py da-kiem` | **B5:** đọc báo cáo nhà cung cấp, chọn đoạn lỗi | **1:38: `theo-doi.md`, `canh-bao.md`** |
| 1:38–1:50 | **Bước 3:** viết `nhat-ky-giam-sat.csv` T1–T5 | **B3:** `kiem_dinh.py cusum` | **A7 §4:** đọc `theo-doi.md`, viết §4 | Nhật ký T1–T5 xong |
| 1:50–2:00 | **Bước 4:** `tai_hien.py --thang T5`, `--thang T6`; điền T6; chạy `kiem_vong_doi.py` | **B4:** `kiem_dinh.py co-mau` | Chốt §6; nhận kết quả T6 để viết §3 | **2:00: T6 có số, nhật ký đủ 6 tháng** |
| 2:00–2:10 | Gửi Đạo block §1–3; viết `lab-11.md` | Dán §5 của Đạo; `labkit --phan-b` | Viết `bao-cao-vong-doi.md` §1–§6 từ draft | **2:10: báo cáo đủ 6 mục** |
| 2:10–2:45 | Capstone: 3 dòng `GS`, `G5`, `NG` | Capstone: dòng `TD`; chốt Phần B | Capstone: `G1`–`G4`, merge ma trận, viết Charter | **2:40: `kiem_ma_tran.py` sạch** |
| 2:45–3:00 | Phiếu ra lớp | Phiếu ra lớp | Chạy `labkit`, `--phan-b`, `--capstone`; commit/push | **3:00: push `main`, mỗi người nộp link** |
| Sau lớp → 23:59 | Part C: chạy `nang_cao.py`, điền §1–3 | Rà §1–2 Part C; bù B nếu còn | Part C §4; kiểm cuối; xác nhận `labkit` sạch | **23:59: hạn Checkpoint 3** |

**Đường găng:** Tùng (bước 1 → 2 → 3 → 4) vì `tai_hien.py` cần sổ đã duyệt và `theo_doi.py`. Đạo không chờ Tùng ở §6/B5; Nhân không chờ ai sau khi B0 commit. Vì vậy ba người chạy song song thật, chỉ có 3 điểm đồng bộ: 0:50 (B0), 1:30 (sổ), 1:38 (theo dõi).

## 3. Ma trận sở hữu file (chống conflict)

| File | Người **duy nhất** sửa | Người gửi nội dung | Ghi chú |
|---|---|---|---|
| `ngay-11/cong-phe-duyet.csv` | Tùng | — | C1 |
| `ngay-11/tai-hien.csv` | Đạo | — | C2 |
| `ngay-11/nguong.csv` | Nhân (dòng 1–3), Tùng (dòng 4) | — | Tách thời điểm: 0:50–1:10 và 1:30–1:38, không sửa cùng lúc |
| `ngay-11/nhat-ky-giam-sat.csv` | Tùng | Đạo review | Tùng điền `muc` từ `canh-bao.md`; `loai`/`hanh_dong` là phán đoán của nhóm |
| `ngay-11/bao-cao-vong-doi.md` | **Đạo** | Tùng gửi §1–3; Nhân gửi số §4 | Một người viết để số khớp `ket-qua/` |
| `ngay-11/lab-11.md` | Tùng | Đạo review | “Người chạy ghi”; 3 câu phải có số |
| `ngay-11/lab-11-phan-b/tra-loi.md` | **Nhân** | Đạo gửi §5 | Nhân dán §5, không để Đạo sửa file |
| `ngay-11/lab-11-phan-c/tra-loi.md` | **Tùng** (bonus) | Nhân review §1–2; Đạo §4 | Chỉ làm sau khi 100 điểm đã chắc |
| `ket-qua/*` | Chỉ script ghi | — | Không sửa tay JSON/MD/CSV trong `ket-qua/` |
| `capstone/khung-ai/ma-tran-kiem-soat.csv` | **Đạo** | Tùng gửi `GS/G5/NG`; Nhân gửi `TD` | Đạo merge, chạy `kiem_ma_tran.py` |
| `capstone/van-hanh/charter-v0.md` | **Đạo** | Tùng gửi ngưỡng/người dừng; Nhân gửi kiểm định | Mục “Vòng đời mô hình” |
| `TEAM.md` | **Đạo** | — | Chỉ GitHub handle, không họ tên/MSSV |
| `du-lieu/`, `scripts/` | **Không ai** | — | `git diff --stat -- du-lieu scripts` phải rỗng |

## 4. Vai luân phiên để điền `TEAM.md`

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | Tùng | Đạo | Nhân |
| Chu trình 2 · Tái hiện quyết định | Đạo | Nhân | Tùng |
| Chu trình 3 · Ngưỡng | Nhân | Tùng | Đạo |
| Lab 11 | Tùng (CSV, `lab-11.md`); Đạo (báo cáo) | Nhân (đối chiếu số với `ket-qua/`) | Tùng (bước 1–4, 6); Đạo (bước 5) |

## 5. Checklist “đủ điểm” theo RUBRIC

### Phần A · 60 điểm

- [ ] **A1 (6):** đủ 5/5 cổng; G3 do `KD` ký với `EV-KD`; G4 do `UB_AI` duyệt; không cổng nào do `NHOM_PT` ký; mỗi cổng một bằng chứng + một câu lý do; `kiem_cong.py` không còn `✗`.
- [ ] **A2 (6):** đủ 8 dòng; ít nhất 7/8 đúng; nhận ra **mô hình hôm nay** và **hồ sơ hiện tại** không dùng để tái hiện quyết định cũ; lý do ≥ 4 từ; `kiem_tai_hien.py` không còn `✗`.
- [ ] **A3 (6):** 4 chỉ số đúng chiều (PSI/lệch duyệt: cao là xấu; khớp/DI: thấp là xấu); người dừng thuộc `CHU_HT`, `RR_AI` hoặc `UB_AI`; hành động khi dừng cụ thể (tạm dừng/khôi phục phiên bản nào, báo ai); `kiem_nguong.py --du` sạch; ngưỡng bắt được **T4 và T6**.
- [ ] **A4 (3):** `2.0` ở `VAN_HANH` qua đúng thứ tự cổng; lịch sử có **một lần bị từ chối**; 8 ký tự đầu mã băm trong báo cáo §1 khớp `so-mo-hinh.json`; `dang_ky.py xem` đúng.
- [ ] **A5 (12):** `muc` 6 tháng khớp **chính ngưỡng nhóm đặt** (`ket-qua/canh-bao.md`); ít nhất 5 tháng phân loại hợp lý; tháng chạm ngưỡng dừng có hành động dừng + người có quyền; T4 nối được với mã `TD-..` trong nhật ký thay đổi; ngưỡng bắt được T4 và T6; báo cáo §2 khớp.
- [ ] **A6 (9):** tìm ra thay đổi ngưỡng **không được duyệt**, số hồ sơ bị ảnh hưởng, ai lẽ ra phải duyệt; xếp đúng loại; kết luận khôi phục hay tạm dừng; báo cáo §3 khớp output `tai_hien.py`.
- [ ] **A7 (6):** ghi `TRONG_VONG` hoặc `TREN_VONG` + lý do; người được đảo, người được dừng, **thời hạn bằng số**; tỷ lệ đảo T1/T4 khớp `ket-qua/theo-doi.md`; có tiêu chí huấn luyện lại và ngừng dùng.
- [ ] **A8 (3):** đề xuất **không phải** `TIEP_TUC` không điều kiện; 3 việc có người chịu + hạn; `lab-11.md` có 3 câu, mỗi câu dùng số.
- [ ] **A9 (9):** đủ 7/8 ý của §6; số lấy từ văn bản gốc (SEC, NYDFS, SR 11-7), không lấy từ báo chí; Knight xếp đúng loại + tháng; Apple Card đúng số hồ sơ + kết luận; SR 11-7 đủ 3 thành phần + giới hạn khi nhãn về muộn.

### Phần B · 40 điểm

- [ ] **B0 (4):** bảng §0 đủ H0, H1, α, chiều cho **4 câu**; **commit B0 đứng trước mọi commit có `ket-qua/phan-b-*`**.
- [ ] **B1 (8):** file khớp khi chạy lại; đúng phân vị 99 của PSI lớn nhất; đúng tháng bác bỏ H0; nhận xét đúng quy tắc 0,10 ở n = 800; phân biệt p-value với độ lớn; giải thích hệ số 1/N; so sánh T4/T6.
- [ ] **B2 (8):** file khớp; đúng 3 con số báo động (chưa hiệu chỉnh / Bonferroni / BH); nêu đúng ô bị loại và lý do.
- [ ] **B3 (7):** file khớp; đúng điểm bắt đầu T4 và T6 (mã quyết định); chỉ ra báo động không nối được thay đổi nào; giải thích bằng ARL0.
- [ ] **B4 (7):** file khớp; đúng tháng có KTC không chứa 0,80; đúng số ứng viên nữ cần; đề xuất cách giám sát DI hợp lý (gộp tháng/luỹ kế).
- [ ] **B5 (6):** đúng danh sách đoạn lỗi + lý do; **không bắt nhầm đoạn đúng** (mỗi đoạn sai +1, bắt nhầm −1).
- [ ] **B6:** `python3 -m labkit --phan-b` in `Sẵn sàng nộp`.

### Capstone (Checkpoint 3, ngoài 100)

- [ ] `ma-tran-kiem-soat.csv` đủ 8 dòng `G1,G2,G3,G4,GS,G5,TD,NG`; mỗi dòng có kiểm soát, chủ là **chức danh nghiệp vụ/tuyến 2** (không phải IT, Data Engineering, nhóm phát triển), mã `EV-..`, công cụ, tần suất cụ thể; không phải một người làm chủ tất cả; `kiem_ma_tran.py` sạch.
- [ ] Charter mục “Vòng đời mô hình” đủ 5 ý, có ngưỡng bằng số, người được dừng và thời hạn.
- [ ] `python3 -m labkit --capstone` in `Sẵn sàng nộp cả phần capstone`.

## 6. Lệnh chuẩn theo từng người

### Tùng · vận hành

```bash
# Chu trình 1
python3 scripts/kiem_cong.py

# Bước 1
python3 scripts/huan_luyen.py --ten v2 --cau-hinh du-lieu/driverfast-v2.txt
python3 scripts/dang_ky.py dang-ky --ten v2 --phien-ban 2.0 --nguoi NHOM_PT
# cố tình sai: nhóm phát triển tự duyệt + nhảy cóc
python3 scripts/dang_ky.py chuyen --phien-ban 2.0 --sang VAN_HANH --nguoi-duyet NHOM_PT --bang-chung "EV-KD"
# đi đúng đường
python3 scripts/dang_ky.py chuyen --phien-ban 2.0 --sang KIEM_DINH --nguoi-duyet CHU_HT --bang-chung "EV-DS;EV-CB;EV-MC" --ghi-chu "Hồ sơ đầy đủ, chủ hệ thống duyệt sang kiểm định độc lập"
python3 scripts/dang_ky.py chuyen --phien-ban 2.0 --sang VAN_HANH --nguoi-duyet UB_AI --bang-chung "EV-KD;EV-GS;EV-CN" --ghi-chu "Báo cáo kiểm định đạt, kế hoạch giám sát và thiết kế giám sát con người đã có"
python3 scripts/dang_ky.py xem

# Bước 2
python3 scripts/theo_doi.py
# điền dòng LECH_TY_LE_DUYET trong nguong.csv
python3 scripts/ap_nguong.py

# Bước 3–4
python3 scripts/nhat-ky-giam-sat.csv   # sửa file, không chạy lệnh này
python3 scripts/tai_hien.py --thang T5
python3 scripts/tai_hien.py --thang T6
python3 scripts/kiem_vong_doi.py
```

### Nhân · kiểm định

```bash
# B0 phải commit trước
git add ngay-11/lab-11-phan-b/tra-loi.md
git commit -m "lab11(B0): đăng ký trước 4 giả thuyết"
git push

# Chỉ sau khi git log xác nhận B0 đã commit
python3 scripts/kiem_dinh.py psi-null
python3 scripts/kiem_dinh.py da-kiem
python3 scripts/kiem_dinh.py cusum
python3 scripts/kiem_dinh.py co-mau
python3 -m labkit --phan-b
```

### Đạo · báo cáo, capstone, tích hợp

```bash
python3 scripts/kiem_tai_hien.py
python3 scripts/kiem_ma_tran.py
python3 -m labkit
python3 -m labkit --phan-b
python3 -m labkit --capstone

# Kiểm trước khi push
git diff --stat -- du-lieu scripts    # phải rỗng
git status --short
git log --oneline --reverse -- ngay-11/lab-11-phan-b/tra-loi.md ket-qua/phan-b-psi-null.md
```

## 7. Quy trình git và thứ tự commit

Làm trên `main` của fork nhóm. Không mở PR vào repo đề bài. Trước mỗi lần commit: `git pull --rebase origin main` (nếu có người vừa push), chỉ `git add` đúng file mình sở hữu.

| Thứ tự | Commit | Người | Thời điểm | Vì sao |
|---:|---|---|---|---|
| 1 | `lab11(B0): đăng ký trước 4 giả thuyết` | Nhân | ≤ 0:50 | 2 điểm thứ tự commit |
| 2 | `lab11(A): cổng, tái hiện, ngưỡng` | Tùng/Đạo/Nhân | 1:10 | Chốt 3 chu trình |
| 3 | `lab11(A): sổ đăng ký + giám sát 6 tháng` | Tùng | 2:00 | Sinh `ket-qua/` |
| 4 | `lab11(A): báo cáo vòng đời` | Đạo | 2:10 | Báo cáo §1–§6 |
| 5 | `lab11(B): kết quả kiểm định + trả lời` | Nhân | 2:45 | Phần B |
| 6 | `capstone: ma trận + Charter Ngày 11` | Đạo | 2:50 | Checkpoint 3 |
| 7 | `lab11(C): bonus` (nếu làm) | Tùng | ≤ 23:59 | Bonus |

**Kiểm thứ tự B0 trước khi chạy bất kỳ lệnh `kiem_dinh.py`:**

```bash
git log --oneline --reverse -- ngay-11/lab-11-phan-b/tra-loi.md ket-qua/phan-b-psi-null.md
```

Commit B0 phải xuất hiện trước commit đầu tiên sinh `ket-qua/phan-b-*`.

## 8. Rủi ro mất điểm và người chặn

| Rủi ro | Mất | Người chặn | Cách chặn |
|---|---|---|---|
| Chạy `kiem_dinh.py` trước khi commit B0 | 2 (B0) | Nhân | Hard gate: `git log` trước khi chạy |
| Số trong báo cáo không khớp `ket-qua/` | Trừ ở mọi bài | Đạo | Đạo là người duy nhất viết báo cáo; Nhân đọc chéo |
| `muc` một tháng khác kết quả áp ngưỡng | Trừ ở mọi bài | Tùng | Không sửa `muc`; sửa ngưỡng + ghi lý do ở `lab-11.md` |
| Chủ kiểm soát/người dừng là IT, Data Eng, nhóm xây | Trừ ở mọi bài | Đạo | Dùng `CHU_HT`, `RR_AI`, `UB_AI`, `KD`, `DPO`; chạy `kiem_ma_tran.py` |
| Sửa `du-lieu/` hoặc `scripts/` | Trừ ở mọi bài | Tùng | `git diff --stat -- du-lieu scripts` phải rỗng |
| Ngưỡng không bắt được T4/T6 | tới 21 (A3+A5+A6) | Nhân + Tùng | Sau `ap_nguong.py`, đọc `canh-bao.md` trước khi viết nhật ký |
| G3/G4 sai người ký | 6 (A1) | Tùng | G3 = `KD` + `EV-KD`; G4 = `UB_AI`; không `NHOM_PT` |
| V5/V6 bị chọn `CO` | 6 (A2) | Đạo | Đọc kỹ `tranh-chap.md`; chạy `kiem_tai_hien.py` |
| B5 bắt nhầm đoạn đúng | tới 6 (B5) | Đạo + Nhân | Hai người chấm độc lập, chỉ giữ lỗi rõ ràng |
| Không chạy `labkit` trước khi push | Lỗi hình thức | Đạo | 3 lệnh labkit ở 2:45 và trước push |
| Đăng ký lại `2.0` / xóa sổ | Lỗi cổng | Tùng | Không xóa; nếu buộc phải làm lại, ghi vào `lab-11.md` |
| Push đè / mất file | Mất việc | Tất cả | `pull --rebase`, commit sớm, một người một file |

## 9. Việc cá nhân (không nằm trong 100 điểm nhóm)

| Việc | Ai | Hạn | Ghi chú |
|---|---|---|---|
| Phiếu ra lớp (giấy, 0/1/2) | Cả 3, tự viết | 2:45–3:00 | Không thay nhau viết |
| Bài LMS ≤ 400 chữ, hệ thống **không phải DriverFast** | Cả 3, tự viết | Trước buổi Ngày 12 | 4 câu theo handout 27 |
| `TEAM.md` mục INDIVIDUAL: một việc đã làm + một điều học được | Cả 3, tự điền | Trước push cuối | Đạo giữ file, mỗi người gửi phần của mình |

## 10. Phần C (bonus, chỉ sau khi 100 điểm đã chắc)

| Mục | Điểm | Người làm | File |
|---|---:|---|---|
| CBPE | 3 | Tùng chạy, Nhân review | `ket-qua/phan-c-cbpe.md`, `tra-loi.md` §1 |
| Conformal | 3 | Tùng chạy, Nhân review | `ket-qua/phan-c-conformal.md`, §2 |
| Ký số | 3 | Tùng | `ket-qua/phan-c-ky.md`, §3 |
| Đề xuất | 1 | Đạo | §4 |

Chạy:

```bash
python3 scripts/nang_cao.py tat-ca
```

`nang_cao.py` cần `ket-qua/v2-mo-hinh.json` — chỉ có sau bước 1 của Tùng. Không làm Part C trước khi `labkit` (A+B) sạch.

## 11. Định nghĩa “xong” của cả nhóm

1. `python3 -m labkit` → `Sẵn sàng nộp`.
2. `python3 -m labkit --phan-b` → `Sẵn sàng nộp`.
3. `python3 -m labkit --capstone` → `Sẵn sàng nộp cả phần capstone`.
4. `git diff --stat -- du-lieu scripts` → rỗng.
5. `ket-qua/` có đủ: `so-mo-hinh.json`, `v2-mo-hinh.json`, `theo-doi.csv`, `theo-doi.md`, `canh-bao.md`, `phan-b-psi-null.md`, `phan-b-da-kiem.md`, `phan-b-cusum.md`, `phan-b-co-mau.md`.
6. Không còn dấu `…` trong các file đã nộp (trừ dòng trích dẫn `>`).
7. Đã push `main` và mỗi người đã nộp link fork trên LMS.
