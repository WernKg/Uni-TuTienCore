# 🔌 Placeholders & Tích Hợp — UniTuTien-AbodeSect

← [Quay lại Trang chủ Wiki](Home.md) | [🎮 Cẩm nang Gameplay](Gameplay-Guide.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

## Phụ Thuộc (Dependencies)

- **Bắt buộc (`depend`):** [UniTuTien-Core](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Home.md)
- **Tùy chọn (`softdepend`):** [Vault](https://github.com/MilkBowl/Vault/wiki), [PlaceholderAPI](https://wiki.placeholderapi.com/), [MythicLib](https://gitlab.com/phoenix-dvpmt/mythiclib/-/wikis/home), [MMOCore](https://gitlab.com/phoenix-dvpmt/mmocore/-/wikis/home)

## PlaceholderAPI (`%uniabodesect_<key>%`)

Mọi placeholder hiển thị màu đều được render sẵn sang mã màu Bukkit (`§` và RGB `§x...`), giúp ChatManager, TAB, Scoreboard hoặc Hologram hiển thị đầy đủ màu sắc chỉ với **1 placeholder duy nhất**.

> **Ví dụ:** Khi tu sĩ tạo Tông Môn bằng `/tm create &dHợp Hoan Tông`, dùng `%uniabodesect_sect_name%` sẽ hiển thị trực tiếp **Hợp Hoan Tông** màu tím (`§dHợp Hoan Tông`).

### Biến Động Phủ

| Placeholder | Mô tả |
| :--- | :--- |
| `%uniabodesect_abode_tier%` | Cấp số Động Phủ (`0`–`4`) |
| `%uniabodesect_abode_name%` | Tên thuần Động Phủ (VD: `Phúc Địa`) |
| `%uniabodesect_abode_formatted%` | Tên Động Phủ đã render màu RGB (`§x...`) |
| `%uniabodesect_abode_linhkhi%` | Linh khí đang tích tụ thụ động |
| `%uniabodesect_abode_max_linhkhi%` | Sức chứa linh khí tối đa theo cấp Động Phủ |
| `%uniabodesect_abode_meditation_bonus%` | Phần trăm gia tốc tu luyện (`0`–`100`) |
| `%uniabodesect_abode_garden_ready%` | Số luống Dược Viên đã chín sẵn sàng thu hoạch |
| `%uniabodesect_abode_garden_max%` | Tổng số luống Dược Viên đã mở |

### Biến Tông Môn

| Placeholder | Mô tả |
| :--- | :--- |
| `%uniabodesect_sect_name%` | Tên Tông Môn **đã render màu / RGB** (khi chưa vào tông trả về `placeholders.no_sect` trong `config.yml`) |
| `%uniabodesect_sect_display%` | Tên Tông Môn có khung theo `placeholders.sect_display_format` (VD: `[Hợp Hoan Tông]`) |
| `%uniabodesect_sect_name_plain%` | Tên Tông Môn thuần không mã màu |
| `%uniabodesect_sect_name_raw%` | Chuỗi gốc lưu trong file (chứa `&` / `&#RRGGBB`) |
| `%uniabodesect_sect_tag%` | Tag Tông Môn đã render màu |
| `%uniabodesect_sect_id%` | Mã ID không dấu của Tông Môn (VD: `hophoantong`) |
| `%uniabodesect_sect_faction%` | Trận doanh đã render màu (`Chính Đạo` / `Ma Đạo` / `Trung Lập`) |
| `%uniabodesect_sect_faction_plain%` | Tên thuần trận doanh |
| `%uniabodesect_sect_level%` | Cấp bậc Tông Môn |
| `%uniabodesect_sect_members%` | Số thành viên hiện tại |
| `%uniabodesect_sect_max_members%` | Sĩ số thành viên tối đa |
| `%uniabodesect_sect_bank%` | Số Linh Tệ trong ngân khố Tông Môn |
| `%uniabodesect_sect_rank%` | Tên thuần chức vị của tu sĩ trong Tông Môn |
| `%uniabodesect_sect_rank_formatted%` | Tên chức vị đã render màu RGB |
| `%uniabodesect_sect_contribution%` | Điểm cống hiến tích lũy của tu sĩ |
| `%uniabodesect_sect_buff%` | Đại Trận Hộ Tông đang kích hoạt (đã render màu) |
| `%uniabodesect_sect_buff_time%` | Thời gian hiệu lực còn lại của Đại Trận (VD: `95m`) |
