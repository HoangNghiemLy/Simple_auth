# 🔐 Authentication Examples with Node.js & Express

Minh họa hai phương pháp xác thực cơ bản trong Node.js:

- **Basic Auth**
- **Cookie-based Auth**

---

## 📑 Mục lục

- [🟦 Simple Basic Auth Example](#basic-auth)
  - [1️⃣ Chạy server](#basic-run)
  - [2️⃣ Thông tin đăng nhập](#basic-cred)
  - [3️⃣ Các route](#basic-routes)
  - [4️⃣ Kiểm thử với Postman](#basic-test)
- [🟩 Simple Cookie Auth Example](#cookie-auth)
  - [1️⃣ Chạy server](#cookie-run)
  - [2️⃣ Thông tin đăng nhập](#cookie-cred)
  - [3️⃣ Các route](#cookie-routes)
  - [4️⃣ Hướng dẫn kiểm thử](#cookie-test)
  - [5️⃣ Kiểm tra MongoDB](#cookie-db)

---

# 🟦 Simple Basic Auth Example <a name="basic-auth"></a>

Xác thực **Basic Auth** với Node.js và Express.

---

## 1️⃣ Chạy server <a name="basic-run"></a>

Chạy lệnh sau trong thư mục chứa file:

```bash
node basic_auth.js
```

Server sẽ chạy tại: [http://localhost:3000](http://localhost:3000)

---

## 2️⃣ Thông tin đăng nhập <a name="basic-cred"></a>

- **Username:** `admin`
- **Password:** `12345`

---

## 3️⃣ Các route <a name="basic-routes"></a>

| Route     | Yêu cầu xác thực | Nội dung trả về                           |
| --------- | ---------------- | ----------------------------------------- |
| `/`       | Không            | Welcome! Visit first public resource.     |
| `/public` | Không            | Welcome! Visit second public resource.    |
| `/secure` | Có               | You have accessed a protected resource 🎉 |

---

## 4️⃣ Kiểm thử các trường hợp với Postman <a name="basic-test"></a>

- Trường hợp `/` <img src="./asset/img/image1.png" alt="Route /"/>

- Trường hợp `/public` <img src="./asset/img/image2.png" alt="Route /public"/>

- Trường hợp `/secure` khi **chưa đăng nhập** <img src="./asset/img/image9.png" alt="Secure chưa đăng nhập"/>

- Trường hợp `/secure` khi **đúng thông tin đăng nhập** <img src="./asset/img/image3.png" alt="Secure đúng tài khoản"/>

- Trường hợp `/secure` khi **sai thông tin đăng nhập** <img src="./asset/img/image4.png" alt="Secure sai tài khoản"/>

---

# 🟩 Simple Cookie Auth Example <a name="cookie-auth"></a>

Xác thực **Cookie-based Auth** với Node.js và Express.

---

## 1️⃣ Chạy server <a name="cookie-run"></a>

Chạy lệnh sau trong thư mục chứa file:

```bash
node cookie_auth.js
```

Server sẽ chạy tại: [http://localhost:3001](http://localhost:3001)

---

## 2️⃣ Thông tin đăng nhập <a name="cookie-cred"></a>

- **Username:** `admin`
- **Password:** `12345`

---

## 3️⃣ Các route <a name="cookie-routes"></a>

| Route      | Yêu cầu xác thực | Nội dung trả về                             |
| ---------- | ---------------- | ------------------------------------------- |
| `/login`   | Không            | Đăng nhập, nhận cookie nếu đúng tài khoản   |
| `/logout`  | Không            | Đăng xuất, xóa cookie                       |
| `/profile` | Có               | Truy cập tài nguyên bảo vệ nếu đã đăng nhập |

---

## 4️⃣ Hướng dẫn kiểm thử <a name="cookie-test"></a>

- Trường hợp `/profile` khi **chưa đăng nhập** → _No cookie found_ <img src="./asset/img/image10.png" alt="Profile chưa đăng nhập"/>

- Trường hợp `/login` → thông báo **Logged in**, trả về cookie <img src="./asset/img/image11.png" alt="Login thành công"/> <img src="./asset/img/image12.png" alt="Cookie trả về"/>

- Trường hợp dùng **GET /profile** sau khi đăng nhập → cookie sẽ được gửi kèm với mã `cookie_token` random <img src="./asset/img/image13.png" alt="Profile có cookie"/>

---

## 5️⃣ Kiểm tra trong MongoDB (Thông tin session) <a name="cookie-db"></a>

📸 Minh họa: <img src="./asset/img/image14.png" alt="Session MongoDB"/>
