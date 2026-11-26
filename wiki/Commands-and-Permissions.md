# ⌨️ Lệnh & Quyền Hạn — UniTuTien-Core

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)


## Danh Sách Lệnh

| Lệnh | Bí danh (Aliases) | Cú pháp (Usage) | Quyền yêu cầu | Mô tả |
| :--- | :--- | :--- | :--- | :--- |
| `/tutien` | `/tt`, `/tuvi` | `/tutien` | `unitutien.use` | Lệnh chính mở giao diện tu tiên và tu luyện |
| `/ttadmin` | — | `/ttadmin <reload\|setrealm\|setrace\|setbloodline\|setphysique\|addlinhkhi\|givepill\|tribulation>` | `unitutien.admin` | Lệnh quản trị hệ thống Tu Tiên cho Admin |

### Các nhánh lệnh chính của `/tutien`
- `/tutien` — Mở giao diện Tu Tiên tổng hợp
- `/tutien thonap [model|particle]` — Tĩnh tọa thổ nạp linh khí
- `/tutien dotpha` — Tiến hành Độ Kiếp đột phá cảnh giới
- `/tutien hieuung <cao|minhtoi|tat>` — Bật/giảm/tắt hiệu ứng Hào Quang & hạt (tối ưu FPS, không mất chỉ số)
- `/tutien thechat | huyetmach | daolo | daovan | congphap | luyendan | linhhon | thuongthe` — Mở các phân hệ tương ứng
- `/tutien quetthanthuc` / `/tutien chekhituc [cảnh_giới|off]` — Thần thức & che giấu tu vi
- `/tutien ngukiem` — Bật/tắt Ngự Kiếm / Ngự Không
- **Phím tắt chiến đấu:** Nhấn **`Shift + F`** để bật/tắt Chế Độ Xuất Chiêu (phím `1–9` tung võ kỹ; phím `F` thường giữ nguyên cho tay trái).

## Danh Sách Quyền Hạn (Permissions)

| Permission Node | Mặc định | Mô tả |
| :--- | :---: | :--- |
| `unitutien.use` | `True` | Cho phép người chơi sử dụng lệnh tu tiên |
| `unitutien.admin` | `op` | Toàn quyền quản trị hệ thống UniTuTien-Core |
| `huyetmach.nhantoc` | `True` | Nhận diện người chơi mang chủng tộc / huyết mạch Nhân Tộc |
| `huyetmach.matoc` | `False` | Nhận diện người chơi mang chủng tộc / huyết mạch Ma Tộc |
| `huyetmach.tientoc` | `False` | Nhận diện người chơi mang chủng tộc / huyết mạch Tiên Tộc |
