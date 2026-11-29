# ⚙️ Cấu Hình & Vận Hành — UniTuTien-Core

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

- **Thư mục dữ liệu trên server:** `plugins/UniTuTien-Core/`
- **Lớp khởi chạy (`main`):** `com.unimc.unitutien.UniTuTienPlugin`
- **Thư mục lưu dữ liệu người chơi:** `userdata/` (tải trước bất đồng bộ khi đăng nhập và ghi nguyên tử `.tmp -> ATOMIC_MOVE` mỗi `5 phút`).

## Toàn Bộ 20 Tệp Cấu Hình `.yml`

| Tệp cấu hình | Nội dung quản lý |
| :--- | :--- |
| `config.yml` | Lưu trữ, Thổ Nạp, Đan Độc, Hiệu năng, MMOCore/MMOItems, Thiên Kiếp, Uy Áp, Ngự Kiếm/Ngự Không, ModelEngine, Hào Quang, PacketRateMonitor |
| `realms.yml` | 78 Đại Cảnh Giới (Tier 1–16), hệ số tiểu cảnh và cơ chế Thôn Phệ Thú Tộc |
| `bloodlines.yml` | 14 Huyết Mạch, 7 điều kiện Tẩy Luyện & 4 bậc tiến hóa Độ Thuần Khiết |
| `physiques.yml` | 18 Thể Chất, chuỗi tiến hóa & ánh xạ class MMOCore |
| `daopaths.yml` | 6 Đạo Lộ cơ bản & 3 Đạo Lộ dung hợp |
| `runes.yml` | 8 Cổ Tự Đạo Văn, chi phí nâng cấp Cấp 2–5, 3 Ma Trận Cộng Hưởng & tỉ lệ rơi |
| `techniques.yml` | 76 Công Pháp & Võ Kỹ, hệ số 4 bậc thành thạo, tốc độ thổ nạp nội tại |
| `ngo_dao.yml` | Bảng 6 bậc Ngộ Tính (1–100), tốc độ Ngộ Đạo, Tâm Ma, Thục Luyện & 4 vật phẩm Ngộ Đạo |
| `alchemy.yml` | 7 Đan Phương Luyện Đan |
| `alchemist_ranks.yml` | 10 Cấp Luyện Dược Sư (`Nhập Môn` → `Cửu Phẩm Đan Đế`) |
| `souls.yml` | 5 Cảnh Giới Thần Hồn & 3 loại Hồn Tinh |
| `forging.yml` | 5 công thức Luyện Khí Pháp Bảo |
| `beasts.yml` | 3 Yêu Thú / Linh Thú thuần hóa |
| `divine_sense.yml` | Cường độ Thần Thức, tầm quét Tier 0–16, Ẩn Khí Ngụy Trang & phát hiện Boss |
| `injuries.yml` | 5 cấp Thương Thế, 4 nguyên nhân & 4 phương pháp trị liệu |
| `items.yml` | 15 Vật Phẩm Tu Tiên lõi (Linh Thạch, Tiên Huyết, Ma Huyết, Linh Đan, Trứng...) |
| `tribulations.yml` | Cấu hình Lôi Kiếp, Tâm Ma, Luật đứng yên 6m, thời tiết & broadcast |
| `gui.yml` & `gui_layout.yml` | Bố cục 11 giao diện GUI và bảng cắt tile 2x HD ItemsAdder |
| `messages.yml` | Toàn bộ chuỗi thông báo MiniMessage & ActionBar tiếng Việt |

## Thiết Lập Vận Hành & Tối Ưu Hiện Tại

- **Chế độ thân người 3D (`model-engine.player-body.mode`):** `LIMB` (giữ nguyên skin người chơi khi Thổ Nạp, Ngự Kiếm, Độ Kiếp; đổi sang `VANILLA` nếu muốn giữ nguyên nhân vật thật).
- **Tối ưu hiệu năng:** `particle-optimization: True`, `gui-click-cooldown-ms: 250ms`, `render_distance: 14.0m`.
- **Giám sát gói tin (`PacketRateMonitor`):** Ghi log khi người chơi gửi vượt `200 gói/giây` (chống kick quá tải gói tin của Paper ở ngưỡng 500 gói/giây).
- **Mẹo FPS cho người chơi:** Dùng `/tutien hieuung minhtoi` khi đánh Boss Thế Giới hoặc ở nơi đông người.
