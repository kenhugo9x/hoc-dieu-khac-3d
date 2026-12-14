BẢN v1.18.0
- Icon mới: nền tối đặc bo góc, viền vàng #F5C451, tượng bán thân và chữ 3D lớn; PNG 512x512 gắn dạng data URI vào icon, apple-touch-icon và manifest; thay assets/icon-192.png, icon-512.png; thêm assets/icon.svg.
- Header dùng cùng icon thay cho emoji.
- Mỗi bài một ảnh riêng, không còn ảnh trùng giữa các bài. Thêm 2 ảnh minh họa mới: assets/lesson-02-camera-gestures.webp, assets/lesson-13-blender-export-stl.webp.
- Viết lại hướng dẫn 14 bài theo Bước 1, Bước 2…: tên công cụ, thông số gợi ý, bài tập, lỗi thường gặp.
- Giữ nguyên tab, menu Công cụ, accordion, khóa tiến độ sculpt3d-data. Service Worker cache hoc-3d-v18.

BẢN v1.16.0
- Bổ sung ảnh chụp màn hình/mẫu điêu khắc thực tế từ Nomad Sculpt, Blender và Cura; mỗi bài có liên kết nguồn/ghi công.
- Thêm hướng dẫn từng bước, bài tập và lỗi thường gặp cho đủ 14 bài.
- Ảnh tải từ nguồn web khi có Internet; các nội dung bài học vẫn dùng được khi offline, ảnh bên ngoài cần mạng để hiển thị.
- Giữ nguyên lộ trình, dữ liệu tiến độ sculpt3d-data, giao diện và thư viện công cụ.

BẢN v1.15.0
- Thêm 14 hình minh họa SVG riêng, mỗi bài học có một hình đặt ngay trong thẻ bài.
- Hình minh họa hoạt động trong danh sách lộ trình và mục tiến độ.
- Service Worker đã thêm 14 hình vào bộ nhớ ngoại tuyến.
- Giữ nguyên nội dung bài học, nhóm bài, menu, logo và khóa dữ liệu sculpt3d-data.

BẢN v1.14.1 – SỬA LỖI HIỂN THỊ MÃ NGUỒN
- Khôi phục từ mã nguồn sạch v1.13, không dùng đoạn mã chèn sai của v1.14.
- Không còn đoạn JavaScript hiển thị thành chữ ở cuối trang.
- Thanh chọn công cụ riêng không có trong HTML; giữ menu Công cụ xổ xuống trên thanh điều hướng.
- Giữ nguyên cấu trúc assets/ và các đường dẫn hình ảnh, icon.
- Giữ nguyên nội dung bài học, hình minh họa, giao diện, logo và khóa dữ liệu tiến độ sculpt3d-data.
- Cập nhật APP_VERSION, version.json và Service Worker cache.

BẢN v1.13.0
- Gom 49 tệp hình ảnh .webp và icon .png vào thư mục assets/.
- Giữ index.html, manifest.webmanifest, sw.js, version.json và README.txt ở thư mục gốc để GitHub Pages/PWA hoạt động đúng.
- Cập nhật đường dẫn ảnh, icon trong manifest và danh sách cache Service Worker.
- Giữ nguyên nội dung học, hình ảnh, giao diện, logo và khóa dữ liệu tiến độ sculpt3d-data.

Bản v1.12.0
- Xóa thanh chọn công cụ độc lập bên dưới phần mô tả.
- Giữ menu chọn công cụ Anh–Việt gắn với nút Công cụ trên thanh điều hướng.
- Giữ nguyên nội dung bài học, ảnh minh họa, logo, các tab và khóa lưu tiến độ.

Bản v1.11.0
- Bỏ thanh chọn công cụ riêng bên dưới nội dung.
- Gắn mũi tên xổ xuống vào nút Công cụ trên thanh điều hướng; chạm để mở danh sách công cụ Anh–Việt và chọn để cuộn đến hướng dẫn.
- Giữ nguyên nội dung học, logo, ảnh và khóa dữ liệu tiến độ cũ.

HOC DIEU KHAC 3D – WEB APP 1.10

Cap nhat 1.10:
- Them bai huong dan dua anh tham chieu vao Nomad Sculpt.
- Huong dan Import, Reference Image, Transform, Opacity, Overlay va luu Camera View.
- Them bai tap dung silhouette tu anh ngua nhin ngang.
- Tang cache Service Worker len hoc-3d-v9 de nhan tai nguyen moi.
- Giu nguyen khoa localStorage sculpt3d-data de bao toan tien do hoc.

Cach cap nhat GitHub Pages:
1. Giai nen ZIP.
2. Mo repository hoc-dieu-khac-3d > Add file > Upload files.
3. Chon toan bo file trong thu muc giai nen, sau do Commit changes.
4. Cho GitHub Pages deploy; mo lai app co ket noi Internet de kiem tra version.json.

Luu y: Khong xoa du lieu Chrome/app. Reference Image la anh tham chieu tren Background, khong phai mesh 3D.
