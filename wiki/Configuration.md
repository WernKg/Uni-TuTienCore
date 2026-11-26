# ⚙️ Cấu Hình — UniTuTien-Core

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)


- **Thư mục dữ liệu trên server:** `plugins/UniTuTien-Core/`
- **Lớp khởi chạy (`main`):** `com.unimc.unitutien.UniTuTienPlugin`

## Các tệp cấu hình chính

- `alchemist_ranks.yml`
- `alchemy.yml`
- `beasts.yml`
- `bloodlines.yml`
- `config.yml`
- `daopaths.yml`
- `divine_sense.yml`
- `forging.yml`
- `gui.yml`
- `injuries.yml`
- `items.yml`
- `messages.yml`
- `physiques.yml`
- `realms.yml`
- `runes.yml`
- `souls.yml`
- `techniques.yml`
- `tribulations.yml`

## Thư mục con

- `userdata/`

## Lưu ý tối ưu & vận hành

- Sao lưu thư mục dữ liệu trước khi chỉnh sửa cấu hình trên production.
- Giữ `performance.particle-optimization: true` và `cultivation.animation.render_distance: 14.0` khi đông người chơi.
- Khuyến khích người chơi dùng `/tutien hieuung minhtoi` khi đánh Boss Thế Giới hoặc ở khu vực đông người để giữ FPS ổn định.
- Chế độ lưu dữ liệu đã hỗ trợ preload bất đồng bộ + ghi file nguyên tử (`.tmp -> ATOMIC_MOVE`).
