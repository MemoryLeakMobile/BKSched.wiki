# Đăng nhập

<img width="1022" height="2588" alt="User Flow with Decision Diamonds" src="https://github.com/user-attachments/assets/eadbfc8d-740d-49e6-ab98-067c936805e7" />

### Description  
| Mục | Nội dung |  
|------|-----------|  
| **Tên chức năng** | Đăng nhập MyBK và liên kết Google Calendar |  
| **Mô tả (Description)** | Người dùng mở ứng dụng và tiến hành đăng nhập vào hệ thống MyBK bằng BKNetID. Nếu đăng nhập thất bại, ứng dụng cho phép đăng nhập bằng tài khoản Google để đồng bộ dữ liệu. Sau khi xác thực Google thành công, hệ thống hoàn tất liên kết và lưu trạng thái đăng nhập. |  
| **Tác nhân (Actors)** | Người dùng (User) |  
| **Tiền điều kiện (Preconditions)** | Ứng dụng đã cài đặt, có kết nối Internet; người dùng có tài khoản MyBK hoặc tài khoản Google. |  
| **Kích hoạt (Trigger)** | Người dùng mở ứng dụng và chọn đăng nhập để truy cập hoặc đồng bộ dữ liệu thời khóa biểu. |  
| **Hậu điều kiện (Postconditions)** | 1️⃣ Đăng nhập MyBK thành công → hệ thống lưu token đăng nhập. <br> 2️⃣ Nếu xác thực Google thành công → hệ thống lưu quyền truy cập Calendar. <br> 3️⃣ Người dùng vào màn hình chính sau khi hoàn tất đăng nhập. |  

---

### Luồng Chính (Main Flow)
1. Người dùng mở ứng dụng.  
2. Hệ thống hiển thị tùy chọn **Đăng nhập MyBK**.  
3. Người dùng nhập **BKNetID** và **mật khẩu**.  
4. Hệ thống kiểm tra thông tin đăng nhập:  
   - Nếu **đăng nhập thành công**, tiếp tục đến bước hoàn tất.  
   - Nếu **thất bại**, hiển thị lỗi và cho phép đăng nhập bằng **Google**.  
5. Người dùng chọn **Đăng nhập Google**.  
6. Chọn tài khoản Google mong muốn.  
7. Hệ thống thực hiện xác thực Google:  
   - Nếu **thành công**, hoàn tất quá trình đăng nhập và lưu quyền truy cập.  
   - Nếu **thất bại**, yêu cầu người dùng cấp quyền lại.  
8. Sau khi hoàn tất, hệ thống đưa người dùng đến giao diện chính.

---

### Luồng Ngoại Lệ / Lỗi (Alternate / Error Flow)
- ❌ **Sai thông tin MyBK:** Hiển thị thông báo lỗi → người dùng nhập lại.  
- ⚠️ **Đăng nhập Google thất bại:** Hiển thị yêu cầu cấp quyền lại.  
- 📶 **Mất kết nối mạng:** Hiển thị thông báo “Không có kết nối” → cho phép thử lại.  
- 🚫 **Từ chối cấp quyền Google:** Hệ thống yêu cầu cấp quyền lại hoặc bỏ qua đồng bộ.  
- 🧩 **Lỗi không xác định:** Hiển thị thông báo ngắn “Đăng nhập thất bại, vui lòng thử lại sau.”  

# Đồng bộ lịch và thông báo


<img width="1144" height="3305" alt="Auto Sync Flow with Manual Sync Option (1)" src="https://github.com/user-attachments/assets/b08459bd-72d7-439a-82bc-06fed9cf06a4" />
