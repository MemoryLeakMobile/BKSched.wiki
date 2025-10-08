### 🚀 Các chức năng và lý do

| Feature | Mô tả | Lý do cần thiết |
|:--------|:------|:----------------|
| **1. Tự động đồng bộ thời khóa biểu** | Cho phép app tự động lấy dữ liệu TKB từ MyBK và đồng bộ với Google Calendar. | Đây là nhu cầu mạnh nhất từ khảo sát (84,6% sinh viên quan tâm). Giúp tiết kiệm thời gian, giảm thao tác thủ công phức tạp như BKalendar. |
| **2. Tự động đồng bộ lịch thi** | Đồng bộ lịch thi tương tự thời khóa biểu. | Giải quyết pain point lớn: sinh viên thường quên hoặc không biết phòng thi khi MyBK thay đổi. Tăng giá trị ứng dụng so với BKalendar. |
| **3. Thông báo khi có thay đổi** | Khi MyBK thay đổi thời gian hoặc phòng học, app gửi thông báo cho người dùng. | 65% sinh viên từng bị ảnh hưởng bởi thay đổi TKB/lịch thi mà không biết. Đây là tính năng tạo khác biệt và giá trị thực tế rõ ràng. |
| **4. Giao diện lịch** | Hiển thị lịch ở dạng tuần/tháng dễ đọc, tương thích điện thoại. | Giải quyết nhược điểm của MyBK (bảng tràn màn hình, chữ nhỏ) và BKalendar (khó thao tác trên mobile). |

---

### ⚖️ Impact–Effort Matrix

| Mức độ tác động / Nỗ lực | Effort Thấp | Effort Cao |
|:--------------------------|:-------------|:------------|
| **Impact Cao** | ✅ **Tự động đồng bộ thời khóa biểu, lịch thi** – mang lại giá trị ngay, thao tác đơn giản sau khi kết nối Google. | ⚙️ **Thông báo khi có thay đổi** – tác động cao nhưng cần có logic phức tạp xử lý sự thay đổi của lịch. |
| **Impact Thấp** | 🧩 Các tính năng tùy chỉnh hiển thị hoặc giao diện màu sắc. | ❌ **Giao diện lịch theo tháng và theo tuần** – giao diện phức tạp. |

---

### 🧠 Giải thích lựa chọn MVP
- **Tự động đồng bộ TKB và lịch thi** → *impact cao, effort thấp* 
- **Thông báo thay đổi** → *impact cao nhưng effort cao* 
-> Vì impact cao nên được lựa chọn vào MVP

---

### ✅ MVP Scope (Phiên bản phát hành đầu tiên)
- Đăng nhập MyBK và Google Account.  
- Tự động đồng bộ thời khóa biểu và lịch thi.  
- Thông báo có sự thay đổi. 

---