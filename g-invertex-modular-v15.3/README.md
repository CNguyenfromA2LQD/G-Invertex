# G-InverTeX v15.3 — Mã nguồn tách module

## Cấu trúc thư mục
- `index.html`: Khung giao diện HTML (tự nạp `styles.css` và 7 file JS theo thứ tự).
- `styles.css`: Toàn bộ giao diện CSS (GeoGebra Classic ngang, UI Cũ cột trái, Dark Mode, Mobile).
- `privacy.html`: Chính sách bảo mật phục vụ Google OAuth.
- `firebase.json`: Cấu hình Firebase Hosting (Site `g-invertex`, đã bật chống cache).
- `js/01-config-math.js`: Cấu hình Google Client ID, nhân Toán học Euclid/Olympiad & bộ phân tích biểu thức.
- `js/02-dag-engine.js`: Bộ máy DAG `GeometryEngine`, khóa nhánh giao điểm & Undo/Redo 300 bước.
- `js/03-renderer-canvas.js`: Camera, lịch vẽ 165 FPS, Canvas Renderer, bắt dính & vẽ tay thông minh.
- `js/04-tools-interaction.js`: Nghịch đảo, tùy chỉnh thanh công cụ tự do, tương tác chuột/cảm ứng & hình mẫu.
- `js/05-exporters-studio.js`: Xuất SVG, Asymptote, TikZ có màu (`xcolor`) & LaTeX/PDF Studio.
- `js/06-storage-drive.js`: Lưu trữ IndexedDB, đồng bộ Google Drive v3 & giải quyết xung đột.
- `js/07-features-ui.js`: Quỹ tích, Macro, Mod màu, Bút nháp/Ảnh/Chữ LaTeX, huy hiệu Admin/Pro, UI Switcher & kéo cửa sổ.
