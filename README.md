# HIV Care Desk – Trạm Y tế phường Bình Lợi Trung

Website tĩnh HTML/CSS/JavaScript, có thể triển khai bằng GitHub Pages.

## Cấu trúc
- `index.html`: trang chính
- `styles.css`: giao diện responsive
- `app.js`: dữ liệu tra cứu và chức năng tìm kiếm/lọc
- `assets/logo-tram-y-te.png`: nhận diện Trạm Y tế phường Bình Lợi Trung
- `references/5968-QD-BYT-2021.pdf`: tài liệu người dùng cung cấp
- `references/4067-QD-BYT-2021.doc`: tài liệu người dùng cung cấp

## Đưa lên GitHub Pages
1. Giải nén ZIP trên máy tính.
2. Mở repository `https://github.com/ipapi1312-prog/Dieu-tri-ARV`.
3. Chọn **Add file → Upload files**.
4. Mở thư mục `HIV-Care-Desk` đã giải nén, chọn toàn bộ NỘI DUNG bên trong (không chọn thư mục cha).
5. Kéo thả `index.html`, `styles.css`, `app.js`, `assets/`, `references/` vào vùng upload ở thư mục gốc repository.
6. Commit changes vào nhánh `main`.
7. Vào Settings → Pages, chọn Deploy from a branch, `main`, `/(root)`.
8. Đợi deployment hoàn tất rồi mở `https://ipapi1312-prog.github.io/Dieu-tri-ARV/`.

## Phạm vi và an toàn chuyên môn
Bản này đã có thư viện tình huống với nội dung trích yếu được kiểm tra từ Quyết định 5968/QĐ-BYT ngày 31/12/2021 và Quyết định 4067/QĐ-BYT ngày 24/08/2021. Một số tình huống đã có thông tin phác đồ cụ thể (ARV bậc một, PEP, PrEP, bậc hai, lao tiềm ẩn); các mục suy thận, nhiễm trùng cơ hội, cửa sổ xét nghiệm... chỉ hiển thị nội dung được tài liệu hỗ trợ và nêu rõ phần cần tra phụ lục/hướng dẫn chuyên khoa.

Đây là công cụ tham khảo, không phải hệ thống kê đơn hay quyết định điều trị tự động. Trước khi sử dụng lâm sàng, cần đối chiếu toàn văn và phụ lục, rà soát hiệu lực văn bản và cập nhật hướng dẫn mới, kiểm tra độc lập bởi người phụ trách chuyên môn. Không nhập hoặc lưu thông tin định danh người bệnh.


## Giao diện phiên bản 1.2
- Chuyển font chữ sang Arial/Segoe UI, tăng cỡ chữ và khoảng cách dòng để dễ đọc.
- Giữ nền tổng thể màu trắng, dùng xanh y tế nhạt cho vùng nhấn.
- Tối ưu cỡ chữ trên điện thoại.


## Cập nhật v1.4
Tải toàn bộ nội dung thư mục này lên thư mục gốc của GitHub Pages, ghi đè các file cùng tên. Giữ nguyên thư mục references và assets. `index.html`, `app.js`, `styles.css` phải cùng nằm ở thư mục gốc.
