## Tổng quan đề tài: Ứng dụng Đồng bộ Lịch học & Lịch thi BKSched  
**Project Slogan:** Lịch học tự động – Chủ động mỗi ngày.  

### 1. Mô tả về ý tưởng – Pain Point  
Đối với sinh viên Trường Đại học Bách khoa (HCMUT), việc theo dõi **thời khóa biểu** và **lịch thi** hằng ngày là một nhu cầu thiết yếu. Tuy nhiên, thực tế hiện nay đang tồn tại nhiều bất tiện:

- Sinh viên phải **truy cập MyBK liên tục** để xem lịch học và thi.  
- **Không có thông báo khi lịch thay đổi**, dễ bỏ lỡ lớp hoặc nhầm lịch thi.  
- **Không có đồng bộ tự động** sang ứng dụng lịch cá nhân (như Google Calendar).  
- Giao diện MyBK trên **mobile khó sử dụng**, phải phóng to – cuộn ngang, tốn thời gian.  

Những bất cập nhỏ này khiến sinh viên mất nhiều thời gian kiểm tra, ghi chú và sắp xếp lịch học thủ công.  

Chính vì vậy, **BKSched** ra đời nhằm:  
- **Tự động đồng bộ** thời khóa biểu & lịch thi từ MyBK.  
- **Cảnh báo thay đổi lịch học hoặc lịch thi** khi có cập nhật.  
- **Tích hợp với Google Calendar**, giúp sinh viên quản lý lịch học cùng các sự kiện cá nhân.  
- **Mang lại trải nghiệm thân thiện, tối ưu cho mobile.**

---

### Câu hỏi phản biện  

**Why – Vì sao chưa có giải pháp hiệu quả?**  
Hiện chưa có ứng dụng nào hỗ trợ đồng bộ tự động từ MyBK.  
- MyBK chỉ hiển thị dữ liệu gốc, không có API mở hoặc cảnh báo thay đổi.  
- Các công cụ hiện có (như BKalendar) phải thao tác thủ công và không hỗ trợ lịch thi.  
=> Sinh viên vẫn phải tự nhập hoặc ghi chú thủ công, dễ sai sót và tốn thời gian.  

**What – Thách thức**  
- Kết nối và đồng bộ dữ liệu MyBK một cách ổn định.  
- Xây dựng **UI/UX đơn giản**, dễ thao tác trên điện thoại.  
- Triển khai **thông báo thời gian thực (push notification)** khi có thay đổi.  
- Giữ hệ thống nhẹ, tiết kiệm pin và dữ liệu cho sinh viên.  

**How – Cách thực hiện**  
- Tích hợp **đăng nhập MyBK và Google Account**.  
- Cung cấp nút **“Đồng bộ ngay”** để cập nhật lịch thủ công khi cần.  
- Tự động cập nhật theo chu kỳ hoặc khi phát hiện thay đổi.  
- Gửi **thông báo** về lớp học sắp tới hoặc thay đổi bất thường.  

**Who – Đối tượng sử dụng**  
- Sinh viên HCMUT, đặc biệt là người bận rộn hoặc học nhiều môn trong kỳ.  
- Người muốn quản lý thời gian học tập, thi cử và lịch cá nhân trên cùng một nền tảng.  

**When – Thời điểm áp dụng**  
- Khi bắt đầu học kỳ mới để đồng bộ toàn bộ thời khóa biểu.  
- Khi lịch thi được công bố hoặc cập nhật.  
- Khi có thay đổi đột xuất (chuyển phòng, đổi giờ, nghỉ học).  

---

### Core Feature chốt lại  
Ứng dụng **BKSched** cho phép:  
- **Đăng nhập MyBK & Google Account**.  
- **Đồng bộ tự động** thời khóa biểu & lịch thi.  
- **Nhận thông báo khi có thay đổi**.  
- **Trải nghiệm đơn giản, tối ưu trên mobile.**

---

### Purpose  
Giải quyết vấn đề **thiếu đồng bộ và cảnh báo thay đổi** trong việc quản lý lịch học của sinh viên HCMUT.  
Sinh viên chỉ cần một ứng dụng duy nhất để cập nhật, theo dõi và nhận thông báo lịch học một cách chủ động, mọi lúc mọi nơi.  

---

### Project Goals (SMART)  
- **MVP (0–2 tháng):**  
  - Đăng nhập MyBK + Google Account.  
  - Đồng bộ thời khóa biểu & lịch thi.  
  - Nút “Đồng bộ ngay” + thông báo thay đổi.  
  - UI mobile đơn giản, dễ thao tác.  

- **Thí điểm người dùng (2–4 tháng):**  
  - 50–100 sinh viên thử nghiệm.  
  - Độ chính xác dữ liệu ≥ 95%.  
  - Tỷ lệ retention ≥ 40% sau 1 tháng.  

- **Hiệu năng & trải nghiệm:**  
  - Thời gian đồng bộ < 3s.  
  - Thông báo gửi trong < 1h khi có thay đổi.  
  - Crash-free rate > 98%.  

- **Ràng buộc chi phí:**  
  - Chi phí phát triển & hạ tầng MVP ≤ $50.  

---

### Kết chương  
Từ nhu cầu thực tế của sinh viên Bách khoa trong việc quản lý lịch học và lịch thi, **BKSched** hướng đến việc cung cấp một giải pháp **đơn giản – thông minh – tự động**.  
Ứng dụng không chỉ giúp sinh viên **chủ động hơn với lịch học**, mà còn **tích hợp liền mạch với Google Calendar**, giúp việc học tập và cuộc sống cá nhân trở nên gọn gàng và hiệu quả hơn.
