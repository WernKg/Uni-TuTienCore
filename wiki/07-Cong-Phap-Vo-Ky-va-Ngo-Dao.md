# ⚔️ 07. Hệ Thống 76 Công Pháp – Võ Kỹ, Ngộ Tính & Ngộ Đạo

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

> **Lưu ý về bộ kỹ năng:** Mã nguồn mới nhất của `UniTuTien-Core` trang bị bộ **76 Công Pháp & Võ Kỹ** (72 chiêu chia theo 9 Đạo Lộ + 4 chiêu nền/nội tại). Xem danh sách đang mở trên server trực tiếp trong `/tutien congphap`.

---

## 1. Chiến Đấu & Bậc Thành Thạo (`Shift + F` + Phím `1–9`)

- Nhấn **`Shift + F`** để bật **Chế Độ Xuất Chiêu** (ActionBar hiện 9 ô kỹ năng & hồi chiêu). Bấm phím **`1–9`** để thi triển; bấm **`Shift + F`** lần nữa để thoát về thanh đồ bình thường.
- **Công thức sát thương gốc:**
  `BaseDMG = (5.0 + TiểuCảnh × 2.0 + DamageBonus_CảnhGiới) × HệSốĐạoLộ × HệSốĐạoVăn`
- **4 Bậc Thành Thạo (`MasteryStage`):**

| Bậc | Sát Thương | Hồi Chiêu | Tiêu Hao LK | Thời Lượng | Kích Thước 3D | Hệ Số Thổ Nạp Công Pháp |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Nhập Môn** | `×1.0` | `×1.0` | `×1.0` | `×1.0` | `×1.0` | `×1.00` |
| **Tiểu Thành** | `×1.15` | `×0.95` | `×0.95` | `×1.1` | `×1.05` | `×1.25` |
| **Đại Thành** | `×1.35` | `×0.88` | `×0.9` | `×1.2` | `×1.12` | `×1.50` |
| **Viên Mãn** | `×1.6` | `×0.8` | `×0.8` | `×1.35` | `×1.2` | `×2.00` |

> **Luật PvP & Boss:** Khống chế (`ROOT / SILENCE / SEAL`) lên người chơi nhân hệ số **`0.6x`**. Quái có `MaxHP ≥ 250.0` được tính là Boss (sát thương % HP trần ở `3.0×` sát thương gốc).

---

## 2. Hệ Thống Ngộ Tính (Thang 1–100 · `/tutien ngotinh`)

**Công thức Ngộ Tính Hiệu Dụng (trần `100`):**
```text
NgộTínhHiệuDụng = min(100, NgộTínhGốc + BồiDưỡng + ChủngTộc(+5 Nhân Tộc) + ThầnHồn(+2/cảnh) + TĩnhTâmHương(+10))
```

### 6 Bậc Tư Chất Ngộ Tính
| Tư Chất | Khoảng Điểm | Tỉ Lệ Roll | Thông Báo Server |
| :--- | :---: | :---: | :---: |
| Phàm Tư | 1–29 | 38.0% | — |
| Trung Tư | 30–49 | 32.0% | — |
| Thượng Tư | 50–69 | 19.0% | — |
| Thiên Tư | 70–84 | 8.5% | — |
| Yêu Nghiệt | 85–94 | 2.2% | ✔ Có (từ 85đ) |
| Tiên Thiên Đạo Thai | 95–100 | 0.3% | ✔ Có (từ 85đ) |

### Cách Bồi Dưỡng Ngộ Tính Vĩnh Viễn & Tạm Thời
- **Khai Khiếu Đan:** `+1` Ngộ Tính vĩnh viễn / viên (tối đa **10 lần** = `+10`).
- **Bồ Đề Tử:** `+3` Ngộ Tính vĩnh viễn / hạt (tối đa **3 lần** = `+9`).
- **Đốn Ngộ khi tham ngộ:** Mỗi lần kích hoạt Đốn Ngộ có **`5%`** cơ hội tăng vĩnh viễn `+1` Ngộ Tính (tối đa **+10**).
- **Luyện chiêu lên Viên Mãn:** Mỗi chiêu lần đầu đạt **Viên Mãn** tặng vĩnh viễn `+1` Ngộ Tính (tối đa **+10**).
- **Tĩnh Tâm Hương (Tạm thời):** Tăng **`+10` Ngộ Tính** trong **10 phút** và **giảm một nửa** tỷ lệ gặp Tâm Ma.
- **Hộ Đạo Phù (Tiêu hao):** Để trong túi đồ sẽ tự vỡ để chắn **1 lần kinh động** khi Ngộ Đạo (chuyển thành Thu Công An Toàn).

---

## 3. Hệ Thống Ngộ Đạo & Đột Phá Bậc (`/tutien ngodao`)

- Chuột phải **Ngọc Giản** để khắc chiêu vào thức hải (trạng thái *Đang Tham Ngộ*), sau đó gõ `/tutien ngodao <id>` để ngồi tham ngộ (chuẩn bị 3s, mỗi chu kỳ **2 giây**).
- **Tốc độ lĩnh ngộ:** `HệSốTốc = (0.5 + NgộTính × 0.015) × (1 + LĩnhNgộĐạoLộ / 400)`.
- **Đốn Ngộ:** Mỗi chu kỳ có `(0.3 + NgộTính × 0.01)%` cơ hội cộng ngay **10 chu kỳ** tiến độ.
- **Tâm Ma (từ Địa Phẩm):** Tỉ lệ cơ bản `15% / 25% / 35%` (giảm bởi Ngộ Tính & Thần Hồn). Khi cảnh báo hiện ra phải bấm **`F` trong vòng 3 giây** để vượt qua (`+5 chu kỳ`); nếu trượt chịu phản phệ giảm một nửa (`0.5x`).
- **Thu Công An Toàn (`Shift`):** Giữ lại **`75%`** tiến độ phiên.
- **Phản Phệ khi bị Kinh Động** (nhận sát thương, di chuyển `> 0.35m`, đạn bắn trúng, bị đụng, debuff hoặc dính Uy Áp): Mất tiến độ phiên (`100% - NgộTính × 0.5%`), mất HP, cộng Thương Thế, choáng 5s và **hồi chiêu Ngộ Đạo gấp đôi (`2x`)**.
- **Luyện Bậc (`Nhập Môn → Tiểu Thành → Đại Thành → Viên Mãn`):** Mỗi lần thi triển chiêu cộng `0.5 + NgộTính × 0.015` điểm Thục Luyện (Công pháp `×3.0`, đánh trượt `×0.4`). Tỉ lệ đột phá = `Gốc(60/35/15%) + NgộTính×(0.5/0.6/0.7%) - PhạtPhẩm + SốLầnTrượt×8%` (trần **`95%`**; nếu trượt mất `25%` điểm thục luyện và được cộng Pity `+8%`).

### Thông Số Theo 5 Phẩm Chất
| Phẩm | Thời Gian Phiên | Tiến Độ / 2s | Linh Khí / 2s | Hồi Giữa 2 Phiên | Phạt Phản Phệ | Tâm Ma | Thục Luyện (TT/ĐT/VM) | Ngưỡng Ngộ Tính (TT/ĐT/VM) | Phạt Tỉ Lệ Bậc | Thổ Nạp Nội Tại |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Hoàng Phẩm | 40s | 1.6%/2s | 0.1% LK/2s | 60s | -10% HP / +6 TT | 0% | 60 / 180 / 400 | 0 / 0 / 0 | -0% | +3.0% |
| Huyền Phẩm | 60s | 0.8%/2s | 0.15% LK/2s | 120s | -15% HP / +10 TT | 0% | 70 / 200 / 450 | 0 / 0 / 25 | -5% | +6.0% |
| Địa Phẩm | 80s | 0.45%/2s | 0.2% LK/2s | 300s | -20% HP / +15 TT | 15% | 60 / 180 / 400 | 0 / 30 / 45 | -10% | +10.0% |
| Thiên Phẩm | 100s | 0.22%/2s | 0.25% LK/2s | 600s | -28% HP / +22 TT | 25% | 55 / 160 / 375 | 0 / 45 / 65 | -15% | +15.0% |
| Hoang Phẩm (Hồng Hoang) | 120s | 0.11%/2s | 0.3% LK/2s | 900s | -35% HP / +30 TT | 35% | 40 / 110 / 250 | 50 / 65 / 85 | -20% | +25.0% |

---

## 4. Toàn Tập 76 Công Pháp & Võ Kỹ Theo 9 Đạo Lộ

### Kiếm Đạo (`kiem_dao`) (10 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `duong_kiem_quyet` | Dưỡng Kiếm Quyết | Công Pháp | HOANG | Tier 1 | 40.0s | 60 LK / 5 TL | Buff/Hộ thể | Bản thân | STANCE | Dưỡng ba thanh linh kiếm sau lưng. +12% công; đòn thứ 3 phóng thêm kiếm khí. |
| `kiem_khi_quyet` | Kiếm Khí Quyết *(Khởi đầu)* | Võ Kỹ | HOANG | Tier 1 | 4.0s | 25 LK / 10 TL | ×1.6 | 8.0m | LINE | Chém ra kiếm khí bán nguyệt. Xuyên mọi kẻ địch trên đường bay. |
| `ngu_kiem_ho_than` | Ngự Kiếm Hộ Thân | Công Pháp | HUYEN | Tier 2 | 50.0s | 150 LK / 8 TL | Buff/Hộ thể | Bản thân | STANCE | Bốn linh kiếm xoay quanh hộ thể. -20% sát thương nhận; phản 30% lên kẻ đánh gần. |
| `truy_hon_phi_kiem` | Truy Hồn Phi Kiếm | Võ Kỹ | HUYEN | Tier 3 | 8.0s | 90 LK / 15 TL | ×2.6 | 14.0m | LINE | Phi kiếm tự tìm mục tiêu. Tự bẻ lái, xuyên tối đa 2 kẻ địch. |
| `kiem_tam_thong_minh` | Kiếm Tâm Thông Minh | Công Pháp | DIA | Tier 4 | 60.0s | 400 LK / 10 TL | Buff/Hộ thể | Bản thân | STANCE | Kiếm tâm sáng tỏ, đài sen kiếm nở dưới chân. +25% bạo kích, +30% sát thương bạo, xuyên 20% giáp. |
| `thien_kiem_lac_vu` | Thiên Kiếm Lạc Vũ | Võ Kỹ | DIA | Tier 5 | 15.0s | 220 LK / 20 TL | ×4.0 | 12.0m | TARGET_AOE | Mưa kiếm từ trận pháp trên trời. 9 kiếm rơi 5 nhịp trong bán kính 4. |
| `thai_hu_kiem_vuc` | Thái Hư Kiếm Vực | Công Pháp | THIEN | Tier 6 | 80.0s | 1,200 LK / 12 TL | Buff/Hộ thể | 7.0m | STANCE | Kiếm vực 7 trượng, mười hai kiếm trấn giữ. Chém mỗi giây và làm chậm 25% kẻ địch bên trong. |
| `van_kiem_quy_tong` | Vạn Kiếm Quy Tông | Võ Kỹ | THIEN | Tier 7 | 28.0s | 700 LK / 25 TL | ×6.5 | 14.0m | CONE | Vạn kiếm xòe như đuôi công rồi hội tụ. 6 loạt kiếm quét hình nón phía trước. |
| `thai_so_kiem_thai` | Thái Sơ Kiếm Thai | Công Pháp | HONG_HOANG | Tier 8 | 150.0s | 5,000 LK / 15 TL | Buff/Hộ thể | Bản thân | STANCE | Kiếm thai thái sơ hiện sau lưng. +40% công, miễn đẩy lùi; mỗi đòn đánh phóng sóng kiếm. |
| `nhat_kiem_khai_thien` | Nhất Kiếm Khai Thiên | Võ Kỹ | HONG_HOANG | Tier 9 | 70.0s | 3,000 LK / 30 TL | ×12.0 | 20.0m | LINE | Một kiếm bổ đôi trời đất. Cự kiếm chém đường 20 trượng, hất tung kẻ địch. |
### Huyết Đạo (`huyet_dao`) (10 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `nhien_huyet_cong` | Nhiên Huyết Công | Công Pháp | HOANG | Tier 1 | 40.0s | 60 LK / 5 TL | Buff/Hộ thể | Bản thân | STANCE | Đốt tinh huyết đổi lấy sức mạnh. Mất 5% HP: +15% công, hút máu 5%. |
| `huyet_nhan_tram` | Huyết Nhận Trảm *(Khởi đầu)* | Võ Kỹ | HOANG | Tier 1 | 5.0s | 30 LK / 10 TL | ×1.8 | 6.0m | CONE | Hai huyết nhận chém chéo chữ thập. Gây xuất huyết 3 giây. |
| `huyet_giap_ho_the` | Huyết Giáp Hộ Thể | Công Pháp | HUYEN | Tier 2 | 50.0s | 150 LK / 8 TL | Buff/Hộ thể | Bản thân | STANCE | Sáu mảnh huyết giáp ghép trước ngực. Khiên bằng 20% HP; khi vỡ nổ ra xung quanh. |
| `huyet_anh_than_phap` | Huyết Ảnh Thân Pháp | Võ Kỹ | HUYEN | Tier 3 | 8.0s | 80 LK / 15 TL | ×2.4 | 8.0m | DASH | Hóa huyết ảnh lướt đi. Lướt 8 trượng, chém mọi kẻ địch trên đường. |
| `huyet_luyen_chan_kinh` | Huyết Luyện Chân Kinh | Công Pháp | DIA | Tier 4 | 60.0s | 400 LK / 10 TL | Buff/Hộ thể | 5.0m | STANCE | Huyết trì 5 trượng luyện hóa sinh cơ. Rút 2% HP mỗi giây của kẻ địch để hồi cho mình. |
| `huyet_ma_trao` | Huyết Ma Trảo | Võ Kỹ | DIA | Tier 5 | 16.0s | 240 LK / 20 TL | ×4.2 | 10.0m | TARGET_AOE | Cự trảo trồi lên từ đất. Trói 1.5 giây rồi bóp nát. |
| `bat_tu_huyet_than` | Bất Tử Huyết Thân | Công Pháp | THIEN | Tier 6 | 80.0s | 1,200 LK / 12 TL | Buff/Hộ thể | Bản thân | STANCE | Huyết nguyệt hộ mệnh sau đầu. Hút máu 15%; một lần thoát chết, hồi 30% HP. |
| `huyet_nguyet_lam_khong` | Huyết Nguyệt Lâm Không | Võ Kỹ | THIEN | Tier 7 | 28.0s | 700 LK / 25 TL | ×6.0 | 14.0m | TARGET_AOE | Huyết nguyệt giáng xuống. +50% sát thương lên kẻ địch dưới 30% HP. |
| `huyet_hai_vo_nhai` | Huyết Hải Vô Nhai | Công Pháp | HONG_HOANG | Tier 8 | 150.0s | 5,000 LK / 15 TL | Buff/Hộ thể | 10.0m | STANCE | Biển máu 10 trượng, huyết liên nở giữa. Kẻ địch mất 3% HP mỗi giây; mỗi mạng kéo dài thêm 3 giây. |
| `huyet_than_thuong` | Cửu U Huyết Thần Thương | Võ Kỹ | HONG_HOANG | Tier 9 | 65.0s | 2,800 LK / 30 TL | ×11.0 | 24.0m | LINE | Chín huyết châu tụ thành thần thương. Xuyên 24 trượng rồi nổ ở cuối đường. |
### Hư Không Đạo (`hu_khong_dao`) (10 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `hu_bo_quyet` | Hư Bộ Quyết | Công Pháp | HOANG | Tier 1 | 40.0s | 60 LK / 5 TL | Buff/Hộ thể | Bản thân | STANCE | Bước trên gợn sóng không gian. +20% tốc độ, 15% né tránh. |
| `liet_khong_tram` | Liệt Không Trảm *(Khởi đầu)* | Võ Kỹ | HOANG | Tier 1 | 5.0s | 35 LK / 10 TL | ×1.8 | 8.0m | TARGET_AOE | Khe nứt mở ngay tại mục tiêu. Không bay, không thể né bằng khoảng cách. |
| `khong_kinh_ho_thuan` | Không Kính Hộ Thuẫn | Công Pháp | HUYEN | Tier 2 | 50.0s | 150 LK / 8 TL | Buff/Hộ thể | Bản thân | STANCE | Ba tấm gương không gian chắn phía trước. -40% sát thương từ phía trước, phản lại đạn bắn. |
| `hu_khong_thiem_kich` | Hư Không Thiểm Kích | Võ Kỹ | HUYEN | Tier 3 | 10.0s | 110 LK / 15 TL | ×2.8 | 9.0m | DASH | Bước qua cổng hư không. Hiện ra sau lưng mục tiêu rồi trảm kích. |
| `cam_khong_linh_vuc` | Cấm Không Lĩnh Vực | Công Pháp | DIA | Tier 4 | 60.0s | 400 LK / 10 TL | Buff/Hộ thể | 6.0m | STANCE | Lồng lăng trụ phong tỏa 6 trượng. Làm chậm 30%, cấm dịch chuyển và lướt. |
| `hu_khong_thap_ham` | Hư Không Tháp Hãm | Võ Kỹ | DIA | Tier 5 | 18.0s | 280 LK / 20 TL | ×4.5 | 12.0m | TARGET_AOE | Hố đen lơ lửng tại điểm ngắm. Hút kẻ địch trong 6 trượng rồi sụp nổ. |
| `hu_khong_chan_than` | Hư Không Chân Thân | Công Pháp | THIEN | Tier 6 | 80.0s | 1,200 LK / 12 TL | Buff/Hộ thể | Bản thân | STANCE | Thân thể nửa trong hư không. -35% sát thương nhận, bỏ qua 30% phòng thủ. |
| `dai_thu_nguyen_tram` | Đại Thứ Nguyên Trảm | Võ Kỹ | THIEN | Tier 7 | 28.0s | 750 LK / 25 TL | ×6.5 | 14.0m | CONE | Ba nhát chém treo giữa không trung. Một thoáng sau không gian vỡ nổ lần hai. |
| `thai_hu_than_vuc` | Thái Hư Thần Vực | Công Pháp | HONG_HOANG | Tier 8 | 150.0s | 5,000 LK / 15 TL | Buff/Hộ thể | 10.0m | STANCE | Vòm tinh không 10 trượng. Né 30%, hồi chiêu nhanh 30%; khe nứt tự chém kẻ địch. |
| `pha_toai_hu_khong` | Phá Toái Hư Không | Võ Kỹ | HONG_HOANG | Tier 9 | 70.0s | 3,000 LK / 30 TL | ×11.0 | 24.0m | LINE | Xé rách không gian, tinh quang tuôn ra. 5 đợt sát thương; kẻ địch bị dịch chuyển loạn. |
### Tịch Diệt Đạo (`tich_diet_dao`) (10 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `kho_thien_cong` | Khô Thiền Công | Công Pháp | HOANG | Tier 1 | 40.0s | 60 LK / 5 TL | Buff/Hộ thể | Bản thân | STANCE | Tĩnh tọa như cây khô, tro tàn phủ thân. -15% sát thương nhận, -20% linh khí tiêu hao. |
| `tich_diet_chi` | Tịch Diệt Chỉ *(Khởi đầu)* | Võ Kỹ | HOANG | Tier 1 | 5.0s | 30 LK / 10 TL | ×1.7 | 10.0m | LINE | Một chỉ điểm ra tia tịch diệt. Đốt 8% linh khí của mục tiêu đầu tiên. |
| `hoi_tan_chi_y` | Hôi Tẫn Chi Y | Công Pháp | HUYEN | Tier 2 | 50.0s | 150 LK / 8 TL | Buff/Hộ thể | Bản thân | STANCE | Khoác áo tro tàn. Kẻ đánh gần bị héo úa; 20% sát thương nhận chuyển thành hao mòn dần. |
| `dieu_linh_chuong` | Điêu Linh Chưởng | Võ Kỹ | HUYEN | Tier 3 | 9.0s | 100 LK / 15 TL | ×2.6 | 6.0m | CONE | Cự chưởng điêu linh đẩy tới. Giảm 50% hồi máu của kẻ địch trong 5 giây. |
| `van_vat_tieu_dieu` | Vạn Vật Tiêu Điều | Công Pháp | DIA | Tier 4 | 60.0s | 400 LK / 10 TL | Buff/Hộ thể | 6.0m | STANCE | Vạn vật héo tàn trong 6 trượng. Kẻ địch mất linh khí, thể lực và 15% sát thương. |
| `tich_diet_hac_lien` | Tịch Diệt Hắc Liên | Võ Kỹ | DIA | Tier 5 | 16.0s | 250 LK / 20 TL | ×4.0 | 10.0m | TARGET_AOE | Hắc liên nở dưới chân mục tiêu. Nở 5 nhịp rồi bung, câm lặng 2 giây. |
| `quy_khu_chan_y` | Quy Khư Chân Ý | Công Pháp | THIEN | Tier 6 | 80.0s | 1,200 LK / 12 TL | Buff/Hộ thể | Bản thân | STANCE | Hắc nhật mọc sau lưng. Mỗi đòn đốt thêm 2% HP tối đa và chặn hồi máu. |
| `tich_diet_than_quang` | Tịch Diệt Thần Quang | Võ Kỹ | THIEN | Tier 7 | 30.0s | 800 LK / 25 TL | ×7.0 | 18.0m | LINE | Tụ lực rồi bắn thần quang phân rã. 4 đợt sát thương dọc tia 18 trượng. |
| `van_phap_quy_khu` | Vạn Pháp Quy Khư | Công Pháp | HONG_HOANG | Tier 8 | 150.0s | 5,000 LK / 15 TL | Buff/Hộ thể | 9.0m | STANCE | Tám bia đá trấn 9 trượng. Giải trừ và phong ấn công pháp của kẻ địch bên trong. |
| `diet_the_hac_nhat` | Diệt Thế Hắc Nhật | Võ Kỹ | HONG_HOANG | Tier 9 | 75.0s | 3,000 LK / 30 TL | ×12.0 | 16.0m | TARGET_AOE | Hắc nhật hạ xuống, vạn vật quy về một điểm. Sát thương chuẩn, xóa 50% linh khí. |
### Lôi Đạo (`loi_dao`) (10 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `dan_loi_the` | Dẫn Lôi Tôi Thể | Công Pháp | HOANG | Tier 1 | 40.0s | 60 LK / 5 TL | Buff/Hộ thể | Bản thân | STANCE | Dẫn lôi điện tôi luyện thân thể. +10% tốc độ; 25% giật tê kẻ đánh gần. |
| `chuong_tam_loi` | Chưởng Tâm Lôi *(Khởi đầu)* | Võ Kỹ | HOANG | Tier 1 | 5.0s | 35 LK / 10 TL | ×1.9 | 8.0m | LINE | Lôi cầu ngưng trong lòng bàn tay. Nổ lan 2 trượng khi trúng mục tiêu. |
| `bon_loi_quyet` | Bôn Lôi Quyết | Công Pháp | HUYEN | Tier 2 | 50.0s | 150 LK / 8 TL | Buff/Hộ thể | 6.0m | STANCE | Mây sấm quấn quanh cổ chân. +35% tốc độ; mỗi 2 giây sét tự đánh kẻ địch gần nhất. |
| `thien_loi_chieu_the` | Thiên Lôi Chiếu Thế | Võ Kỹ | HUYEN | Tier 3 | 9.0s | 100 LK / 15 TL | ×2.8 | 10.0m | TARGET_AOE | Dẫn thiên lôi giáng xuống điểm ngắm. Tê liệt 1 giây trong bán kính 3. |
| `loi_tri_linh_vuc` | Lôi Trì Lĩnh Vực | Công Pháp | DIA | Tier 4 | 60.0s | 400 LK / 10 TL | Buff/Hộ thể | 6.0m | STANCE | Lôi trì 6 trượng, tám lôi cổ trấn rìa. Giật mỗi giây, 20% gây tê liệt 2 giây. |
| `lien_hoan_thiem_dien` | Liên Hoàn Thiểm Điện | Võ Kỹ | DIA | Tier 5 | 15.0s | 230 LK / 20 TL | ×3.8 | 10.0m | CHAIN | Tia sét nhảy giữa các mục tiêu. Nhảy tối đa 5 kẻ địch, mỗi lần yếu đi 15%. |
| `loi_than_chan_than` | Lôi Thần Chân Thân | Công Pháp | THIEN | Tier 6 | 80.0s | 1,200 LK / 12 TL | Buff/Hộ thể | Bản thân | STANCE | Chín lôi cổ hiện sau lưng. Mỗi đòn giáng thêm sét 30%, 15% gây tê liệt. |
| `cuu_tieu_loi_phat` | Cửu Tiêu Lôi Phạt | Võ Kỹ | THIEN | Tier 7 | 30.0s | 780 LK / 25 TL | ×6.5 | 14.0m | TARGET_AOE | Chín tầng trời giáng lôi phạt. 9 tia sét, tia cuối mạnh gấp đôi. |
| `thai_co_loi_de_kinh` | Thái Cổ Lôi Đế Kinh | Công Pháp | HONG_HOANG | Tier 8 | 150.0s | 5,000 LK / 15 TL | Buff/Hộ thể | 10.0m | STANCE | Miện bão trên đầu, lôi long quấn thân. Mỗi giây sét đánh mọi kẻ địch trong 10 trượng. |
| `tu_tieu_than_loi` | Tử Tiêu Thần Lôi | Võ Kỹ | HONG_HOANG | Tier 9 | 75.0s | 3,000 LK / 30 TL | ×12.0 | 18.0m | TARGET_AOE | Cột thần lôi tím xuyên trời. Để lại lôi trì giật thêm 4 giây. |
### Thời Đạo (`thoi_dao`) (10 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `luu_quang_quyet` | Lưu Quang Quyết | Công Pháp | HOANG | Tier 1 | 40.0s | 60 LK / 5 TL | Buff/Hộ thể | Bản thân | STANCE | Đồng hồ nhỏ chạy trên vai. Hồi chiêu nhanh 15%, +10% tốc độ. |
| `thoi_cham_kich` | Thời Châm Kích *(Khởi đầu)* | Võ Kỹ | HOANG | Tier 1 | 5.0s | 30 LK / 10 TL | ×1.7 | 9.0m | LINE | Kim đồng hồ bứt ra xoáy tới. Làm chậm mục tiêu 40% trong 2 giây. |
| `nghich_luu_hoi_to` | Nghịch Lưu Hồi Tố | Công Pháp | HUYEN | Tier 2 | 50.0s | 150 LK / 8 TL | Buff/Hộ thể | Bản thân | STANCE | Đặt một mốc thời gian dưới chân. Hết 6 giây quay về vị trí và sinh lực lúc đặt mốc. |
| `sat_na_tram` | Sát Na Trảm | Võ Kỹ | HUYEN | Tier 3 | 9.0s | 100 LK / 15 TL | ×2.7 | 6.0m | CONE | Một nhát chém, hai dư ảnh. Dư ảnh lặp lại với một nửa uy lực. |
| `quang_am_tri_tre` | Quang Âm Trì Trệ | Công Pháp | DIA | Tier 4 | 60.0s | 400 LK / 10 TL | Buff/Hộ thể | 6.0m | STANCE | Đại đồng hồ 6 trượng, kim chạy chậm. Kẻ địch bên trong chậm 40%. |
| `tue_nguyet_nhu_dao` | Tuế Nguyệt Như Đao | Võ Kỹ | DIA | Tier 5 | 16.0s | 240 LK / 20 TL | ×3.6 | 10.0m | TARGET_AOE | Cát thời gian đổ xuống. Lão hóa 5 giây: hao mòn dần và -20% sát thương. |
| `tue_nguyet_bat_xam` | Tuế Nguyệt Bất Xâm | Công Pháp | THIEN | Tier 6 | 80.0s | 1,200 LK / 12 TL | Buff/Hộ thể | Bản thân | STANCE | Hỗn thiên nghi xoay quanh thân. Miễn làm chậm và khống chế, hồi chiêu nhanh 50%. |
| `sat_na_vinh_hang` | Sát Na Vĩnh Hằng | Võ Kỹ | THIEN | Tier 7 | 32.0s | 800 LK / 25 TL | ×5.5 | 12.0m | TARGET_AOE | Thời cầu ngưng đọng 7 trượng. Kẻ địch đứng im 2.5 giây (người chơi 1.5) rồi vỡ. |
| `thai_so_thoi_luan` | Thái Sơ Thời Luân | Công Pháp | HONG_HOANG | Tier 8 | 150.0s | 5,000 LK / 15 TL | Buff/Hộ thể | 10.0m | STANCE | Cự thời luân quay trên 10 trượng. Kẻ địch chậm 50%; bản thân hồi chiêu nhanh 50%. |
| `thoi_quang_truong_ha` | Thời Quang Trường Hà | Võ Kỹ | HONG_HOANG | Tier 9 | 65.0s | 2,800 LK / 30 TL | ×10.0 | 24.0m | LINE | Sông thời gian chảy 24 trượng. Cuốn lùi kẻ địch; quái thường dưới 20% HP hóa bụi. |
### Huyết Kiếm Đạo (`huyet_kiem_dao`) (4 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `tu_la_kiem_vuc` | Tu La Kiếm Vực | Công Pháp | THIEN | Tier 6 | 80.0s | 1,200 LK / 12 TL | Buff/Hộ thể | 7.0m | STANCE | Vòng huyết kiếm cắm đất 7 trượng. Kẻ địch xuất huyết; bản thân hút máu 12%, +20% công. |
| `am_huyet_cuong_kiem` | Ẩm Huyết Cuồng Kiếm | Võ Kỹ | THIEN | Tier 7 | 26.0s | 650 LK / 25 TL | ×6.0 | 12.0m | CONE | Sáu huyết kiếm bay đi rồi quay về. Hồi 4% HP cho mỗi kẻ địch trúng đòn. |
| `a_tu_la_chan_than` | A Tu La Chân Thân | Công Pháp | HONG_HOANG | Tier 8 | 150.0s | 5,000 LK / 15 TL | Buff/Hộ thể | Bản thân | STANCE | Luân sáu cự kiếm sau lưng A Tu La. +35% công, hút máu 20%; mỗi đòn quét vòng cung. |
| `van_kiem_huyet_te` | Vạn Kiếm Huyết Tế | Võ Kỹ | HONG_HOANG | Tier 9 | 70.0s | 2,800 LK / 30 TL | ×11.0 | 14.0m | TARGET_AOE | Huyết hải 9 trượng, vạn kiếm trồi lên. 3 đợt kiếm hất tung kẻ địch. |
### Hư Diệt Đạo (`hu_diet_dao`) (4 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `hu_khong_tich_diet` | Hư Không Tịch Diệt | Công Pháp | THIEN | Tier 6 | 80.0s | 1,200 LK / 12 TL | Buff/Hộ thể | Bản thân | STANCE | Mảnh hư không và tro tàn xoắn quanh thân. Né 30%, xuyên 50% giáp. |
| `quy_khu_nhat_kich` | Quy Khư Nhất Kích | Võ Kỹ | THIEN | Tier 7 | 30.0s | 780 LK / 25 TL | ×6.5 | 16.0m | LINE | Một điểm hư vô trôi về phía trước. Xóa mọi thứ nó đi qua rồi nổ vành tro. |
| `vo_gian_hu_gioi` | Vô Gian Hư Giới | Công Pháp | HONG_HOANG | Tier 8 | 150.0s | 5,000 LK / 15 TL | Buff/Hộ thể | 9.0m | STANCE | Vòm hư giới 9 trượng. Kẻ địch mất linh khí, bị dịch chuyển loạn mỗi 3 giây. |
| `hu_vo_thon_thien` | Hư Vô Thôn Thiên | Võ Kỹ | HONG_HOANG | Tier 9 | 75.0s | 3,000 LK / 30 TL | ×12.0 | 16.0m | TARGET_AOE | Nhật thực nuốt trời. Hút mọi thứ trong 10 trượng lên rồi sụp. |
### Lôi Kiếm Đạo (`loi_kiem_dao`) (4 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `ngu_loi_kiem_quyet` | Ngự Lôi Kiếm Quyết | Công Pháp | THIEN | Tier 6 | 80.0s | 1,200 LK / 12 TL | Buff/Hộ thể | Bản thân | STANCE | Ba lôi kiếm quay ngang vai. Mỗi đòn sét lan 3 mục tiêu; +20% tốc độ. |
| `loi_quang_tram_thien` | Lôi Quang Trảm Thiên | Võ Kỹ | THIEN | Tier 7 | 26.0s | 650 LK / 25 TL | ×6.0 | 12.0m | DASH | Lướt đi như tia chớp. Nửa giây sau sét đánh dọc vệt lướt. |
| `loi_de_kiem_vuc` | Lôi Đế Kiếm Vực | Công Pháp | HONG_HOANG | Tier 8 | 150.0s | 5,000 LK / 15 TL | Buff/Hộ thể | 9.0m | STANCE | Mây bão phủ 9 trượng, lôi kiếm giáng xuống. Mỗi giây lôi kiếm đánh một kẻ địch; +30% bạo kích. |
| `tru_tien_loi_kiem` | Tru Tiên Lôi Kiếm | Võ Kỹ | HONG_HOANG | Tier 9 | 75.0s | 3,000 LK / 30 TL | ×12.0 | 24.0m | LINE | Chín tia sét đúc thành cự kiếm. Chém đường 24 trượng rồi sét lan 8 trượng. |
### Kỹ Năng Nền & Nội Tại Chung (4 chiêu)

| ID | Tên Chiêu | Loại | Phẩm | Yêu Cầu | Hồi Chiêu | Tiêu Hao | Hệ Số DMG | Tầm | Dạng | Mô tả |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| `uy_ap` | Uy Áp Thiên Địa | Nội Tại | — | Tier 1 | 15.0s | 120 LK / 20 TL | ×1.8 | 14.0m | — | Phóng xuất linh áp bao trùm phía trước. ▪ Trấn áp 5s: -3% HP/s · -5% LK/s ▪ Chênh ≥ 2 Đại Cảnh: Trực tiếp diệt sát |
| `than_thuc` | Thần Thức | Nội Tại | — | Tier 1 | 15.0s | 50 LK / 20 TL | Buff/Hộ thể | Bản thân | — | Phóng thần thức quét khí tức xung quanh. ▪ Hồi chiêu và tiêu hao theo divine_sense.yml |
| `hao_quang` | Hào Quang Hiển Thánh | Nội Tại | — | Tier 4 | 1.0s | 0 LK / 0 TL | Buff/Hộ thể | Bản thân | — | Ẩn hoặc hiện Bản Mệnh Hào Quang. ▪ Hiện: Gia trì toàn bộ chỉ số hào quang ▪ Ẩn: Thu hồi tạm thời chỉ số hào quang |
| `ngu_kiem_phi_hanh` | Ngự Kiếm Phi Hành | Thân Pháp | — | Tier 2 | 5.0s | 30 LK / 5 TL | ×1.0 | Bản thân | — | Ngự phi kiếm lướt ngang cửu tiêu. ▪ Trang bị: Mở khóa bay (2x Space) ▪ Ô Hotbar 1: Hiển thị kiếm pháp bảo |
