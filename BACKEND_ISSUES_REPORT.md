# 🔴 Báo cáo các vấn đề Backend API

**Ngày:** 16/01/2026  
**Người báo cáo:** Frontend Team  
**Mức độ ưu tiên:** Cao  
**Ảnh hưởng:** Chức năng Bản đồ (Map), Luồng đặt phòng cho khách (Guest Booking Flow)

---

## Vấn đề #1: Dữ liệu tọa độ nhà không hợp lệ

### Mô tả
Tọa độ vị trí của các căn nhà đang bị phân tán khắp thế giới hoặc chứa các giá trị thử nghiệm (test values) không hợp lệ, khiến bản đồ không thể sử dụng được.

### Các vấn đề dữ liệu hiện tại

| House ID | Latitude (Vĩ độ) | Longitude (Kinh độ) | Vấn đề |
|----------|----------|-----------|---------|
| `019bb9178...` | 4541 | 4542 | ❌ Không hợp lệ (Vĩ độ tối đa là 90) |
| `019bb65b...` | 33523 | 45323235 | ❌ Không hợp lệ |
| `019bb65d...` | 456 | 54545 | ❌ Không hợp lệ |
| Nhiều nhà | `null` | `null` | ❌ Không có vị trí |

### Phạm vi tọa độ hợp lệ
- **Vĩ độ (Latitude):** -90 đến +90
- **Kinh độ (Longitude):** -180 đến +180

### Ảnh hưởng
- Bản đồ không thể tập trung (focus) vào một khu vực cụ thể.
- Các biểu tượng (markers) xuất hiện rải rác trên toàn thế giới.
- Trải nghiệm người dùng bị hỏng hoàn toàn.

### Đề xuất sửa đổi
1. **Kiểm tra dữ liệu (Validation):** Thêm kiểm tra ở phía server để từ chối các tọa độ nằm ngoài phạm vi hợp lệ.
2. **Xác định vùng dịch vụ:** Tất cả các căn nhà nên có tọa độ nằm trong khu vực hoạt động của Coast Life.
3. **Trường bắt buộc:** Đặt `location` là trường bắt buộc HOẶC xử lý giá trị null một cách hợp lý.

---

## Vấn đề #2: Thiếu dữ liệu ranh giới (Polygon/Polyline) cho Communities

### Mô tả
Frontend cần vẽ các đường **polyline/polygon** trên bản đồ để hiển thị ranh giới của các Cộng đồng (Communities), nhưng API hiện không trả về dữ liệu này.

### Phản hồi Community hiện tại
```json
{
  "id": "uuid",
  "communityCode": "Community 01",
  "communityName": "Name 01",
  "description": "..."
}
```

### Phản hồi Community mong đợi (kèm dữ liệu ranh giới)
```json
{
  "id": "uuid",
  "communityCode": "Community 01",
  "communityName": "Name 01",
  "description": "...",
  "location": {
    "center": { "latitude": 32.364, "longitude": -88.703 },
    "boundary": [
      { "latitude": 32.40, "longitude": -88.75 },
      { "latitude": 32.40, "longitude": -88.65 },
      { "latitude": 32.32, "longitude": -88.65 },
      { "latitude": 32.32, "longitude": -88.75 }
    ]
  }
}
```

### Các trường dữ liệu yêu cầu
| Trường | Kiểu dữ liệu | Mô tả |
|-------|------|-------------|
| `location.center` | `{ latitude, longitude }` | Điểm trung tâm của cộng đồng để tập trung bản đồ |
| `location.boundary` | `Array<{ latitude, longitude }>` | Các điểm của đa giác để vẽ đường bao quanh cộng đồng |

---

## Vấn đề #3: Yêu cầu xác thực khi đặt phòng cho khách (Guest Booking)

### Mô tả
Theo đặc tả, người dùng có thể đặt phòng **mà không cần đăng nhập**. Tuy nhiên, các endpoint sau hiện tại yêu cầu phải xác thực (Auth):

| Endpoint | Phương thức | Auth hiện tại | Auth yêu cầu |
|----------|--------|--------------|---------------|
| `/api/LeaseInfos/add-lease-info` | POST | ✅ Bắt buộc | ❌ Nên là tùy chọn (Optional) |
| `/api/Files/get-presigned-url` | POST | ✅ Bắt buộc | ❌ Nên là tùy chọn |

### Hành vi hiện tại
- Khách nhấn "Rent Now" → Điền form → Gửi → **401 Unauthorized** ❌

### Hành vi mong đợi
1. Khách gửi thông tin đặt phòng kèm email/số điện thoại/tên.
2. Backend tạo một bản ghi "shadow user" với `isRegistered = false`.
3. Đơn đặt phòng được liên kết với shadow user này.
4. Khách nhận được mã đặt phòng.
5. Sau đó, khách có thể "kích hoạt" tài khoản bằng cách thiết lập mật khẩu.

### Đề xuất sửa đổi
1. Loại bỏ yêu cầu xác thực khỏi endpoint `add-lease-info`.
2. Loại bỏ yêu cầu xác thực khỏi `get-presigned-url` (để tải lên chữ ký).
3. Backend xử lý việc tạo shadow user nội bộ khi có thông tin `tenantEmail`.

---

## Vấn đề #4: API trả về dữ liệu thử nghiệm/rác (Test/Dummy Data)

### Ví dụ
```json
{
  "houseNumber": "string",
  "address": "string",
  "description": "string",
  "doorCode": "string",
  "rentPrice": 0.00,
  "bed": 0,
  "bath": 0
}
```

### Ảnh hưởng
- Giao diện hiển thị dữ liệu không có ý nghĩa.
- Khó khăn trong việc kiểm thử các luồng người dùng thực tế.

### Đề xuất sửa đổi
- Làm sạch dữ liệu thử nghiệm khỏi database production/staging.
- Thêm dữ liệu mẫu (seed data) với các giá trị thực tế.

---

## Tóm tắt các thay đổi API yêu cầu

### Ưu tiên cao
- [ ] Kiểm tra tọa độ nhà (từ chối vĩ độ/kinh độ không hợp lệ).
- [ ] Thêm dữ liệu đa giác `boundary` vào model Community.
- [ ] Loại bỏ yêu cầu Auth khỏi endpoint `add-lease-info`.
- [ ] Loại bỏ yêu cầu Auth khỏi endpoint `get-presigned-url`.

### Ưu tiên trung bình
- [ ] Thêm vị trí `center` vào model Community.
- [ ] Làm sạch dữ liệu thử nghiệm/rác.
- [ ] Đặt `location` là trường bắt buộc trong House.

### Ưu điểm bổ sung (Nice to Have)
- [ ] Thêm các tham số lọc vào `/get-all-houses` (vídụ: `?communityId=xxx&bounds=lat1,lng1,lat2,lng2`).

---

## Liên hệ
Vui lòng liên hệ với đội ngũ Frontend nếu cần làm rõ bất kỳ vấn đề nào trong số này.
