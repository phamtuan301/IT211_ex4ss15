-------------------
| Client / Browser |
-------------------
|
| username + password
v
-------------------------------
| Spring Security Filter Chain |
-------------------------------
|
v
-------------------------------
| UsernamePasswordAuthenticationFilter |
-------------------------------
|
v
-------------------------------
| UsernamePasswordAuthenticationFilter |
-------------------------------
|
v
-------------------------------
| UsernamePasswordAuthentication|
| Filter                        |
-------------------------------
|
v
-------------------------------
| AuthenticationManager        |
-------------------------------
|
v
-------------------------------
| DaoAuthenticationProvider    |
-------------------------------
|
| loadUserByUsername()
v
-------------------------------
| CustomUserDetailsService     |
-------------------------------
|
| query user
v
-------------------------------
| Database (users table)       |
-------------------------------
|
| UserEntity
v
-------------------------------
| UserDetails                  |
-------------------------------
|
| compare password
v 
-------------------------------
| PasswordEncoder (BCrypt)     |
-------------------------------
|
| matches()
v
-------------------------------
| Authentication Success/Fail  |
-------------------------------
|
v
-------------------------------
| Security Context             |
-------------------------------

Bước 1 - User gửi request login
POST /login

Body:

{
"username": "admin",
"password": "123456"
}
Bước 2 - Spring Security intercept request

UsernamePasswordAuthenticationFilter

sẽ đọc:

username
password
Bước 3 - AuthenticationManager xử lý xác thực

AuthenticationManager

gọi:

DaoAuthenticationProvider
Bước 4 - Load user từ DB

DaoAuthenticationProvider

gọi:

customUserDetailsService.loadUserByUsername(username)
Bước 5 - Query database

Ví dụ bảng:

username	password	roles
admin	BCrypt hash	ADMIN
Bước 6 - So sánh password

Spring Security dùng:

passwordEncoder.matches(raw, hash)

KHÔNG giải mã password.

Chỉ hash password nhập vào rồi so sánh.

Bước 7 - Authentication thành công

Nếu đúng:

tạo Authentication object
lưu vào SecurityContext
user được login

Nếu sai:

BadCredentialsException