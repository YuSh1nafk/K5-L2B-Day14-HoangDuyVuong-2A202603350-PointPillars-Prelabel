# Báo cáo Day 14 — Hoàng Duy Vương — 2A202603350

- Mã học viên dùng với `--student`: `03350`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`
- Tập A: `s01f44`, `s04f16`, `s05f45`. Tập B: 12 frame trong `d14_03350/frames_B.txt`.
- Công thức chi phí (theo `vf_pp/core.py::correction_cost`): `0.3·xóa + 1.0·thêm + 0.5·sửa`. Chỉ tính các box trong 50 m. Hai box được ghép khi IoU BEV ≥ 0.3. Một box đã ghép bị tính là "sửa" khi sai lớp, lệch tâm > 0.3 m, lệch yaw > 10° hoặc lệch kích thước > 0.2 m.

## 1. Dự đoán trước sweep (bước 5b)

> **TODO — học viên tự điền.** Mục này phải là dự đoán do chính bạn viết trước khi chạy `scripts/pp_sweep.py`. Không điền lại dựa trên kết quả đã có.

Em làm từ đầu tới cuối theo file readme, không để ý mục report có phần Dự đoán trước sweep nên phần này em bị miss
- Tham số tôi nghĩ giảm công sửa nhiều nhất: ...
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): ...

## 2. Tập A: sửa tay và tune

Số đo trên 3 frame tập A, so với `ref_A.json` (lấy từ `sweep.csv` và `scripts/pp_compare.py`):

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 38 | 9 | 7 | 23.9 |
| `best_config.json` (`score_thr=0.4`, `min_points=0`) | 19 | 9 | 7 | 18.2 |

Nhãn tham chiếu `ref_A.json` có 53 box trong 50 m: 36 Car, 13 Cyclist, 1 Pedestrian, 3 Truck. Pre-label gốc `pred_A.json` có 82 box: 59 Car, 22 Cyclist, 1 Pedestrian. Khi sửa trên CVAT, tôi xóa 38 box thừa (22 Car, 16 Cyclist) và thêm 9 box bị sót (5 Cyclist, 2 Truck, 1 Car, 1 Pedestrian). Có 7 box được giữ lại nhưng phải sửa, trong đó có 3 box đổi lớp: Car → Truck, Car → Cyclist, Pedestrian → Cyclist.

- Tham số đã đổi trong `best_config.json`: chỉ đổi `score_thr` từ 0.1 lên **0.4**. `min_points` giữ nguyên 0 vì trong lưới thử, giá trị 0, 5 và 10 cho cùng chi phí ở `score_thr` ≥ 0.3. Các box thừa ở tập A có đủ điểm LiDAR, nên lọc theo số điểm không loại thêm được box nào.
- Toàn bộ lưới (`score_thr` × `min_points`, 15 cấu hình), gộp theo `score_thr`:

  | `score_thr` | Xóa | Thêm | Sửa | Chi phí |
  |---:|---:|---:|---:|---:|
  | 0.1 / 0.2 | 37–38 | 9 | 7 | 23.6–23.9 |
  | 0.3 | 34 | 9 | 7 | 22.7 |
  | **0.4** | **19** | **9** | **7** | **18.2** |
  | 0.5 | 7 | 15 | 4 | 19.1 |

  Từ 0.1 lên 0.4, số box cần xóa giảm một nửa (38 → 19) mà số box cần thêm không đổi (9). Lên 0.5, model bỏ thêm 12 box thừa nhưng cũng làm mất 6 box đúng (thêm 9 → 15). Vì mỗi box thêm tốn 1.0 còn mỗi box xóa chỉ tốn 0.3, chi phí ở 0.5 lại tăng.
- Kết quả leave-one-out (dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f44: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 10.5 (tốt nhất có thể 9.4)
  s04f16: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 2.4 (tốt nhất có thể 1.8)
  s05f45: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 6.4 (tốt nhất có thể 6.4)
  ```

- Cấu hình có ổn định trên từng frame không? **Chỉ ổn định một phần.** Khi bỏ `s01f44` ra, hai frame còn lại chọn `score_thr=0.5`. Áp dụng lên `s01f44`, cấu hình này cho chi phí 10.5, cao hơn 9.4 của `score_thr=0.4`. Ngược lại, trên `s04f16`, `score_thr=0.5` lại tốt hơn (1.8 so với 2.4). Ngưỡng tối ưu vì vậy nằm trong khoảng 0.4–0.5 và đổi theo cảnh. Tôi vẫn chọn 0.4 vì ba lý do:
  1. Tổng chi phí trên 3 frame thấp nhất (18.2 so với 19.1).
  2. Ở 0.4 không mất thêm box đúng nào so với cấu hình gốc (vẫn thêm 9). Ở 0.5, số box sót tăng lên 15. Box sót tốn công hơn: người gán nhãn phải tự tìm và vẽ box mới, còn box thừa chỉ cần xóa.
  3. Chênh lệch giữa 0.4 và 0.5 nhỏ, khoảng 1 điểm chi phí. Với chỉ 3 frame, tôi chọn ngưỡng thấp hơn để ít rủi ro bỏ sót đối tượng.

## 3. Trước/sau (bước 8)

![so sánh s01f44](../../d14_03350/compare/s01f44.jpg)

Kết quả của `scripts/pp_compare.py`:

```
Tham số đã đổi: score_thr: 0.1 -> 0.4

frame     chi phí gốc   của bạn
s01f44           13.0       9.4
s04f16            3.6       2.4
s05f45            7.3       6.4
TỔNG             23.9      18.2

Cấu hình của bạn giảm 24% công sửa so với cấu hình gốc trên 3 frame.
```

- `scripts/pp_compare.py` báo **giảm 24%** chi phí sửa trên tập A (23.9 → 18.2). Đây là chi phí theo công thức trên 3 frame đã dùng để tune, nên con số này lạc quan hơn kết quả thật (xem mục 5).
- Ảnh `s01f44`: bên trái (gốc) cần xóa 25, thêm 4, sửa 3, chi phí 13.0. Bên phải (`score_thr=0.4`) cần xóa 13, thêm 4, sửa 3, chi phí 9.4. Phần lớn box đỏ (box thừa) biến mất ở các vị trí sau: dọc mép đường bên phải, quanh xe ego ở tâm, và một số box nhỏ ở vùng 20–50 m. Box xanh dương (box sót) và box vàng (cần sửa) thì giữ nguyên. Như vậy cấu hình mới chỉ loại box thừa, không làm mất box đúng. Vẫn còn một dải box đỏ dọc mép trái (hàng rào, cột, cây ven đường). Model gán các box này với score cao hơn 0.4, nên ngưỡng score không loại được chúng.
- Dự đoán ở mục 1 đúng hay sai?. Số liệu để đối chiếu: toàn bộ phần giảm chi phí đến từ việc **bớt box thừa** (xóa 38 → 19, tức −5.7 điểm). Số box cần thêm (9) và cần sửa (7) không đổi. Pre-label gốc chủ yếu bị **thừa box** (38 box thừa so với 9 box sót), nên tham số có tác dụng là tham số lọc box thừa (`score_thr`). Nếu tăng ngưỡng quá mức (0.5), chi phí bắt đầu tăng vì model bỏ sót box.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_03350/frames_B.txt --config d14_03350/best_config.json --gt d14_03350/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 92 | 29 | 6 | 59.6 |

Trong 50 m có 156 box tham chiếu và 219 box dự đoán, ghép được 127 cặp. Chi phí theo từng frame dao động từ 1.1 (`s04f58`) đến 11.5 (`s01f25`). `s01f25` (xóa 10, thêm 8) và `s04f01` (xóa 5, thêm 6, sửa 2) là hai frame tốn công nhất.

Phân rã theo lớp:

| | Car | Cyclist | Pedestrian | Truck | Bus |
|---|---:|---:|---:|---:|---:|
| Box cần xóa (thừa) | 60 | 28 | 4 | – | – |
| Box cần thêm (sót) | 7 | 9 | 9 | 1 | 3 |

- Loại box tốn công sửa nhất ở tập B:
  - **Theo chi phí:** box sót (thêm 29 × 1.0 = 29.0 điểm) tốn hơn box thừa (xóa 92 × 0.3 = 27.6 điểm), dù số box thừa gấp hơn 3 lần.
  - **Theo lớp:** người đi bộ và người đi xe đạp bị sót nhiều nhất (9 Pedestrian và 9 Cyclist phải vẽ thêm). Model chỉ dự đoán 6 Pedestrian, trong khi tham chiếu có 11. Toàn bộ 3 Bus và Truck cũng phải vẽ tay hoặc đổi lớp, vì model KITTI không có hai lớp này.
  - **Theo số lượng:** box Car thừa nhiều nhất (60 box). Đa số nằm ở 10–50 m (86/92 box thừa). Đây là các vật ven đường bị model nhận nhầm thành xe.
- So với tập A: chi phí trung bình mỗi frame ở tập B là 59.6 / 12 ≈ 5.0, thấp hơn tập A (18.2 / 3 ≈ 6.1). Tuy vậy, tỷ lệ box thừa ở B vẫn cao (92/219 ≈ 42% box dự đoán phải xóa). Ngưỡng 0.4 tune trên 3 frame A không loại hết box thừa ở cảnh B.

## 5. Giới hạn

1. **Chỉ 3 frame để tune.** Leave-one-out cho thấy cấu hình tốt nhất đổi theo frame (`s01f44` chọn 0.4, hai frame còn lại chọn 0.5). Mức giảm 24% được đo trên chính 3 frame đã dùng để chọn tham số, nên chưa phải ước lượng khách quan. Tôi không có số đo cấu hình gốc trên tập B, nên chưa biết mức giảm thực tế trên dữ liệu mới.
2. **Model PointPillars train trên KITTI** chỉ có 3 lớp Car, Pedestrian, Cyclist. Truck và Bus chỉ được suy ra từ kích thước (`truck_l_min`, `bus_l_min`…), nên các box Truck/Bus luôn phải thêm hoặc sửa tay. Dữ liệu VF (cảm biến, mật độ điểm, nhiều xe máy) cũng khác KITTI, nên model nhận nhầm nhiều vật ven đường thành Car/Cyclist.
3. **Chi phí là công thức** (`0.3·xóa + 1.0·thêm + 0.5·sửa`), không phải thời gian sửa đo thật. Báo cáo này không quy đổi ra "giờ công tiết kiệm". Trọng số 0.3/1.0/0.5 cũng là giả định.
4. **Chỉ tune 2 tham số** (`score_thr`, `min_points`), và `min_points` không có tác dụng trên tập A. Các tham số khác (`nms_thr`, ngưỡng theo lớp `thr_car`/`thr_cyc`/`thr_ped`, `range_m`) chưa được thử. Ngưỡng riêng theo lớp có thể giúp giữ Pedestrian (đang bị sót nhiều) mà vẫn lọc Car thừa.
5. **Nhãn tham chiếu do một người sửa.** `ref_A.json` và `ref_B.json` là nhãn tôi tự sửa trên CVAT, không có người thứ hai kiểm tra chéo. Phép đo chỉ tính box trong 50 m.
