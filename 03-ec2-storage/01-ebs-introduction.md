# EBS - Ổ cứng mạng (Network Drive)

> [!NOTE]
> **EBS (Elastic Block Store)** giống như một cái **USB khổng lồ** hoặc ổ cứng gắn ngoài. Nó không nằm bên trong cái máy tính (EC2) của bạn, mà được nối qua mạng. Vì thế, bạn có thể rút nó ra (detach) và cắm vào máy khác.

## 1. Đặc điểm cốt lõi

*   **Persistent (Bền vững)**: Tắt máy EC2, dữ liệu trong EBS vẫn còn (trừ khi bạn chọn xóa nó).
*   **Locked to AZ**: Bạn tạo EBS ở `us-east-1a`, bạn chỉ gắn được vào EC2 ở `us-east-1a`. Muốn mang sang `1b`? Phải Snapshot và Restore.
*   **Network Drive**: Vì nối qua mạng nên có độ trễ (latency) nhất định, nhưng rất nhỏ.

## 2. Các loại EBS (Volume Types)

Hãy tưởng tượng đi mua ổ cứng:

| Loại (Type) | Tên mã | Ví von | Khi nào dùng? |
| :--- | :--- | :--- | :--- |
| **General Purpose SSD** | **gp3** / gp2 | Ổ SSD quốc dân | Web server, Dev/Test, đa số mọi việc. (Khuyên dùng `gp3` vì rẻ hơn và chỉnh được tốc độ). |
| **Provisioned IOPS SSD** | **io2** / io1 | Ổ SSD Siêu xe | Database lớn (Oracle, SQL Server), App cần tốc độ bàn thờ (16,000+ IOPS). |
| **Hard Disk Drive (HDD)** | **st1** / **sc1** | Ổ HDD cũ kĩ | Lưu file log, Big Data, Archive. Rẻ nhưng chậm. Không cài Win được. |

## 3. EBS Snapshots (Bản sao lưu)
Snapshot giống như việc bạn chụp ảnh lại toàn bộ nội dung ổ cứng tại thời điểm đó.
*   Dùng để backup dữ liệu.
*   Dùng để di chuyển dữ liệu sang AZ khác hoặc Region khác.

## 4. Delete on Termination (Cài đặt quan trọng)
Khi bạn xóa (Terminate) con EC2, điều gì xảy ra với ổ cứng?
*   **Root Volume (Ổ C:)**: Mặc định là **XÓA LUÔN**. (Cẩn thận!)
*   **Data Volume (Ổ D:)**: Mặc định là **GIỮ LẠI**.

> [!TIP]
> Luôn kiểm tra setting **Delete on Termination** khi tạo máy ảo để tránh mất dữ liệu oan ức.