# 🩹 10. Hệ Thống Thương Thế, Trị Liệu & 15 Vật Phẩm Tu Tiên

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. 5 Cấp Độ Thương Thế (`/tutien thuongthe`)

Mỗi tu sĩ có thanh **Sinh Lực Thương Thế (`0–100`)**. Khi trúng trọng kích, tử vong, độ kiếp thất bại hoặc bạo lò, điểm Thương Thế tụt xuống khiến chiến lực và tốc độ tu luyện bị suy giảm:

| ID | Trạng Thái | Ngưỡng % | Thổ Nạp | Công Kích | Phòng Ngự | Tốc Độ | Vận Công | Đột Phá |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `LANH_LAN` | Lành Lặn | 80.0% – 100.0% | -0.0% | -0.0% | -0.0% | -0.0% | ✔ Được | ✔ Được |
| `THUONG_TICH` | Thương Tích | 60.0% – 79.99% | -3.0% | -3.0% | -3.0% | -0.0% | ✔ Được | ✔ Được |
| `BI_THUONG` | Bị Thương | 40.0% – 59.99% | -10.0% | -12.0% | -10.0% | -3.0% | ✔ Được | ✔ Được |
| `TRONG_THUONG` | Trọng Thương | 20.0% – 39.99% | -25.0% | -25.0% | -20.0% | -10.0% | ✔ Được | ✘ Cấm |
| `THAP_TU_NHAT_SINH` | Thập Tử Nhất Sinh | 0.0% – 19.99% | -35.0% | -45.0% | -35.0% | -20.0% | ✘ Cấm | ✘ Cấm |

### 4 Nguyên Nhân Gây Thương Thế
- **Tử vong (`death`):** Mất **`25.0 HP`** Thương Thế.
- **Độ Thiên Kiếp thất bại (`tribulation_failure`):** Mất **`45.0 HP`** Thương Thế.
- **Bạo lò Luyện Đan (`alchemy_explosion`):** Mất **`25.0 HP`** Thương Thế.
- **Trúng đòn trọng kích (`heavy_combat_hit`):** Khi nhận 1 đòn `≥ 55.0` sát thương cuối → trừ **`15%`** sát thương đó vào Thương Thế.

---

## 2. 4 Phương Pháp Trị Liệu Thương Thế

1. **Tự Hồi Phục Tự Nhiên:** Khi không giao tranh trong `10s`, hồi **`+2.0 HP / 30s`**; nếu đang **ngồi Tĩnh Tọa Thổ Nạp** được nhân **`×2.5`** (`+5.0 HP / 30s`).
2. **Dùng Đan Dược & Thảo Dược Trị Thương:**
| Loại | ID | Tên Vật Phẩm | Hiệu Quả Hồi Phục | Hồi Chiêu |
| :---: | :--- | :--- | :---: | :---: |
| Đan Dược | `so_cap_hoan_huyet_dan` | Sơ Cấp Hoán Huyết Đan | +15.0 HP Thương Thế | 10s |
| Đan Dược | `trung_cap_quy_nguyen_dan` | Trung Cấp Quy Nguyên Đan | +35.0 HP Thương Thế | 15s |
| Đan Dược | `dai_hoan_dan` | Cửu Chuyển Đại Hoàn Đan | +80.0 HP Thương Thế | 30s |
| Thảo Dược | `linh_chi_thao` | Bách Niên Linh Chi Thảo | +8.0 HP Thương Thế | 5s |
| Thảo Dược | `huyet_tinh_thao` | Huyết Tinh Thảo | +18.0 HP Thương Thế | 8s |
3. **Y Sư Châm Cứu (trong GUI `/tutien thuongthe`):** Phí **`500 Xu / 1 HP`**, trị dứt điểm tối đa **`50,000 Xu`**.
4. **Đạo Hữu Truyền Chân Khí Trị Thương:** Đứng gần trong **`4.0 block`**, người truyền tốn **`500 Linh Khí`**, hồi ngay **`+20.0 HP`** Thương Thế cho đồng đạo (cooldown `60s`).

---

## 3. Danh Mục 17 Vật Phẩm Tu Tiên Cốt Lõi (`items.yml`)

| ID | Tên Hiển Thị | Vật Liệu & CMD | Công Dụng Chính | Thông Tin Chi Tiết |
| :--- | :--- | :--- | :--- | :--- |
| `linh_thach_ha` | ✦ Linh Thạch Hạ Phẩm | `AMETHYST_SHARD` (`CMD:10101`) | +100 Linh Khí | Tài Nguyên · Hạ Phẩm Kết tinh thiên địa linh khí sơ giai, giúp tân tu sĩ bồi đắp căn cơ. ▪ Linh khí: +100 điểm ▸ Nhấp phải để hấp thu linh khí |
| `linh_thach_trung` | ✦ Linh Thạch Trung Phẩm | `EMERALD` (`CMD:10102`) | +1,000 Linh Khí | Tài Nguyên · Trung Phẩm Ngưng tụ từ linh mạch ngàn năm, linh khí ôn hòa và tinh thuần. ▪ Linh khí: +1,000 điểm ▸ Nhấp phải để hấp thu linh khí |
| `linh_thach_thuong` | ✦ Linh Thạch Thượng Phẩm | `DIAMOND` (`CMD:10103`) | +10,000 Linh Khí | Tài Nguyên · Thượng Phẩm Khai thác từ lõi linh mạch cổ đại, tỏa hào quang linh lực dồi dào. ▪ Linh khí: +10,000 điểm ▸ Nhấp phải để hấp thu linh khí |
| `linh_thach_cuc` | ✦ Linh Thạch Cực Phẩm | `NETHER_STAR` (`CMD:10104`) | +100,000 Linh Khí | Tài Nguyên · Cực Phẩm Tinh hoa linh mạch vạn năm kết tinh, linh khí tinh thuần đạt mức chí cực. ▪ Linh khí: +100,000 điểm ▸ Nhấp phải để hấp thu linh khí |
| `tien_thach` | ✦ Tiên Thạch Thượng Giới | `ECHO_SHARD` (`CMD:10105`) | +1,000,000 Linh Khí | Tài Nguyên · Tiên Phẩm Bảo thạch chỉ xuất hiện ở Tiên Giới, ẩn chứa luồng Tiên Linh Khí vô tận. ▪ Tiên Linh Khí: +1,000,000 ▸ Nhấp phải để hấp thu tiên khí |
| `tien_huyet` | ✦ Tiên Huyết Thượng Cổ | `HEART_OF_THE_SEA` (`CMD:10201`) | Vật phẩm nghi thức / hỗ trợ | Kỳ Trân · Nguyên Liệu Tẩy Luyện Giọt tinh huyết của Chân Tiên cổ, tỏa ánh tiên quang bất diệt. ▪ Công dụng: Thức tỉnh Tiên Huyết ▪ Yêu cầu: Đại Thừa Kỳ ▸ Dùng tại /tutien tayluyen |
| `ma_huyet` | ✦ Ma Huyết Cửu U | `DRAGON_BREATH` (`CMD:10202`) | Vật phẩm nghi thức / hỗ trợ | Kỳ Trân · Nguyên Liệu Tẩy Luyện Tinh huyết ma diễm từ Cửu U Ma Tộc, ẩn chứa sát ý thâm sâu khôn lường. ▪ Công dụng: Thức tỉnh Ma Huyết ▪ Yêu cầu: Đại Thừa Kỳ ▸ Dùng tại /tutien tayluyen |
| `can_khon_hoan_menh_lenh` | ✦ Càn Khôn Hoán Mệnh Lệnh | `NETHER_STAR` (`CMD:10301`) | Vật phẩm nghi thức / hỗ trợ | Thần Lệnh · Nghịch Thiên Cải Mệnh Lệnh bài chí cao giúp giải trừ và hoán đổi Bản Mệnh Pháp Bảo. ▪ Phẩm cấp: Chí Tôn Quý Hiếm ▸ Mang theo khi giải trừ pháp bảo |
| `be_quan_phu_lenh` | ✦ Bế Quan Phù Lệnh | `PAPER` (`CMD:10302`) | Vật phẩm nghi thức / hỗ trợ | Phù Lục · Gia Tốc Tu Luyện Khắc họa Tụ Linh Cổ Trận, dẫn dắt nguyên lực thiên địa hội tụ. ▪ Hiệu quả: x2 tốc độ thổ nạp ▪ Thời gian: 30 phút ▸ Nhấp phải để kích hoạt phù lệnh |
| `tu_khi_dan` | ✦ Tụ Khí Đan | `POTION` (`CMD:10303`) | Vật phẩm nghi thức / hỗ trợ | Linh Đan · Giai 1 · Tụ Khí Linh đan nhập môn giúp khai thông kinh mạch trong giai đoạn Luyện Khí. ▪ Tu vi: +300 Linh Khí ▪ Đột phá Luyện Khí: +20% tỷ lệ ▸ Nhấp phải để phục dụng |
| `thong_mach_dan` | ✦ Thông Mạch Đan | `POTION` (`CMD:10306`) | Vật phẩm nghi thức / hỗ trợ | Linh Đan · Giai 1 · Khai Mạch Dược lực ôn nhuận đả thông 15 tầng kinh mạch Chu Thiên không trở ngại. ▪ Tu vi: +800 Linh Khí ▪ Hộ thể: Hỗ trợ Luyện Khí 100% ▸ Nhấp phải để phục dụng |
| `truc_co_dan` | ✦ Trúc Cơ Đan | `NETHER_STAR` (`CMD:10307`) | Vật phẩm nghi thức / hỗ trợ | Linh Đan · Giai 1 · Hộ Thể Linh đan cực phẩm tụ khí định thần, đúc thành đạo đài vững như bàn thạch. ▪ Đúc Đạo Cơ: Thành công 100% ▪ Bảo hộ: Miễn Chân Hỏa Phản Phệ ▸ Nhấp phải hoặc mang khi đột phá |
| `tay_tuy_dan` | ✦ Tẩy Tủy Tiên Đan | `HONEY_BOTTLE` (`CMD:10304`) | Vật phẩm nghi thức / hỗ trợ | Linh Đan · Giai 2 · Thanh Độc Tẩy tủy phạt mao, cuốn trôi tạp chất đan độc tích tụ lâu ngày trong mạch. ▪ Thanh lọc: -50% Đan Độc ▸ Nhấp phải để phục dụng |
| `thanh_long_egg` | ✦ Trứng Thần Thú Thanh Long | `DRAGON_EGG` (`CMD:10305`) | Vật phẩm nghi thức / hỗ trợ | Thần Thú · Trứng Linh Thú Ấn chứa long khí Đông Phương thuần khiết, tỏa uy áp thần thú hộ mệnh. ▪ Linh thú: Đông Phương Thanh Long ▸ Nhấp phải để ấp nở triệu hoán |
| `do_kiep_dan` | ✦ Cửu Chuyển Độ Kiếp Đan | `NETHER_STAR` (`CMD:10308`) | Vật phẩm nghi thức / hỗ trợ | Thần Đan · Giai 5 · Kháng Kiếp Nghịch thiên thần đan luyện từ Thiên Lôi Tinh, tạo linh giáp hộ thân. ▪ Kháng lôi: -35% sát thương kiếp ▪ Tu vi: +300,000 Linh Khí ▸ Phục dụng trước khi độ thiên kiếp |
| `nguyen_anh_dan` | ✦ Nguyên Anh Đan | `AMETHYST_SHARD` (`CMD:10309`) | Vật phẩm nghi thức / hỗ trợ | Linh Đan · Giai 3 · Ngưng Anh Cố bản bồi nguyên, ổn định Kim Đan hóa anh khi vượt bình cảnh Nguyên Anh. ▪ Hộ thể: Giảm sát thương độ kiếp ▪ Tu vi: +25,000 Linh Khí ▸ Nhấp phải để phục dụng |
| `hoa_than_dan` | ✦ Hóa Thần Đan | `ECHO_SHARD` (`CMD:10310`) | Vật phẩm nghi thức / hỗ trợ | Linh Đan · Giai 4 · Hóa Thần Luyện hóa thần thức, củng cố nguyên thần khi xung kích bình cảnh Hóa Thần. ▪ Hộ thể: Bảo vệ nguyên thần độ kiếp ▪ Tu vi: +80,000 Linh Khí ▸ Nhấp phải để phục dụng |
