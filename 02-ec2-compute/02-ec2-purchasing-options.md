# EC2 Purchasing Options - Đi chợ mua máy

AWS cung cấp nhiều cách "trả tiền" khác nhau cho cùng một con EC2. Giống như việc bạn đặt phòng khách sạn hay thuê nhà lâu dài.

| Kiểu mua (Option) | Ví von thực tế | Đặc điểm | Khi nào dùng? |
| :--- | :--- | :--- | :--- |
| **On-Demand** | **Khách sạn** | Đến là ở, thích đi lúc nào thì tính tiền lúc đó. Giá đắt nhất. | Dùng ngắn hạn, test, chưa biết xài bao lâu. |
| **Reserved** | **Thuê nhà 1-3 năm** | Cam kết ở lâu (1 hoặc 3 năm). Giá rẻ hơn khách sạn 70%. | Hệ thống ổn định (Database), chắc chắn chạy 24/7. |
| **Spot Instance** | **Vé máy bay giờ chót** | Giá siêu rẻ (giảm tới 90%). Nhưng có thể bị đuổi xuống bất cứ lúc nào nếu hãng cần ghế. | Xử lý data, batch job, việc gì bị ngắt quãng cũng không sao. |
| **Dedicated Host** | **Thuê nguyên căn biệt thự** | Thuê hẳn server vật lý riêng, không chung đụng với ai. Đắt nhất. | Yêu cầu bảo mật kĩ (Ngân hàng) hoặc vấn đề bản quyền phần mềm (License). |

## Chi tiết so sánh

### 1. On-Demand (Mặc định)
*   **Giá**: Cao nhất.
*   **Cam kết**: Không có. Bấm Start là tính tiền, Stop là ngừng.
*   **Phù hợp**: Startup mới, Dev/Test, Workload không đoán trước được.

### 2. Reserved Instances (RI)
*   **Standard RI**: Giảm giá sâu (lên đến 72%). **Không** đổi được loại Instance.
*   **Convertible RI**: Giảm giá ít hơn (~54%). **Được phép** đổi loại Instance (VD: từ t3 sang m5) nếu nhu cầu thay đổi.
*   *Lưu ý: Phải cam kết trả tiền trong 1 hoặc 3 năm.*

### 3. Spot Instances (Ngon - Bổ - Rẻ nhưng Nguy hiểm)
*   AWS thừa server thì bán rẻ. Khi AWS hết server, họ sẽ **đòi lại** Spot Instance của bạn với thông báo trước **2 phút**.
*   **Tuyệt đối không dùng cho Database hoặc Web Server quan trọng!**

> [!TIP]
> Hãy kết hợp: Dùng **Reserved** cho phần nền tảng cố định, dùng **On-Demand/Spot** cho phần mở rộng khi khách đông (Scaling).
