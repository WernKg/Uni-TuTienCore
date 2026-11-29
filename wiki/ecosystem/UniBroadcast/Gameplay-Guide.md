# 🎮 Cẩm Nang Thông Báo & Mẹo Tu Tiên — UniBroadcast

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Thông Báo Tự Động Định Kỳ (`120 giây / lần`)

Mỗi **2 phút**, hệ thống tự động phát 1 trong **7 mẹo tu luyện & nhắc nhở quan trọng** sau trên kênh chat kèm âm thanh thông báo:

| Mã Mẹo | Nội Dung Hiển Thị |
| :--- | :--- |
| `discord` | \| Khai mở động phủ và quản lý tông môn \| \| tại Tiên Phủ (/tienphu) |
| `online_counter` | \| Khi tiến giai Nguyên Anh thì Ngự Kiếm \| \| sẽ tự động nâng cấp lên Ngự Không. |
| `na2` | \| Ngồi tĩnh tọa bằng [/tt thonap] và dùng \| \| /tt dotpha khi linh khí đã viên mãn. |
| `do_kiep_dung_yen` | \| Khi nghênh tiếp Thiên Kiếp hãy đứng yên trong \| \| tâm trận, rời đi sẽ bị phản phệ và thất bại |
| `ban_menh_hao_quang` | \| Đạt Nguyên Anh sẽ tự ngưng tụ Bản Mệnh \| \| Hào Quang tăng chỉ số. Ẩn hào quang sẽ \| \| tạm thu hồi chỉ số. |
| `uy_ap_thien_dia` | \| Võ kỹ Uy Áp Thiên Địa có thể trấn áp đối thủ \| \| phía trước, chênh từ 2 Đại Cảnh sẽ trực tiếp \| \| diệt sát đối thủ. |
| `thu_toc_thon_phe` | \| Tu sĩ Thú Tộc khi tiêu diệt quái và Boss sẽ \| \| tự động Thôn Phệ hấp thu trực tiếp Linh Khí. |

---

## 2. Thông Báo Boss Thế Giới (`event_boss`)

- **Hắc Long Cổ Đại (`dragon`):** `"Hắc Long Cổ Đại đã thức tỉnh tại Thung Lũng Tận Cùng. Phần thưởng: Ngọc Rồng Tối Thượng | 50.000 Linh Thạch"` — chỉ phát tại các thế giới `world, unidungeons_world`.
- **Chặn & Chuẩn Hóa `/bc`:** Tự động thay thế lệnh `/bc`, `/broadcast`, `/ebc`, `/ebroadcast` của Essentials/ChatManager theo giao diện `[Thông Báo] | ...` của server.
