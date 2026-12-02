# Báo cáo cá nhân — Lab 18

## 1. Thông tin

- Họ và tên: Nguyễn Trung Dũng
- MSSV: 2A202604084
- Lớp: L3B
- Repo bài nộp: https://github.com/bomgoa1102/K5-L3L4-Track2-DAY18-NguyenTrungDung-2A202604084-Data-Pipelines
- Commit được nộp: 0acd42ff2a199ae9f98aaf9f682db7f86ac5324f
- Python, hệ điều hành và phiên bản dependency thực tế:
    Python: 3.12.3
    Hệ điều hành: Ubuntu 24.04.5 LTS
    Dependency chính: pytest 8.4.2

## 2. Tóm tắt cách làm

Bài thực hành sử dụng engine mô phỏng cục bộ để tìm hiểu CDC, transactional outbox, crash/replay, replication slot và schema evolution.

- **M1 — Delete Visibility:** Nạp dữ liệu vận đơn ban đầu, tạo replication slot, cập nhật trạng thái một vận đơn và xóa một vận đơn khác. Sau đó so sánh kết quả đọc batch với các sự kiện CDC để kiểm tra trạng thái trung gian, sự kiện xóa và tombstone.
- **M2 — Transactional Outbox:** Ghi vận đơn và sự kiện outbox trong cùng một transaction; mô phỏng lỗi giữa hai lần ghi để kiểm tra rollback. Sự kiện outbox được định tuyến tới topic mô phỏng, sử dụng mã vận đơn làm key.
- **M3 — Crash and Replay:** Xây dựng consumer ghi sự kiện vào sink trước khi commit offset. Mô phỏng crash và đọc lại dữ liệu, sau đó so sánh bốn trường hợp: merge không crash, merge có replay, append không crash và append có replay bằng số dòng, tổng COD và SHA-256.
- **M4 — Replication Slot Hygiene:** Tạm dừng connector, tạo tải ghi để quan sát WAL bị giữ lại, sau đó kiểm tra lag sau heartbeat và lượng WAL còn giữ sau khi drop slot và reclaim.
- **M5 — Schema Evolution:** So sánh schema mới với schema gần nhất theo các quy tắc BACKWARD giản lược của bài; chỉ đăng ký schema khi các thay đổi được chấp nhận.

Engine sử dụng SQLite và các thành phần mô phỏng Kafka, WAL, replication slot và schema registry; kết quả không chứng minh việc vận hành các hệ thống production thực tế.

## 3. Kết quả và bằng chứng

Dẫn đến code `../../lab/src/template.py` và log đã tạo trong `../../lab/results`. Không thay hướng dẫn bằng số mẫu của đề nếu chưa chạy ra kết quả đó.

### M1 — Delete Visibility

Batch không còn thấy vận đơn đã xóa LX-DEL-001 và không thấy trạng thái trung gian DELIVERY_FAILED. CDC ghi nhận một sự kiện delete và một tombstone cho vận đơn đã xóa.

Với LX-HOP-001, các trạng thái ghi nhận được trong CDC là:

CREATED → IN_TRANSIT → DELIVERY_FAILED → COD_COLLECTED

Điều này cho thấy batch trong bài chỉ trả về trạng thái hiện tại, còn CDC giữ được lịch sử thay đổi được ghi trong WAL mô phỏng.

### M2 — Transactional Outbox

Khi transaction thành công, database có một vận đơn và một sự kiện outbox. Khi mô phỏng lỗi sau khi ghi vận đơn nhưng trước khi ghi outbox, transaction rollback và cả hai bảng đều không có dòng mới.

Các test cũng kiểm tra việc định tuyến sự kiện đến topic, đặt key theo mã vận đơn và gắn headers.

### M3 — Crash-and-Replay Proof

Kết quả chạy với crash sau bốn thông điệp:

| Trường hợp | Số dòng | Tổng COD |
|---|---:|---:|
| Merge không crash | 5 | 2.650.000 đồng |
| Merge có crash/replay | 5 | 2.650.000 đồng |
| Append không crash | 12 | 7.850.000 đồng |
| Append có crash/replay | 16 | 10.900.000 đồng |

Hai lượt merge có cùng SHA-256:

f5f296713454475e004e49ab7498628792136ceb80a7d33386b326610398fa56

Kết quả merge sau replay khớp với lượt không crash. Với append, replay làm tăng thêm 4 dòng so với append không crash. Lượt append không crash đã có nhiều dòng hơn merge vì lưu các lần cập nhật; do đó cần dùng lượt append không crash làm đối chứng khi đánh giá ảnh hưởng riêng của replay.

### M4 — Replication Slot Hygiene

Khi connector bị tạm dừng và nguồn tiếp tục tạo dữ liệu, lag đo được là 50.918 byte, vượt ngưỡng cảnh báo 32.768 byte. Sau khi connector hoạt động lại và phát heartbeat, lag giảm về 0. Sau khi drop slot và reclaim WAL, lượng WAL còn giữ cũng là 0 byte.

### M5 — Schema Evolution BACKWARD

Theo các quy tắc BACKWARD giản lược trong bài, schema v1 và v2 được chấp nhận. Schema v3 bị từ chối vì thêm trường bắt buộc customs_clearance_code không có default; schema v4 bị từ chối vì thay đổi kiểu của trường cod_amount_vnd. Schema bị từ chối không được đăng ký thành version mới.

### Tham khảo Docker/dbt (tùy chọn, không cộng điểm)

- Autograder: 10 test đạt — lab/results/pytest-core.txt.
- Kiểm tra biên và FROZEN: 18 test đạt — lab/results/pytest-edge.txt.
- Kiểm tra file khóa riêng: 17/17 file khớp.

## 4. Quyết định kỹ thuật

Với bài này, em chọn quyết định ở M3: dùng merge/upsert cho sink.

Khi consumer xử lý một sự kiện rồi crash trước khi commit offset, sự kiện đó có thể được đọc lại. Nếu dùng append, mỗi lần đọc lại có thể thêm một dòng mới. Còn merge trong bài dùng shipment_id để cập nhật dòng tương ứng, kết hợp kiểm tra LSN để tránh sự kiện cũ ghi đè trạng thái mới.

Đánh đổi là merge cần quản lý khóa và thứ tự phiên bản; nó phù hợp để giữ trạng thái mới nhất, còn append phù hợp hơn nếu mục đích là giữ lịch sử các lần thay đổi. Đây là hành vi của engine mô phỏng trong bài, không đủ để kết luận mọi pipeline production tự động an toàn khi replay.

## 5. Khó khăn và cách xử lý

- Khó khăn: Chưa quen với codebase và các class được cung cấp, nên mất thời gian tìm luồng chạy và cách sử dụng SourceDatabase, replication slot và Kafka mô phỏng.

- Cách xử lý: Đọc template.py, pipeline_engine.py và student_guide.md; dùng AI để giải thích khái niệm, tìm API và hỗ trợ hoàn thiện code; sau đó chạy smoke test và pytest để kiểm tra kết quả.

## 6. Tự đánh giá và sử dụng AI

- Tự đánh giá: Bài làm đã chạy đạt 10 test autograder và 18 test kiểm tra biên/FROZEN. Em đã đọc code, xem xét và quyết định giữ hoặc sửa các phần được hỗ trợ; em vẫn cần tìm hiểu thêm để giải thích đầy đủ luồng hoạt động.

- Sử dụng AI: Em dùng ChatGPT để giải thích khái niệm, tìm hiểu luồng code và API trong repo và gợi ý nội dung báo cáo. AI đã chạy kiểm thử và cung cấp kết quả; em đọc lại kết quả và xem xét các thay đổi.

## 7. Tài liệu tham khảo

Trong quá trình làm bài, bạn đã tham khảo tài liệu và code có sẵn trong repo:

- docs/student_guide.md: hướng dẫn các bước thực hiện từng milestone.
- docs/exercises.md, docs/CHECKPOINTS.md: yêu cầu và tiêu chí hoàn thành.
- docs/RULES.md, docs/RUBRIC.md, docs/SUBMISSION.md: quy định, thang điểm và cách nộp.
- lab/src/pipeline_engine.py và lab/src/template.py: API mô phỏng và yêu cầu triển khai.

Ngoài ra, bạn đã dùng ChatGPT để giải thích khái niệm, tìm hiểu code và sử dụng google để tìm hiểu kỹ thuật thường dùng.