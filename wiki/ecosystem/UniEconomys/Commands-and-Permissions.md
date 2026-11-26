# ⌨️ Lệnh & Quyền Hạn — UniEconomys

← [Quay lại Trang chủ Wiki](Home.md) | [📚 Cổng Wiki 49 Plugin](https://github.com/WernKg/Uni-TuTienCore/blob/main/wiki/Plugins-Wiki-Index.md)


## Danh Sách Lệnh

| Lệnh | Bí danh (Aliases) | Cú pháp (Usage) | Quyền yêu cầu | Mô tả |
| :--- | :--- | :--- | :--- | :--- |
| `/unieconomys` | `/ue`, `/economys`, `/unieconomy` | `/unieconomys help` | `unieconomys.use` | Lệnh chính của hệ thống kinh tế UniEconomys |
| `/pay` | `/chuyenkhoan`, `/ck`, `/payxu` | `/pay <người chơi> <số tiền>` | `unieconomys.pay` | Chuyển tiền cho người chơi khác |
| `/balance` | `/bal`, `/xemxu`, `/sodu`, `/me` | `/balance [người chơi]` | `unieconomys.balance` | Xem số dư tài khoản của bạn hoặc người khác |
| `/baltop` | `/topxu`, `/toptien` | `/baltop` | `unieconomys.top` | Xem bảng xếp hạng những người giàu nhất server |

## Danh Sách Quyền Hạn (Permissions)

| Permission Node | Mặc định | Mô tả |
| :--- | :---: | :--- |
| `unieconomys.use` | `True` | Cho phép xem bảng trợ giúp cơ bản |
| `unieconomys.balance` | `True` | Cho phép xem số dư của bản thân |
| `unieconomys.balance.others` | `True` | Cho phép xem số dư của người khác |
| `unieconomys.pay` | `True` | Cho phép chuyển tiền cho người chơi khác |
| `unieconomys.top` | `True` | Cho phép xem bảng xếp hạng đại gia |
| `unieconomys.withdraw` | `True` | Cho phép rút tiền thành Ngân Phiếu cầm tay |
| `unieconomys.admin` | `op` | Toàn quyền quản trị viên UniEconomys |
