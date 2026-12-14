# Bài 5: Phân tích - "Cuộc chiến Cảnh báo: Grafana Alerts vs Alertmanager"

## Tổng quan đánh giá

Trong bài toán vận hành và giám sát hạ tầng, việc chọn **Prometheus Alertmanager** làm hệ thống cảnh báo chính thay vì **Grafana Alerts** là quyết định có cơ sở kiến trúc vững chắc. Grafana mạnh ở trực quan hóa dữ liệu và khám phá metric, nhưng nếu dùng làm tầng cảnh báo cốt lõi khi chỉ dựa vào một instance hoặc cấu hình thủ công trên giao diện, hệ thống sẽ đối mặt với rủi ro mất cảnh báo đúng lúc sự cố xảy ra, khó kiểm soát thay đổi và khó mở rộng tính sẵn sàng cao.

---

## 1. Rủi ro Single Point of Failure (SPOF) khi Grafana gặp sự cố

Khi cấu hình luật cảnh báo trực tiếp trên Grafana mà Grafana đóng vai trò trung tâm đánh giá và gửi cảnh báo, máy chủ Grafana trở thành **Single Point of Failure (SPOF)** của toàn bộ luồng cảnh báo:

* **Hết RAM (OOM) hoặc treo tiến trình:** Grafana thường tiêu thụ nhiều bộ nhớ hơn khi render dashboard phức tạp, xử lý nhiều truy vấn nặng hoặc đánh giá đồng thời nhiều alert rule. Nếu tiến trình Grafana bị OOM Kill hoặc đứng máy, toàn bộ chu kỳ đánh giá rule và đẩy thông báo (Slack, Telegram, Email) sẽ dừng lại.
* **Ngắt kết nối mạng hoặc mất tầng truy xuất dữ liệu:** Nếu node chạy Grafana mất mạng hoặc mất kết nối tới nguồn dữ liệu/kênh nhận thông báo, hệ thống không thể phát cảnh báo ra bên ngoài—ngay cả khi Prometheus vẫn đang scrape metric bình thường và phát hiện sự cố thực sự.
* **Hệ quả vận hành:** Đúng thời điểm hạ tầng gặp sự cố nặng (ví dụ: cạn tài nguyên cluster, nghẽn mạng, sập dịch vụ) thì hệ thống báo động lại im lặng ("blind spot" khi cháy nhà).

---

## 2. Lợi thế mô hình High Availability (HA) của Alertmanager so với Grafana Alerts

Prometheus và Alertmanager được thiết kế theo triết lý tách biệt thu thập/đánh giá metric với định tuyến và gửi cảnh báo, đồng thời hỗ trợ cụm HA gọn nhẹ:

* **Cụm Alertmanager đồng bộ trạng thái:** Nhiều instance Alertmanager có thể chạy song song và giao tiếp qua giao thức **gossip** để chia sẻ trạng thái cảnh báo, **silences** (tạm tắt cảnh báo khi bảo trì) và **inhibitions** (ức chế cảnh báo phụ khi đã có cảnh báo gốc).
* **Chống gửi trùng thông báo:** Nhờ đồng bộ trạng thái giữa các node Alertmanager, khi một node gặp sự cố, các node còn lại vẫn tiếp tục gom nhóm (grouping), khử trùng lặp (deduplication) và gửi cảnh báo mà không gây bão thông báo trùng lặp.
* **Độc lập với tầng visualization:** Alertmanager không phụ thuộc vào UI hay dịch vụ hiển thị biểu đồ của Grafana. Ngay cả khi Grafana sập hoàn toàn, Prometheus vẫn đánh giá rule (hoặc các Prometheus/Alertmanager độc lập vẫn hoạt động) và Alertmanager vẫn đẩy cảnh báo tới kênh trực ca.

---

## 3. Khuyết điểm của giao diện đồ họa Grafana khi làm IaC và CI/CD qua Git

Thao tác "kéo thả trên giao diện" của Leader Dev rất trực quan khi thử nghiệm nhanh, nhưng bộc lộ nhiều hạn chế khi đưa vào quy trình **Infrastructure as Code (IaC)** và **CI/CD**:

* **Khó review thay đổi (Pull Request / Diff):** Cấu hình tạo trên UI thường nằm trong database của Grafana hoặc export ra JSON/YAML dài, chứa nhiều metadata/ID nội bộ dễ gây nhiễu khi so sánh `git diff`. Người review khó nhận ra nhanh thay đổi thực sự nằm ở ngưỡng cảnh báo (`for`, threshold), nhãn (`labels`) hay kênh gửi.
* **Dễ phát sinh "Configuration Drift" (lệch cấu hình):** Khi kỹ sư sửa trực tiếp trên UI để xử lý sự cố gấp nhưng quên đồng bộ lại vào Git, trạng thái thực tế trên hệ thống sẽ lệch với mã nguồn trong repository. Lần chạy CI/CD tiếp theo có thể vô tình ghi đè hoặc làm mất bản sửa nóng đó.
* **Rollback kém an toàn và thiếu chuẩn hóa kiểm thử:** Với file YAML của Alertmanager lưu trong Git, mọi thay đổi đều đi qua Pull Request, chạy kiểm tra cú pháp (`amtool check-config`), lưu lịch sử commit rõ ràng và có thể `git revert` nhanh chóng khi cấu hình định tuyến/gom nhóm gặp lỗi. Ngược lại, thao tác thủ công trên UI khó truy vết ai sửa lúc nào và rollback chậm hơn.

---

## 4. Bảng so sánh nhanh: Alertmanager vs. Grafana Alerts

| Tiêu chí | Prometheus + Alertmanager | Grafana Alerts (cấu hình trên UI) |
| :--- | :--- | :--- |
| **Vai trò cốt lõi** | Đánh giá rule (Prometheus) & định tuyến/gom nhóm/gửi cảnh báo chuyên biệt | Trực quan hóa dữ liệu, dashboard + hỗ trợ cảnh báo gắn với nguồn dữ liệu/panel |
| **Tính sẵn sàng cao (HA)** | Hỗ trợ cụm HA qua gossip, đồng bộ silence/inhibition và chống gửi trùng | Phụ thuộc kiến trúc triển khai Grafana/DB; nếu dồn tải cho 1 instance dễ thành SPOF |
| **Quản lý qua Git (IaC / CI/CD)** | Rất thuận lợi với file YAML gọn, dễ diff, dễ validate và dễ rollback | Dễ phát sinh drift nếu sửa trực tiếp trên UI; diff cấu hình phức tạp hơn |
| **Trải nghiệm tạo rule ban đầu** | Cần viết/chỉnh YAML và nắm cú pháp PromQL/routing | Trực quan, thao tác nhanh trên giao diện đồ họa |

---

## Kết luận

Ủng hộ **System Architect** giữ **Alertmanager** làm hệ thống cảnh báo chính là lựa chọn đúng đắn cho môi trường production: **giảm SPOF**, **tăng độ tin cậy khi sự cố xảy ra**, và **chuẩn hóa quản lý cấu hình qua Git** (dễ review, dễ kiểm thử, dễ rollback). Leader Dev vẫn có thể dùng **Grafana** để trực quan hóa, theo dõi biểu đồ và khám phá nguyên nhân sự cố—đúng với thế mạnh của từng công cụ.