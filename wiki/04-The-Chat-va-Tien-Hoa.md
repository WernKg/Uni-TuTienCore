# 💪 04. 18 Thể Chất & Cây Tiến Hóa

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

Mỗi tu sĩ khi thức tỉnh nhận ngẫu nhiên 1 **Thể Chất** (đồng thời gắn với lớp nhân vật `MMOCore`). Thể Chất vừa cộng chỉ số chiến đấu, vừa quyết định **tốc độ thổ nạp** và **lượng Linh Khí cần thiết khi đột phá**.

---

## 🎲 Tỉ Lệ Quay Thể Chất Khởi Đầu (`PhysiqueManager.java`)

| Nhóm Thể Chất | Tổng Tỉ Lệ | Chi Tiết Tỉ Lệ Từng Thể Chất | Broadcast |
| :--- | :---: | :--- | :---: |
| **Chí Tôn (Tier 4)** | **5.0%** | **Hỗn Độn Thể** (`5.0%`) | ✔ Toàn Server + Tiếng Wither |
| **Thần Thoại (Tier 3)** | **25.0%** | **Hoang Cổ Thánh Thể** (`8.33%`), **Thái Âm Thể** (`8.33%`), **Thái Dương Thể** (`8.33%`) | ✔ Toàn Server + Tiếng Rồng |
| **Phổ Thông & Đặc Biệt (70%)** | **70.0%** | **Phàm Thể** (`20%`); **Linh / Kiếm / Huyết / Bá Thể** (`10%` mỗi loại); **Lôi Đình / Hư Không Thể** (`5%` mỗi loại) | — |

---

## 🌳 5 Chuỗi Tiến Hóa Thể Chất (`/tutien thechat`)

```mermaid
flowchart LR
    P1["Phàm Thể (T1)"] --> P2["Linh Thể (T2)"] --> P3["Thiên Linh Thể (T3)"]
    K1["Kiếm Thể (T2)"] --> K2["Thông Thiên Kiếm Thể (T3)"]
    H1["Huyết Thể (T2)"] --> H2["Cổ Huyết Thể (T3)"] --> H3["Thủy Tổ Huyết Thể (T4)"]
    B1["Bá Thể (T2)"] --> B2["Hoang Cổ Bá Thể (T3)"]
    L1["Lôi Đình Thể (T2)"] --> L2["Thiên Lôi Thể (T3)"]
```

- **Lưu ý chiến thuật**:
  - **Thiên Linh Thể** tu luyện nhanh nhất (`1.60x`) và đột phá tốn ít Linh Khí nhất (`0.75x`).
  - **Thiên Lôi Thể** kháng **60%** sát thương Lôi Kiếp; **Hỗn Độn Thể** kháng **70%** Lôi Kiếp + **20%** né Hư Không + **15%** hút máu, nhưng cần **2.50x** Linh Khí mỗi lần đột phá.
  - **Hư Không Thể** sở hữu **25%** né hoàn toàn mọi đòn đánh (*Void Dodge*, tối đa cộng dồn tới **80%**).

---

## 📊 Bảng Đầy Đủ 18 Thể Chất

| ID | Tên Thể Chất | Bậc | Tiến Hóa Kế | HP | ATK | DEF | SPD | Hút Máu | Kháng Lôi | Né Hư Không | Tốc Thổ Nạp | LK Đột Phá | MMOCore Class | Năng Lực Độc Quyền |
| :--- | :--- | :---: | :--- | ---: | ---: | ---: | ---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `pham_the` | Phàm Thể | Tier 1 | → `linh_the` (Linh Thể) | +0 | +0 | +0 | +0.00 | 0.0% | 0.0% | 0.0% | 1.0x | 1.0x | `human` (+0đ) | Thân xác phàm trần, dễ dàng tiến hóa. |
| `linh_the` | Linh Thể | Tier 2 | → `thien_linh_the` (Thiên Linh Thể) | +30 | +8 | +6 | +0.01 | 0.0% | 5.0% | 0.0% | 1.3x | 0.85x | `mage` (+4đ) | Linh Khí Thân Hòa: Thổ nạp +30%, đột phá -15%. |
| `thien_linh_the` | Thiên Linh Thể | Tier 3 | Đỉnh phong (Không) | +80 | +20 | +15 | +0.02 | 2.0% | 15.0% | 3.0% | 1.6x | 0.75x | `archmage` (+8đ) | Tiên Thiên Đạo Vận: Thổ nạp +60%, đột phá -25%. |
| `kiem_the` | Kiếm Thể | Tier 2 | → `thong_thien_kiem_the` (Thông Thiên Kiếm Thể) | +20 | +18 | +5 | +0.02 | 0.0% | 0.0% | 0.0% | 1.05x | 1.05x | `swordsman` (+5đ) | Kiếm Khí Lăng Lệ: +18 Công kích & tốc độ. |
| `thong_thien_kiem_the` | Thông Thiên Kiếm Thể | Tier 3 | Đỉnh phong (Không) | +60 | +45 | +15 | +0.03 | 0.0% | 10.0% | 5.0% | 1.15x | 1.1x | `blade_master` (+10đ) | Vạn Kiếm Triều Tông: Bộc phát kiếm sát cực hạn. |
| `huyet_the` | Huyết Thể | Tier 2 | → `co_huyet_the` (Cổ Huyết Thể) | +50 | +10 | +8 | +0.01 | 6.0% | 0.0% | 0.0% | 1.1x | 1.1x | `blood_knight` (+5đ) | Hấp Huyết Thối Thân: Hút 6% máu, +50 HP. |
| `co_huyet_the` | Cổ Huyết Thể | Tier 3 | → `thuy_to_huyet_the` (Thủy Tổ Huyết Thể) | +120 | +25 | +20 | +0.02 | 12.0% | 5.0% | 0.0% | 1.15x | 1.2x | `vampire` (+8đ) | Huyết Sát Bất Hoang: Hút 12% máu, +120 HP. |
| `thuy_to_huyet_the` | Thủy Tổ Huyết Thể | Tier 4 | Đỉnh phong (Không) | +250 | +60 | +40 | +0.03 | 20.0% | 15.0% | 5.0% | 1.25x | 1.3x | `blood_lord` (+15đ) | Huyết Hải Bất Diệt: Hút 20% máu, +250 HP. |
| `ba_the` | Bá Thể | Tier 2 | → `hoang_co_ba_the` (Hoang Cổ Bá Thể) | +80 | +15 | +25 | +0.00 | 0.0% | 10.0% | 0.0% | 0.85x | 1.35x | `warrior` (+6đ) | Bá Đạo Thể Phách: +80 Máu, +25 Phòng thủ. |
| `hoang_co_ba_the` | Hoang Cổ Bá Thể | Tier 3 | Đỉnh phong (Không) | +200 | +40 | +60 | +0.01 | 0.0% | 25.0% | 0.0% | 0.8x | 1.6x | `berserker` (+12đ) | Bá Huyết Thấu Thiên: +200 Máu, +60 Thủ. |
| `loi_dinh_the` | Lôi Đình Thể | Tier 2 | → `thien_loi_the` (Thiên Lôi Thể) | +35 | +15 | +10 | +0.02 | 0.0% | 30.0% | 0.0% | 1.1x | 1.0x | `storm_caller` (+5đ) | Lôi Quang Hộ Thể: Kháng lôi 30%, +0.02 Tốc. |
| `thien_loi_the` | Thiên Lôi Thể | Tier 3 | Đỉnh phong (Không) | +70 | +30 | +20 | +0.04 | 0.0% | 60.0% | 0.0% | 1.25x | 1.15x | `storm_caller` (+8đ) | Lôi Đình Phách Thân: Kháng 60% Thiên Kiếp. |
| `hu_khong_the` | Hư Không Thể | Tier 3 | Đỉnh phong (Không) | +60 | +35 | +10 | +0.05 | 0.0% | 0.0% | 25.0% | 1.1x | 1.2x | `void_walker` (+8đ) | Thiểm Ảnh Hư Vô: 25% né hoàn toàn đòn đánh. |
| `bat_diet_the` | Bất Diệt Thể | Tier 3 | Đỉnh phong (Không) | +180 | +15 | +50 | -0.01 | 4.0% | 30.0% | 0.0% | 0.85x | 1.4x | `paladin` (+8đ) | Kim Cương Bất Hoại: +180 Máu, +50 Thủ, kháng 30%. |
| `thai_am_the` | Thái Âm Thể | Tier 3 | Đỉnh phong (Không) | +150 | +65 | +30 | +0.03 | 0.0% | 15.0% | 10.0% | 0.9x | 1.3x | `ice_archmage` (+20đ) | Băng Phách Tuyệt Trần: +65 Công, 10% né hư không. |
| `thai_duong_the` | Thái Dương Thể | Tier 3 | Đỉnh phong (Không) | +180 | +75 | +25 | +0.03 | 0.0% | 25.0% | 0.0% | 0.9x | 1.3x | `fire_lord` (+20đ) | Thuần Dương Chân Hỏa: +75 Công, +180 Máu. |
| `hoang_co_thanh_the` | Hoang Cổ Thánh Thể | Tier 3 | Đỉnh phong (Không) | +350 | +80 | +60 | +0.03 | 8.0% | 50.0% | 0.0% | 0.75x | 2.0x | `divine_paladin` (+25đ) | Thánh Thể Dị Tượng: +350 HP, +80 Công, +60 Thủ. |
| `hon_don_the` | Hỗn Độn Thể | Tier 4 | Đỉnh phong (Không) | +500 | +120 | +80 | +0.05 | 15.0% | 70.0% | 20.0% | 0.7x | 2.5x | `chaos_overlord` (+35đ) | Vạn Cổ Độc Tôn: +500 HP, +120 Công, +80 Thủ. |
