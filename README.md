# Cây Kí Ức 🌳

Trang web "Cây kí ức" để tổng kết cuối năm cho các bạn nhỏ — treo ảnh kỉ niệm lên cây, click vào để xem, có hiệu ứng lá rơi và nhạc nền.

## 2 phiên bản trong repo

| File | Mô tả | Chạy bằng |
|---|---|---|
| [`index.html`](./index.html) | Bản 2D — SVG cây + CSS animation | Mở trực tiếp bằng browser |
| [`index-3d.html`](./index-3d.html) | Bản 3D — Three.js, có thể xoay/zoom vào trong tán | Mở bằng browser (cần Internet lần đầu để tải Three.js từ CDN) |

## Tính năng

- ➕ **Thêm kỉ niệm**: kéo thả nhiều ảnh, mỗi ảnh có lời nhắn (tùy chọn) — ảnh tự động resize và lưu local trong trình duyệt
- 🌿 **Lá đung đưa + rơi**: bản 3D có ambient drift (vài lá rơi tự nhiên), bấm nút "🍃 Lá rơi" để toàn bộ lá rơi xuống lộ ảnh
- 🖼 **Click ảnh** → fullscreen với prev/next, phím ←/→/Esc
- 🎵 **Nhạc nền**: tải lên file mp3/wav, toggle phát/dừng
- ⛶ **Toàn màn hình**: dùng khi chiếu lên màn hình lớp
- 🔄 **Reset**: xóa toàn bộ kỉ niệm

## Lưu trữ

- Ảnh + nhạc lưu local trong **IndexedDB** của trình duyệt
- Mở từ trình duyệt khác hoặc máy khác → data không có (dữ liệu không sync)
- Đổi browser/máy = phải upload lại

## Triển khai

Có thể deploy lên GitHub Pages, Netlify, Vercel. Tất cả trong 1 file HTML duy nhất, không cần build.

Để dùng `index-3d.html` làm trang mặc định trên GitHub Pages, đổi tên: `index.html → index-2d.html` và `index-3d.html → index.html`.
