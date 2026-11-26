# ⌨️ Lệnh & Quyền Hạn — UniTuTien-AbodeSect

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

## 1. Lệnh Tổng Hợp (GUI Tổng)

| Lệnh | Bí danh (Aliases) | Quyền yêu cầu | Mô tả |
| :--- | :--- | :--- | :--- |
| `/tienphu` | `/abodesect`, `/dptm`, `/phutong` | `uniabodesect.use` | Mở **GUI Tổng** quản lý cả Động Phủ & Tông Môn |
| `/tienphu dongphu` | `/tienphu abode`, `/tienphu dp` | `uniabodesect.use` | Mở nhanh giao diện Động Phủ |
| `/tienphu tongmon` | `/tienphu sect`, `/tienphu tm` | `uniabodesect.use` | Mở nhanh giao diện Tông Môn |
| `/tienphu help` | — | `uniabodesect.use` | Xem bảng hướng dẫn lệnh tổng |

## 2. Lệnh Động Phủ (`/dongphu`)

**Aliases:** `/dp`, `/abode`, `/dongphutu` — **Quyền:** `uniabodesect.abode`

| Cú pháp | Mô tả |
| :--- | :--- |
| `/dongphu` | Mở giao diện Động Phủ Tu Luyện |
| `/dongphu tong` (hoặc `hub`) | Quay lại GUI Tổng `/tienphu` |
| `/dongphu nangcap` (hoặc `upgrade`) | Thăng cấp Động Phủ lên bậc tiếp theo |
| `/dongphu naplinhkhi` (hoặc `collect`) | Thu nạp Linh Khí tích tụ thụ động vào Đan Điền |
| `/dongphu duocvien` (hoặc `garden`) | Mở giao diện Dược Viên Linh Điền |
| `/dongphu linhtuyen` (hoặc `spring`) | Ngâm mình trong Linh Tuyền để tẩy Đan Độc & hồi phục |
| `/dongphu kho` (hoặc `chest`) | Mở rương Kho Tàng Động Phủ |
| `/dongphu help` | Xem bảng trợ giúp Động Phủ |

## 3. Lệnh Tông Môn (`/tongmon`)

**Aliases:** `/tm`, `/sect`, `/bangphai` — **Quyền:** `uniabodesect.sect`

| Cú pháp | Mô tả |
| :--- | :--- |
| `/tm` | Mở giao diện Tông Môn Thế Lực |
| `/tm hub` (hoặc `tong`) | Quay lại GUI Tổng `/tienphu` |
| `/tm create <tên tông môn>` | Khai sơn lập phái (hỗ trợ **dấu cách**, tiếng Việt, mã màu `&` và RGB `&#RRGGBB`; chặn ký tự đặc biệt, số, định dạng) |
| `/tm create <CHINH_DAO\|MA_DAO\|TRUNG_LAP> <tên>` | Khai sơn lập phái kèm chọn trận doanh ngay từ đầu |
| `/tm rename <tên mới>` | Đổi tông hiệu môn phái (Tông Chủ / Lão Tổ) |
| `/tm faction <CHINH_DAO\|MA_DAO\|TRUNG_LAP>` | Chuyển trận doanh của Tông Môn |
| `/tm invite <player>` | Gửi thiệp mời đệ tử gia nhập Tông Môn |
| `/tm accept [sect_id]` | Chấp nhận lời mời nhập môn (có thể bỏ qua `sect_id`) |
| `/tm promote <player> <rank>` | Sắc phong hoặc giáng chức vị cho đệ tử |
| `/tm kick <player>` | Trục xuất thành viên khỏi Tông Môn |
| `/tm deposit <số_tiền>` | Cống hiến Linh Tệ vào ngân khố & nhận Điểm Cống Hiến |
| `/tm buff <cultivation\|combat>` | Khai mở Đại Trận gia trì toàn Tông Môn |
| `/tm leave` | Rời khỏi Tông Môn hiện tại (không áp dụng cho Tông Chủ / Lão Tổ) |
| `/tm disband` | Giải tán Tông Môn (chỉ Tông Chủ / Lão Tổ) |
| `/tm help` | Xem bảng trợ giúp Tông Môn |

## 4. Lệnh Quản Trị (`/abodesectadmin`)

**Aliases:** `/asadmin`, `/sectadmin`, `/dpadmin` — **Quyền:** `uniabodesect.admin` (`op`)

| Cú pháp | Mô tả |
| :--- | :--- |
| `/asadmin setabode <player> <0-4>` | Đặt cấp Động Phủ cho người chơi |
| `/asadmin setsect <player> <sect_id> [rank]` | Đưa người chơi vào Tông Môn với chức vị chỉ định |
| `/asadmin setrank <player> <rank>` | Đặt chức vị Tông Môn cho thành viên |
| `/asadmin renamesect <sect_id> <tên mới>` | Đổi tên Tông Môn theo đúng quy tắc đặt tên |
| `/asadmin disbandsect <sect_id>` | Cưỡng chế giải tán Tông Môn |
| `/asadmin reload` | Tải lại toàn bộ 5 tệp cấu hình (`config`, `abode`, `sect`, `gui`, `messages`) |

## 5. Danh Sách Quyền Hạn (Permissions)

| Permission | Mặc định | Mô tả |
| :--- | :---: | :--- |
| `uniabodesect.use` | `true` | Mở GUI Tổng (`/tienphu`) |
| `uniabodesect.abode` | `true` | Sử dụng hệ thống Động Phủ (`/dongphu`) |
| `uniabodesect.sect` | `true` | Sử dụng hệ thống Tông Môn (`/tongmon`) |
| `uniabodesect.admin` | `op` | Sử dụng toàn bộ lệnh quản trị `/asadmin` |
