# UniTuTien-Core — Hệ Thống Tu Tiên Cốt Lõi

![Paper](https://img.shields.io/badge/Paper-26.2%2B-blue)
![Java](https://img.shields.io/badge/Java-25-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-green)
![Server](https://img.shields.io/badge/Server-Th%C3%A1nh%20Linh%20Ti%C3%AAn%20V%E1%BB%B1c-gold)

Plugin lõi toàn diện cho server Tu Tiên: 78 cảnh giới, 14 huyết mạch, 18 thể chất, 9 đạo lộ, 8 đạo văn, 8 võ kỹ (Thổ Nạp 3D, Ngự Kiếm, Ngự Không, Uy Áp, Thần Thức, Độ Kiếp 3D, Bản Mệnh Hào Quang), Luyện Đan (10 cấp Đan Sư), Luyện Khí, Thần Hồn, Thương Tích và giám sát gói tin PacketRateMonitor.

## ✨ Tính Năng Nổi Bật

- Hệ thống **78 cảnh giới** chia theo Chủng Tộc (Nhân / Yêu / Ma / Thú / Tiên) với cơ chế Độ Kiếp 3D & sóng uy áp.
- **Bản Mệnh Hào Quang** (từ Nguyên Anh Kỳ): 3 blueprint ModelEngine tối ưu (`tutien_halo`, `tutien_halo_grand`, `tutien_halo_lib`) khảm tự động vào slot khóa `halo` của `UniTuTien-Augments`.
- **Chế Độ Xuất Chiêu (`Shift + F` + phím `1-9`)**: giữ nguyên phím `F` cho tay trái Semi-Survival, không xung đột `MMOCore`.
- **Tối ưu FPS theo người chơi (`/tutien hieuung <cao|minhtoi|tat>`)**: lọc hiển thị Hào Quang qua `TrackedEntity` & hạt Thổ Nạp mà không mất chỉ số.
- **Lưu trữ an toàn Async + Atomic Snapshot**: preload ở `AsyncPlayerPreLoginEvent`, snapshot trên Main Thread và ghi file nguyên tử `.tmp -> ATOMIC_MOVE`.

## 📖 Tài Liệu Wiki (Uni-TuTienCore)

| Tài liệu | Nội dung |
| :--- | :--- |
| 👉 [**Trang chủ Wiki (Home)**](wiki/Home.md) | Tổng quan tính năng & kiến trúc |
| 👉 [**Lệnh & Quyền hạn**](wiki/Commands-and-Permissions.md) | Danh sách lệnh, aliases và permission nodes |
| 👉 [**Cấu hình (Configuration)**](wiki/Configuration.md) | Tệp `.yml`, thiết lập và khuyến nghị tối ưu |
| 👉 [**Placeholders & Hooks**](wiki/Placeholders-and-Hooks.md) | Biến PlaceholderAPI và tích hợp liên plugin |

### 📚 Cổng Wiki Tổng Hợp Toàn Bộ 49 Plugin
- 👉 **[Mở Danh Mục Wiki 49 Plugin (19 Custom + 30 Third-Party)](wiki/Plugins-Wiki-Index.md)**

## 🌐 Mạng Lưới Wiki Hệ Sinh Thái Thánh Linh Tiên Vực

Xem đầy đủ toàn bộ **49 plugin** (gồm cả 30 plugin bên thứ 3) tại **[📚 Cổng Wiki Tổng Hợp](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)**.

| Plugin / Repository | Phiên bản | Tài liệu Wiki | Trạng thái |
| :--- | :---: | :---: | :---: |
| [UniBroadcast](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniBroadcast/Home.md) | `26.3.0` | [📖 Wiki](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniBroadcast/Home.md) | 📦 Trong Core Wiki |
| [WernKg/UniCommandLog](https://github.com/WernKg/UniCommandLog) | `26.3.0` | [📖 Wiki](https://github.com/WernKg/UniCommandLog/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [UniEconomys](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniEconomys/Home.md) | `1.0.0` | [📖 Wiki](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniEconomys/Home.md) | 📦 Trong Core Wiki |
| [UniFish](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniFish/Home.md) | `26.3.0` | [📖 Wiki](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniFish/Home.md) | 📦 Trong Core Wiki |
| [UniGPS](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniGPS/Home.md) | `26.3.0` | [📖 Wiki](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniGPS/Home.md) | 📦 Trong Core Wiki |
| [UniRegen](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniRegen/Home.md) | `1.0.0` | [📖 Wiki](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniRegen/Home.md) | 📦 Trong Core Wiki |
| [UniTuTien-AFKZone](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniTuTien-AFKZone/Home.md) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniTuTien-AFKZone/Home.md) | 📦 Trong Core Wiki |
| [UniTuTien-AbodeSect](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniTuTien-AbodeSect/Home.md) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniTuTien-AbodeSect/Home.md) | 📦 Trong Core Wiki |
| [UniTuTien-Augments](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniTuTien-Augments/Home.md) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/ecosystem/UniTuTien-Augments/Home.md) | 📦 Trong Core Wiki |
| [WernKg/UniCodex](https://github.com/WernKg/UniCodex) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/UniCodex/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [WernKg/Uni-TuTienCore](https://github.com/WernKg/Uni-TuTienCore) | `1.0.0` | [📖 Wiki](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [WernKg/UniGacha](https://github.com/WernKg/UniGacha) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/UniGacha/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [WernKg/UniItemEvolution](https://github.com/WernKg/UniItemEvolution) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/UniItemEvolution/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [WernKg/UniMysteryBox](https://github.com/WernKg/UniMysteryBox) | `1.0.0` | [📖 Wiki](https://github.com/WernKg/UniMysteryBox/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [WernKg/UniAdventurers-Path](https://github.com/WernKg/UniAdventurers-Path) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/UniAdventurers-Path/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [WernKg/UniSpirits](https://github.com/WernKg/UniSpirits) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/UniSpirits/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [WernKg/UniStore](https://github.com/WernKg/UniStore) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/UniStore/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [WernKg/UniAdventurerTags](https://github.com/WernKg/UniAdventurerTags) | `1.0.0` | [📖 Wiki](https://github.com/WernKg/UniAdventurerTags/blob/main/wiki/Home.md) | ✅ Repo riêng |
| [WernKg/UniWelfare](https://github.com/WernKg/UniWelfare) | `1.0.0-TUTIEN` | [📖 Wiki](https://github.com/WernKg/UniWelfare/blob/main/wiki/Home.md) | ✅ Repo riêng |
