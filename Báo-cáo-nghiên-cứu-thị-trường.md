# Báo cáo so sánh các giải pháp hiện có

### Giải pháp được phân tích
- MyBK (Web / hệ chính thức của trường)  
- BKalendar  
- MyBK Mobile  

---

### Tiêu chí so sánh
| Tiêu chí | Ý nghĩa |
|---|---|
| Độ chính xác khi cập nhật | Hệ thống có phản ánh đúng thay đổi từ trường không |
| Tính tự động | Có tự đồng bộ với lịch cá nhân không |
| Hỗ trợ lịch thi | Có hỗ trợ đồng bộ / hiển thị lịch thi không |
| Thông báo thay đổi | Có gửi cảnh báo khi lịch học/thi thay đổi không |
| Dễ sử dụng | Giao diện trực quan, thao tác nhanh |

---

### Phân tích từng giải pháp

#### 1. MyBK (web / hệ thống chính thức của HCMUT)
**Ưu điểm:**  
- Hệ thống chính thức, dữ liệu gốc từ trường.  
- Độ chính xác cao, cập nhật trực tiếp khi có thay đổi.  

**Hạn chế:**  
- Giao diện calendar chỉ hỗ trợ **desktop**, khi mở trên điện thoại thì bảng thời khóa biểu bị **tràn màn hình**.  
- Nếu dùng chế độ hiển thị như trên desktop (Chrome), chữ trong lịch rất nhỏ, khó đọc.  
- Thông tin hiển thị dưới dạng **bảng**, không phải dạng **lịch trực quan**.  
- Không đồng bộ với Google Calendar.  
- Không có thông báo thay đổi.  
- Server có thể bị nghẽn vào mùa cao điểm (ví dụ: mùa thi, đăng ký học phần).  
<div>
  <img src="https://github.com/user-attachments/assets/1028efe9-50e2-4c56-be9e-1d240c19db65" alt="MyBK screenshot 1" width="250" style="margin-right:10px; vertical-align:top;">
  <img src="https://github.com/user-attachments/assets/9ef9a21b-1f42-44bc-a9b2-916589467a10" alt="MyBK screenshot 2" width="250" style="vertical-align:top;">
</div>
---

#### 2. BKalendar
**Ưu điểm:**  
- Cho phép nhập thời khóa biểu vào Google Calendar.  
- Sau khi nhập, người dùng có thể xem thời khóa biểu trực quan hơn trong Calendar.  

**Hạn chế:**  
- Không hỗ trợ lịch thi.  
- Không tự động cập nhật khi lịch thay đổi.  
- Không có thông báo.  
- **Thao tác phức tạp**: phải nhấn giữ trên MyBK, chọn tất cả, sao chép → dán vào textfield trên BKalendar → chọn tài khoản Google → đợi vài phút đồng bộ → mới thoát được trang.  
<div style="margin-top:12px;">
  <img src="https://github.com/user-attachments/assets/e9a922d0-836f-4ed2-87e3-ad315a48a2e8" alt="BKalendar screenshot" width="250" style="margin-right:10px; vertical-align:top;">
</div>

---

#### 3. MyBK Mobile
**Thông tin:**  
- App do cựu sinh viên phát triển, hiện đã ngừng maintain.  
- Giao diện gần giống MyBK web.  

**Ưu điểm:**  
- Có tích hợp lịch học và lịch thi trực tiếp trong app.  

**Hạn chế:**  
- Không tự động đồng bộ với Google Calendar.  
- Không có thông báo thay đổi.  
- Giao diện hầu như không cải thiện trải nghiệm so với MyBK web.  
<div style="margin-top:12px;">
  <img src="https://github.com/user-attachments/assets/6e533d2b-bee3-4493-8ae4-b37e53e18e16" alt="MyBK Mobile screenshot" width="250" style="vertical-align:top;">
</div>

---

### Bảng so sánh tổng hợp

| Giải pháp | Tự động cập nhật | Hỗ trợ lịch thi | Thông báo thay đổi | Dễ sử dụng | Ưu điểm nổi bật | Hạn chế |
|---|---|---|---|---|---|---|
| MyBK (web) | ✅ (dữ liệu gốc) | ✅ | ❌ | Thấp (chỉ tốt trên PC) | Chính thức, dữ liệu chuẩn | Tràn màn hình trên mobile, khó đọc, dạng bảng, không đồng bộ |
| BKalendar | ❌ | ❌ | ❌ | Thấp (thao tác phức tạp) | Đồng bộ được vào Google Calendar | Không lịch thi, không cập nhật, thao tác nhiều bước |
| MyBK Mobile | ❌ | ✅ | ❌ | TB | Có lịch học & thi trong app | Không đồng bộ, UI không cải thiện, ngừng maintain |

---

### Kết luận & khoảng trống
- Không có ứng dụng nào hiện tại giải quyết đồng thời: **đồng bộ tự động** + **lịch thi** + **cảnh báo thay đổi** + **giao diện mobile tối ưu**.  
- MyBK chính thức đáng tin cậy nhưng bất tiện trên mobile, thiếu đồng bộ & thông báo.  
- BKalendar hỗ trợ nhập vào Google Calendar nhưng thao tác phức tạp, không lịch thi, không cập nhật tự động.  
- MyBK Mobile không còn maintain, giao diện gần giống web, thiếu tính năng hiện đại.  

**Khoảng trống:**  
Cần một ứng dụng mới có:  
- Đồng bộ tự động với Google Calendar.  
- Hỗ trợ cả thời khóa biểu và lịch thi.  
- Cảnh báo thay đổi (push notification).  
- Giao diện tối ưu cho điện thoại, trực quan và dễ dùng.  
