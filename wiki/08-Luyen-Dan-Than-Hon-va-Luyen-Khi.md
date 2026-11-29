# ⚗️ 08. Luyện Đan, Đan Sư, Thần Hồn, Luyện Khí & Yêu Thú

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Hệ Thống Luyện Đan (`/tutien luyendan`)

### Mở Khóa 5 Lò Luyện Đan Song Song
- **Lò #1:** Mở sẵn miễn phí.
- **Lò #2:** `10,000 Xu` · **Lò #3:** `25,000 Xu` · **Lò #4:** `50,000 Xu` · **Lò #5:** `100,000 Xu`.

### Công Thức Thời Gian, Thành Công & Phẩm Chất
- **Thời gian luyện:** `max(3s, (10s + GiaiĐan × 5s) × (1 - GiảmThờiGian_ĐanSư - GiảmThờiGian_ThầnHồn))`
- **Tỷ lệ thành công:** `min(98%, GốcĐanPhương + BonusĐanSư + BonusThầnHồn)` *(Đan Giai ≥ 4 đòi hỏi Đan Sư tối thiểu bậc `Giai - 2`)*
- **Nổ nhiều viên (Batch Craft):** Nếu Đan Sư có `max_batch_craft > 1`, có **`35%`** cơ hội luyện ra thêm từ 1 đến `min(3, max_batch_craft)` viên!
- **5 Phẩm Chất Đan Dược (`PillQuality`):**

| Phẩm Chất | Điều Kiện Xuất Hiện | Hệ Số Tu Vi / EXP | Hệ Số Đan Độc | Hiệu Ứng Đặc Biệt |
| :--- | :--- | :---: | :---: | :--- |
| **Hạ Phẩm** | Mặc định | `1.00x` | `1.00x` | Đan dược tiêu chuẩn |
| **Trung Phẩm** | Khi kích hoạt Đột Biến (`45%` trong nhóm đột biến) | `1.25x` | `0.85x` | Giảm 15% độc tố |
| **Thượng Phẩm** | Khi kích hoạt Đột Biến (`30%`) | `1.60x` | `0.65x` | Giảm 35% độc tố |
| **Cực Phẩm** | Khi kích hoạt Đột Biến (`17%`–`25%`) | `2.20x` | `0.40x` | Giảm 60% độc tố |
| **Thần Phẩm Đan Vân** | Từ **Thánh Cảnh Thần Hồn (Cấp 4+)** (`8%` khi đột biến) | **`3.50x`** | **`0.00x` (Vô Độc)** | Sét đánh giả + **Broadcast toàn server**! |

- **Bạo Lò & Đan Độc:** Khi luyện thất bại có nguy cơ Bạo Lò (`25% + Giai×8% - Hồn×6% - ĐanSư×3%`, tối thiểu `10%`), gây mất HP, cộng `+25` Thương Thế, tăng Đan Độc và rơi `1–2×` **Đan Cặn Xỉ Tro** (dùng bón Dược Viên Động Phủ giảm 5 phút). Trần Đan Độc là **`100.0`** — vượt ngưỡng sẽ bị phản phệ (Làm Chậm + Độc); giải độc bằng **Thanh Độc Tẩy Tủy Đan**, **Tẩy Tủy Tiên Đan** hoặc **Linh Tuyền Động Phủ**.

### Bảng 7 Đan Phương (`alchemy.yml`)
| ID | Tên Đan Dược | Giai | Thành Công Gốc | Đan EXP | Đan Độc | Đột Phá / Tác Dụng | Dược Liệu | Mô tả |
| :--- | :--- | :---: | :---: | ---: | :---: | :---: | :--- | :--- |
| `tu_khi_dan` | Tụ Khí Đan | Giai 1 | 95% | 300 | +2.0% | +20% | linh_thao ×2 | Linh đan sơ giai giúp tụ khí khai mạch. |
| `thong_mach_dan` | Thông Mạch Đan | Giai 1 | 90% | 800 | +3.0% | +25% | linh_thao ×3, linh_dich ×1 | Đả thông 15 tầng kinh mạch Luyện Khí. |
| `truc_co_dan` | Trúc Cơ Đan | Giai 1 | 85% | 2,500 | +4.0% | +15% | linh_thao ×3, tuyet_lien ×1 | Đan cực phẩm đúc Đạo Cơ vững chắc. |
| `thanh_doc_dan` | Thanh Độc Tẩy Tủy Đan | Giai 2 | 90% | 500 | +0.0% | Giải 30% Đan Độc | thanh_tam_thao ×2, linh_dich ×1 | Thanh lọc kinh mạch, giảm 30% Đan Độc. |
| `nguyen_anh_dan` | Nguyên Anh Đan | Giai 3 | 70% | 25,000 | +8.0% | +20% | nguyen_anh_qua ×1, thien_nien_linh_chi ×2 | Cố bản bồi nguyên, trợ ngưng Nguyên Anh. |
| `hoa_than_dan` | Hóa Thần Đan | Giai 4 | 60% | 80,000 | +12.0% | +25% | hoa_than_thao ×2, ngu_sac_linh_hoa ×1 | Luyện hóa thần thức, phá cảnh Hóa Thần. |
| `do_kiep_dan` | Cửu Chuyển Độ Kiếp Đan | Giai 5 | 50% | 300,000 | +20.0% | +35% | thien_loi_tinh ×2, bat_diet_thao ×1 | Nghịch thiên đan, +35% vượt Thiên Kiếp. |

---

## 2. 10 Cấp Bậc Luyện Dược Sư (`/tutien luyenduocsu`)

| Cấp | Danh Hiệu | Đan EXP Cần | Đan Yêu Cầu | Thần Hồn Cần | +HP / +ATK / +DEF | Kháng Đan Độc | +Thành Công | Giảm Thời Gian | Luyện Gộp | Dược Viên |
| :---: | :--- | ---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Bậc 0 | Nhập Môn Luyện Dược Sư | 0 | Giai 0 | Hồn 1.1 | +0 / +0 / +0 | 0% | +0% | -0% | Tối đa 1 viên | +0% |
| Bậc 1 | Nhất Phẩm Luyện Dược Sư | 500 | Giai 1 | Hồn 1.3 | +15 / +3 / +2 | 8% | +4% | -5% | Tối đa 2 viên | +5% |
| Bậc 2 | Nhị Phẩm Luyện Dược Sư | 1,500 | Giai 2 | Hồn 1.4 | +30 / +6 / +4 | 15% | +7% | -10% | Tối đa 3 viên | +10% |
| Bậc 3 | Tam Phẩm Luyện Dược Sư | 4,000 | Giai 3 | Hồn 2.1 | +50 / +10 / +8 | 22% | +10% | -15% | Tối đa 4 viên | +15% |
| Bậc 4 | Tứ Phẩm Luyện Dược Sư | 10,000 | Giai 4 | Hồn 2.3 | +80 / +16 / +14 | 30% | +14% | -20% | Tối đa 5 viên | +20% |
| Bậc 5 | Ngũ Phẩm Luyện Dược Sư | 25,000 | Giai 5 | Hồn 3.1 | +130 / +25 / +22 | 40% | +18% | -25% | Tối đa 6 viên | +25% |
| Bậc 6 | Lục Phẩm Luyện Dược Sư | 60,000 | Giai 6 | Hồn 3.3 | +200 / +38 / +35 | 50% | +22% | -30% | Tối đa 7 viên | +30% |
| Bậc 7 | Thất Phẩm Đan Vương | 150,000 | Giai 7 | Hồn 4.1 | +320 / +60 / +55 | 60% | +26% | -35% | Tối đa 8 viên | +35% |
| Bậc 8 | Bát Phẩm Đan Hoàng | 400,000 | Giai 8 | Hồn 4.4 | +500 / +95 / +85 | 72% | +30% | -42% | Tối đa 9 viên | +42% |
| Bậc 9 | Cửu Phẩm Đan Đế | 1,000,000 | Giai 9 | Hồn 5.4 | +1,000 / +160 / +150 | 85% | +35% | -50% | Tối đa 10 viên | +50% |

---

## 3. 5 Đại Cảnh Giới Thần Hồn (`/tutien linhhon`)

Mỗi cảnh giới Thần Hồn gồm 4 tiểu cảnh (`Sơ Kỳ`, `Trung Kỳ`, `Hậu Kỳ`, `Đỉnh Phong`). EXP cần cho mỗi tiểu cảnh = `BaseEXP × TiểuCảnh`; mỗi tiểu cảnh tăng thêm `+15%` hiệu quả thưởng của Thần Hồn.

| Cấp | Cảnh Giới Thần Hồn | Base EXP | +Thành Công Đan | Giảm Thời Gian | +Tỉ Lệ Đan Hiếm | Scale Tiểu Cảnh | Mô tả |
| :---: | :--- | ---: | :---: | :---: | :---: | :---: | :--- |
| Cấp 1 | Phàm Cảnh | 200 | +2% | -3% | +5% | +15%/tiểu cảnh | Thần thức phàm thể, sơ ngộ dược lý. |
| Cấp 2 | Linh Cảnh | 1,000 | +6% | -8% | +12% | +15%/tiểu cảnh | Thần niệm ngoại phóng, ngưng Dược Hỏa. |
| Cấp 3 | Chân Cảnh | 5,000 | +12% | -15% | +22% | +15%/tiểu cảnh | Hồn lực ngưng thực, khống lò như ý. |
| Cấp 4 | Thánh Cảnh | 25,000 | +20% | -25% | +35% | +15%/tiểu cảnh | Thần niệm thông thiên, đan sinh dị tượng. |
| Cấp 5 | Đế Cảnh | 100,000 | +30% | -40% | +55% | +15%/tiểu cảnh | Thần hồn xưng Đế, ý niệm sinh thần đan. |

**Vật phẩm bồi dưỡng Thần Hồn (`soul_items`):**
- **Hồn Tinh Thượng Cổ** (`hon_tinh_thuong_co`): **`+100 Soul EXP`**
- **Thái Hư Hồn Tinh** (`thai_hu_hon_tinh`): **`+500 Soul EXP`**
- **Cổ Tàn Đan Vạn Năm** (`co_tan_dan`): **`+1,000 Soul EXP`**

---

## 4. 5 Công Thức Luyện Khí Pháp Bảo (`forging.yml`)

| ID | Tên Pháp Bảo | Phẩm Chất | Loại | Tỉ Lệ Thành Công | Ô Đạo Văn | +ATK / +DEF | Nguyên Liệu | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `thanh_phong_kiem` | Thanh Phong Kiếm | HUYEN_PHAM | SWORD | 85% | 1 ô | +15 / +0 | thiet_khoang ×10, phong_linh_tinh ×2 | Kiếm sắc tựa gió thoảng, xuất chiêu cực nhanh. |
| `huyet_sat_dao` | Huyết Sát Ma Đao | DIA_PHAM | BLADE | 70% | 2 ô | +35 / +5 | ma_thach ×15, huyet_tinh_thao ×5 | Lưỡi đao tẩm huyết ma thú, sát khí bức người. |
| `loi_dinh_thuong` | Cửu Tiêu Lôi Thương | THIEN_PHAM | SPEAR | 55% | 2 ô | +65 / +10 | thien_loi_khoang ×8, long_lan_thach ×4 | Thương thiên thạch dẫn sét, xuyên phá phòng ngự. |
| `hu_khong_ho_phu` | Hư Không Hộ Thân Phù | TUYET_PHAM | TALISMAN | 45% | 3 ô | +10 / +40 | khong_gian_tinh_thach ×5, thien_nien_linh_ngoc ×3 | Pháp bảo tự chuyển dời công kích vào hư vô. |
| `tu_kim_phap_bao` | Thái Ất Tử Kim Linh Đỉnh | TIEN_PHAM | DHARMA_ARTIFACT | 25% | 4 ô | +120 / +90 | tu_kim_than_thiet ×10, tien_khoang_thach ×5 | Pháp bảo thượng cổ trấn áp càn khôn yêu ma. |

---

## 5. 3 Yêu Thú / Linh Thú Thuần Hóa Lõi (`beasts.yml`)

| ID | Tên Yêu Thú | Phẩm Cấp | HP Gốc | ATK Gốc | Vật Phẩm Thuần Hóa | Tỉ Lệ Thành Công | Kỹ Năng |
| :--- | :--- | :---: | ---: | ---: | :--- | :---: | :--- |
| `hoa_ho` | Xích Diễm Hỏa Hổ | TINH_ANH | 500 | 35 | `thit_yeu_thu` | 35% | Liệt Diễm Cuồng Trảm |
| `loi_ung` | Cửu Thiên Kim Sí Lôi Ưng | YEU_VUONG | 2,500 | 120 | `thien_loi_linh_qua` | 15% | Thiên Lôi Phách Không |
| `huyen_vu` | Bắc Hải Minh Nguyệt Huyền Vũ | YEU_HOANG | 8,000 | 250 | `minh_hai_linh_chau` | 5% | Huyền Thủy Hộ Thần Trận |
