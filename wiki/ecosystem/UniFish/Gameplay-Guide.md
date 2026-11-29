# 🎮 Cẩm Nang Ngư Phủ (105 Loài Cá & Minigame) — UniFish

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Cơ Chế Câu Cá & Chống Auto-Fish

- **Thế giới áp dụng:** `world, spawn, dungeon` (khoảng cách tối đa `25.0m`).
- **Minigame Thanh Con Trỏ (Reel Bar QTE):** Thanh 20 ô, vùng xanh 4 ô (nâng lên 7 ô với *Vật Tổ Hải Vương*), bấm Chuột Phải khi con trỏ vàng chạm vùng xanh để kéo từng nhịp (`COMMON: 1 nhịp → MYTHIC: 5 nhịp`).
- **Cá Phản Đòn (QTE Phím `W/A/S/D`):** Sau khi kéo thanh xong, cá hiếm sẽ vùng vẫy:
  - Số lần phải né: **Common `0` · Uncommon `1` · Rare `2` · Epic `3` · Mythic `4` lần**.
  - Có `2.5 giây` bấm đúng phím `W / A / S / D` hiển thị trên màn hình; bấm sai hoặc trễ sẽ nhận **4.0 sát thương + đẩy lùi + mất cá**.
- **Cạn Kiệt Điểm Câu (Anti-AFK):** Câu liên tục **5 con trong bán kính 10 block** sẽ làm cạn ổ cá (chỉ ra Common/Uncommon) cho tới khi bạn di chuyển ra khỏi vùng 10 block.
- **Sự Kiện Thủy Thần & Cuối Tuần:**
  - **Cột Nước Thần Bí:** Tự xuất hiện mỗi **120 phút** (kéo dài 3 phút, bán kính 10m), nhân **`×3.5` tỉ lệ cá hiếm** và giảm cá thường còn `0.3x`.
  - **Sự Kiện Cuối Tuần (Thứ 7 & CN):** Mỗi ngày quay 1 buff toàn server: *Bão Cá Hiếm* (**+50% cá hiếm**), *Thủy Quái Biển Khơi* (**+25% chiều dài**), hoặc *Cơn Sốt Thương Nhân* (**+30% giá bán**).

---

## 2. 5 Phẩm Chất & Tỉ Lệ Rơi Tự Nhiên (`fish.yml`)

**Công thức giá bán tại `/banca`:** `Giá = base_price + (ChiềuDài_cm × price_per_cm)` *(×1.25 nếu mang Vật Tổ Hải Vương; ×1.30 nếu có buff Cuối Tuần)*.

| Bậc | Tên Bậc | Số Loài | Tỉ Lệ Gốc | Độ Khó & Phản Đòn | Broadcast |
| :--- | :--- | :---: | :---: | :--- | :---: |
| `COMMON` | Common | 21 loài | **57.04%** | Giai 1 (`0` lần né phản đòn) | Không |
| `UNCOMMON` | Uncommon | 21 loài | **27.72%** | Giai 2 (`1` lần né phản đòn) | Không |
| `RARE` | Rare | 21 loài | **9.28%** | Giai 3 (`2` lần né phản đòn) | ✔ Có |
| `EPIC` | Epic | 21 loài | **3.62%** | Giai 4 (`3` lần né phản đòn) | ✔ Có |
| `MYTHIC` | Mythic | 21 loài | **2.35%** | Giai 5 (`4` lần né phản đòn) | ✔ Có |

---

## 3. 4 Vật Phẩm Hỗ Trợ Câu Cá (`items.yml`)

| ID | Tên Vật Phẩm | Vật Liệu | Hiệu Quả Thực Tế |
| :--- | :--- | :--- | :--- |
| `NEPTUNE_BLESSING_TOTEM` | [Vật Tổ Hải Vương] | `TOTEM_OF_UNDYING` | Đặt ở thanh công cụ (hàng có cần câu): • Mở rộng thanh bắt cá +75% • Tăng +15% kích thước cá câu • Tăng +25% giá bán cá tại /banca |
| `FISH_BAIT_ENCHANTED` | [Mồi Câu Pháp Thuật] | `GLOW_INK_SAC` | Đặt ở thanh công cụ hoặc túi đồ: Tự động tiêu hao khi cá cắn câu, giảm thời gian chờ & tăng +100% cá hiếm. |
| `OCEAN_PEARL` | [Ngọc Trai Đại Dương] | `ENDER_PEARL` | Chuột phải để sử dụng: Ban phước Thở Dưới Nước (10p), Dolphin Grace (5p) & May Mắn Biển Sâu (10p). |
| `GOLDEN_FISH_SCALE` | [Vảy Cá Vàng Thần] | `GOLD_NUGGET` | Chuột phải: Bán nhanh nhận ngay 100,000 Xu hoặc dùng làm nguyên liệu chế tác. |

---

## 4. Bảng Đầy Đủ Toàn Bộ 105 Loài Cá

### Bậc `COMMON` (21 loài)

| ID | Tên Loài Cá | Vật Liệu & CMD | Kích Thước | Công Thức Giá | Khoảng Giá Bán | Trọng Số |
| :--- | :--- | :--- | :---: | :---: | ---: | :---: |
| `ca_ro` | [COMMON] Cá Rô | `COD` (`CMD:101`) | 8–20 cm | 30 + 2/cm | 46 – 70 Xu | 50 |
| `ca_chep` | [COMMON] Cá Chép | `COD` (`CMD:102`) | 12–35 cm | 50 + 3/cm | 86 – 155 Xu | 45 |
| `ca_diec` | [COMMON] Cá Diếc | `COD` (`CMD:103`) | 10–25 cm | 40 + 2.5/cm | 65 – 102.5 Xu | 40 |
| `ca_tram` | [COMMON] Cá Trắm | `COD` (`CMD:104`) | 15–40 cm | 60 + 3.5/cm | 112.5 – 200 Xu | 35 |
| `ca_chim` | [COMMON] Cá Chim | `COD` (`CMD:105`) | 12–30 cm | 55 + 3/cm | 91 – 145 Xu | 30 |
| `ca_bong` | [COMMON] Cá Bống | `COD` (`CMD:106`) | 6–18 cm | 25 + 2/cm | 37 – 61 Xu | 30 |
| `ca_linh` | [COMMON] Cá Linh | `COD` (`CMD:107`) | 5–15 cm | 20 + 1.8/cm | 29 – 47 Xu | 30 |
| `ca_tre` | [COMMON] Cá Trê | `COD` (`CMD:108`) | 15–45 cm | 65 + 3.2/cm | 113 – 209 Xu | 28 |
| `ca_sac` | [COMMON] Cá Sặc | `COD` (`CMD:109`) | 8–22 cm | 35 + 2.2/cm | 52.6 – 83.4 Xu | 25 |
| `ca_com` | [COMMON] Cá Cơm | `COD` (`CMD:110`) | 4–12 cm | 15 + 1.5/cm | 21 – 33 Xu | 25 |
| `ca_nhech_ngot` | [COMMON] Cá Nhệch Đồng | `COD` (`CMD:111`) | 12–30 cm | 45 + 2.8/cm | 78.6 – 129 Xu | 22 |
| `ca_keo` | [COMMON] Cá Kèo | `COD` (`CMD:112`) | 7–18 cm | 28 + 2.1/cm | 42.7 – 65.8 Xu | 22 |
| `ca_basa` | [COMMON] Cá Ba Sa | `COD` (`CMD:113`) | 18–48 cm | 70 + 3.6/cm | 134.8 – 242.8 Xu | 20 |
| `ca_dieu_hong` | [COMMON] Cá Diêu Hồng | `COD` (`CMD:114`) | 14–38 cm | 58 + 3.1/cm | 101.4 – 175.8 Xu | 20 |
| `ca_chim_trang` | [COMMON] Cá Chim Trắng | `COD` (`CMD:115`) | 10–28 cm | 48 + 2.9/cm | 77 – 129.2 Xu | 18 |
| `ca_me` | [COMMON] Cá Mè | `COD` (`CMD:116`) | 16–42 cm | 62 + 3.4/cm | 116.4 – 204.8 Xu | 18 |
| `ca_nheo` | [COMMON] Cá Nheo | `COD` (`CMD:117`) | 15–40 cm | 54 + 3/cm | 99 – 174 Xu | 16 |
| `ca_chay_dong` | [COMMON] Cá Cháy Đồng | `COD` (`CMD:118`) | 9–24 cm | 36 + 2.3/cm | 56.7 – 91.2 Xu | 16 |
| `ca_chua` | [COMMON] Cá Chừa | `COD` (`CMD:119`) | 11–27 cm | 42 + 2.6/cm | 70.6 – 112.2 Xu | 15 |
| `ca_tran` | [COMMON] Cá Trán | `COD` (`CMD:120`) | 13–32 cm | 52 + 2.9/cm | 89.7 – 144.8 Xu | 15 |
| `ca_ro_phi` | [COMMON] Cá Rô Phi | `COD` (`CMD:121`) | 10–30 cm | 46 + 2.7/cm | 73 – 127 Xu | 15 |
### Bậc `UNCOMMON` (21 loài)

| ID | Tên Loài Cá | Vật Liệu & CMD | Kích Thước | Công Thức Giá | Khoảng Giá Bán | Trọng Số |
| :--- | :--- | :--- | :---: | :---: | ---: | :---: |
| `ca_hoi` | [UNCOMMON] Cá Hồi | `SALMON` (`CMD:201`) | 25–70 cm | 120 + 5/cm | 245 – 470 Xu | 25 |
| `ca_loc` | [UNCOMMON] Cá Lóc | `SALMON` (`CMD:202`) | 30–75 cm | 150 + 6/cm | 330 – 600 Xu | 22 |
| `ca_thu` | [UNCOMMON] Cá Thu | `SALMON` (`CMD:203`) | 35–85 cm | 180 + 7/cm | 425 – 775 Xu | 20 |
| `ca_mu` | [UNCOMMON] Cá Mú | `SALMON` (`CMD:204`) | 40–90 cm | 200 + 8/cm | 520 – 920 Xu | 18 |
| `ca_bop` | [UNCOMMON] Cá Bớp | `SALMON` (`CMD:205`) | 45–100 cm | 250 + 9/cm | 655 – 1,150 Xu | 15 |
| `ca_chay` | [UNCOMMON] Cá Cháy | `SALMON` (`CMD:206`) | 20–60 cm | 140 + 5.5/cm | 250 – 470 Xu | 15 |
| `ca_chem` | [UNCOMMON] Cá Chẽm | `SALMON` (`CMD:207`) | 30–80 cm | 170 + 6.5/cm | 365 – 690 Xu | 14 |
| `ca_nuc` | [UNCOMMON] Cá Nục | `SALMON` (`CMD:208`) | 18–50 cm | 110 + 4.8/cm | 196.4 – 350 Xu | 14 |
| `ca_nhech` | [UNCOMMON] Cá Nhệch | `SALMON` (`CMD:209`) | 40–110 cm | 220 + 8.5/cm | 560 – 1,155 Xu | 12 |
| `ca_ho` | [UNCOMMON] Cá Hố | `SALMON` (`CMD:210`) | 50–130 cm | 280 + 9.5/cm | 755 – 1,515 Xu | 12 |
| `ca_bich` | [UNCOMMON] Cá Bích | `SALMON` (`CMD:211`) | 22–65 cm | 160 + 6.2/cm | 296.4 – 563 Xu | 10 |
| `ca_cam` | [UNCOMMON] Cá Cam | `SALMON` (`CMD:212`) | 28–72 cm | 175 + 6.8/cm | 365.4 – 664.6 Xu | 10 |
| `ca_song` | [UNCOMMON] Cá Song | `SALMON` (`CMD:213`) | 32–82 cm | 190 + 7.2/cm | 420.4 – 780.4 Xu | 10 |
| `ca_duoi_cay` | [UNCOMMON] Cá Đuối Cờ | `SALMON` (`CMD:214`) | 36–88 cm | 210 + 7.8/cm | 490.8 – 896.4 Xu | 9 |
| `ca_cho` | [UNCOMMON] Cá Chó | `SALMON` (`CMD:215`) | 38–92 cm | 230 + 8.2/cm | 541.6 – 984.4 Xu | 9 |
| `ca_tuyet` | [UNCOMMON] Cá Tuyết | `SALMON` (`CMD:216`) | 42–96 cm | 240 + 8.6/cm | 601.2 – 1,065.6 Xu | 8 |
| `ca_chep_giam` | [UNCOMMON] Cá Chép Giảm | `SALMON` (`CMD:217`) | 24–68 cm | 155 + 6.1/cm | 301.4 – 569.8 Xu | 8 |
| `ca_bich_hai` | [UNCOMMON] Cá Bích Hải | `SALMON` (`CMD:218`) | 34–84 cm | 205 + 7.6/cm | 463.4 – 843.4 Xu | 8 |
| `ca_chim_den` | [UNCOMMON] Cá Chim Đen | `SALMON` (`CMD:219`) | 26–74 cm | 165 + 6.4/cm | 331.4 – 638.6 Xu | 7 |
| `ca_bop_bien` | [UNCOMMON] Cá Bớp Biển | `SALMON` (`CMD:220`) | 44–98 cm | 245 + 8.8/cm | 632.2 – 1,107.4 Xu | 7 |
| `ca_khoai` | [UNCOMMON] Cá Khoai | `SALMON` (`CMD:221`) | 16–46 cm | 105 + 4.5/cm | 177 – 312 Xu | 7 |
### Bậc `RARE` (21 loài)

| ID | Tên Loài Cá | Vật Liệu & CMD | Kích Thước | Công Thức Giá | Khoảng Giá Bán | Trọng Số |
| :--- | :--- | :--- | :---: | :---: | ---: | :---: |
| `ca_ngu` | [RARE] Cá Ngừ | `TROPICAL_FISH` (`CMD:301`) | 60–180 cm | 450 + 15/cm | 1,350 – 3,150 Xu | 12 |
| `ca_noc` | [RARE] Cá Nóc | `PUFFERFISH` (`CMD:302`) | 20–50 cm | 500 + 20/cm | 900 – 1,500 Xu | 10 |
| `ca_kiem` | [RARE] Cá Kiếm | `TROPICAL_FISH` (`CMD:303`) | 80–220 cm | 650 + 22/cm | 2,410 – 5,490 Xu | 10 |
| `ca_duoi` | [RARE] Cá Đuối | `TROPICAL_FISH` (`CMD:304`) | 70–160 cm | 700 + 25/cm | 2,450 – 4,700 Xu | 8 |
| `ca_map` | [RARE] Cá Mập | `TROPICAL_FISH` (`CMD:305`) | 100–300 cm | 900 + 30/cm | 3,900 – 9,900 Xu | 6 |
| `ca_hoang_kim` | [RARE] Cá Hoàng Kim | `TROPICAL_FISH` (`CMD:306`) | 50–150 cm | 1,000 + 35/cm | 2,750 – 6,250 Xu | 5 |
| `ca_mat_troi` | [RARE] Cá Mặt Trời | `TROPICAL_FISH` (`CMD:307`) | 120–280 cm | 1,100 + 38/cm | 5,660 – 11,740 Xu | 5 |
| `ca_long_den` | [RARE] Cá Lồng Đèn | `TROPICAL_FISH` (`CMD:308`) | 30–90 cm | 1,250 + 40/cm | 2,450 – 4,850 Xu | 4 |
| `ca_rong` | [RARE] Cá Rồng | `TROPICAL_FISH` (`CMD:309`) | 60–170 cm | 1,350 + 42/cm | 3,870 – 8,490 Xu | 4 |
| `ca_bac_can` | [RARE] Cá Bạc Cản | `TROPICAL_FISH` (`CMD:310`) | 90–210 cm | 1,400 + 45/cm | 5,450 – 10,850 Xu | 3 |
| `ca_heo_bien` | [RARE] Cá Heo Biển | `TROPICAL_FISH` (`CMD:311`) | 110–260 cm | 1,450 + 46/cm | 6,510 – 13,410 Xu | 3 |
| `ca_phat_quang` | [RARE] Cá Phát Quang | `TROPICAL_FISH` (`CMD:312`) | 40–110 cm | 1,500 + 48/cm | 3,420 – 6,780 Xu | 3 |
| `ca_san_san` | [RARE] Cá San Hô | `TROPICAL_FISH` (`CMD:313`) | 25–75 cm | 1,550 + 50/cm | 2,800 – 5,300 Xu | 2 |
| `ca_da_hoa` | [RARE] Cá Đá Hoa | `TROPICAL_FISH` (`CMD:314`) | 65–175 cm | 1,600 + 52/cm | 4,980 – 10,700 Xu | 2 |
| `ca_tuyet_son` | [RARE] Cá Tuyết Sơn | `TROPICAL_FISH` (`CMD:315`) | 85–195 cm | 1,650 + 54/cm | 6,240 – 12,180 Xu | 2 |
| `ca_am_duong` | [RARE] Cá Âm Dương | `TROPICAL_FISH` (`CMD:316`) | 95–225 cm | 1,700 + 56/cm | 7,020 – 14,300 Xu | 2 |
| `ca_lam_tinh` | [RARE] Cá Lam Tinh | `TROPICAL_FISH` (`CMD:317`) | 75–185 cm | 1,750 + 58/cm | 6,100 – 12,480 Xu | 2 |
| `ca_bich_long` | [RARE] Cá Bích Long | `TROPICAL_FISH` (`CMD:318`) | 105–245 cm | 1,800 + 60/cm | 8,100 – 16,500 Xu | 1 |
| `ca_bach_ngoc` | [RARE] Cá Bạch Ngọc | `TROPICAL_FISH` (`CMD:319`) | 115–255 cm | 1,850 + 62/cm | 8,980 – 17,660 Xu | 1 |
| `ca_thach_nham` | [RARE] Cá Thạch Nham | `TROPICAL_FISH` (`CMD:320`) | 125–265 cm | 1,900 + 64/cm | 9,900 – 18,860 Xu | 1 |
| `ca_kim_cuc` | [RARE] Cá Kim Cúc | `TROPICAL_FISH` (`CMD:321`) | 135–275 cm | 1,950 + 66/cm | 10,860 – 20,100 Xu | 1 |
### Bậc `EPIC` (21 loài)

| ID | Tên Loài Cá | Vật Liệu & CMD | Kích Thước | Công Thức Giá | Khoảng Giá Bán | Trọng Số |
| :--- | :--- | :--- | :---: | :---: | ---: | :---: |
| `ca_voi` | [EPIC] Cá Voi | `PRISMARINE_SHARD` (`CMD:401`) | 200–600 cm | 1,500 + 40/cm | 9,500 – 25,500 Xu | 5 |
| `ca_phuong` | [EPIC] Cá Phượng | `PRISMARINE_SHARD` (`CMD:402`) | 90–250 cm | 1,800 + 50/cm | 6,300 – 14,300 Xu | 4 |
| `ca_bich_ngoc` | [EPIC] Cá Bích Ngọc | `PRISMARINE_SHARD` (`CMD:403`) | 100–280 cm | 2,200 + 60/cm | 8,200 – 19,000 Xu | 3 |
| `thuy_quai` | [EPIC] Thủy Quái | `PRISMARINE_SHARD` (`CMD:404`) | 150–400 cm | 3,000 + 75/cm | 14,250 – 33,000 Xu | 2 |
| `huyen_vu` | [EPIC] Huyền Vũ | `PRISMARINE_SHARD` (`CMD:405`) | 180–450 cm | 3,500 + 80/cm | 17,900 – 39,500 Xu | 2 |
| `ca_tinh_ha` | [EPIC] Cá Tinh Hà | `PRISMARINE_SHARD` (`CMD:406`) | 120–320 cm | 3,800 + 85/cm | 14,000 – 31,000 Xu | 2 |
| `ca_bang_phuong` | [EPIC] Băng Phượng | `PRISMARINE_SHARD` (`CMD:407`) | 140–360 cm | 4,200 + 90/cm | 16,800 – 36,600 Xu | 2 |
| `thuy_ho_ngu` | [EPIC] Thủy Hồ Ngư | `PRISMARINE_SHARD` (`CMD:408`) | 160–380 cm | 4,500 + 95/cm | 19,700 – 40,600 Xu | 1 |
| `hoa_long_ngu` | [EPIC] Hỏa Long Ngư | `PRISMARINE_SHARD` (`CMD:409`) | 170–420 cm | 4,800 + 98/cm | 21,460 – 45,960 Xu | 1 |
| `bach_ho_bien` | [EPIC] Bạch Hổ Biển | `PRISMARINE_SHARD` (`CMD:410`) | 200–500 cm | 5,000 + 100/cm | 25,000 – 55,000 Xu | 1 |
| `ca_huyen_thoai` | [EPIC] Cá Huyền Thoại | `PRISMARINE_SHARD` (`CMD:411`) | 210–520 cm | 5,200 + 105/cm | 27,250 – 59,800 Xu | 1 |
| `ca_khung_long` | [EPIC] Cá Khủng Long | `PRISMARINE_SHARD` (`CMD:412`) | 220–540 cm | 5,400 + 110/cm | 29,600 – 64,800 Xu | 1 |
| `ca_lang_vuong` | [EPIC] Cá Lăng Vương | `PRISMARINE_SHARD` (`CMD:413`) | 230–560 cm | 5,600 + 115/cm | 32,050 – 70,000 Xu | 1 |
| `thien_than_ngu` | [EPIC] Thiên Thần Ngư | `PRISMARINE_SHARD` (`CMD:414`) | 240–580 cm | 5,800 + 120/cm | 34,600 – 75,400 Xu | 1 |
| `hac_am_ngu` | [EPIC] Hắc Ám Ngư | `PRISMARINE_SHARD` (`CMD:415`) | 250–600 cm | 6,000 + 125/cm | 37,250 – 81,000 Xu | 1 |
| `ca_da_quang` | [EPIC] Cá Dạ Quang | `PRISMARINE_SHARD` (`CMD:416`) | 260–620 cm | 6,200 + 130/cm | 40,000 – 86,800 Xu | 1 |
| `ca_bac_dou` | [EPIC] Cá Bắc Đẩu | `PRISMARINE_SHARD` (`CMD:417`) | 270–640 cm | 6,400 + 135/cm | 42,850 – 92,800 Xu | 1 |
| `ca_nam_tao` | [EPIC] Cá Nam Tào | `PRISMARINE_SHARD` (`CMD:418`) | 280–660 cm | 6,600 + 140/cm | 45,800 – 99,000 Xu | 1 |
| `ca_kristal` | [EPIC] Cá Pha Lê | `PRISMARINE_SHARD` (`CMD:419`) | 290–680 cm | 6,800 + 145/cm | 48,850 – 105,400 Xu | 1 |
| `ca_vortex` | [EPIC] Cá Xoáy Nước | `PRISMARINE_SHARD` (`CMD:420`) | 300–700 cm | 7,000 + 150/cm | 52,000 – 112,000 Xu | 1 |
| `ca_thiet_giap` | [EPIC] Cá Thiết Giáp | `PRISMARINE_SHARD` (`CMD:421`) | 310–720 cm | 7,200 + 155/cm | 55,250 – 118,800 Xu | 1 |
### Bậc `MYTHIC` (21 loài)

| ID | Tên Loài Cá | Vật Liệu & CMD | Kích Thước | Công Thức Giá | Khoảng Giá Bán | Trọng Số |
| :--- | :--- | :--- | :---: | :---: | ---: | :---: |
| `long_vuong` | [MYTHIC] Long Vương | `PRISMARINE_CRYSTALS` (`CMD:501`) | 250–700 cm | 5,000 + 100/cm | 30,000 – 75,000 Xu | 2 |
| `than_long` | [MYTHIC] Thần Long | `PRISMARINE_CRYSTALS` (`CMD:502`) | 300–850 cm | 8,000 + 150/cm | 53,000 – 135,500 Xu | 1 |
| `than_bien` | [MYTHIC] Thần Biển | `PRISMARINE_CRYSTALS` (`CMD:503`) | 350–1000 cm | 10,000 + 200/cm | 80,000 – 210,000 Xu | 1 |
| `kraken` | [MYTHIC] Kraken | `PRISMARINE_CRYSTALS` (`CMD:504`) | 400–1200 cm | 12,000 + 220/cm | 100,000 – 276,000 Xu | 1 |
| `leviathan` | [MYTHIC] Leviathan | `PRISMARINE_CRYSTALS` (`CMD:505`) | 500–1500 cm | 15,000 + 250/cm | 140,000 – 390,000 Xu | 1 |
| `cuu_long` | [MYTHIC] Cửu Long | `PRISMARINE_CRYSTALS` (`CMD:506`) | 600–1800 cm | 20,000 + 300/cm | 200,000 – 560,000 Xu | 1 |
| `bich_hai_long` | [MYTHIC] Bích Hải Long | `PRISMARINE_CRYSTALS` (`CMD:507`) | 700–2000 cm | 25,000 + 350/cm | 270,000 – 725,000 Xu | 1 |
| `thai_co_ngu` | [MYTHIC] Thái Cổ Ngư | `PRISMARINE_CRYSTALS` (`CMD:508`) | 800–2200 cm | 28,000 + 380/cm | 332,000 – 864,000 Xu | 1 |
| `hai_than_vuong` | [MYTHIC] Hải Thần Vương | `PRISMARINE_CRYSTALS` (`CMD:509`) | 900–2500 cm | 32,000 + 420/cm | 410,000 – 1,082,000 Xu | 1 |
| `vo_cuc_ngu` | [MYTHIC] Vô Cực Ngư | `PRISMARINE_CRYSTALS` (`CMD:510`) | 1000–3000 cm | 40,000 + 500/cm | 540,000 – 1,540,000 Xu | 1 |
| `thiet_la_han` | [MYTHIC] Thiết La Hán | `PRISMARINE_CRYSTALS` (`CMD:511`) | 1100–3200 cm | 42,000 + 520/cm | 614,000 – 1,706,000 Xu | 1 |
| `hai_quang_vuong` | [MYTHIC] Hải Quang Vương | `PRISMARINE_CRYSTALS` (`CMD:512`) | 1200–3400 cm | 45,000 + 550/cm | 705,000 – 1,915,000 Xu | 1 |
| `hoang_kim_thuy_tinh` | [MYTHIC] Hoàng Kim Thủy Tinh | `PRISMARINE_CRYSTALS` (`CMD:513`) | 1300–3600 cm | 48,000 + 580/cm | 802,000 – 2,136,000 Xu | 1 |
| `tam_dau_long` | [MYTHIC] Tam Đầu Long | `PRISMARINE_CRYSTALS` (`CMD:514`) | 1400–3800 cm | 50,000 + 600/cm | 890,000 – 2,330,000 Xu | 1 |
| `u_linh_hai_vuong` | [MYTHIC] U Linh Hải Vương | `PRISMARINE_CRYSTALS` (`CMD:515`) | 1500–4000 cm | 55,000 + 650/cm | 1,030,000 – 2,655,000 Xu | 1 |
| `than_thoai_thu` | [MYTHIC] Thần Thoại Thú | `PRISMARINE_CRYSTALS` (`CMD:516`) | 1600–4200 cm | 60,000 + 700/cm | 1,180,000 – 3,000,000 Xu | 1 |
| `ngoc_long_vuong` | [MYTHIC] Ngọc Long Vương | `PRISMARINE_CRYSTALS` (`CMD:517`) | 1700–4400 cm | 65,000 + 750/cm | 1,340,000 – 3,365,000 Xu | 1 |
| `hac_hai_long` | [MYTHIC] Hắc Hải Long | `PRISMARINE_CRYSTALS` (`CMD:518`) | 1800–4600 cm | 70,000 + 800/cm | 1,510,000 – 3,750,000 Xu | 1 |
| `bich_tinh_long` | [MYTHIC] Bích Tinh Long | `PRISMARINE_CRYSTALS` (`CMD:519`) | 1900–4800 cm | 75,000 + 850/cm | 1,690,000 – 4,155,000 Xu | 1 |
| `chu_tuoc_bien` | [MYTHIC] Chu Tước Biển | `PRISMARINE_CRYSTALS` (`CMD:520`) | 2000–5000 cm | 80,000 + 900/cm | 1,880,000 – 4,580,000 Xu | 1 |
| `thai_co_hai_vuong` | [MYTHIC] Thái Cổ Hải Vương | `PRISMARINE_CRYSTALS` (`CMD:521`) | 2500–6000 cm | 100,000 + 1,000/cm | 2,600,000 – 6,100,000 Xu | 1 |
