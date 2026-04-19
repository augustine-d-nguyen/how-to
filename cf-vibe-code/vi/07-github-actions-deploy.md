# Bước 6: Tự động Deploy khi Push Code (CI/CD)

> **Mục tiêu:** Mỗi khi bạn thay đổi code và push lên GitHub, website sẽ **tự động** được cập nhật trên Cloudflare Workers — không cần chạy lệnh deploy thủ công nữa.

---

## Tổng quan

Hiện tại, mỗi lần muốn cập nhật website, bạn phải chạy lệnh `npx wrangler deploy` bằng tay. Điều này bất tiện và dễ quên. Giải pháp là **tự động deploy** — mỗi khi bạn push code lên GitHub, hệ thống sẽ tự động build và deploy cho bạn.

Có **2 cách** để làm điều này:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  git push → GitHub ──→ Cloudflare Workers Builds ──→ Build ──→ Deploy ──→ Live!  │
│                              hoặc                                           │
│  git push → GitHub ──→ GitHub Actions ──→ Build ──→ Wrangler Deploy ──→ Live!    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### So sánh 2 phương pháp

| Tiêu chí | Workers Builds (Phương pháp 1) | GitHub Actions (Phương pháp 2) |
|---|---|---|
| **Độ khó** | ⭐ Rất dễ — chỉ cần bấm nút | ⭐⭐⭐ Trung bình — cần tạo file cấu hình |
| **Cài đặt** | Trên giao diện Cloudflare Dashboard | Tạo file YAML trong dự án |
| **Quản lý secrets** | Không cần — Cloudflare tự xử lý | Cần thêm API Token vào GitHub Secrets |
| **Preview URL** | ✅ Có sẵn cho nhánh khác `main` | ❌ Cần cấu hình thêm |
| **Tuỳ chỉnh** | Ít tuỳ chỉnh | Rất linh hoạt (chạy test, lint, v.v.) |
| **Phù hợp cho** | Người mới, dự án đơn giản | Dự án phức tạp, cần nhiều bước |
| **Đề xuất** | ✅ **Nên dùng cách này** | Khi cần kiểm soát nhiều hơn |

> 💡 **Khuyến nghị:** Nếu bạn mới bắt đầu, hãy dùng **Phương pháp 1 (Workers Builds)**. Đơn giản, nhanh, và không cần tạo thêm file gì cả.

---

## Phương pháp 1: Cloudflare Workers Builds (Đề xuất — Đơn giản nhất)

Cloudflare có tính năng **Workers Builds** — cho phép bạn kết nối trực tiếp GitHub repo với Worker. Mỗi khi bạn push code, Cloudflare tự động:

1. **Chạy lệnh build** (ví dụ: `bun run build`) — biên dịch code Astro thành file tĩnh
2. **Chạy lệnh deploy** (mặc định: `npx wrangler deploy`) — đẩy lên Cloudflare Workers

Bạn không cần cài đặt gì phức tạp — chỉ cần bấm vài nút trên giao diện web.

---

### Bước 1.1: Đẩy code lên GitHub

Trước tiên, bạn cần đưa code dự án lên GitHub. Nếu bạn chưa có repo trên GitHub, hãy làm theo các bước sau.

#### a) Khởi tạo Git trong dự án (nếu chưa có)

Mở **Terminal** trong VS Code (hoặc Cursor) và chạy:

```bash
cd ~/my-web-app
```

Kiểm tra xem dự án đã có Git chưa:

```bash
git status
```

- Nếu thấy thông báo `fatal: not a git repository` → chưa có Git, tiếp tục bước tiếp theo.
- Nếu thấy thông tin về branch, files → đã có Git, bỏ qua lệnh `git init` bên dưới.

Khởi tạo Git:

```bash
git init
```

Thêm tất cả file vào Git:

```bash
git add .
```

Tạo commit đầu tiên:

```bash
git commit -m "Initial commit"
```

> 📖 **Giải thích cho người mới:**
> - `git init` = tạo "hệ thống quản lý phiên bản" cho dự án
> - `git add .` = chọn tất cả file để lưu (dấu `.` nghĩa là "tất cả")
> - `git commit -m "..."` = lưu lại trạng thái hiện tại với ghi chú mô tả

#### b) Tạo repo trên GitHub

1. Mở trình duyệt, vào **[github.com](https://github.com)**
2. Đăng nhập tài khoản GitHub của bạn
3. Bấm nút **"+"** ở góc trên phải → chọn **"New repository"**
4. Điền thông tin:
   - **Repository name:** `my-web-app` (hoặc tên bạn muốn)
   - **Description:** (tuỳ chọn) ví dụ: "Website cá nhân trên Cloudflare Workers"
   - **Chọn:** `Public` hoặc `Private` (Private nếu bạn không muốn người khác xem code)
   - **KHÔNG tích** vào "Add a README file" (vì dự án đã có sẵn code)
5. Bấm **"Create repository"**

Sau khi tạo, GitHub sẽ hiển thị các lệnh. Bạn cần dùng phần **"…or push an existing repository from the command line"**.

#### c) Kết nối và đẩy code lên GitHub

Quay lại Terminal, chạy lần lượt:

```bash
git remote add origin git@github.com:username/my-web-app.git
```

> ⚠️ **Thay `username` bằng tên GitHub của bạn!** Ví dụ: nếu tài khoản GitHub là `nguyenvana`, thì lệnh sẽ là:
> `git remote add origin git@github.com:nguyenvana/my-web-app.git`

> 💡 **Mẹo:** Bạn có thể copy đường link chính xác từ trang GitHub repo vừa tạo — nó hiển thị sẵn cho bạn.

Đặt tên nhánh chính là `main`:

```bash
git branch -M main
```

Đẩy code lên GitHub:

```bash
git push -u origin main
```

> 📖 **Giải thích:**
> - `git remote add origin ...` = nói cho Git biết "gửi code đến đâu" (GitHub repo của bạn)
> - `git branch -M main` = đặt tên nhánh chính là "main"
> - `git push -u origin main` = đẩy toàn bộ code lên GitHub lần đầu tiên

Nếu đây là lần đầu bạn dùng Git với GitHub, hệ thống có thể hỏi bạn đăng nhập. Làm theo hướng dẫn trên màn hình.

**Kiểm tra:** Vào lại trang GitHub repo của bạn trên trình duyệt, refresh trang — bạn sẽ thấy toàn bộ code đã xuất hiện.

---

### Bước 1.2: Kết nối GitHub với Cloudflare Workers Builds

Đây là bước quan trọng nhất — bạn sẽ "nối" GitHub repo với Cloudflare Worker, để mỗi khi push code, Cloudflare tự động deploy.

> ⚠️ **Lưu ý quan trọng:** Tên Worker trên Cloudflare Dashboard **phải trùng** với giá trị `name` trong file `wrangler.toml` (hoặc `wrangler.json`) của dự án. Ví dụ: nếu file `wrangler.toml` có `name = "my-web-app"`, thì Worker trên dashboard cũng phải tên `my-web-app`.

#### Các bước thực hiện:

1. **Mở Cloudflare Dashboard:**
   - Vào **[dash.cloudflare.com](https://dash.cloudflare.com)** và đăng nhập

2. **Tìm Worker của bạn:**
   - Ở menu bên trái, bấm **"Workers & Pages"**
   - Bạn sẽ thấy danh sách các Worker — bấm vào **"my-web-app"** (hoặc tên Worker của bạn)

3. **Vào phần Builds:**
   - Bấm tab **"Settings"** (Cài đặt) ở phía trên
   - Bấm **"Builds"** ở menu bên trái

4. **Kết nối GitHub:**
   - Bấm nút **"Connect"** (Kết nối)
   - Chọn **"GitHub"** làm nguồn code
   - Một cửa sổ mới mở ra — đăng nhập GitHub nếu cần
   - **Chọn tài khoản GitHub** của bạn
   - **Chọn repository** `my-web-app`
   - Bấm **"Install & Authorize"** (Cài đặt & Cho phép)

5. **Cấu hình Build:**
   Sau khi kết nối, bạn cần điền thông tin build:

   | Mục | Giá trị | Giải thích |
   |---|---|---|
   | **Build command** | `bun run build` | Lệnh để biên dịch code Astro |
   | **Deploy command** | `npx wrangler deploy` | Lệnh để deploy lên Workers (mặc định) |
   | **Root directory** | `/` (hoặc để trống) | Thư mục gốc của dự án |

   > 💡 Nếu dự án dùng `npm` thay vì `bun`, hãy đổi Build command thành `npm run build`.

6. **Lưu cấu hình:**
   - Bấm **"Save"** (Lưu)
   - Cloudflare sẽ xác nhận kết nối thành công ✅

---

### Bước 1.3: Kiểm tra tự động deploy

Bây giờ, hãy thử thay đổi gì đó trong code để xem tự động deploy có hoạt động không.

#### a) Thay đổi nhỏ trong code

Mở file trang chủ (ví dụ `src/pages/index.astro`) và thay đổi một dòng text bất kỳ. Ví dụ, thêm dòng:

```html
<p>Cập nhật tự động lúc 10:30 sáng! 🎉</p>
```

#### b) Commit và push lên GitHub

Trong Terminal, chạy lần lượt:

```bash
git add .
git commit -m "Test auto deploy"
git push
```

> 📖 **Giải thích:**
> - `git add .` = chọn tất cả file đã thay đổi
> - `git commit -m "Test auto deploy"` = lưu thay đổi với ghi chú "Test auto deploy"
> - `git push` = đẩy code mới lên GitHub

#### c) Xem tiến trình build trên Cloudflare

1. Vào **Cloudflare Dashboard** → **Workers & Pages** → **my-web-app**
2. Bấm tab **"Deployments"** (Triển khai)
3. Bạn sẽ thấy một build mới đang chạy (có biểu tượng xoay 🔄)
4. Đợi vài phút — khi thấy dấu ✅ xanh, nghĩa là deploy thành công!
5. Mở website của bạn trên trình duyệt — bạn sẽ thấy thay đổi mới.

**🎉 Xong! Từ giờ, mỗi khi bạn push code lên GitHub, website sẽ tự động được cập nhật.**

---

### Bước 1.4: Preview URLs cho nhánh khác (Tính năng bonus)

Workers Builds có một tính năng rất hay: khi bạn push code lên **nhánh khác** (không phải `main`), Cloudflare sẽ tạo một **Preview URL** — một đường link tạm để bạn xem thay đổi trước khi áp dụng vào website chính.

#### Cách hoạt động:

- Push lên nhánh `main` → Deploy thẳng vào website chính (production)
- Push lên nhánh khác (ví dụ: `feature/new-page`) → Tạo Preview URL riêng

> 📖 **Giải thích cho người mới:** "Nhánh" (branch) giống như tạo một "bản nháp" của dự án. Bạn có thể thử nghiệm thoải mái trên nhánh khác mà không ảnh hưởng đến website chính. Khi hài lòng, bạn "gộp" (merge) nhánh đó vào `main` để cập nhật website chính.

#### Thử tạo nhánh và xem Preview URL:

```bash
git checkout -b test-feature
```

Thay đổi gì đó trong code, rồi:

```bash
git add .
git commit -m "Test preview URL"
git push -u origin test-feature
```

Vào Cloudflare Dashboard → Deployments → bạn sẽ thấy build mới với trạng thái **"Preview"** và một đường link để xem trước.

> 💡 Với nhánh không phải `main`, Cloudflare dùng lệnh `npx wrangler versions upload` thay vì `npx wrangler deploy`, tạo ra phiên bản xem trước mà không ảnh hưởng production.

Quay lại nhánh `main` khi xong:

```bash
git checkout main
```

---

## Phương pháp 2: GitHub Actions (Nâng cao)

Nếu bạn cần **kiểm soát nhiều hơn** — ví dụ chạy test tự động trước khi deploy, gửi thông báo, hoặc deploy lên nhiều nơi — thì GitHub Actions là lựa chọn phù hợp.

GitHub Actions là hệ thống **CI/CD** (Continuous Integration / Continuous Deployment) tích hợp sẵn trong GitHub. Bạn viết một file cấu hình, GitHub sẽ tự động chạy các bước bạn định nghĩa mỗi khi push code.

---

### Bước 2.1: Tạo Cloudflare API Token

Để GitHub Actions có thể deploy lên Cloudflare, bạn cần tạo một **API Token** — giống như "chìa khoá" cho phép GitHub truy cập tài khoản Cloudflare của bạn.

1. **Mở trang tạo token:**
   - Vào **[dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens)**
   - (Hoặc: Cloudflare Dashboard → bấm vào avatar góc trên phải → **"My Profile"** → **"API Tokens"**)

2. **Tạo token mới:**
   - Bấm nút **"Create Token"** (Tạo Token)

3. **Chọn template:**
   - Tìm dòng **"Edit Cloudflare Workers"** → bấm **"Use template"** (Dùng mẫu)
   - Template này đã được cấu hình sẵn quyền cần thiết để deploy Workers

4. **Xác nhận và tạo:**
   - Xem lại các quyền (permissions) — không cần thay đổi gì
   - Bấm **"Continue to summary"** → **"Create Token"**

5. **⚠️ QUAN TRỌNG — Sao chép token:**
   - Một chuỗi ký tự dài sẽ hiện ra — đây là API Token của bạn
   - **BẤM "Copy"** để sao chép ngay lập tức
   - **Lưu token ở nơi an toàn** (ví dụ: ứng dụng ghi chú bảo mật)
   - ⚠️ Token này **CHỈ HIỆN MỘT LẦN DUY NHẤT** — nếu bạn đóng trang mà chưa copy, bạn phải tạo token mới

> 🔒 **Bảo mật:** KHÔNG BAO GIỜ chia sẻ API Token với bất kỳ ai, không paste vào code, không đăng lên internet. Token này cho phép truy cập vào tài khoản Cloudflare của bạn.

---

### Bước 2.2: Lấy Account ID

Bạn cũng cần **Account ID** — mã định danh tài khoản Cloudflare.

Cách lấy Account ID:

**Cách 1:** Chạy lệnh trong Terminal:

```bash
npx wrangler whoami
```

Kết quả sẽ hiển thị Account ID của bạn. Ví dụ:

```
 ⛅️ wrangler 3.x.x
──────────────────────
Getting User settings...
👋 You are logged in with an API Token, associated with the email user@example.com!
┌─────────────────────┬──────────────────────────────────┐
│ Account Name        │ Account ID                       │
├─────────────────────┼──────────────────────────────────┤
│ My Account          │ abcdef1234567890abcdef1234567890 │
└─────────────────────┴──────────────────────────────────┘
```

Chuỗi dài trong cột "Account ID" chính là thứ bạn cần. Hãy copy lại.

**Cách 2:** Vào Cloudflare Dashboard → ở trang chủ, Account ID hiển thị ở cột bên phải.

---

### Bước 2.3: Thêm Secrets vào GitHub

"Secrets" là nơi lưu trữ thông tin nhạy cảm (như API Token) trên GitHub một cách bảo mật. GitHub Actions có thể đọc secrets này khi chạy, nhưng không ai có thể xem lại giá trị gốc.

1. **Mở trang GitHub repo:**
   - Vào GitHub → repository `my-web-app` của bạn

2. **Vào phần Settings:**
   - Bấm tab **"Settings"** (Cài đặt) ở thanh trên cùng của repo
   - ⚠️ Đây là Settings của **repo**, không phải Settings của tài khoản GitHub

3. **Tìm mục Secrets:**
   - Ở menu bên trái, bấm **"Secrets and variables"** → **"Actions"**

4. **Thêm secret thứ nhất — API Token:**
   - Bấm nút **"New repository secret"**
   - **Name:** `CLOUDFLARE_API_TOKEN`
   - **Secret:** Dán API Token bạn đã copy ở Bước 2.1
   - Bấm **"Add secret"**

5. **Thêm secret thứ hai — Account ID:**
   - Bấm **"New repository secret"** lần nữa
   - **Name:** `CLOUDFLARE_ACCOUNT_ID`
   - **Secret:** Dán Account ID bạn đã copy ở Bước 2.2
   - Bấm **"Add secret"**

Sau khi thêm xong, bạn sẽ thấy 2 secrets trong danh sách:
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

> 💡 Bạn chỉ cần làm bước này **một lần duy nhất**. Sau đó, GitHub Actions sẽ tự động dùng secrets này mỗi khi chạy.

---

### Bước 2.4: Tạo file GitHub Actions workflow

Bây giờ, bạn cần tạo một file cấu hình để nói cho GitHub biết "khi nào push code, hãy làm gì".

#### a) Tạo thư mục và file

Trong Terminal, chạy:

```bash
cd ~/my-web-app
mkdir -p .github/workflows
```

> 📖 `mkdir -p` = tạo thư mục, bao gồm cả thư mục cha nếu chưa có.

#### b) Tạo file workflow

Tạo file `.github/workflows/deploy.yml` với nội dung sau. Bạn có thể dùng VS Code / Cursor để tạo file, hoặc chạy lệnh:

```yaml
name: Deploy to Cloudflare Workers

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    name: Deploy
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Bun
        uses: oven-sh/setup-bun@v2

      - name: Install dependencies
        run: bun install

      - name: Build project
        run: bunx astro build

      - name: Deploy to Cloudflare Workers
        uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          command: deploy
```

> 📖 **Giải thích từng phần:**
>
> | Phần | Ý nghĩa |
> |---|---|
> | `name: Deploy to Cloudflare Workers` | Tên của workflow — hiển thị trên GitHub |
> | `on: push: branches: [main]` | Chạy workflow mỗi khi push code lên nhánh `main` |
> | `runs-on: ubuntu-latest` | Chạy trên máy ảo Ubuntu (miễn phí của GitHub) |
> | `actions/checkout@v4` | Tải code từ repo xuống máy ảo |
> | `oven-sh/setup-bun@v2` | Cài đặt Bun (trình quản lý package) |
> | `bun install` | Cài đặt các thư viện cần thiết |
> | `bunx astro build` | Biên dịch code Astro thành file tĩnh |
> | `cloudflare/wrangler-action@v3` | Dùng Wrangler để deploy lên Cloudflare Workers |
> | `${{ secrets.CLOUDFLARE_API_TOKEN }}` | Đọc API Token từ GitHub Secrets (bảo mật) |
> | `${{ secrets.CLOUDFLARE_ACCOUNT_ID }}` | Đọc Account ID từ GitHub Secrets |

> ⚠️ **Lưu ý:** Cú pháp `${{ secrets.XXX }}` là cú pháp riêng của GitHub Actions — hệ thống sẽ tự thay thế bằng giá trị thực khi chạy. Bạn **KHÔNG cần** thay đổi gì trong phần này — hãy giữ nguyên y hệt.

---

### Bước 2.5: Push và kiểm tra

#### a) Commit và push file workflow

```bash
git add .github/workflows/deploy.yml
git commit -m "Add GitHub Actions deploy workflow"
git push
```

#### b) Xem workflow chạy trên GitHub

1. Vào **GitHub** → repository `my-web-app`
2. Bấm tab **"Actions"** ở thanh trên cùng
3. Bạn sẽ thấy workflow **"Deploy to Cloudflare Workers"** đang chạy (biểu tượng vàng 🟡)
4. Bấm vào để xem chi tiết từng bước
5. Đợi vài phút — khi tất cả các bước có dấu ✅ xanh, deploy thành công!

#### c) Kiểm tra website

Mở website của bạn (ví dụ: `https://my-web-app.your-subdomain.workers.dev`) — bạn sẽ thấy phiên bản mới nhất.

---

### Xử lý lỗi thường gặp

#### ❌ Lỗi "Authentication error" hoặc "Unauthorized"

**Nguyên nhân:** API Token sai hoặc chưa thêm vào GitHub Secrets.

**Cách sửa:**
1. Kiểm tra lại tên secret: phải đúng là `CLOUDFLARE_API_TOKEN` (viết hoa, có gạch dưới)
2. Tạo API Token mới trên Cloudflare nếu cần
3. Cập nhật secret trên GitHub (xoá cái cũ, thêm cái mới)

#### ❌ Lỗi "Worker not found"

**Nguyên nhân:** Tên Worker trong `wrangler.toml` không khớp với Worker trên Cloudflare.

**Cách sửa:** Mở file `wrangler.toml` (hoặc `wrangler.json`) và kiểm tra giá trị `name`. Đảm bảo nó trùng với tên Worker trên Cloudflare Dashboard.

#### ❌ Lỗi "Build failed"

**Nguyên nhân:** Lệnh build bị lỗi — có thể do code có lỗi cú pháp.

**Cách sửa:**
1. Chạy `bun run build` trên máy local để xem lỗi chi tiết
2. Sửa lỗi, commit và push lại

---

## Quy trình làm việc hàng ngày (Sau khi cài đặt xong)

Sau khi đã cài đặt xong một trong hai phương pháp, quy trình hàng ngày của bạn cực kỳ đơn giản:

```
1. Mở code trong VS Code / Cursor
2. Chỉnh sửa code (thêm trang mới, sửa nội dung, v.v.)
3. Mở Terminal, chạy 3 lệnh:

   git add .
   git commit -m "Mô tả thay đổi"
   git push

4. Xong! Website tự động cập nhật sau 1-2 phút ✅
```

Bạn **không cần** mở Cloudflare Dashboard, **không cần** chạy `wrangler deploy`, **không cần** làm gì thêm. Mọi thứ diễn ra tự động!

---

## 🤖 Prompt thử với Copilot

Bạn có thể dùng các prompt sau với GitHub Copilot (hoặc AI assistant khác) để tìm hiểu thêm hoặc tuỳ chỉnh:

> **Prompt 1:**
> "Tạo file GitHub Actions workflow để tự động deploy dự án Astro lên Cloudflare Workers khi push code"

> **Prompt 2:**
> "Giải thích cách Cloudflare Workers Builds hoạt động"

> **Prompt 3:**
> "Thêm step chạy test trước khi deploy trong GitHub Actions workflow"

---

## Tóm tắt

| Bạn đã học được | Chi tiết |
|---|---|
| ✅ Đẩy code lên GitHub | `git add`, `git commit`, `git push` |
| ✅ Workers Builds | Kết nối GitHub → Cloudflare qua Dashboard |
| ✅ GitHub Actions | Tạo file workflow YAML để tự động deploy |
| ✅ Preview URLs | Xem trước thay đổi trên nhánh khác `main` |
| ✅ Bảo mật | Dùng GitHub Secrets để lưu API Token |

> 🎉 **Chúc mừng!** Website của bạn giờ đã có hệ thống tự động deploy chuyên nghiệp — giống như cách các công ty công nghệ hàng đầu vận hành!