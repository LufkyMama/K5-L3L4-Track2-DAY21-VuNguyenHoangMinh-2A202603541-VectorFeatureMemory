# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Vũ Nguyễn Hoàng Minh · MSSV: 2A202603541 · Mã học viên (`--team`): chưa xác nhận (đề xuất `2A202603541`).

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
- **C4.** Chưa hoàn thành nghiệm thu: kiểm tra lại nhánh main vẫn không có `results/leak-*.json`. LAB §7 yêu cầu 8 phép thử thực tế; hiện chưa có số liệu cho bất kỳ phép thử nào. Các phép branch đều foreign_rows=0, không thay thế leak test. Bảng dưới chỉ là kế hoạch kiểm thử đối chứng trước/sau sửa cho bốn đường lách theo GUIDE §2.4, không phải tên hoặc kết quả chính thức của 8 phép thử do lab sinh ra:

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

Chưa có `results/leaderboard.csv` hoặc `results/race-*.json`; không có lượt race chính thức để báo cáo. Tập dượt `results/churn-pg-hnsw-20261207-225557.json`, pg-hnsw/ef_search=40: QPS 1064,9, conc=16, p99=46,89 ms, recall=0,9536, ghost_hits=0, errors=0 (`load`, `recall_after_churn`, `ghost_hits`).

`insert_lag_p99_s`: 38,403 · `erasure_lag_p99_s`: 38,373 (`writes.*_lag.p99_s`) · `write_ratio`: chưa có trường race; tỷ lệ insert 2535/3000=84,5%, xóa khách 222/240=92,5% (`writes`). Không đạt p99, độ tươi và tỷ lệ ghi theo LAB §8; nếu áp luật race thì điểm bằng 0, không phải leaderboard chính thức.

Ứng viên thử tiếp: pg-hnsw, opt mặc định, ef_search=20 (chưa nghiệm thu, không phải cấu hình thắng race). Cần chạy churn để kiểm tra ứng viên, sau đó race chính thức với mã --team đã xác nhận (tối đa 3 lượt theo LAB §8), chạy leaderboard và đối chiếu engine, opt, set, team giữa dòng leaderboard tốt nhất, race JSON tương ứng và submission/race-config.json. Chỉ thay số liệu tập dượt bằng số race thực tế khi có đủ bằng chứng; chưa được đánh dấu D đạt.

1. Conc=4 đạt 1251,6 QPS, conc=16 p99=42,92 ms (`ramp.csv:4,6`), cần giảm chi phí truy vấn.
2. ef20 đạt 1443,2 QPS/recall 0,9035 so với ef40 1144,4/0,9542 (`sweep.csv:3–4`), đổi recall lấy dư địa xử lý ghi; recall sát ngưỡng.
3. ef20 trên PaySim đạt catch 0,8765, p99 5,164 ms (`fraud.csv:5`), cần theo dõi catch khi tối ưu.
4. Exact-btree ở chi nhánh 1,04% đạt fill=1, p99=4,836 ms (`branch.csv:12`), hỗ trợ lựa chọn đường theo quy mô.
5. Qdrant int8 dùng RAM 548,2 MB tại ef=32 (`results/sweep.csv:19`), nhưng cả 5 điểm có errors=8 (`results/sweep.csv:18–22`), chưa xác định nguyên nhân; chưa đủ căn cứ chọn thay PostgreSQL.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Lựa chọn: pgvector trong PostgreSQL sẵn có, kết hợp HNSW và exact-btree; chưa phê duyệt production.**

1. **Số đo:** Cohere, HNSW ef20, 8 client: p99 15,89 ms, QPS 1443,2, recall 0,9035 (`results/sweep.csv:3`). PaySim, HNSW m16/ef20, 1 client: catch 87,65% (`results/fraud.csv:5`). Bộ dữ liệu chi nhánh, exact-btree riêng, 1 client: fill=1 ở chi nhánh 1,04% (`results/branch.csv:12`); chưa xác nhận hiệu năng exact-btree dưới RLS. RLS-iterative tại cùng chi nhánh có fill=1 nhưng recall=0,8967 và p99=32,584 ms (`results/branch.csv:14`). Các số này không phải kết quả của cùng một workload tích hợp. Churn ef40 không đạt SLO; chưa có race chính thức.
2. **Cô lập:** FORCE RLS, role thường, SET LOCAL, fail-closed. Branch test không có dòng lạ (`branch.csv:2–22`), nhưng leak test chưa có; phải kiểm pool, view, definer, BYPASSRLS và đo lại exact dưới RLS.
3. **Dữ liệu nhạy cảm và xóa:** Theo tài liệu pháp lý của lab, NĐ 356/2025 Điều 4 khoản 1 điểm k và khoản 2; Luật 91/2025 Điều 4 khoản 1 điểm d, Điều 14 khoản 1–3,5 và Điều 19 khoản 1 điểm b; NĐ 356 Điều 5 khoản 4 quy định phản hồi 2 ngày làm việc, thực hiện thông thường 20 ngày. Dùng lineage theo customer_id để xóa mọi vector; erasure lag p99 38,373 s, ghost=0 (churn JSON: writes.erasure_lag, ghost_hits), nhưng chưa chứng minh hoàn tất mọi yêu cầu. VACUUM 53,9 s, dead rows 620→0, table/index không giảm kích thước (churn JSON: maintenance, stats_after, stats_after_maintenance). VACUUM và Qdrant optimizer không bảo đảm xóa an toàn khỏi WAL, snapshot, backup. Hồ sơ có căn cứ giữ theo Điều 14 khoản 2 và Điều 19 phải cô lập, thông báo khi không thể xóa; loại vector khỏi index nghiệp vụ nếu không còn căn cứ xử lý. Không mặc định embedding là dữ liệu ẩn danh.
4. **TT 09/2020:** đề xuất tối thiểu cấp 3 theo Điều 5 khoản 4 điểm c; xem cấp cao hơn nếu đủ điều kiện. Xếp vector là thông tin cá nhân và hạn chế tiếp cận (Điều 4, Điều 8 khoản 3), mã hóa khi lưu/truyền. Sao lưu tự động và thử khôi phục theo Điều 22, log tập trung theo Điều 26, tài khoản dịch vụ có người chịu trách nhiệm, quyền tối thiểu theo Điều 28,30. Thêm Qdrant phải bổ sung đánh giá cấp độ, backup, audit, phân quyền, giám sát và kiểm thử an toàn theo Điều 37,41,42. Căn cứ pháp lý lấy từ `docs/LEGAL_NOTES.md`, chưa đối chiếu độc lập bản chính thức và sửa đổi hiện hành.
5. **Rollback:** feature flag quay lại index/đường chấm điểm cũ đã nghiệm thu; duy trì dữ liệu tương thích, không phục hồi vector đã xóa. Thời gian chưa đo, cần diễn tập và xác nhận trước production.
6. **Giới hạn:** PaySim mô phỏng, Cohere là proxy văn bản, closed-loop đánh giá thấp tail latency, tập nhỏ nằm trong RAM; thiếu leak, race và kiểm chứng mở rộng thực tế.

## Ghi chú dùng AI

Codex hỗ trợ thiết lập môi trường lab, xử lý kết nối PostgreSQL và chạy benchmark trực tiếp trên máy học viên (theo thông tin học viên cung cấp). Cấu hình máy được kiểm tra từ Windows và Docker. ChatGPT hỗ trợ đọc CSV/JSON trên GitHub, tính toán, diễn giải và soạn báo cáo; không trực tiếp chạy benchmark trên máy học viên. Các số đo được đối chiếu với dữ liệu repository; các ước lượng được đánh dấu. Học viên cần tự kiểm lại phép tính, mã team, kết quả leak/race và căn cứ pháp lý trước khi nộp. Chưa xác nhận giới hạn 3–5 trang khi in Markdown; hình được liên kết tương đối theo cấu trúc submission/REPORT.md của repository.
