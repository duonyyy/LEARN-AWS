# IAM Policy - Cuốn luật thư (The Rulebook)

> [!WARNING]
> Nếu IAM là bảo vệ, thì **Policy** chính là tờ giấy ghi luật lệ mà bảo vệ cầm trên tay. Nếu không có Policy, mặc định AWS sẽ nói **KHÔNG** (Implicit Deny) với tất cả mọi thứ.

## 1. Cấu trúc Policy (Giải phẫu JSON)

Một Policy là một file JSON quy định: **Ai - Được làm gì - Ở đâu - Khi nào**.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ChoPhepVaoS3",
      "Effect": "Allow",           // 1. Kết quả: Cho phép (Allow) hay Cấm (Deny)?
      "Action": "s3:ListBucket",   // 2. Hành động: Làm gì? (Liệt kê file)
      "Resource": "arn:aws:s3:::my-bucket", // 3. Tài nguyên: Ở đâu? (Tại bucket 'my-bucket')
      "Condition": {               // 4. Điều kiện (Optional): Khi nào?
        "StringEquals": { "aws:username": "johndoe" } // Chỉ cho ông John Doe
      }
    }
  ]
}
```

## 2. Các loại Policy

### A. Identity-based Policies (Gắn vào người/Role)
*   **Managed Policy (AWS quản lý)**: Các luật có sẵn, tiện lợi. VD: `AdministratorAccess` (Quyền tối thượng), `AmazonS3ReadOnlyAccess` (Chỉ xem S3).
*   **Inline Policy**: Luật viết tay dán thẳng vào trán một User cụ thể. Chỉ User đó có. (Ít dùng vì khó quản lý).

### B. Resource-based Policies (Gắn vào tài nguyên)
*   Gắn trực tiếp lên S3 Bucket s3 (Bucket Policy) hoặc SQS Queue.
*   Quy định "Ai được phép đụng vào cái xô này?".

## 3. Logic Phân Quyền (Policy Evaluation Logic)

Khi bạn xin làm gì đó, AWS sẽ suy nghĩ theo quy trình sau:

1.  **Mặc định là Cấm (Implicit Deny)**: Nếu không ai nói gì, bạn không được làm gì cả.
2.  **Tìm lệnh Cho phép (Explicit Allow)**: Có Policy nào nói "OK" không?
3.  **Tìm lệnh Cấm (Explicit Deny)**: Có Policy nào nói "CẤM" không?
    *   **Lưu ý quan trọng**: Lệnh **CẤM (Deny)** luôn thắng lệnh **CHO PHÉP (Allow)**.

> Tưởng tượng: Mẹ cho phép đi chơi (Allow), nhưng Bố cấm (Deny) -> Kết quả: Ở nhà.
