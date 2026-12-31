# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên:** Đặng Đình Hiếu
- **Lớp:**HN-KS26-CNTT2
- **Link repository:**https://github.com/hieu08-eng/HN-KS26-CNTT2_GDWeb_H01/tree/main
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**chatpt gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file codenhi/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img {`<br>`  width: 100%;`<br>`  height: 300px;`<br>`}` | Ảnh bị kéo giãn hoặc thu nhỏ không đúng tỉ lệ ban đầu. | `img {`<br>`  max-width: 100%;`<br>`  height: auto;`<br>`}` |
| 2 | `@media (min-width: 768) {` | Thiếu đơn vị `px`, khiến trình duyệt không áp dụng quy tắc dành cho màn hình từ 768px. | `@media (min-width: 768px) {` |
| 3 | `.layout {`<br>`  flex-direction: row;`<br>`}`<br><br>`@media (min-width: 1024px) {`<br>`  .layout {`<br>`    flex-direction: column;`<br>`  }`<br>`}` | Bố cục bị ngược yêu cầu. Trên điện thoại các phần nằm ngang, còn trên máy tính lại xếp dọc. | `.layout {`<br>`  display: flex;`<br>`  flex-direction: column;`<br>`}`<br><br>`@media (min-width: 1024px) {`<br>`  .layout {`<br>`    flex-direction: row;`<br>`  }`<br>`}` |
## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 |350|không |
| 768px |2|322|không |
| 1280px |2 | 402 | không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
