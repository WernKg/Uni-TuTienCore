# 🏠 Trang Chủ Wiki — UniTuTien-Core (Thánh Linh Tiên Vực)

> **Plugin:** `UniTuTien-Core` | **Phiên bản:** `1.0.0` | **Nền tảng:** Paper `26.2+` / Java `25` | **Chủ quản:** `WernKg`

Chào mừng đạo hữu đến với **Bách Khoa Toàn Thư Máy Chủ Thánh Linh Tiên Vực**. Toàn bộ thông số cảnh giới, tỉ lệ quay chủng tộc/thể chất, công thức chiến lực, kỹ năng, đan phương, nhiệm vụ và tính năng phụ trợ dưới đây được trích xuất trực tiếp từ cấu hình đang chạy trên server.

---

## 🗺️ Sơ Đồ Hành Trình Tu Tiên

```mermaid
flowchart LR
    A["Vào Server<br/>Thức Tỉnh Bản Nguyên"] --> B["Roll Chủng Tộc (13)<br/>Roll Thể Chất (18)<br/>Trắc Thí Ngộ Tính (1-100)"]
    B --> C["Tier 1: Luyện Khí (15 tầng)<br/>hoặc Linh Thú (10 giai)"]
    C --> D["Tier 2: Trúc Cơ Tứ Hỏa<br/>hoặc Đại Yêu Tứ Tinh<br/>(Thử Luyện Tôi Thể 7s)"]
    D --> E["Tier 3: Kết Đan / Thiên Yêu<br/>Lập Tông Môn · Thiên Kiếp"]
    E --> F["Tier 4: Nguyên Anh / Yêu Vương<br/>Dị Tượng Kết Anh · Hào Quang · Ngự Không"]
    F --> G["Tier 5-8: Hóa Thần → Đại Thừa<br/>(hoặc Yêu Hoàng → Thánh Thú)"]
    G --> H["Tẩy Luyện Huyết Mạch (14)<br/>Yêu cầu Tier 8 + 7 điều kiện"]
    H --> I["Tier 9-16: Tiên Đạo / Ma Đạo<br/>hoặc 5 Nhánh Thần Thú"]
```

---

## 💰 3 Loại Tiền Tệ Trên Server

| Tiền tệ | Tên gọi | Plugin quản lý | Công dụng chính |
| :--- | :--- | :--- | :--- |
| **Xu / Linh Thạch** | Linh Tệ (Vault) | `EssentialsX` / `Vault` | Giao dịch Shop Tiền (`/storemoney`), Lập/Nâng Động Phủ & Tông Môn, Mở Lò Đan, Tẩy Luyện, Đổi Nhiệm Vụ |
| **Ngọc / Thánh Tinh** | Điểm Ngọc | `PlayerPoints` | Giao dịch Shop Ngọc (`/storepoints`), Mở ô Lồng Ấp Linh Thú (`/spirits`), Mua Phúc Lợi & Gói VIP |
| **Phách Châu (`⛁`)** | Tiền tệ độc lập | `UniEconomys` | Giao dịch riêng bằng `/pay`, rút thành **Lệnh Bài Phách Châu** (`/ue withdraw`) để giao dịch vật lý |

---

## ⌨️ Phím Tắt & Thao Tác Quan Trọng Nhất

| Thao tác | Chức năng | Ghi chú |
| :--- | :--- | :--- |
| **`Shift + F`** | Bật / Tắt **Chế Độ Xuất Chiêu** | Khi bật, bấm phím **`1–9`** để thi triển 9 ô Võ Kỹ; bấm **`F`** bình thường vẫn đổi tay trái như Semi-Survival |
| **`2 × Space`** | Kích hoạt **Ngự Kiếm** (Tier 2–3) / **Ngự Không** (Tier 4+) | Cần trang bị võ kỹ *Ngự Kiếm Phi Hành* khi ở Tier 2–3; từ Nguyên Anh trở lên tự dùng nội tại Ngự Không |
| **`Shift`** *(khi Ngộ Đạo)* | **Thu Công An Toàn** | Dừng phiên Ngộ Đạo chủ động, giữ lại **75%** tiến độ phiên vừa tích lũy |
| **`F`** *(khi gặp Tâm Ma)* | **Phá Giải Tâm Ma** | Phải bấm trong **3 giây** khi cảnh báo Tâm Ma xuất hiện; thành công được thưởng ngay **+5 chu kỳ** |
| **`/tutien`** (`/tt`, `/tuvi`) | Mở Menu Tu Tiên Trung Tâm | Giao diện chính truy cập mọi phân hệ |

---

## 📚 Mục Lục Chi Tiết 14 Chương Wiki

### Cốt Lõi Tu Luyện
1. [🌱 **01. Hướng Dẫn Tân Thủ (A-Z)**](01-Huong-Dan-Tan-Thu.md) — Lộ trình ngày đầu, nhận quà, treo máy & mẹo tối ưu FPS.
2. [⛰️ **02. Hệ Thống 78 Cảnh Giới & Chiến Lực**](02-He-Thong-Canh-Gioi.md) — Đầy đủ 78 cảnh giới (Tiên / Ma / 5 nhánh Thú Tộc), công thức Linh Khí & Chiến Lực.
3. [🧬 **03. 13 Chủng Tộc & 14 Huyết Mạch**](03-Chung-Toc-va-Huyet-Mach.md) — Tỉ lệ roll tộc, cơ chế Thôn Phệ Thú Tộc, 7 điều kiện Tẩy Luyện & 5 bậc Thuần Khiết.
4. [💪 **04. 18 Thể Chất & Cây Tiến Hóa**](04-The-Chat-va-Tien-Hoa.md) — Tỉ lệ quay thể chất, chỉ số từng thể chất, đường tiến hóa & class MMOCore.
5. [⚡ **05. Thổ Nạp, Tôi Thể & Độ Kiếp 3D**](05-Tu-Luyen-Dot-Pha-va-Do-Kiep.md) — Công thức Thổ Nạp, Thử Luyện Trúc Cơ, Lôi Kiếp/Tâm Ma & Phá Đan Kết Anh.

### Chiến Đấu, Đạo Pháp & Nghề Nghiệp
6. [☯️ **06. 9 Đạo Lộ & 8 Đạo Văn**](06-Dao-Lo-va-Dao-Van.md) — 6 Đạo cơ bản, 3 Đạo dung hợp, luật pháp bảo 70%/100%, 8 Cổ Tự & 3 Ma Trận.
7. [⚔️ **07. 76 Công Pháp, Võ Kỹ, Ngộ Tính & Ngộ Đạo**](07-Cong-Phap-Vo-Ky-va-Ngo-Dao.md) — Bảng đầy đủ toàn bộ 76 chiêu, công thức Ngộ Tính (1–100) & Ngộ Đạo.
8. [⚗️ **08. Luyện Đan, Thần Hồn, Luyện Khí & Yêu Thú**](08-Luyen-Dan-Than-Hon-va-Luyen-Khi.md) — 5 Lò Đan, 7 Đan Phương, 10 Cấp Đan Sư, 5 Cảnh Thần Hồn & 5 Phẩm Đan.
9. [✨ **09. Bản Mệnh Hào Quang, Thần Thức, Uy Áp & Phi Hành**](09-Hao-Quang-Than-Thuc-Uy-Ap-Phi-Hanh.md) — Chỉ số Hào Quang Tier 4–16, Quét Thần Thức/Ẩn Khí, Uy Áp Diệt Sát & Bay.
10. [🩹 **10. Thương Thế, Trị Liệu & 15 Vật Phẩm Tu Tiên**](10-Thuong-The-va-Vat-Pham.md) — 5 bậc Thương Thế, Y Sư/Đan Dược/Song Tu trị liệu & 15 vật phẩm lõi.

### Tra Cứu Kỹ Thuật & Hệ Sinh Thái
- [⌨️ **Lệnh & Quyền Hạn**](Commands-and-Permissions.md) — Toàn bộ nhánh `/tutien`, `/ttadmin` và permissions.
- [⚙️ **Cấu Hình & Vận Hành**](Configuration.md) — 20 tệp `.yml`, cấu hình hiệu năng và chế độ ModelEngine.
- [🔌 **Placeholders & Tích Hợp**](Placeholders-and-Hooks.md) — Toàn bộ 95+ PlaceholderAPI `%unitutien_*%` và các plugin liên kết.
- [📚 **Cổng Wiki Tổng Hợp 49 Plugin**](Plugins-Wiki-Index.md) — Tra cứu nhanh 19 plugin custom và 30 plugin bên thứ 3.
