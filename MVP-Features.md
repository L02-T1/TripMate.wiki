**1. Feature List (Danh sách tính năng)**
Nhóm 1 – Quản lý nhóm
Feature           | Mô tả
--                | --
Create Trip Group | Tạo nhóm du lịch
Invite Members    | Mời thành viên qua link / QR
Member Management | Xem danh sách thành viên

Nhóm 2 - quản lý chi tiêu
Feature      | Mô tả
--           | --
Add Expense  | Thêm khoản chi
Split Expense | Chia tiền cho các thành viên
Category Tag | Phân loại chi tiêu (ăn uống, khách sạn, di chuyển)
Attach Photo Receipt | Chụp hóa đơn

Nhóm 3 Quản lý chi tiêu
Feature | Mô tả
-- | --
Expense List | Danh sách tất cả khoản chi
Total Trip Cost | Tổng chi phí chuyến đi
Individual Balance | Ai đang nợ ai

Nhóm 4 – Thanh toán
| Feature               | Mô tả                        |
| --------------------- | ---------------------------- |
| Settlement Suggestion | Gợi ý cách thanh toán tối ưu |
| Mark as Paid          | Đánh dấu đã trả tiền         |
Nhóm 5 – Tiện ích
| Feature          | Mô tả                          |
| ---------------- | ------------------------------ |
| Currency Support | Hỗ trợ nhiều loại tiền         |
| Offline Mode     | Ghi chi tiêu khi không có mạng |
| Notifications    | Thông báo khi có chi tiêu mới  |
**2. Impact – Effort Matrix**
- Phân loại tính năng theo tác động (Impact) và độ khó phát triển (Effort).
| Feature               | Impact    | Effort | Priority |
| --------------------- | --------- | ------ | -------- |
| Create Trip Group     | High      | Low    | MVP      |
| Invite Members        | High      | Low    | MVP      |
| Add Expense           | Very High | Low    | MVP      |
| Split Expense         | Very High | Medium | MVP      |
| Expense List          | High      | Low    | MVP      |
| Individual Balance    | Very High | Medium | MVP      |
| Settlement Suggestion | High      | High   | Later    |
| Attach Photo Receipt  | Medium    | Medium | Later    |
| Currency Support      | Medium    | Medium | Later    |
| Offline Mode          | Medium    | High   | Later    |
| Notifications         | Low       | Medium | Later    |

**3.Các tính năng bắt buộc phải có trong bản MVP:**
1️⃣ Create Trip Group:
- Cho phép người dùng tạo chuyến đi và nhóm chi tiêu.
Ví dụ:
Trip: “Phú Quốc 3 ngày”
Thành viên: A, B, C, D
2️⃣ Invite Members:
- Cho phép mời bạn bè vào nhóm.
Cách thực hiện:
+Link mời
+QR code
3️⃣ Add Expense:
- Tính năng cốt lõi nhất.
| Người trả | Nội dung | Số tiền |
| --------- | -------- | ------- |
| A         | Taxi     | 200k    |
| B         | Ăn tối   | 600k    |
4️⃣ Split Expense:
- Tự động chia tiền cho các thành viên.
Ví dụ:
- Ăn tối 600k
- 4 người → mỗi người 150k
5️⃣ Expense List:
-Hiển thị timeline chi tiêu.
Ví dụ:
- Taxi: 200k
- Khách sạn: 2.000k
- Ăn tối: 600k
6️⃣ Individual Balance:
- Tính toán ai đang nợ ai.
Ví dụ:
| Person | Balance |
| ------ | ------- |
| A      | +300k   |
| B      | -150k   |
| C      | -150k   |
**4. Vì sao chọn các feature này cho MVP**
Các tính năng trên được chọn vì:
1. Giải quyết vấn đề cốt lõi
- Mục tiêu app:
+ Theo dõi và chia chi phí du lịch nhóm
- Do đó cần:
+tạo nhóm
+thêm chi tiêu
+chia tiền
+xem ai nợ ai
2. Effort thấp – Impact cao
- Các tính năng MVP:
- logic đơn giản
- database dễ thiết kế
- triển khai nhanh
3. Có thể test product nhanh
- MVP cho phép kiểm tra:
+ người dùng có thích app không
+ có dùng khi đi du lịch thật không
4. Các tính năng nâng cao có thể thêm sau
Ví dụ:
- thanh toán online
- AI gợi ý chia tiền
- scan hóa đơn
- nhiều loại tiền tệ