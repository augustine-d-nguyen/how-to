# Bước 4: Tạo tài khoản Cloudflare miễn phí

> **Mục tiêu:** Tạo tài khoản Cloudflare, kích hoạt Workers & Pages, và đăng nhập Wrangler CLI từ terminal.

---

## 1. Cloudflare là gì?

**Cloudflare** là một nền tảng giúp bạn triển khai website và ứng dụng web ra toàn cầu — **nhanh, ổn định, và miễn phí**.

Bạn không cần phải mua server, không cần biết cách cài đặt Linux, không cần lo về bảo mật phức tạp. Cloudflare lo hết cho bạn.

### Các dịch vụ chính mà chúng ta sẽ dùng

| Dịch vụ | Giải thích đơn giản |
|---------|---------------------|
| **Workers** | Chạy code trên server của Cloudflare (giống như thuê một "nhân viên" xử lý yêu cầu từ người dùng). Bạn không cần mua hay quản lý server — code chạy trên hơn 300 trung tâm dữ liệu trên toàn thế giới. |
| **Pages** | Triển khai website tĩnh (HTML, CSS, JavaScript) — giống như đặt website của bạn lên một "tủ trưng bày" siêu nhanh trên toàn cầu. |
| **D1** | Cơ sở dữ liệu (database) — nơi lưu trữ dữ liệu có cấu trúc, ví dụ: danh sách người dùng, bài viết, đơn hàng... Giống như một bảng Excel nhưng mạnh hơn nhiều. |
| **KV (Key-Value)** | Kho lưu trữ đơn giản theo kiểu "chìa khóa - giá trị". Ví dụ: lưu cài đặt, cache, hoặc dữ liệu tạm thời. Giống như một cuốn từ điển — bạn tra "từ khóa" thì ra "giá trị". |
| **R2** | Kho lưu trữ file (hình ảnh, video, tài liệu...) — giống như Google Drive nhưng dành cho ứng dụng web. |

### Gói miễn phí (Free Plan) cực kỳ hào phóng

Đây là lý do chúng ta chọn Cloudflare — gói miễn phí đủ dùng cho hầu hết dự án cá nhân và startup nhỏ:

```
Cloudflare Free Plan (2026)
├── Workers: 100,000 requests/ngày
├── Workers KV: 100,000 reads/ngày, 1,000 writes/ngày
├── D1 Database: 5GB storage, 5M rows read/ngày
├── R2 Storage: 10GB/tháng
└── Pages: Unlimited sites, 500 builds/tháng
```

> 💡 **Dịch ra ngôn ngữ đời thường:**
> - **100,000 requests/ngày** = nếu mỗi người dùng tạo 10 requests khi truy cập, bạn có thể phục vụ **10,000 lượt truy cập mỗi ngày** — miễn phí!
> - **5GB D1** = đủ lưu hàng trăm ngàn bản ghi dữ liệu.
> - **10GB R2** = đủ lưu hàng ngàn hình ảnh.
> - **Unlimited sites trên Pages** = bạn muốn tạo bao nhiêu website cũng được.

---

## 2. Tạo tài khoản Cloudflare

### Bước 2.1: Mở trang đăng ký

Mở trình duyệt (Chrome, Edge, Firefox...) và truy cập:

👉 **https://dash.cloudflare.com/sign-up**

### Bước 2.2: Điền thông tin đăng ký

Bạn sẽ thấy form đăng ký với 2 ô:

1. **Email address** — nhập email của bạn (ví dụ: `tên_bạn@gmail.com`)
   - Dùng email thật vì Cloudflare sẽ gửi link xác nhận
   - Nên dùng Gmail hoặc Outlook cho ổn định

2. **Password** — tạo mật khẩu
   - Tối thiểu 8 ký tự
   - Nên kết hợp chữ hoa, chữ thường, số, và ký tự đặc biệt
   - Ví dụ: `MyCloud@2026!`

3. Nhấn nút **"Sign Up"** (Đăng ký)

> ⚠️ **Lưu ý:** Ghi nhớ email và mật khẩu này! Bạn sẽ cần nó suốt quá trình làm việc. Có thể lưu vào ứng dụng quản lý mật khẩu hoặc ghi ra giấy để ở nơi an toàn.

### Bước 2.3: Xác nhận email

1. Mở hộp thư email của bạn (Gmail, Outlook...)
2. Tìm email từ **Cloudflare** với tiêu đề kiểu "Please verify your email address"
3. Nhấn vào **link xác nhận** trong email đó
4. Trình duyệt sẽ mở ra và thông báo email đã được xác nhận

> 📧 **Không thấy email?**
> - Kiểm tra thư mục **Spam** hoặc **Junk Mail**
> - Đợi 2-3 phút rồi kiểm tra lại
> - Nếu vẫn không thấy, quay lại trang Cloudflare và nhấn "Resend verification email"

### Bước 2.4: Vào Dashboard

Sau khi xác nhận email, bạn sẽ được chuyển đến **Cloudflare Dashboard** — đây là "bảng điều khiển" chính của bạn.

Cloudflare có thể hỏi bạn muốn thêm domain (tên miền) — bạn **có thể bỏ qua bước này** bằng cách tìm nút "Skip" hoặc đóng popup. Chúng ta chưa cần domain ngay bây giờ.

Giao diện Dashboard trông giống như thế này:

```
┌─────────────────────────────────────────────────────┐
│  Cloudflare Dashboard                               │
├──────────────┬──────────────────────────────────────┤
│              │                                      │
│  Home        │   Welcome to Cloudflare!             │
│  Websites    │                                      │
│  Workers &   │   Quick Actions:                     │
│    Pages     │   ☐ Add a website                    │
│  R2          │   ☐ Create a Worker                  │
│  D1          │   ☐ ...                              │
│  ...         │                                      │
│              │                                      │
└──────────────┴──────────────────────────────────────┘
```

> ✅ **Xong!** Bạn đã có tài khoản Cloudflare. Giờ chúng ta cần kích hoạt Workers & Pages.

---

## 3. Kích hoạt Workers & Pages

Workers & Pages thường đã được kích hoạt sẵn trên tài khoản mới. Nhưng hãy kiểm tra để chắc chắn.

### Bước 3.1: Mở Workers & Pages

1. Ở **thanh menu bên trái** (left sidebar) của Dashboard, tìm mục **"Workers & Pages"**
2. Nhấn vào đó

### Bước 3.2: Xem trang tổng quan

Bạn sẽ thấy trang **Workers & Pages Overview** với:
- Danh sách các Worker/Pages đã tạo (hiện tại trống vì bạn chưa tạo gì)
- Nút **"Create"** (hoặc **"Create application"**)

### Bước 3.3: Kiểm tra nút Create

1. Nhấn nút **"Create"** để xem các tùy chọn
2. Bạn sẽ thấy các lựa chọn như:
   - **Create Worker** — tạo Worker mới
   - **Deploy with Pages** — triển khai website tĩnh
   - Các template (mẫu) có sẵn
3. **KHÔNG cần tạo gì cả** — chúng ta chỉ kiểm tra xem tính năng đã sẵn sàng chưa
4. Nhấn **"Back"** hoặc nút quay lại của trình duyệt để quay về

> ✅ **Nếu bạn thấy được trang Workers & Pages và nút Create** → Workers đã sẵn sàng trên tài khoản của bạn!

> ⚠️ **Nếu bạn thấy thông báo lỗi hoặc yêu cầu nâng cấp** → Đừng lo, hãy thử đăng xuất rồi đăng nhập lại. Nếu vẫn không được, Cloudflare có thể đang bảo trì — thử lại sau 30 phút.

---

## 4. Đăng nhập Wrangler CLI

**Wrangler** là công cụ dòng lệnh (CLI) của Cloudflare. Nó cho phép bạn triển khai code lên Cloudflare trực tiếp từ terminal — không cần mở trình duyệt.

Ở các bước trước, chúng ta đã cài Wrangler rồi. Giờ cần đăng nhập để Wrangler biết bạn là ai.

### Bước 4.1: Mở terminal WSL Ubuntu

1. Mở **Windows Terminal** (hoặc **Ubuntu** từ Start Menu)
2. Đảm bảo bạn đang ở trong WSL Ubuntu (dấu nhắc lệnh hiển thị tên user Linux của bạn)

### Bước 4.2: Chạy lệnh đăng nhập

Gõ lệnh sau và nhấn **Enter**:

```
wrangler login
```

### Bước 4.3: Cho phép truy cập trên trình duyệt

Sau khi chạy lệnh, sẽ xảy ra các việc sau:

1. **Terminal hiển thị thông báo** kiểu:
   ```
   Attempting to login via OAuth...
   Opening a link in your default browser: https://dash.cloudflare.com/oauth2/...
   ```

2. **Trình duyệt tự động mở** trang xác nhận của Cloudflare

3. Trên trang trình duyệt, bạn sẽ thấy câu hỏi:
   > "Wrangler is requesting permission to access your Cloudflare account"
   
4. Nhấn nút **"Allow"** (Cho phép)

5. Trình duyệt hiển thị thông báo thành công — bạn có thể đóng tab trình duyệt này

### Bước 4.4: Kiểm tra terminal

Quay lại terminal, bạn sẽ thấy thông báo:

```
Successfully logged in.
```

> ⚠️ **Trình duyệt không tự mở?**
> 
> Đây là vấn đề thường gặp khi dùng WSL. Nếu trình duyệt không tự mở:
> 1. Terminal sẽ hiển thị một URL dài — **copy URL đó**
> 2. Mở trình duyệt thủ công (Chrome, Edge...)
> 3. **Paste URL** vào thanh địa chỉ và nhấn Enter
> 4. Nhấn **"Allow"** trên trang Cloudflare
> 5. Quay lại terminal — đã đăng nhập thành công

### Bước 4.5: Xác nhận đăng nhập thành công

Chạy lệnh sau để kiểm tra:

```
wrangler whoami
```

Kết quả sẽ hiển thị thông tin tài khoản của bạn, tương tự như:

```
 ⛅️ wrangler 3.x.x
──────────────────
Getting User settings...
👋 You are logged in with an OAuth Token, associated with the email tên_bạn@gmail.com!
┌─────────────────────────────────────┬──────────────────────────────────┐
│ Account Name                        │ Account ID                       │
├─────────────────────────────────────┼──────────────────────────────────┤
│ tên_bạn@gmail.com's Account         │ abc123def456ghi789jkl012mno345   │
└─────────────────────────────────────┴──────────────────────────────────┘
```

> ✅ **Nếu bạn thấy email và Account ID** → Đăng nhập thành công!

> ❌ **Nếu thấy lỗi "Not logged in"** → Chạy lại `wrangler login` và thực hiện lại từ Bước 4.2.

---

## 5. Lấy Account ID (sẽ cần sau này)

**Account ID** là mã định danh duy nhất của tài khoản Cloudflare. Một số thao tác sau này sẽ cần ID này.

### Cách 1: Từ terminal (đơn giản nhất)

Chạy lệnh:

```
wrangler whoami
```

Nhìn vào cột **"Account ID"** trong bảng kết quả. Đó là một chuỗi dài gồm chữ và số, ví dụ:

```
abc123def456ghi789jkl012mno345
```

### Cách 2: Từ Dashboard (trên trình duyệt)

1. Mở **https://dash.cloudflare.com**
2. Nhấn vào **"Workers & Pages"** ở menu bên trái
3. Nhấn vào **"Overview"**
4. Nhìn **thanh bên phải** (right sidebar) — bạn sẽ thấy mục **"Account ID"**
5. Nhấn nút **"Copy"** bên cạnh để sao chép

```
┌──────────────────────────────────────────────────────┐
│  Workers & Pages > Overview                          │
├──────────────────────────────┬───────────────────────┤
│                              │                       │
│  Your Workers & Pages:       │  Account details      │
│  (trống)                     │                       │
│                              │  Account ID:          │
│                              │  abc123de... [Copy]   │
│                              │                       │
│                              │  Subdomain:           │
│                              │  tên-bạn.workers.dev  │
│                              │                       │
└──────────────────────────────┴───────────────────────┘
```

### Lưu Account ID

Bạn nên lưu Account ID ở nơi dễ tìm:

- **Cách đơn giản:** Mở Notepad (hoặc Notes), paste Account ID vào và lưu lại
- **Cách tốt hơn:** Sau này khi tạo project, chúng ta sẽ lưu vào file `.env` (file cấu hình bảo mật) — sẽ hướng dẫn ở bước sau

> 💡 **Account ID không phải thông tin bí mật nguy hiểm**, nhưng cũng không nên chia sẻ công khai. Hãy giữ nó cho riêng mình.

---

## Tổng kết

Sau bước này, bạn đã có:

| Thứ | Trạng thái |
|-----|-----------|
| ✅ Tài khoản Cloudflare | Đã tạo và xác nhận email |
| ✅ Workers & Pages | Đã kích hoạt |
| ✅ Wrangler CLI | Đã đăng nhập |
| ✅ Account ID | Đã biết cách lấy |

Bạn đã sẵn sàng để triển khai ứng dụng lên Cloudflare!

---

## 🤖 Prompt thử với Copilot

Bạn có thể copy các câu sau và paste vào GitHub Copilot Chat (trong VS Code) để thử:

> **Prompt 1:**
> "Kiểm tra tài khoản Cloudflare của tôi đã đăng nhập wrangler thành công chưa"

> **Prompt 2:**
> "Giải thích sự khác nhau giữa Cloudflare Workers và Pages"

> **Prompt 3:**
> "Cloudflare D1 là gì và khi nào nên dùng?"

---

| ⬅️ Bước trước | Bước tiếp ➡️ |
|:---:|:---:|
| [04 - GitHub & Git](04-github-git.md) | [06 - Khởi tạo dự án Astro](06-init-astro-project.md) |