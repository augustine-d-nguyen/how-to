# Bước 8: Thêm D1 Database & KV Storage

> **Mục tiêu:** Sau bài này, bạn sẽ biết cách tạo cơ sở dữ liệu SQL (D1) và bộ nhớ Key-Value (KV) trên Cloudflare, kết nối chúng vào dự án Astro, và sử dụng trong code để lưu trữ dữ liệu thực tế.

---

## 📖 Tổng quan

Ở các bước trước, bạn đã có một web app Astro + Svelte chạy trên Cloudflare Workers. Nhưng web app đó chỉ hiển thị nội dung **tĩnh** — nghĩa là dữ liệu được viết cứng trong code.

Để web app của bạn trở nên **"sống"** — ví dụ: lưu bài viết, đếm lượt truy cập, quản lý người dùng — bạn cần **nơi lưu trữ dữ liệu**. Cloudflare cung cấp 2 loại lưu trữ miễn phí:

```
Astro SSR Page (trang web của bạn)
  │
  ├── env.DB ──────→ 🗄️ D1 Database (SQL queries)
  │                   Lưu dữ liệu có cấu trúc: bài viết, người dùng, sản phẩm...
  │
  ├── env.MY_KV ───→ 📦 KV Storage (key-value)
  │                   Lưu dữ liệu đơn giản: cài đặt, cache, bộ đếm...
  │
  └── env.ASSETS ──→ 📁 Static Files (images, CSS, JS)
                     Các file tĩnh: hình ảnh, CSS, JavaScript...
```

Hãy cùng tìm hiểu từng loại nhé!

---

## 1. D1 Database (Cơ sở dữ liệu SQL)

### 1.1 D1 là gì?

**D1** là cơ sở dữ liệu SQL của Cloudflare. Bạn có thể hiểu nôm na thế này:

- **D1** giống như một **bảng tính Excel trên đám mây**, nhưng mạnh mẽ hơn rất nhiều
- Bên trong D1, dữ liệu được tổ chức thành **bảng** (table), mỗi bảng có **hàng** (row) và **cột** (column)
- Bạn dùng ngôn ngữ **SQL** để đọc/ghi dữ liệu — đừng lo, AI sẽ viết SQL giúp bạn!

**Ví dụ trực quan:**

```
Bảng "posts" (bài viết):
┌────┬──────────────────────┬─────────────────────────────┬─────────────────────┐
│ id │ title                │ content                     │ created_at          │
├────┼──────────────────────┼─────────────────────────────┼─────────────────────┤
│  1 │ Bài viết đầu tiên    │ Xin chào! Đây là bài đầu.  │ 2026-01-15 10:30:00 │
│  2 │ Hướng dẫn Astro      │ Astro là framework tuyệt... │ 2026-01-16 14:20:00 │
└────┴──────────────────────┴─────────────────────────────┴─────────────────────┘
```

**Gói miễn phí (Free tier) rất hào phóng:**

| Tài nguyên | Giới hạn miễn phí |
|---|---|
| Dung lượng lưu trữ | **5 GB** |
| Số lần đọc dữ liệu | **5 triệu dòng/ngày** |
| Số lần ghi dữ liệu | **100,000 dòng/ngày** |

> 💡 **Dùng D1 cho:** dữ liệu người dùng, bài viết blog, danh sách sản phẩm, đơn hàng, bình luận — bất cứ thứ gì có **cấu trúc bảng**.

---

### 1.2 Tạo D1 Database

Mở **Terminal** trong Zed (nhấn `` Ctrl + ` ``) và chạy lệnh sau:

```
bunx wrangler d1 create my-web-app-db
```

> 📝 **Giải thích lệnh:**
> - `bunx wrangler` — chạy công cụ Wrangler của Cloudflare
> - `d1 create` — tạo mới một database D1
> - `my-web-app-db` — tên database bạn muốn đặt (có thể đổi tên khác)

**Kết quả sẽ hiển thị tương tự thế này:**

```
✅ Successfully created DB 'my-web-app-db'

[[d1_databases]]
binding = "DB"
database_name = "my-web-app-db"
database_id = "abc123de-f456-7890-ghij-klmn12345678"
```

> ⚠️ **QUAN TRỌNG:** Dòng `database_id` là mã định danh duy nhất cho database của bạn. Mỗi người sẽ có một mã khác nhau. **Hãy copy lại giá trị này** — bạn sẽ cần nó ở bước tiếp theo.

**Wrangler có thể hỏi bạn:**

```
Would you like to add the binding to your wrangler.jsonc? (y/n)
```

👉 Nhấn **`y`** rồi **Enter** — Wrangler sẽ tự động thêm cấu hình vào file `wrangler.jsonc` cho bạn.

Nếu Wrangler đã tự động thêm rồi, bạn có thể bỏ qua bước 1.3. Nếu chưa (hoặc bạn muốn kiểm tra lại), hãy làm theo bước 1.3.

---

### 1.3 Thêm binding vào wrangler.jsonc

> 🔑 **Binding là gì?** "Binding" (kết nối) là cách Cloudflare nói: "Cho phép code của bạn truy cập vào tài nguyên này." Nếu không có binding, code sẽ không biết database nằm ở đâu.

Mở file `wrangler.jsonc` trong thư mục gốc của dự án. Ở bước 05, file này đã có nội dung cơ bản. Bây giờ bạn cần **thêm** phần `d1_databases` vào.

**Trước khi thêm** (file hiện tại từ bước 05 có thể trông như thế này):

```
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "my-web-app",
  "main": "./dist/_worker.js",
  "compatibility_date": "2026-01-01",
  "compatibility_flags": ["nodejs_compat"],
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS"
  }
}
```

**Sau khi thêm D1** — thêm phần `d1_databases` ngay sau phần `assets`:

```
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "my-web-app",
  "main": "./dist/_worker.js",
  "compatibility_date": "2026-01-01",
  "compatibility_flags": ["nodejs_compat"],
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS"
  },
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "my-web-app-db",
      "database_id": "abc123de-f456-7890-ghij-klmn12345678"
    }
  ]
}
```

> ⚠️ **Nhớ thay `database_id`** bằng mã thật mà bạn nhận được ở bước 1.2! Mã `abc123de-f456-7890-ghij-klmn12345678` chỉ là ví dụ.

> 📝 **Giải thích từng dòng:**
> - `"binding": "DB"` — tên biến bạn sẽ dùng trong code để truy cập database. Giống như đặt biệt danh cho database.
> - `"database_name": "my-web-app-db"` — tên database bạn đã tạo ở bước 1.2
> - `"database_id": "..."` — mã định danh duy nhất, Cloudflare dùng để biết đúng database nào

---

### 1.4 Tạo schema (cấu trúc bảng)

> 🔑 **Schema là gì?** Schema là "bản thiết kế" cho database — nó mô tả database của bạn có những bảng nào, mỗi bảng có những cột nào. Giống như bạn kẻ tiêu đề cho bảng tính Excel trước khi nhập dữ liệu vậy.

Tạo file mới tên `schema.sql` **ở thư mục gốc** của dự án (cùng cấp với `wrangler.jsonc`):

**Cách tạo trong Zed:**
1. Nhấn `Ctrl + N` để tạo file mới
2. Nhấn `Ctrl + S`, đặt tên là `schema.sql`
3. Lưu vào thư mục gốc của dự án

**Nội dung file `schema.sql`:**

```
-- Xóa bảng cũ nếu tồn tại (để bắt đầu lại từ đầu)
DROP TABLE IF EXISTS posts;

-- Tạo bảng "posts" (bài viết)
CREATE TABLE IF NOT EXISTS posts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  content TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Thêm dữ liệu mẫu
INSERT INTO posts (title, content) VALUES
  ('Bài viết đầu tiên', 'Xin chào! Đây là bài viết đầu tiên trên web app của mình.'),
  ('Hướng dẫn Astro', 'Astro là framework tuyệt vời cho việc xây dựng web app hiện đại.');
```

> 📝 **Giải thích SQL (đừng lo, bạn không cần thuộc!):**
>
> | Lệnh SQL | Ý nghĩa |
> |---|---|
> | `DROP TABLE IF EXISTS posts` | Xóa bảng `posts` nếu nó đã tồn tại (để làm lại từ đầu) |
> | `CREATE TABLE IF NOT EXISTS posts (...)` | Tạo bảng tên `posts` nếu chưa có |
> | `id INTEGER PRIMARY KEY AUTOINCREMENT` | Cột `id` — số tự động tăng, dùng để phân biệt từng bài viết |
> | `title TEXT NOT NULL` | Cột `title` — tiêu đề bài viết, bắt buộc phải có |
> | `content TEXT NOT NULL` | Cột `content` — nội dung bài viết, bắt buộc phải có |
> | `created_at DATETIME DEFAULT CURRENT_TIMESTAMP` | Cột `created_at` — ngày giờ tạo, tự động lấy thời điểm hiện tại |
> | `INSERT INTO posts (...) VALUES (...)` | Thêm dữ liệu mẫu vào bảng |

---

### 1.5 Chạy schema (tạo bảng trong database)

Bạn cần "chạy" file `schema.sql` để D1 thực sự tạo bảng và thêm dữ liệu. Có 2 cách:

#### 🖥️ Chạy trên máy (local) — dùng để test

```
bunx wrangler d1 execute my-web-app-db --local --file=./schema.sql
```

> Lệnh này chạy schema trên **database giả lập** ở máy bạn. Dữ liệu chỉ tồn tại trên máy bạn, không ảnh hưởng đến database thật trên Cloudflare. Rất an toàn để thử nghiệm!

**Kết quả mong đợi:**

```
🌀 Executing on local database my-web-app-db from ./schema.sql
🌀 To execute on your remote database, add a --remote flag to your wrangler command.
```

#### ☁️ Chạy trên Cloudflare (remote) — dùng khi sẵn sàng lên thật

```
bunx wrangler d1 execute my-web-app-db --remote --file=./schema.sql
```

> ⚠️ Lệnh này chạy schema trên **database thật** trên Cloudflare. Dữ liệu sẽ **tồn tại thật** và web app trên internet sẽ sử dụng dữ liệu này. Chỉ chạy khi bạn đã kiểm tra kỹ trên local!

**Wrangler có thể hỏi xác nhận:**

```
About to execute a SQL file on your remote database 'my-web-app-db'.
Are you sure? (y/n)
```

👉 Nhấn **`y`** rồi **Enter** để xác nhận.

---

### 1.6 Sử dụng D1 trong Astro

Bây giờ đến phần thú vị nhất — hiển thị dữ liệu từ database lên trang web!

Tạo file mới `src/pages/posts.astro`:

**Cách tạo trong Zed:**
1. Trong cây thư mục bên trái, click chuột phải vào thư mục `src/pages/`
2. Chọn **New File**
3. Đặt tên `posts.astro`

**Nội dung file `src/pages/posts.astro`:**

```
---
// Lấy đối tượng database từ môi trường Cloudflare
const db = Astro.locals.runtime.env.DB;

// Truy vấn tất cả bài viết, sắp xếp bài mới nhất lên đầu
const { results } = await db
  .prepare("SELECT * FROM posts ORDER BY created_at DESC")
  .all();
---

<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Bài viết</title>
    <style>
      body {
        font-family: sans-serif;
        max-width: 700px;
        margin: 40px auto;
        padding: 0 20px;
        background: #f9fafb;
        color: #1f2937;
      }
      h1 {
        color: #4f46e5;
      }
      article {
        background: white;
        padding: 20px;
        margin-bottom: 16px;
        border-radius: 8px;
        box-shadow: 0 1px 3px rgba(0,0,0,0.1);
      }
      article h2 {
        margin-top: 0;
        color: #1e40af;
      }
      article p {
        color: #4b5563;
        line-height: 1.6;
      }
      .meta {
        font-size: 0.85rem;
        color: #9ca3af;
      }
    </style>
  </head>
  <body>
    <h1>📝 Bài viết</h1>
    <p>Danh sách bài viết từ D1 Database:</p>

    {results.map((post: any) => (
      <article>
        <h2>{post.title}</h2>
        <p>{post.content}</p>
        <span class="meta">🕐 {post.created_at}</span>
      </article>
    ))}

    {results.length === 0 && (
      <p>Chưa có bài viết nào. Hãy thêm dữ liệu vào database!</p>
    )}

    <p><a href="/">← Về trang chủ</a></p>
  </body>
</html>
```

> 📝 **Giải thích code:**
>
> | Dòng code | Ý nghĩa |
> |---|---|
> | `Astro.locals.runtime.env.DB` | Truy cập database D1 thông qua binding tên `DB` (đã cấu hình trong `wrangler.jsonc`) |
> | `.prepare("SELECT * FROM posts ...")` | Chuẩn bị câu lệnh SQL để lấy tất cả bài viết |
> | `ORDER BY created_at DESC` | Sắp xếp theo ngày tạo, bài mới nhất lên đầu |
> | `.all()` | Lấy tất cả kết quả |
> | `results.map(...)` | Lặp qua từng bài viết và hiển thị lên trang |

#### Thử nghiệm trên máy

Chạy lệnh sau để xem trang web ở máy local:

```
bun run dev
```

Mở trình duyệt và truy cập: **http://localhost:4321/posts**

Bạn sẽ thấy danh sách 2 bài viết mẫu mà bạn đã thêm ở bước 1.5! 🎉

---

## 2. KV Storage (Bộ nhớ Key-Value)

### 2.1 KV là gì?

**KV (Key-Value)** là bộ nhớ lưu trữ dạng **khóa-giá trị** của Cloudflare. Hãy tưởng tượng nó như một **cuốn từ điển**:

- Bạn tra từ (key) → nhận nghĩa (value)
- Ví dụ: tra `"site_name"` → nhận `"Web App Của Tôi"`
- Ví dụ: tra `"visit_count"` → nhận `"1234"`

```
KV Storage (giống cuốn từ điển):
┌──────────────────┬──────────────────────────┐
│ Key (khóa)       │ Value (giá trị)          │
├──────────────────┼──────────────────────────┤
│ site_name        │ Web App Của Tôi          │
│ visit_count      │ 1234                     │
│ theme            │ dark                     │
│ maintenance_mode │ false                    │
└──────────────────┴──────────────────────────┘
```

**So sánh D1 vs KV:**

| Tiêu chí | D1 Database | KV Storage |
|---|---|---|
| Kiểu dữ liệu | Bảng có nhiều cột (SQL) | Đơn giản: 1 key → 1 value |
| Tốc độ đọc | Nhanh | **Cực nhanh** (được cache toàn cầu) |
| Phù hợp cho | Dữ liệu phức tạp: bài viết, người dùng | Dữ liệu đơn giản: cài đặt, cache, bộ đếm |
| Truy vấn | Linh hoạt (SQL: WHERE, JOIN, ORDER BY...) | Chỉ đọc/ghi theo key |

**Gói miễn phí (Free tier):**

| Tài nguyên | Giới hạn miễn phí |
|---|---|
| Số lần đọc | **100,000 lần/ngày** |
| Số lần ghi | **1,000 lần/ngày** |
| Dung lượng mỗi value | Tối đa **25 MB** |

> 💡 **Dùng KV cho:** cài đặt trang web, cache dữ liệu, session người dùng, feature flags (bật/tắt tính năng), bộ đếm lượt truy cập.

---

### 2.2 Tạo KV Namespace

> 🔑 **Namespace là gì?** "Namespace" giống như một "cuốn từ điển" riêng. Bạn có thể tạo nhiều namespace cho các mục đích khác nhau. Ví dụ: một namespace cho cài đặt, một namespace cho cache.

Mở Terminal và chạy:

```
bunx wrangler kv namespace create MY_KV
```

> 📝 **Giải thích lệnh:**
> - `kv namespace create` — tạo mới một KV namespace
> - `MY_KV` — tên binding (biệt danh) bạn sẽ dùng trong code

**Kết quả hiển thị tương tự:**

```
🌀 Creating namespace with title "my-web-app-MY_KV"
✅ Success!
Add the following to your configuration file in your kv_namespaces array:

{
  "kv_namespaces": [
    {
      "binding": "MY_KV",
      "id": "abcd1234efgh5678ijkl9012mnop3456"
    }
  ]
}
```

> ⚠️ **QUAN TRỌNG:** Hãy copy lại giá trị `id` — bạn sẽ cần nó ở bước tiếp theo. Mỗi người sẽ có một mã `id` khác nhau!

---

### 2.3 Thêm binding vào wrangler.jsonc

Mở file `wrangler.jsonc` và thêm phần `kv_namespaces`. Kết hợp với D1 đã thêm ở bước 1.3:

```
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "my-web-app",
  "main": "./dist/_worker.js",
  "compatibility_date": "2026-01-01",
  "compatibility_flags": ["nodejs_compat"],
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS"
  },
  "d1_databases": [
    {
      "binding": "DB",
      "database_name": "my-web-app-db",
      "database_id": "abc123de-f456-7890-ghij-klmn12345678"
    }
  ],
  "kv_namespaces": [
    {
      "binding": "MY_KV",
      "id": "abcd1234efgh5678ijkl9012mnop3456"
    }
  ]
}
```

> ⚠️ **Nhớ thay các giá trị `database_id` và `id`** bằng mã thật mà bạn nhận được ở bước 1.2 và 2.2!

---

### 2.4 Sử dụng KV trong Astro

Hãy tạo một trang hiển thị thông tin trang web và đếm lượt truy cập bằng KV!

Tạo file mới `src/pages/stats.astro`:

```
---
// Lấy đối tượng KV từ môi trường Cloudflare
const kv = Astro.locals.runtime.env.MY_KV;

// Đọc tên trang web từ KV (nếu chưa có thì dùng giá trị mặc định)
const siteName = (await kv.get("site_name")) || "My Web App";

// Đếm lượt truy cập:
// 1. Đọc số lượt hiện tại
const currentCount = await kv.get("visit_count");
// 2. Tăng thêm 1
const newCount = String(Number(currentCount || "0") + 1);
// 3. Ghi lại số mới
await kv.put("visit_count", newCount);

// Đọc theme (giao diện) — mặc định là "light"
const theme = (await kv.get("theme")) || "light";
---

<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Thống kê - {siteName}</title>
    <style>
      body {
        font-family: sans-serif;
        max-width: 600px;
        margin: 40px auto;
        padding: 0 20px;
        background: #f0fdf4;
        color: #1f2937;
      }
      h1 {
        color: #16a34a;
      }
      .stat-card {
        background: white;
        padding: 20px;
        margin-bottom: 12px;
        border-radius: 8px;
        box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        display: flex;
        justify-content: space-between;
        align-items: center;
      }
      .stat-card .label {
        color: #6b7280;
      }
      .stat-card .value {
        font-size: 1.3rem;
        font-weight: bold;
        color: #16a34a;
      }
    </style>
  </head>
  <body>
    <h1>📊 Thống kê trang web</h1>
    <p>Dữ liệu được lưu trong KV Storage:</p>

    <div class="stat-card">
      <span class="label">🏷️ Tên trang web</span>
      <span class="value">{siteName}</span>
    </div>

    <div class="stat-card">
      <span class="label">👁️ Lượt truy cập</span>
      <span class="value">{newCount}</span>
    </div>

    <div class="stat-card">
      <span class="label">🎨 Giao diện</span>
      <span class="value">{theme}</span>
    </div>

    <p style="margin-top: 24px; color: #6b7280; font-size: 0.9rem;">
      💡 Mỗi lần bạn tải lại trang này, lượt truy cập sẽ tăng thêm 1.
      Thử nhấn F5 xem!
    </p>

    <p><a href="/">← Về trang chủ</a></p>
  </body>
</html>
```

> 📝 **Giải thích các thao tác KV:**
>
> | Thao tác | Code | Ý nghĩa |
> |---|---|---|
> | **Đọc** (get) | `await kv.get("site_name")` | Đọc giá trị ứng với key `"site_name"` |
> | **Ghi** (put) | `await kv.put("visit_count", "123")` | Ghi giá trị `"123"` vào key `"visit_count"` |
> | **Xóa** (delete) | `await kv.delete("old_key")` | Xóa key `"old_key"` khỏi KV |

> ⚠️ **Lưu ý:** Giá trị trong KV luôn là **chuỗi văn bản** (string). Nếu bạn muốn lưu số, phải chuyển thành chuỗi bằng `String(123)`. Khi đọc ra, chuyển lại bằng `Number("123")`.

---

### 2.5 Quản lý KV qua dòng lệnh (CLI)

Bạn có thể đọc/ghi dữ liệu KV trực tiếp từ Terminal mà không cần viết code. Rất tiện để thiết lập dữ liệu ban đầu!

#### ✏️ Ghi giá trị

```
bunx wrangler kv key put --binding=MY_KV "site_name" "Web App Của Tôi"
```

> Lệnh này ghi giá trị `"Web App Của Tôi"` vào key `"site_name"`.

Thêm vài giá trị nữa:

```
bunx wrangler kv key put --binding=MY_KV "theme" "dark"
```

```
bunx wrangler kv key put --binding=MY_KV "visit_count" "0"
```

#### 📖 Đọc giá trị

```
bunx wrangler kv key get --binding=MY_KV "site_name" --text
```

**Kết quả:**

```
Web App Của Tôi
```

> 📝 Flag `--text` giúp hiển thị giá trị dưới dạng văn bản thuần. Nếu không có flag này, kết quả có thể hiển thị dưới dạng binary.

#### 📋 Liệt kê tất cả key

```
bunx wrangler kv key list --binding=MY_KV
```

**Kết quả:**

```
[
  { "name": "site_name" },
  { "name": "theme" },
  { "name": "visit_count" }
]
```

> 💡 **Mẹo:** Các lệnh KV mặc định thao tác trên dữ liệu **remote** (trên Cloudflare). Thêm `--local` nếu bạn muốn thao tác trên dữ liệu giả lập ở máy local.

---

## 3. Cấu hình hoàn chỉnh wrangler.jsonc

Đây là file `wrangler.jsonc` **đầy đủ** sau khi thêm cả D1 và KV, kết hợp với cấu hình Workers từ bước 05:

```
{
  // Schema giúp trình soạn thảo gợi ý và kiểm tra lỗi
  "$schema": "node_modules/wrangler/config-schema.json",

  // Tên ứng dụng trên Cloudflare
  "name": "my-web-app",

  // File chính của ứng dụng (do Astro build ra)
  "main": "./dist/_worker.js",

  // Phiên bản API Cloudflare Workers
  "compatibility_date": "2026-01-01",
  "compatibility_flags": ["nodejs_compat"],

  // Cấu hình file tĩnh (hình ảnh, CSS, JS)
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS"
  },

  // 🗄️ D1 Database — cơ sở dữ liệu SQL
  "d1_databases": [
    {
      "binding": "DB",                                      // Tên biến trong code
      "database_name": "my-web-app-db",                     // Tên database
      "database_id": "abc123de-f456-7890-ghij-klmn12345678" // ⚠️ Thay bằng ID thật
    }
  ],

  // 📦 KV Storage — bộ nhớ key-value
  "kv_namespaces": [
    {
      "binding": "MY_KV",                              // Tên biến trong code
      "id": "abcd1234efgh5678ijkl9012mnop3456"         // ⚠️ Thay bằng ID thật
    }
  ]
}
```

> ⚠️ **Nhắc lại lần cuối:** Hãy thay tất cả các giá trị ID ví dụ bằng ID thật mà bạn nhận được khi chạy lệnh tạo D1 và KV!

---

## 4. Type Safety (Gợi ý kiểu dữ liệu cho TypeScript)

> 🔑 **Phần này dành cho ai?** Nếu dự án của bạn sử dụng TypeScript (mặc định trong Astro), việc khai báo kiểu dữ liệu giúp trình soạn thảo **gợi ý code thông minh hơn** và **phát hiện lỗi sớm**. Copilot cũng sẽ viết code chính xác hơn khi có thông tin kiểu dữ liệu.

Tạo hoặc cập nhật file `src/env.d.ts` trong dự án:

```
/// <reference types="astro/client" />

// Khai báo kiểu dữ liệu cho các binding Cloudflare
interface Env {
  // D1 Database — dùng cho truy vấn SQL
  DB: D1Database;

  // KV Storage — dùng cho dữ liệu key-value
  MY_KV: KVNamespace;

  // Static Assets — file tĩnh (hình ảnh, CSS, JS)
  ASSETS: Fetcher;
}
```

> 📝 **Giải thích:**
>
> | Khai báo | Ý nghĩa |
> |---|---|
> | `DB: D1Database` | Cho TypeScript biết `env.DB` là một D1 database, hỗ trợ `.prepare()`, `.batch()`, v.v. |
> | `MY_KV: KVNamespace` | Cho TypeScript biết `env.MY_KV` là KV storage, hỗ trợ `.get()`, `.put()`, `.delete()` |
> | `ASSETS: Fetcher` | Cho TypeScript biết `env.ASSETS` dùng để truy cập file tĩnh |

Sau khi thêm file này, khi bạn gõ `Astro.locals.runtime.env.` trong bất kỳ file `.astro` nào, trình soạn thảo sẽ tự động gợi ý `DB`, `MY_KV`, và `ASSETS` — rất tiện!

---

## 5. Cấu trúc thư mục sau khi hoàn thành

Sau bài này, dự án của bạn sẽ có cấu trúc như sau:

```
my-web-app/
├── src/
│   ├── env.d.ts              ← Khai báo kiểu dữ liệu (mới)
│   ├── pages/
│   │   ├── index.astro       ← Trang chủ
│   │   ├── posts.astro       ← Trang bài viết từ D1 (mới)
│   │   └── stats.astro       ← Trang thống kê từ KV (mới)
│   └── ...
├── schema.sql                ← Schema database D1 (mới)
├── wrangler.jsonc            ← Cấu hình Workers + D1 + KV (cập nhật)
├── astro.config.mjs
├── package.json
└── ...
```

---

## 6. Kiểm tra tổng thể

Hãy chạy các lệnh sau để đảm bảo mọi thứ hoạt động:

**Bước 1:** Chạy schema trên local (nếu chưa chạy):

```
bunx wrangler d1 execute my-web-app-db --local --file=./schema.sql
```

**Bước 2:** Khởi động dev server:

```
bun run dev
```

**Bước 3:** Mở trình duyệt và kiểm tra:

| Trang | URL | Kết quả mong đợi |
|---|---|---|
| Trang chủ | http://localhost:4321/ | Trang chủ hiển thị bình thường |
| Bài viết (D1) | http://localhost:4321/posts | Hiển thị 2 bài viết mẫu |
| Thống kê (KV) | http://localhost:4321/stats | Hiển thị bộ đếm lượt truy cập |

> 💡 **Mẹo:** Tải lại trang `/stats` vài lần (nhấn F5) — bạn sẽ thấy số lượt truy cập tăng dần. Đó là KV đang hoạt động!

---

## 7. Deploy lên Cloudflare

Khi đã kiểm tra xong trên local, đẩy code lên GitHub để GitHub Actions tự động deploy (đã cấu hình ở bước 06):

```
git add .
git commit -m "Thêm D1 database và KV storage"
git push
```

Sau khi deploy xong, nhớ **chạy schema trên remote** để database thật có dữ liệu:

```
bunx wrangler d1 execute my-web-app-db --remote --file=./schema.sql
```

Truy cập web app trên internet và kiểm tra trang `/posts` và `/stats` nhé! 🎉

---

## 🤖 Prompt thử với Copilot

Sau khi hoàn thành bài này, bạn có thể thử yêu cầu Copilot viết thêm tính năng bằng các prompt sau. Copy và dán vào Copilot chat trong Zed:

---

**Prompt 1 — API endpoint lấy bài viết:**

```
Tạo API endpoint /api/posts để lấy danh sách bài viết từ D1 database.
Trả về JSON. File đặt tại src/pages/api/posts.ts.
Database binding là env.DB, bảng "posts" có các cột: id, title, content, created_at.
```

---

**Prompt 2 — Form thêm bài viết mới:**

```
Tạo form thêm bài viết mới và lưu vào D1, sử dụng context7 để tra cứu Astro API mới nhất.
Tạo trang src/pages/new-post.astro có form với 2 trường: title và content.
Khi submit form, lưu bài viết vào bảng "posts" trong D1 database (binding: env.DB).
Sau khi lưu thành công, chuyển hướng về trang /posts.
```

---

**Prompt 3 — Bộ đếm lượt truy cập:**

```
Tạo hệ thống đếm lượt truy cập trang web sử dụng KV storage.
Tạo component src/components/VisitCounter.astro.
Mỗi khi trang được tải, tăng giá trị "total_visits" trong KV (binding: env.MY_KV) lên 1.
Hiển thị tổng số lượt truy cập trên trang.
```

---

**Prompt 4 — Schema quản lý người dùng:**

```
Tạo schema SQL cho hệ thống quản lý người dùng đơn giản với D1.
Cần các bảng: users (id, username, email, created_at) và user_profiles (user_id, display_name, bio, avatar_url).
Thêm 3 người dùng mẫu với dữ liệu tiếng Việt.
Lưu vào file schema-users.sql.
```

---

> 💡 **Mẹo khi dùng Copilot:** Luôn mô tả rõ ràng **binding name** (`env.DB`, `env.MY_KV`), **tên bảng**, và **tên cột**. Copilot sẽ viết code chính xác hơn khi có đầy đủ thông tin!

---

## 📖 Tổng kết

Trong bài này, bạn đã học được:

| Nội dung | Trạng thái |
|---|---|
| D1 là gì và khi nào dùng | ✅ |
| Tạo D1 database bằng Wrangler CLI | ✅ |
| Viết schema SQL và chạy trên local/remote | ✅ |
| Truy vấn D1 trong trang Astro | ✅ |
| KV là gì và khi nào dùng | ✅ |
| Tạo KV namespace bằng Wrangler CLI | ✅ |
| Đọc/ghi KV trong trang Astro | ✅ |
| Quản lý KV qua dòng lệnh | ✅ |
| Cấu hình wrangler.jsonc đầy đủ | ✅ |
| Type Safety với TypeScript | ✅ |

🎉 **Chúc mừng!** Web app của bạn giờ đã có khả năng **lưu trữ dữ liệu thực sự**. Từ đây, bạn có thể xây dựng blog, cửa hàng online, ứng dụng quản lý — tất cả đều miễn phí trên Cloudflare!