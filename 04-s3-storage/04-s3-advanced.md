# S3 Advanced - Tính năng nâng cao

## 1. Tăng tốc độ (S3 Performance)

### Multipart Upload (Chia nhỏ để trị)
*   AWS KHUYẾN NGHỊ dùng khi file > 100MB.
*   AWS BẮT BUỘC dùng khi file > 5GB.
*   Cách hoạt động: Chia file to thành nhiều phần nhỏ (part), upload song song. Một phần lỗi chỉ cần upload lại phần đó.

### S3 Transfer Acceleration
*   Tăng tốc upload đường dài.
*   Thay vì upload trực tiếp vào Bucket ở Mỹ (xa), bạn upload vào **Edge Location** (CDN) ở Việt Nam (gần). AWS sẽ dùng đường cáp quang riêng siêu tốc để chuyển về Mỹ.
*   Tốn thêm tiền.

## 2. Sao chép dữ liệu (Replication)
Tự động copy file sang một bucket khác (để backup, giảm độ trễ cho khách hàng vùng khác).
*   **CRR (Cross-Region)**: Copy sang vùng khác (Mỹ -> Singapore). Chống thảm họa động đất/cháy nổ cả vùng.
*   **SRR (Same-Region)**: Copy sang bucket khác cùng vùng. Dùng cho Log aggregation hoặc Test môi trường.

> [!IMPORTANT]
> Phải bật **Versioning** ở cả 2 bucket (nguồn và đích) thì mới Replication được.

## 3. S3 Storage Lens
*   Dashboard phân tích miễn phí.
*   Giúp bạn nhìn thấy toàn cảnh: Đang dùng bao nhiêu GB? Bucket nào to nhất? Có file nào cũ quá không?
*   Giúp tối ưu hóa chi phí.