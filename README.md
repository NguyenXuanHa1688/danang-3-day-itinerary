# Đà Nẵng trong 3 ngày

Website lịch trình tĩnh, không cần backend, cơ sở dữ liệu hay bước build. Các bộ lọc hoạt động trực tiếp trên trang; trạng thái "Đã ghé" được lưu riêng trong trình duyệt bằng `localStorage` và không đồng bộ giữa người dùng.

Thành phố 3D góc nhìn isometric được bật/tắt bằng nút **Lái xe 3D / Trang thường**. Chọn **Ngày 1, Ngày 2** hoặc **Ngày 3** để mở khu vực riêng; các điểm dừng được rải theo từng ngày và đánh số theo thứ tự. Dùng **W A S D**, phím mũi tên hoặc D-pad trên điện thoại để lái xe đến điểm sáng và xem lịch trình khi đến nơi. Trên màn hình hẹp, camera tự zoom gần và bám theo xe; màn hình lớn vẫn hiển thị toàn thành phố. Nút **Ngày/Đêm** đổi ánh sáng trong thành phố.

Cảnh dùng Three.js tải từ jsDelivr và mô hình Kenney từ [Starter Kit City Builder](https://github.com/KenneyNL/Starter-Kit-City-Builder), [Coaster Kit](https://kenney.nl/assets/coaster-kit), City Kit, Roads Kit, Nature Kit và Car Kit. Các mô hình Kenney được phát hành theo CC0; mã nguồn Starter Kit theo MIT. Thông tin giấy phép đi kèm trong `assets/kenney/`.

Tệp `kenney-assets.zip` được workflow giải nén vào `assets/kenney/` trước khi xuất bản GitHub Pages.

## Deploy lên GitHub Pages

1. Tạo một repository công khai tên `danang-3-day-itinerary`.
2. Đưa `index.html`, thư mục `.github/workflows/` và file này lên nhánh `main`.
3. Trong **Settings → Pages**, chọn **GitHub Actions** làm nguồn triển khai.
4. Workflow sẽ tự deploy sau mỗi lần cập nhật nhánh `main`. Link sẽ có dạng `https://<username>.github.io/danang-3-day-itinerary/`.

Không cần cài đặt hoặc build ứng dụng: GitHub Pages phục vụ trực tiếp `index.html`.
