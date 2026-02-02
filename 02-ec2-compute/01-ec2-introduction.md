# EC2 - Chiếc Laptop ảo trên mây

> [!TIP]
> **EC2 (Elastic Compute Cloud)** đơn giản là việc bạn thuê một chiếc máy tính của Amazon. Thay vì ra Phong Vũ mua Laptop, bạn lên AWS bấm 1 nút, và 2 phút sau bạn có một con máy tính (Linux/Windows) để dùng.

## 1. Cấu tạo một con EC2

Khi mua Laptop, bạn quan tâm CPU, RAM, Ổ cứng, Hệ điều hành. EC2 cũng y hệt vậy, nhưng dùng từ ngữ khác:

| Linh kiện Laptop | Thuật ngữ EC2 (AWS) | Giải thích |
| :--- | :--- | :--- |
| **Đĩa cài Win/Ubuntu** | **AMI** (Amazon Machine Image) | Bộ cài hệ điều hành + Phần mềm sẵn có. |
| **Cấu hình (i5, 16GB)** | **Instance Type** | Quy định số lượng vCPU và RAM. VD: `t3.micro` (nhỏ), `m5.large` (vừa). |
| **Ổ cứng (SSD 512GB)** | **EBS Volume** | Ổ đĩa lưu trữ dữ liệu, gắn vào EC2. |
| **Tường lửa (Firewall)** | **Security Group** | "Bảo vệ" kiểm soát cổng nào mở (Port 80, 22), ai được vào. |
| **Thẻ tên** | **Tags** | Dán nhãn để quản lý (VD: `Name: Web-Server-01`). |

```mermaid
graph LR
    AMI[AMI (Bộ cài OS)] --> EC2
    InstanceType[Instance Type (CPU/RAM)] --> EC2
    EBS[(EBS Volume - Ổ cứng)] --- EC2
    SG{Security Group} -.->|Bảo vệ| EC2[EC2 Instance]
```

## 2. Vì sao dùng EC2? (Tại sao không mua máy thật?)
1.  **Elastic (Co giãn)**: Cần máy mạnh gấp đôi? Stop -> Change Type -> Start. Mất 5 phút. Máy thật? Ra tiệm mua RAM về lắp.
2.  **Pay as you go**: Dùng 1 tiếng trả tiền 1 tiếng. Tắt máy không tốn tiền (chỉ tốn tiền ổ cứng).
3.  **Control**: Bạn có quyền **Admin/Root**. Bạn thích cài gì thì cài. AWS không can thiệp vào OS của bạn.

> [!WARNING]
> **Trách nhiệm của bạn**: Vì AWS cho bạn toàn quyền OS, bạn phải tự cập nhật và vá lỗi Win/Linux (Patching). AWS chỉ lo phần điện và phần cứng bên dưới.