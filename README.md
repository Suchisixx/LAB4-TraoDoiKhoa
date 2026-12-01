# LAB 4 - TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

- **Họ và tên:** Vũ Bá Lực
- **MSSV:** 1150080104
- **Lớp:** 11-ĐH-THMT
- **Học phần:** An toàn và Bảo mật thông tin

---

## 1. Cấu trúc thư mục

- `pom.xml`: Cấu hình Maven (JDK 17, Oracle JDBC `ojdbc11`, lớp chính `week_04.frm_Menu`).
- `03_ORACLE/`:
  - `01_Tao_User_Oracle.sql`: Tạo tài khoản `lab4_user` trong Oracle PDB `FREEPDB1`.
  - `02_Tao_Bang_Oracle.sql`: Tạo bảng `EventHistory` trong schema `lab4_user`.
  - `03_Kiem_Tra_Oracle.sql`: Kiểm tra danh sách sự kiện và tổng số bản ghi trong `EventHistory`.
- `src/main/java/week_04/`:
  - Dùng chung & CSDL: `CryptoUtil.java`, `LocalExchange.java`, `FileTextIO.java`, `DbConfig.java`, `HistoryDao.java`.
  - Giao thức Socket & CLI/Worker: `SocketProtocol.java`, `socket_Server.java`, `socket_Client.java`, `ServerWorker.java`.
  - Giao diện Swing: `frm_Menu.java`, `frm_KetNoiSQL.java`, `frm_LichSu.java`, `frm_Alice.java`, `frm_Bob.java`, `frm_DESCS.java`, `frm_socket_Server.java`, `frm_socket_Client.java`.

---

## 2. Yêu cầu môi trường

- **JDK 17** trở lên
- **Apache NetBeans** (bản 20 trở lên)
- **Oracle Database** (đang chạy PDB `FREEPDB1`, cổng `1521`) + SQL Developer hoặc SQL*Plus

---

## 3. Hướng dẫn chuẩn bị cơ sở dữ liệu Oracle

1. Mở SQL Developer (hoặc SQL*Plus), kết nối vào PDB `FREEPDB1` bằng tài khoản quản trị (`SYS` / `SYSTEM`).
2. Mở và chạy script `01_Tao_User_Oracle.sql` (bấm **F5 - Run Script**) để tạo user `lab4_user` với mật khẩu ``.
3. Tạo kết nối mới bằng tài khoản `lab4_user` (Hostname: `127.0.0.1`, Port: `1521`, Service Name: `FREEPDB1`, Password: ``).
4. Mở và chạy script `02_Tao_Bang_Oracle.sql` (bấm **F5**) để tạo bảng `lab4_user.EventHistory`.

---

## 4. Hướng dẫn chạy chương trình Java (NetBeans)

1. Mở NetBeans → **File → Open Project...** → chọn thư mục `LAB4_DHSocket`.
2. Nhấp phải tên project → **Clean and Build (`Shift + F11`)** để Maven tải thư viện `ojdbc11` rồi biên dịch.
3. **Chạy chế độ dòng lệnh (Bài 4.2 CLI):**
   - Nhấp phải `socket_Server.java` → **Run File (`Shift + F6`)**.
   - Nhấp phải `socket_Client.java` → **Run File (`Shift + F6`)**, nhập thông điệp ở cửa sổ Output (gõ `exit` để thoát).
4. **Chạy giao diện chính:** Nhấp phải tên project → **Run (`F6`)** để mở `frm_Menu`.
5. Trên `frm_Menu`:
   - Bấm **Kết nối Oracle** → nhập Password `` → **Test Connection** (thông báo thành công là có thể lưu lịch sử).
   - **Bài 4.1 (Alice – Bob – DESCS):** Mở cùng lúc `4.1 Alice` và `4.1 Bob` → lần lượt bấm **Alice's Key Generate** → **Bob's Key Generate** → **Bob's Key Display** / **Alice's Key Display** → **Make Secret Key** (so sánh vân tay SHA-256 giống nhau) → **Encrypt Secret Key** → mở `4.1 DESCS` để mã hóa bằng khóa Alice và giải mã bằng khóa Bob.
   - **Bài 4.2 (Socket Swing):** Mở `4.2 Socket Server` → **Start** → mở `4.2 Socket Client` → **Connect** → nhập thông điệp tiếng Việt có dấu → **Send to Server**.
   - Bấm **Xem lịch sử** (hoặc chạy `03_Kiem_Tra_Oracle.sql`) để kiểm tra dữ liệu lưu trong Oracle.
