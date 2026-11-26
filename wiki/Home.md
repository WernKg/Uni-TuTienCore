# UniTuTien-Core — Hệ Thống Tu Tiên Cốt Lõi

> **Plugin Name:** `UniTuTien-Core` | **Phiên bản:** `1.0.0` | **Nền tảng:** Paper `26.2+` / Java `25` | **Tác giả:** `huynhkhacgiang` (`WernKg`)

Plugin lõi toàn diện cho server Tu Tiên: 78 cảnh giới, 14 huyết mạch, 18 thể chất, 9 đạo lộ, 8 đạo văn, 8 võ kỹ (Thổ Nạp 3D, Ngự Kiếm, Ngự Không, Uy Áp, Thần Thức, Độ Kiếp 3D, Bản Mệnh Hào Quang), Luyện Đan (10 cấp Đan Sư), Luyện Khí, Thần Hồn, Thương Tích và giám sát gói tin PacketRateMonitor.

## ✨ Tính Năng Nổi Bật

- Hệ thống **78 cảnh giới** chia theo Chủng Tộc (Nhân / Yêu / Ma / Thú / Tiên) với cơ chế Độ Kiếp 3D & sóng uy áp.
- **Bản Mệnh Hào Quang** (từ Nguyên Anh Kỳ): 3 blueprint ModelEngine tối ưu (`tutien_halo`, `tutien_halo_grand`, `tutien_halo_lib`) khảm tự động vào slot khóa `halo` của `UniTuTien-Augments`.
- **Chế Độ Xuất Chiêu (`Shift + F` + phím `1-9`)**: giữ nguyên phím `F` cho tay trái Semi-Survival, không xung đột `MMOCore`.
- **Tối ưu FPS theo người chơi (`/tutien hieuung <cao|minhtoi|tat>`)**: lọc hiển thị Hào Quang qua `TrackedEntity` & hạt Thổ Nạp mà không mất chỉ số.
- **Lưu trữ an toàn Async + Atomic Snapshot**: preload ở `AsyncPlayerPreLoginEvent`, snapshot trên Main Thread và ghi file nguyên tử `.tmp -> ATOMIC_MOVE`.

## 📑 Mục Lục Wiki
- [⌨️ Lệnh & Quyền hạn (Commands & Permissions)](Commands-and-Permissions.md)
- [⚙️ Cấu hình & Tối ưu (Configuration)](Configuration.md)
- [🔌 Placeholders & Tích hợp liên plugin (Placeholders & Hooks)](Placeholders-and-Hooks.md)
- [📚 Cổng Wiki Tổng hợp 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

## 🔗 Hệ Sinh Thái Liên Kết
- **GitHub Repository:** [WernKg/Uni-TuTienCore](https://github.com/WernKg/Uni-TuTienCore)
- **Lõi Tu Tiên Trung Tâm:** [WernKg/Uni-TuTienCore](https://github.com/WernKg/Uni-TuTienCore)
