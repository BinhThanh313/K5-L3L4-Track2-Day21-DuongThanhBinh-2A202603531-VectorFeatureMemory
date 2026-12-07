# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Dương Thanh Bình · MSSV: 2A202603531

Máy đo: CPU 12th Gen Intel(R) Core(TM) i5-12450HX, 12 lõi, RAM ~11,7 GB, Windows, compose dùng: `compose.yaml`.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Cổng API, xác thực | 10 | Việc nhẹ, chủ yếu là mạng nội bộ |
| Dựng đặc trưng giao dịch, embedding | 20 | Tính toán CPU, không phụ thuộc kho vector |
| Tra vector | ≤ 25 (p99) | `results/ramp.csv`: p99 = 18,04 ms ở conc=16 (trong ngân sách), 28,38 ms ở conc=32 (vượt), nên phải vận hành từ conc=16 trở xuống (A3) |
| Mô hình/luật chấm điểm | 20 | Chạy sau khi có các giao dịch tương tự |
| Ghi log kiểm toán, trả kết quả | 10 | Ghi bất đồng bộ nếu được |
| Dự phòng cho đuôi trễ và mạng | 15 | Tránh vượt SLO khi nhiều bước cùng chậm |

Vì sao SLO đặt trên p99 chứ không phải trung bình: người dùng và hệ thống phê duyệt cảm nhận độ trễ ở giao dịch chậm nhất. Trong `results/ramp.csv`, p99 gấp 1,8–2,5 lần trung bình ở mọi mức tải (conc=1: 7,26 so với 3,08 ms; conc=32: 28,38 so với 14,39 ms; conc=64: 67,98 so với 29,76 ms). Ở conc=32 trung bình 14,39 ms trông vẫn ổn nhưng p99 đã vượt ngân sách 25 ms, tức là trung bình che mất vi phạm SLO. Đuôi trễ của các bước còn cộng dồn.

**A2.** Exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`, 70 119 dòng): p50 = 10,056 ms, p99 = 11,873 ms.

- Exact scan tăng tuyến tính theo số dòng. Với p99 = 11,873 ms, ngân sách 25 ms bị chạm ở khoảng 70 119 × 25 / 11,873 ≈ 148 nghìn dòng.
- Về thông lượng: 2 000 TPS × 10,056 ms ≈ 20 lõi bận, trong khi máy ramp bão hòa ở ~4 lõi (`server_cores` ≈ 3,9). HNSW có p50 ≈ 0,69–0,94 ms và p99 ≈ 1,06–2,8 ms (`hnsw.ef_search=5..100`, cả m=16 và m=4), nhanh hơn exact khoảng 11–15 lần về p50; IVFFlat có p50 ≈ 0,96–2,6 ms (`ivfflat` `probes=1..32`).
- Kết luận: ở 70 119 dòng, exact vẫn đạt SLO về độ trễ một truy vấn (p99 = 11,873 ms ≤ 25 ms), nhưng ANN bắt buộc từ cỡ 150 nghìn dòng trở lên, và sớm hơn khi tải đồng thời cao vì exact tốn CPU gấp ~11–15 lần.

**A3.** Đầu gối (`results/ramp.csv`, các dòng `qps ≠ 0`; `results/ramp.png`). Lượt ramp chạy trên `pg-hnsw`, build mặc định (m=16, ef_construction=64), `ef_search=40`.

| conc | qps | mean_ms | p99_ms | `littles_L` (file) | L = X·R (tự tính) | `server_cores` |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 325,0 | 3,08 | 7,26 | 1,0 | 1,00 | 0,59 |
| 2 | 802,0 | 2,49 | 4,81 | 2,0 | 2,00 | 1,15 |
| 4 | 1 223,4 | 3,27 | 5,89 | 4,0 | 4,00 | 2,33 |
| 8 | 1 887,6 | 4,24 | 10,64 | 8,0 | 8,00 | 3,72 |
| 16 | 2 131,3 | 7,51 | 18,04 | 16,01 | 16,01 | 3,94 |
| 32 | 2 224,7 | 14,39 | 28,38 | 32,01 | 32,01 | 3,91 |
| 64 | 2 153,9 | 29,76 | 67,98 | 64,1 | 64,10 | 3,87 |

- **Đầu gối ở conc = 16.** `server_cores` đã bão hòa ở ≈ 3,9 lõi (từ 3,72 ở conc=8 lên 3,94 ở conc=16 rồi đứng yên). Ở conc=16 QPS đạt 2 131,3 (95,8% đỉnh 2 224,7) với p99 = 18,04 ms. Đi tiếp, conc=32 chỉ thêm 4,4% QPS nhưng trung bình tăng 1,9 lần (7,51 → 14,39 ms) và p99 = 28,38 ms vượt 25 ms; conc=64 QPS còn giảm 3,2% so với đỉnh, p99 = 67,98 ms. Phần tăng thêm chỉ là hàng đợi.
- **Kiểm L = X·R** (X = `qps`, R = `mean_ms`/1000): L tự tính khớp `conc` trong vòng 0,2% ở mọi hàng, nên phép đo nhất quán, client không tạo hàng đợi ngoài phép đo.
- **Số replica cho 2 000 TPS:** dùng điểm vận hành conc=16 với hệ số an toàn 0,7: 2 131,3 × 0,7 ≈ 1 492 QPS/replica, 2 000 / 1 492 = 1,34, làm tròn lên 2 replica, cộng 1 replica dự phòng (N+1) = **3 replica**. Với hệ số 0,6 (1 279 QPS/replica → 1,56 → 2) hoặc dùng điểm conc=8 (1 887,6 QPS, p99 = 10,64 ms → 1,06 → 2), kết quả vẫn là 2 + 1 = 3. Lý do N+1: nếu mất một trong hai replica, replica còn lại phải gánh 2 000 QPS, sát đỉnh 2 131 và p99 sẽ vượt ngân sách.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, tập Cohere 95 000 dòng × 768 chiều; `--set` rẻ nhất đạt recall ≥ 0,90; kèm `results/pareto.png`). Cột `--opt` của cả ba dòng là rỗng, tức dùng mặc định như trong bảng:

| engine | `--opt` (mặc định) | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw (float32) | m=16, ef_construction=64 | 55,4 | 371,1 | 885,1 | `ef_search=20` | 0,9066 | 3 093,4 |
| pg-vchordrq (Postgres, không phải HNSW) | lists=300, build_threads=4 | 11,7 | 394,4 | 878,2 | `probes=10` | 0,9057 | 2 101,1 |
| qd-int8 (Qdrant, nén int8) | m=16, ef_construct=64, quantile=0,99 | 7,1 | 1 147,0 | 556,0 | `ef=32` | 0,9023 | 2 593,1 |

p99 tương ứng: 5,01 / 7,93 / 4,49 ms.

- **VectorChord so với HNSW:** build 11,7 s so với 55,4 s (nhanh hơn 4,7 lần). Cái giá: để đạt recall ≥ 0,90 phải dùng `probes=10`, QPS thấp hơn 32% (2 101,1 so với 3 093,4), p99 cao hơn (7,93 so với 5,01 ms), index lớn hơn 6,3% (394,4 so với 371,1 MB); recall ở `probes` thấp rất kém (`probes=1`: 0,4959).
- **Qdrant int8:** RAM thấp nhất (556,0 MB) nhưng `size_mb` lớn nhất (1 147,0 MB), vì Qdrant lưu cả vector float32 gốc lẫn bản int8 và đồ thị HNSW trên đĩa để phục vụ rescore (`rescore=1`).
- **`halfvec`:** dung lượng index = 185,6 MB (`results/churn-pg-halfvec-20261207-172421.json`, `stats_before.index_mb`) so với 371,1 MB của float32, tức giảm 50,0%. Lưu 2 byte thay vì 4 byte mỗi chiều nên dung lượng giảm đúng một nửa. QPS có thể tăng vì mỗi lần quét đọc ít byte hơn từ RAM/cache; tra vector bị giới hạn bởi băng thông bộ nhớ.

**B2.** Cấu hình lặp: `qd-int8`, `ef=64`. Bốn lần đo (lần đầu và ba lần chạy lại): QPS = 2 417,5 / 2 479,8 / 2 461,6 / 2 428,9 (trung bình 2 446,9; khoảng min–max 62,3 QPS ≈ 2,5%; độ lệch chuẩn ≈ 28,8 ≈ 1,2%). Recall = 0,9494 ở cả bốn lần (độ lệch 0, vì index cố định).

Khác biệt tối thiểu đáng tin giữa hai cấu hình về QPS: khoảng 2,5–3% (≈ 60 QPS, ≈ 2σ). Hệ quả: `qd-int8` `ef=16` so với `ef=32` (2 646,4 so với 2 593,1; chênh 2,1%) nằm trong nhiễu, còn `ef=64` so với `ef=128` (≈ 2 447 so với 2 098,6; chênh ≈ 14%) là khác biệt thật.

**B3.** Bảng PaySim (`results/fraud.csv`, 70 119 dòng × 10 chiều; ô có hai số là build 1 / build 2 cùng tham số; `catch@1%` = cột `catch_at_fpr`):

| index | tham số | recall@k | fill | catch@1% | AUC | p50 (ms) | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|---:|
| none | exact | 1,0 | 1,0 | 0,8915 | 0,9796 | 10,056 | 11,873 |
| hnsw m=16, ef_construction=64 | `ef_search=5` | 0,4894 / 0,4835 | 0,5006 | 0,8942 / 0,8836 | 0,9680 / 0,9655 | 0,708 / 0,689 | 1,217 / 1,152 |
| | `ef_search=10` | 0,9741 / 0,9540 | 1,0 | 0,8884 / 0,8836 | 0,9791 / 0,9777 | 0,732 / 0,728 | 1,688 / 1,452 |
| | `ef_search=20` | 0,9768 / 0,9608 | 1,0 | 0,8886 / 0,8856 | 0,9793 / 0,9786 | 0,749 / 0,759 | 1,541 / 1,648 |
| | `ef_search=40` | 0,9795 / 0,9674 | 1,0 | 0,8891 / 0,8864 | 0,9793 / 0,9791 | 0,803 / 0,819 | 1,668 / 1,684 |
| | `ef_search=100` | 0,9828 / 0,9728 | 1,0 | 0,8906 / 0,8893 | 0,9796 / 0,9794 | 0,928 / 0,935 | 1,635 / 1,643 |
| hnsw m=4, ef_construction=16 | `ef_search=5` | 0,4231 / 0,4622 | 0,5005 | 0,8601 / 0,8902 | 0,9560 / 0,9636 | 0,657 / 0,655 | 1,058 / 1,314 |
| | `ef_search=10` | 0,7673 / 0,8907 | 1,0 | 0,8617 / 0,8871 | 0,9717 / 0,9741 | 0,665 / 0,849 | 1,350 / 2,795 |
| | `ef_search=20` | 0,7853 / 0,9061 | 1,0 | 0,8752 / 0,8869 | 0,9742 / 0,9750 | 0,678 / 0,908 | 1,360 / 2,819 |
| | `ef_search=40` | 0,7995 / 0,9159 | 1,0 | 0,8783 / 0,8886 | 0,9752 / 0,9754 | 0,708 / 0,735 | 1,371 / 1,534 |
| ivfflat lists=265 | `probes=1` | 0,8761 | 0,9997 | 0,8957 | 0,9781 | 1,254 | 4,071 |
| | `probes=2` | 0,9780 | 1,0 | 0,8913 | 0,9790 | 0,957 | 3,287 |
| | `probes=4` | 0,9984 | 1,0 | 0,8913 | 0,9796 | 1,638 | 5,824 |
| | `probes=8` | 1,0 | 1,0 | 0,8915 | 0,9796 | 1,162 | 2,484 |
| | `probes=32` | 1,0 | 1,0 | 0,8915 | 0,9796 | 2,599 | 5,132 |

- **B3a.** Các cấu hình có `fill` < 1: `hnsw` ở `ef_search=5` (fill 0,5006 và 0,5005; cả hai build, cả m=16 và m=4) và `ivfflat` `probes=1` (0,9997). Nguyên nhân: k = 10 mà `ef_search=5` < k nên index chỉ trả được tối đa 5 dòng (fill ≈ 5/10); ở `ivfflat probes=1`, một số truy vấn rơi vào list có ít hơn k dòng. Không có exception: truy vấn thành công, chỉ trả ít dòng hơn. Metric production phát hiện: tỉ lệ số dòng trả về trên k (histogram số kết quả), cảnh báo khi phân vị thấp của nó < 1.
- **B3b.** Mức giảm so với exact (recall 1,0; catch@1% 0,8915):
  - (i) `ef_search=5` nhỏ nhất, m=16: recall giảm 51,1 / 51,7 điểm (build 1 / build 2), catch@1% thay đổi +0,27 / −0,79 điểm. Với m=4: recall giảm 57,7 / 53,8 điểm, catch@1% giảm 3,14 / 0,13 điểm.
  - (ii) m=4 (tại `ef_search=40`, tốt nhất của m=4): recall giảm 20,1 / 8,4 điểm, catch@1% giảm 1,32 / 0,29 điểm.
  - Cơ chế: recall đếm đủ k hàng xóm gần nhất, còn catch@1% chỉ cần điểm gian lận xếp đúng ở đầu bảng (ngưỡng FPR 1%). Giao dịch gian lận thường nằm thành cụm, nên mất vài hàng xóm xa không làm mất tín hiệu (giả định điểm gian lận lấy từ nhãn các hàng xóm). Vì vậy catch@1% giảm ít hơn recall nhiều lần. Lưu ý: với m=16, catch@1% dao động 0,8836–0,8942 (≈ 1,1 điểm) giữa các cấu hình và hai build, tức các thay đổi dưới ~1 điểm là nhiễu; và cùng tham số `m=4, ef_search=40` có recall 0,7995 ở build 1 nhưng 0,9159 ở build 2, tức chất lượng index phụ thuộc lần build.
  - **Nên đặt SLO trên recall, trên catch@FPR, hay cả hai?** Cả hai, với vai trò khác nhau. catch@1% là chỉ số nghiệp vụ nên làm SLO chính, nhưng nó chỉ đo được khi có nhãn (trễ), nhiễu ≈ 1 điểm giữa các build, và không nhạy: `ef_search=5` m=16 mất một nửa số hàng xóm (recall 0,4894, fill 0,5006) mà catch@1% vẫn 0,8942, nên SLO chỉ trên catch@FPR sẽ để lọt cấu hình hỏng. Ngược lại recall đo được ngay không cần nhãn và bắt được sự suy giảm của index (m=4 lệch 12 điểm giữa hai build), nhưng nếu chỉ đặt trên recall thì sẽ phạt cả những thay đổi chưa làm giảm khả năng bắt gian lận. Vì vậy: recall (cùng `fill` = 1,0) làm hàng rào kỹ thuật cảnh báo sớm, catch@1% làm SLO nghiệp vụ.
- **B3c.** Exact: catch@1% 0,8915, AUC 0,9796, p50 = 10,056 ms, p99 = 11,873 ms. ANN: `hnsw` m=16 `ef_search=40` có catch@1% 0,8891 / 0,8864 (thấp hơn 0,24 / 0,51 điểm), AUC 0,9793 / 0,9791, p50 = 0,803 / 0,819 ms, p99 = 1,668 / 1,684 ms; `ivfflat probes=4` có recall 0,9984, catch@1% 0,8913, AUC 0,9796, p50 = 1,638 ms, p99 = 5,824 ms. Lập luận ở 100 triệu giao dịch:
  - Thời gian: 100 000 000 / 70 119 ≈ 1 426 lần số dòng, exact scan tuyến tính nên p50 ≈ 14,3 s và p99 ≈ 16,9 s một truy vấn, gấp ~680 lần ngân sách 25 ms, nên ANN bắt buộc.
  - Bộ nhớ: index HNSW của PaySim (10 chiều, 70 119 dòng) có `index_mb` = 22,9 MB (≈ 342 B/dòng), nên ở 100 triệu dòng ≈ 33 GB, gấp ~3 lần RAM 11,7 GB của máy đo; cần phân mảnh hoặc lượng tử hóa. (Con số 371,1 MB ở B1 là của tập Cohere 95 000 dòng × 768 chiều, ≈ 4,0 KB/dòng, không dùng để ngoại suy cho giao dịch 10 chiều.)
  - Chất lượng: bắt gian lận gần như không mất ở PaySim, nhưng phải đo lại recall và fill ở quy mô thật vì recall ở cùng `ef_search` thường giảm khi index lớn.
- **B3d.** Độ trôi theo tuần (`data/paysim/paysim-stats.json`, `fraud_rate_by_week`): tuần 0: 0,00225; tuần 1: 0,00149; tuần 2: 0,00335; tuần 3: 0,01881; tuần 4: 0,02815. Tỉ lệ gian lận tăng ≈ 12,5 lần từ tuần 0 đến tuần 4 (và 5,6 lần chỉ từ tuần 2 sang tuần 3). Liên hệ luật độ tươi: cam kết trong `docs/GUIDE.md` là `insert_lag_p99` ≤ 2 s, tức giao dịch mới phải tìm kiếm được trong ≤ 2 s. Vì phân bố gian lận đổi nhanh theo tuần, một index chỉ phản ánh dữ liệu cũ sẽ thiếu các mẫu gian lận mới, nên độ tươi quan trọng ngang độ chính xác của ANN. Ở cuộc đua, `insert_lag_p99_s` = 0,205 s, còn ≈ 10 lần biên so với giới hạn 2 s (Phần D).

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, 21 dòng; k = 10, `ef_search` = 40; chi nhánh 1 ≈ 10%, 18 ≈ 1%, 95 ≈ 0,2%):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,39 | 0,376 | 2,051 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,0 | 0,9357 | 2,139 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,0 | 0,9403 | 2,637 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,0 | 1,0 | 9,923 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,39 | 0,376 | 5,278 | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,0 | 0,9357 | 4,942 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,0 | 1,0 | 4,568 | 0 | qdrant filtered HNSW (17 605 điểm khớp) |
| 18 (1,04%) | post-filter | 0,046 | 0,0447 | 1,711 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,0 | 0,918 | 7,171 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,0 | 0,946 | 6,02 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,0 | 1,0 | 2,756 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | 0,046 | 0,0447 | 4,009 | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,0 | 0,918 | 12,146 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,0 | 1,0 | 3,065 | 0 | qdrant payload-index scan, exact (1 864 điểm khớp) |
| 95 (0,20%) | post-filter | 1,0 | 1,0 | 1,512 | 0 | btree bitmap + sort |
| 95 (0,20%) | iterative-strict | 1,0 | 1,0 | 1,237 | 0 | btree bitmap + sort |
| 95 (0,20%) | iterative-relaxed | 1,0 | 1,0 | 1,835 | 0 | btree bitmap + sort |
| 95 (0,20%) | exact-btree | 1,0 | 1,0 | 2,328 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls | 1,0 | 1,0 | 3,79 | 0 | btree bitmap + sort |
| 95 (0,20%) | rls-iterative | 1,0 | 1,0 | 6,637 | 0 | btree bitmap + sort |
| 95 (0,20%) | qdrant | 1,0 | 1,0 | 2,7 | 0 | qdrant payload-index scan, exact (358 điểm khớp) |

- **C1.** Fill kỳ vọng = min(1, `ef_search` × tỉ lệ / k):
  - Chi nhánh 1: 40 × 0,0978 / 10 = 0,391, đo 0,39 (post-filter và rls).
  - Chi nhánh 18: 40 × 0,0104 / 10 = 0,042, đo 0,046.
  - Chi nhánh 95: công thức cho 0,008 nhưng đo 1,0, vì planner đã chuyển sang btree bitmap + sort (công thức chỉ đúng khi plan là HNSW index scan).
  - Kiểm thử "0 dòng lạ" chưa đủ: `foreign_rows` = 0 ở cả 21 dòng, kể cả khi post-filter/rls chỉ trả 39% (chi nhánh 1) và 4,6% (chi nhánh 18) số dòng cần có (recall 0,376 và 0,0447). Hệ thống an toàn nhưng gần như vô dụng, và không có exception nào báo lỗi. Cần kiểm thử thêm fill/recall theo từng cỡ chi nhánh.
- **C2.**
  - Ở chi nhánh nhỏ nhất (95, 0,2%), planner chọn "btree bitmap + sort" cho cả sáu chế độ Postgres: fill 1,0, recall 1,0, p99 từ 1,237 đến 3,79 ms.
  - Chi phí exact-btree tăng theo kích thước chi nhánh: p99 = 2,328 ms (0,2%), 2,756 ms (1,04%), 9,923 ms (9,78%). Ở chi nhánh 10% nó chậm hơn iterative 3,8–4,6 lần (9,923 so với 2,139–2,637 ms).
  - Planner không đủ để bảo vệ chất lượng: ở chi nhánh 1% nó vẫn chọn HNSW index scan với post-filter (fill 0,046). Luật chọn đường theo kích thước chi nhánh: chi nhánh nhỏ (≲ 1%) dùng exact-btree (recall 1,0, p99 2,3–2,8 ms, nhanh hơn iterative 6,0–7,2 ms ở 1%); chi nhánh lớn (≈ 10%) dùng HNSW + iterative scan (p99 2,1–2,6 ms, recall 0,936–0,940 ≥ 0,90). Ngưỡng nằm giữa 1% và 10% (nội suy thô ≈ 3–5%, chưa đo điểm trung gian); luật này phải đặt ở tầng ứng dụng.
- **C3.** Hai chế độ đều đạt fill 1,0: `iterative-strict` recall 0,9357 / 0,918, `iterative-relaxed` 0,9403 / 0,946 (chi nhánh 1 / 18). Số đo không cho thấy chế độ nào nhanh hơn ổn định (ở chi nhánh 18: strict 7,171 ms, relaxed 6,02 ms; ở chi nhánh 1: 2,139 so với 2,637 ms). Khác biệt chính là thứ tự: strict giữ đúng thứ tự khoảng cách, relaxed cho phép kết quả lệch thứ tự, nên phải sắp xếp lại bên ngoài (ORDER BY khoảng cách chính xác trên tập ứng viên) để lấy đúng top-k.
- **C4.** Kết quả `leak` (`results/leak-20261207-163919.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | Đường đúng: chỉ thấy dòng chi nhánh mình |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: thiếu branch thì không thấy gì |
| pool: request trước `SET` (session), request sau quên | 17 605 | 17 605 | Rò chéo: `SET` cấp session còn nguyên trên kết nối tái sử dụng |
| view của superuser (`security_invoker=false`) | 180 000 | 178 136 | View chạy bằng quyền chủ view nên bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | Sửa đúng: view chạy bằng quyền người gọi |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | Hàm chạy bằng quyền chủ hàm nên bỏ qua RLS |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | Sửa đúng, nhưng chỉ trả 2/10 dòng (fill thấp, cùng cơ chế C1) |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | Đúng thiết kế của role này; không được dùng trên đường request |

  Cách sửa và kiểm thử CI cho bốn đường lách (`docs/GUIDE.md` mục 2.4):
  1. **Pool giữ `SET` session:** dùng `SET LOCAL` (hoặc `set_config(..., true)`) bên trong transaction, thiết lập lại trạng thái khi trả kết nối về pool. CI: chạy hai request liên tiếp trên cùng một kết nối (pool = 1) với hai chi nhánh khác nhau, khẳng định `foreign_rows` = 0, và request không đặt branch phải trả 0 dòng.
  2. **View chạy bằng quyền chủ:** đặt `security_invoker=true` cho mọi view trên bảng có RLS. CI: truy vấn catalog để mọi view trên bảng có RLS đều có `security_invoker=true`, và chạy view bằng role analyst, khẳng định `foreign_rows` = 0.
  3. **Hàm `SECURITY DEFINER`:** đổi sang `SECURITY INVOKER` (mặc định); nếu bắt buộc dùng DEFINER thì phải khóa `search_path` và tự lọc theo chi nhánh trong hàm. CI: liệt kê hàm có `prosecdef = true` và đối chiếu danh sách cho phép; gọi hàm top-k bằng analyst và khẳng định 0 dòng lạ.
  4. **Role `BYPASSRLS`/chủ bảng:** role của ứng dụng không được là chủ bảng và không có `BYPASSRLS`; dùng `FORCE ROW LEVEL SECURITY`; role `etl_job` tách riêng, không có đường vào API. CI: truy vấn `pg_roles` và khẳng định chỉ role trong danh sách cho phép có `rolbypassrls`.
- **C5.** Qdrant không có RLS, nên bắt buộc `branch_id` bằng một lớp truy cập duy nhất (wrapper) tự chèn filter lấy từ danh tính đã xác thực (không nhận từ tham số request), có payload index cho `branch_id`; CI khẳng định mọi truy vấn gửi tới Qdrant đều mang filter.
  - Kết quả đo: fill 1,0, recall 1,0, `foreign_rows` = 0 ở cả ba chi nhánh, p99 4,568 / 3,065 / 2,7 ms (chi nhánh 1 / 18 / 95).
  - Ngưỡng quét toàn bộ (`vlab/txstore.py`): `QD_FULL_SCAN_KB` = 100 KB, tức `full_scan_threshold` ≈ 2 560 vector với vector 10 chiều. Chi nhánh 18 (1 864 điểm khớp) và 95 (358 điểm khớp) dưới ngưỡng nên Qdrant quét payload-index chính xác (exact); chi nhánh 1 (17 605 điểm khớp) trên ngưỡng nên chạy filtered HNSW xấp xỉ, và recall vẫn đo được 1,0. Nghĩa là recall 1,0 ở hai chi nhánh nhỏ đến từ quét chính xác, không phải từ chất lượng ANN.
  - Ở chi nhánh 1 Qdrant đắt hơn iterative-strict của Postgres 2,1 lần (4,568 so với 2,139 ms) nhưng recall 1,0 so với 0,9357.
  - Cái giá: cô lập chỉ ở tầng ứng dụng (một đường truy cập quên filter là rò dữ liệu, không có lớp bảo vệ thứ hai như RLS), phải duy trì payload index, thêm một hệ thống để vận hành, và dung lượng 1 147,0 MB so với 371,1 MB của pg-hnsw (B1).
- **Chi phí của RLS:** so với cùng chế độ không RLS, p99 tăng 2,3–2,6 lần (post-filter → rls: 2,051 → 5,278; 1,711 → 4,009; 1,512 → 3,79 ms) và 1,7–5,4 lần ở chế độ iterative (2,139 → 4,942; 7,171 → 12,146; 1,237 → 6,637 ms).

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 4): `pg-hnsw`, build `m=12, ef_construction=64`, `ef_search=35`, QPS 2 706,2, p99 11,96 ms, recall 0,9263, `slo_met` = True. Chi tiết: `results/race-2A202603531-pg-hnsw-20261207-173255.json`. Hai dòng còn lại: `qd-int8` `ef=64` (QPS 1 804,8; p99 29,68 ms; recall 0,949) và `pg-vchordrq` `probes=10` (QPS 1 673,9; p99 33,58 ms; recall 0,9061).

`insert_lag_p99_s`: 0,205 · `erasure_lag_p99_s`: 0,181 · `write_ratio`: 0,996

Đối chứng bằng các lượt churn: cùng cấu hình m=12 (`results/churn-pg-hnsw-20261207-172659.json`) có `insert_lag.p99_s` = 0,365 và `erasure_lag.p99_s` = 0,408; còn m=16 (`results/churn-pg-hnsw-20261207-171012.json`) có `insert_lag` = 1,009 và `erasure_lag` = 0,997.

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. Chọn `pg-hnsw` (m=12, `ef_search=35`) vì chỉ cấu hình này giữ p99 dưới ngân sách 25 ms của bước tra vector khi chạy đua (11,96 ms; `qd-int8` 29,68 ms và `pg-vchordrq` 33,58 ms đều vượt), với recall 0,9263 ≥ 0,90 (A1, B1) và `slo_met` = True.
2. p99 dưới tải trộn đọc/ghi (`write_ratio` = 0,996) cao hơn nhiều so với đo tĩnh ở B1: `qd-int8` từ 4,71 lên 29,68 ms (×6,3), `pg-vchordrq` từ 7,93 lên 33,58 ms (×4,2), nên SLO phải kiểm tra lại dưới tải ghi, không suy ra được từ sweep (A1: SLO đặt trên p99).
3. Chọn `ef_search=35` thay vì 20: `ef_search=20` chỉ đạt recall 0,9066, sát ngưỡng 0,90, trong khi hai lần build cùng tham số lệch recall tới 1,2 điểm ở m=16 (0,9795 so với 0,9674, B3) và QPS dao động ≈ 2,5% (B2), nên cần biên an toàn.
4. Độ tươi: `insert_lag_p99_s` của `pg-hnsw` là 0,205 s so với 0,188 s (`qd-int8`) và 0,152 s (`pg-vchordrq`); HNSW trả thêm ≈ 0,05 s ở đường ghi (cập nhật đồ thị) để đổi lấy p99 đọc tốt hơn nhiều, và vẫn nằm trong cam kết `insert_lag_p99` ≤ 2 s của GUIDE với biên ≈ 10 lần (B3d).
5. Chọn m=12 thay vì m=16: ở các lượt churn, m=16 có `insert_lag` 1,009 s và `erasure_lag` 0,997 s, gấp ≈ 2,8 và ≈ 2,4 lần m=12 (0,365 s và 0,408 s), tức m=16 chỉ còn khoảng một nửa biên so với giới hạn 2 s (số đo từ các lượt chạy khác nhau, mang tính chỉ báo); và đường truy vấn không dùng HNSW post-filter vì fill chỉ 0,39 và 0,046 ở chi nhánh 9,78% và 1,04% (C1) mà dùng iterative scan hoặc exact-btree theo cỡ chi nhánh (C2).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **pgvector trong Postgres sẵn có** (`pg-hnsw`), chưa thêm Qdrant. Lý do: chỉ cấu hình này đạt SLO p99 dưới tải đua, và RLS cho lớp cô lập thứ hai ở tầng cơ sở dữ liệu mà Qdrant không có.

1. **Số đo.** p99 11,96 ms (ngân sách 25 ms); QPS 2 706,2 ở recall 0,9263, `slo_met` = True; ở sweep `ef_search=20` đạt recall 0,9066 với 3 093,4 QPS. catch@1% 0,8891 / 0,8864 (m=16, `ef_search=40`, hai build; m=12 chưa đo riêng) so với exact 0,8915. Fill ở chi nhánh 1% (chi nhánh 18): 1,0 với iterative-scan hoặc exact-btree, nhưng 0,046 nếu dùng post-filter/RLS thuần.
2. **Cô lập chi nhánh.** RLS với `SET LOCAL` trong transaction; thiếu branch thì trả 0 dòng (fail-closed). Đã kiểm thử 4 đường rò: pool giữ `SET` session (17 605 dòng lạ), view chạy bằng quyền chủ (178 136), hàm `SECURITY DEFINER` (8/10), role `BYPASSRLS` (178 136); mỗi đường đã có cách sửa và kiểm thử CI (C4). Rủi ro còn lại: đường lách chưa liệt kê, cấp nhầm `BYPASSRLS`, RLS làm p99 tăng 2,3–2,6 lần, fill thấp nếu quên iterative scan, chi nhánh cỡ trung gian (1–10%) chưa đo.
3. **Dữ liệu nhạy cảm và quyền xoá.** Từ 01/01/2026 áp dụng Luật 91/2025/QH15 (Điều 38) và Nghị định 356/2025/NĐ-CP; Nghị định 13/2023/NĐ-CP đã hết hiệu lực (Điều 42 NĐ 356/2025/NĐ-CP). *Loại dữ liệu:* vector được tính từ giao dịch và gắn `customer_id`, nên memo coi là dữ liệu cá nhân nhạy cảm, không phải dữ liệu đã khử nhận dạng (Luật 91 Điều 2 khoản 1; Điều 12 khoản 1: dữ liệu mã hoá vẫn là dữ liệu cá nhân). Thông tin thẻ và lịch sử giao dịch thuộc NĐ 356 Điều 4 khoản 1 điểm k; Điều 4 khoản 2 đòi phân quyền hạn chế truy cập và biện pháp bảo mật (đáp ứng bằng RLS, C4); Luật 91 Điều 27 khoản 1 (ngân hàng) và Điều 30 (AI: xác thực, phân quyền), NĐ 356 Điều 8 (log) và Điều 9 cùng áp dụng. *Cơ chế xoá:* theo quyền ở Luật 91 Điều 4 khoản 1 điểm d và các trường hợp ở Điều 14 khoản 1, chạy `DELETE ... WHERE customer_id = ...` rồi VACUUM để xoá vật lý khỏi bảng và index; bản sao lưu phải xoá lại sau khi khôi phục (Điều 14 khoản 3: xoá an toàn, chặn khôi phục trái phép; đây là thiết kế đề xuất). *Thời hạn:* NĐ 356 Điều 5 khoản 4 cho phản hồi trong 02 ngày làm việc và thực hiện trong 20 ngày (30 ngày nếu qua bên xử lý hoặc bên thứ ba). `erasure_lag_p99_s` = 0,181 s (đo đến khi truy vấn không còn trả bản ghi, chưa gồm VACUUM và sao lưu), nhỏ hơn 20 ngày khoảng 9,5 triệu lần, nên nút thắt nằm ở quy trình tiếp nhận và duyệt, không ở kỹ thuật. *Giữ lại hồ sơ:* Điều 14 khoản 2 loại trừ các trường hợp ở Điều 19 (khoản 1 điểm b: phòng, chống vi phạm pháp luật; hoặc trường hợp luật khác quy định). Thời hạn giữ hồ sơ giao dịch do luật chuyên ngành quy định, lab không đọc nên memo không kết luận. Thiết kế đề xuất: hồ sơ được giữ nằm ở kho lưu trữ tách riêng, hạn chế truy cập, vector bị gỡ khỏi chỉ mục tra cứu (có thể tính lại khi cần), và thông báo cho chủ thể khi không xoá được (Điều 14 khoản 5).
4. **Vận hành theo Thông tư 09/2020/TT-NHNN** (chưa kiểm tra văn bản sửa đổi sau 2020; cần xác minh hiệu lực trước khi nộp). *Cấp độ:* bước tra cứu nằm trong luồng phê duyệt thẻ phục vụ khách hàng, chạy 24/7 và không chấp nhận ngừng ngoài kế hoạch, nên chọn tối thiểu Cấp độ 3 (Điều 5 khoản 4 điểm c); hệ thống nhiều thành phần lấy cấp cao nhất (khoản 7); lên Cấp độ 4 nếu dữ liệu từ 10 triệu khách trở lên (khoản 5 điểm b; số khách chưa có trong lab). *Loại thông tin và mã hoá:* vector từ giao dịch là "thông tin cá nhân" (Điều 4 khoản 3 gồm giao dịch); vì truy ngược được khách hàng, memo bảo vệ như thông tin bí mật (Điều 4 khoản 4): mã hoá khi lưu (Điều 8 khoản 3) và có phương án chống thất thoát dữ liệu (khoản 4, từ cấp độ 3). *Sao lưu:* tự động trong 24 giờ, đưa ra nơi khác chậm nhất ngày làm việc kế tiếp, thử khôi phục ít nhất mỗi năm (Điều 22); hệ thống dự phòng thay được hệ thống chính trong 4 giờ (Điều 49–52). *Log:* ghi đăng nhập, đổi cấu hình, truy cập dữ liệu quan trọng, lỗi và hiệu năng; giữ 3 tháng trực tuyến tập trung và 1 năm sao lưu; quản trị viên không xoá hay sửa log của mình; đồng bộ giờ (Điều 26). *Tài khoản:* tài khoản dịch vụ gán cho một người chịu trách nhiệm (Điều 28 khoản 1 điểm c), tài khoản quản trị được kiểm soát (điểm d), quyền tối thiểu (Điều 30 khoản 3): ứng dụng không dùng `BYPASSRLS`, `etl_job` nằm ngoài đường request (C4). *Thay đổi:* tách production khỏi dev/test, không một người vừa khởi tạo vừa phê duyệt (Điều 20 khoản 3, 4); tài liệu thiết kế an toàn và báo cáo kiểm thử trước khi lên production (Điều 37), phương án khôi phục (Điều 41, xem mục 5), kiểm tra an toàn (Điều 42). *Thêm Qdrant:* thành phần thứ hai phải đạt cùng cấp độ (khoản 7), có mã hoá, sao lưu, log, tài khoản dịch vụ và phân quyền riêng (không có RLS, C5), cộng thêm tài liệu thiết kế an toàn và kiểm thử; pgvector thì dùng lại backup, audit và RLS của Postgres.
5. **Rollback.** Giữ index cũ song song, chuyển bằng cờ cấu hình; quay lại = đổi cờ (chưa đo thời gian đổi cờ). Nếu phải dựng lại index m=12, build mất 45,1–48,3 s (`results/`).
6. **Giới hạn của bằng chứng.** Một máy 12 lõi, 11,7 GB RAM (Docker trên Windows). Sweep và ramp chạy trên Cohere ~100K (95 000 dòng × 768 chiều), là vector Wikipedia dùng làm proxy độ khó, không phải giao dịch; PaySim 70 119 dòng × 10 chiều là dữ liệu mô phỏng; bảng Phần C 180 000 dòng. 100K vector nằm gọn trong RAM nên chưa thấy hiệu ứng vượt RAM. Tải đo theo closed loop đánh giá thấp đuôi trễ (coordinated omission) so với open loop thực tế. Ramp bão hòa ở ≈ 4 lõi; sweep một build mỗi cấu hình trong khi `fraud.csv` cho thấy cùng tham số lệch recall ≈ 12 điểm giữa hai build; nhiễu B2 chỉ đo ở một điểm; một lần chạy đua; 8 phép thử rò chưa phủ mọi đường; chưa đo chi nhánh 1–10%; chưa có thẩm định pháp lý.

## Ghi chú dùng AI

**Công cụ đã dùng:** Claude.ai (Anthropic).

**Dùng vào việc gì (phạm vi hỗ trợ):**
- Giải thích yêu cầu đề bài, cơ chế các lệnh của `lab.py` và tóm tắt điều khoản trong `docs/LEGAL_NOTES.md`.
- Gỡ lỗi môi trường trên Windows: chẩn đoán lỗi treo phân giải IPv6 của `localhost` khiến `ramp` ra `nan`, và cách khắc phục bằng `$env:PGHOSTADDR="127.0.0.1"`.
- Hỗ trợ dựng khung trình bày câu chữ, rà soát các ô số liệu bị cắt trên terminal và kiểm tra lỗi hình thức.

**Cách tôi đã tự kiểm chứng lại:** tôi chịu trách nhiệm về toàn bộ nội dung nộp.
- Tự chạy toàn bộ các lệnh đo (`prepare`, `bank-prepare`, `fraud`, `build`, `ramp`, `sweep`, `plot`, `branch`, `leak`, `churn`, `race`) trực tiếp trên máy cá nhân.
- Tự đối chiếu chéo từng con số và phép tính (L = X × R, `fill` kỳ vọng, chênh lệch QPS/recall) với các tệp gốc trong `results/` (`ramp.csv`, `sweep.csv`, `fraud.csv`, `branch.csv`, `leak-*.json`, `leaderboard.csv`, `race-*.json`).
- Đối chiếu các điều khoản dẫn trong Phần E với `docs/LEGAL_NOTES.md`.
- Chạy `python -m labkit` để xác thực toàn bộ tệp nộp.