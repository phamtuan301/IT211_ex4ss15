1. Vai trò của UserDetailsService

Trong Spring Security, UserDetailsService là thành phần chịu trách nhiệm:

Tải thông tin người dùng từ nguồn dữ liệu

Nguồn dữ liệu có thể là:

Database
LDAP
API
File
Memory
Phương thức quan trọng nhất
UserDetails loadUserByUsername(String username)

Khi user đăng nhập:

username = admin
password = 123456

Spring Security sẽ gọi:

loadUserByUsername("admin")

Sau đó:

truy vấn database
lấy thông tin user
lấy password hash
lấy roles

và trả về UserDetails.


2. Vai trò của PasswordEncoder

PasswordEncoder chịu trách nhiệm:

mã hóa password khi đăng ký
so sánh password khi login
Các method quan trọng
Encode password
String hash = passwordEncoder.encode("123456");

Kết quả:

$2a$10$7H2...
Verify password
passwordEncoder.matches(rawPassword, encodedPassword)

3. Vì sao lưu plain text password cực kỳ nguy hiểm?

Ví dụ database:

username	password
admin	123456
user	qwerty
Khi database bị rò rỉ

Kẻ tấn công sẽ có:

toàn bộ password thật
truy cập tài khoản người dùng
truy cập email/ngân hàng nếu user dùng lại password
Nguy hiểm ngay cả khi database được bảo vệ tốt

Không hệ thống nào an toàn tuyệt đối:

SQL Injection
insider attack
backup leak
cloud misconfiguration
malware
human error

Chỉ cần database bị lộ 1 lần:

toàn bộ tài khoản bị compromise
Vì sao NoOpPasswordEncoder nguy hiểm?

NoOpPasswordEncoder:

NoOpPasswordEncoder.getInstance()

KHÔNG mã hóa password.

Ví dụ:

password = "123456"

lưu vào DB vẫn là:

123456

Đây gần như tương đương plain text password.

4. Vì sao BCryptPasswordEncoder được khuyến nghị?
   BCrypt có Salt tự động

Cùng một password:

123456

mỗi lần encode sẽ khác nhau:

$2a$10$abc...
$2a$10$xyz...

Điều này chống:

rainbow table attack
precomputed hash attack
BCrypt là slow hash

BCrypt cố tình chậm:

~100ms/hash

Điều này làm brute force khó hơn rất nhiều.

Adaptive Cost

BCrypt hỗ trợ tăng độ khó:

new BCryptPasswordEncoder(12)

CPU mạnh hơn → tăng cost.

Không thể giải ngược

BCrypt là one-way hash:

encode được
decode không được

Server không cần biết password thật của user.