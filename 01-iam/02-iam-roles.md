# IAM Role - Chiếc mũ quyền năng (The Magic Hat)

> [!TIP]
> **IAM Role** không phải là một người cụ thể. Nó giống như một **chiếc mũ chức danh**. Bất kỳ ai (đủ điều kiện) đội chiếc mũ đó lên đều sẽ có quyền hạn của chiếc mũ đó.

## 1. Role khác gì User?

| IAM User (Nhân viên) | IAM Role (Chiếc mũ / Thẻ tạm) |
| :--- | :--- |
| Là một các nhân cụ thể (Long, Huong). | Là một tập hợp các quyền hạn, không gắn với ai lâu dài. |
| Có mật khẩu hoặc Access Key lâu dài. | **Không** có password. Chỉ có **Temporary Credentials** (session token) ngắn hạn. |
| Dành cho người dùng thường xuyên. | Dành cho máy móc (EC2, Lambda) hoặc người dùng từ nơi khác đến (Cross-account). |

## 2. Khi nào dùng Role? (Use Cases)

### A. Cho Máy chủ và Dịch vụ (Service Role)
Ví dụ: Bạn có một con Server (EC2) cần tải ảnh lên S3.
*   **Cách dở**: Lưu User/Password của bạn vào code trên server. (Rủi ro lộ key!).
*   **Cách tốt**: Tạo một Role "S3Uploader" và gán cho EC2. EC2 sẽ "đội mũ" này và tự động có quyền upload.

### B. Cho người dùng từ tài khoản khác (Cross-Account Access)
Ví dụ: Công ty A mua lại công ty B. Admin công ty A cần vào kiểm tra server công ty B.
*   Thay vì tạo user mới bên B, admin A sẽ "Switch Role" sang một Role bên B để làm việc tạm thời.

## 3. Cách hoạt động (Assume Role)

Quá trình "đội mũ" gọi là **Assume Role**.

1.  Bạn yêu cầu AWS: "Cho tôi mượn Role Admin".
2.  AWS kiểm tra: "Bạn có được phép mượn không?".
3.  Nếu OK, AWS đưa bạn bộ chìa khóa tạm thời (Access Key, Secret Key, Session Token).
4.  Bạn dùng chìa khóa đó để làm việc.
5.  Sau một thời gian (VD: 1 tiếng), chìa khóa tự hủy. Bạn phải xin lại.

```mermaid
sequenceDiagram
    participant User
    participant STS as AWS Security Token Service
    participant S3

    User->>STS: AssumeRole (Xin quyền Role)
    STS-->>User: Trả về Temporary Credentials (Key tạm)
    User->>S3: Truy cập S3 với Key tạm
    S3-->>User: Thành công!
```