# 📅 BKSched – Ứng dụng Đồng bộ Lịch học & Lịch thi MyBK sang Google Calendar  

---

## 1️⃣ Mục đích  

Giải quyết vấn đề **thiếu đồng bộ và cảnh báo thay đổi** trong việc quản lý lịch học của sinh viên **HCMUT**.  
Sinh viên chỉ cần **một ứng dụng duy nhất** để cập nhật, theo dõi và nhận thông báo lịch học **chủ động, mọi lúc mọi nơi**.  

---

## 2️⃣ Vấn đề thực tế & Ý tưởng giải pháp  

Sinh viên **Trường Đại học Bách khoa – ĐHQG TP.HCM (HCMUT)** hằng ngày phải kiểm tra lịch học và lịch thi trên **MyBK**, nhưng hệ thống hiện tại còn nhiều bất tiện:  

- Phải truy cập MyBK thủ công và liên tục để xem lịch.  
- Không có thông báo khi có thay đổi, dễ bỏ lỡ hoặc nhầm lẫn.  
- Không hỗ trợ đồng bộ sang ứng dụng lịch cá nhân (như **Google Calendar**).  
- Giao diện web MyBK chưa tối ưu cho di động.  

➡️ Những bất tiện nhỏ này khiến sinh viên mất thời gian và dễ xảy ra sai sót trong quản lý thời gian học tập.  

**🎯 Giải pháp:**  
**BKSched** ra đời nhằm **tự động đồng bộ thời khóa biểu và lịch thi từ MyBK sang Google Calendar**, phát hiện thay đổi và **gửi thông báo ngay khi có cập nhật**, giúp sinh viên quản lý thời gian hiệu quả hơn.  

---

## 3️⃣ Nguyên nhân & Cơ hội cải thiện  

Hiện chưa có ứng dụng nào hỗ trợ **đồng bộ tự động và phát hiện thay đổi từ MyBK**:  

- MyBK không cung cấp **API mở**, dữ liệu chỉ hiển thị nội bộ.  
- Các công cụ hiện tại (như *BKalendar*) chỉ **nhập dữ liệu ban đầu**, không cập nhật khi lịch thay đổi.  
- Sinh viên vẫn phải **nhập thủ công**, dễ sai sót và mất thời gian.  

💡 **Cơ hội:**  
Đây là **khoảng trống công nghệ rõ ràng**, mở ra tiềm năng cho một giải pháp **đơn giản – tự động – chính xác** như **BKSched**.  

---

## 4️⃣ Thách thức phát triển  

Để hiện thực hóa ý tưởng, nhóm cần vượt qua các **thách thức kỹ thuật và trải nghiệm người dùng**:  

- Kết nối MyBK ổn định **khi không có API chính thức**.  
- **Phát hiện thay đổi** trong dữ liệu lịch học & lịch thi.  
- Gửi **thông báo thời gian thực** nhưng vẫn tiết kiệm năng lượng.  
- **Thiết kế giao diện mobile-first**, rõ ràng và dễ thao tác.  

---

## 5️⃣ Giải pháp & Cách triển khai kỹ thuật  

**BKSched** được xây dựng dựa trên 4 trụ cột chính:  

1. **Đăng nhập tích hợp:** Hỗ trợ cả tài khoản **MyBK** và **Google Account**.  
2. **Đồng bộ tự động:** Dùng **web scraping định kỳ** để lấy dữ liệu mới từ MyBK.  
3. **Phát hiện thay đổi:** So sánh dữ liệu **cũ – mới**, cập nhật ngay khi có sự khác biệt.  
4. **Tích hợp Google Calendar API:** Tự động thêm, sửa, xoá sự kiện tương ứng, đồng thời gửi **push notification** đến người dùng.  

Người dùng cũng có thể chủ động **nhấn “Đồng bộ ngay”** để cập nhật thủ công bất cứ lúc nào.  

---

## 6️⃣ Đối tượng hướng đến & Bối cảnh sử dụng  

**🎯 Đối tượng:**  
- Sinh viên HCMUT – đặc biệt là những người **bận rộn, học nhiều môn**, thường dùng Google Calendar để quản lý thời gian.  

**📱 Bối cảnh sử dụng:**  
- Sau khi đăng ký môn học xong.  
- Khi lịch thi được công bố.  
- Khi trường thay đổi **phòng học, giờ học hoặc lịch thi**.  

**🌍 Phạm vi:**  
Bắt đầu với **sinh viên HCMUT**, và có thể mở rộng cho **các trường khác sử dụng hệ thống MyBK tương tự**.  

---

## 7️⃣ Chức năng cốt lõi (Core Features)  

- 🔐 Đăng nhập **MyBK** & **Google Account**.  
- 🔄 **Đồng bộ tự động** thời khóa biểu và lịch thi.  
- ⚡ **Phát hiện thay đổi** và gửi **thông báo tức thì**.  
- 📱 **Giao diện đơn giản**, thân thiện, tối ưu cho thiết bị di động.  

---

## 8️⃣ Mục tiêu dự án (SMART Goals)  

### 🧩 Giai đoạn MVP (0–2 tháng)  
- Đăng nhập MyBK + Google Account.  
- Đồng bộ thời khóa biểu & lịch thi.  
- Nút **“Đồng bộ ngay”** + thông báo thay đổi.  
- Giao diện mobile đơn giản, rõ ràng.  

### 🚀 Giai đoạn Thí điểm (2–4 tháng)  
- 50–100 sinh viên thử nghiệm.  
- **Độ chính xác dữ liệu ≥ 95%.**  
- **Retention ≥ 40%** sau 1 tháng.  

### ⚙️ Hiệu năng & Trải nghiệm  
- **Thời gian đồng bộ < 3 giây.**  
- **Thông báo gửi trong < 2 giờ** khi có thay đổi.  
- **Crash-free rate > 98%.**  

### 💰 Chi phí ràng buộc  
- Phát triển & hạ tầng MVP ≤ **$50**.  

---

## 9️⃣ Kết luận  

Từ nhu cầu thực tế trong việc quản lý lịch học và lịch thi của sinh viên **HCMUT**, **BKSched** mang đến một công cụ **đồng bộ tự động**, **cảnh báo nhanh**, và **thân thiện với người dùng**.  

Ứng dụng giúp sinh viên **chủ động hơn, tiết kiệm thời gian**, và **quản lý học tập hiệu quả hơn** – hướng tới một trải nghiệm **học tập thông minh, tiện lợi và hiện đại.**
