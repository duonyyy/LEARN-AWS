# EFS - Thư mục chia sẻ (Network File System)

> [!TIP]
> **EFS (Elastic File System)** giống như **Google Drive** hoặc **Folder Share** trong mạng LAN công ty.
> Một mình nó có thể cho **hàng trăm** con EC2 truy cập vào cùng một lúc để lấy file.

## 1. EBS vs EFS: Khác nhau chỗ nào?

| Tiêu chí | EBS (Ổ cứng riêng) | EFS (Thư mục chung) |
| :--- | :--- | :--- |
| **Phạm vi** | Chỉ gắn vào 1 EC2 (thông thường). Bị khóa trong 1 AZ. | Gắn vào 100+ EC2. Truy cập được từ **tất cả AZ** trong Region. |
| **Vị trí** | 1 Availability Zone. | Regional (Trải dài nhiều AZ). |
| **Hệ điều hành** | Linux & Windows. | **Chỉ Linux** (Windows không xài được). |
| **Giá** | Rẻ hơn ($0.08/GB). | Đắt hơn ($0.30/GB) - Gấp 3 lần EBS. |

```mermaid
graph TD
    EC2_A[EC2 (Zone A)] -->|Mount| EFS((EFS File System))
    EC2_B[EC2 (Zone B)] -->|Mount| EFS
    EC2_C[EC2 (Zone C)] -->|Mount| EFS
    style EFS fill:#f9f,stroke:#333
```

## 2. Khi nào dùng EFS?
1.  **Web Server Farm**: Nhiều con Web Server cần đọc chung code hoặc ảnh upload của user.
2.  **Chia sẻ dữ liệu**: Các phòng ban cần truy cập chung kho dữ liệu.
3.  **Thay thế NFS server**: Không cần tự dựng File Server nữa, dùng EFS cho nhàn.

## 3. Storage Classes (Các gói lưu trữ)
EFS cũng thông minh, biết tự cất file ít dùng đi chỗ khác để tiết kiệm tiền:
*   **Standard**: File hay dùng. Truy cập ngay lập tức.
*   **EFS-IA (Infrequent Access)**: File ít dùng. Rẻ hơn 90%. EFS tự động chuyển file sang đây nếu bạn không đụng vào sau N ngày (Lifecycle Policy).
