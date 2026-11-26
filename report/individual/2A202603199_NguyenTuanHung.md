# Báo cáo Day 14 — Nguyễn Tuấn Hưng — 2A202603199

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: `199`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr=0.4`, `min_points=5`
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Ảnh camera và BEV có nhiều hộp thừa quanh lề đường, hàng rào và cây cối. Trên 3 frame A, cấu hình gốc cần xóa 39 hộp, thêm 0 và sửa 4; vì vậy tôi dự đoán tăng ngưỡng điểm và lọc hộp có ít điểm sẽ giảm công xóa. Đây là giả thuyết trước sweep; cần kiểm tra nguy cơ lọc mất vật thể thật.

## 2. Tập A: sửa tay và tune

| Cấu hình           | Xóa | Thêm | Sửa | Chi phí |
| ------------------ | --: | ---: | --: | ------: |
| Gốc                | 39  | 0    | 4   | 13.7    |
| `best_config.json` | 8   | 2    | 4   | 6.4     |

- Tham số đã đổi trong `best_config.json`: `score_thr=0.1` → `0.5`; `min_points=0` (không đổi).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): `s03f23`: 2.4 (tốt nhất 2.4); `s04f39`: 0.3 (tốt nhất 0.3); `s05f12`: 3.7 (tốt nhất 3.2).
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: LOO đạt mức tốt nhất ở s03f23 và s04f39; trên s05f12 chi phí cao hơn 0.5 so với mức tốt nhất. Tôi vẫn chọn cấu hình này vì tổng chi phí trên cả 3 frame thấp nhất trong sweep, nhưng chỉ có 3 frame nên có nguy cơ overfit.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_199/compare/s03f23.jpg)

- `scripts/pp_compare.py` báo giảm 53% công sửa trên tập A (từ 13.7 xuống 6.4).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Đúng một phần. Tăng `score_thr` từ 0.1 lên 0.5 giảm tổng chi phí; cấu hình gốc là xóa 39, thêm 0, sửa 4, còn cấu hình tune là xóa 8, thêm 2, sửa 4. `min_points=5` không cần thiết trong cấu hình tốt nhất vì các mức 0, 5 và 10 cho cùng chi phí khi `score_thr=0.5`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_199/frames_B.txt --config d14_199/best_config.json --gt d14_199/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
| --: | ---: | --: | ------: |
| 35  | 0    | 12  | 16.5    |

- Loại box tốn công sửa nhất ở tập B: Hộp thừa cần xóa (35 hộp; chiếm 10.5/16.5 điểm chi phí). Theo phép ghép của script, không có hộp GT bị bỏ sót (thêm = 0). So với cấu hình gốc (chi phí 72.6), cấu hình tune có chi phí 16.5, giảm 77.3%.

## 5. Giới hạn

- Giới hạn: Tập A chỉ có 3 frame nên cấu hình tốt trên A có thể không tổng quát sang B. Model được huấn luyện trên KITTI và không có lớp Truck/Bus gốc; việc đổi lớp dựa trên luật kích thước có thể sai. Chi phí trong báo cáo là công thức ước lượng, không phải thời gian sửa thực tế.
