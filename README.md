# LAB 5 – HÀM BĂM, CHỨNG CHỈ SỐ VÀ BCRYPT

## 1. Thông tin sinh viên

- **Họ và tên:** Cao Xuân Mai
- **MSSV:** 1150070028
- **Lớp:** 11_TTMT

## 2. Giới thiệu

Chương trình LAB 5 được xây dựng bằng Java Swing, thực hiện các nội dung thực hành về hàm băm, kiểm tra tính toàn vẹn tệp tin, chứng chỉ số X.509 và bảo vệ mật khẩu bằng BCrypt. Chương trình kết nối SQL Server để lưu trữ và truy vấn dữ liệu thực hành.

## 3. Công nghệ sử dụng

- Java JDK 
- NetBeans IDE
- Maven
- Java Swing
- Microsoft SQL Server Express và SQL Server Management Studio (SSMS)
- Microsoft JDBC Driver
- BouncyCastle
- jBCrypt

## 4. Các chức năng

| Chức năng | Nội dung |
|---|---|
| Bài 5.1 – MD5 | Băm văn bản bằng thuật toán MD5 |
| Bài 5.2 – SHA | Băm văn bản bằng SHA-1, SHA-256 và SHA-512 |
| Bài 5.3 – File Hash | Tạo và kiểm tra giá trị SHA-256 của tệp tin |
| Bài 5.4 – X.509 | Tạo chứng chỉ số tự ký sử dụng RSA |
| Bài 5.5 – BCrypt | Băm, xác minh mật khẩu, đăng ký và đăng nhập |
| SQL Server | Kết nối cơ sở dữ liệu và xem lịch sử thao tác |

## 5. Hướng dẫn cấu hình và chạy chương trình

### Bước 1. Chuẩn bị môi trường

Cài đặt các phần mềm cần thiết:

1. Java JDK.
2. NetBeans IDE có hỗ trợ Maven.
3. Microsoft SQL Server Express.
4. SQL Server Management Studio (SSMS).

### Bước 2. Mở project

1. Giải nén thư mục project `LAB5_HamBam`.
2. Mở NetBeans IDE.
3. Chọn **File → Open Project**.
4. Chọn thư mục project `LAB5_HamBam` và nhấn **Open Project**.
5. Chờ Maven tải các thư viện được khai báo trong `pom.xml`.

### Bước 3. Tạo và cấu hình cơ sở dữ liệu

1. Mở SQL Server Management Studio và kết nối đến SQL Server.
2. Mở tệp `01_TAO_CSDL.sql` trong thư mục project/tài liệu LAB và thực thi để tạo cơ sở dữ liệu `LAB5_HamBam`.
3. Thực thi tệp `02_TAO_TAI_KHOAN.sql` theo hướng dẫn của bài thực hành để tạo tài khoản và cấp quyền truy cập.
4. Kiểm tra cấu hình kết nối trong project, bảo đảm tên máy chủ, tên cơ sở dữ liệu, tài khoản và mật khẩu phù hợp với SQL Server trên máy đang sử dụng.
5. Nếu project được cấu hình sử dụng cổng `14333`, cần bảo đảm SQL Server đã bật TCP/IP và lắng nghe đúng cổng này. Nếu sử dụng cổng khác, cập nhật lại cấu hình kết nối tương ứng.

### Bước 4. Build và chạy chương trình

1. Quay lại NetBeans, nhấp phải project `LAB5_HamBam`.
2. Chọn **Clean and Build** để biên dịch project.
3. Khi build thành công, chọn **Run Project (F6)** để chạy chương trình.
4. Tại màn hình menu chính, chọn chức năng cần thực hiện.

### Bước 5. Kiểm tra kết nối và chức năng

1. Chọn **Kết nối SQL Server** trên menu chính.
2. Nhấn **Test Connection** để kiểm tra kết nối.
3. Lần lượt mở các chức năng MD5, SHA, File Hash, X.509 và BCrypt để kiểm tra.
4. Mở chức năng xem lịch sử băm để kiểm tra dữ liệu đã lưu.
5. Trong SSMS, thực thi `03_KIEM_TRA.sql` để truy vấn dữ liệu trong các bảng của cơ sở dữ liệu.

## 6. Cơ sở dữ liệu

Cơ sở dữ liệu sử dụng: **LAB5_HamBam**.

Các bảng chính:

- `HashHistory`: lưu lịch sử băm văn bản và tệp tin.
- `PasswordUsers`: lưu tên người dùng và chuỗi mật khẩu đã băm bằng BCrypt.
- `CertificateHistory`: lưu thông tin và dấu vân tay chứng chỉ.

## 7. Kết quả kiểm thử tham khảo

- MD5 với chuỗi `abc` cho kết quả `900150983cd24fb0d6963f7d28e17f72`.
- SHA-1, SHA-256 và SHA-512 tạo ra chuỗi băm có độ dài tương ứng 40, 64 và 128 ký tự HEX.
- File Hash trả về `MATCH` khi tệp không thay đổi và `MISMATCH` khi nội dung tệp thay đổi.
- BCrypt xác minh được mật khẩu đúng và từ chối mật khẩu không khớp.
- Chương trình kết nối SQL Server và lưu dữ liệu vào các bảng tương ứng.

## 8. Lưu ý

- Cần cấu hình SQL Server và thông tin đăng nhập phù hợp với máy chạy chương trình.
- MD5 và SHA-1 chỉ được sử dụng để minh họa trong bài thực hành, không khuyến nghị dùng cho mục đích bảo mật hiện đại.
- Chứng chỉ tự ký chỉ phục vụ thử nghiệm, không thay thế chứng chỉ được cấp bởi tổ chức chứng thực đáng tin cậy.
- Không sử dụng mật khẩu thật hoặc thông tin nhạy cảm trong môi trường thử nghiệm.

