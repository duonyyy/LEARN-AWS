# AMI - Khuôn mẫu (Golden Image)

> [!NOTE]
> **AMI (Amazon Machine Image)** chính là cái "đĩa cài Win" hoặc "file Ghost" ngày xưa.
> Nó chứa mọi thứ cần thiết để bật một cái máy lên: Hệ điều hành (OS), phần mềm cài sẵn, cấu hình...

## 1. AMI đến từ đâu?
Khu chợ AMI rất đa dạng:
1.  **Public AMI**: Của AWS làm (Amazon Linux 2, Ubuntu, Windows Server). Sạch sẽ, nguyên bản.
2.  **Marketplace AMI**: Của các hãng bán phần mềm (VD: AMI cài sẵn WordPress, AMI cài sẵn Firewall Cisco). Mua về dùng luôn, trả tiền bản quyền qua AWS.
3.  **My AMI (Quan trọng)**: AMI do chính bạn tạo ra.

## 2. Quy trình "Golden Image" (Tạo máy mẫu)
Thay vì mỗi lần tạo máy mới lại phải ngồi cài Node.js, Docker, Git... mất 30 phút. Bạn làm như sau:
1.  Khởi tạo EC2, cài cắm đầy đủ mọi thứ (Setup).
2.  Tạo **Image** (Click chuột phải -> Create Image).
3.  AWS sẽ lưu lại thành 1 AMI riêng của bạn ("Golden Image").
4.  Lần sau cần máy mới? Launch từ AMI đó. Mất 1 phút là có máy full đồ chơi.

## 3. AMI & Region
*   AMI bị khóa theo Region. AMI ID `ami-123` ở Singapore sẽ khác với `ami-456` ở Mỹ.
*   Muốn dùng AMI của bạn ở Region khác -> Phải dùng chức năng **Copy AMI**.
