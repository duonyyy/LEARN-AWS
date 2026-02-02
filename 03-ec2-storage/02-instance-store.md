# Instance Store - Ổ cứng vật lý (Ephemeral Storage)

> [!WARNING]
> Nếu EBS là ổ cứng mạng, thì **Instance Store** là ổ cứng **gắn vật lý** trực tiếp vào máy chủ máy chủ.
> *   **Tốc độ**: Siêu nhanh (Không qua mạng).
> *   **Rủi ro**: **MẤT DỮ LIỆU** khi tắt máy (Stop/Terminate).

## 1. Tại sao lại mất dữ liệu?
Instance Store giống như **RAM Disk** hoặc bộ nhớ tạm (Cache).
Khi bạn Stop EC2, AWS có thể di chuyển máy ảo của bạn sang một máy chủ vật lý khác. Ổ cứng Instance Store thì vẫn nằm lại ở máy chủ cũ -> Dữ liệu của bạn biến mất.

| Đặc điểm | Instance Store | EBS (Elastic Block Store) |
| :--- | :--- | :--- |
| **Vị trí** | Gắn trực tiếp (Physical attached) | Gắn qua mạng (Network drive) |
| **Tốc độ (IOPS)** | Cực cao (Millions IOPS) | Cao (Up to 260k IOPS) |
| **Độ bền (Durability)** | Kém (Mất khi Stop) | Tốt (Vẫn còn khi Stop) |
| **Giá** | Đi kèm giá Instance | Trả tiền riêng |

## 2. Khi nào dùng? (Use Cases)
Tuyệt đối không lưu Database hay Code quan trọng ở đây (trừ khi bạn có cơ chế replication xịn).
Dùng cho:
*   **Cache / Buffer**: Redis, Memcached.
*   **Temporary Data**: Dữ liệu xử lý tạm thời, mất cũng không sao.
