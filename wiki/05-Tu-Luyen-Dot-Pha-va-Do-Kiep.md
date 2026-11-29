# ⚡ 05. Thổ Nạp, Thử Luyện Tôi Thể & Độ Kiếp 3D

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Tĩnh Tọa Thổ Nạp (`/tutien thonap`)

Khi ngồi tĩnh tọa (mỗi chu kỳ **2 giây** tiêu hao **`1.0 Thể Lực`**; khi ngừng thổ nạp hồi **`1.0 Thể Lực / 2 giây`**):

```text
LinhKhíMỗi2s = 10.0 × (1 + (Tier - 1)×0.35 + (TiểuCảnh - 1)×0.03)
              × TốcCảnhGiới × TốcThểChất × (1 + BonusMMOCore/100) × BuffĐan(1.5x nếu có) × (1 + CôngPhápNộiTại/100) × (1 - GiảmThươngThế)
```

- **Chế độ hiển thị:** `/tutien thonap model` (tư thế ngồi thiền 3D ModelEngine) hoặc `/tutien thonap particle` (vòng xoáy âm dương + 3 vòng hào quang trận pháp + cổ tự).
- **Khoảng cách hiển thị hạt:** `14.0 block`.
- **Thú Tộc lưu ý:** Chỉ có thể thổ nạp đến **85%** Linh Khí; **15% cuối** phải Thôn Phệ quái hoặc dùng Linh Thạch/Đan.

---

## 2. Cơ Chế Đột Phá Theo Từng Giai Đoạn (`/tutien dotpha`)

### Giai Đoạn 1: Khai Mạch (Luyện Khí / Linh Thú — Tier 1)
- **Thời gian vận công:** **3.5 giây** (70 ticks), làm chậm để tụ khí.
- **Tỷ lệ thành công gốc:** **`60%`**.
- **Đan Dược hỗ trợ:** Nếu đã dùng đan từ trước hoặc mang **Tụ Khí Đan** / **Thông Mạch Đan** trong túi đồ (tự động tiêu thụ `1` viên), tỷ lệ tăng thêm **`+40%` → đạt `100%` thành công**!
- **Hậu quả thất bại:** Khí huyết nghịch lưu, mất **`30%` Linh Khí** hiện có.

### Giai Đoạn 2: Thử Luyện Tôi Thể (Trúc Cơ Tứ Hỏa / Đại Yêu Tứ Tinh — Tier 2)
- **Thời gian thử luyện:** **7 giây** (140 ticks) với vòng linh hỏa / tinh lôi 3D xoay quanh (`tutien_toi_the`).
- **Tỷ lệ thành công gốc:** **`45%`** (nguy cơ phản phệ **`55%`**).
- **Đan Dược hộ thể:** Mang **Trúc Cơ Đan** (Nhân/Ma) hoặc **Hóa Yêu Đan** (Thú Tộc) trong túi đồ sẽ tự động kích hoạt, nâng tỷ lệ lên **`100%`** và giảm tối đa sát thương tôi thể.
- **Hậu quả thất bại:** Nếu không qua được thử luyện, chân hỏa / tinh lôi bạo phát khiến tu sĩ **tử vong tại chỗ**!

### Giai Đoạn 3: Tiểu Cảnh Giới (Tier ≥ 3)
- Đột phá giữa `Sơ Kỳ → Trung Kỳ → Hậu Kỳ → Đỉnh Phong` có hiệu ứng xoáy linh khí + trận đồ dưới chân kéo dài **4 giây** (80 ticks), yêu cầu đứng yên và thông báo toàn server.

---

## 3. Thiên Kiếp Đại Cảnh Giới (Tier 3 Trở Lên)

Khi ở **Đỉnh Phong** của Đại Cảnh Giới từ Tier 2 trở lên (tức trùng kích lên **Kết Đan / Thiên Yêu** và các cảnh giới cao hơn), bạn phải vượt qua **Thiên Kiếp**:

| Thông số Thiên Kiếp | Giá trị thực tế |
| :--- | :--- |
| **Số đợt thiên kiếp (`waves`)** | `min(9, max(3, TierĐích - 1))` đợt (từ **3 đợt** ở Kết Đan đến **9 đợt** từ Tiên/Ma trở lên), cách nhau **3 giây / đợt** |
| **Số tia sét mỗi đợt** | Tier 1–3: **`1` tia** · Tier 4–6: **`2` tia** · Tier 7+: **`3` tia** (tối đa ~27 tia!) |
| **Loại Thiên Kiếp** | **Thiên Kiếp Lôi Đình** (mặc định) · **Tâm Ma Ảo Cảnh** tại các Tier chẵn từ 6 trở lên (`6, 8, 10, 12, 14, 16`: gây Mù/Chậm/Buồn nôn + Kiếp Vân nhuộm tím) |
| **Sát thương mỗi đợt** | `MaxHP × min(16%, 8% + TierĐích × 0.5%)` |
| **Giảm sát thương** | Đan hộ thể (Nguyên Anh Đan / Hóa Thần Đan / Độ Kiếp Đan): **`-50%`** · Phòng ngự bản thân: tối đa **`-40%`** (`def/(def+300)×0.5`) · Kháng Lôi Thể Chất |
| **Uy áp bật ra xung quanh** | Bán kính `14.0m`, làm chậm người đứng gần trong 4 giây |
| **Luật Trận Nhãn (QUAN TRỌNG)** | Phải giữ vị trí ngang trong bán kính **`6.0 block`** quanh tâm trận (bay lên xuống không sao). Bước ra ngoài lập tức bị phạt **`-30.0% MaxHP`**, **thất bại độ kiếp** và chịu **`-45 điểm` Thương Thế**! |
| **Hồi phục trước khi độ kiếp** | Nếu HP đang dưới `80%`, Đan Điền tự động hồi đầy `100% HP` trước khi sét đánh |

### 🌟 Thiên Địa Dị Tượng: Phá Đan Kết Anh
Khi trùng kích lên **Nguyên Anh (`nguyen_anh`)** hoặc **Yêu Vương (`yeu_vuong`)**:
- Mở màn bằng pha **Phá Đan (6 giây)** trước đợt sét đầu tiên và pha **Kết Anh (5 giây)** sau đợt sét cuối.
- Người chơi trong bán kính **`72.0m`** thấy trực tiếp cột dị tượng và đài sen; người ở xa hơn trong cùng thế giới sẽ thấy **vòm trời riêng hướng về phía tu sĩ**.
