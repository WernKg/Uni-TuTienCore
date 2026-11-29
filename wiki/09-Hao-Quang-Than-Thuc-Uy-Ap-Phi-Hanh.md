# ✨ 09. Bản Mệnh Hào Quang, Thần Thức, Uy Áp & Ngự Kiếm / Ngự Không

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Bản Mệnh Hào Quang (Từ Nguyên Anh Kỳ — Tier 4)

- **Tự động ngưng tụ:** Khi đạt **Tier 4 (Nguyên Anh / Yêu Vương)**, hệ thống tự động tạo vật phẩm **Bản Mệnh Hào Quang** và khảm vào ô khóa **`halo`** trong `UniTuTien-Augments`.
- **Cấu trúc 3 vòng căn cơ:** Vòng Chủng Tộc (`ring_race`), Vòng Thể Chất (`ring_phys`), Vòng Huyết Mạch (`ring_blood`) + cổ tự Cảnh Giới (`realm`) xoay sau lưng.
- **Tiên Nhân Hào Quang:** Từ **Tier 8 (Đại Thừa / Thánh Thú)** VÀ đã **thức tỉnh Huyết Mạch**, hào quang mọc thêm vương miện lửa & vòng hỗn thiên, nhân toàn bộ chỉ số lên **`×1.5`**.
- **Ẩn/Hiện & Chỉ Số:** Dùng võ kỹ **`Hào Quang Hiển Thánh`** (`hao_quang`) để thu liễm hoặc tỏa sáng hào quang (*Hiện = cộng chỉ số, Ẩn = tạm thu hồi chỉ số*).
- **Tối ưu FPS:** Dùng `/tutien hieuung <cao|minhtoi|tat>` để chỉ ẩn hiển thị 3D mà **không mất chỉ số**.

### Bảng Chỉ Số Bản Mệnh Hào Quang Theo Tier (Tier 4–16)
| Tier | HP (Thường) | Mana (Thường) | DEF (Thường) | ATK (Thường) | HP (Tiên Nhân ×1.5) | Mana (×1.5) | DEF (×1.5) | ATK (×1.5) |
| :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Tier 4 | +20 | +20 | +5 | +3 | — | — | — | — |
| Tier 5 | +30 | +30 | +8 | +5 | — | — | — | — |
| Tier 6 | +40 | +40 | +11 | +7 | — | — | — | — |
| Tier 7 | +50 | +50 | +14 | +9 | — | — | — | — |
| Tier 8 | +60 | +60 | +17 | +11 | +90 | +90 | +25.5 | +16.5 |
| Tier 9 | +70 | +70 | +20 | +13 | +105 | +105 | +30 | +19.5 |
| Tier 10 | +80 | +80 | +23 | +15 | +120 | +120 | +34.5 | +22.5 |
| Tier 11 | +90 | +90 | +26 | +17 | +135 | +135 | +39 | +25.5 |
| Tier 12 | +100 | +100 | +29 | +19 | +150 | +150 | +43.5 | +28.5 |
| Tier 13 | +110 | +110 | +32 | +21 | +165 | +165 | +48 | +31.5 |
| Tier 14 | +120 | +120 | +35 | +23 | +180 | +180 | +52.5 | +34.5 |
| Tier 15 | +130 | +130 | +38 | +25 | +195 | +195 | +57 | +37.5 |
| Tier 16 | +140 | +140 | +41 | +27 | +210 | +210 | +61.5 | +40.5 |

---

## 2. Thần Thức & Bí Pháp Ẩn Khí (`/tutien quetthanthuc` · `/tutien chekhituc`)

- **Quét Thần Thức:** Tốn **`50 Linh Khí`** + **`20 Thể Lực`**, hồi chiêu **`15s`**. Hiển thị danh sách tu sĩ lân cận, cảnh giới (hoặc giả dạng), số lượng quái & cảnh báo Boss nguy hiểm (`HP ≥ 2× MaxHP` của bạn hoặc tên chứa từ khóa Boss).
- **Công thức Cường Độ Thần Thức:**
  `ThầnThức = BaseTheoCảnhGiới × (1 + (TiểuCảnh - 1) × 0.15) + ThưởngThầnHồn(5/50/300/2,000/15,000) + BonusRiêng`
- **Áp Chế Thần Thức:** Nếu bạn cao hơn mục tiêu **≥ 1 Đại Cảnh**, người bị quét nhận cảnh báo Cường Giả và bị làm chậm `2.5s`.
- **Ẩn Khí Ngụy Trang (`/tutien chekhituc [cảnh_giới|off]`):** Tốn **`15 Thể Lực`**, hồi **`5s`**, tạo lớp phòng ngự khí tức **`ThầnThức × 1.5`**:
  - `ThầnThứcNgườiQuét < LớpẨn`: Bị đánh lừa hoàn toàn (thấy đúng cảnh giới giả).
  - `LớpẨn ≤ ThầnThứcNgườiQuét < LớpẨn × 1.5`: Hiện `[Không Thể Dò Xét - Khí Tức Mờ Ảo]`.
  - `ThầnThứcNgườiQuét ≥ LớpẨn × 1.5`: **Nhìn Thấu Ngụy Trang** thấy cảnh giới thật!

### Cường Độ Thần Thức & Bán Kính Quét Theo Tier
| Tier | Thần Thức Gốc | Bán Kính Quét |
| :---: | ---: | ---: |
| Tier 0 | 1 | 5 block |
| Tier 1 | 15 | 15 block |
| Tier 2 | 250 | 40 block |
| Tier 3 | 1,500 | 75 block |
| Tier 4 | 8,000 | 120 block |
| Tier 5 | 45,000 | 180 block |
| Tier 6 | 220,000 | 250 block |
| Tier 7 | 900,000 | 350 block |
| Tier 8 | 3,500,000 | 450 block |
| Tier 9 | 12,000,000 | 600 block |
| Tier 10 | 25,000,000 | 750 block |
| Tier 11 | 45,000,000 | 900 block |
| Tier 12 | 80,000,000 | 1,100 block |
| Tier 13 | 150,000,000 | 1,350 block |
| Tier 14 | 300,000,000 | 1,650 block |
| Tier 15 | 600,000,000 | 2,000 block |
| Tier 16 | 1,500,000,000 | 2,500 block |

---

## 3. Võ Kỹ Uy Áp Thiên Địa (`uy_ap`)

- **Tiêu hao:** **`120.0 + 35.0 × SốMụcTiêu` Linh Khí** + **`20.0 Thể Lực`**, hồi chiêu **`15.0s`**.
- **Phạm vi:** Hình nón góc **`65.0°`**, tầm **`14.0 block`** phía trước.
- **Hiệu quả:**
  - Nếu **bạn thấp tu vi hơn đối thủ**: Uy áp bị **triệt tiêu**!
  - Nếu **chênh lệch ≥ 2 Đại Cảnh Giới**: **Trực Tiếp Diệt Sát** mục tiêu ngay lập tức!
  - Nếu cùng cấp hoặc hơn 1 bậc: **Trấn áp `5.0 giây`** — khóa nhảy, Slowness, rút **`3.0% HP/s`** và **`5.0% Linh Khí/s`** (nạn nhân có thể cố xuất chiêu võ kỹ để bứt phá thoát trận).
  - Với quái thường: Từ Tier 5+ hoặc quái có `HP ≤ Tier × 30` sẽ bị **diệt sát tức thì**.

---

## 4. Ngự Kiếm Phi Hành (Tier 2–3) & Ngự Không (Tier 4+)

### Ngự Kiếm Phi Hành (Trúc Cơ → Kết Đan Đỉnh Phong)
- **Điều kiện:** Học và trang bị võ kỹ **`ngu_kiem_phi_hanh`** vào thanh kỹ năng, bấm `/tutien ngukiem` (hoặc ô chiêu) rồi **nhấn 2 lần `Space`**.
- **Tốc độ bay:** `0.12` · Độ cao triệu kiếm: `5.0m`.
- **Hiển thị vũ khí dưới chân:** Nếu ô **Hotbar 1** có kiếm (`*_SWORD` hoặc MMOItems loại `SWORD`, `GREATSWORD`, `KATANA`, `DAGGER`, `LONG_SWORD`, `THRUSTING_SWORD`), thanh kiếm đó sẽ bay dưới chân bạn thay cho phi kiếm 3D mặc định!

### Tiến Hóa Thành Ngự Không (Từ Nguyên Anh Kỳ — Tier 4+)
- Đạt **Nguyên Anh** trở lên, *Ngự Kiếm* tự động tiến hóa thành nội tại **Ngự Không** (không cần gắn vào thanh võ kỹ).
- Đạp không mà đi với tốc độ **`0.14`**, tiêu hao **`2.0 Thể Lực / giây`** (hoặc điểm tương ứng) và tung sóng uy áp bán kính `5.0m` dưới chân khi cất cánh.
