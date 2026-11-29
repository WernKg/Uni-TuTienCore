# 🎮 Cẩm Nang Bế Quan — UniTuTien-AFKZone

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Vị Trí & Chu Kỳ Bế Quan

- **Thế giới:** `thuonggioi`
- **Tọa độ vùng Phúc Địa:** `(49, -22, -24)` → `(59, -10, -30)`
- **Chu kỳ bế quan:** **`600 giây` (10 phút / vòng)**. Khi bước vào vùng, BossBar & ActionBar đếm ngược tự động chạy; chỉ cần đứng trong vùng hết chu kỳ là nhận thưởng.

---

## 2. Phần Thưởng Cố Định Mỗi Chu Kỳ (`600s`)

Mỗi khi hoàn tất 1 chu kỳ Bế Quan, tu sĩ chắc chắn nhận được cả 3 phần thưởng sau:
1. **`5,000 Xu`** (Linh Thạch Vault)
2. **`+500 Tu Vi`** (Linh Khí tu luyện)
3. **`1× Khóa Tiên Duyên`** (Chìa rương AFK Crate)

---

## 3. Bảng 5 Vật Phẩm Rơi Ngẫu Nhiên (`chance-rewards`)

Ngoài phần thưởng cố định, mỗi chu kỳ có cơ hội roll thêm các kỳ trân sau:

| ID | Tên Vật Phẩm | Vật Liệu & CMD | Độ Hiếm | Tỉ Lệ Rơi | Công Dụng Thực Tế |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `BE_QUAN_PHU_LENH` | Bế Quan Phù Lệnh | `PAPER` (`CMD:10588`) | Bí Bảo | **35.0%** | Phù lục tiên gia giúp tụ nạp thiên địa linh khí: • Tăng tốc độ bế quan ngộ đạo gấp đôi (x2). • Thời gian hiệu lực: 30 Phút.  ᚥ Chuột phải để sử dụng phù lệnh |
| `TU_KHI_DAN` | Tụ Khí Đan | `PAPER` (`CMD:10107`) | Bí Bảo | **50.0%** | Đan dược ngưng tụ linh khí thuần khiết của trời đất: • Bổ sung trực tiếp +300 Điểm Tu Vi • Không lưu lại tạp chất đan độc  ᚥ Chuột phải để nuốt đan dược |
| `LINH_THACH_THUONG_PHAM` | Thượng Phẩm Linh Thạch | `PAPER` (`CMD:10322`) | Bí Bảo | **25.0%** | Linh thạch ẩn chứa tinh hoa mạch khoáng linh mạch: • Giải phong thu về 20,000 - 50,000 Linh Thạch  ᚥ Chuột phải để hấp thụ linh thạch |
| `DA_QUANG_MINH_CHAU` | Dạ Quang Minh Châu | `PAPER` (`CMD:10111`) | Bí Bảo | **15.0%** | Bảo châu phát quang nơi đáy biển sâu u tịch: • Thân Pháp Thần Tốc II trong 5 Phút • Khinh Công Bạt Trụ II trong 5 Phút  ᚥ Chuột phải để kích hoạt bảo châu |
| `HOAN_MENH_TINH_THACH` | Mảnh Tinh Thạch Hoán Mệnh | `CLOCK` (`CMD:10309`) | Bí Bảo | **5.0%** | Mảnh vỡ tinh hoa từ Thái Cổ Hoán Mệnh Đài: • Gia tốc ngay lập tức +5 Phút tiến trình bế quan • Nguyên liệu quan trọng đúc Thiên Mệnh Đổi Hồn Phù  ᚥ Chuột phải để dẫn động tinh thạch |

> **Lưu ý về Bế Quan Phù Lệnh (`BE_QUAN_PHU_LENH`):** Khi chuột phải kích hoạt sẽ **tăng tốc độ bế quan gấp đôi (`x2` tiến độ thời gian)** trong **30 phút (1,800 giây)** và hiển thị tag `[x2 Bế Quan]`.
