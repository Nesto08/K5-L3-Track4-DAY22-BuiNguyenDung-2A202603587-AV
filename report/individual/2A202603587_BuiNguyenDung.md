# Báo cáo Day 22 · Nhánh AV · Bùi Nguyên Dũng · 2A202603587

Môi trường: Python 3.11.9, NumPy 2.4.6, Windows 11, CPU 13th Gen Intel(R) Core(TM) i5-13450HX.

Lệnh đã chạy: `python run_all.py all`, `python run_all.py select`, `python run_all.py reliability`, `python run_all.py pipeline --seed 0 --setting easy`, `python run_all.py pipeline --seed 0 --setting hard --cluster dbscan`.

Kiểm thử: 44 passed, 0 failed, 0 skipped trong 3.23 giây.

Dữ liệu: ONCE-style tổng hợp, seed 0–4, 6 frame/sequence, hai mức easy và hard. Cấu hình được chọn trên seed 0–2 và đánh giá held-out trên seed 3–4. Phạm vi đánh giá 50 m, nhãn có tối thiểu 5 điểm LiDAR.

## 1. Giai đoạn gây nhiều lỗi nhất

Bảng FN theo giai đoạn và FP theo loại, seed 0–4 (từ `results.json["failures"]`):

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---:|---:|---:|---:|---:|---:|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

Nhận xét (vì sao precision thấp dù recall cao):

Giai đoạn box_or_merge gây nhiều FN nhất, chiếm 40/42 (95.24%) ở easy và 125/149 (83.89%) ở hard. Điều này cho thấy phần lớn lỗi bỏ sót liên quan đến khớp hộp, sai vị trí tâm hoặc gộp nhiều vật thể vào cùng một cụm.

Ground không gây FN trong thí nghiệm mặc định, nhưng chưa thể kết luận RANSAC luôn ổn định trong môi trường thật.

Precision thấp chủ yếu do FP clutter: 2710/2815 ở easy và 4351/4566 ở hard. Pipeline dựa vào hình học và kích thước nên có thể nhận nhầm cột, cây, tường và các vật thể không thuộc lớp xe.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Dẫn số liệu từ `results/sweep.csv`, điều kiện easy, seed 0:

| Cluster | Khoảng cách (m) | Ground (m) | P | R | mean IoU |
|---|---:|---:|---:|---:|---:|
| grid | 0.2 | 0.15 | 0.040650 | 0.833333 | 0.435701 |
| grid | 0.3 | 0.15 | 0.070946 | 0.875000 | 0.678175 |
| grid | 0.5 | 0.15 | 0.084746 | 0.833333 | 0.875845 |
| grid | 0.3 | 0.08 | 0.070946 | 0.875000 | 0.679304 |
| grid | 0.3 | 0.30 | 0.070234 | 0.875000 | 0.678179 |

Khi giữ ground_dist = 0.15 m và tăng khoảng cách gom cụm từ 0.2 lên 0.5 m, precision tăng từ 0.040650 lên 0.084746, mean IoU tăng từ 0.435701 lên 0.875845.

Ngược lại, giữ khoảng cách gom cụm 0.3 m và thay ground_dist từ 0.08 lên 0.30 m, recall vẫn là 0.875 và mean IoU chỉ thay đổi nhẹ.

Trong các cấu hình đối chứng này, khoảng cách gom cụm ảnh hưởng rõ rệt hơn ngưỡng mặt đường.

Khoảng cách gom cụm quá nhỏ có thể chia một vật thể thành nhiều cụm, tạo FP near_object hoặc cụm không đủ điểm. Khoảng cách quá lớn có thể gộp nhiều vật thể và clutter, gây sai tâm hộp hoặc FN box_or_merge.

Ngưỡng mặt đường quá cao có nguy cơ loại bỏ điểm thuộc phần thấp của xe; ngưỡng quá thấp có thể giữ lại điểm mặt đường.

## 3. Grid và DBSCAN

So sánh trên seed dev 0–2, ground_dist = 0.15 m, khoảng cách gom cụm đều bằng 0.3 m. Các số trong bảng là trung bình số đo theo seed từ `results/sweep.csv`.

| Thuật toán | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---:|---:|---:|---:|---:|
| grid (easy) | 0.3 | 0.066634 | 0.807821 | 0.629529 | 518.46 |
| dbscan (easy) | 0.3 | 0.043342 | 0.830165 | 0.429540 | 878.06 |
| grid (hard) | 0.3 | 0.072865 | 0.710348 | 0.502119 | 204.02 |
| dbscan (hard) | 0.3 | 0.057860 | 0.796454 | 0.333635 | 316.14 |

Nhận xét: với khoảng cách 0.3 m, DBSCAN có recall cao hơn nhưng precision và mean IoU thấp hơn Grid ở cả easy và hard.

Grid có độ trễ trung bình thấp hơn DBSCAN trong phép đối chứng này. Tuy nhiên, kết quả benchmark latency riêng ở Q8 cho thứ tự ngược lại.

Độ trễ toàn pipeline phụ thuộc vào cấu hình gom cụm, số lượng cụm cần khớp hộp và trạng thái tải CPU. Vì vậy không thể kết luận một thuật toán luôn nhanh hơn thuật toán còn lại chỉ từ các lần đo này. Cần benchmark lặp lại với cấu hình và điều kiện phần cứng đồng nhất.

## 4. L-shape và hộp thẳng trục (AABB)

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---:|---:|
| easy | 0.630 | 0.608 |
| hard | 0.484 | 0.484 |

L-shape cải thiện mean IoU khoảng 0.022 ở easy nhờ khả năng tìm góc xoay phù hợp với hướng của xe.

Ở hard, hai phương pháp có mean IoU bằng nhau tại độ chính xác số được in ra.

L-shape không nhất thiết giúp ích khi cụm điểm quá thưa, nhiều nhiễu, bị che khuất hoặc đã bị gộp với vật thể khác. Khi dữ liệu đầu vào không mô tả rõ các cạnh của xe, việc tối ưu góc xoay không thể khôi phục chính xác hình dạng vật thể.

## 5. Lỗi cảm biến

Recall theo loại lỗi trên dữ liệu tổng hợp (`results.json["faults"]`):

| Điều kiện | Recall | Mức giảm recall |
|---|---:|---:|
| Không lỗi | 0.833 | 0.000 |
| Noise 0.05 m | 0.821 | 0.012 |
| Noise 0.10 m | 0.798 | 0.036 |
| Noise 0.20 m | 0.623 | 0.210 |
| Dropout 25% | 0.829 | 0.004 |
| Dropout 50% | 0.738 | 0.095 |
| Dropout 75% | 0.425 | 0.409 |
| Sector 90° | 0.607 | 0.226 |

Các mức giảm lấy từ kết quả chương trình trước khi làm tròn.

Lỗi làm recall giảm mạnh nhất là dropout 75%, từ 0.833 xuống 0.425, giảm khoảng 40.9 điểm phần trăm.

Khi số điểm LiDAR giảm mạnh, các vật thể có thể không còn đủ điểm để hình thành cụm hoặc không đủ thông tin để khớp bounding box chính xác.

Mất cung 90° cũng gây suy giảm đáng kể do một vùng quan sát bị mất hoàn toàn. Noise 0.20 m làm thay đổi vị trí điểm và có thể ảnh hưởng đến cả tách mặt đường lẫn gom cụm.

### Q5b – Bonus C: Reliability Flag

Reliability Flag sử dụng ba tín hiệu runtime và lấy trạng thái nghiêm trọng nhất. Các tín hiệu None hoặc không có được bỏ qua theo hợp đồng của bài lab.

Ngưỡng được chọn trên seed 0–2, với k = 0.6 và số điểm danh định 19480.

| Tín hiệu | Ngưỡng DEGRADED | Ngưỡng UNRELIABLE |
|---|---:|---:|
| point_retention | 0.751466 | 0.600000 |
| ground_inlier_ratio | 0.282477 | 0.231091 |
| fusion_match_rate | 0.558000 | 0.558000 |

Kết quả trên held-out seed 3–4, 12 frame cho mỗi điều kiện:

| Điều kiện | Tỉ lệ gắn cờ (%) | UNRELIABLE (%) |
|---|---:|---:|
| Không lỗi | 16.67 | 16.67 |
| Noise 0.05 m | 16.67 | 16.67 |
| Noise 0.10 m | 41.67 | 16.67 |
| Noise 0.20 m | 100.00 | 100.00 |
| Dropout 25% | 50.00 | 16.67 |
| Dropout 50% | 100.00 | 100.00 |
| Dropout 75% | 100.00 | 100.00 |
| Sector 90° | 58.33 | 33.33 |
| Extrinsic 0.1 m / 2° | 58.33 | 58.33 |
| Extrinsic 0.2 m / 5° | 91.67 | 91.67 |

Tỉ lệ báo động giả trên dữ liệu sạch:

- Easy: 16.67% (2/12 frame).
- Hard: 25.00% (3/12 frame).

Monitor phát hiện 100% frame ở các điều kiện noise 0.20 m và dropout 50–75%. Với extrinsic 0.2 m / 5°, monitor phát hiện 91.67% frame.

Point retention giúp nhận biết mất điểm, ground inlier ratio cung cấp tín hiệu về mặt đường, còn fusion match rate giúp phát hiện sự bất đồng giữa camera và LiDAR.

Trong thí nghiệm extrinsic, dữ liệu LiDAR không đổi nên chỉ fusion match rate có thể phản ứng với lỗi calibration.

Hạn chế: monitor còn bỏ sót lỗi nhẹ và có tỉ lệ báo động giả tương đối cao. Hai ngưỡng fusion_match_rate trùng nhau nên tín hiệu này không có khoảng DEGRADED riêng. Monitor chỉ là heuristic, không phải chứng nhận an toàn.

## 6. Đề xuất cấu hình và rủi ro còn lại

- Tiêu chí chọn (chỉ dùng seed 0–2): tối đa hóa F1, với F1 = 2PR/(P+R), tính từ precision và recall trung bình trên dev.
- Cấu hình chọn: easy sử dụng DBSCAN, eps = 0.8 m, ground_dist = 0.15 m; hard sử dụng Grid, cell = 0.5 m, ground_dist = 0.30 m.

| Mức | Dev P | Dev R | Dev F1 | Dev mean IoU |
|---|---:|---:|---:|---:|
| easy | 0.082967 | 0.774494 | 0.149878 | 0.824073 |
| hard | 0.083293 | 0.620244 | 0.146863 | 0.696846 |

Số đo held-out seed 3–4:

| Mức | P | R | F1 | mean IoU |
|---|---:|---:|---:|---:|
| easy | 0.094060 | 0.815422 | 0.168664 | 0.821965 |
| hard | 0.071250 | 0.500000 | 0.124726 | 0.681258 |

Tổng cộng sweep có 180 dòng, gồm 90 easy và 90 hard. Không sử dụng held-out để chọn lại cấu hình.

Một rủi ro còn lại khi đưa lên xe thật: pipeline có thể bỏ sót hoặc gộp các phương tiện ở xa khi dữ liệu LiDAR thưa hoặc bị che khuất. Held-out recall ở hard chỉ đạt 0.500, tức khoảng một nửa số nhãn đủ điều kiện chưa được phát hiện theo ngưỡng đánh giá.

Ngoài ra, dữ liệu tổng hợp không phản ánh đầy đủ mưa, sương, mặt đường cong, phản xạ và sai lệch cảm biến thực tế. Cần kiểm chứng trên dữ liệu thật được cấp quyền trước khi cân nhắc triển khai.

## 7. Lệch ngoại tham số camera

- Kết quả tính tay (m): 1.0476 m = 30 × tan(2°), xấp xỉ 1.05 m.
- Số đo thực nghiệm: easy (0.1 m, 2°): 39.865080 px, IoU 2D = 0.439167, recall = 0.528455, precision = 0.783133; easy (0.2 m, 5°): 97.084782 px, IoU 2D = 0.165041, recall = 0.268293, precision = 0.417722.

Số liệu từ `results/extrinsic.csv`:

| Mức | dt (m) | Yaw (deg) | Pixel median | IoU 2D | Fusion R (FOV) | Fusion P (FOV) |
|---|---:|---:|---:|---:|---:|---:|
| easy | 0.0 | 0 | 0.000 | 1.000000 | 0.780488 | 0.923077 |
| easy | 0.1 | 2 | 39.865 | 0.439167 | 0.528455 | 0.783133 |
| easy | 0.2 | 5 | 97.085 | 0.165041 | 0.268293 | 0.417722 |
| hard | 0.0 | 0 | 0.000 | 1.000000 | 0.608696 | 0.916667 |
| hard | 0.1 | 2 | 40.194 | 0.457010 | 0.498024 | 0.777778 |
| hard | 0.2 | 5 | 97.708 | 0.180747 | 0.304348 | 0.531034 |

Khi chỉ tịnh tiến 0.2 m và không quay, pixel median ở easy là 9.679 px, IoU 2D = 0.829230. Khi chỉ quay 2° và không tịnh tiến, pixel median đã tăng lên 34.985 px, IoU 2D giảm xuống 0.478794.

Sai lệch góc tạo sai số vị trí tăng theo khoảng cách, xấp xỉ Z × tan(yaw). Sai lệch pixel do yaw gần trục quang học xấp xỉ fx × tan(yaw), trong khi sai lệch pixel do tịnh tiến ngang giảm khi khoảng cách tăng.

Vì vậy, sai góc 2–5° có thể gây lệch hộp nghiêm trọng hơn tịnh tiến 0.1–0.2 m trong thí nghiệm này. Hộp chiếu sai làm giảm IoU 2D, khiến fusion loại bỏ cả những phát hiện LiDAR đúng.

## 8. Hợp nhất camera và LiDAR

Từ `results/fusion.csv`, phạm vi trong tầm nhìn camera (FOV):

| Mức | P trước | P sau | R trước | R sau |
|---|---:|---:|---:|---:|
| easy | 0.087175 | 0.923077 | 0.845528 | 0.780488 |
| hard | 0.096311 | 0.916667 | 0.743083 | 0.608696 |

Ở easy, precision tăng khoảng 83.59 điểm phần trăm, recall giảm 6.50 điểm phần trăm. FP giảm từ 1089 xuống 8.

Ở hard, precision tăng khoảng 82.04 điểm phần trăm, recall giảm 13.44 điểm phần trăm. FP giảm từ 1764 xuống 14.

Hợp nhất muộn sử dụng IoU 2D >= 0.3 để ghép một-một hộp camera với hộp LiDAR chiếu lên ảnh. Những hộp LiDAR trong FOV không được camera xác nhận sẽ bị loại; các hộp ngoài FOV được giữ nguyên.

Camera mô phỏng được tạo từ ground truth, cộng nhiễu pixel sigma = 4.0 và miss_rate = 0.1 nhưng không có false positive. Vì vậy mức tăng precision là lạc quan so với camera thật.

Độ trễ từ `results.json["latency"]`:

| Mức | Phương pháp | p50 (ms/frame) | p95 (ms/frame) |
|---|---|---:|---:|
| easy | Grid | 581.81 | 711.56 |
| easy | DBSCAN | 192.10 | 212.35 |
| hard | Grid | 781.18 | 910.58 |
| hard | DBSCAN | 273.67 | 300.32 |

Độ trễ trung bình của fusion là 5.489 ms, p95 là 7.742 ms.

Trong benchmark latency riêng, DBSCAN nhanh hơn Grid. Tuy nhiên, phép đối chứng sweep ở Q3 cho kết quả khác. Cần kiểm soát cấu hình, số lượng cụm, tải CPU và lặp lại phép đo trước khi kết luận về tốc độ tổng quát.

Các số đo này là wall-clock trên máy thực hiện bài lab, không phải benchmark phần cứng xe thật.

## Bonus (nếu làm)

Lựa chọn C – Reliability Flag.

Hoàn thiện `reliability_flag` trong `lidarlab/reliability.py`, sử dụng point_retention, ground_inlier_ratio và fusion_match_rate để trả về NORMAL, DEGRADED hoặc UNRELIABLE.

Lệnh `python run_all.py reliability` đã tạo `results/reliability.csv` và mục reliability trong `results.json`.

Monitor phát hiện 100% frame bị dropout 50–75% và noise 0.20 m, phát hiện 91.67% frame bị lệch extrinsic 0.2 m / 5°. Tỉ lệ báo động giả là 16.67% ở easy và 25.00% ở hard.

Ngưỡng chọn trên seed 0–2, đánh giá trên seed 3–4. Chi tiết ngưỡng và số đo được trình bày tại Q5b.

Unit test Bonus C đã PASS; toàn bộ bộ test đạt 44/44.

## Ghi nhận hỗ trợ

Có sử dụng ChatGPT để giải thích yêu cầu bài lab, hỗ trợ triển khai TODO 1–8 và Bonus C, viết lệnh PowerShell, xử lý lỗi thư mục tạm của pytest, phân tích số liệu và soạn báo cáo.

Các thí nghiệm và unit test được chạy trên máy cá nhân. Số liệu báo cáo lấy từ kết quả thực nghiệm của chương trình; không chỉnh sửa test, checker, seed, lưới sweep hoặc các tệp kết quả để làm đẹp số liệu.

