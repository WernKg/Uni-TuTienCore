# 🧬 03. 13 Chủng Tộc, Thôn Phệ & 14 Huyết Mạch

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Xác Suất & Bảng Đầy Đủ 13 Chủng Tộc

Khi thực hiện **Nghi Thức Thức Tỉnh Bản Nguyên**, hệ thống quay phẩm cấp Chủng Tộc trước, sau đó chọn đều trong nhóm:
- **Sơ Cấp (`50%` tổng)** — gồm 5 tộc (`10%` mỗi tộc): Nhân Tộc, Ma Tộc, Long Tộc, Phượng Tộc, Tinh Linh Tộc.
- **Hiếm (`25%` tổng, có Broadcast)** — gồm 6 tộc (`~4.17%` mỗi tộc): Thiên Nhân Tộc, Hỗn Độn Tộc, U Minh Tộc, Kim Ô Tộc, Côn Bằng Tộc, Kỳ Lân Tộc.
- **Bất Hủ (`25%` tổng, Broadcast + Tiếng Rồng)** — gồm 2 tộc (`12.5%` mỗi tộc): Tiên Tộc Bất Hủ, Thánh Linh Tộc Bất Hủ.

| Chủng Tộc | Phẩm & Tỉ Lệ Nhóm | Hệ | Cảnh Khởi Đầu | HP | ATK | DEF | Thổ Nạp | Bạo Kích | Hút Máu | Tốc Chạy | Permission | Đặc Tính Độc Quyền |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| Nhân Tộc | Sơ Cấp (50%) | HUMAN | Luyện Khí (`luyen_khi`) | 1.0x | 1.0x | 1.0x | 1.0x | +0% | 0% | +0% | `huyetmach.nhantoc` | Ngộ tính cao thâm (+5 Ngộ Tính gốc), căn cơ quân bình, dễ lĩnh hội đạo pháp. |
| Ma Tộc | Sơ Cấp (50%) | DEMONIC | Luyện Khí (`luyen_khi`) | 1.15x | 1.15x | 0.95x | 1.0x | +5% | 4% | +0% | `huyetmach.matoc` | Khát chiến mãnh liệt, đòn đánh hút máu và bạo kích cao. |
| Long Tộc | Sơ Cấp (50%) | BEAST | Linh Thú (`linh_thu`) | 1.30x | 1.10x | 1.25x | 0.65x | +0% | 0% | +0% | `huyetmach.longtoc` | Long lân hộ thể, thân thể hùng vĩ, thôn phệ khí huyết tăng tu vi. |
| Phượng Tộc | Sơ Cấp (50%) | BEAST | Linh Thú (`linh_thu`) | 1.20x | 1.20x | 1.05x | 0.65x | +8% | 0% | +5% | `huyetmach.phuongtoc` | Chân hỏa niết bàn, miễn thiêu đốt, thân pháp và tốc đánh cực nhanh. |
| Tinh Linh Tộc | Sơ Cấp (50%) | HUMAN | Luyện Khí (`luyen_khi`) | 1.05x | 1.05x | 1.05x | 1.10x | +0% | 0% | +10% | `huyetmach.tinhlinhtoc` | Thân hòa tự nhiên, bước chân thanh thoát, né tránh linh hoạt. |
| Thiên Nhân Tộc | Hiếm (25%) | HUMAN | Luyện Khí (`luyen_khi`) | 1.25x | 1.25x | 1.15x | 1.25x | +0% | 0% | +5% | `huyetmach.thiennhantoc` | Dòng dõi thần thánh thượng cổ, tốc độ tu luyện tăng thêm 25%. |
| Hỗn Độn Tộc | Hiếm (25%) | DEMONIC | Luyện Khí (`luyen_khi`) | 1.35x | 1.30x | 1.20x | 1.0x | +5% | 5% | +0% | `huyetmach.hondontoc` | Thừa hưởng khí hỗn mang sơ khai, đòn đánh xuyên giáp bất hoại. |
| U Minh Tộc | Hiếm (25%) | DEMONIC | Luyện Khí (`luyen_khi`) | 1.20x | 1.35x | 1.05x | 1.0x | +12% | 8% | +0% | `huyetmach.uminhtoc` | Chúa tể cõi u minh, đòn đánh hút 12% máu (race bonus 8% + lore 12%) và nguyền làm chậm. |
| Kim Ô Tộc | Hiếm (25%) | BEAST | Linh Thú (`linh_thu`) | 1.30x | 1.40x | 1.10x | 0.65x | +15% | 0% | +5% | `huyetmach.kimotoc` | Thái Dương Chân Hỏa thiêu đốt chư thiên, bạo kích bùng nổ. |
| Côn Bằng Tộc | Hiếm (25%) | BEAST | Linh Thú (`linh_thu`) | 1.35x | 1.30x | 1.15x | 0.65x | +0% | 0% | +15% | `huyetmach.conbangtoc` | Vỗ cánh chín vạn dặm, cực tốc vô song, xé rách mọi phòng ngự, **×1.5 Linh Khí khi Thôn Phệ**. |
| Kỳ Lân Tộc | Hiếm (25%) | BEAST | Linh Thú (`linh_thu`) | 1.40x | 1.20x | 1.35x | 0.65x | +0% | 0% | +0% | `huyetmach.kylantoc` | Thụy thú cát tường, khí vận đại thịnh, phản lại 20% sát thương. |
| Tiên Tộc Bất Hủ | Bất Hủ (25%) | HUMAN | Luyện Khí (`luyen_khi`) | 1.45x | 1.45x | 1.35x | 1.35x | +0% | 0% | +5% | `huyetmach.tientoc` | Tiên khí quán đỉnh, kháng 30% Ma Đạo, **phi thăng thẳng Kim Tiên (Tier 10)**. |
| Thánh Linh Tộc Bất Hủ | Bất Hủ (25%) | HUMAN | Luyện Khí (`luyen_khi`) | 1.55x | 1.40x | 1.45x | 1.25x | +0% | 0% | +5% | `huyetmach.thanhlinhtoc` | Tinh hoa càn khôn, sinh mệnh vô tận, tự hồi 2% HP mỗi giây. |

---

## 2. Cơ Chế Độc Quyền Thú Tộc: Thôn Phệ Khí Huyết

5 chủng tộc hệ **BEAST** (*Long, Phượng, Kim Ô, Côn Bằng, Kỳ Lân*) chỉ có thể tĩnh tọa thổ nạp đến **85% thanh Linh Khí**; **15% còn lại** phải đi săn quái/Boss để **Thôn Phệ Khí Huyết** (hoặc dùng Linh Thạch/Đan Dược).

- **Công thức khi hạ Quái Thường:**
  `LinhKhí = (Tier × 5) + 20.0 + (MaxHP_Quái × 0.35)`
- **Công thức khi hạ Boss** (Vanilla Boss hoặc MythicMob có `MaxHP ≥ 250`):
  `LinhKhí = (Tier × 50) + 500.0 + (MaxHP_Boss × 1.5)`
- **Đặc quyền Côn Bằng Tộc:** Nhân **`×1.5`** tổng Linh Khí nhận được từ Thôn Phệ!

---

## 3. Nghi Thức Tẩy Luyện Huyết Mạch (`/tutien tayluyen`)

Khi tu vi chạm giới hạn cõi phàm ở **Đại Thừa Đỉnh Phong** hoặc **Thánh Thú Đỉnh Phong** (Tier 8), bạn **bắt buộc** phải hoàn thành Nghi Thức Tẩy Luyện để thức tỉnh Huyết Mạch mới có thể phi thăng lên Tier 9–16.

### 7 Điều Kiện Bắt Buộc Để Khai Mở Thần Mạch Trận
1. **Cảnh giới:** Đạt **Đại Thừa** hoặc **Thánh Thú** (`Tier ≥ 8`).
2. **Linh Khí:** Dự trữ tối thiểu **`50%`** Linh Khí tối đa hiện tại (sẽ bị tiêu hao khi làm lễ).
3. **Ngân lượng:** Có ít nhất **`100,000 Xu`**.
4. **Nguyên liệu:** `1×` **Thiên Địa Tinh Hoa** (`NETHER_STAR`).
5. **Đạo Lộ:** Đã chọn ít nhất 1 Đạo Lộ chính (`/tutien daolo`).
6. **Đạo Tàng:** Đã học ít nhất 1 Công Pháp / Võ Kỹ (`/tutien congphap`).
7. **Đạo Văn:** Đã khảm ít nhất 1 Cổ Tự Đạo Văn (`/tutien daovan`).

> Nghi thức kéo dài **8 giây** (tỷ lệ thành công **`70%`**), triệu hồi trận đồ 3D và sóng uy áp xung quanh. Thức tỉnh thành công khởi đầu ở **`40.0%` Độ Thuần Khiết**.

---

## 4. Bảng Đầy Đủ 14 Huyết Mạch Thượng Cổ

| ID | Tên Huyết Mạch | Chủng Tộc | Phẩm Cấp | HP | ATK | DEF | Crit | Hút Máu | Đặc Quyền Phi Thăng | Hiệu Ứng Độc Quyền |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `huyet_mach_nhan_hoang` | Thái Cổ Nhân Hoàng Huyết | `NHAN_TOC` | Đại Đạo Chí Tôn | ×1.5 | ×1.5 | ×1.5 | ×1.4 | 6.0% | — | Nhân Đạo Khí Vận: +35% tốc tu luyện & may mắn. |
| `huyet_mach_bat_diet_thanh_the` | Bất Diệt Thánh Thể Huyết | `NHAN_TOC` | Chí Tôn Thần Thể | ×1.7 | ×1.4 | ×1.6 | ×1.3 | 8.0% | — | Khí Huyết Kim Cương: Giảm 25% sát thương nhận. |
| `huyet_mach_thai_so_than_huyet` | Thái Sơ Thần Huyết | `THIEN_NHAN_TOC` | Thần Thoại Chí Cao | ×1.6 | ×1.65 | ×1.5 | ×1.5 | 8.0% | — | Thần Tính Khai Sơ: +40% uy lực kỹ năng. |
| `huyet_mach_tien_toc` | Vô Thượng Chân Tiên Huyết | `TIEN_TOC` | Chí Tôn Bất Hủ | ×1.65 | ×1.7 | ×1.55 | ×1.6 | 8.0% | ✔ Nhảy Kim Tiên | Tiên Khí Quán Đỉnh: Phi thăng thẳng Kim Tiên. |
| `huyet_mach_thanh_linh` | Thái Cổ Thánh Linh Huyết | `THANH_LINH_TOC` | Hỗn Nguyên Bất Hủ | ×1.8 | ×1.55 | ×1.7 | ×1.4 | 10.0% | — | Thánh Linh Bất Diệt: Hồi 3% HP tối đa mỗi 2s. |
| `huyet_mach_tinh_linh_nguyet_than` | Nguyệt Thần Chân Huyết | `TINH_LINH_TOC` | Tự Nhiên Thần Thánh | ×1.5 | ×1.55 | ×1.4 | ×1.6 | 7.0% | — | Nguyệt Ảnh Hư Ảo: 25% né hoàn toàn sát thương. |
| `huyet_mach_co_ma` | Cổ Ma Huyết Mạch | `MA_TOC` | Thần Ma Chí Tôn | ×1.65 | ×1.75 | ×1.35 | ×1.7 | 18.0% | — | Thôn Phệ Khí Huyết: Hút 18% sinh mệnh địch. |
| `huyet_mach_hoang_tuyen_u_minh` | Hoàng Tuyền U Minh Huyết | `U_MINH_TOC` | Cửu U Chí Tôn | ×1.6 | ×1.7 | ×1.45 | ×1.55 | 20.0% | — | Hoàng Tuyền Khóa Hồn: Làm chậm & nguyền rủa. |
| `huyet_mach_hon_don_khai_thien` | Khai Thiên Hỗn Độn Huyết | `HON_DON_TOC` | Hồng Mông Khởi Nguyên | ×1.75 | ×1.75 | ×1.65 | ×1.5 | 10.0% | — | Hỗn Độn Chân Lực: 30% sát thương chuẩn xuyên giáp. |
| `huyet_mach_hong_hoang_to_long` | Hồng Hoang Tổ Long Huyết | `LONG_TOC` | Thần Thú Chí Tôn | ×1.85 | ×1.7 | ×1.8 | ×1.5 | 10.0% | — | Tổ Long Uy Áp: Giảm 30% công kích kẻ địch gần. |
| `huyet_mach_bat_tu_than_phuong` | Bất Tử Thần Phượng Huyết | `PHUONG_TOC` | Thần Thú Chí Tôn | ×1.7 | ×1.8 | ×1.5 | ×1.7 | 12.0% | — | Niết Bàn Chi Hỏa: Miễn thiêu đốt, +50% tốc đánh. |
| `huyet_mach_dai_nhat_kim_o` | Đại Nhật Kim Ô Huyết | `KIM_O_TOC` | Thần Thú Chí Tôn | ×1.7 | ×1.9 | ×1.45 | ×1.8 | 8.0% | — | Thái Dương Chân Hỏa: Đòn đánh bùng nổ liệt diễm. |
| `huyet_mach_bac_minh_con_bang` | Bắc Minh Côn Bằng Huyết | `CON_BANG_TOC` | Thần Thú Chí Tôn | ×1.8 | ×1.75 | ×1.6 | ×1.6 | 10.0% | — | Hư Không Thôn Phệ: +50% Linh Khí khi thôn phệ. |
| `huyet_mach_ngu_sac_ky_lan` | Ngũ Sắc Kỳ Lân Huyết | `KY_LAN_TOC` | Thần Thú Chí Tôn | ×1.9 | ×1.6 | ×1.9 | ×1.4 | 8.0% | — | Thụy Thú Thánh Giáp: Phản 25% sát thương nhận. |

---

## 5. Tiến Hóa Độ Thuần Khiết Huyết Mạch (`40% → 100%`)

Chỉ số Huyết Mạch không cộng thẳng ngay từ đầu mà mở khóa theo **Độ Thuần Khiết**:
```text
HệSốThựcTế = 1.0 + (HệSốTốiĐa - 1.0) × max(0.1, ĐộThuầnKhiết / 100)
```
*Ví dụ:* Huyết mạch có `damage_multiplier = 1.80` ở `40%` thuần khiết sẽ cho `1 + 0.8 × 0.4 = 1.32x` công kích; khi lên `100%` sẽ phát huy đủ `1.80x`.

| Mốc Phẩm Chất | Độ Thuần Khiết | Chi Phí Xu | Tiêu Hao Linh Khí | Nguyên Liệu Yêu Cầu | Tỉ Lệ Thành Công |
| :--- | :---: | ---: | :---: | :--- | :---: |
| Khởi Nguyên (Khi Thức Tỉnh) | `40.0%` | 100,000 Xu | 50% | 1× Thiên Địa Tinh Hoa (`NETHER_STAR`) | 70% |
| Huyền Phẩm Sơ Kỳ | `60.0%` | 50,000 Xu | 25% | 5× Toái Phiến Linh Thạch (`AMETHYST_SHARD`) | 75% |
| Địa Phẩm Hậu Kỳ | `80.0%` | 150,000 Xu | 50% | 3× Mảnh Vỡ Hư Không (`ECHO_SHARD`) | 55% |
| Thiên Phẩm Đỉnh Phong | `95.0%` | 300,000 Xu | 75% | 1× Thiên Địa Tinh Hoa (`NETHER_STAR`) | 35% |
| Thần Phẩm Chí Tôn | `100.0%` | 500,000 Xu | 100% | 2× Thiên Địa Tinh Hoa (`NETHER_STAR`) | 20% |
