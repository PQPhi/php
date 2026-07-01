# So sánh Responsive Design (CSS Thuần) và Bootstrap

Hai file `responsive_demo.html` và `bootstrap_demo.html` được thiết kế để có **giao diện y hệt nhau**: 
- Có 1 header, 3 cột nội dung ở giữa, và 1 footer. 
- Khi thu nhỏ cửa sổ trình duyệt (giả lập điện thoại), 3 cột này sẽ tự động xếp chồng lên nhau.

Dưới đây là nội dung so sánh chi tiết dùng cho bài thuyết trình:

## 1. Điểm giống nhau
- **Mục đích:** Cả 2 đều giúp trang web "thích nghi" (Responsive) trên nhiều kích thước màn hình khác nhau (Desktop, Tablet, Mobile).
- **Kết quả:** Trải nghiệm người dùng được tối ưu, giao diện không bị vỡ hoặc bị nhỏ xíu khi xem trên điện thoại.

## 2. Điểm khác nhau 

| Tiêu chí | File CSS Thuần (Responsive Design) | File Bootstrap |
| :--- | :--- | :--- |
| **Cách làm** | Phải tự code CSS từ đầu. Tự chia cột bằng `Flexbox` và tự viết thẻ `@media` để bắt sự kiện màn hình thu nhỏ. | Không cần viết nhiều CSS. Chỉ cần nhúng thư viện và dùng các "từ khóa" (class) có sẵn như `row`, `col-md-4`. |
| **Tốc độ làm việc** | Chậm hơn, vì phải tự tính toán kích thước, khoảng cách thủ công. | Rất nhanh. Bootstrap đã tính toán sẵn hệ thống lưới (Grid 12 cột) chuẩn mực. |
| **Dung lượng web** | Web cực kỳ nhẹ vì chỉ có vài dòng code CSS của riêng bạn. | Phải tải thêm file thư viện của Bootstrap từ internet (hơi nặng hơn một chút). |
| **Tính ứng dụng** | Giúp người học hiểu sâu bản chất cốt lõi của HTML/CSS. | Được dùng rất nhiều trong thực tế doanh nghiệp để xây dựng web nhanh chóng. |

## 💡 Mẹo khi demo cho giảng viên:
Bạn hãy mở lần lượt 2 file trên trình duyệt, sau đó click chuột phải -> chọn **Inspect (Kiểm tra)** -> bật chế độ xem thiết bị di động, và chỉ cho giảng viên xem đoạn code sau:

1. **Mở file `responsive_demo.html`**:
   - Chỉ vào dòng `@media (max-width: 768px)` và giải thích: 
   > *"Đây là cách chúng ta phải tự bắt kích thước màn hình thủ công để thay đổi giao diện."*

2. **Mở file `bootstrap_demo.html`**:
   - Chỉ vào class `col-md-4` và giải thích: 
   > *"Còn đây là Bootstrap, nó lo hết rồi, class này tự hiểu là trên máy tính chia 3 cột (4/12 phần), còn khi xuống điện thoại nó tự gộp lại thành 1 cột chiếm toàn màn hình."*

---

## 3. Giải thích thêm về một số Class Bootstrap đã dùng
Trong file `bootstrap_demo.html`, chúng ta có dùng một số class có sẵn của Bootstrap để tạo giao diện nhanh:

- **`col-md-4`**:
  - **`col`** (Column): Khai báo đây là một cột.
  - **`md`** (Medium): Kích hoạt giao diện chia cột khi màn hình từ mức trung bình trở lên (laptop, PC).
  - **`4`**: Cột này sẽ chiếm **4 phần** trên tổng số 12 phần chiều ngang của trang web (tương đương 1/3 màn hình).
- **`container`**: Tự động căn giữa nội dung và chừa lề 2 bên cho đẹp.
- **`row`**: Gom các cột lại thành một hàng ngang để hiển thị kề nhau.
- **`shadow-sm`**: Tự động tạo hiệu ứng đổ bóng mờ mờ cho khung chứa nội dung (card) mà không cần tự viết CSS `box-shadow`.
- **`my-4`**, **`mb-3`**: Tạo khoảng cách (margin) trên dưới mà không cần viết CSS `margin` thủ công (`my` = margin y-axis, `mb` = margin bottom).
