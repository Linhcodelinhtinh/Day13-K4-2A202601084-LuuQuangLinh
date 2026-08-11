# Runbook Xử lý Sự cố & Cảnh báo (Alert Runbook)

Tài liệu hướng dẫn quy chuẩn cho Đội ngũ On-Call Engineer và Team Lead khi nhận được tín hiệu cảnh báo từ hệ thống giám sát AI Observability.
Các Alert rules tuân thủ nguyên tắc **Symptom-based Alerting** (dựa trên triệu chứng người dùng thấy và SLO cam kết).

---

## Alert 1: `high_latency_p95`

- **Tên**: `high_latency_p95`
- **Severity**: `warning`
- **SLI/SLO liên quan**: P95 Response Latency (`latency_p95_ms` ≤ 3000ms, Target: 99.5% requests)
- **Điều kiện và thời gian duy trì**: `latency_p95 > 3000ms` kéo dài liên tục trong **5 phút**.
- **Ảnh hưởng tới người dùng**: Người dùng gặp hiện tượng phản hồi rất chậm khi tương tác với chatbot, UI bị treo đơ hoặc timeout ở phía client interface.
- **Ba bước kiểm tra đầu tiên**:
  1. **Kiểm tra Waterfall Trace trên Langfuse**: Lọc các trace gần nhất có latency cao, xem thời gian tiêu tốn tập trung ở sub-span `retrieve` (Vector DB / RAG) hay sub-span `generate` (LLM API).
  2. **Tra cứu Logs**: Truy vấn `data/logs.jsonl` lọc event `response_sent` có `latency_ms > 3000` để lấy `correlation_id`, `user_id_hash`, và `feature`.
  3. **Kiểm tra Incident State & Hạ tầng**: Rà soát tài nguyên máy chủ (CPU, Memory, Network I/O) và kiểm tra cờ `rag_slow` hoặc nghẽn mạng tới LLM provider.
- **Mitigation tạm thời**: 
  - Kích hoạt chế độ cached responses cho các câu hỏi phổ biến.
  - Giảm bớt số lượng tài liệu retrieve (`top_k` RAG context) để tăng tốc độ xử lý.
- **Owner**: `on-call-engineer`

---

## Alert 2: `elevated_error_rate`

- **Tên**: `elevated_error_rate`
- **Severity**: `critical`
- **SLI/SLO liên quan**: Error Rate Percentage (`error_rate_pct` ≤ 2.0%, Target: 99.0% uptime)
- **Điều kiện và thời gian duy trì**: `error_rate_pct > 5.0%` kéo dài liên tục trong **3 phút**.
- **Ảnh hưởng tới người dùng**: Người dùng liên tục nhận thông báo lỗi HTTP 500/503 hoặc không nhận được câu trả lời từ hệ thống AI (gây gián đoạn dịch vụ nghiêm trọng).
- **Ba bước kiểm tra đầu tiên**:
  1. **Kiểm tra Endpoint `/metrics` & Error Breakdown**: Truy vấn `/metrics` để xem loại lỗi phổ biến đang tăng đột biến (ví dụ: `Vector store timeout`, `Rate limit exeeded`, `Schema validation error`).
  2. **Tra cứu Log Lỗi (`request_failed`)**: Mở `data/logs.jsonl` xem các dòng log có `event == "request_failed"` để trích xuất `error_type` và `correlation_id` cụ thể.
  3. **Kiểm tra Trạng thái Kết nối & Deploy**: Kiểm tra tính khả dụng của upstream LLM API key, kết nối Vector database và các bản release code/prompt mới nhất.
- **Mitigation tạm thời**:
  - Bật chế độ Fallback Answer (trả về câu trả lời mặc định an toàn thay vì bắn exception).
  - Rollback bản release code hoặc prompt version gần nhất về phiên bản stable.
- **Owner**: `on-call-engineer`

---

## Alert 3: `cost_budget_exceeded`

- **Tên**: `cost_budget_exceeded`
- **Severity**: `warning`
- **SLI/SLO liên quan**: Daily Cumulative Cost (`daily_cost_usd` ≤ $2.50 USD / ngày)
- **Điều kiện và thời gian duy trì**: `daily_cost_usd > 2.5` (Tổng chi phí tiêu thụ tích lũy trong ngày vượt ngưỡng ngân sách $2.50).
- **Ảnh hưởng tới người dùng**: Chưa ảnh hưởng trực tiếp ngay lập tức đến trải nghiệm người dùng, nhưng nguy cơ làm cạn kiệt ngân sách dự án, dẫn tới việc bị khóa API Key và ngừng phục vụ toàn bộ ứng dụng.
- **Ba bước kiểm tra đầu tiên**:
  1. **Phân tích Token Usage trên Dashboard**: Kiểm tra panel `tokens` (input/output) xem tổng số token tăng đột biến do prompt quá dài hay do output generation quá nhiều.
  2. **Lọc Trace Chi phí Cao trên Langfuse**: Sắp xếp các trace trong ngày theo `cost_usd` giảm dần để xác định các session/request tiêu tốn tài chính bất thường (ví dụ do incident `cost_spike`).
  3. **Rà soát Abuse / Spam Activity**: Kiểm tra `user_id_hash` và IP/session để phát hiện hành vi tấn công crawler hoặc vòng lặp vô tận từ phía client.
- **Mitigation tạm thời**:
  - Cấu hình giới hạn cứng `max_tokens` cho câu trả lời của LLM.
  - Áp dụng Rate Limiting theo `user_id` hoặc IP để ngăn chặn request spam.
- **Owner**: `team-lead`

