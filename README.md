# Vườn Xanh — Trang tĩnh nông sản sạch (Bootstrap 5)

Website tĩnh 1 trang về nông sản sạch, tông xanh lá. Chỉ dùng **HTML + CSS + Bootstrap 5.3.3 + Bootstrap Icons 1.11.3** (đã để sẵn trong `assets/vendor/`) — **không JavaScript, không npm, không backend**.

## 1. Cách chạy

- Nháy đúp `index.html` để mở bằng Chrome / Edge / Cốc Cốc (chạy trực tiếp qua `file://` vẫn được).
- Hoặc mở thư mục `WebNongSanSach_Bootstrap` bằng VS Code, chuột phải `index.html` → **Open with Live Server**.

## 2. Nội dung trang (1 trang, cuộn dọc)

1. **Navbar** (dính đầu trang): logo + menu Vì sao chọn / Sản phẩm / Liên hệ.
2. **Hero**: tiêu đề, mô tả, 2 nút bấm, ảnh chụp thật ruộng rau xanh.
3. **Vì sao chọn Vườn Xanh**: 4 thẻ cam kết.
4. **Sản phẩm theo mùa**: 4 sản phẩm (rau ăn lá, củ quả, trái cây, gạo & đặc sản) dạng thẻ Bootstrap, có giá và giá gạch.
5. **Liên hệ**: thông tin liên hệ + nút gọi điện / gửi email.
6. **Footer**: giới thiệu, liên kết nhanh, thông tin liên hệ.

## 3. Cấu trúc thư mục

```
WebNongSanSach_Bootstrap/
├── index.html                 # Toàn bộ nội dung trang
├── css/style.css              # Style riêng (biến màu trong :root)
├── images/                    # Ảnh chụp thật JPG (hero, 4 sản phẩm) + favicon SVG
├── assets/vendor/             # Bootstrap 5.3.3 + Bootstrap Icons (bản local)
└── README.md
```

## 4. Ghi chú

- **Không có JavaScript:** không lọc, không modal, không form — mọi tương tác chỉ là liên kết neo (`#san-pham`), nút gọi điện (`tel:`) và email (`mailto:`).
- **Ảnh** là ảnh chụp thật (JPG) trong `images/` — muốn đổi ảnh chỉ cần thay file cùng tên (nên giữ đúng tỉ lệ: sản phẩm 4:3, hero 5:4).
- **Font** dùng Google Fonts (Be Vietnam Pro + Lora); không có Internet trang vẫn chạy với font hệ thống.
- **Màu chủ đạo** đổi trong `css/style.css` mục `:root` (ví dụ `--vx-700: #1e7a46;`).

## 5. Sửa nhanh vài chỗ hay hỏi

| Muốn sửa | Ở đâu |
|---|---|
| Tên quán / logo chữ | `index.html` — `.brand-text` (navbar, footer) |
| Màu chính, màu nền | `css/style.css` — `:root` (`--vx-700`, `--vx-50`, `--vx-900`...) |
| Sản phẩm (tên, mô tả, giá) | `index.html` — trong `#san-pham`, mỗi sản phẩm là 1 thẻ `.product-card` |
| Thêm sản phẩm | chép 1 khối `<div class="col-sm-6 col-lg-3">…</div>` trong `#san-pham`, sửa chữ + ảnh + giá |
| Số điện thoại / địa chỉ / email | `index.html` — khối Liên hệ + Footer (và `tel:` / `mailto:` tương ứng) |
| Ảnh sản phẩm / hero | `images/` — thay file cùng tên (`hero.jpg`, `rau-cai-xanh.jpg`...) |

## 6. Nguồn ảnh (Wikimedia Commons)

Ảnh dùng cho mục đích minh hoạ học tập, tải từ Wikimedia Commons và cắt lại cho vừa khung:

| Ảnh trong bài | Tác giả | Giấy phép | Trang gốc |
|---|---|---|---|
| `hero.jpg` | At by At | CC BY-SA 3.0 | <https://commons.wikimedia.org/wiki/File:Nantan_Goma_Green_Vegetable_Farms_2009-11.JPG> |
| `rau-cai-xanh.jpg` | Biswarup Ganguly | CC BY 3.0 | <https://commons.wikimedia.org/wiki/File:Leafy_Vegetables_Vending_-_Howrah_2011-01-08_9904.JPG> |
| `ca-chua-bi.jpg` | George Chernilevsky | CC BY 4.0 | <https://commons.wikimedia.org/wiki/File:Tomatoes_in_basket_2026_G3.jpg> |
| `cam-sanh.jpg` | André Loconte | CC BY-SA 3.0 | <https://commons.wikimedia.org/wiki/File:20120628_panier-oranges.jpg> |
| `gao-lut.jpg` | ProjectManhattan | CC BY-SA 3.0 | <https://commons.wikimedia.org/wiki/File:Brown_rice_2.jpg> |

Ảnh CC BY-SA khi dùng lại cần giữ ghi công tác giả + giấy phép (đã ghi ở bảng này và dòng cuối footer).
