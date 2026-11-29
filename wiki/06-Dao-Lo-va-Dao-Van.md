# ☯️ 06. 9 Đạo Lộ, Dung Hợp Đại Đạo & 8 Cổ Tự Đạo Văn

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. 6 Đạo Lộ Cơ Bản (`/tutien daolo`)

| ID | Tên Đạo Lộ | Danh Xưng | Công Kích | Bạo Kích | Phòng Ngự | Tốc Độ | Thế Công Pháp | Hiệu Ứng Đặc Biệt |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| `kiem_dao` | Kiếm Đạo | Kiếm Tu | ×1.25 | ×1.3 | ×1.0 | ×1.05 | Kiếm Ý Thấu Cốt | Tăng 25% sát thương khi dùng kiếm. |
| `huyet_dao` | Huyết Đạo | Huyết Tu | ×1.2 | ×1.15 | ×1.1 | ×1.02 | Khí Huyết Hóa Thần | Tăng mạnh hồi phục và sinh mệnh lực. |
| `hu_khong_dao` | Hư Không Đạo | Hư Không Tu | ×1.15 | ×1.25 | ×1.05 | ×1.2 | Bộ Bộ Sinh Liên | Xuyên thấu 20% phòng ngự của đối thủ. |
| `tich_diet_dao` | Tịch Diệt Đạo | Tịch Diệt Tu | ×1.35 | ×1.2 | ×0.9 | ×1.0 | Vạn Vật Tiêu Điều | Rút cạn linh lực đối thủ khi giao tranh. |
| `loi_dao` | Lôi Đạo | Lôi Tu | ×1.3 | ×1.4 | ×1.0 | ×1.1 | Cửu Thiên Thần Lôi | Tỷ lệ làm tê liệt mục tiêu trong 2s. |
| `thoi_dao` | Thời Đạo | Thời Tu | ×1.15 | ×1.2 | ×1.15 | ×1.15 | Thời Không Ngưng Đọng | Giảm 25% thời gian hồi chiêu võ kỹ. |

---

## 2. 3 Đạo Lộ Dung Hợp (Song Tu Hợp Đạo)

Khi bạn lĩnh ngộ **2 Đạo Lộ gốc tương thích đạt Tiểu Thành (50%)**, có thể tiến hành Dung Hợp thành Đại Đạo cấp cao hơn, mở khóa toàn bộ công pháp của cả 2 Đạo gốc lẫn Đạo Dung Hợp:

| ID | Đạo Dung Hợp | Danh Xưng | 2 Đạo Gốc Yêu Cầu | Công Kích | Bạo Kích | Phòng Ngự | Tốc Độ | Thế Công Pháp | Hiệu Ứng Đặc Biệt |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| `huyet_kiem_dao` | Huyết Kiếm Đạo | Huyết Kiếm Tu | Kiếm Đạo + Huyết Đạo | ×1.55 | ×1.5 | ×1.15 | ×1.1 | Tu La Kiếm Vực | Gây xuất huyết và hồi 8% máu đòn đánh. |
| `hu_diet_dao` | Hư Diệt Đạo | Hư Diệt Tu | Hư Không Đạo + Tịch Diệt Đạo | ×1.6 | ×1.45 | ×1.1 | ×1.25 | Hư Không Tịch Diệt | Xuyên 50% giáp và né 15% sát thương. |
| `loi_kiem_dao` | Lôi Kiếm Đạo | Lôi Kiếm Tu | Kiếm Đạo + Lôi Đạo | ×1.65 | ×1.7 | ×1.05 | ×1.2 | Lôi Quang Trảm Thiên | Kiếm khí kèm sét lan 3 mục tiêu gần. |

### Quy Tắc Pháp Bảo MMOItems Yêu Cầu Đạo Lộ (3 Trạng Thái)
- **Đủ Đạo (`100%`):** Đang tu Đạo Lộ đúng yêu cầu (hoặc sở hữu Đạo Dung Hợp chứa đạo đó) → phát huy **100% uy lực**.
- **Bán Phần (`70%`):** Cầm pháp bảo đòi hỏi **Đạo Dung Hợp** nhưng bạn mới có **1/2 Đạo gốc** → vẫn dùng được nhưng chỉ số & sát thương kỹ năng MMOItems giảm còn **`70%`** (có dòng nhắc nhở trên ActionBar).
- **Khóa (`0%`):** Không có Đạo Lộ phù hợp → không thể kích hoạt uy lực trang bị.

---

## 3. 8 Cổ Tự Đạo Văn (`/tutien daovan`)

- **Tỷ lệ rơi Đạo Văn Cổ Giản:** Hạ gục Boss **`35%`** · Hạ gục quái thường **`1.5%`**.
- Cấp tối đa của mỗi Cổ Tự là **Cấp 5** (mỗi cấp tăng thêm **`+50%`** chỉ số gốc, tức Cấp 5 mạnh gấp **3.0x** Cấp 1).

| ID | Chữ | Tên Cổ Tự | Bậc | Chỉ Số | Cấp 1 | Cấp 5 | Mô tả |
| :--- | :---: | :--- | :---: | :---: | ---: | ---: | :--- |
| `kiem` | 剑 | Kiếm Văn | Tier 1 | ATK | +8 | +24 | Cổ phù ngưng tụ kiếm ý sắc bén, gia tăng sức công phá mỗi chiêu thức. |
| `huyet` | 血 | Huyết Văn | Tier 1 | HP | +40 | +120 | Cổ phù sôi sục khí huyết sinh linh, bồi đắp sinh mệnh lực vững bền. |
| `toc` | 速 | Tốc Văn | Tier 1 | SPEED | +0.02 | +0.06 | Cổ phù lưu chuyển thần tốc tựa gió, khiến thân pháp thêm phần linh hoạt. |
| `loi` | 雷 | Lôi Văn | Tier 2 | ATK | +14 | +42 | Cổ phù ẩn chứa uy lực lôi đình, cường hóa sát thương bộc phát. |
| `hu` | 虚 | Hư Văn | Tier 2 | DEF | +15 | +45 | Cổ phù làm méo mó không gian quanh, hóa giải một phần công kích địch. |
| `tich` | 寂 | Tịch Văn | Tier 2 | ATK | +18 | +54 | Cổ phù mang khí tức vạn vật tịch diệt, đánh thẳng vào sinh cơ đối thủ. |
| `khong` | 空 | Không Văn | Tier 3 | SPEED | +0.03 | +0.09 | Cổ phù đại diện trật tự không gian, rút ngắn khoảng cách trong nháy mắt. |
| `thoi` | 时 | Thời Văn | Tier 3 | DEF | +25 | +75 | Cổ phù chi phối dòng chảy thời gian, làm chậm đòn đánh trước khi chạm thân. |

### Chi Phí Nâng Cấp Cổ Tự (Cấp 1 → Cấp 5)
| Cấp độ | Hệ số sức mạnh | Chi phí Xu | Nguyên liệu |
| :--- | :---: | ---: | :--- |
| Cấp 1 → Cấp 2 | +150% giá trị gốc | 10,000 Xu | 5× Toái Phiến Linh Thạch (`AMETHYST_SHARD`) |
| Cấp 2 → Cấp 3 | +200% giá trị gốc | 25,000 Xu | 10× Toái Phiến Linh Thạch (`AMETHYST_SHARD`) |
| Cấp 3 → Cấp 4 | +250% giá trị gốc | 50,000 Xu | 3× Mảnh Vỡ Hư Không (`ECHO_SHARD`) |
| Cấp 4 → Cấp 5 | +300% giá trị gốc | 100,000 Xu | 1× Thiên Địa Tinh Hoa (`NETHER_STAR`) |

---

## 4. 3 Ma Trận Cộng Hưởng Đạo Văn

Khi khảm đủ bộ Cổ Tự yêu cầu vào Bảng Phù Văn cùng lúc, Ma Trận Cộng Hưởng tự động kích hoạt:

| ID | Tên Ma Trận | Cổ Tự Yêu Cầu | Tên Hiệu Ứng | Nhân Sát Thương | Hút Máu | Giảm Sát Thương | Mô tả |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `loi_kiem_thiam_dien` | Lôi Kiếm Thiểm Điện | Kiếm Văn + Tốc Văn + Lôi Văn | Lôi Kiếm Trảm Kích | ×1.35 | 0.0% | 5% | Tăng 35% sát thương khi đủ [Kiếm·Tốc·Lôi]. |
| `thon_phe_sinh_menh` | Thôn Phệ Sinh Mệnh | Huyết Văn + Hư Văn + Tịch Văn | Khí Huyết Hấp Thu | ×1.25 | 12.0% | 8% | Hút 12% máu, xuyên giáp [Huyết·Hư·Tịch]. |
| `thoi_khong_ngung_dong` | Thời Không Chi Vực | Không Văn + Thời Văn | Hư Không Thuấn Bộ | ×1.1 | 0.0% | 15% | Giảm 15% sát thương, +40% tốc độ. |
