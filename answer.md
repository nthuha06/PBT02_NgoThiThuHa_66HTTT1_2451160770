# PHẦN A - LÝ THUYẾT
## CÂU A1 - Input Types
1. type = "email" → Ô nhập text, tự kiểm tra có @ → Dùng cho đăng ký tài khoản  
2. type = "password" → Ẩn ký tự khi nhập → Dùng nhập mật khẩu  
3. type = "number" → Ô nhập số có nút tăng giảm → Nhập số lượng sản phẩm  
4. type = "date" → Hiển thị lịch → Chọn ngày sinh  
5. type = "tel" → Ô nhập số điện thoại → Nhập SĐT  
6. type = "url" → Kiểm tra định dạng URL → Nhập website  
7. type = "checkbox" → Tick nhiều lựa chọn → Đồng ý điều khoản  
8. type = "radio" → Chọn 1 trong nhiều → Giới tính  
9. type = "range" → Thanh kéo → Chọn mức giá 
10. type = "file" → Upload file → Upload ảnh sản phẩm 

## CÂU A2 - Validation Attributes
TH1: required, value=""
-> Không submit được (Vì required bắt buộc nhập, không cho phép rỗng)
TH2: type="email", value="abc" 
-> Không submit được (Vì sai format email không có @)
TH3: min=1 max=10, value=15
-> Không submit được (Vì vượt max)
TH4: pattern="[0-9]{10}", value="abc123"
-> Không submit được (Vì không đủ 10 chữ số)
TH5: minlength=8 value="123"
-> Không submit được (Vì độ dài <8 ký tự)
Kết quả validation: Kết quả đúng với dự đoán

## CÂU A3 - Accessibility
- `<label for="email">` quan trọng cho người dùng screen reader vì: 
+ Giúp screen reader đọc đúng input
+ Click label → focus input
- `<fieldset>` + `<legend>` dùng khi:
+ Nhóm các input liên quan
+ Ví dụ: Thông tin tài khoản
`<fieldset>`
    `<legend>`Thông tin tài khoản`</legend>`
    `<label for = "email">`Email:`</label>`
    `<input type = "email" id = "email" name ="email" required placeholder = "you@gmail.com">`
`</fieldset>`
- aria-label dùng khi không có label hiển thị
- Không nên dùng aria-label khi đã có `<label>` vì sẽ trùng thông tin gây rối cho người đọc

## CÂU A4 - Media
- loading="lazy" 
+ Ảnh chỉ được load khi gần cuộn tới, giúp tăng tốc độ load và cải thiện hiệu năng 
+ Không nên dùng khi nó là ảnh quan trọng (ví dụ: Banner đầu trang)

- Nên cung cấp nhiều `<source>` trong thẻ `<video>` vì nó đảm bảo tính tương thích trình duyệt. Format video web phổ biến: MP4, WebM, Ogg

- Thuộc tính alt dùng để: mô tả ảnh cho screen reader, hiển thị khi ảnh lỗi 
Alt tốt cho 3 trường hợp:
+ Ảnh sản phẩm iPhone 16: alt="Điện thoại iPhone 16 màu titan"
+ Ảnh trang trí (decorative): alt=""
+ Ảnh biểu đồ doanh thu Q1/2026: alt="Biểu đồ cột thể hiện doanh thu Quý 1 năm 2026 đạt 500 tỷ đồng, tăng 15% so với cùng kỳ năm trước"

## CÂU A5 - So sánh `<figure>` và `<img>`
- Cách 1 (`<img>`): Dùng khi ảnh đơn giản, ví dụ: Icon sản phẩm, avatar người dùng
- Cách 2 (`<figure>`): Dùng khi có mô tả, ví dụ: Ảnh sản phẩm có giá, bài blog

# PHẦN C - PHÂN TÍCH VÀ SUY LUẬN
## CÂU C1 - Debug Form
Lỗi 1: Không có `<label for>` cho ô Tên, vi phạm accessibility 
Sửa:
`<label for="name">`Tên:`</label>`
`<input type="text" id="name" name="name" required>`
Lỗi 2: Email không có label và không required, User có thể bỏ trống 
Sửa:
`<label for="email">`Email:`</label>`
`<input type="email" id="email" name="email" required placeholder="Email của bạn">`
Lỗi 3: Password không có validation, Không có minlength 
Sửa:
`<label for="pass">Mật khẩu:</label>`
`<input type="password" id="pass" name="pass" required minlength="8">`
Lỗi 4: Confirm password không có label,name, id, không dùng được dữ liệu 
Sửa:
`<label for="confirm">Nhập lại mật khẩu:</label>`
`<input type="password" id="confirm" name="confirm" required>`
Lỗi 5: Phone dùng type="text", không có validation 
Sửa:
`<label for="phone">Phone:</label>`
<`input type="tel" id="phone" name="phone" pattern="[0-9]{10}" placeholder="0901234567">`
Lỗi 6: `<select>` không có label, Người dùng không hiểu 
Sửa;
`<label for="city">Thành phố:</label>`
`<select id="city" name="city">`
Lỗi 7: Checkbox thiếu input, không thể tick 
Sửa:
`<label>`
    `<input type="checkbox" name="agree" required>`
    Tôi đồng ý điều khoản
`</label>`
Lỗi 8: Lỗi 8: Submit dùng `<input>`, dùng `<button>`
Sửa:
`<button type="submit">Gửi</button>`

## CÂU C2 - Thiết kế chiến lược Validation
- Viết pattern regex cho CMND/CCCD và Số tài khoản
+ CMND/CCCD
^[0-9]{12}$
+ Số tài khoản
^[0-9]{10,15}$
- HTML5 validation chưa đủ an toàn cho ứng dụng ngân hàng. Vì có thể bị bypass, không xử lý logic nghiệp vụ, Không kiểm tra phía server, luôn phải validate lại ở backend.
- 3 loại validation mà HTML5 không thể làm được là: 
+ So sánh giữa nhiều field 
+ Kiểm tra dữ liệu trong database 
+ Validation logic phức tạp
- 2 rủi ro bảo mật nếu chỉ validate trên Frontend mà không validate Backend là: 
+ Injection (tấn công dữ liệu) 
+ Dữ liệu sai vẫn được lưu

# PHẦN D - Video thực hành OBS
Link video: https://youtu.be/vN3b9BpJOmY