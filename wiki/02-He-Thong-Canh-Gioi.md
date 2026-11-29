# ⛰️ 02. Hệ Thống 78 Cảnh Giới & Công Thức Chiến Lực

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

Server có tổng cộng **78 Đại Cảnh Giới** chia thành **16 Tier** sức mạnh. Từ Tier 1 đến Tier 8 chia làm 2 nhánh (Nhân/Tiên/Ma và Thú Tộc); sau khi hoàn thành **Nghi Thức Tẩy Luyện Huyết Mạch** tại Tier 8, tu sĩ rẽ vào **7 nhánh Phi Thăng** (Tiên Đạo, Ma Đạo, Long Tộc, Phượng Tộc, Kim Ô Tộc, Côn Bằng Tộc, Kỳ Lân Tộc) từ Tier 9 đến Tier 16.

---

## 📐 Công Thức Linh Khí Đột Phá & Chiến Lực

### 1. Linh Khí Cần Để Đột Phá Tiểu Cảnh Tiếp Theo
Mỗi tiểu cảnh tăng thêm **`35%`** so với `Linh Khí Gốc` của Đại Cảnh Giới (`substage_multiplier: 0.35`):

```text
LinhKhíYêuCầu = base_linhkhi × (1 + (TiểuCảnhHiệnTại - 1) × 0.35) × HệSốThúTộc × HệSốThểChất
```
- `HệSốThúTộc`: **`1.25x`** đối với 5 Thú Tộc (do bù bằng cơ chế Thôn Phệ), **`1.0x`** đối với Nhân/Ma/Tiên.
- `HệSốThểChất`: từ **`0.75x`** (*Thiên Linh Thể*, dễ đột phá hơn 25%) đến **`2.50x`** (*Hỗn Độn Thể*, nghịch thiên cần nhiều linh khí gấp 2.5 lần).

### 2. Công Thức Cộng Chỉ Số Nhân Vật (`CombatManager.java`)
Mỗi Tiểu Cảnh Giới (1 tầng) cộng thêm cố định: **`+4.0 HP`**, **`+1.5 Công Kích`**, **`+1.0 Phòng Ngự`**.

1. **Tổng Gốc** = Gốc mặc định (`20 HP`, `1 ATK`, `0 DEF`, `0.1 Speed`) + Thưởng Cảnh Giới + Thưởng Tiểu Cảnh + Thưởng Thể Chất + Thưởng Phẩm Đan Sư.
2. **Nhân Đạo Lộ**: `ATK × ĐạoLộ_ATK`, `DEF × ĐạoLộ_DEF`, `Speed × ĐạoLộ_Speed`.
3. **Cộng Đạo Văn (tối đa Cấp 5)**: Cộng trực tiếp giá trị các Cổ Tự đang khảm (`ATK`, `HP`, `DEF`) rồi nhân `ATK` với các **Ma Trận Cộng Hưởng** đang kích hoạt.
4. **Nhân Huyết Mạch (khi đã thức tỉnh)**: `HệSốThực = 1 + (HệSốHuyếtMạch - 1) × max(0.1, ĐộThuầnKhiết / 100)`.
5. **Trừ Debuff Thương Thế**: Giảm theo % của trạng thái Thương Thế hiện tại (`0%` → `-45%`).

### 3. Công Thức Tính Chiến Lực (`Combat Power`)
```text
Chiến Lực = (Tổng_HP × 5) + (Tổng_ATK × 20) + (Tổng_DEF × 15) + (Tier_Cảnh_Giới × 200)
```

---

## 1. Hạ Giới Nhân / Tiên / Ma (Tier 1–8 · 11 Cảnh Giới)

Áp dụng cho: **Nhân Tộc, Thiên Nhân Tộc, Tinh Linh Tộc, Tiên Tộc, Thánh Linh Tộc, Ma Tộc, U Minh Tộc, Hỗn Độn Tộc**.

| Tier | ID | Tên Cảnh Giới | Tiểu Cảnh | Linh Khí Gốc | +HP | +ATK | +DEF | Tốc Thổ Nạp | Thần Thức Gốc | Tầm Quét | Mô tả |
| :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :--- |
| 1 | `luyen_khi` | Luyện Khí | 15 tầng | 1,000 | +5 | +1 | +0.5 | 1.0x | 15 | 15m | Khai thông kinh mạch, dẫn khí nhập thể, bước đầu chạm tới đạo. |
| 2 | `truc_co_1` | Trúc Cơ Nhất Hỏa | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 5,000 | +15 | +3 | +2 | 1.2x | 250 | 40m | Đúc thành đạo cơ đầu tiên, sinh mệnh thăng hoa vượt phàm. |
| 2 | `truc_co_2` | Trúc Cơ Nhị Hỏa | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 8,000 | +25 | +5 | +3.5 | 1.3x | 250 | 40m | Đạo hỏa thứ hai tôi luyện thân thể, khí huyết ngưng thực. |
| 2 | `truc_co_3` | Trúc Cơ Tam Hỏa | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 12,000 | +35 | +7 | +5 | 1.4x | 250 | 40m | Tam muội chân hỏa thiêu đốt tạp chất, đạo đài kiên cố. |
| 2 | `truc_co_4` | Trúc Cơ Tứ Hỏa | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 18,000 | +50 | +10 | +7 | 1.5x | 250 | 40m | Tứ hỏa viên mãn, chuẩn bị ngưng kết kim đan. |
| 3 | `ket_dan` | Kết Đan | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 30,000 | +80 | +16 | +12 | 1.8x | 1,500 | 75m | Ngưng kết Kim Đan trong đan điền, thọ nguyên kéo dài ngàn năm. |
| 4 | `nguyen_anh` | Nguyên Anh | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 60,000 | +130 | +26 | +20 | 2.2x | 8,000 | 120m | Đan vỡ hóa anh, linh hồn xuất khiếu, thần thức bao trùm trăm dặm. |
| 5 | `hoa_than` | Hóa Thần | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 120,000 | +200 | +40 | +30 | 2.7x | 45,000 | 180m | Thần niệm thông thiên, bắt đầu cảm ngộ trật tự quy tắc thiên địa. |
| 6 | `phan_hu` | Phản Hư | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 250,000 | +300 | +60 | +45 | 3.3x | 220,000 | 250m | Chân thân dung hợp hư không, giơ tay nhất cử xé rách mây trời. |
| 7 | `do_kiep` | Độ Kiếp | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 500,000 | +450 | +90 | +65 | 4.0x | 900,000 | 350m | Nghênh đón chín đợt thiên lôi tẩy lễ, thoát thai hoán cốt chuẩn bị thăng hoa. |
| 8 | `dai_thua` | Đại Thừa | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 1,000,000 | +700 | +140 | +100 | 5.0x | 3,500,000 | 450m | Cửa ngõ phân hóa Huyết Mạch & Tiên Phàm! Chuẩn bị Nghi Thức Tẩy Luyện. |

---

## 2. Nhánh Tiên Đạo Phi Thăng (Tier 9–16 · 8 Cảnh Giới)

> **Đặc quyền Tiên Tộc (`TIEN_TOC` / `huyet_mach_tien_toc`):** Từ **Đại Thừa Đỉnh Phong** sau khi thức tỉnh huyết mạch sẽ **nhảy thẳng lên Kim Tiên (Tier 10)**, bỏ qua Chân Tiên!

| Tier | ID | Tên Cảnh Giới | Tiểu Cảnh | Linh Khí Gốc | +HP | +ATK | +DEF | Tốc Thổ Nạp | Thần Thức Gốc | Tầm Quét | Mô tả |
| :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :--- |
| 9 | `chan_tien` | Chân Tiên | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 2,000,000 | +1,100 | +220 | +160 | 6.5x | 12,000,000 | 600m | Chính thức bước vào tiên tịch, thoát khỏi luân hồi ngũ hành. |
| 10 | `kim_tien` | Kim Tiên | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 4,000,000 | +1,700 | +340 | +250 | 8.0x | 25,000,000 | 750m | Bất hủ kim thân, vạn kiếp bất diệt (Tiên Tộc có thể nhảy cóc từ Đại Thừa lên đây). |
| 11 | `thai_at_chan_tien` | Thái Ất Chân Tiên | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 8,000,000 | +2,500 | +500 | +380 | 10.0x | 45,000,000 | 900m | Nắm giữ chân lý Thái Ất, một niệm sinh vạn pháp. |
| 12 | `dai_la_kim_tien` | Đại La Kim Tiên | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 15,000,000 | +3,600 | +720 | +540 | 13.0x | 80,000,000 | 1,100m | Siêu thoát thời không trường hà, vô câu vô thúc trong cõi tam giới. |
| 13 | `thien_tien` | Thiên Tiên | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 28,000,000 | +5,000 | +1,000 | +750 | 17.0x | 150,000,000 | 1,350m | Hóa thân thành ý chí một phương thiên địa, ngôn xuất pháp tùy. |
| 14 | `tien_ton` | Tiên Tôn | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 50,000,000 | +7,000 | +1,400 | +1,050 | 22.0x | 300,000,000 | 1,650m | Chí tôn một phương Tiên Vực, vạn tiên triều bái. |
| 15 | `tien_vuong` | Tiên Vương | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 90,000,000 | +10,000 | +2,000 | +1,500 | 28.0x | 600,000,000 | 2,000m | Quân lâm thiên hạ, tọa trấn thái hư, thống ngự vạn giới. |
| 16 | `tien_de` | Tiên Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 160,000,000 | +15,000 | +3,000 | +2,200 | 35.0x | 1,500,000,000 | 2,500m | Đỉnh cao tuyệt đối của Tiên Đạo! Một ý niệm định đoạt sinh tử càn khôn. |

---

## 3. Nhánh Ma Đạo Phi Thăng (Tier 9–16 · 8 Cảnh Giới)

Áp dụng cho: **Ma Tộc, U Minh Tộc, Hỗn Độn Tộc** sau khi thức tỉnh Huyết Mạch tại Đại Thừa.

| Tier | ID | Tên Cảnh Giới | Tiểu Cảnh | Linh Khí Gốc | +HP | +ATK | +DEF | Tốc Thổ Nạp | Thần Thức Gốc | Tầm Quét | Mô tả |
| :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :--- |
| 9 | `chan_ma` | Chân Ma | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 2,000,000 | +1,200 | +240 | +140 | 6.5x | 12,000,000 | 600m | Ma khí quán đỉnh, thân thể ngưng kết chân ma chi tinh. |
| 10 | `thien_ma` | Thiên Ma | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 4,000,000 | +1,850 | +370 | +220 | 8.0x | 25,000,000 | 750m | Thiên ma vô ảnh, chuyên cắn nuốt đạo tâm và sinh mệnh cường giả. |
| 11 | `ma_uyen` | Ma Uyên | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 8,000,000 | +2,700 | +550 | +340 | 10.0x | 45,000,000 | 900m | Cơ thể hóa thành vực sâu ma giới, vô cùng vô tận. |
| 12 | `ma_hoang` | Ma Hoàng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 15,000,000 | +3,900 | +780 | +490 | 13.0x | 80,000,000 | 1,100m | Hoàng giả ma tộc, uy áp chấn nhiếp muôn cõi u minh. |
| 13 | `thien_ma_to` | Thiên Ma Tổ | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 28,000,000 | +5,400 | +1,100 | +680 | 17.0x | 150,000,000 | 1,350m | Thủy tổ hóa thân của ma niệm từ thuở khai thiên lập địa. |
| 14 | `ma_ton` | Ma Tôn | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 50,000,000 | +7,500 | +1,550 | +950 | 22.0x | 300,000,000 | 1,650m | Bá chủ cửu u ma vực, hủy diệt nhật nguyệt trong chớp mắt. |
| 15 | `ma_vuong` | Ma Vương | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 90,000,000 | +11,000 | +2,200 | +1,350 | 28.0x | 600,000,000 | 2,000m | Vương giả vô địch của Hắc Ám Kỷ Nguyên, sát phạt chư thiên. |
| 16 | `ma_de` | Ma Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 160,000,000 | +16,500 | +3,300 | +2,000 | 35.0x | 1,500,000,000 | 2,500m | Đỉnh cao tuyệt đối của Ma Đạo! Thôn phệ thiên địa, nghịch chuyển luân hồi. |

---

## 4. Nhánh Thú Tộc Hạ Giới (Tier 1–8 · 11 Cảnh Giới)

Áp dụng cho: **Long Tộc, Phượng Tộc, Kim Ô Tộc, Côn Bằng Tộc, Kỳ Lân Tộc**. Tốc độ thổ nạp cơ bản của Thú Tộc là `0.65x`, nhưng bù lại có chỉ số HP/Công/Thủ cao vượt trội và **Thôn Phệ Khí Huyết** khi hạ quái/Boss.

| Tier | ID | Tên Cảnh Giới | Tiểu Cảnh | Linh Khí Gốc | +HP | +ATK | +DEF | Tốc Thổ Nạp | Thần Thức Gốc | Tầm Quét | Mô tả |
| :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :--- |
| 1 | `linh_thu` | Linh Thú | 10 giai | 1,250 | +10 | +2 | +1.5 | 0.65x | 15 | 15m | Thần thú thuở sơ sinh, huyết mạch thức tỉnh, thân thể vượt trội phàm nhân. |
| 2 | `dai_yeu_1` | Đại Yêu Nhất Tinh | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 6,500 | +25 | +5 | +4 | 0.7x | 250 | 40m | Tôi luyện yêu đan đệ nhất tinh, yêu khí bắt đầu ngưng thực. |
| 2 | `dai_yeu_2` | Đại Yêu Nhị Tinh | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 10,000 | +40 | +8 | +6 | 0.75x | 250 | 40m | Đệ nhị tinh yêu đan tỏa sáng, khí huyết dâng trào như sóng cuộn. |
| 2 | `dai_yeu_3` | Đại Yêu Tam Tinh | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 15,000 | +60 | +12 | +9 | 0.8x | 250 | 40m | Đệ tam tinh tôi thể, lân giáp cứng rắn vượt qua huyền thiết. |
| 2 | `dai_yeu_4` | Đại Yêu Tứ Tinh | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 22,000 | +85 | +16 | +13 | 0.85x | 250 | 40m | Tứ tinh yêu đan viên mãn, chuẩn bị ngưng tụ Thiên Yêu nội đan. |
| 3 | `thien_yeu` | Thiên Yêu | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 38,000 | +130 | +24 | +18 | 0.9x | 1,500 | 75m | Nội đan lột xác, yêu lực thông thiên, thân hình biến ảo vạn trượng. |
| 4 | `yeu_vuong` | Yêu Vương | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 75,000 | +200 | +38 | +28 | 1.0x | 8,000 | 120m | Vương giả một cõi hồng hoang, tiếng gầm vang vọng chấn động sơn hà. |
| 5 | `yeu_hoang` | Yêu Hoàng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 150,000 | +300 | +55 | +42 | 1.1x | 45,000 | 180m | Yêu Hoàng giáng thế, thống lĩnh vạn thú, cảm ngộ thần thông thái cổ. |
| 6 | `yeu_de` | Yêu Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 300,000 | +450 | +85 | +65 | 1.2x | 220,000 | 250m | Đế giả yêu tộc, xé toang không gian, một trảo bóp nát tinh thần. |
| 7 | `yeu_thanh` | Yêu Thánh | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 600,000 | +650 | +125 | +95 | 1.35x | 900,000 | 350m | Nhập Thánh siêu phàm, trải qua 9 đợt thiên yêu lôi kiếp rèn giũa chân thân. |
| 8 | `thanh_thu` | Thánh Thú | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 1,250,000 | +1,000 | +190 | +145 | 1.5x | 3,500,000 | 450m | Ngang hàng Đại Thừa! Cửa ngõ mở khóa Nghi Thức Tẩy Luyện Thức Tỉnh Huyết Mạch Thần Thú. |

---

## 5. Ngũ Đại Nhánh Thần Thú Phi Thăng (Tier 9–16 · 40 Cảnh Giới)

### 5A. Long Tộc (8 Cảnh Giới)
| Tier | ID | Tên Cảnh Giới | Tiểu Cảnh | Linh Khí Gốc | +HP | +ATK | +DEF | Tốc Thổ Nạp | Thần Thức Gốc | Tầm Quét | Mô tả |
| :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :--- |
| 9 | `chan_long` | Chân Long | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 2,500,000 | +1,600 | +300 | +240 | 1.8x | 12,000,000 | 600m | Hóa thân thành Chân Long thượng cổ, vảy rồng hoàng kim bất khả xâm phạm. |
| 10 | `kim_long` | Kim Long | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 5,000,000 | +2,400 | +450 | +360 | 2.2x | 25,000,000 | 750m | Bát bộ Kim Long, kim quang chói lọi, ngự trị lôi điện thiên hà. |
| 11 | `huyen_long` | Huyền Long | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 10,000,000 | +3,500 | +680 | +520 | 2.8x | 45,000,000 | 900m | Huyền Long ẩn hiện trong chín tầng mây đen, phun mưa nhả khói chấn nhiếp bát hoang. |
| 12 | `thien_long` | Thiên Long | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 18,000,000 | +5,000 | +950 | +750 | 3.5x | 80,000,000 | 1,100m | Ý chí rồng trời, bay lượn trên chín tầng trời xanh, uy áp cửu châu. |
| 13 | `thanh_long` | Thánh Long | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 35,000,000 | +7,000 | +1,350 | +1,050 | 4.5x | 150,000,000 | 1,350m | Đông Phương Thánh Long, một trảo định càn khôn, sinh cơ bất diệt. |
| 14 | `long_hoang` | Long Hoàng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 65,000,000 | +9,800 | +1,900 | +1,450 | 6.0x | 300,000,000 | 1,650m | Hoàng giả tối cao của vạn rồng, vạn long triều bái, độc bá chư thiên. |
| 15 | `long_de` | Long Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 120,000,000 | +14,000 | +2,700 | +2,100 | 8.0x | 600,000,000 | 2,000m | Đế vương Long Tộc, thân hình dài vạn dặm cuộn tròn quanh thái dương hệ. |
| 16 | `to_long` | Tổ Long | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 200,000,000 | +21,000 | +4,000 | +3,000 | 10.0x | 1,500,000,000 | 2,500m | Thủy tổ sinh ra vạn long thuở hồng hoang mở cõi! Bất tử bất diệt, chúa tể muôn loài. |

### 5B. Phượng Tộc (8 Cảnh Giới)
| Tier | ID | Tên Cảnh Giới | Tiểu Cảnh | Linh Khí Gốc | +HP | +ATK | +DEF | Tốc Thổ Nạp | Thần Thức Gốc | Tầm Quét | Mô tả |
| :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :--- |
| 9 | `chan_phuong` | Chân Phượng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 2,500,000 | +1,500 | +330 | +210 | 1.8x | 12,000,000 | 600m | Chân hỏa ngập trời, dang rộng đôi cánh rực cháy, tiếng hót thanh tao. |
| 10 | `kim_phuong` | Kim Phượng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 5,000,000 | +2,250 | +500 | +320 | 2.2x | 25,000,000 | 750m | Bộ lông vàng kim chói lọi, ngọn lửa hoàng kim thiêu đốt tạp niệm. |
| 11 | `huyen_phuong` | Huyền Phượng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 10,000,000 | +3,300 | +740 | +460 | 2.8x | 45,000,000 | 900m | Huyền hỏa u minh, ngọn lửa tím thiêu rụi cả linh hồn kẻ địch. |
| 12 | `thien_phuong` | Thiên Phượng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 18,000,000 | +4,700 | +1,050 | +660 | 3.5x | 80,000,000 | 1,100m | Phượng hoàng của cõi trời, lướt qua để lại vệt lửa dài ngút ngàn. |
| 13 | `thanh_phuong` | Thánh Phượng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 35,000,000 | +6,600 | +1,500 | +920 | 4.5x | 150,000,000 | 1,350m | Thánh hỏa thanh tẩy, mỗi lần ngã xuống là một lần Niết Bàn tái sinh càng thêm mạnh mẽ. |
| 14 | `phuong_hoang` | Phượng Hoàng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 65,000,000 | +9,200 | +2,100 | +1,300 | 6.0x | 300,000,000 | 1,650m | Chúa tể muôn loài chim, Nam Minh Ly Hỏa thiêu rụi tam giới. |
| 15 | `phuong_de` | Phượng Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 120,000,000 | +13,200 | +3,000 | +1,850 | 8.0x | 600,000,000 | 2,000m | Đế giả Phượng Tộc, vỗ cánh tạo thành biển lửa bao trùm vạn dặm hư không. |
| 16 | `to_phuong` | Tổ Phượng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 200,000,000 | +20,000 | +4,400 | +2,700 | 10.0x | 1,500,000,000 | 2,500m | Thủy tổ muôn loài chim muông thuở khai thiên! Niết bàn vô số kiếp, bất tử vĩnh hằng. |

### 5C. Kim Ô Tộc (8 Cảnh Giới)
| Tier | ID | Tên Cảnh Giới | Tiểu Cảnh | Linh Khí Gốc | +HP | +ATK | +DEF | Tốc Thổ Nạp | Thần Thức Gốc | Tầm Quét | Mô tả |
| :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :--- |
| 9 | `chan_thien_yeu` | Chân Thiên Yêu | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 2,500,000 | +1,550 | +350 | +200 | 1.8x | 12,000,000 | 600m | Kim Ô ba chân thức tỉnh, đan hỏa Thái Dương bắt đầu rực cháy. |
| 10 | `kim_thien_yeu` | Kim Thiên Yêu | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 5,000,000 | +2,300 | +530 | +300 | 2.2x | 25,000,000 | 750m | Toàn thân tỏa ánh sáng rực rỡ như một vầng mặt trời thu nhỏ. |
| 11 | `huyen_thien_yeu` | Huyền Thiên Yêu | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 10,000,000 | +3,400 | +780 | +440 | 2.8x | 45,000,000 | 900m | Đại Nhật Chân Hỏa đạt cảnh giới ngưng tụ cực hạn, bốc hơi nước sông biển. |
| 12 | `thai_co_thien_yeu` | Thái Cổ Thiên Yêu | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 18,000,000 | +4,800 | +1,100 | +630 | 3.5x | 80,000,000 | 1,100m | Hóa thân thành Kim Ô thời thái cổ, xé rách mây mù soi sáng cửu u. |
| 13 | `thien_yeu_thanh` | Thiên Yêu Thánh | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 35,000,000 | +6,800 | +1,600 | +880 | 4.5x | 150,000,000 | 1,350m | Thánh hỏa Kim Ô Phần Thiên, đòn đánh kích hoạt bạo kích thiêu đốt vĩnh cửu. |
| 14 | `thien_yeu_hoang` | Thiên Yêu Hoàng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 65,000,000 | +9,500 | +2,250 | +1,250 | 6.0x | 300,000,000 | 1,650m | Hoàng giả thống lĩnh mười vầng thái dương, chiếu rọi chư thiên vạn giới. |
| 15 | `thien_yeu_de` | Thiên Yêu Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 120,000,000 | +13,600 | +3,200 | +1,750 | 8.0x | 600,000,000 | 2,000m | Đế giả ngự trị ngọn lửa Thái Dương, một trảo bóp nát hằng tinh. |
| 16 | `thien_yeu_to_de` | Thiên Yêu Tổ Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 200,000,000 | +20,500 | +4,700 | +2,600 | 10.0x | 1,500,000,000 | 2,500m | Đỉnh cao tuyệt đối của ngọn lửa khai thiên! Hóa thân thành cội nguồn ánh sáng vũ trụ. |

### 5D. Côn Bằng Tộc (8 Cảnh Giới)
| Tier | ID | Tên Cảnh Giới | Tiểu Cảnh | Linh Khí Gốc | +HP | +ATK | +DEF | Tốc Thổ Nạp | Thần Thức Gốc | Tầm Quét | Mô tả |
| :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :--- |
| 9 | `chan_con` | Chân Côn | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 2,500,000 | +1,650 | +310 | +230 | 1.8x | 12,000,000 | 600m | Côn bơi Bắc Minh, thân hình dài ngàn dặm, nuốt trọn sóng lớn cuồn cuộn. |
| 10 | `kim_con` | Kim Côn | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 5,000,000 | +2,450 | +470 | +350 | 2.2x | 25,000,000 | 750m | Vây cá ánh kim rực rỡ, lặn sâu dưới đáy biển không đáy nuốt trọn kình ngư. |
| 11 | `huyen_con` | Huyền Côn | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 10,000,000 | +3,600 | +700 | +500 | 2.8x | 45,000,000 | 900m | Bắt đầu hóa thân, lưng mọc đôi cánh khổng lồ, vẫy nước ngập trời. |
| 12 | `thien_con` | Thiên Côn | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 18,000,000 | +5,100 | +980 | +720 | 3.5x | 80,000,000 | 1,100m | Hóa thành chim Bằng khổng lồ, vỗ cánh chín vạn dặm, xé toạc tầng mây. |
| 13 | `con_thanh` | Côn Thánh | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 35,000,000 | +7,200 | +1,400 | +1,000 | 4.5x | 150,000,000 | 1,350m | Thần thông Cực Tốc vô song, lướt qua hư không không để lại dấu vết. |
| 14 | `con_hoang` | Côn Hoàng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 65,000,000 | +10,000 | +1,980 | +1,400 | 6.0x | 300,000,000 | 1,650m | Hoàng giả Côn Bằng, chui vào biển là Côn khổng lồ, bay lên trời là Đại Bằng. |
| 15 | `con_de` | Côn Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 120,000,000 | +14,400 | +2,800 | +2,000 | 8.0x | 600,000,000 | 2,000m | Đế giả cõi hư không, nuốt trọn cả thiên hà trong một ngụm thở. |
| 16 | `con_bang_to_de` | Côn Bằng Tổ Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 200,000,000 | +21,500 | +4,100 | +2,900 | 10.0x | 1,500,000,000 | 2,500m | Thần thú tối cao nuốt trời cắn đất thuở hồng hoang! Vô tung vô ảnh, cực tốc chư thiên. |

### 5E. Kỳ Lân Tộc (8 Cảnh Giới)
| Tier | ID | Tên Cảnh Giới | Tiểu Cảnh | Linh Khí Gốc | +HP | +ATK | +DEF | Tốc Thổ Nạp | Thần Thức Gốc | Tầm Quét | Mô tả |
| :---: | :--- | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | :--- |
| 9 | `chan_lan` | Chân Lân | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 2,500,000 | +1,700 | +290 | +260 | 1.8x | 12,000,000 | 600m | Kỳ lân xuất thế, tường vân bao phủ bốn chân, khí tức cát tường an lành. |
| 10 | `kim_lan` | Kim Lân | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 5,000,000 | +2,550 | +440 | +390 | 2.2x | 25,000,000 | 750m | Vảy vàng lấp lánh, chân giẫm mây ngũ sắc, phản lại thương tổn đối thủ. |
| 11 | `huyen_lan` | Huyền Lân | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 10,000,000 | +3,750 | +650 | +560 | 2.8x | 45,000,000 | 900m | Huyền Lân đen tuyền uy nghiêm, sừng kỳ lân tích tụ sấm sét càn khôn. |
| 12 | `thien_lan` | Thiên Lân | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 18,000,000 | +5,300 | +910 | +800 | 3.5x | 80,000,000 | 1,100m | Thụy thú cõi trời, bước chân đi tới đâu hoa cỏ linh dược mọc tràn trề tới đó. |
| 13 | `lan_thanh` | Lân Thánh | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 35,000,000 | +7,500 | +1,300 | +1,150 | 4.5x | 150,000,000 | 1,350m | Nhập Thánh Kỳ Lân, thân thể kim cương bất hoại, phản chấn cực hạn sát thương. |
| 14 | `lan_hoang` | Lân Hoàng | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 65,000,000 | +10,500 | +1,850 | +1,600 | 6.0x | 300,000,000 | 1,650m | Hoàng giả thụy thú, phúc trạch vạn cõi, một tiếng gầm đẩy lùi tà ma quỷ quái. |
| 15 | `lan_de` | Lân Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 120,000,000 | +15,000 | +2,600 | +2,300 | 8.0x | 600,000,000 | 2,000m | Đế giả Kỳ Lân, đầu đội nhật nguyệt, chân đạp thái hư, phúc lộc vô cương. |
| 16 | `ky_lan_to_de` | Kỳ Lân Tổ Đế | 4 bậc (Sơ/Trung/Hậu/Đỉnh) | 200,000,000 | +22,500 | +3,800 | +3,300 | 10.0x | 1,500,000,000 | 2,500m | Thủy tổ thụy thú cõi thái cổ! Phòng ngự tuyệt đối, mang phúc vận vô biên cho chư thiên. |
