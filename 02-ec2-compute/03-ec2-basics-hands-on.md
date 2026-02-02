# EC2 Basics Hands-on

Những thứ cơ bản nhưng cực kỳ quan trọng khi làm việc với EC2.

## 1. User Data (Tờ giấy nhắn lúc khởi động)

Khi bạn bật máy lần đầu tiên (Launch), bạn có thể nhờ AWS làm giúp một số việc tự động.
Ví dụ: "Hãy cài giúp tôi Docker và Apache ngay khi máy vừa bật lên".

Đoạn script bạn viết vào ô **User Data** sẽ chỉ chạy **DUY NHẤT 1 LẦN** lúc khởi tạo instance lần đầu.

**Ví dụ (Bash Script):**
```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
```
> Giúp bạn tiết kiệm thời gian ngồi cài cắm thủ công (Automation).

## 2. EC2 Meta Data (Căn cước công dân của Server)

Làm sao con Server biết nó tên gì? IP là bao nhiêu? Đang ở zone nào?
AWS cung cấp một đường link thần thánh chỉ server mới truy cập được.

*   **URL**: `http://169.254.169.254/latest/meta-data`
*   **Tác dụng**: Giúp code chạy trên server có thể tự tìm hiểu thông tin về chính server đó (Self-awareness).

> **Lưu ý**: Thông tin này công khai cho bất kỳ ai truy cập được vào Server (SSH/RCE), nên đừng giấu mật khẩu ở đây!

## 3. SSH & Key Pairs (Chìa khóa nhà)

Để remote vào Linux EC2, bạn cần **Key Pair** (`.pem` hoặc `.ppk`).
*   **Public Key**: AWS giữ (gắn vào ổ cứng server).
*   **Private Key**: Bạn giữ (Lưu máy cá nhân).

> [!CAUTION]
> **mất Private Key = Mất quyền truy cập Server vĩnh viễn.** AWS không giữ bản copy nào của Private Key cả. Hãy backup cẩn thận.
