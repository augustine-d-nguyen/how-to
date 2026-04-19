# Bước 6: Khởi tạo dự án Astro + Svelte SSR trên Cloudflare Workers

> **Mục tiêu:** Tạo một web app hoàn chỉnh với Astro + Svelte, chạy Server-Side Rendering (SSR) trên Cloudflare Workers — từ khởi tạo project đến deploy lên internet.

---

## 📋 Yêu cầu trước khi bắt đầu

Bạn cần hoàn thành các bước trước đó:

- ✅ [Bước 1: Cài đặt WSL Ubuntu & công cụ](01-setup-wsl-ubuntu.md) — đã có Bun và Wrangler
- ✅ [Bước 4: Tạo tài khoản Cloudflare](05-cloudflare-account.md) — đã đăng nhập Wrangler

Kiểm tra nhanh bằng cách mở **WSL Ubuntu terminal** và chạy:

```
bun --version
```

```
wrangler --version
```

Nếu cả hai đều hiện ra số phiên bản (ví dụ `1.x.x` và `3.x.x`) thì bạn đã sẵn sàng! 🎉

---

## 1. Tạo dự án Astro mới

### 1.1. Mở WSL Ubuntu terminal

Trên Windows, bạn mở terminal bằng một trong các cách sau:

- **Cách 1:** Nhấn phím `Windows`, gõ `Ubuntu`, nhấn Enter
- **Cách 2:** Mở **Windows Terminal**, chọn tab **Ubuntu**

Sau khi terminal mở ra, bạn sẽ thấy dấu nhắc lệnh kiểu như:

```
your-username@your-pc:~$
```

### 1.2. Di chuyển về thư mục gốc (home)

Gõ lệnh sau rồi nhấn **Enter**:

```
cd ~
```

> 💡 **Giải thích cho người mới:**
> - `cd` = **c**hange **d**irectory = chuyển đến thư mục khác
> - `~` = thư mục "nhà" của bạn trong Linux, thường là `/home/your-username`
> - Đây là nơi an toàn để tạo các dự án mới

### 1.3. Tạo project với Cloudflare CLI

Gõ lệnh sau rồi nhấn **Enter**:

```
bun create cloudflare@latest my-web-app --framework=astro
```

> 💡 **Giải thích từng phần của lệnh:**
>
> | Phần | Ý nghĩa |
> |------|---------|
> | `bun create` | Dùng Bun để tạo một project mới |
> | `cloudflare@latest` | Sử dụng bộ khởi tạo chính thức của Cloudflare (phiên bản mới nhất) |
> | `my-web-app` | Tên thư mục chứa project — bạn có thể đổi thành tên khác, ví dụ `blog-cua-toi` |
> | `--framework=astro` | Chọn Astro làm framework cho project |

Sau khi chạy lệnh, bạn sẽ thấy một loạt câu hỏi hiện ra trên terminal. Đây là hướng dẫn trả lời từng câu:

**Câu hỏi 1: "How would you like to setup your Astro project?"**
(Bạn muốn thiết lập project như thế nào?)

```
→ Chọn: A basic, minimal starter (recommended)
```

Đây là lựa chọn cơ bản nhất, phù hợp cho người mới. Dùng phím mũi tên ↑↓ để di chuyển, nhấn **Enter** để chọn.

**Câu hỏi 2: "Do you plan to write TypeScript?"**
(Bạn có muốn dùng TypeScript không?)

```
→ Chọn: Yes
```

TypeScript giúp AI Copilot hỗ trợ bạn tốt hơn vì nó hiểu rõ kiểu dữ liệu.

**Câu hỏi 3: "How strict should TypeScript be?"**
(Mức độ nghiêm ngặt của TypeScript?)

```
→ Chọn: Strict (recommended)
```

**Câu hỏi 4: "Do you want to use git for version control?"**
(Bạn có muốn dùng Git quản lý code?)

```
→ Chọn: Yes
```

**Câu hỏi 5: "Do you want to deploy your application?"**
(Bạn có muốn deploy ứng dụng ngay không?)

```
→ Chọn: No
```

Chúng ta sẽ deploy sau khi cấu hình xong mọi thứ.

Chờ vài giây để Bun tải và cài đặt các thư viện cần thiết. Khi thấy dòng thông báo thành công, bạn đã tạo xong project! 🎉

### 1.4. Mở thư mục project

```
cd my-web-app
```

Từ giờ, tất cả các lệnh tiếp theo sẽ được chạy **bên trong** thư mục `my-web-app`.

---

## 2. Thêm Svelte integration

### 2.1. Tại sao cần Svelte?

Hãy tưởng tượng:

- **Astro** giống như **khung nhà** — nó tạo cấu trúc trang web, quản lý đường dẫn (URL), và render HTML trên server
- **Svelte** giống như **đồ nội thất tương tác** — nó tạo ra các phần **click được, gõ được, kéo thả được** trên trang web

Astro sử dụng kiến trúc gọi là **Islands** (Đảo):

```
┌─────────────────────────────────────────────────────┐
│  Trang Astro (HTML tĩnh - render trên server)       │
│                                                      │
│   ┌──────────────┐      ┌──────────────────────┐    │
│   │ 🏝️ Svelte    │      │ 🏝️ Svelte            │    │
│   │ Island       │      │ Island               │    │
│   │              │      │                      │    │
│   │ (Nút bấm,   │      │ (Form nhập liệu,    │    │
│   │  bộ đếm)    │      │  danh sách todo)     │    │
│   └──────────────┘      └──────────────────────┘    │
│                                                      │
│   Phần còn lại = HTML tĩnh, tải cực nhanh 🚀        │
└─────────────────────────────────────────────────────┘
```

> **Ưu điểm:** Chỉ những phần cần tương tác mới tải JavaScript → trang web nhanh hơn rất nhiều so với các framework truyền thống!

### 2.2. Cài đặt Svelte

Chạy lệnh sau trong thư mục `my-web-app`:

```
bunx astro add svelte
```

> 💡 **Giải thích:**
> - `bunx` = chạy một lệnh từ thư viện mà không cần cài đặt vĩnh viễn
> - `astro add svelte` = thêm khả năng sử dụng Svelte vào project Astro

Khi được hỏi xác nhận, nhấn **Enter** hoặc gõ `y` rồi **Enter** để đồng ý.

Lệnh này sẽ tự động:
- Cài thư viện `@astrojs/svelte` và `svelte`
- Cập nhật file cấu hình `astro.config.mjs` để Astro biết cách xử lý file `.svelte`

---

## 3. Cấu hình SSR với Cloudflare adapter

### 3.1. SSR là gì?

**SSR = Server-Side Rendering** = Trang web được tạo ra **trên server** trước khi gửi đến người dùng.

```
Không có SSR (trang tĩnh):
  Người dùng → nhận file HTML có sẵn → xong

Có SSR:
  Người dùng → yêu cầu trang → Server tạo HTML mới → gửi về → xong
```

SSR cho phép trang web của bạn:
- Hiển thị dữ liệu **mới nhất** từ database mỗi lần truy cập
- Xử lý form đăng nhập, đăng ký
- Tạo nội dung khác nhau cho từng người dùng

### 3.2. Thêm Cloudflare adapter

Nếu lệnh `bun create cloudflare` ở bước 1 chưa tự động cài adapter, bạn cần chạy:

```
bunx astro add cloudflare
```

Khi được hỏi xác nhận, nhấn **Enter** hoặc gõ `y` rồi **Enter** để đồng ý.

Lệnh này sẽ tự động:
- Cài thư viện `@astrojs/cloudflare`
- Cập nhật file `astro.config.mjs` với hai thay đổi quan trọng:
  - Thêm `adapter: cloudflare()` — cho Astro biết sẽ chạy trên Cloudflare Workers
  - Đặt `output: 'server'` — bật chế độ SSR

> 💡 **Kiểm tra:** Sau khi chạy xong, mở file `astro.config.mjs` để xem nó trông giống thế này:
>
> ```
> import { defineConfig } from 'astro/config';
> import svelte from '@astrojs/svelte';
> import cloudflare from '@astrojs/cloudflare';
>
> export default defineConfig({
>   output: 'server',
>   adapter: cloudflare(),
>   integrations: [svelte()],
> });
> ```
>
> Nếu thiếu phần nào, bạn có thể nhờ AI Copilot sửa giúp!

---

## 4. Cấu hình Wrangler

Wrangler là công cụ của Cloudflare để quản lý và deploy ứng dụng. Chúng ta cần tạo/cập nhật file cấu hình cho nó.

### 4.1. File `wrangler.jsonc`

Mở file `wrangler.jsonc` trong thư mục gốc của project (nếu chưa có, tạo mới). Nội dung như sau:

```
{
  "name": "my-web-app",
  "main": "./dist/_worker.js/index.js",
  "compatibility_date": "2026-01-01",
  "compatibility_flags": ["nodejs_compat"],
  "assets": {
    "binding": "ASSETS",
    "directory": "./dist"
  },
  "observability": {
    "enabled": true
  }
}
```

> 💡 **Giải thích từng dòng:**
>
> | Thuộc tính | Ý nghĩa |
> |-----------|---------|
> | `"name"` | Tên ứng dụng của bạn trên Cloudflare — sẽ xuất hiện trong URL |
> | `"main"` | Đường dẫn đến file JavaScript chính mà Cloudflare Workers sẽ chạy. Astro tự động tạo file này khi build |
> | `"compatibility_date"` | Ngày phiên bản API của Cloudflare — giúp đảm bảo ứng dụng hoạt động ổn định |
> | `"compatibility_flags"` | `nodejs_compat` cho phép sử dụng các thư viện Node.js trong Workers |
> | `"assets"` | Cấu hình để Cloudflare phục vụ các file tĩnh (ảnh, CSS, JS) từ thư mục `./dist` |
> | `"binding": "ASSETS"` | Tên biến để truy cập các file tĩnh trong code |
> | `"directory": "./dist"` | Thư mục chứa file đã build — Astro tạo ra thư mục này |
> | `"observability"` | Bật theo dõi logs và metrics trên Cloudflare dashboard |

### 4.2. File `.assetsignore`

Tạo file `.assetsignore` trong thư mục `public/`:

```
_worker.js
_routes.json
```

> 💡 **Tại sao cần file này?**
>
> Khi Cloudflare deploy ứng dụng, nó sẽ copy tất cả file trong thư mục `dist/` lên CDN. Tuy nhiên, `_worker.js` là code server-side và `_routes.json` là file cấu hình routing — chúng **không phải** file tĩnh cần phục vụ cho người dùng.
>
> File `.assetsignore` nói với Cloudflare: "Bỏ qua 2 file này, đừng đưa lên CDN."

Để tạo file này bằng terminal, chạy:

```
echo "_worker.js" > public/.assetsignore
echo "_routes.json" >> public/.assetsignore
```

> 💡 **Giải thích:**
> - `echo "nội dung"` = in ra dòng chữ
> - `>` = ghi vào file mới (xóa nội dung cũ nếu có)
> - `>>` = thêm vào cuối file (không xóa nội dung cũ)

---

## 5. Cấu trúc dự án

Sau khi hoàn thành các bước trên, project của bạn sẽ có cấu trúc như sau:

```
my-web-app/
  ├── public/                  ← File tĩnh (ảnh, favicon, icon)
  │   └── .assetsignore        ← Danh sách file Cloudflare bỏ qua
  ├── src/                     ← Toàn bộ code nguồn của bạn
  │   ├── components/          ← Components tái sử dụng (dùng lại nhiều lần)
  │   │   └── Counter.svelte   ← Svelte component ví dụ (bộ đếm)
  │   ├── layouts/             ← Layout chung cho các trang
  │   │   └── Layout.astro     ← Khung HTML dùng chung (head, body)
  │   └── pages/               ← Các trang web (mỗi file = 1 đường dẫn URL)
  │       └── index.astro      ← Trang chủ → truy cập tại /
  ├── astro.config.mjs         ← Cấu hình Astro (adapter, integrations)
  ├── wrangler.jsonc            ← Cấu hình Cloudflare Workers
  ├── tsconfig.json            ← Cấu hình TypeScript
  └── package.json             ← Quản lý thư viện (dependencies)
```

> 💡 **Quy tắc quan trọng của Astro:**
>
> Mỗi file trong thư mục `src/pages/` sẽ tự động trở thành một trang web:
>
> | File | URL |
> |------|-----|
> | `src/pages/index.astro` | `https://your-site.com/` |
> | `src/pages/about.astro` | `https://your-site.com/about` |
> | `src/pages/blog/post-1.astro` | `https://your-site.com/blog/post-1` |
>
> Bạn **không cần** cấu hình routing — Astro tự hiểu dựa trên cấu trúc thư mục!

---

## 6. Tạo trang đầu tiên

Bây giờ chúng ta sẽ tạo 3 file để có một trang web hoạt động được:

### 6.1. Tạo Svelte component: Bộ đếm (Counter)

Tạo file `src/components/Counter.svelte` với nội dung sau:

```
<script>
  let count = 0;

  function increase() {
    count += 1;
  }

  function decrease() {
    count -= 1;
  }
</script>

<div class="counter">
  <h2>🔢 Bộ đếm</h2>
  <p class="count">{count}</p>
  <div class="buttons">
    <button on:click={decrease}>➖ Giảm</button>
    <button on:click={increase}>➕ Tăng</button>
  </div>
</div>

<style>
  .counter {
    text-align: center;
    padding: 2rem;
    border: 2px solid #e0e0e0;
    border-radius: 12px;
    max-width: 300px;
    margin: 2rem auto;
    background: #f9f9f9;
  }

  .count {
    font-size: 3rem;
    font-weight: bold;
    color: #333;
    margin: 1rem 0;
  }

  .buttons {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }

  button {
    padding: 0.75rem 1.5rem;
    font-size: 1.1rem;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    background: #4f46e5;
    color: white;
    transition: background 0.2s;
  }

  button:hover {
    background: #3730a3;
  }
</style>
```

> 💡 **Giải thích cho người mới:**
>
> File `.svelte` có 3 phần:
> - `<script>` — Logic xử lý (biến `count`, hàm tăng/giảm)
> - Phần HTML ở giữa — Giao diện hiển thị (nút bấm, số đếm)
> - `<style>` — Kiểu dáng (màu sắc, kích thước, bo góc)
>
> `{count}` trong HTML sẽ tự động cập nhật khi biến `count` thay đổi — đây là tính năng "reactive" (phản ứng) của Svelte!

### 6.2. Tạo Layout chung

Tạo file `src/layouts/Layout.astro` với nội dung sau:

```
---
interface Props {
  title: string;
}

const { title } = Astro.props;
---

<!doctype html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content="Web app được tạo với Astro + Svelte trên Cloudflare Workers" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <title>{title}</title>
  </head>
  <body>
    <nav>
      <a href="/">🏠 Trang chủ</a>
    </nav>
    <main>
      <slot />
    </main>
    <footer>
      <p>Được tạo với ❤️ bằng Astro + Svelte trên Cloudflare Workers — 2026</p>
    </footer>
  </body>
</html>

<style is:global>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
  }

  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    line-height: 1.6;
    color: #333;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  nav {
    background: #1e1b4b;
    padding: 1rem 2rem;
  }

  nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    font-size: 1.1rem;
  }

  nav a:hover {
    text-decoration: underline;
  }

  main {
    flex: 1;
    padding: 2rem;
    max-width: 800px;
    margin: 0 auto;
    width: 100%;
  }

  footer {
    background: #f3f4f6;
    text-align: center;
    padding: 1rem;
    color: #666;
    font-size: 0.9rem;
  }
</style>
```

> 💡 **Giải thích cho người mới:**
>
> File `.astro` có 2 phần, ngăn cách bởi `---`:
> - **Phần trên** (giữa hai dấu `---`) — Code chạy trên **server** (nhận props, xử lý dữ liệu)
> - **Phần dưới** — HTML template (giao diện)
>
> `<slot />` là vị trí mà nội dung của từng trang sẽ được chèn vào. Giống như một "ô trống" trong khung ảnh — mỗi trang sẽ điền nội dung riêng vào ô trống đó.

### 6.3. Tạo trang chủ (Homepage)

Thay nội dung file `src/pages/index.astro` bằng:

```
---
import Layout from '../layouts/Layout.astro';
import Counter from '../components/Counter.svelte';
---

<Layout title="Trang chủ | My Web App">
  <h1>👋 Chào mừng đến với Web App của tôi!</h1>
  <p>
    Đây là trang web đầu tiên được xây dựng với
    <strong>Astro + Svelte</strong>, chạy trên
    <strong>Cloudflare Workers</strong>.
  </p>

  <section>
    <h2>🏝️ Svelte Island — Component tương tác</h2>
    <p>
      Bộ đếm bên dưới là một <strong>Svelte component</strong>.
      Nhấn nút ➕ hoặc ➖ để thấy nó hoạt động!
    </p>
    <Counter client:visible />
  </section>

  <section>
    <h2>🚀 Công nghệ sử dụng</h2>
    <ul>
      <li><strong>Astro</strong> — Framework web hiệu năng cao</li>
      <li><strong>Svelte</strong> — UI components tương tác</li>
      <li><strong>Cloudflare Workers</strong> — Server-Side Rendering toàn cầu</li>
      <li><strong>Bun</strong> — JavaScript runtime cực nhanh</li>
    </ul>
  </section>
</Layout>

<style>
  h1 {
    font-size: 2rem;
    margin-bottom: 1rem;
    color: #1e1b4b;
  }

  p {
    font-size: 1.1rem;
    margin-bottom: 1.5rem;
  }

  section {
    margin: 2rem 0;
    padding: 1.5rem;
    background: #f8fafc;
    border-radius: 12px;
  }

  section h2 {
    margin-bottom: 0.75rem;
    color: #4f46e5;
  }

  ul {
    list-style: none;
    padding: 0;
  }

  li {
    padding: 0.5rem 0;
    border-bottom: 1px solid #e5e7eb;
  }

  li:last-child {
    border-bottom: none;
  }
</style>
```

> 💡 **Giải thích `client:visible`:**
>
> Dòng `<Counter client:visible />` nói với Astro:
> "Chỉ tải JavaScript của Counter khi người dùng **cuộn đến** và **nhìn thấy** nó trên màn hình."
>
> Các tùy chọn khác:
>
> | Directive | Ý nghĩa |
> |-----------|---------|
> | `client:load` | Tải ngay khi trang mở |
> | `client:visible` | Tải khi người dùng cuộn đến (khuyên dùng) |
> | `client:idle` | Tải khi trình duyệt rảnh |
> | *(không có)* | Chỉ render HTML, không có tương tác |
>
> Đây chính là sức mạnh của **Astro Islands** — bạn quyết định khi nào JavaScript được tải!

---

## 7. Chạy thử cục bộ (Local Development)

### 7.1. Khởi động server phát triển

Trong terminal (đảm bảo đang ở thư mục `my-web-app`), chạy:

```
bun run dev
```

Bạn sẽ thấy thông báo kiểu như:

```
  🚀 astro  v5.x.x started in xxms

  ┃ Local    http://localhost:4321/
  ┃ Network  use --host to expose
```

### 7.2. Mở trình duyệt

Mở trình duyệt web (Chrome, Edge, Firefox...) và truy cập:

```
http://localhost:4321
```

> 💡 **`localhost` là gì?**
>
> `localhost` = máy tính của bạn. Khi chạy `bun run dev`, Astro tạo một server **ngay trên máy bạn** ở cổng `4321`. Chỉ bạn mới truy cập được — chưa ai trên internet thấy được trang này.

### 7.3. Hot Reload — Tự động cập nhật

Điều kỳ diệu: **bạn không cần refresh trang!**

1. Giữ trình duyệt mở ở `http://localhost:4321`
2. Quay lại editor, sửa nội dung bất kỳ (ví dụ: đổi "Chào mừng" thành "Xin chào")
3. Lưu file (Ctrl + S)
4. Nhìn sang trình duyệt — trang **tự động cập nhật** ngay lập tức! ✨

Tính năng này gọi là **Hot Module Replacement (HMR)** — giúp bạn thấy kết quả thay đổi code gần như tức thì.

### 7.4. Dừng server

Khi muốn dừng server phát triển, quay lại terminal và nhấn:

```
Ctrl + C
```

(Giữ phím Ctrl, nhấn phím C)

---

## 8. Build và Deploy lần đầu

### 8.1. Build project

"Build" là quá trình chuyển code nguồn thành các file tối ưu, sẵn sàng chạy trên Cloudflare:

```
bunx astro build
```

Quá trình build sẽ:
- Biên dịch tất cả file `.astro` và `.svelte` thành HTML, CSS, JS tối ưu
- Tạo thư mục `dist/` chứa toàn bộ kết quả
- Tạo file `dist/_worker.js/index.js` — đây là code sẽ chạy trên Cloudflare Workers

Khi thấy thông báo `build complete` hoặc tương tự, quá trình build đã xong!

### 8.2. Deploy lên Cloudflare

Chạy lệnh sau để đưa web app lên internet:

```
bunx wrangler deploy
```

> 💡 **Lần đầu deploy**, Wrangler có thể yêu cầu bạn đăng nhập. Nếu vậy, nó sẽ mở trình duyệt để bạn xác thực tài khoản Cloudflare. Làm theo hướng dẫn trên màn hình.

Sau khi deploy thành công, bạn sẽ thấy thông báo kiểu:

```
Uploaded my-web-app (x.xx sec)
Deployed my-web-app triggers (x.xx sec)
  https://my-web-app.your-subdomain.workers.dev
```

### 8.3. Truy cập trang web trên internet! 🎉

Mở trình duyệt và truy cập đường link hiện ra, ví dụ:

```
https://my-web-app.your-subdomain.workers.dev
```

> Thay `your-subdomain` bằng subdomain thực tế của tài khoản Cloudflare bạn (đã thiết lập ở [Bước 4](05-cloudflare-account.md)).

**Xin chúc mừng!** 🎊 Web app đầu tiên của bạn đã lên internet, có thể truy cập từ bất kỳ đâu trên thế giới!

---

## 📊 Tổng quan kiến trúc

Đây là cách toàn bộ hệ thống hoạt động:

```
Astro (Framework)
  ├── Pages (.astro) ─── Server-Side Rendering ──→ Cloudflare Workers
  │     Trang web được render trên server         (chạy trên 300+ data centers)
  │     mỗi khi có người truy cập
  │
  ├── Components (.svelte) ─── Interactive Islands ──→ Client Browser
  │     Các phần tương tác (nút bấm,               (chạy trên trình duyệt
  │     form, animation) chỉ tải khi cần             của người dùng)
  │
  └── Static Files ─── CDN ──→ Cloudflare Edge Network
        Ảnh, font, CSS, favicon                    (phân phối từ server
        được cache trên toàn cầu                    gần người dùng nhất)
```

Dòng chảy khi có người truy cập trang web:

```
Người dùng (Việt Nam)
    │
    ▼
Cloudflare Edge Server (Singapore — gần nhất)
    │
    ├── File tĩnh (ảnh, CSS) → trả về ngay từ cache ⚡
    │
    └── Trang SSR → Cloudflare Worker xử lý
            │
            ├── Render HTML với dữ liệu mới nhất
            ├── Chèn Svelte Islands (nếu có)
            └── Trả về HTML hoàn chỉnh cho người dùng
```

---

## 🤖 Prompt thử với Copilot

Bạn đã có project hoạt động! Giờ hãy thử nhờ AI Copilot mở rộng thêm. Copy các prompt dưới đây và dán vào cửa sổ chat của Copilot:

---

**Prompt 1 — Tạo trang About:**

```
Tạo một trang About (/about) với layout chung, hiển thị thông tin giới thiệu bản thân.
File cần tạo: src/pages/about.astro
Sử dụng Layout từ src/layouts/Layout.astro
Thêm link đến trang About trong navigation menu ở Layout.astro
```

---

**Prompt 2 — Tạo component Todo List:**

```
Tạo component Svelte hiển thị danh sách todo với chức năng thêm/xóa.
File cần tạo: src/components/TodoList.svelte
Yêu cầu:
- Ô input để nhập todo mới
- Nút "Thêm" để thêm todo vào danh sách
- Mỗi todo có nút "Xóa" bên cạnh
- Có đếm tổng số todo
Sau đó thêm component này vào trang chủ index.astro với client:visible
```

---

**Prompt 3 — Thêm navigation menu:**

```
Thêm navigation menu cho trang web với các link Home, About, Contact.
Cập nhật file src/layouts/Layout.astro
Menu cần:
- Hiển thị ngang trên desktop, dọc trên mobile
- Highlight link của trang hiện tại
- Responsive (thích ứng với màn hình nhỏ)
```

---

**Prompt 4 — Tìm hiểu Astro Islands:**

```
Giải thích cách Astro Islands architecture hoạt động, sử dụng context7
```

---

## ⏭️ Bước tiếp theo

Tuyệt vời! Bạn đã có một web app hoạt động trên internet. Ở bước tiếp theo, chúng ta sẽ thiết lập **tự động deploy** — mỗi khi bạn push code lên GitHub, trang web sẽ tự động cập nhật!

👉 [**Bước 6: Cấu hình tự động deploy với GitHub Actions →**](07-github-actions-deploy.md)