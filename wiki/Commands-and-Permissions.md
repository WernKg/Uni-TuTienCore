# ⌨️ Lệnh & Quyền Hạn — UniTuTien-Core

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Lệnh Người Chơi (`/tutien`, `/tt`, `/tuvi`)

Yêu cầu quyền: `unitutien.use` (mặc định **`True`** cho mọi người chơi).

| Cú pháp | Bí danh | Mô tả chi tiết |
| :--- | :--- | :--- |
| `/tutien` | `/tt`, `/tuvi`, `/tutien gui` | Mở Menu Tu Tiên Trung Tâm (hoặc Nghi Thức Thức Tỉnh nếu chưa hoàn tất) |
| `/tutien thonap [model\|particle]` | `thona`, `meditate` | Bật/tắt Tĩnh Tọa Thổ Nạp hoặc đổi chế độ hiển thị `MODEL` 3D / `PARTICLE` |
| `/tutien dotpha [gui]` | `breakthrough`, `tuluyen` | Tiến hành Đột Phá / Thử Luyện Tôi Thể / Độ Kiếp (hoặc mở GUI đột phá) |
| `/tutien ngodao [id\|dung]` | `thamngo`, `comprehend` | Bắt đầu hoặc dừng phiên Ngộ Đạo công pháp/võ kỹ |
| `/tutien ngotinh` | `insight` | Xem Ngộ Tính gốc, hiệu dụng và tiến độ các vật phẩm bồi dưỡng |
| `/tutien cast <mã_chiêu>` | — | Thi triển trực tiếp một Công Pháp / Võ Kỹ đã học |
| `/tutien ngukiem` | `fly`, `ngu_kiem` | Bật/tắt chế độ Ngự Kiếm Phi Hành (Tier 2–3) |
| `/tutien hieuung [cao\|minhtoi\|tat]` | `vfx`, `effects` | Xoay vòng hoặc chọn mức hiển thị Hào Quang & hạt (tối ưu FPS, giữ nguyên chỉ số) |
| `/tutien quetthanthuc` | `thanthuc`, `scan` | Quét Thần Thức phát hiện tu sĩ & đại địch trong phạm vi |
| `/tutien chekhituc [cảnh_giới\|off]` | `khituc`, `cloak` | Bật/tắt bí pháp ẩn khí, ngụy trang thành Phàm Nhân hoặc cảnh giới giả |
| `/tutien thechat` | `physique` | Mở giao diện Thể Chất & Tiến Hóa |
| `/tutien huyetmach` | `bloodline`, `tayluyen`, `ritual`, `thuctinh` | Mở Tế Đàn Tẩy Luyện Huyết Mạch & Tiến Hóa Thuần Khiết |
| `/tutien daolo` | `daopath` | Mở giao diện Đạo Lộ Tu Hành & Dung Hợp Đại Đạo |
| `/tutien daovan` | `rune` | Mở Bảng Phù Văn Đạo Trận (khảm & nâng cấp Cổ Tự) |
| `/tutien congphap` | `technique` | Mở Đạo Tàng Công Pháp & Võ Kỹ Chiến Đấu |
| `/tutien luyendan` | `alchemy`, `luyenket`, `danphuong` | Mở Luyện Đan Đường & 5 Lò Đan |
| `/tutien linhhon` | `soul`, `luyenduocsu`, `alchemist` | Mở giao diện Đan Sư & Thần Hồn Đại Cảnh |
| `/tutien thuongthe` | `trilieu`, `injury`, `heal` | Mở giao diện Thương Thế & Trị Liệu |

---

## 2. Lệnh Quản Trị (`/ttadmin`)

Yêu cầu quyền: `unitutien.admin` (mặc định **`op`**). Hỗ trợ đầy đủ Tab-Complete:

| Nhánh lệnh | Cú pháp | Chức năng |
| :--- | :--- | :--- |
| Tải lại cấu hình | `/ttadmin reload` | Nạp lại toàn bộ `.yml` và làm mới dữ liệu trực tuyến |
| Đồng bộ pack | `/ttadmin syncmodels` | Chạy `meg reload` và `iazip` đồng bộ ModelEngine + ItemsAdder |
| Chỉnh Cảnh Giới | `/ttadmin setrealm <player> <realmId> <tier\|so_ky\|trung_ky\|hau_ky\|dinh_phong>` | Đặt cảnh giới & tiểu cảnh |
| Chỉnh Chủng Tộc | `/ttadmin setrace <player> <race>` | Gán 1 trong 13 chủng tộc |
| Chỉnh Huyết Mạch | `/ttadmin setbloodline <player> <bloodlineId>` | Thức tỉnh huyết mạch cho người chơi |
| Chỉnh Thể Chất | `/ttadmin setphysique <player> <physiqueId>` | Gán 1 trong 18 thể chất |
| Chỉnh Đạo Lộ | `/ttadmin setdao <player> <daoId>` | Đặt Đạo Lộ chính hoặc Đạo Dung Hợp |
| Cộng Linh Khí | `/ttadmin addlinhkhi <player> <amount>` | Cộng thêm Linh Khí |
| Thần Hồn & Đan Sư | `/ttadmin setalchemist <p> <0..9>` · `/ttadmin setsoul <p> <1..5> <substage>` · `/ttadmin addsoulexp <p> <amt>` · `/ttadmin setsoulstrength <p> <amt>` | Quản trị Đan Sư, Thần Hồn & Thần Thức |
| Trao Vật Phẩm | `/ttadmin givepill <p> <pillId> [sl]` · `/ttadmin giverune <p> <random\|runeId> [sl]` · `/ttadmin giverelic <p> <hontinh\|thaihu\|cotandan>` | Trao Đan Dược, Cổ Giản Đạo Văn, Hồn Tinh |
| Công Pháp & Ngộ Đạo | `/ttadmin givetechnique <p> <random\|id> [grade]` · `/ttadmin settechnique <p> <id> <0..4>` · `/ttadmin addproficiency <p> <id> <amt>` · `/ttadmin givengodao <p> <item>` · `/ttadmin resetngodao <p>` | Trao Ngọc Giản, đặt bậc thành thạo, cộng thục luyện & đồ Ngộ Đạo |
| Ngộ Tính | `/ttadmin setngotinh <p> <val>` · `/ttadmin addngotinh <p> <val>` · `/ttadmin rerollngotinh <p>` | Đặt, cộng hoặc quay lại Ngộ Tính |
| Độ Kiếp & Thương Thế | `/ttadmin tribulation <p> <realmId>` · `/ttadmin injury <set\|heal\|damage> <p> <val>` | Gọi Thiên Kiếp hoặc chỉnh Thương Thế |
| Bảo trì | `/ttadmin fixstats <p>` · `/ttadmin resetplayer <p>` | Đồng bộ lại thuộc tính hoặc reset hồ sơ tu sĩ |

---

## 3. Quyền Hạn (Permissions)

| Permission Node | Mặc định | Mô tả |
| :--- | :---: | :--- |
| `unitutien.use` | `True` | Sử dụng toàn bộ lệnh người chơi `/tutien` |
| `unitutien.admin` | `op` | Toàn quyền quản trị `/ttadmin` |
| `unitutien.bypass.dao` | `False` | Bỏ qua kiểm tra yêu cầu Đạo Lộ khi cầm pháp bảo MMOItems |
| `huyetmach.nhantoc` | `True` | Quyền nhận diện Nhân Tộc *(và 12 node tương ứng khác: `huyetmach.matoc`, `huyetmach.longtoc`, `huyetmach.phuongtoc`, `huyetmach.tinhlinhtoc`, `huyetmach.thiennhantoc`, `huyetmach.hondontoc`, `huyetmach.uminhtoc`, `huyetmach.kimotoc`, `huyetmach.conbangtoc`, `huyetmach.kylantoc`, `huyetmach.tientoc`, `huyetmach.thanhlinhtoc`)* |
