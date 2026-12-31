# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:**Bùi Quang Huy
- **Lớp:**CNTT3
- **Link repository:**https://github.com/CapNoob1995/HN-KS26-CNTT3_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/NEhNhjJMEmFr

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | height: 300px; (trong img) | Ở mọi bề rộng (320px–1400px), ảnh bị ép chiều cao cố định nên méo/cắt tỉ lệ, không co giãn đúng chuẩn height: auto. | Đổi thành height: auto; (kết hợp max-width: 100%;). |
| 2 | @media (min-width: 768) | Thiếu đơn vị px nên media query không hợp lệ; từ 768px trở lên .hero và .card không chuyển sang nằm ngang, ảnh vẫn rộng 100%. | Đổi thành @media (min-width: 768px). |
| 3 | flex-basis: 50%; (trong .card ở @media (min-width: 1024px)) | Ở >= 1024px, kết hợp gap khiến 2 thẻ không khớp flex-basis: 48% theo đề bài và dễ tràn hàng/lệch nhịp chia cột. | Đổi thành flex-basis: 48%; (hoặc calc(50% - ...) nếu cần khớp chính xác với gap). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 351px | Không |
| 768px | 1 | 691px | Không |
| 1280px | 2 | 547px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
