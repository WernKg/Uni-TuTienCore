# 🎮 Cẩm Nang Động Phủ & Tông Môn — UniTuTien-AbodeSect

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Hệ Thống Động Phủ Tu Luyện (5 Cấp: `0 → 4`)

Mở qua `/tienphu` hoặc `/dongphu`. Động Phủ giúp tăng tốc Thổ Nạp, tích lũy Linh Khí thụ động mỗi phút, mở rương Kho Tàng riêng, thanh tẩy Đan Độc tại Linh Tuyền và trồng Linh Thảo.

| Cấp | Tên Động Phủ | Cảnh Giới Cần | Chi Phí Nâng | Rương Kho Tàng | Thổ Nạp Bonus | Tụ Linh Thụ Động | Trần Tụ Linh | Linh Tuyền | Dược Viên |
| :---: | :--- | :---: | ---: | :---: | :---: | ---: | ---: | :--- | :---: |
| Cấp 0 | Chưa Khai Mở | Tier 0 (Phàm Nhân) | 0 Xu | 0 hàng (0 ô) | +0% | +0/phút | 0 | Không | 0 ô |
| Cấp 1 | Động Phủ | Tier 2 (Trúc Cơ) | 10,000 Xu | 2 hàng (18 ô) | +15% | +0/phút | 5,000 | Không | 0 ô |
| Cấp 2 | Phúc Địa | Tier 3 (Kết Đan) | 50,000 Xu | 3 hàng (27 ô) | +30% | +5/phút | 10,000 | Có (-5 ĐĐ / +50 TL / +100 LK) | 3 ô |
| Cấp 3 | Động Thiên | Tier 4 (Nguyên Anh) | 200,000 Xu | 4 hàng (36 ô) | +50% | +15/phút | 15,000 | Có (-12 ĐĐ / +75 TL / +250 LK) | 6 ô |
| Cấp 4 | Tiểu Thế Giới | Tier 5 (Hóa Thần) | 1,000,000 Xu | 6 hàng (54 ô) | +100% | +40/phút | 25,000 | Có (-25 ĐĐ / +100 TL / +500 LK) | 12 ô |

- **Linh Tuyền Tẩy Đan Độc:** Thời gian hồi **`300 giây` (5 phút)** mỗi lần tắm suối. Mở khóa từ **Phúc Địa (Cấp 2)**.
- **Dược Viên & Phân Bón:** Dùng **`Đan Cặn Xỉ Tro`** (`item_dan_can`, nhận khi bạo lò Luyện Đan) để rút ngắn **`5 phút`** thời gian sinh trưởng!

### 4 Loại Hạt Giống Dược Viên
| ID | Tên Hạt Giống | Vật Liệu | Giá Mua | Thời Gian Chín | Thành Phẩm Thu Hoạch | ID Thành Phẩm |
| :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| `linh_thao` | Hạt Giống Linh Thảo | `WHEAT_SEEDS` | 500 Xu | 10 phút | Linh Thảo Thượng Phẩm | `herb_linh_thao` |
| `huyen_sam` | Hạt Giống Cửu Diệp Huyền Sâm | `BEETROOT_SEEDS` | 2,000 Xu | 25 phút | Cửu Diệp Huyền Sâm | `herb_huyen_sam` |
| `chu_qua` | Hạt Giống Xích Hỏa Chu Quả | `PUMPKIN_SEEDS` | 8,000 Xu | 60 phút | Xích Hỏa Chu Quả | `herb_chu_qua` |
| `long_huyet_thao` | Hạt Giống Long Huyết Thảo | `TORCHFLOWER_SEEDS` | 30,000 Xu | 120 phút | Chí Dương Long Huyết Thảo | `herb_long_huyet_thao` |

---

## 2. Hệ Thống Tông Môn Thế Lực (`/tongmon`, `/tm`)

- **Điều kiện Lập Tông Môn:** Đạt **Kết Đan (Tier 3)** và nộp **`100,000 Xu`**.
- **Đổi tên Tông Môn (`/tm rename`):** Phí **`50,000 Xu`**, hồi chiêu **`3600 giây` (1 giờ)**.
- **Luật đặt tên Tông Môn:** Dài `3–24` ký tự hiển thị; hỗ trợ dấu cách, tiếng Việt có dấu và mã màu `&` / RGB (`&#RRGGBB`, `#RRGGBB`); cấm chữ số, ký tự đặc biệt, định dạng `&l&o&n&m&k` và thẻ `<...>`.
- **3 Trận Doanh:** `CHINH_DAO` (Chính Đạo), `MA_DAO` (Ma Đạo), `TRUNG_LAP` (Trung Lập — mặc định).
- **Sĩ số tối đa:** `10 + (Cấp_Tông_Môn × 5)` (Cấp 1 = **15 thành viên**). Lời mời hết hạn sau `60s`.
- **Ngân Khố & Cống Hiến:** Đóng góp 1 Xu nhận **`0.1` Điểm Cống Hiến** (10 Xu = 1 ĐCH). Trong GUI: Chuột Trái góp nhanh `5,000 Xu`, Chuột Phải góp `50,000 Xu`.

### 2 Đại Trận Hộ Tông (`/tm buff`)
| ID | Tên Đại Trận | Chi Phí Ngân Khố | Thời Lượng | Hệ Số Gia Trì |
| :--- | :--- | ---: | :---: | :---: |
| `cultivation` | Tập Linh Đại Trận | 20,000 Ngân Khố | 120 phút | ×1.25 |
| `combat` | Chiến Ý Hộ Tông | 30,000 Ngân Khố | 120 phút | ×1.15 |

### Bảng 11 Chức Vị Tông Môn (Sắp Theo Quyền Lực)
| ID Chức Vị | Danh Xưng | Trọng Số | Quyền Hạn Quản Lý |
| :--- | :--- | :---: | :--- |
| `LAO_TO` | Lão Tổ | 10 | promote, invite, kick, treasury, buff |
| `TONG_CHU` | Tông Chủ | 9 | promote, invite, kick, treasury, buff |
| `THIEU_TONG_CHU` | Thiếu Tông Chủ | 8 | invite, kick |
| `DAI_TRUONG_LAO` | Đại Trưởng Lão | 7 | promote, invite, kick, treasury |
| `TRUONG_LAO` | Trưởng Lão | 6 | invite, kick, treasury |
| `THANH_TU` | Thánh Tử | 5 | invite |
| `THANH_NU` | Thánh Nữ | 5 | invite |
| `CHAP_SU` | Chấp Sự | 4 | invite |
| `NOI_MON` | Đệ Tử Nội Môn | 3 | Không có |
| `NGOAI_MON` | Đệ Tử Ngoại Môn | 2 | Không có |
| `TAP_DICH` | Đệ Tử Tạp Dịch | 1 | Không có |
