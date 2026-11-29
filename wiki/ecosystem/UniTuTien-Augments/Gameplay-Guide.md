# 🎮 Cẩm Nang Lỗ Khảm Phụ Kiện — UniTuTien-Augments

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

> **Thông tin chính xác trên server hiện tại:** Giao diện `/augments` có **3 lỗ khảm** (ô `halo` Bản Mệnh Hào Quang đã thay thế `slot_2` cũ).

---

## 1. Danh Sách 3 Lỗ Khảm (`/augments`, `/khamnap`)

| ID Lỗ | Tên Hiển Thị | Vị Trí GUI | Icon Trống | Trạng Thái | Hiển Thị 3D | Loại MMOItems Cho Phép |
| :--- | :--- | :---: | :--- | :---: | :---: | :--- |
| `slot_1` | Khí Hải Đan Điền (Lỗ Khảm I) | Ô 20 | `AMETHYST_SHARD` | ✔ Tự do tháo/gắn | ✔ Hiển thị (Passenger) | WING, WINGS, AUGMENT, AUGMENTS, ARTIFACT, ARTIFACTS, ACCESSORY, ACCESSORIES, ORNAMENT, ORNAMENTS, RELIC, RELICS, TALISMAN, TALISMANS |
| `halo` | Bản Mệnh Hào Quang (Lỗ Khảm II) | Ô 22 | `NETHER_STAR` | 🔒 Khóa hệ thống | Riêng qua Core | Khóa hệ thống (Core quản lý) |
| `slot_3` | Tâm Ma Cấm Chế (Lỗ Khảm III) | Ô 24 | `CRYING_OBSIDIAN` | ✔ Tự do tháo/gắn | Riêng qua Core | AUGMENT, AUGMENTS, ARTIFACT, ARTIFACTS, ACCESSORY, ACCESSORIES, ORNAMENT, ORNAMENTS, RELIC, RELICS, TALISMAN, TALISMANS |

### Chi Tiết Lỗ Khóa `halo` (Bản Mệnh Hào Quang)
- Tự động được `UniTuTien-Core` ngưng tụ và khảm vào khi tu sĩ đạt **Nguyên Anh Kỳ (Tier 4)** và tự thăng cấp theo tu vi (xem thêm [Chương 09 Core](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/09-Hao-Quang-Than-Thuc-Uy-Ap-Phi-Hanh.md)).
- Người chơi **không thể tự tháo, gắn hoặc làm rơi** vật phẩm trong ô `halo`; chỉ có thể ẩn/hiện qua võ kỹ *Hào Quang Hiển Thánh* (`hao_quang`).

---

## 2. Cơ Chế Bảo Vệ & Chỉ Số

- **Chống rơi khi tử vong (`drop-on-death`):** `False` — vật phẩm đã khảm không bị rơi khi chết.
- **Chống dupe click (`swap-cooldown`):** `500 ms`.
- **Tích hợp MythicLib & Set Bonus:** Cộng trực tiếp toàn bộ chỉ số MMOItems (`MAX_HEALTH`, `ATTACK_DAMAGE`, `DEFENSE`, v.v.) và hỗ trợ kích hoạt **MMOItems Set Bonus** từ các phụ kiện đang khảm.
