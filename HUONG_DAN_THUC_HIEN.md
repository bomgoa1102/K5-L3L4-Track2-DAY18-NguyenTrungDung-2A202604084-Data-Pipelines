# Hướng dẫn thực hiện Lab 18 — Data Pipelines

Tài liệu này tổng hợp các bước làm bài cá nhân từ những file Markdown trong repo. Đọc thêm [hướng dẫn chi tiết](docs/student_guide.md), [quy định](docs/RULES.md), [thang điểm](docs/RUBRIC.md) và [cách nộp](docs/SUBMISSION.md) khi cần đối chiếu. Nếu coach hoặc LMS có thông báo riêng, làm theo thông báo đó.

## 1. Mục tiêu và sản phẩm

Hoàn thiện pipeline mô phỏng CDC, transactional outbox và consumer crash/replay trên dữ liệu LogiX-VN. Bài gồm năm milestone M1–M5; trọng tâm là chứng minh kết quả sau replay bằng số dòng, tổng COD và SHA-256.

Các sản phẩm cần nộp:

| File | Yêu cầu |
|---|---|
| `lab/src/template.py` | Tự hoàn thiện các TODO, giữ tên và chữ ký hàm được cấp. |
| `report/individual/MSSV_HoTen.md` | Đổi tên mẫu theo MSSV và họ tên của bạn; tự viết báo cáo, dẫn code và log thực tế. |
| `lab/results/pytest-core.txt` | Log chạy autograder M1–M5. |
| `lab/results/pytest-edge.txt` | Log kiểm tra tình huống biên và FROZEN. |

Mẫu báo cáo hiện có tại [report/individual/MSSV_HoTen.md](report/individual/MSSV_HoTen.md); thay `MSSV_HoTen` bằng thông tin thực tế. Không dùng AI viết thay báo cáo hoặc tạo kết quả kiểm thử.

## 2. Các file cần đọc và phạm vi chỉnh sửa

- [lab/src/template.py](lab/src/template.py): file code cần hoàn thiện; đọc docstring và contract của từng hàm trước khi sửa.
- [lab/src/pipeline_engine.py](lab/src/pipeline_engine.py): engine mô phỏng được cấp để đọc và sử dụng, không chỉnh sửa.
- [lab/raw-data/](lab/raw-data/): dữ liệu seed, sự kiện CDC và các phiên bản schema được cấp; không chỉnh sửa.
- [docs/CHECKPOINTS.md](docs/CHECKPOINTS.md), [docs/exercises.md](docs/exercises.md) và [docs/student_guide.md](docs/student_guide.md): mục tiêu, các bước và lệnh kiểm tra từng milestone.
- [lab/tests/](lab/tests/) và [lab/config/FROZEN.sha256](lab/config/FROZEN.sha256): test và danh sách file khóa; không sửa test, manifest hoặc file khóa.
- [docs/guide/index.html](docs/guide/index.html): hướng dẫn offline; mở file trên máy và giữ các tài nguyên trong cùng thư mục.

Chỉ sửa code bài làm trong `lab/src/template.py`; tạo hoặc cập nhật báo cáo cá nhân và log kết quả theo yêu cầu. Không sửa engine, dữ liệu, test hoặc checksum để thay đổi kết quả chấm. Khi FROZEN báo lỗi, khôi phục file từ bản đề và liên hệ TA nếu cần.

## 3. Chuẩn bị môi trường

Cần Python 3.10 trở lên và một bản clone đầy đủ của repo. Core chạy cục bộ, không cần Docker, cloud hay API key. Mở terminal tại thư mục gốc của repo:

```bash
python -m venv .venv
```

Kích hoạt môi trường: Linux/macOS dùng `source .venv/bin/activate`; Git Bash trên Windows dùng `source .venv/Scripts/activate`; PowerShell dùng `.venv\Scripts\Activate.ps1`. Nếu PowerShell chặn activation, dùng `.venv\Scripts\python.exe` thay cho `python` trong các lệnh sau.

```bash
python -m pip install -r lab/config/requirements.txt
python lab/tools/check_frozen.py
python lab/src/template.py
python lab/tools/test_lab.py lab/tests/autograder -q
```

Kiểm tra FROZEN báo OK và chương trình starter chạy không crash. Các test chức năng ban đầu có thể thất bại vì TODO chưa hoàn thành; smoke chạy được không có nghĩa là bài đã đúng. Cài dependency cần Internet; sau đó core chạy cục bộ.

## 4. Thực hiện M1–M5

Thực hiện từng milestone trong `lab/src/template.py`, chạy test tương ứng và ghi lại kết quả thật. Hướng dẫn chi tiết từng API có trong [student_guide.md](docs/student_guide.md).

### M1 — Delete Visibility (15 điểm)

1. Hoàn thiện `run_delete_visibility_drill`: nạp seed, cập nhật trạng thái và xóa vận đơn.
2. So sánh snapshot batch với lịch sử CDC; xử lý tombstone có `value=None` trước khi đọc payload.
3. Chạy `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q`.
4. Kiểm tra batch không thấy `LX-DEL-001` và trạng thái `DELIVERY_FAILED`; CDC thể hiện các trạng thái trung gian, delete và tombstone.

### M2 — Transactional Outbox (20 điểm)

1. Hoàn thiện `write_order_and_outbox_atomic` để ghi vận đơn và outbox trong cùng transaction.
2. Tiêm lỗi giữa hai lần ghi và kiểm tra cả hai thay đổi đều rollback.
3. Hoàn thiện `route_outbox_event`: kiểm tra topic, key theo `aggregateid`, payload và headers.
4. Chạy `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q`; đối chiếu cả trường hợp thành công và lỗi.

### M3 — Crash-and-Replay Proof (35 điểm)

1. Hoàn thiện `consume_batch_with_sink`: xử lý sự kiện và tombstone, ghi vào sink trước khi commit offset; khi crash trước commit, các thông điệp chưa commit phải có thể được đọc lại.
2. Hoàn thiện `run_crash_and_replay_proof` với bốn lượt độc lập: merge không crash, merge có replay, append không crash và append có replay.
3. So sánh số dòng, tổng COD và SHA-256; phân biệt số dòng append vốn lưu lịch sử với số dòng tăng thêm do replay.
4. Chạy `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q`. Với dữ liệu đề và crash sau bốn thông điệp, merge replay khớp golden: 5 dòng, 2.650.000 đồng và cùng SHA-256; append tăng từ 12 lên 16 dòng.

### M4 — Replication Slot Hygiene (15 điểm)

1. Hoàn thiện `run_slot_hygiene_drill`: tạm dừng connector, tạo tải ghi và đo slot lag.
2. Cho connector hoạt động trở lại, phát heartbeat và đo lag; sau đó drop slot, reclaim WAL và đo WAL còn giữ.
3. Chạy `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q`. Theo cấu hình bài, lag vượt 32.768 byte; lag sau heartbeat và retained WAL sau drop/reclaim về 0.

### M5 — Schema Evolution BACKWARD (15 điểm)

1. Hoàn thiện `check_schema_evolution_backward` theo các quy tắc giản lược của registry trong bài.
2. Kiểm tra schema mới thêm trường có default được chấp nhận; trường bắt buộc mới không có default và thay đổi type bị từ chối.
3. Đảm bảo version chỉ tăng khi schema được chấp nhận; kết quả từ chối nêu lý do và trường liên quan.
4. Chạy `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q`; v1 và v2 được chấp nhận, v3 và v4 bị từ chối.

Các con số trên là kỳ vọng của đề, không thay thế kết quả chạy thực tế. Registry, WAL, Kafka và slot trong bài là mô phỏng, không đại diện đầy đủ cho môi trường production. Docker/dbt tại [docs/references/](docs/references/) là phần tham khảo tùy chọn, không có điểm cộng riêng.

## 5. Lưu log và viết báo cáo

Sau khi hoàn thiện code, kiểm tra FROZEN rồi lưu log. Với Bash:

```bash
python lab/tools/check_frozen.py
set -o pipefail
python lab/tools/test_lab.py lab/tests/autograder -q 2>&1 | tee lab/results/pytest-core.txt
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q 2>&1 | tee lab/results/pytest-edge.txt
```

Với PowerShell:

```powershell
python lab/tools/check_frozen.py
python lab/tools/test_lab.py lab/tests/autograder -q 2>&1 | Tee-Object -FilePath lab/results/pytest-core.txt
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q 2>&1 | Tee-Object -FilePath lab/results/pytest-edge.txt
```

Đọc summary và lỗi của từng lần chạy; log chỉ có test bị deselect không chứng minh milestone đã đạt. Không chỉnh tay log hoặc bịa kết quả. Nếu sửa code sau khi chạy, chạy lại và cập nhật bằng chứng tương ứng.

Tự hoàn thiện báo cáo theo mẫu: thông tin cá nhân và commit nộp; cách làm; kết quả, lệnh và đường dẫn bằng chứng cho M1–M5; quyết định kỹ thuật; khó khăn; tự đánh giá; công cụ AI và cách tự kiểm chứng; tài liệu tham khảo. Với M3, trình bày đủ bốn lượt đối chứng. Ghi rõ phần chưa đạt và giới hạn mô phỏng.

## 6. Kiểm tra và nộp

1. Đối chiếu [rubric](docs/RUBRIC.md): bài đạt từ 75/100 điểm chính và M3 phải đạt đủ hai tiêu chí crash/replay; test xanh không tự quy đổi thành điểm.
2. Kiểm tra FROZEN OK, code đúng file, báo cáo đúng tên và log khớp code/commit. Không đưa secret, môi trường ảo, cache hay dữ liệu nhạy cảm vào repo.
3. Commit theo milestone và push lên repo cá nhân/GitHub Classroom. Tên repo theo mẫu `K5-L3L4-Track2-DAY18-HoVaTen-MSSV-Data-Pipelines`, dùng tên không dấu và không có khoảng trắng.
4. Tự nộp link repo trên LMS bằng tài khoản cá nhân. Theo đề, hạn mặc định là **23:59 GMT+7 ngày 02/12/2026**; thông báo riêng của coach/LMS được ưu tiên. Chuẩn bị giải thích code và kết quả khi được kiểm tra.
