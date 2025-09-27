# Simple Basic Auth Example

Xác thực Basic Auth với Node.js và Express.

---

## 1. Chạy server

Chạy lệnh sau trong thư mục chứa file:

```
node basic_auth.js
```

Server sẽ chạy tại: [http://localhost:3000](http://localhost:3000)

---

## 2. Thông tin đăng nhập

- **Username:** `admin`
- **Password:** `12345`

---

## 3. Các route

| Route     | Yêu cầu xác thực | Nội dung trả về                           |
| --------- | ---------------- | ----------------------------------------- |
| `/`       | Không            | Welcome! Visit first public resource.     |
| `/public` | Không            | Welcome! Visit second public resource.    |
| `/secure` | Có               | You have accessed a protected resource 🎉 |

---

## 4. Kiểm thử các trường hợp với postman

---Trường hợp "/"
<img src="./asset/img/image1.png" alt="Anh minh hoa 5"/>

---Trường hợp "/public"
<img src="./asset/img/image2.png" alt="Anh minh hoa 5"/>

---Trường hợp "/secure" khi chưa đăng nhập
<img src="./asset/img/image9.png" alt="Anh minh hoa 5"/>

---Trường hợp "/secure" với trường hợp đúng thông tin đăng nhập
<img src="./asset/img/image3.png" alt="Anh minh hoa 5"/>

---Trường hợp "/secure" với trường hợp sai thông tin đăng nhập
<img src="./asset/img/image4.png" alt="Anh minh hoa 5"/>

# Simple Cookie Auth Example

Xác thực Basic Auth với Node.js và Express.

---

## 1. Chạy server

Chạy lệnh sau trong thư mục chứa file:

```
node cookie_auth.js
```

Server sẽ chạy tại: [http://localhost:3001](http://localhost:3001)

---

## 2. Thông tin đăng nhập

- **Username:** `admin`
- **Password:** `12345`

---

## 3. Các route

| Route      | Yêu cầu xác thực | Nội dung trả về                             |
| ---------- | ---------------- | ------------------------------------------- |
| `/login`   | Không            | Đăng nhập, nhận cookie nếu đúng tài khoản   |
| `/logout`  | Không            | Đăng xuất, xóa cookie                       |
| `/profile` | Có               | Truy cập tài nguyên bảo vệ nếu đã đăng nhập |

---

## 4. Hướng dẫn kiểm thử

### a. Trước khi đăng nhập

---Trường hợp "/profile" khi chưa đăng nhập => No cookie found
<img src="./asset/img/image10.png" alt="Anh minh hoa 5"/>

---Trường hợp "/login" và kết quả thông báo Logged in => Trả về một cookie
<img src="./asset/img/image11.png" alt="Anh minh hoa 5"/>

<img src="./asset/img/image12.png" alt="Anh minh hoa 5"/>

---Trường hợp phương thức GET với "/profile", cookie sẽ gửi đến server với mã cookie_token đã được random

<img src="./asset/img/image13.png" alt="Anh minh hoa 5"/>

## 5. Kiểm tra trong MongoDB (Thông tin session)

<img src="./asset/img/image14.png" alt="Anh minh hoa 5"/>
