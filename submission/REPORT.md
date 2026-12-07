# Báo cáo Lab 21 · Tra giao dịch tương tự trong luồng phê duyệt thẻ

**Họ tên:** Lê Thành Đạt · **Mã học viên (`--team`):** 2A202603579

**Máy đo** Intel Core i7-10750H @ 2,60 GHz, 6 lõi vật lý / 12 luồng, RAM 7,9 GiB, Windows 10 Pro build 19045, Python 3.13.11. Dùng [compose.yaml](../compose.yaml) mặc định, ghim 4 CPU logic cho mỗi DB.

## Phần A · Ngân sách SLO

**A1.** Phân bổ giả định cho ngân sách đầu cuối 100 ms.

| Bước | Ngân sách (ms) | Căn cứ |
|---|---:|---|
| Nhận và xác thực yêu cầu | 15 | Mạng, giải mã yêu cầu và xác thực |
| Lấy đặc trưng | 15 | Truy xuất dữ liệu và chuẩn bị đầu vào |
| Luật và mô hình rủi ro | 25 | Tính điểm và áp quy tắc phê duyệt |
| Tra vector | 25 | Ngân sách p99 của bước tìm hàng xóm |
| Ghi quyết định và phản hồi | 10 | Ghi sự kiện và trả kết quả |
| Dự phòng | 10 | Dao động mạng, CPU và hàng đợi |
| **Tổng** | **100** | |

p99 theo dõi mức mà khoảng 99% truy vấn hoàn tất trong thời hạn. Độ trễ trung bình có thể thấp trong khi một số giao dịch chậm vượt ngân sách. Bảng dùng để phân bổ mục tiêu cho từng bước. Cần đo p99 của cả luồng để xác nhận ngân sách đầu cuối. [Đề bài Phần A](../docs/LAB.md#5-phần-a-ngân-sách-slo-15-điểm-20-phút)

**A2.** Exact search trên 70.119 giao dịch PaySim đạt **p50 13,619 ms** và **p99 24,016 ms** với một client, còn dư gần 1 ms so với mục tiêu 25 ms. Exact đáp ứng phép đo này. Giả sử p99 tăng tuyến tính với số hàng trên cùng máy, mốc 25 ms rơi vào khoảng **73.000 hàng** (`70.119 × 25 / 24,016`). Tôi dùng đây làm điểm bắt đầu đo thêm kích thước và tải đồng thời trước khi quyết định chuyển sang ANN. [Dòng `index=none`](../results/fraud.csv)

**A3.** Đầu gối ở khoảng **8 client**. Từ 4 lên 8 client, QPS tăng từ 1.612,4 lên 1.925,3. Từ 8 lên 16, QPS giảm còn 1.797,5 và p99 tăng từ 9,91 lên 23,24 ms. Tại 32 client, p99 lên 51,86 ms. Kiểm định luật Little ở 8 client cho `1.925,3 × 4,15 / 1.000 ≈ 7,99`, xấp xỉ số client. Với 2.000 TPS, một lần tra cho mỗi giao dịch và tải chia đều, ước tính **2 replica** theo `⌈2.000 / 1.925,3⌉ = 2`. Đây là ước lượng từ tải chỉ đọc trên Cohere. [Ramp có `errors=0`](../results/ramp.csv) · [Biểu đồ ramp](../results/ramp.png)

## Phần B · Index và đánh đổi

**B1.** Các điểm đo với 8 client, lấy tham số tìm kiếm nhỏ nhất đã thử đạt recall ≥ 0,90 cho từng cấu hình.

| Engine | `--opt` | Build (s) | Dung lượng (MB) | RAM (MB) | `--set` | Recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | Mặc định | 152,3 | 371,1 | 875,7 | `ef_search=20` | 0,9035 | 2.611,5 |
| `pg-vchordrq` | Mặc định | 31,3 | 394,5 | 898,1 | `probes=10` | 0,9059 | 1.481,0 |
| `qd-int8` | Mặc định | 20,4 | 755,0 | 497,5 | `ef=32` | 0,9047 | 1.980,8 (8 lỗi) |
| `pg-halfvec` | Mặc định | 103,0 | 185,6 | 1.002,0 | `ef_search=30` | 0,9362 | 2.576,5 |
| `pg-halfvec` | `m=16,ef_construction=32` | 41,5 | 185,6 | 721,0 | `ef_search=30` | 0,9227 | 2.608,4 |

VectorChord build nhanh hơn khoảng **4,87 lần**. Ở mức recall gần nhau, dòng VectorChord có QPS thấp hơn và p99 **16,52 ms**, so với **7,45 ms** ở dòng HNSW. Khi đánh giá khoảng cách này, tôi tính đến độ dao động ở B2. Halfvec giảm dung lượng index khoảng **50%** nhờ lưu phần vector ở dạng float16, giúp giảm lượng dữ liệu phải đọc khi tìm kiếm. Dung lượng Qdrant trong bảng là dung lượng collection. Dung lượng PostgreSQL là dung lượng index, còn RAM là mức sử dụng của container tại thời điểm đo.

Qdrant tính recall bằng lượt đo tuần tự riêng. Cả bảy dòng tải Qdrant đều ghi **8 lỗi**. Phép chẩn đoán Qdrant tái hiện lỗi client sẵn sàng sau khi cửa sổ đo bắt đầu. Lần đo lại `ef=32` lúc **23:27:26** có recall **0,9056**, QPS **1.877,8** và p99 **7,13 ms**, cùng **8 lỗi**. Tôi ghi QPS và p99 để mô tả lượt có lỗi. So sánh throughput cần một lượt Qdrant có đủ client sẵn sàng đúng giờ. [Số liệu sweep](../results/sweep.csv) · [Biểu đồ Pareto](../results/pareto.png)

**B2.** Ba lần lặp `pg-hnsw` với `ef_search=20` cho **1.518,8 / 2.580,6 / 2.511,1 QPS** và recall **0,9035** ở cả ba lần. Độ rộng dao động là **1.061,8 QPS**. Tôi dùng đây làm mốc thực nghiệm và sẽ lặp cả hai cấu hình trước khi kết luận về chênh lệch cùng cỡ. [Ba dòng từ 16:48:51 đến 16:49:20](../results/sweep.csv)

**B3.** Các dòng đại diện của PaySim. Hai dòng HNSW dưới đây lấy từ lần build đầu của mỗi cấu hình.

| Index | Tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | `index=none` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 24,016 |
| HNSW | `m=16, ef_search=5` | 0,4879 | 0,5006 | 0,8776 | 0,9675 | 1,490 |
| HNSW | `m=4, ef_search=40` | 0,7394 | 1,0000 | 0,7912 | 0,9380 | 1,548 |
| IVFFlat | `lists=265, probes=1` | 0,8815 | 0,9994 | 0,8889 | 0,9783 | 1,387 |
| IVFFlat | `lists=265, probes=4` | 0,9986 | 1,0000 | 0,8913 | 0,9796 | 1,654 |

- **B3a.** Ở `ef_search=5`, phạm vi tìm ứng viên hẹp nên truy vấn `k=10` trả trung bình khoảng 5 hàng. Truy vấn vẫn hoàn tất. Khi vận hành, theo dõi `returned_count / k` và tỷ lệ truy vấn trả thiếu, theo từng nhóm truy vấn.
- **B3b.** So với exact, `m=16, ef_search=5` giảm **50,50–52,69 điểm phần trăm recall** và **0,20–3,07 điểm phần trăm catch** qua ba build. Với `m=4, ef_search=40`, mức giảm là **26,06–27,34** và **2,32–10,03 điểm phần trăm**. Điểm fraud đặt trọng số lớn hơn cho hàng xóm gần, nên thay một hàng xóm có ảnh hưởng lớn có thể đổi catch đáng kể. Hai cấu hình build thay cả `m` và `ef_construction`. Tôi sẽ theo dõi cả recall kỹ thuật và catch tại ngân sách báo động giả cố định.
- **B3c.** IVFFlat `probes=4` đo được p99 **1,654 ms** và catch **0,8913**, gần catch exact **0,8915**. Ngoại suy tuyến tính từ phép exact lên 100 triệu hàng cho khoảng **34 giây**. Con số này minh họa chi phí quét với giả định giữ nguyên kích thước vector và chi phí mỗi hàng.
- **B3d.** Tỷ lệ fraud ở tuần 0, 3 và 4 lần lượt là **0,225%**, **1,881%** và **2,815%**. Khi tỷ lệ nền và kiểu gian lận thay đổi, bộ nhớ cũ có thể kém đại diện. Theo dõi catch/FPR theo tuần và đưa ca đã xác nhận vào bộ nhớ theo SLO insert lag p99 **≤ 2 giây**.

Tỷ lệ theo tuần lấy từ trường `fraud_rate_by_week` trong `data/paysim/paysim-stats.json`, do `bank-prepare` tạo ở CP0. [CSV fraud, đối chiếu theo `build` và `setting`](../results/fraud.csv)

## Phần C · Lọc theo chi nhánh và RLS

Mỗi ô là **fill / recall / p99 ms**. Cả 21 dòng có `foreign_rows=0`.

| Chế độ | Chi nhánh 9,781% | Chi nhánh 1,036% | Chi nhánh 0,199% |
|---|---|---|---|
| `post-filter` | 0,388 / 0,3757 / 6,306 | 0,045 / 0,0447 / 1,268 | 1 / 1 / 2,397 |
| `iterative-strict` | 1 / 0,9283 / 2,597 | 1 / 0,9190 / 16,384 | 1 / 1 / 1,416 |
| `iterative-relaxed` | 1 / 0,9343 / 1,895 | 1 / 0,9547 / 7,089 | 1 / 1 / 1,843 |
| `exact-btree` | 1 / 1 / 27,390 | 1 / 1 / 5,292 | 1 / 1 / 2,396 |
| `rls` | 0,388 / 0,3757 / 5,136 | 0,045 / 0,0447 / 8,651 | 1 / 1 / 5,353 |
| `rls-iterative` | 1 / 0,9283 / 7,037 | 1 / 0,9190 / 17,989 | 1 / 1 / 5,761 |
| `qdrant` | 1 / 1 / 15,477 | 1 / 1 / 6,388 | 1 / 1 / 7,509 |

Ở hai chi nhánh lớn hơn, các chế độ PostgreSQL dùng HNSW, riêng `exact-btree` dùng bitmap btree rồi sắp xếp. Ở chi nhánh nhỏ nhất, mọi chế độ PostgreSQL dùng bitmap btree rồi sắp xếp. Đường tìm kiếm Qdrant được ghi ở C5. [CSV chi nhánh và cột `plan`](../results/branch.csv)

- **C1.** Với `ef_search=40`, dự tính lọc sau còn **3,91** và **0,41** hàng ở hai chi nhánh lớn hơn. Kết quả `post-filter` và `rls` lần lượt là **3,88** và **0,45** hàng trung bình trên 10. Ở chi nhánh nhỏ nhất, phép tính theo HNSW cho khoảng **0,08** hàng, còn planner thực tế dùng btree và trả đủ 10. Kiểm tra số hàng lạ giúp xác nhận cô lập. Kiểm tra fill và recall giúp phát hiện đường truy vấn hợp lệ nhưng trả kết quả gần như trống.
- **C2.** Btree lọc chi nhánh nhỏ trước rồi tính khoảng cách chính xác, đạt recall 1. Ở chi nhánh 9,781%, `exact-btree` có p99 **27,390 ms**. Tôi đề xuất exact với tập ứng viên nhỏ và iterative ANN với tập lớn hơn, rồi đo lại điểm chuyển đường với RLS bật.
- **C3.** Tại 1,036%, cả strict và relaxed có fill 1. Relaxed đạt p99 **7,089 ms** trong lượt này, strict **16,384 ms**. Strict giữ thứ tự khoảng cách khi quét. Relaxed cho phép thứ tự tạm lệch, nên materialize tập ứng viên và sắp xếp lại ở truy vấn ngoài.
- **C4.** Các phép thử cho hành vi đúng kỳ vọng của từng tình huống.

| Phép thử | Dòng thấy được | Dòng khác chi nhánh | Ý nghĩa |
|---|---:|---:|---|
| Analyst có ngữ cảnh đúng | 1.864 | 0 | Cô lập đúng |
| Analyst thiếu ngữ cảnh | 0 | 0 | Fail-closed |
| Pool giữ ngữ cảnh cũ | 17.605 | 17.605 | Ngữ cảnh bị giữ qua request |
| View dùng quyền owner | 180.000 | 178.136 | Vượt phạm vi người gọi |
| View `security_invoker` | 1.864 | 0 | Cô lập theo người gọi |
| Hàm `SECURITY DEFINER` | 10 | 8 | Top-k vượt phạm vi người gọi |
| Hàm `SECURITY INVOKER` | 2 | 0 | Cô lập đúng, cần kiểm fill riêng |
| Role ETL có `BYPASSRLS` | 180.000 | 178.136 | Quyền rộng cần cô lập và audit |

Bốn kiểm thử CI phòng vệ: (1) đặt ngữ cảnh theo transaction và kiểm pool tái sử dụng kết nối vẫn giữ đúng phạm vi từng request; (2) đặt view theo quyền người gọi và kiểm truy vấn từ role ứng dụng chỉ trả chi nhánh được phép; (3) dùng hàm theo quyền người gọi và kiểm top-k có `foreign_rows=0`; (4) tách role ETL và kiểm role ứng dụng thiếu quyền `BYPASSRLS` lẫn quyền chuyển sang ETL. [JSON tám tình huống](../results/leak-20261207-171636.json)

**C5.** Qdrant ghi exact qua payload index với **358** và **1.864** điểm khớp, dưới ngưỡng khoảng **2.560**. Ở nhánh **17.605** điểm, đường đo ghi filtered HNSW. Với ứng dụng, service tra cứu phải lấy `branch_id` từ danh tính đã xác thực, tự áp filter và từ chối yêu cầu thiếu ngữ cảnh. Cơ chế này thêm một lớp kiểm soát quyền, giám sát và kiểm thử cần duy trì. [Các dòng `mode=qdrant`](../results/branch.csv)

## Phần D · Cuộc đua giờ cao điểm

Lượt **23:08:42** ngày 07/12/2026 dùng `pg-halfvec`, `m=16,ef_construction=32` và `ef_search=30`. Kết quả **2.408,5 QPS**, **p99 17,38 ms**, **recall@10 0,9193**, **0 lỗi**, **0 ghost hit**, `slo_met=True`. `insert_lag_p99_s` là **1,754 s**, `erasure_lag_p99_s` là **1,788 s**, `write_ratio` hiển thị **99,6%**. Lượt đầu cùng tham số có insert lag **4,117 s** và trượt freshness. [Leaderboard](../results/leaderboard.csv) · [JSON lượt đạt](../results/race-2A202603579-pg-halfvec-20261207-230842.json)

1. HNSW float32 ở A3 có p99 **23,24 ms** tại 16 client chỉ đọc, nên cần thêm khoảng đệm khi chạy đồng thời đọc, ghi và xoá. [Ramp](../results/ramp.csv)
2. Halfvec giảm index từ **371,1 xuống 185,6 MB**. Build với `ef_construction=32` đo được **41,5 s**, so với **103,0 s** ở halfvec mặc định. [Sweep](../results/sweep.csv)
3. `ef_search=30` trên index đã chọn cho recall đọc **0,9227**. B2 cho thấy độ dao động QPS đến **1.061,8** giữa các lần chạy cùng điểm, nên tôi dùng `churn` để kiểm lại dưới tải hỗn hợp. [Sweep](../results/sweep.csv) · [Tập dượt](../results/churn-pg-halfvec-20261207-230444.json)
4. Ở B3, việc đổi từ exact sang HNSW `m=16, ef_search=5` trong build đầu làm recall giảm từ **1,0000 xuống 0,4879** và catch từ **0,8915 xuống 0,8776**. Tôi giữ cả chỉ số kỹ thuật lẫn chỉ số nghiệp vụ cho giai đoạn thử nghiệm. [Fraud](../results/fraud.csv)
5. Tại chi nhánh 1,036%, RLS thường có fill **0,045** và RLS iterative đạt **1,00**. Vì vậy cấu hình race phải đi cùng một phép đo có lọc và RLS trước khi thử nghiệm với luồng phục vụ. [Branch](../results/branch.csv)

## Phần E · Memo kiến trúc cho hội đồng rủi ro

**Đề xuất thử nghiệm có kiểm soát PostgreSQL hiện có với pgvector halfvec**, tận dụng RLS, sao lưu và audit hiện có.

1. **Hiệu năng.** Race đạt **2.408,5 QPS**, p99 **17,38 ms**, recall **0,9193**. RLS iterative có fill **1,00** ở chi nhánh 1,036%. Catch@1% **0,8869** là mốc tham chiếu PaySim từ HNSW `m=16, ef_search=40` ở build đầu. Cần bổ sung phép đo catch riêng cho cấu hình halfvec. [Race](../results/race-2A202603579-pg-halfvec-20261207-230842.json) · [Branch](../results/branch.csv) · [Fraud](../results/fraud.csv)
2. **Cô lập.** Dùng role ứng dụng ít quyền, RLS theo chi nhánh đã xác thực và ngữ cảnh theo transaction. Rà soát định kỳ quyền quản trị và ETL. Giữ bốn kiểm thử CI ở C4, theo dõi đồng thời số hàng lạ và fill. [Leak](../results/leak-20261207-171636.json)
3. **Xoá.** Xử lý vector liên kết khách hàng như dữ liệu giao dịch nhạy cảm (NĐ 356 Điều 4 khoản 1 điểm k). Dùng lineage `customer_id` để xoá khỏi bộ nhớ tra cứu và kiểm ghost. Erasure lag **1,788 s** đo thao tác kỹ thuật. Quy trình còn gồm xác thực yêu cầu, phản hồi trong **2 ngày làm việc** và thực hiện trong **20 ngày** theo Điều 5 khoản 4. Luật 91 Điều 4 khoản 1 điểm d, Điều 14 khoản 2, 3, 5 và Điều 19 là căn cứ cho quyền xoá, ngoại lệ, xoá an toàn và thông báo. VACUUM và optimizer thu hồi không gian. Cần xử lý cả replica và bản sao lưu. Hồ sơ có căn cứ giữ lại cần cách ly khỏi đường tra cứu. [Luật 91](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [NĐ 356](https://vanban.chinhphu.vn/?classid=0&docid=216387&pageid=27160)
4. **Vận hành.** Xét cấp độ 3 nếu áp dụng tiêu chí phục vụ 24/7 và không chấp nhận ngừng ngoài kế hoạch (TT 09 Điều 5 khoản 4 điểm c). Kiểm khoản 1 cho dịch vụ trực tuyến. Xếp vector liên kết giao dịch vào nhóm hạn chế tiếp cận và mã hoá khi lưu (Điều 4, 8). Với cấp độ 3, tự động sao lưu trong **24 giờ**, cất riêng vào ngày làm việc kế tiếp, thử phục hồi hằng năm (Điều 22). Lưu log tập trung **3 tháng** và sao lưu **1 năm** (Điều 26). Giao người phụ trách tài khoản dịch vụ, cấp ít quyền và kiểm soát quyền quản trị (Điều 28). Qdrant riêng cần các kiểm soát tương ứng. TT 50 đã bãi bỏ Điều 25 của TT 09. [TT 09](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-van-ban-goc.aspx?ItemID=144532) · [TT 50/2024](https://congbao.chinhphu.vn/tai-ve-van-ban-so-50-2024-tt-nhnn-43225-52827?format=pdf#page=24)
5. **Rollback.** Khi catch giảm hoặc p99 vượt 25 ms, dùng cờ tính năng quay về luồng chấm điểm trước đó, tiếp tục áp dụng quyền chi nhánh và các yêu cầu xoá. Đặt mục tiêu chuyển luồng **trong một phút**, sau đó diễn tập để đo thời gian thực tế.
6. **Giới hạn.** PaySim là mô phỏng, Cohere đại diện cho độ khó tìm vector, closed loop có thể che bớt đuôi độ trễ và 100.000 vector khác quy mô thật. Cần thử tải open loop và dữ liệu đại diện trước khi triển khai. [Phạm vi benchmark](../docs/LAB.md#9-phần-e-memo-kiến-trúc-cho-hội-đồng-rủi-ro-15-điểm)

## Ghi chú dùng AI

Tôi dùng **OpenAI Codex** để hiểu lệnh PowerShell, đọc log, đối chiếu kết quả, kiểm tra cấu hình nộp. Số đo lấy từ các lượt lab tôi chạy. Các điểm đối chiếu gồm dòng exact và ramp không lỗi ở A, ba lượt sweep lặp ở B, các dòng theo chi nhánh và JSON leak ở C, và dòng `slo_met=True` cùng JSON race ở D.
