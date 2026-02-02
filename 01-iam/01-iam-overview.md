# IAM - Người bảo vệ tòa nhà (The Security Guard)

> [!NOTE]
> **Identity and Access Management (IAM)** là trái tim bảo mật của AWS. Nếu coi AWS Cloud là một tòa nhà văn phòng cao cấp, thì IAM chính là **bộ phận an ninh** kiểm soát ai được vào và họ được phép làm gì bên trong.

## 1. IAM là gì? (Who - Identity)
IAM trả lời câu hỏi: **"Bạn là ai?"** (Authentication) và **"Bạn được làm gì?"** (Authorization).

Hãy tưởng tượng về một tòa nhà công ty:

| Concept AWS | Hình tượng đời thực | Giải thích |
| :--- | :--- | :--- |
| **AWS Account** | Tòa nhà công ty | Toàn bộ cơ sở vật chất thuộc về công ty. |
| **IAM User** | Nhân viên | Người có danh tính cụ thể (tên, ID), có chìa khóa riêng để vào cửa. |
| **IAM Group** | Phòng ban | Nhóm HR, nhóm Dev, nhóm Admin. Cấp quyền cho nhóm sẽ áp dụng cho mọi thành viên. |
| **IAM Role** | Thẻ khách / Đồng phục | Một danh tính tạm thời. Ai nhận thẻ này sẽ có quyền hạn của thẻ đó trong lúc đeo. |
| **IAM Policy** | Luật lệ / Bản chỉ dẫn | "Nhóm HR chỉ được vào tầng 2", "Dev được vào Server Room". |

<br>

```mermaid
graph TD
    User["IAM User (Nhân viên)"] -->|Đăng nhập| Authn["Authentication (Xác thực)"]
    Authn -->|Yêu cầu truy cập S3| Authz["Authorization (Phân quyền)"]
    Authz -->|Kiểm tra Policy| Policy{"Policy (Luật)"}
    Policy -->|Allow| S3["Truy cập S3 Bucket"]
    Policy -->|Deny| Block["Chặn truy cập"]
```

## 2. Best Practices (Quy tắc vàng)

> [!IMPORTANT]
> **Không bao giờ dùng tài khoản Root cho công việc hàng ngày!**
> Tài khoản Root giống như "Chìa khóa vạn năng" của chủ tịch tập đoàn. Nếu mất nó, bạn mất cả công ty. Hãy tạo IAM User để làm việc.

1.  **Least Privilege (Quyền tối thiểu)**: Chỉ cấp vừa đủ quyền để làm việc. Đừng cấp quyền Admin cho thực tập sinh.
2.  **MFA (Multi-Factor Authentication)**: Luôn bật bảo mật 2 lớp. Giống như ngoài thẻ từ, cần thêm vân tay để mở cửa.
3.  **Dùng Groups**: Quản lý quyền theo nhóm (Group) thay vì gán quyền cho từng User lẻ tẻ.
