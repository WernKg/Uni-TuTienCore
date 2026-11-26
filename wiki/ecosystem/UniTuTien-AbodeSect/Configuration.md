# ⚙️ Cấu Hình — UniTuTien-AbodeSect

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

- **Thư mục dữ liệu trên server:** `plugins/UniTuTien-AbodeSect/`
- **Lớp khởi chạy (`main`):** `com.unimc.uniabodesect.UniAbodeSectPlugin`

## 1. Bộ 5 Tệp Cấu Hình Riêng Biệt

| Tệp | Vai trò |
| :--- | :--- |
| `config.yml` | Cài đặt chung (`auto_save_interval_seconds`, `passive_task_interval_seconds`, `economy_enabled`), công tắc bật/tắt từng tính năng (`features.*`), và giá trị mặc định cho PlaceholderAPI (`placeholders.*`). |
| `abode.yml` | Thông số 5 cấp Động Phủ (`0..4`: tên, format màu, cảnh giới yêu cầu, chi phí, số hàng rương, gia tốc tu luyện, tốc độ tụ linh, trần tích trữ, Linh Tuyền, số luống Dược Viên), hồi chiêu Linh Tuyền, cấu hình phân bón `fertilizer` và danh sách hạt giống `garden_seeds`. |
| `sect.yml` | Điều kiện lập tông (`creation`), đổi tên (`rename`), luật đặt tên (`name_rules`), 3 trận doanh (`factions`), giới hạn thành viên (`members`), ngân khố & cống hiến (`treasury`), Đại Trận buff (`buffs`) và toàn bộ 11 chức vị (`ranks`: `LAO_TO` → `TAP_DICH`). |
| `gui.yml` | Cấu hình đầy đủ cho **GUI Tổng (`hub_menu`)** cùng `abode_menu`, `garden_menu`, `seed_select_menu`, `sect_no_sect_menu`, `sect_menu`, `sect_members_menu` và tiêu đề rương `abode_chest`. |
| `messages.yml` | Toàn bộ thông báo, thẻ sự kiện (card) và 4 bảng `/help` theo chuẩn màu Tiên Hiệp Cổ Điển đồng bộ với `UniTuTien-Core`. |

## 2. Quy Tắc Đặt Tên Tông Môn (`sect.yml` → `name_rules`)

- `min_length: 3`, `max_length: 24` (tính trên chữ hiển thị, không tính mã màu).
- `allow_spaces: true`: Cho phép dấu cách giữa các từ.
- `allow_legacy_colors: true`, `allow_hex_colors: true`: Cho phép mã màu `&0-9a-f` và RGB `&#RRGGBB` / `#RRGGBB` (VD: `&dHợp Hoan Tông`, `&#FF6EC7Hợp &#A855F7Hoan Tông`).
- `allow_digits: false`, `allow_bold: false`, `allow_other_formats: false`, `forbid_symbols: true`: Tắt chữ số, định dạng (`&l`, `&o`, `&n`, `&m`, `&k`), thẻ MiniMessage (`<...>`) và mọi ký tự đặc biệt / emoji.

## 3. Thư Mục Dữ Liệu

- `abodedata/<uuid>.yml`: Lưu cấp Động Phủ, linh khí tích trữ, ô Dược Viên và vật phẩm Kho Tàng của từng tu sĩ.
- `sects/<sect_id>.yml`: Lưu thông tin Tông Môn, trận doanh, ngân khố, buff đang hoạt động và danh sách thành viên.

## 4. Lưu Ý Vận Hành

- Có thể chỉnh sửa cả 5 tệp YAML và tải lại nóng trong game bằng `/asadmin reload`.
- Sao lưu thư mục `plugins/UniTuTien-AbodeSect/` trước khi chỉnh sửa cấu hình trên server chính.
