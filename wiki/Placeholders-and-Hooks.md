# 🔌 Placeholders & Tích Hợp — Uni-TuTienCore

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

## Phụ Thuộc (`softdepend`)

- [PlaceholderAPI](https://wiki.placeholderapi.com/), [Vault](https://github.com/MilkBowl/Vault/wiki), [PlayerPoints](https://github.com/Rosewood-Development/PlayerPoints/wiki), [MythicMobs](https://wiki.mythiccraft.io/mythicmobs/home), [MMOCore](https://gitlab.com/phoenix-dvpmt/mmocore/-/wikis/home), [MMOItems](https://gitlab.com/phoenix-dvpmt/mmoitems/-/wikis/home), [MythicLib](https://gitlab.com/phoenix-dvpmt/mythiclib/-/wikis/home), [ModelEngine](https://wiki.mythiccraft.io/modelengine/home), [ItemsAdder](https://itemsadder.devs.beer/), [UniTuTien-Augments](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniTuTien-Augments/Home.md).

## Toàn Bộ 119 Biến PlaceholderAPI (`%unitutien_<key>%`)

| Placeholder | Ý Nghĩa & Giá Trị Trả Về |
| :--- | :--- |
| `%unitutien_realm%` | Cảnh giới + tiểu cảnh có màu |
| `%unitutien_realm_name%` | Tên Đại Cảnh Giới hiện tại (không màu) |
| `%unitutien_tier%` | Cấp Tier hiện tại (1–16) |
| `%unitutien_ngo_tinh%` | Ngộ Tính hiệu dụng (1–100) |
| `%unitutien_ngo_tinh_base%` | Ngộ Tính gốc khi roll |
| `%unitutien_ngo_tinh_rank%` | Danh hiệu tư chất Ngộ Tính (có màu) |
| `%unitutien_ngo_dao%` | Chiêu đang Tham Ngộ / Đột Phá |
| `%unitutien_ngo_dao_progress%` | % tiến độ phiên Ngộ Đạo hiện tại |
| `%unitutien_substage%` | Tên tiểu cảnh hiện tại |
| `%unitutien_race%` | Tên Chủng Tộc (có màu) |
| `%unitutien_race_raw%` | Tên Chủng Tộc (không màu) |
| `%unitutien_bloodline%` | Tên Huyết Mạch hoặc 'Chưa Thức Tỉnh' |
| `%unitutien_bloodline_tier%` | Phẩm cấp Huyết Mạch |
| `%unitutien_bloodline_quality%` | Bí danh của `bloodline_tier` |
| `%unitutien_bloodline_tier_name%` | Bí danh của `bloodline_tier` |
| `%unitutien_bloodline_purity%` | Độ thuần khiết kèm dấu `%` |
| `%unitutien_bloodline_purity_raw%` | Số thuần khiết thô (`40.0`–`100.0`) |
| `%unitutien_physique%` | Tên Thể Chất (có màu) |
| `%unitutien_daopath%` | Tên Đạo Lộ (ưu tiên Đạo Dung Hợp) |
| `%unitutien_linhkhi%` | Linh Khí hiện tại (định dạng gọn) |
| `%unitutien_max_linhkhi%` | Linh Khí tối đa của tiểu cảnh |
| `%unitutien_linhkhi_percent%` | Phần trăm Linh Khí (số) |
| `%unitutien_linhkhi_bar%` | Thanh tiến trình Linh Khí 12 ô |
| `%unitutien_stamina%` | Thể Lực hiện tại |
| `%unitutien_max_stamina%` | Thể Lực tối đa |
| `%unitutien_combat_power%` | Chiến Lực đầy đủ (có dấu phẩy) |
| `%unitutien_combat_power_short%` | Chiến Lực viết gọn (K/M/B) |
| `%unitutien_than_thuc%` | Cường độ Thần Thức (có dấu phẩy) |
| `%unitutien_soul_strength%` | Bí danh của `than_thuc` |
| `%unitutien_than_thuc_raw%` | Cường độ Thần Thức số nguyên |
| `%unitutien_khi_tuc%` | Cảnh giới hiển thị (trả về cảnh giả nếu đang Ẩn Khí) |
| `%unitutien_effective_realm%` | Bí danh của `khi_tuc` |
| `%unitutien_is_cloaked%` | `true` / `false` đang bật Che Giấu Khí Tức |
| `%unitutien_dan_doc%` | Điểm Đan Độc hiện tại |
| `%unitutien_dan_doc_max%` | Ngưỡng Đan Độc tối đa (100) |
| `%unitutien_abode_tier%` | Tên cấp Động Phủ trong profile Core |
| `%unitutien_Động Phủ%` | Khóa mở rộng trong `PlaceholderHook.java` |
| `%unitutien_Phúc Địa%` | Khóa mở rộng trong `PlaceholderHook.java` |
| `%unitutien_Động Thiên%` | Khóa mở rộng trong `PlaceholderHook.java` |
| `%unitutien_Tiểu Thế Giới%` | Khóa mở rộng trong `PlaceholderHook.java` |
| `%unitutien_Chưa Khai Mở%` | Khóa mở rộng trong `PlaceholderHook.java` |
| `%unitutien_sect%` | ID Tông Môn hoặc 'Tán Tu' |
| `%unitutien_sect_rank%` | Chức vị Tông Môn |
| `%unitutien_sect_contribution%` | Điểm cống hiến Tông Môn |
| `%unitutien_cultivation_speed%` | Hệ số tốc độ Thổ Nạp (kèm `x`) |
| `%unitutien_cultivation_speed_raw%` | Hệ số tốc độ Thổ Nạp (số thô) |
| `%unitutien_linhkhi_req%` | Hệ số Linh Khí đột phá theo Thể Chất |
| `%unitutien_cooldown_reduction%` | % giảm hồi chiêu từ MMOCore |
| `%unitutien_dao_comprehension%` | Độ lĩnh ngộ Đạo Lộ hiện tại |
| `%unitutien_lightning_resist%` | % kháng Lôi Kiếp tổng hợp |
| `%unitutien_void_dodge%` | % né tránh Hư Không tổng hợp |
| `%unitutien_lifesteal%` | % hút máu từ Thể Chất + MMOCore |
| `%unitutien_stat_hp%` | Sinh lực tối đa hiện tại |
| `%unitutien_stat_damage%` | Sát thương công kích Tu Tiên |
| `%unitutien_stat_defense%` | Phòng ngự Tu Tiên cơ bản |
| `%unitutien_thenang_current%` | Bí danh của `stamina` |
| `%unitutien_thenang_max%` | Bí danh của `max_stamina` |
| `%unitutien_alchemist_rank%` | Cấp Đan Sư (0–9) |
| `%unitutien_alchemist_rank_name%` | Tên cấp Đan Sư (không màu) |
| `%unitutien_alchemist_rank_formatted%` | Tên cấp Đan Sư (có màu) |
| `%unitutien_alchemist_exp%` | Kinh nghiệm Đan Đạo hiện tại |
| `%unitutien_alchemist_req_exp%` | Kinh nghiệm Đan Đạo ngưỡng hiện tại |
| `%unitutien_soul_realm%` | Cấp Thần Hồn (1–5) |
| `%unitutien_soul_substage%` | Tiểu cảnh Thần Hồn (1–4) |
| `%unitutien_soul_name%` | Tên cảnh giới Thần Hồn |
| `%unitutien_soul_substage_name%` | Tên tiểu cảnh Thần Hồn |
| `%unitutien_soul_formatted%` | Thần Hồn + tiểu cảnh (có màu) |
| `%unitutien_soul_exp%` | Kinh nghiệm Thần Hồn hiện tại |
| `%unitutien_soul_req_exp%` | Kinh nghiệm Thần Hồn yêu cầu |
| `%unitutien_pills_crafted%` | Tổng số đan đã luyện thành công |
| `%unitutien_highest_pill_tier%` | Giai đan cao nhất từng luyện |
| `%unitutien_thuongthe%` | Trạng thái Thương Thế (có màu) |
| `%unitutien_injury%` | Bí danh của `thuongthe` |
| `%unitutien_thuongthe_name%` | Tên trạng thái Thương Thế |
| `%unitutien_injury_name%` | Bí danh của `thuongthe_name` |
| `%unitutien_thuongthe_percent%` | % Sinh lực Thương Thế kèm `%` |
| `%unitutien_injury_percent%` | Bí danh của `thuongthe_percent` |
| `%unitutien_thuongthe_percent_raw%` | % Sinh lực Thương Thế thô |
| `%unitutien_injury_percent_raw%` | Bí danh của `thuongthe_percent_raw` |
| `%unitutien_thuongthe_hp%` | Điểm Thương Thế hiện tại |
| `%unitutien_injury_hp%` | Bí danh của `thuongthe_hp` |
| `%unitutien_thuongthe_max_hp%` | Điểm Thương Thế tối đa |
| `%unitutien_injury_max_hp%` | Bí danh của `thuongthe_max_hp` |
| `%unitutien_thuongthe_bar%` | Thanh tiến trình Thương Thế 12 ô |
| `%unitutien_injury_bar%` | Bí danh của `thuongthe_bar` |
| `%unitutien_thuongthe_debuff%` | Tóm tắt giảm ATK & Tu Luyện |
| `%unitutien_injury_debuff%` | Bí danh của `thuongthe_debuff` |
| `%unitutien_thuongthe_debuff_atk%` | % giảm Công Kích do thương |
| `%unitutien_injury_debuff_atk%` | Bí danh của `thuongthe_debuff_atk` |
| `%unitutien_thuongthe_debuff_cultivation%` | % giảm Thổ Nạp do thương |
| `%unitutien_injury_debuff_cultivation%` | Bí danh của `thuongthe_debuff_cultivation` |
| `%unitutien_thuongthe_debuff_def%` | % giảm Phòng Ngự do thương |
| `%unitutien_injury_debuff_def%` | Bí danh của `thuongthe_debuff_def` |
| `%unitutien_thuongthe_debuff_spd%` | % giảm Tốc Độ do thương |
| `%unitutien_injury_debuff_spd%` | Bí danh của `thuongthe_debuff_spd` |
| `%unitutien_thuongthe_can_meditate%` | Có Thể / Bị Cấm vận công |
| `%unitutien_injury_can_meditate%` | Bí danh của `thuongthe_can_meditate` |
| `%unitutien_thuongthe_can_breakthrough%` | Có Thể / Bị Cấm đột phá |
| `%unitutien_injury_can_breakthrough%` | Bí danh của `thuongthe_can_breakthrough` |
| `%unitutien_thuongthe_source%` | Nguyên nhân gây thương tích gần nhất |
| `%unitutien_injury_source%` | Bí danh của `thuongthe_source` |
| `%unitutien_next_realm%` | Cảnh giới kế tiếp (có màu) |
| `%unitutien_next_substage%` | Tiểu cảnh kế tiếp |
| `%unitutien_can_breakthrough%` | `true` / `false` đủ điều kiện đột phá |
| `%unitutien_breakthrough_status%` | Trạng thái đột phá (Đủ / Chưa đủ / Bị khóa) |
| `%unitutien_breakthrough_btn_text%` | Nhãn nút Đột Phá trong GUI |
| `%unitutien_breakthrough_btn_clean%` | Nhãn nút Đột Phá (không màu) |
| `%unitutien_realm_clean%` | Cảnh giới + tiểu cảnh (không mã màu) |
| `%unitutien_next_realm_clean%` | Cảnh giới kế tiếp (không mã màu) |
| `%unitutien_bloodline_clean%` | Tên Huyết Mạch sạch mã màu |
| `%unitutien_race_clean%` | Tên Chủng Tộc sạch mã màu |
| `%unitutien_linhkhi_clean%` | `Hiện tại / Tối đa` sạch mã màu |
| `%unitutien_linhkhi_percent_clean%` | Phần trăm Linh Khí kèm `%` |
| `%unitutien_thechat_clean%` | Tóm tắt Khỏe Mạnh / Trọng Thương |
| `%unitutien_soul_clean%` | Thần Hồn + tiểu cảnh (không màu) |
| `%unitutien_aura_theme%` | Chủ đề màu hào quang (`crimson`/`void`/`gold`/`ice`) |
| `%unitutien_aura_title%` | Tên khí tức hào quang tương ứng |
| `%unitutien_req_pill%` | Đan dược khuyên dùng cho bước đột phá kế |
| `%unitutien_req_pill_status%` | Đã Dùng / Chưa Dùng đan đột phá |
