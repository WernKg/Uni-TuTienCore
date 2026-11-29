# 🌱 01. Hướng Dẫn Tân Thủ Từ A–Z

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

Trang này hướng dẫn người chơi mới từng bước từ lúc vừa đặt chân vào **Thánh Linh Tiên Vực** cho tới khi đạt cảnh giới cao.

---

## Bước 1: Thức Tỉnh Bản Nguyên (Bắt Buộc Khi Vào Lần Đầu)

Ngay khi vào server, nếu bạn chưa hoàn tất thức tỉnh, lệnh `/tutien` sẽ tự động mở giao diện **Thái Hư Khởi Nguyên · Thức Tỉnh**:

1. **Thức Tỉnh Chủng Tộc (Ô 20)**: Hệ thống quay ngẫu nhiên 1 trong **13 Chủng Tộc** (`50%` Sơ Cấp, `25%` Hiếm, `25%` Bất Hủ).
   - Nếu trúng **Nhân / Ma / Thiên Nhân / Hỗn Độn / U Minh / Tinh Linh / Tiên / Thánh Linh**: khởi đầu ở **Luyện Khí Tầng 1**.
   - Nếu trúng **Thú Tộc** (Long, Phượng, Kim Ô, Côn Bằng, Kỳ Lân): khởi đầu ở **Linh Thú Giai 1** và có đặc quyền **Thôn Phệ Khí Huyết** khi hạ gục quái/Boss.
2. **Thức Tỉnh Thể Chất (Ô 24)**: Hệ thống quay ngẫu nhiên 1 trong **18 Thể Chất** (`70%` Phàm/Linh/Kiếm/Huyết/Bá/Lôi Đình/Hư Không, `25%` Thần Thoại Tier 3, `5%` Hỗn Độn Thể Tier 4).
3. **Bước Vào Tiên Đồ (Ô 31)**: Sau khi mở khóa cả Chủng Tộc và Thể Chất, bấm nút này để nhận bộ khởi đầu mặc định:
   - Đạo Lộ khởi đầu: **Kiếm Đạo** (có thể đổi tại `/tutien daolo`).
   - Võ kỹ khởi đầu: **Kiếm Khí Quyết** (đã học & trang bị sẵn vào ô 1).
   - Đạo văn khởi đầu: **Kiếm Văn** Cấp 1 (đã khảm sẵn).

---

## Bước 2: Xem Trắc Thí Ngộ Tính

Khoảng **4 giây (80 ticks)** sau khi vào server, hệ thống tự động quay chỉ số **Ngộ Tính gốc (1–100)** và hiển thị Title thông báo tư chất của bạn (từ *Phàm Tư* đến *Tiên Thiên Đạo Thai*).
- Nếu đạt từ **85 điểm** trở lên (*Yêu Nghiệt* hoặc *Tiên Thiên Đạo Thai*), toàn server sẽ nhận được thông báo Thiên Địa Dị Tượng.
- Dùng **`/tutien ngotinh`** bất kỳ lúc nào để xem Ngộ Tính gốc, Ngộ Tính hiệu dụng và các mốc đã bồi dưỡng.

---

## Bước 3: Nhận Quà Tân Thủ & Bám Nhiệm Vụ

| Việc cần làm | Lệnh | Quyền lợi nhận được |
| :--- | :--- | :--- |
| Điểm danh **7 Ngày Đăng Nhập** | `/welfare login` | Ngày 1 nhận ngay **10,000 Xu**, **5 Ngọc**, `starter_bundle` (1 kiếm + 1 giáp + 50k Xu + 3 vé Gacha) và **1 Trứng Phàm Thú** |
| Mở **Hộp Quà Tân Thủ** | Chuột phải hộp trong túi | Chọn vũ khí khởi đầu theo Đạo Lộ & nhận gói quà nhập môn (`Shift + Chuột phải` mở cả stack) |
| Mở **Nhiệm Vụ Chính (Chương 1)** | `/uap` | Gặp **Chấp Sự Windylose** & **Hoa Thánh Aurellian** tại Spawn để làm 4 nhiệm vụ Chương 1 (Online, Đào mỏ, Câu cá, AFK) |
| Bật **Dẫn Đường 3D** | `/gps` | Tân thủ vào lần đầu được tự động dẫn đường bằng mũi tên 3D tới **Khu Mỏ Tinh Thạch** |
| **Quay Gacha miễn phí** | `/gacha` | Mỗi ngày có ít nhất **1 lượt quay miễn phí** tại Thái Cổ Tầm Bảo Đài |
| Treo máy **Phúc Địa Bế Quan** | Đến khu AFK ở `thuonggioi` | Mỗi **10 phút (600s)** nhận **5,000 Xu + 500 Tu Vi + 1 Khóa Tiên Duyên** và cơ hội rơi đan dược |

---

## Bước 4: Tu Luyện & Đột Phá Nhanh

1. **Tĩnh Tọa Thổ Nạp (`/tutien thonap`)**:
   - Tu sĩ ngồi xếp bằng lơ lửng, hấp thụ Linh Khí mỗi **2 giây** (tiêu hao `1 Thể Lực / 2 giây`; khi dừng ngồi sẽ tự hồi `1 Thể Lực / 2 giây`).
   - Có 2 chế độ hiển thị: `/tutien thonap model` (3D ModelEngine) hoặc `/tutien thonap particle` (vòng trận pháp hạt thuần túy).
   - **Lưu ý cực quan trọng cho Thú Tộc**: Thổ nạp chỉ đưa Linh Khí lên tối đa **85%**! **15% cuối** bạn bắt buộc phải đi săn quái/Boss để **Thôn Phệ Khí Huyết** (hoặc dùng Linh Thạch / Đan Dược).
2. **Chuẩn bị Đan Dược khi Đột Phá**:
   - **Luyện Khí / Linh Thú (Tier 1)**: Tỷ lệ đột phá chay là `60%` (thất bại mất `30%` Linh Khí). Nên dùng **Tụ Khí Đan** (`+20%`) hoặc **Thông Mạch Đan** (`+25%` / tự tiêu thụ `40%` từ túi để lên `100%`).
   - **Trúc Cơ / Đại Yêu (Tier 2)**: Thử Luyện Tôi Thể kéo dài **7 giây**, tỷ lệ chay chỉ `45%` — nếu thất bại sẽ **chết tại chỗ**! Hãy chuẩn bị **Trúc Cơ Đan** (Nhân/Ma) hoặc **Hóa Yêu Đan** (Thú Tộc) trong túi đồ trước khi bấm `/tutien dotpha` để đạt **100% thành công**.
   - **Từ Kết Đan (Tier 3+) trở lên**: Kích hoạt **Thiên Kiếp** (3–9 đợt sét hoặc Tâm Ma). Hãy đứng yên trong bán kính **6 block** quanh tâm trận, mang theo **Nguyên Anh Đan / Hóa Thần Đan / Cửu Chuyển Độ Kiếp Đan** để giảm **50% sát thương lôi kiếp**.

---

## Bước 5: Lộ Trình Các Cột Mốc Vàng

| Cảnh giới | Hệ thống mới mở khóa | Nên làm gì ngay? |
| :--- | :--- | :--- |
| **Luyện Khí** (Tier 1) | Khai mạch, Ngộ Đạo Hoàng Phẩm | Chọn Đạo Lộ chính (`/tt daolo`), làm Chương 1 `/uap`, đào mỏ & câu cá kiếm Xu |
| **Trúc Cơ** (Tier 2) | **Động Phủ** (`/dp`), **Ngự Kiếm Phi Hành**, Đạo Văn Huyền Phẩm | Khai mở Động Phủ (`10,000 Xu`, `+15%` Thổ Nạp), học *Ngự Kiếm Phi Hành* để bay bằng `2 × Space` |
| **Kết Đan** (Tier 3) | **Tông Môn** (`/tm`), **Phúc Địa** (`/dp`), Thần Hồn Linh Cảnh | Lập Tông Môn (`100,000 Xu`) hoặc gia nhập Tông Môn để hưởng **Đại Trận +25% tu luyện / +15% sát thương** |
| **Nguyên Anh** (Tier 4) | **Ngự Không** (bay không cần kiếm), **Bản Mệnh Hào Quang**, **Dị Tượng Kết Anh** | Hào Quang tự động khảm vào ô khóa của `/augments` cộng thẳng HP/Mana/Công/Thủ |
| **Đại Thừa / Thánh Thú** (Tier 8) | **Tẩy Luyện Huyết Mạch** (`/tt tayluyen`), **Tiên Nhân Hào Quang** | Hoàn thành đủ **7 điều kiện** để thức tỉnh Huyết Mạch và phi thăng Tier 9–16 |

---

## Bước 6: Tối Ưu FPS & Lưu Ý Hiển Thị

- Khi đi Boss Thế Giới hoặc ở khu vực đông tu sĩ, gõ **`/tutien hieuung minhtoi`** (chỉ hiện hiệu ứng của bản thân) hoặc **`/tutien hieuung tat`** (tắt toàn bộ Hào Quang & hạt) để giữ FPS mượt mà. **Tắt hiệu ứng không làm mất chỉ số!**
- Chức năng thân người 3D (`LIMB` mode) khi Thổ Nạp, Ngự Kiếm, Độ Kiếp dùng shader lõi của ModelEngine. Nếu bạn cài **shader pack ngoài như Iris hoặc OptiFine**, Minecraft có thể chỉ hiển thị phần đầu nhân vật — hãy tắt shader pack ngoài hoặc chuyển sang Resource Pack mặc định của server để thấy trọn vẹn tư thế tu luyện 3D.
