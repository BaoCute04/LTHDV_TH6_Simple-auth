# Simple Auth Example

Dự án này minh họa cách triển khai **Simple Authentication** trong Express.js với các endpoint cơ bản và test bằng Postman.


## Các API được test

### 1. GET `/`
Truy cập root (public endpoint).
![Get root success](./public/results/1Get-root-success.png)

### 2. GET `/public`
Truy cập endpoint public.
![Get public success](./public/result/2Get-public-success.png)

### 3. GET `/secure` (thành công)
Khi cung cấp thông tin đăng nhập hợp lệ.
![Get secure success](./public/result/3Get-secure-success.png)

### 4. GET `/secure` (thất bại)
Khi không cung cấp hoặc nhập sai thông tin đăng nhập.
![Get secure failed](./public/result/4Get-secure-failed.png)

### 5. POST `/login` (thất bại)
Sai email hoặc password.
![Post login failed](./public/result/5Post-login-failed.png)

### 6. POST `/login` (thành công)
Đăng nhập thành công, server trả về cookie/session.
![Post login success](./public/result/6Post-login-success.png)

### 7. Cookie sau khi login thành công
![Cookie after login success](./public/result/7Cookie-after-login-success.png)

### 8. Cookie sau khi login thành công (trường hợp khác)
![Cookie after login success](./public/result/8Cookie-after-login-success.png)

### 9. GET `/profile` (login thành công)
Truy vấn profile với token/cookie hợp lệ.
![Get profile login success](./public/result/9Get-profile-login-success.png)

### 10. GET `/profile` (login thất bại)
Truy vấn profile khi chưa đăng nhập hoặc token sai.
![Get profile login failed](./public/result/10Get-profile-login-failed.png)

### 11. POST `/logout`
Đăng xuất.
![Post logout](./public/result/11Post-logout.png)

### 12. Cookie bị xóa sau khi logout
![Cookie deleted logout](./public/result/12Cookie-deleted-logout.png)

---

## Cách chạy
```bash
# Cài đặt
npm install express

# Chạy server
node basic_auth.js
# hoặc
# chạy server
node cookie_auth.js

