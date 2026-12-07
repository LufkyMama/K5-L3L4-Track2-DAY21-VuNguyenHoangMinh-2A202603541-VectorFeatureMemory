# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Vũ Nguyễn Hoàng Minh · MSSV: 2A202603541 · Mã học viên (`--team`): `2A202603541`.

Máy đo: CPU AMD Ryzen 5 5625U, 6 lõi vật lý / 12 luồng, RAM 16 GiB (Docker khoảng 7,43 GiB), Windows 11 Home Single Language (build 26300), `compose.yaml` (cấu hình CPU, RAM và hệ điều hành được xác minh từ Windows; RAM khả dụng cho Docker được xác minh từ Docker, theo thông tin học viên cung cấp; không phải số đo trong results/).

Nguồn: [repository Lab 21, nhánh main](https://github.com/LufkyMama/K5-L3L4-Track2-DAY21-VuNguyenHoangMinh-2A202603541-VectorFeatureMemory). Các dòng CSV tính cả header. Ngân sách, ngoại suy và đề xuất không phải số đo.

## Phần A: ngân sách SLO

**A1.** Ngân sách thiết kế (ms):

| Bước | Ước lượng | Lý do |
|---|---:|---|
| Mạng, tiếp nhận và xác thực | 10 | Kiểm tra request |
| Đọc feature | 15 | Lấy thông tin tài khoản |
| Chuẩn hóa vector | 10 | Chuẩn bị truy vấn |
| Tra vector | 25 (p99) | Tìm giao dịch tương tự |
| Model chấm điểm | 15 | Tổng hợp nhãn hàng xóm |
| Rule engine | 10 | Ra quyết định |
| Ghi log, trả kết quả | 5 | Kiểm toán |
| Dự phòng | 10 | Biến động tải |
| Tổng | 100 | Ngân sách đề xuất theo GUIDE §0 |

p99 phản ánh đuôi độ trễ mà trung bình che giấu; giao dịch chậm có thể timeout. Cần đo p99 toàn luồng, không suy trực tiếp từ tổng ngân sách.

**A2.** Exact PaySim: p50 14,064 ms, p99 31,438 ms (`results/fraud.csv:2`, index=none), vượt 25 ms. ANN hoặc tối ưu tương đương đã cần ở quy mô này. Giả định tuyến tính, với khoảng 70.000 vector theo LAB §5, ngưỡng ước tính là 70.000 × 25/31,438 ≈ 55.665 vector; chưa đo trực tiếp ngưỡng này.

**A3.** Đầu gối conc=4, QPS=1251,6, p99=5,66 ms; conc=8 giảm còn 1081 QPS, p99=21,76 ms; conc=16 p99=42,92 ms (`results/ramp.csv:4–6`). Little: 1251,6 × 3,20/1000 = 4,005 ≈ 4; toàn bộ cột littles_L xấp xỉ conc (`results/ramp.csv:2–8`). Với 2.000 TPS và giả định một truy vấn/giao dịch, tối thiểu ceil(2000/1251,6)=2 replica; với mức sử dụng đề xuất 70%, ceil(2000/(1251,6×0,7))=3 replica. Chưa xác nhận scaling dưới ghi đồng thời. [Biểu đồ ramp](../results/ramp.png).

## Phần B: index và đánh đổi

**B1.** Cohere, nguồn `results/sweep.csv` (dòng cuối mỗi hàng):

| engine | --opt | build (s) | size (MB) | RAM (MB) | --set | recall | QPS | dòng |
|---|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | mặc định | 95,3 | 371,1 | 901,1 | ef_search=20 | 0,9035 | 1443,2 | 3 |
| pg-vchordrq | mặc định | 15,9 | 394,4 | 931,2 | probes=10 | 0,9043 | 1059,1 | 14 |
| qd-int8 | mặc định | 12,1 | 754,0 | 548,2 | ef=32 | 0,9070 | 1024,2 | 19 |

![Pareto recall–QPS](../results/pareto.png)

VectorChord build nhanh 95,3/15,9=5,99 lần, QPS thấp hơn 26,61%, index lớn hơn 6,28%, p99 22,64 so với 15,89 ms (`sweep.csv:3,14`). Cả 5 điểm qd-int8 đều có errors=8 (`results/sweep.csv:18–22`). CSV chỉ lưu số lỗi, không lưu chi tiết nên chưa xác định được đó là truy vấn thất bại hay client khởi động trễ. QPS và p99 của Qdrant phải được đọc kèm giới hạn này; không coi đây là benchmark không lỗi hoặc dùng để khẳng định ưu thế hiệu năng. Dung lượng collection không so trực tiếp với index PG. Halfvec chưa đo; lý thuyết giảm 50% byte tọa độ float16 so với float32, có thể tăng QPS nhờ cache và băng thông RAM; không khẳng định mức giảm index thực tế.

**B2.** pg-hnsw, ef_search=40, conc=8: QPS 1035,2; 1136,4; 1130,9, recall đều 0,9542 (`results/sweep.csv:8–10`). Trung bình 1100,83; biên độ 101,2/1100,83=9,19%. Chênh khoảng 10% là ngưỡng thực hành sơ bộ, không phải kiểm định thống kê; cần lặp thêm.

**B3.** PaySim (`results/fraud.csv`; dòng trong cột cuối; HNSW build đầu tiên và lần lặp):

| index | tham số | recall | fill | catch@1% | AUC | p99 ms | dòng |
|---|---|---:|---:|---:|---:|---:|---:|
| none | exact | 1 | 1 | 0,8915 | 0,9796 | 31,438 | 2 |
| HNSW m16 | ef5 | 0,4759 | 0,5006 | 0,8575 | 0,9636 | 6,452 | 3 |
| HNSW m16 | ef10 | 0,9261 | 1 | 0,8654 | 0,9765 | 4,272 | 4 |
| HNSW m16 | ef20 | 0,9332 | 1 | 0,8765 | 0,9776 | 5,164 | 5 |
| HNSW m16 | ef40 | 0,9397 | 1 | 0,8802 | 0,9782 | 5,084 | 6 |
| HNSW m16 | ef100 | 0,9456 | 1 | 0,8864 | 0,9786 | 2,078 | 7 |
| HNSW m4 | ef5 | 0,4584 | 0,5005 | 0,8723 | 0,9674 | 1,294 | 8 |
| HNSW m4 | ef10 | 0,8542 | 1 | 0,8774 | 0,9774 | 1,194 | 9 |
| HNSW m4 | ef20 | 0,8657 | 1 | 0,8862 | 0,9781 | 1,191 | 10 |
| HNSW m4 | ef40 | 0,8769 | 1 | 0,8909 | 0,9783 | 1,290 | 11 |
| HNSW m16 lặp | ef5 | 0,4785 | 0,5002 | 0,8570 | 0,9578 | 2,531 | 12 |
| HNSW m16 lặp | ef10 | 0,9578 | 1 | 0,8635 | 0,9689 | 4,421 | 13 |
| HNSW m16 lặp | ef20 | 0,9638 | 1 | 0,8663 | 0,9693 | 5,556 | 14 |
| HNSW m16 lặp | ef40 | 0,9678 | 1 | 0,8692 | 0,9697 | 4,808 | 15 |
| HNSW m16 lặp | ef100 | 0,9741 | 1 | 0,8732 | 0,9700 | 5,202 | 16 |
| HNSW m4 lặp | ef5 | 0,4035 | 0,5005 | 0,8646 | 0,9630 | 4,198 | 17 |
| HNSW m4 lặp | ef10 | 0,7482 | 1 | 0,8736 | 0,9746 | 4,694 | 18 |
| HNSW m4 lặp | ef20 | 0,7613 | 1 | 0,8818 | 0,9758 | 4,078 | 19 |
| HNSW m4 lặp | ef40 | 0,7706 | 1 | 0,8858 | 0,9768 | 4,127 | 20 |
| IVFFlat | probes1 | 0,8807 | 1 | 0,8891 | 0,9796 | 3,846 | 21 |
| IVFFlat | probes2 | 0,9809 | 1 | 0,8900 | 0,9794 | 4,373 | 22 |
| IVFFlat | probes4 | 0,9985 | 1 | 0,8909 | 0,9795 | 4,978 | 23 |
| IVFFlat | probes8 | 1 | 1 | 0,8915 | 0,9796 | 6,325 | 24 |
| IVFFlat | probes32 | 1 | 1 | 0,8915 | 0,9796 | 9,049 | 25 |

- **B3a.** ef=5 nhỏ hơn k=10, fill khoảng 0,5 (`fraud.csv:3,8,12,17`); truy vấn có thể thành công nhưng thiếu hàng xóm, không nhất thiết exception. Theo dõi fill, underfilled_query_rate, empty_result_rate.
- **B3b.** So exact, m16/ef5 giảm recall 52,41 và 52,15 điểm %, catch giảm 3,40 và 3,45 điểm % qua hai build (`fraud.csv:2,3,12`). m4/ef40 giảm recall 12,31 và 22,94 điểm %, catch chỉ giảm 0,06 và 0,57 điểm % (`:2,11,20`). Đồ thị thưa và ứng viên ít làm mất hàng xóm, nhưng các hàng xóm gần có trọng số cao vẫn có thể giữ chất lượng chấm điểm. Cần SLO cả recall và catch@FPR; build ngẫu nhiên gây dao động.
- **B3c.** IVFFlat probes8 đạt recall và catch bằng exact, p99 6,325 so với 31,438 ms, nhanh 4,97 lần (`fraud.csv:2,24`). Ngoại suy tuyến tính từ khoảng 70.000 vector (LAB §5) đến 100 triệu: 31,438×100.000.000/70.000 ≈44,9 giây; cần ANN/phân vùng, chưa phải số đo quy mô thật.
- **B3d.** Hồ sơ cũ có thể không đại diện gian lận mới, giảm catch. Insert lag p99 38,403 s (`results/churn-pg-hnsw-20261207-225557.json:writes.insert_lag.p99_s`) vượt 2 s của GUIDE §0. Chưa có số đo catch theo tuần.

## Phần C: lọc theo chi nhánh và RLS

Nguồn `results/branch.csv`; H=HNSW index scan, B=btree bitmap + sort, QA=Qdrant filtered HNSW, QE=Qdrant exact payload scan.

| chi nhánh | chế độ | fill | recall | p99 ms | foreign_rows | plan | dòng |
|---|---|---:|---:|---:|---:|---|---:|
| 9,78% | post-filter | 0,387 | 0,3683 | 3,520 | 0 | H | 2 |
| 9,78% | iterative-strict | 1 | 0,9283 | 2,736 | 0 | H | 3 |
| 9,78% | iterative-relaxed | 1 | 0,9333 | 2,908 | 0 | H | 4 |
| 9,78% | exact-btree | 1 | 1 | 36,667 | 0 | B | 5 |
| 9,78% | rls | 0,387 | 0,3683 | 49,139 | 0 | H | 6 |
| 9,78% | rls-iterative | 1 | 0,9283 | 11,990 | 0 | H | 7 |
| 9,78% | qdrant | 1 | 0,9967 | 9,104 | 0 | QA | 8 |
| 1,04% | post-filter | 0,047 | 0,0447 | 3,676 | 0 | H | 9 |
| 1,04% | iterative-strict | 1 | 0,8967 | 24,805 | 0 | H | 10 |
| 1,04% | iterative-relaxed | 1 | 0,9403 | 11,804 | 0 | H | 11 |
| 1,04% | exact-btree | 1 | 1 | 4,836 | 0 | B | 12 |
| 1,04% | rls | 0,047 | 0,0447 | 33,157 | 0 | H | 13 |
| 1,04% | rls-iterative | 1 | 0,8967 | 32,584 | 0 | H | 14 |
| 1,04% | qdrant | 1 | 1 | 15,527 | 0 | QE | 15 |
| 0,20% | post-filter | 1 | 1 | 6,327 | 0 | B | 16 |
| 0,20% | iterative-strict | 1 | 1 | 6,604 | 0 | B | 17 |
| 0,20% | iterative-relaxed | 1 | 1 | 5,550 | 0 | B | 18 |
| 0,20% | exact-btree | 1 | 1 | 6,549 | 0 | B | 19 |
| 0,20% | rls | 1 | 1 | 26,012 | 0 | B | 20 |
| 0,20% | rls-iterative | 1 | 1 | 33,136 | 0 | B | 21 |
| 0,20% | qdrant | 1 | 1 | 4,055 | 0 | QE | 22 |

- **C1.** Với ef=40, k=10: kỳ vọng fill 40×p/10 lần lượt 39,12%, 4,16%, 0,8%; thực tế post-filter và RLS là 38,7%, 4,7%, 100% (`branch.csv:2,6,9,13,16,20`). Chi nhánh nhỏ nhất dùng exact thay vì ANN. Chi nhánh 1% chỉ thấy trung bình 0,47/10 hàng; không có dòng lạ vẫn có thể là kết quả rỗng, cần kiểm cả fill/recall.
- **C2.** Planner dùng B-tree + sort tại 0,2%; exact-btree tại 9,78% p99=36,667 ms, tại 1,04% p99=4,836 ms (`branch.csv:5,12,16`). Đề xuất exact cho chi nhánh nhỏ, iterative ANN cho chi nhánh lớn; ngưỡng phải đo lại dưới RLS thực tế.
- **C3.** Tại 1,04%, strict/relaxed cùng fill=1, recall 0,8967/0,9403, p99 24,805/11,804 ms (`branch.csv:10–11`). Relaxed cho phép thứ tự khoảng cách linh hoạt, cần MATERIALIZED CTE rồi ORDER BY bên ngoài; không biến ANN thành exact.
- **C4.** Chưa có tệp kết quả chính thức cho 8 phép thử. Kiểm tra chỉ đọc trên PostgreSQL local xác nhận RLS và FORCE RLS đang bật; role analyst không có quyền superuser hoặc BYPASSRLS. Truy vấn được gán chi nhánh chỉ thấy dữ liệu đúng phạm vi ở cả ba chi nhánh. Thiếu ngữ cảnh, sau COMMIT và sau ROLLBACK đều trả rỗng. Số đo branch ghi 0 dòng ngoài phạm vi (`results/branch.csv:2–22`). Bảng dưới ghi kế hoạch CI; chưa có kết quả tái hiện hoặc đối chứng chính thức.

| phép thử | số dòng thấy | dòng khác | ý nghĩa / sửa và CI |
|---|---|---|---|
| Pool — trước sửa | chưa đo | chưa đo | Dùng lại connection có session context cũ; kiểm tra rò tenant trước |
| Pool — sau sửa | chưa đo | chưa đo | SET LOCAL trong transaction; tái sử dụng connection giữa hai tenant, xác nhận không giữ context cũ và thiếu context phải fail-closed |
| View — trước sửa | chưa đo | chưa đo | Gọi view có owner đặc quyền bằng analyst; kiểm tra branch_id |
| View — sau sửa | chưa đo | chưa đo | security_invoker, quyền tối thiểu; gọi view bằng analyst, xác nhận đủ kết quả hợp lệ và không có dòng lạ |
| SECURITY DEFINER — trước sửa | chưa đo | chưa đo | Gọi hàm có owner đặc quyền bằng analyst; kiểm tra phạm vi top-k |
| SECURITY DEFINER — sau sửa | chưa đo | chưa đo | Ưu tiên invoker, thu hồi quyền không cần; kiểm tra tenant và quyền thực thi |
| BYPASSRLS — trước sửa | chưa đo | chưa đo | Kiểm tra khả năng role đặc quyền đọc chéo chi nhánh |
| BYPASSRLS — sau sửa | chưa đo | chưa đo | Role ETL riêng; CI xác nhận role ứng dụng không superuser/BYPASSRLS và không thể chuyển role đặc quyền |

Cần chạy `python lab.py leak`, lấy đủ 8 phép thử đúng tên từ JSON, điền số dòng thấy và số dòng khác chi nhánh rồi đối chiếu kỳ vọng từng phép thử. Chưa được đánh dấu C4 đạt.

- **C5.** Qdrant lọc HNSW khi khớp 17.605 điểm, exact khi khớp 1.864 hoặc 358 điểm; ngưỡng khoảng 2.560 vector (`branch.csv:8,15,22`). Gateway bắt buộc filter branch_id lấy từ JWT đã xác thực, cấm truy cập trực tiếp và kiểm mọi đường đọc; thêm chi phí payload index, vận hành và kiểm soát quyền riêng.

## Phần D: cuộc đua giờ cao điểm

Đã dùng **1/3** lượt. Cấu hình nộp `pg-vchordrq`, `lists=600`, `probes=16,epsilon=1.0`, mã `2A202603541`. Kết quả local tại [leaderboard.csv dòng 2](../results/leaderboard.csv), [JSON lượt race](../results/race-2A202603541-pg-vchordrq-20261208-002946.json) và [race-attempts.csv dòng 2](../results/race-attempts.csv).

| Chỉ số | Ngưỡng | Lượt race | Bằng chứng trong JSON |
|---|---:|---:|---|
| p99 truy vấn | ≤ 25 ms | 21,34 ms | dòng 13–14 |
| Recall@10 | ≥ 0,90 | 0,9098 | dòng 42–43 |
| p99 insert lag | ≤ 2 s | 0,106 s | dòng 30–32 |
| Ghost hit / lỗi | 0 / 0 | 0 / 0 | dòng 41 và 16 |
| Insert / erasure ratio | ≥ 95% mỗi loại | 99,83% / 99,58% | dòng 23–27, đếm 2995/3000 và 239/240 |

p99 erasure lag **0,096 s** (JSON dòng 36–38), `write_ratio` **0,996** (leaderboard dòng 2), **1970,6 QPS** và **1970,6 điểm local** (leaderboard dòng 2, JSON dòng 9 và 180). Giảng viên sẽ chấm từ lượt replay.

Các lượt dượt mới dẫn tới JSON gốc. Cột lag lấy từ writes.insert_lag.p99_s, các tỷ lệ ghi tính từ bộ đếm writes. [Hai lượt dượt HNSW trước đó](../results/churn-pg-hnsw-20261207-225557.json) [cũng được lưu lại](../results/churn-pg-hnsw-20261207-235354.json).

| JSON | Cấu hình | QPS | p99 ms | Recall | Lag s | Ghost/lỗi | Insert/xóa % | Trượt |
|---|---|---:|---:|---:|---:|---:|---:|---|
| [001751](../results/churn-pg-vchordrq-20261208-001751.json) | pg-vchordrq / probes=20 | 1094,8 | 38,85 | 0,9524 | 0,111 | 0/0 | 99,83/99,58 | p99 |
| [002038](../results/churn-pg-vchordrq-20261208-002038.json) | pg-vchordrq / probes=10 | 997,7 | 49,96 | 0,9021 | 0,127 | 0/0 | 99,83/99,58 | p99 |
| [002348](../results/churn-pg-vchordrq-20261208-002348.json) | pg-vchordrq / probes=12,epsilon=1.2 | 1486,7 | 31,15 | 0,9139 | 0,110 | 0/0 | 99,83/99,58 | p99 |
| [002516](../results/churn-pg-vchordrq-20261208-002516.json) | pg-vchordrq / probes=10,epsilon=0.8 | 1760,9 | 26,75 | 0,8805 | 0,114 | 0/0 | 99,83/99,58 | p99, recall |
| [002703](../results/churn-pg-vchordrq-20261208-002703.json) | pg-vchordrq / lists=600 / probes=16,epsilon=1.0 | 1949,6 | 22,06 | 0,9098 | 0,115 | 0/0 | 99,83/99,58 | Đạt |
| [002819](../results/churn-pg-vchordrq-20261208-002819.json) | pg-vchordrq / lists=600 / probes=16,epsilon=1.0 | 1941,0 | 21,90 | 0,9098 | 0,106 | 0/0 | 99,83/99,58 | Đạt |
| [001609](../results/churn-qd-int8-20261208-001609.json) | qd-int8 / ef=64 | 1630,4 | 20,47 | 0,9552 | 1,334 | 0/16 | 99,83/99,58 | lỗi |
| [001918](../results/churn-qd-int8-20261208-001918.json) | qd-int8 / ef=32 | 1617,4 | 22,90 | 0,9062 | 0,738 | 0/16 | 99,83/99,58 | lỗi |
| [002230](../results/churn-qd-int8-20261208-002230.json) | qd-int8 / ef=64 BLAS=1 | 1195,7 | 26,78 | 0,9545 | 2,295 | 0/16 | 99,83/99,58 | p99, lag, lỗi |

Hai lượt VectorChord cuối đạt liên tiếp. JSON Qdrant ghi client sẵn sàng sau khi cửa sổ đo mở (`load.error_sample`); giới hạn luồng BLAS/OpenMP phía Python vẫn ghi nhận lỗi này. Sweep cũ chỉ lưu số lỗi tổng hợp.

1. Ramp HNSW tại 16 client có p99 42,92 ms (`results/ramp.csv:6`), nên lựa chọn cuối cần kiểm dưới tải tương đương.
2. VectorChord mặc định tại probes=20 có recall 0,9554 và p99 23,12 ms ở 8 client (`results/sweep.csv:15`), nhưng khi dượt 16 client p99 là 38,85 ms (JSON 001751 ở bảng trên).
3. Cả 5 điểm sweep Qdrant ghi 8 lỗi (`results/sweep.csv:18–22`); các JSON dượt ghi lỗi client khởi động trễ.
4. Catch 87,65% đo trên HNSW PaySim (`results/fraud.csv:5`); điểm race VectorChord đo trên tập Cohere.
5. Exact-btree ở chi nhánh 1,04% có fill 1 và p99 4,836 ms (`results/branch.csv:12`); đây là một phép đo riêng của đường truy vấn có lọc.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Lựa chọn thử nghiệm: VectorChord trong PostgreSQL cho Cohere. Đường lọc chi nhánh bằng HNSW và exact-btree vẫn cần nghiệm thu dưới RLS trước production.**

1. **Số đo:** Race Cohere, VectorChord, 16 client đạt 21,34 ms p99, 1970,6 QPS, recall 0,9098 (`results/leaderboard.csv:2`). PaySim HNSW m16/ef20 có catch@1% 87,65% (`results/fraud.csv:5`). Ở bộ dữ liệu chi nhánh, exact-btree có fill=1 tại 1,04% (`results/branch.csv:12`); RLS-iterative cùng chi nhánh có fill=1, recall=0,8967, p99=32,584 ms (`results/branch.csv:14`).
2. **Cô lập:** Kiểm tra chỉ đọc xác nhận FORCE RLS, role analyst không đặc quyền, truy vấn chỉ thấy chi nhánh được gán và ngữ cảnh hết hiệu lực sau COMMIT/ROLLBACK. Branch test ghi 0 dòng ngoài phạm vi (`results/branch.csv:2–22`). Chưa có kết quả 8 phép thử C4 để kết luận về các đường rò nêu trong kế hoạch CI.
3. **Dữ liệu nhạy cảm và xóa:** Theo tài liệu pháp lý của lab, NĐ 356/2025 Điều 4 khoản 1 điểm k và khoản 2; Luật 91/2025 Điều 4 khoản 1 điểm d, Điều 14 khoản 1–3,5 và Điều 19 khoản 1 điểm b; NĐ 356 Điều 5 khoản 4 quy định phản hồi 2 ngày làm việc, thực hiện thông thường 20 ngày. Dùng lineage theo customer_id để xóa mọi vector; erasure lag p99 0,096 s, ghost=0 (JSON race, dòng 36–41), nhưng chưa chứng minh hoàn tất mọi yêu cầu. VACUUM 53,9 s, dead rows 620→0, table/index không giảm kích thước (churn JSON: maintenance, stats_after, stats_after_maintenance). VACUUM và Qdrant optimizer không bảo đảm xóa an toàn khỏi WAL, snapshot, backup. Điều 14 khoản 2 dẫn đến các ngoại lệ tại Điều 19; Điều 14 khoản 5 yêu cầu thông báo khi có lý do chính đáng khiến việc xóa không thực hiện được; loại vector khỏi index nghiệp vụ nếu không còn căn cứ xử lý. Không mặc định embedding là dữ liệu ẩn danh. Đối chiếu bản chính thức [Luật 91/2025/QH15](https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578/57730.htm) và [NĐ 356/2025/NĐ-CP](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-356-2025-nd-cp-468371.htm).
4. **TT 09/2020:** đề xuất tối thiểu cấp 3 theo Điều 5 khoản 4 điểm c; xem cấp cao hơn nếu đủ điều kiện. Xếp vector là thông tin cá nhân và hạn chế tiếp cận (Điều 4, Điều 8 khoản 3), đề xuất mã hóa khi lưu/truyền; Điều 8 khoản 3 quy định mã hóa hoặc biện pháp bảo vệ đối với thông tin bí mật. Sao lưu tự động và thử khôi phục theo Điều 22, log tập trung theo Điều 26, tài khoản dịch vụ có người chịu trách nhiệm, quyền tối thiểu theo Điều 28,30. Thêm Qdrant phải bổ sung đánh giá cấp độ, backup, audit, phân quyền, giám sát và kiểm thử an toàn theo Điều 37,41,42. Đối chiếu [TT 09/2020](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm); Điều 25 đã bị bãi bỏ theo [TT 50/2024, Điều 22 khoản 6](https://congbao.chinhphu.vn/van-ban/thong-tu-so-50-2024-tt-nhnn-43225/52827.htm).
5. **Rollback:** feature flag quay lại index/đường chấm điểm cũ đã nghiệm thu; duy trì dữ liệu tương thích, không phục hồi vector đã xóa. Thời gian chưa đo, cần diễn tập và xác nhận trước production.
6. **Giới hạn:** PaySim mô phỏng, Cohere là proxy văn bản; phép đo closed-loop có thể đánh giá thấp đuôi độ trễ. Race local đã đạt nhưng chưa có replay của giảng viên, đủ bằng chứng C4 hoặc kiểm chứng mở rộng thực tế.

## Ghi chú dùng AI

Codex thiết lập môi trường, xử lý kết nối PostgreSQL, chạy benchmark và race, cập nhật số đo và kiểm nguồn pháp lý. ChatGPT hỗ trợ đọc dữ liệu, tính toán, diễn giải và soạn nháp. Báo cáo dẫn tệp gốc để học viên kiểm lại.
