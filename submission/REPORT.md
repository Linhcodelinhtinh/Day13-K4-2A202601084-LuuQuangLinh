# Báo cáo Day 13 Observability

## 1. Thông tin nhóm

- **Tên nhóm:** 5-=1AngryMen
- **Nhóm trưởng:** Lưu Quang Linh — 2A202601084
- **Repository URL:** https://github.com/Linhcodelinhtinh/Day13-K4-2A202601084-LuuQuangLinh
- **Commit SHA báo cáo hoàn chỉnh:** `81b543cef7a5fcd33cf28a28c31a4bf32305d866`; SHA chốt sau kiểm tra cuối được nộp trên Codelabs.
- **Thành viên và vai trò:**
  - Lưu Quang Linh — Logging & Middleware.
  - Nguyễn Khánh Toàn — Security & Compliance.
  - Võ Duy Quang — Metrics & Alerting.
  - Nguyễn Văn Huy Hoàng — QA & Incident Analyst.

## 2. Kết quả kỹ thuật

- **Điểm `validate_logs.py`:** 100/100; 63 records, 31 correlation IDs, không thiếu required field hoặc enrichment ([evidence](evidence/validate_logs_result.txt)).
- **Kiểm thử:** 22 tests public pass.
- **Tổng số traces:** 106 traces trên Langfuse tại thời điểm chốt báo cáo; 60 traces liên kết managed prompt ([danh sách traces](evidence/cp2/above_10trace.jpg), [inventory API](evidence/cp2/langfuse_trace_inventory.json)).
- **Số PII leak còn lại:** 0.
- **Dashboard:** đặc tả đủ sáu nhóm tại [`docs/dashboard-spec.md`](../docs/dashboard-spec.md), contract đạt 6/6 ([validator evidence](evidence/validate_dashboard_result.txt)).

## 3. Logging và tracing

- **Evidence correlation ID:** `req-dd4cfb2b` xuất hiện xuyên suốt `request_received` và `response_sent`, kèm `session_id`, `feature`, `model`, `env` và `user_id_hash` ([log evidence](evidence/challenge_log_evidence.json)).
- **Evidence PII redaction:** email, số điện thoại Việt Nam và số thẻ được thay lần lượt bằng `[REDACTED_EMAIL]`, `[REDACTED_PHONE_VN]`, `[REDACTED_CREDIT_CARD]` ([evidence](evidence/pii_redaction_evidence.json)).
- **Evidence trace waterfall:** trace `6f82123826737fef431629d84035eb73` có span cha `run` và hai span con `retrieve`, `generate` ([waterfall API evidence](evidence/cp2/trace_waterfall_evidence.json)).
- **Span đáng chú ý:** `retrieve` mất 2505 ms trong khi `generate` chỉ mất 151 ms. Chênh lệch này khoanh vùng độ trễ tại RAG/retrieval thay vì LLM generation.

## 4. Prompt versioning

- **Prompt name:** `day13-chat`.
- **Version/label baseline:** version 1, label `baseline`; trace `898081e9453e79d3d696a0e05b028b41`, correlation ID `req-e566033a`.
- **Version/label candidate:** version 2, label `candidate`; trace `33e5a2cf16329bebf0447cd0e6fe694d`, correlation ID `req-8684e51b`.
- **Production sau promote:** version 2, label `production`; trace `1991bad86d90cbde23a4314487907316`, correlation ID `req-99859b42`.
- **Bằng chứng so sánh/promote:** [ảnh baseline–candidate](evidence/cp2/CP2_baseline-candidate.jpg) và [log so sánh ba lần chạy](evidence/cp2/prompt_version_comparison.md).

## 5. Dashboard, SLO và alerts

- **Kết quả `validate_dashboard.py`:** `HỢP LỆ: 6/6 panel có trong dashboard contract.` ([evidence](evidence/validate_dashboard_result.txt)).
- **Evidence dashboard:** [`docs/dashboard-spec.md`](../docs/dashboard-spec.md) mô tả Latency, Traffic, Error, Cost, Tokens và Quality; nguồn `/metrics`, đơn vị, time range 60 phút, refresh 30 giây và threshold được ghi đầy đủ.
- **SLO đã chọn:** P95 ≤ 3000 ms (99.5%), error rate ≤ 2% (99%), daily cost ≤ 2.50 USD (100%) và quality trung bình ≥ 0.75 (95%). Các ngưỡng cân bằng trải nghiệm phản hồi, độ tin cậy, ngân sách và chất lượng câu trả lời; cấu hình nằm trong [`config/slo.yaml`](../config/slo.yaml).
- **Alert rules và runbook:** `high_latency_p95`, `elevated_error_rate`, `cost_budget_exceeded` đều symptom-based, có severity, owner và ba bước điều tra đầu tiên trong [`config/alert_rules.yaml`](../config/alert_rules.yaml) và [`docs/alerts.md`](../docs/alerts.md).
- **Lý do dùng symptom-based alert:** triệu chứng phản ánh trực tiếp tác động người dùng và SLO, ổn định khi implementation thay đổi, đồng thời tránh gọi on-call cho lỗi nội bộ đã được retry/fallback xử lý.

## 6. Điều tra challenge

- **Challenge ID:** `day13-k4-observability-v1`; incident `rag_slow`; affected feature `monitoring`.
- **Triệu chứng từ metrics:** 5 request challenge có P50/P95/P99 = 2651 ms, vượt threshold challenge 2000 ms; error rate vẫn 0%, cho thấy hệ thống chậm nhưng không lỗi ([metrics evidence](evidence/challenge_metrics.json)).
- **Trace ID liên quan:** `6f82123826737fef431629d84035eb73`, bản tái hiện cùng scenario `rag_slow`; span `retrieve` = 2505 ms ([waterfall evidence](evidence/cp2/trace_waterfall_evidence.json)).
- **Log/correlation ID liên quan:** `req-dd4cfb2b`, latency 2651 ms, feature `monitoring`, session `k4-challenge-s05` ([log evidence](evidence/challenge_log_evidence.json)).
- **Root cause:** incident thêm khoảng 2.5 giây vào RAG retrieval; waterfall xác nhận `retrieve` chiếm phần lớn độ trễ so với `generate`.
- **Fix action:** tắt `rag_slow`; trong production áp timeout, cache/fallback và giới hạn phạm vi retrieval khi dependency chậm.
- **Preventive measure:** alert P95 symptom-based, theo dõi latency từng span, kiểm thử incident định kỳ và giữ correlation ID để nối Metrics → Traces → Logs.

## 7. Đóng góp cá nhân

| Thành viên | Phần việc | Commit/PR | Điều đã học |
|---|---|---|---|
| Lưu Quang Linh | CP1: Middleware, Correlation ID và log metadata | [`6dec5f8`](https://github.com/Linhcodelinhtinh/Day13-K4-2A202601084-LuuQuangLinh/commit/6dec5f87aff95f7881e3fe2f68b1a36851564be8) | Duy trì context xuyên suốt request và làm log có thể truy vết. |
| Nguyễn Khánh Toàn | CP1: processor, regex redaction và che PII toàn cục | [`2815ef6`](https://github.com/Linhcodelinhtinh/Day13-K4-2A202601084-LuuQuangLinh/commit/2815ef6856a562d8ef5b4419540eaa043fa67e94) | Thiết kế redaction trước khi dữ liệu nhạy cảm đi vào log/trace. |
| Võ Duy Quang | CP2: Langfuse, metrics, SLO, alert rules và runbook | [`eba2aa8`](https://github.com/Linhcodelinhtinh/Day13-K4-2A202601084-LuuQuangLinh/commit/eba2aa8) | Kết hợp metrics, sub-span tracing và alert dựa trên triệu chứng. |
| Nguyễn Văn Huy Hoàng | Load test, dashboard spec, điều tra CP3 và hoàn thiện REPORT | [`81b543c`](https://github.com/Linhcodelinhtinh/Day13-K4-2A202601084-LuuQuangLinh/commit/81b543cef7a5fcd33cf28a28c31a4bf32305d866) | Điều tra theo chuỗi Metrics → Traces → Logs và trình bày kết luận bằng evidence. |

## 8. Kịch bản demo nhanh

1. Mở metrics evidence và chỉ ra P95 2651 ms vượt threshold 2000 ms trong khi error rate bằng 0%.
2. Mở trace `6f821...` và xác định span `retrieve` 2505 ms là điểm nghẽn.
3. Dùng correlation ID `req-dd4cfb2b` tìm log request/response có cùng session và feature.
4. Kết luận `rag_slow` là root cause; trình bày thao tác tắt incident, fallback/cache và alert P95 để phòng ngừa.
