
```bash
python scripts/validate_dashboard.py
```


# Dashboard Specification — Day 13 AI Observability

Tài liệu thiết kế Dashboard giám sát cho hệ thống AI Observability (Day 13).
Contract được tự động kiểm tra thông qua file cấu hình [`config/dashboard.yaml`](../config/dashboard.yaml). Hướng dẫn thiết lập runtime chi tiết tại [DASHBOARD_SETUP.md](DASHBOARD_SETUP.md).

---

## 1. Danh sách Panel & Cấu hình 6 nhóm chỉ số

| Stt         | Nhóm chỉ số    | Panel Title              | Nguồn dữ liệu (`/metrics` & Log Event) | Metrics / Fields                   | Type & Aggregations         | Đơn vị (Unit)        | Threshold / SLO Line   |
| :---------- | :---------------- | :----------------------- | :------------------------------------------ | :--------------------------------- | :-------------------------- | :---------------------- | :--------------------- |
| **1** | **Latency** | Latency percentiles      | `/metrics` / `response_sent`            | `latency_ms`                     | Line Chart (P50, P95, P99)  | `ms`                  | P95 ≤ 3000 ms         |
| **2** | **Traffic** | Request traffic          | `/metrics` / `request_received`         | `event`                          | Counter / Rate per minute   | `requests_per_minute` | Rate ≥ 1 req/min      |
| **3** | **Error**   | Error rate and breakdown | `/metrics` / `request_failed`           | `error_rate_pct`, `error_type` | Gauge (%) & Breakdown Table | `percent`             | Error Rate ≤ 2 %      |
| **4** | **Cost**    | Cost over time           | `/metrics` / `response_sent`            | `cost_usd`                       | Line Chart & Total Counter  | `usd`                 | Total ≤ $2.50 / day   |
| **5** | **Tokens**  | Input and output tokens  | `/metrics` / `response_sent`            | `tokens_in`, `tokens_out`      | Stacked Bar / Sum by field  | `tokens`              | Total ≤ 50,000 tokens |
| **6** | **Quality** | Quality proxy            | `/metrics` / `response_sent`            | `quality_score`                  | Single Value / Mean         | `score_0_to_1`        | Score ≥ 0.75          |

---

## 2. Tiêu chuẩn trình bày & Cấu hình Runtime

- **Khoảng thời gian mặc định (Time Range)**: 1 giờ (`60 minutes`).
- **Tần số làm mới (Refresh Rate)**: Mỗi 30 giây (`30 seconds`).
- **SLO Lines & Thresholds**: Hiển thị đường tham chiếu màu đỏ/cam cảnh báo trực tiếp trên từng Panel tương ứng với SLO của nhóm.
- **Lớp chính Dashboard**: Chỉ giữ đúng 6 panel cốt lõi ở màn hình chính để đảm bảo khả năng quan sát nhanh và tránh quá tải thông tin.
- **Công cụ triển khai**: Langfuse Dashboard / Grafana Dashboard kết hợp với Prometheus/Metrics API endpoint (`http://localhost:8000/metrics`).

---

## 3. Lệnh kiểm tra Dashboard Contract

Trước khi chụp bằng chứng (evidence) và commit code, chạy lệnh validator để đảm bảo file contract hợp lệ:

```bash
python scripts/validate_dashboard.py
```
