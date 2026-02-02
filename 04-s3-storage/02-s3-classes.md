# S3 Classes - Nhiệt độ dữ liệu

Dữ liệu cũng có "nhiệt độ". Dữ liệu càng "nóng" (hay dùng) thì phí lưu trữ càng đắt và phí truy cập càng rẻ. Dữ liệu "lạnh" (ít dùng) thì ngược lại.

AWS chia S3 thành các hạng (Class) dựa trên nhiệt độ này:

| Lớp (Class) | Nhiệt độ | Đặc điểm | Khi nào dùng? |
| :--- | :--- | :--- | :--- |
| **S3 Standard** | **Nóng hổi (Hot)** | Truy cập tức thì (ms). Đắt nhất. | Web hosting, App data, dữ liệu dùng hàng ngày. |
| **S3 Standard-IA** | **Âm ấm (Warm)** | Truy cập tức thì. Rẻ hơn Standard. | Dữ liệu tháng xem 1 lần. Backup, Disaster Recovery. |
| **S3 One Zone-IA** | **Âm ấm (Recreation)** | Giống IA nhưng chỉ lưu ở 1 AZ (Rủi ro mất nếu cháy Datacenter). | Dữ liệu phụ, mất tạo lại được. Rẻ hơn IA 20%. |
| **Glacier Instant** | **Lạnh (Cold)** | Truy cập nhanh nhưng phí truy cập cao. | Ảnh y tế, dữ liệu cần lưu lâu nhưng lúc cần phải có ngay. |
| **Glacier Flexible** | **Đóng băng (Frozen)** | Lấy dữ liệu mất **1 phút - 12 giờ**. Siêu rẻ. | Archive, luật yêu cầu lưu 5 năm. |
| **Glacier Deep Archive**| **Băng vĩnh cửu** | Lấy dữ liệu mất **12 - 48 giờ**. Rẻ nhất quả đất. | Dữ liệu 10 năm không ai sờ tới. |

## Lifecycle Rule - Robot dọn nhà tự động

Bạn không thể ngồi canh file nào cũ để chuyển sang Glacier được. Hãy dùng **Lifecycle Rule**.
S3 sẽ tự động:
1.  **Ngày 1**: Upload vào **Standard**.
2.  **Ngày 30**: File không ai xem -> Chuyển sang **Standard-IA** (Tiết kiệm 40%).
3.  **Ngày 90**: Vẫn không ai xem -> Chuyển sang **Glacier** (Tiết kiệm 90%).
4.  **Ngày 365**: Xóa vĩnh viễn (Expire).

> [!TIP]
> **S3 Intelligent-Tiering**: Nếu bạn lười hoặc không đoán được kiểu truy cập, hãy dùng gói này. AWS dùng AI tự động di chuyển giúp bạn. (Tốn thêm phí monitoring nhỏ).
