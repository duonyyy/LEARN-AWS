# S3 Security - Bảo vệ kho báu (The Vault)

> [!WARNING]
> Mặc định, S3 Bucket là **PRIVATE**. Chỉ có chủ sở hữu (Root/IAM User tạo ra nó) mới vào được.
> Để cho người khác vào, bạn cần mở cửa hoặc phát chìa khóa.

## 1. Cơ chế khóa (Encryption)
Mã hóa giống như việc bạn khóa file vào két sắt. Dù ai có trộm được ổ cứng cũng không đọc được.

*   **SSE-S3 (Server-Side Encryption)**: AWS giữ chìa khóa, AWS mã hóa giúp bạn. Tiện, miễn phí. (Hiện tại là mặc định).
*   **SSE-KMS**: Bạn quản lý chìa khóa thông qua dịch vụ KMS. An toàn hơn, kiểm soát ai được dùng chìa khóa. Tốn tiền.
*   **SSE-C**: Bạn tự giữ chìa khóa ở nhà, gửi chìa khóa cho AWS mỗi lần upload. Phức tạp.
*   **Client-Side**: Mã hóa trên máy tính của bạn trước khi upload. AWS chỉ giữ file rác (đã mã hóa). An toàn tuyệt đối.

## 2. Người giữ cửa (Bucket Policy)
Bucket Policy là tờ "Nội quy ra vào" dán trước cửa Bucket. Nó viết bằng JSON.
Quy định: **Ai** được làm **Hành động gì** với **File nào**.

**Ví dụ**: "Cho phép (Allow) tất cả mọi người (*) được Xem (GetObject) các file trong bucket này". -> Đây là cách làm Web Public.

```json
{
  "Effect": "Allow",
  "Principal": "*",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-public-website/*"
}
```

## 3. Thẻ ra vào (CORS)
Nếu trang web của bạn (`domain-a.com`) muốn tải ảnh từ S3 (`s3-bucket`), trình duyệt sẽ chặn vì lý do bảo mật.
Bạn cần cấu hình **CORS** (Cross-Origin Resource Sharing) trên S3 để nói rằng: "Tôi cho phép ông `domain-a.com` lấy ảnh của tôi".

## 4. Các tính năng bảo vệ khác
*   **MFA Delete**: Muốn xóa file vĩnh viễn? Phải nhập mã OTP từ điện thoại. Chống lỡ tay hoặc hacker xóa sạch dữ liệu.
*   **Access Logs**: Ghi lại nhật ký ai đã vào ra bucket.
*   **Pre-signed URL**: Vé vào cửa tạm thời. Bạn tạo 1 đường link đặc biệt, gửi cho bạn bè. Họ xem được file trong 5 phút. Hết giờ link chết.