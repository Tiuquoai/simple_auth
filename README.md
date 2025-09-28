# Simple Authentication (Lab 6)

## Giới thiệu
Repo này thực hành **Basic Authentication** và **Cookie Authentication** trong Node.js.  
Gồm 2 phần:
1. `basic_auth.js` – xác thực bằng **Authorization Header** (Basic Auth).
2. `cookie_auth.js` 
---

## Cài đặt & Chạy
1. Clone project:
   ```bash
   git clone https://github.com/Tiuquoai/simple_auth.git
   cd simple_auth
# 1a. Basic Auth – Authentication

Request:
GET http://localhost:3000/secure

Không kèm header → nhận:

401 Authentication required.
Ảnh test:
![Authentication Required](./public/results/1a_Authentication%20required.png)

Có header Authorization:

Tab Authorization → chọn Basic Auth.

Username: admin
Password: 12345

Kết quả:
You have accessed a protected resource 🎉

Ảnh test:
![Header Authorization](./public/results/1a_header%20Authorization.png)

# 1b. Cookie Auth
Login

Method: POST
URL: http://localhost:3001/login

Body (JSON):

{
  "username": "admin",
  "password": "12345"
}


Kết quả:
{ "message": "Logged in!" }

Postman nhận cookie auth_cookie_token.

Ảnh test: 
![Login](./public/results/1b_login.png)

Profile

Method: GET
URL: http://localhost:3001/profile

Nếu cookie hợp lệ → trả về thông tin user:
Welcome user 1, your cookie is valid.
Nếu cookie không hợp lệ/hết hạn → 401 Unauthorized.

Ảnh test:
 ![Profile](./public/results/1b_profile.png)
 ![Cookie](./public/results/1b_cookie.png)