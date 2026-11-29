# 🎮 Cẩm Nang Khu Mỏ & Nông Trại Tái Tạo — UniRegen

← [Quay lại Trang chủ Wiki](Home.md) | [Lệnh & Quyền](Commands-and-Permissions.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)

---

## 1. Cơ Chế Khai Khoáng, Thu Hoạch & Minigame Audition

- **Thế giới hỗ trợ:** `spawn, world, farm_world, Island` (tự động xuyên cờ bảo vệ **WorldGuard**, cho phép người chơi đào/thu hoạch hợp lệ trong vùng an toàn).
- **Minigame Đào Quặng (Audition Anti-Nuker):** Khi đào quặng có tỉ lệ kích hoạt chuỗi **4 phím mũi tên (`W / A / S / D`)** trong **`7 giây`** — bấm đúng nhận quặng bình thường; bấm sai hoặc hết giờ mất lượt rơi và khối chuyển sang hồi `60s`.
- **Thu hoạch nông sản:** Hỗ trợ **Left-click** thu hoạch và tự trồng lại ngẫu nhiên.

### Tỉ Lệ Tái Tạo 8 Loại Quặng (Hồi sau `60s`)
| Loại Quặng | Tỉ Lệ Xuất Hiện | Thời Gian Hồi |
| :--- | :---: | :---: |
| `COAL_ORE` | **40%** | 60s |
| `IRON_ORE` | **25%** | 60s |
| `COPPER_ORE` | **15%** | 60s |
| `GOLD_ORE` | **10%** | 60s |
| `LAPIS_ORE` | **5%** | 60s |
| `REDSTONE_ORE` | **3%** | 60s |
| `DIAMOND_ORE` | **1.5%** | 60s |
| `EMERALD_ORE` | **0.5%** | 60s |
- Thưởng rơi thêm khi đào quặng: `2.0%` nhận `+100 Xu`, `0.2%` nhận `+1 Kim Cương`.

### Tỉ Lệ Trồng Lại 5 Loại Nông Sản
| Loại Cây | Tỉ Lệ Xuất Hiện | Kiểu Thu Hoạch |
| :--- | :---: | :--- |
| `WHEAT` | **30%** | Tức thì (left-click) |
| `CARROTS` | **25%** | Tức thì (left-click) |
| `POTATOES` | **25%** | Tức thì (left-click) |
| `BEETROOTS` | **15%** | Tức thì (left-click) |
| `NETHER_WART` | **5%** | Tức thì (left-click) |
- Thưởng rơi thêm khi thu hoạch: `1.0%` nhận `+50 Xu`.

---

## 2. Sự Kiện Khối Hiếm (`rare-events`)

- Mỗi lần khối tái tạo có **`0.5%`** cơ hội biến thành **Khối Hiếm Khổng Lồ** (`DIAMOND_BLOCK`, `EMERALD_BLOCK`, `ANCIENT_DEBRIS`, `HAY_BLOCK`...) cần **`1,000–5,000` nhát đập** trong vòng **`300s` (5 phút)**.
- Đua Top lượt đập (`competition-mode: top`): người đóng góp nhiều nhát nhất khi khối vỡ nhận **`10× DIAMOND_BLOCK`** (hoặc tới `3× NETHERITE_INGOT`) + thông báo toàn server!

---

## 3. 5 Vật Phẩm Hỗ Trợ Khai Khoáng

| ID | Tên Vật Phẩm | Vật Liệu | Công Dụng |
| :--- | :--- | :--- | :--- |
| `DWARF_MINER_POTION` | [Thuốc Thần Đào Mỏ] | `POTION` | Chuột phải để sử dụng: Nhận Haste II, x2 Quặng Drops và +50% Tỉ Lệ Quặng Hiếm (10 phút). |
| `ORE_REFINER_CORE` | [Lõi Tinh Luyện Quặng] | `NETHER_BRICK` | Chuột phải để kích hoạt: Tự động nung toàn bộ quặng thô trong túi và +20% sản lượng. |
| `ANCIENT_FOSSIL_GEM` | [Ngọc Hóa Thạch Cổ Đại] | `LAPIS_LAZULI` | Chuột phải để giải phóng: Nhận ngẫu nhiên 50,000 - 150,000 Xu và điểm kinh nghiệm khai khoáng. |
| `NHAM_THACH_ORE` | [Quặng Nham Thạch Cổ] | `RAW_IRON` | Khai thác từ Mạch Quặng Vực Thẳm. Nguyên liệu đúc Ma Giáp tại Thợ Rèn. |
| `MYTHIC_TITANIUM_ORE` | [Quặng Titanium Thần Thoại] | `NETHERITE_SCRAP` | Kim loại siêu cứng huyền thoại, chế tạo công cụ thợ mỏ tối thượng. |

---

## 4. Các Khu Vực Tái Tạo Đang Hoạt Động (`regions.yml`)

| Tên Vùng | World | Tọa Độ | Tổng Số Khối |
| :--- | :--- | :--- | ---: |
| `36` | spawn | (7,-49,-96) → (77,-29,-51) | 95 ô |
| `67` | spawn | (-103,-33,107) → (-8,11,220) | 1183 ô |
