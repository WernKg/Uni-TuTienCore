# 🎮 Cẩm Nang Dẫn Đường 3D — UniGPS

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Tính Năng Dẫn Đường Cho Người Chơi

- **Tân thủ tự dẫn đường (`first-join`):** Khi vào server lần đầu (`delay: 40 ticks`), hệ thống tự động bật mũi tên 3D dẫn tới **`khu_mo_uniregen`**.
- **Mũi tên 3D & BossBar:** Hiển thị mũi tên ItemsAdder (`unigps:gps_arrow`) phía trước tầm nhìn kèm BossBar báo khoảng cách; tự động tắt khi bạn tiến vào bán kính **`3.0m`** quanh mục tiêu.
- **Tự động theo dõi nhiệm vụ (`auto-track-on-quest-accept`):** Khi nhận nhiệm vụ từ `UniTuTien-Path`, GPS tự chỉ đường tới NPC / mục tiêu tiếp theo.
- **Khung NPC Dynamic Beacon:** Khi lại gần NPC nhiệm vụ (`≤ 10m`), hiện khung hội thoại 3D kèm khoảng cách phía trên đầu NPC.

---

## 2. Danh Sách Các Điểm GPS Hiện Có (`gps.yml`)

| ID Điểm | Tên Hiển Thị | Loại | Tọa Độ | NPC | Quest Liên Kết | Icon Hiển Thị |
| :--- | :--- | :---: | :--- | :---: | :--- | :--- |
| `khu_mo_uniregen` | Khu Mỏ Tinh Thạch | NPC | `spawn` (25.5, 64.0, -40.5) | NPC #2 | `chapter_1.chap1_fish` | `unigps:quest_icon_main` |
| `lang_hoa_thanh` | Làng Hoa Thánh | NPC | `spawn` (0.5, 65.0, 0.5) | NPC #3 | `chapter_1.chap1_mine` | `unigps:quest_icon_npc` |
