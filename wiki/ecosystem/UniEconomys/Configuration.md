# ⚙️ Cấu Hình — UniEconomys

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)


- **Thư mục dữ liệu trên server:** `plugins/UniEconomys/`
- **Lớp khởi chạy (`main`):** `com.unimc.unieconomys.UniEconomysPlugin`

## Các tệp cấu hình chính

- `config.yml`
- `messages.yml`

## Lưu ý tối ưu & vận hành

- Sao lưu thư mục dữ liệu trước khi chỉnh sửa cấu hình trên production.
- Hỗ trợ chuyển đổi `SQLITE` -> `MYSQL` (MariaDB 11 + HikariCP) trực tiếp trong `config.yml` khi lên cụm đa máy chủ.
