# Đà Nẵng trong 3 ngày

Website lịch trình tĩnh, không cần backend, cơ sở dữ liệu hay bước build. Các bộ lọc hoạt động trực tiếp trên trang; trạng thái "Đã ghé" được lưu riêng trong trình duyệt bằng `localStorage` và không đồng bộ giữa người dùng.

Cảnh pixel-art tương tác được bật/tắt bằng nút **Bật pixel mode / Trang thường**. Cảnh dựng bằng Three.js tải từ jsDelivr, hỗ trợ kéo hoặc dùng phím mũi tên để xoay, đổi ngày/đêm; chuyển động tự tắt khi trình duyệt bật chế độ giảm chuyển động. Cần kết nối Internet và WebGL để xem cảnh 3D; nếu không, phần lịch trình vẫn hoạt động bình thường.

## Deploy lên GitHub Pages

1. Tạo một repository công khai tên `danang-3-day-itinerary`.
2. Đưa `index.html`, thư mục `.github/workflows/` và file này lên nhánh `main`.
3. Trong **Settings → Pages**, chọn **GitHub Actions** làm nguồn triển khai.
4. Workflow sẽ tự deploy sau mỗi lần cập nhật nhánh `main`. Link sẽ có dạng `https://<username>.github.io/danang-3-day-itinerary/`.

Không cần cài đặt hoặc build ứng dụng: GitHub Pages phục vụ trực tiếp `index.html`.
