# Bước 3: Cài đặt và thiết lập Zed Editor

> **Dành cho:** Người mới, chưa có kinh nghiệm lập trình, sử dụng Windows
> **Thời gian ước tính:** 20–30 phút
> **Cập nhật:** 2026

> 💡 **Lưu ý:** Để vibe coding hiệu quả nhất, hãy sử dụng **[Goose](02-setup-goose-copilot.md) làm công cụ chính**. Goose là AI agent tự động — có thể chạy lệnh, tạo/sửa nhiều file, và thực hiện các tác vụ phức tạp mà Zed AI không làm được. Zed Editor + Copilot vẫn rất hữu ích để xem code, gợi ý inline, và chat nhanh — nhưng Goose mới là "bộ não" chính cho workflow vibe code của bạn.

---

## Mục lục

1. [Cài đặt Zed Editor](#1-cài-đặt-zed-editor)
2. [Cài đặt và đăng nhập GitHub Copilot](#2-cài-đặt-và-đăng-nhập-github-copilot)
3. [Thiết lập AI Agent Panel](#3-thiết-lập-ai-agent-panel)
4. [Cấu hình MCP Servers](#4-cấu-hình-mcp-servers)
5. [Kết nối Zed với WSL](#5-kết-nối-zed-với-wsl)
6. [Kiểm tra cấu hình](#6-kiểm-tra-cấu-hình)
7. [Prompt thử với Copilot](#-prompt-thử-với-copilot)

---

## Tổng quan

Sau khi hoàn thành bài này, máy tính của bạn sẽ có cấu trúc như sau:

```
Zed Editor (Windows)
  ├── GitHub Copilot (code completion)
  ├── Agent Panel (AI chat + tools)
  │     ├── Cloudflare MCP (quản lý Workers, D1, KV)
  │     ├── Context7 MCP (tra cứu documentation)
  │     └── Built-in tools (file, terminal, search)
  └── WSL Remote (kết nối Ubuntu)
```

Nói đơn giản: **Zed** là nơi bạn viết code, **GitHub Copilot** là trợ lý AI gợi ý code cho bạn, **Agent Panel** là nơi bạn nói chuyện với AI để AI viết code giúp bạn (đây chính là "vibe coding"), và **MCP Servers** là cầu nối giúp AI truy cập được các dịch vụ bên ngoài như Cloudflare hay tài liệu lập trình.

---

## 1. Cài đặt Zed Editor

Zed là một trình soạn thảo code (code editor) thế hệ mới, được thiết kế để chạy rất nhanh và tích hợp sẵn AI. Zed hỗ trợ Windows từ phiên bản gốc (native) và yêu cầu máy tính có card đồ hoạ hỗ trợ **DirectX 11** (hầu hết máy tính Windows từ 2015 trở đi đều đáp ứng).

### Cách 1: Tải từ trang chủ (khuyến nghị cho người mới)

Đây là cách đơn giản nhất:

1. Mở trình duyệt (Chrome, Edge, Firefox...) và truy cập địa chỉ:

   👉 **https://zed.dev**

2. Nhấn nút **Download for Windows** (nút lớn, dễ thấy ở giữa trang).

3. Chờ file tải về xong. File sẽ có tên dạng `Zed-x86_64.exe` hoặc tương tự, nằm trong thư mục **Downloads** (Tải xuống) của bạn.

4. **Nhấn đúp** (double-click) vào file vừa tải để bắt đầu cài đặt.

5. Nếu Windows hiện thông báo **"Windows protected your PC"** (Windows đã bảo vệ PC của bạn):
   - Nhấn **More info** (Thông tin thêm)
   - Nhấn **Run anyway** (Vẫn chạy)
   - Đây là cảnh báo bình thường với phần mềm tải từ internet.

6. Làm theo hướng dẫn trên màn hình. Thường chỉ cần nhấn **Next** → **Next** → **Install** → **Finish**.

7. Sau khi cài xong, Zed sẽ tự động mở, hoặc bạn có thể tìm **Zed** trong menu Start để mở.

### Cách 2: Cài qua winget (dành cho ai thích dùng dòng lệnh)

Nếu bạn đã quen với Terminal hoặc muốn thử cách nhanh hơn:

1. Mở **Terminal** (hoặc **PowerShell**):
   - Nhấn phím **Windows** trên bàn phím
   - Gõ `Terminal` rồi nhấn **Enter**

2. Gõ lệnh sau rồi nhấn **Enter**:

   ```
   winget install -e --id ZedIndustries.Zed
   ```

3. Chờ quá trình tải và cài đặt hoàn tất. Khi thấy dòng **"Successfully installed"** nghĩa là đã xong.

4. Tìm **Zed** trong menu Start để mở.

> 💡 **winget** là gì? Đó là trình quản lý phần mềm có sẵn trên Windows 11 (và Windows 10 bản mới). Nó giúp bạn cài phần mềm bằng một dòng lệnh thay vì phải tải file rồi nhấn next-next.

### Làm quen với Zed lần đầu

Khi mở Zed lần đầu tiên, bạn sẽ thấy giao diện khá đơn giản. Đây là những thứ cần biết ngay:

| Phím tắt | Chức năng | Giải thích |
|---|---|---|
| `Ctrl + Shift + P` | **Command Palette** (Bảng lệnh) | Đây là "thanh tìm kiếm thần kỳ" — gõ tên bất kỳ chức năng nào bạn muốn dùng và nhấn Enter. Nếu quên phím tắt, hãy dùng cái này! |
| `Ctrl + B` | **Bật/tắt thanh bên trái** | Hiện hoặc ẩn danh sách file (file explorer). |
| `` Ctrl + ` `` | **Mở Terminal** | Mở cửa sổ dòng lệnh ngay bên trong Zed. Dấu `` ` `` là phím nằm bên trái phím số `1` trên bàn phím. |
| `Ctrl + ,` | **Mở Settings** (Cài đặt) | Mở file cài đặt của Zed (dạng JSON — sẽ giải thích sau). |
| `Ctrl + Shift + X` | **Mở Extensions** (Tiện ích mở rộng) | Nơi bạn cài thêm các tiện ích cho Zed. |

> 💡 **Mẹo:** Nếu bạn không nhớ phím tắt nào, chỉ cần nhấn `Ctrl + Shift + P` rồi gõ từ khoá tiếng Anh liên quan (ví dụ: gõ "terminal" để tìm lệnh mở terminal). Đây là cách nhanh nhất để tìm bất kỳ chức năng nào trong Zed.

---

## 2. Cài đặt và đăng nhập GitHub Copilot

**GitHub Copilot** là trợ lý AI do GitHub (thuộc Microsoft) phát triển. Nó sẽ tự động gợi ý code khi bạn đang gõ — giống như tính năng gợi ý tin nhắn trên điện thoại, nhưng dành cho code.

### Điều kiện tiên quyết

- Bạn cần có một **tài khoản GitHub** (miễn phí).
- Bạn cần đã đăng ký **GitHub Copilot** (có gói miễn phí cho cá nhân).
- Nếu chưa có, hãy xem **[Bài 04 - GitHub & Git](./04-github-git.md)** trước rồi quay lại đây.

### Bước 1: Mở Extensions trong Zed

1. Mở Zed Editor.
2. Nhấn `Ctrl + Shift + X` để mở bảng **Extensions** (Tiện ích mở rộng).
   - Hoặc: Nhấn `Ctrl + Shift + P`, gõ `extensions`, chọn **"zed: extensions"**.

### Bước 2: Tìm và cài GitHub Copilot

1. Trong ô tìm kiếm của Extensions, gõ:

   ```
   GitHub Copilot
   ```

2. Bạn sẽ thấy tiện ích **GitHub Copilot** trong danh sách kết quả.

3. Nhấn nút **Install** (Cài đặt) bên cạnh tiện ích đó.

4. Chờ vài giây để Zed tải và cài đặt xong.

### Bước 3: Đăng nhập GitHub

Sau khi cài đặt xong, Zed sẽ yêu cầu bạn đăng nhập vào GitHub:

1. Một thông báo sẽ hiện lên trong Zed, yêu cầu bạn xác thực (authenticate) với GitHub.

2. Nhấn vào thông báo đó (hoặc nút **Sign in**). Zed sẽ mở trình duyệt web.

3. Trên trình duyệt:
   - Đăng nhập vào GitHub nếu chưa đăng nhập.
   - Nhấn **Authorize** (Cho phép) để cấp quyền cho Zed truy cập Copilot.

4. Trình duyệt sẽ hiển thị mã xác nhận hoặc tự động chuyển hướng về Zed.

5. Quay lại Zed — bạn sẽ thấy trạng thái Copilot đã chuyển sang **Active** (Hoạt động).

### Bước 4: Kiểm tra Copilot hoạt động

1. Tạo một file mới: `Ctrl + N`

2. Lưu file với tên `test.js`: `Ctrl + S`, gõ `test.js`, nhấn Enter.

3. Gõ dòng sau:

   ```
   function sayHello(
   ```

4. Chờ 1-2 giây. Bạn sẽ thấy **chữ màu xám mờ** xuất hiện sau con trỏ — đó chính là gợi ý của Copilot!

5. Nhấn **Tab** để chấp nhận gợi ý, hoặc tiếp tục gõ để bỏ qua.

> ✅ Nếu thấy gợi ý màu xám xuất hiện, nghĩa là **Copilot đã hoạt động thành công!**
>
> ❌ Nếu không thấy gợi ý, hãy kiểm tra:
> - Bạn đã đăng nhập GitHub chưa?
> - Tài khoản GitHub của bạn đã đăng ký Copilot chưa?
> - Thử nhấn `Ctrl + Shift + P`, gõ "copilot" để xem trạng thái.

---

## 3. Thiết lập AI Agent Panel

**Agent Panel** là tính năng cốt lõi cho "vibe coding". Thay vì bạn phải tự viết từng dòng code, bạn có thể **nói chuyện với AI** bằng tiếng Việt hoặc tiếng Anh, và AI sẽ viết code cho bạn, chỉnh sửa file, chạy lệnh, thậm chí deploy ứng dụng.

### Mở Agent Panel

Nhấn tổ hợp phím:

```
Ctrl + Shift + A
```

Một bảng mới sẽ xuất hiện bên phải màn hình — đây chính là **Agent Panel**.

> 💡 **Mẹo nhớ:** Chữ **A** = **Agent** (trợ lý AI).

### Agent Panel là gì?

Hãy tưởng tượng Agent Panel giống như **một cuộc hội thoại chat với một lập trình viên giỏi**. Bạn gõ yêu cầu (gọi là "prompt"), AI sẽ:

- Viết code mới cho bạn
- Chỉnh sửa code hiện có
- Tạo file và thư mục
- Chạy lệnh trong terminal
- Giải thích code
- Sử dụng các MCP tools để truy cập dịch vụ bên ngoài (như Cloudflare)

Đây chính là **"vibe coding"** — bạn mô tả ý tưởng, AI biến nó thành code thực tế.

### Cấu hình AI Provider

Agent Panel cần một "bộ não AI" để hoạt động. Bạn có thể dùng:

- **GitHub Copilot** (nếu đã cài ở bước 2 — khuyến nghị vì bạn đã có sẵn)
- **Zed's built-in models** (các model AI miễn phí tích hợp sẵn trong Zed)

Để chọn AI provider:

1. Mở Agent Panel (`Ctrl + Shift + A`).
2. Ở góc dưới hoặc trên cùng của Agent Panel, bạn sẽ thấy tên model AI đang dùng (ví dụ: "GPT-4o", "Claude", v.v.).
3. Nhấn vào tên model để xem danh sách các model có sẵn.
4. Chọn model bạn muốn dùng.

> 💡 Nếu bạn đã đăng nhập GitHub Copilot, các model của Copilot sẽ xuất hiện trong danh sách. Hãy chọn model mới nhất (thường là Claude Sonnet hoặc GPT-4o) để có kết quả tốt nhất.

---

## 4. Cấu hình MCP Servers

### MCP là gì?

**MCP** (Model Context Protocol) nói đơn giản là **cầu nối giữa AI và các dịch vụ bên ngoài**.

Bình thường, AI chỉ có thể đọc và viết code trên máy bạn. Nhưng với MCP, AI có thể:

- Quản lý Cloudflare Workers, cơ sở dữ liệu, lưu trữ
- Tra cứu tài liệu (documentation) mới nhất của bất kỳ thư viện nào
- Tương tác với các dịch vụ web khác

Hãy tưởng tượng: **AI là một người thợ, MCP là những dụng cụ chuyên dụng** mà bạn đưa cho thợ để họ có thể làm thêm nhiều việc hơn.

### Cách thêm MCP Server vào Zed

Tất cả cấu hình MCP trong Zed đều nằm trong **file settings** (cài đặt) dưới mục `"context_servers"`. Đây là cách mở và chỉnh sửa:

1. Nhấn `Ctrl + ,` để mở **Settings** (Cài đặt).

2. Zed sẽ mở file `settings.json` — đây là file cấu hình chính của Zed, viết theo định dạng JSON.

3. Bạn sẽ thêm các MCP server vào file này theo hướng dẫn bên dưới.

> ⚠️ **Lưu ý quan trọng cho người mới:** File JSON rất "khó tính" — thiếu một dấu phẩy hoặc ngoặc là sẽ bị lỗi. Hãy cẩn thận khi chỉnh sửa, hoặc tốt hơn là **copy-paste** nguyên đoạn code bên dưới.

---

### 4.1 Cloudflare MCP Servers

Cloudflare cung cấp các MCP server cho phép AI quản lý trực tiếp tài nguyên Cloudflare của bạn (Workers, D1 database, KV storage, v.v.) và tra cứu tài liệu Cloudflare.

#### Bước 1: Mở Settings

Nhấn `Ctrl + ,` để mở file `settings.json`.

#### Bước 2: Thêm cấu hình Cloudflare MCP

Tìm trong file settings. Nếu file đang trống hoặc chỉ có `{}`, hãy thay thế toàn bộ nội dung bằng:

```json
{
  "context_servers": {
    "cloudflare-bindings": {
      "url": "https://bindings.mcp.cloudflare.com/mcp"
    },
    "cloudflare-docs": {
      "url": "https://docs.mcp.cloudflare.com/mcp"
    }
  }
}
```

Nếu file đã có nội dung sẵn (ví dụ đã có các cài đặt khác), hãy thêm phần `"context_servers"` vào bên trong cặp ngoặc nhọn `{}` ngoài cùng. Ví dụ:

```json
{
  "theme": "One Dark",
  "context_servers": {
    "cloudflare-bindings": {
      "url": "https://bindings.mcp.cloudflare.com/mcp"
    },
    "cloudflare-docs": {
      "url": "https://docs.mcp.cloudflare.com/mcp"
    }
  }
}
```

> ⚠️ **Nhớ thêm dấu phẩy** sau dòng cài đặt phía trên (ví dụ sau `"One Dark"`) nếu bạn thêm `"context_servers"` ở dưới.

#### Bước 3: Lưu file

Nhấn `Ctrl + S` để lưu.

#### Bước 4: Xác thực với Cloudflare

Khi bạn sử dụng Cloudflare MCP lần đầu tiên (ví dụ: hỏi AI trong Agent Panel một câu liên quan đến Cloudflare):

1. Zed sẽ tự động hiện thông báo yêu cầu đăng nhập Cloudflare.
2. Trình duyệt sẽ mở trang đăng nhập Cloudflare.
3. Đăng nhập vào tài khoản Cloudflare của bạn.
4. Nhấn **Allow** (Cho phép) để cấp quyền.
5. Quay lại Zed — kết nối đã được thiết lập.

> 💡 **Giải thích:** Vì chúng ta không cấu hình `Authorization` header trong settings, Zed sẽ tự động chuyển hướng bạn qua **OAuth** — một cách đăng nhập an toàn qua trình duyệt, tương tự như "Đăng nhập bằng Google" trên các website.

#### Hai server Cloudflare làm gì?

| Server | Chức năng |
|---|---|
| `cloudflare-bindings` | Quản lý tài nguyên Cloudflare: tạo/sửa/xoá Workers, D1 databases, KV namespaces, R2 buckets... |
| `cloudflare-docs` | Tra cứu tài liệu chính thức của Cloudflare — giúp AI trả lời chính xác hơn về cách dùng Cloudflare |

---

### 4.2 Context7 MCP Server

**Context7** là một dịch vụ giúp AI tra cứu **tài liệu (documentation) mới nhất** của bất kỳ thư viện lập trình nào (React, Hono, Cloudflare Workers, v.v.).

Tại sao cần Context7? Vì AI thường được huấn luyện trên dữ liệu cũ (có thể từ 6 tháng đến 1 năm trước). Context7 giúp AI truy cập tài liệu **cập nhật nhất**, tránh gợi ý code đã lỗi thời.

#### Cách 1: Cài qua Extensions (đơn giản nhất)

1. Nhấn `Ctrl + Shift + X` để mở **Extensions**.
2. Gõ **Context7** vào ô tìm kiếm.
3. Nhấn **Install** bên cạnh tiện ích Context7.
4. Xong! Context7 sẽ tự động được thêm vào Zed.

#### Cách 2: Thêm thủ công vào Settings

Nếu bạn muốn cấu hình thủ công (hoặc extension không khả dụng):

1. Nhấn `Ctrl + ,` để mở settings.
2. Thêm `"context7"` vào phần `"context_servers"`:

```json
{
  "context_servers": {
    "cloudflare-bindings": {
      "url": "https://bindings.mcp.cloudflare.com/mcp"
    },
    "cloudflare-docs": {
      "url": "https://docs.mcp.cloudflare.com/mcp"
    },
    "context7": {
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```

3. Nhấn `Ctrl + S` để lưu.

#### Nâng cao: Lấy API key miễn phí

Mặc định, Context7 hoạt động mà không cần API key, nhưng sẽ có **giới hạn số lần sử dụng** (rate limit). Để sử dụng nhiều hơn:

1. Truy cập 👉 **https://context7.com/dashboard**
2. Đăng ký tài khoản miễn phí (có thể dùng GitHub để đăng nhập).
3. Tạo một **API key** mới.
4. Thêm API key vào cấu hình Zed (tham khảo tài liệu Context7 để biết cách thêm header vào settings).

> 💡 Với API key miễn phí, bạn sẽ có rate limit cao hơn đáng kể — đủ dùng cho hầu hết dự án cá nhân.

---

## 5. Kết nối Zed với WSL

**WSL** (Windows Subsystem for Linux) cho phép bạn chạy Linux (Ubuntu) bên trong Windows. Zed hỗ trợ kết nối trực tiếp vào WSL, giúp bạn chỉnh sửa file bên trong môi trường Linux mà vẫn dùng giao diện Zed trên Windows.

### Tại sao cần kết nối WSL?

- Nhiều công cụ phát triển web chạy tốt hơn trên Linux.
- Cloudflare Wrangler và Node.js thường được cài trong WSL.
- Bạn có thể viết code trong Zed (Windows) nhưng chạy code trong Ubuntu (WSL).

### Cách kết nối

1. **Mở Command Palette:** Nhấn `Ctrl + Shift + P`.

2. **Gõ:** `remote` hoặc `wsl`.

3. Chọn **"remote: connect to WSL"** từ danh sách kết quả.

4. Zed sẽ hiển thị danh sách các bản phân phối Linux (distributions) đã cài trên máy bạn. Chọn **Ubuntu** (hoặc bản phân phối bạn đang dùng).

5. Chờ vài giây để Zed thiết lập kết nối. Lần đầu có thể mất 1-2 phút vì Zed cần cài thêm một số thành phần vào WSL.

6. Khi kết nối thành công, bạn sẽ thấy ở góc dưới bên trái của Zed hiển thị **"WSL: Ubuntu"** (hoặc tên bản phân phối tương ứng).

### Sau khi kết nối

- Mở terminal trong Zed (`` Ctrl + ` ``), bạn sẽ thấy terminal đang chạy trong **Ubuntu**, không phải Windows.
- Mở file/thư mục (`Ctrl + O`) sẽ duyệt file trong **hệ thống file Linux**.
- Tất cả extensions và MCP servers vẫn hoạt động bình thường.

> 💡 **Mẹo:** Để ngắt kết nối WSL và quay về Windows, mở Command Palette (`Ctrl + Shift + P`) và gõ "remote: close remote connection".

---

## 6. Kiểm tra cấu hình

Sau khi hoàn thành tất cả các bước trên, hãy kiểm tra mọi thứ hoạt động đúng:

### Kiểm tra MCP Servers

1. Mở **Agent Panel**: `Ctrl + Shift + A`

2. Nhìn vào **phần cài đặt của Agent Panel** (thường có biểu tượng bánh răng ⚙️ hoặc nằm ở đầu panel).

3. Bạn sẽ thấy danh sách các MCP servers đã cấu hình. Mỗi server sẽ có **chỉ báo trạng thái**:
   - 🟢 **Xanh lá** = Đã kết nối thành công
   - 🔴 **Đỏ** = Lỗi kết nối
   - 🟡 **Vàng** = Đang kết nối

4. Tất cả các server sau đều cần hiển thị **xanh lá**:
   - `cloudflare-bindings`
   - `cloudflare-docs`
   - `context7`

### Kiểm tra bằng cách hỏi AI

Trong Agent Panel, gõ câu sau rồi nhấn Enter:

```
Liệt kê các MCP tools có sẵn từ Cloudflare
```

Nếu mọi thứ hoạt động đúng, AI sẽ trả lời với danh sách các tools từ Cloudflare MCP (ví dụ: tạo Worker, quản lý D1, quản lý KV, v.v.).

### Nếu gặp lỗi

| Vấn đề | Giải pháp |
|---|---|
| MCP server hiển thị đỏ | Kiểm tra lại file settings.json — có thể thiếu dấu phẩy hoặc ngoặc. Nhấn `Ctrl + ,` để mở lại và sửa. |
| Cloudflare yêu cầu đăng nhập liên tục | Thử đăng xuất và đăng nhập lại Cloudflare trên trình duyệt trước. |
| Context7 không phản hồi | Kiểm tra kết nối internet. Thử truy cập `https://mcp.context7.com` trên trình duyệt. |
| Agent Panel trống, không có model AI | Kiểm tra đã đăng nhập GitHub Copilot chưa (xem lại mục 2). |
| Zed bị treo hoặc chậm | Đóng và mở lại Zed. Nếu vẫn chậm, kiểm tra driver card đồ hoạ đã cập nhật chưa (Zed cần DirectX 11). |

---

## 🤖 Prompt thử với Copilot

Sau khi thiết lập xong, hãy thử các prompt (câu lệnh) sau trong **Agent Panel** (`Ctrl + Shift + A`) để kiểm tra mọi thứ hoạt động:

### Prompt 1: Tạo file HTML đơn giản

```
Tạo một file HTML đơn giản với tiêu đề Hello World
```

> AI sẽ tạo cho bạn một file HTML hoàn chỉnh. Đây là cách nhanh nhất để bắt đầu vibe coding!

### Prompt 2: Tra cứu tài liệu với Context7

```
Giải thích cách Cloudflare Workers hoạt động, sử dụng context7 để tra cứu tài liệu mới nhất
```

> AI sẽ dùng Context7 MCP để lấy tài liệu Cloudflare Workers mới nhất, sau đó giải thích cho bạn. Bạn sẽ thấy AI "gọi tool" trong quá trình trả lời.

### Prompt 3: Kiểm tra Cloudflare MCP

```
Liệt kê các MCP tools có sẵn từ Cloudflare
```

> AI sẽ liệt kê tất cả các tools mà Cloudflare MCP cung cấp — bao gồm quản lý Workers, D1 database, KV storage, R2 buckets, v.v.

---

## Bước tiếp theo

🎉 **Chúc mừng!** Bạn đã thiết lập xong Zed Editor với đầy đủ AI và MCP servers. Bây giờ bạn đã sẵn sàng cho "vibe coding" — viết ứng dụng bằng cách nói chuyện với AI!

➡️ Tiếp theo: **[Bài 04 - GitHub & Git](./04-github-git.md)**