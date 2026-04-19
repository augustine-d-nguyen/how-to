# Bước 2: Cài đặt Goose — Trợ lý AI tự động

> **Dành cho:** Người mới, chưa có kinh nghiệm lập trình, sử dụng Windows
> **Thời gian ước tính:** 10–15 phút
> **Cập nhật:** 2026
> **Yêu cầu:** WSL Ubuntu đã cài đặt ([Bài 01](01-setup-wsl-ubuntu.md)), tài khoản GitHub

> ⭐ **Goose là công cụ chính được khuyến nghị cho vibe coding** trong hướng dẫn này. So với Zed AI (chat/inline suggestions), Goose mạnh hơn rất nhiều — nó có thể tự chạy lệnh, tạo/sửa nhiều file, và thực hiện các tác vụ phức tạp một cách tự động. Hãy dùng Goose làm trợ lý chính, và Zed AI như công cụ bổ trợ khi cần gợi ý code nhanh trong editor.

---

## Mục lục

1. [Goose là gì?](#1-goose-là-gì)
2. [Cài đặt Goose trong WSL](#2-cài-đặt-goose-trong-wsl)
3. [Cấu hình Goose với GitHub Copilot](#3-cấu-hình-goose-với-github-copilot)
4. [Sử dụng Goose cơ bản](#4-sử-dụng-goose-cơ-bản)
5. [Cập nhật Goose](#5-cập-nhật-goose)
6. [Goose vs GitHub Copilot trong Zed](#6-goose-vs-github-copilot-trong-zed)
7. [Prompt thử với Copilot/Goose](#-prompt-thử-với-copilotgoose)

---

## 1. Goose là gì?

**Goose** là một **AI coding agent** (trợ lý AI lập trình tự động) mã nguồn mở, được phát triển bởi **Block** (công ty mẹ của Square). Khác với các trợ lý AI thông thường chỉ gợi ý code, Goose có thể:

- 🤖 **Tự chạy lệnh** trong terminal
- 📝 **Tạo và chỉnh sửa file** tự động
- 🔄 **Thực hiện nhiều bước** liên tiếp để hoàn thành một tác vụ phức tạp
- 💬 **Hiểu yêu cầu bằng ngôn ngữ tự nhiên** — bạn chỉ cần mô tả việc cần làm

Nói đơn giản: Nếu **GitHub Copilot** là người gợi ý câu trả lời, thì **Goose** là người **tự tay làm** luôn cho bạn. Bạn chỉ cần nói "Tạo cho tôi một trang web Hello World", Goose sẽ tạo file, viết code, và thậm chí chạy thử cho bạn xem.

---

## 2. Cài đặt Goose trong WSL

### 2.1 Mở Ubuntu

1. Nhấn phím **Windows**.
2. Gõ: `Ubuntu`
3. Nhấp vào **Ubuntu** trong kết quả tìm kiếm.
4. Cửa sổ Ubuntu sẽ mở với dấu nhắc lệnh quen thuộc.

### 2.2 Cài đặt bzip2 (nếu cần)

Goose cần công cụ **bzip2** để giải nén. Ubuntu có thể chưa có sẵn, nên hãy cài trước cho chắc:

```
sudo apt update && sudo apt install bzip2 -y
```

Nhấn **Enter**. Nếu hệ thống hỏi mật khẩu, hãy nhập mật khẩu Ubuntu bạn đã tạo ở [Bài 01](01-setup-wsl-ubuntu.md) (nhớ là sẽ không thấy ký tự nào hiện lên khi gõ — đây là bình thường).

### 2.3 Cài đặt Goose

Gõ lệnh sau (hoặc sao chép và dán):

```
curl -fsSL https://github.com/block/goose/releases/download/stable/download_cli.sh | bash
```

**Giải thích:**
- `curl -fsSL` = tải script cài đặt từ Internet một cách an toàn.
- `https://github.com/block/goose/...` = địa chỉ script cài đặt Goose chính thức trên GitHub.
- `| bash` = chạy script vừa tải.

Nhấn **Enter** và chờ khoảng **1–3 phút**. Bạn sẽ thấy các dòng chữ chạy trên màn hình khi Goose được tải và cài đặt.

> ⚠️ **Nếu gặp lỗi khi tải:** Hãy đảm bảo bạn đã cài bzip2 ở bước 2.2. Nếu vẫn lỗi, thử đóng Ubuntu rồi mở lại và chạy lại lệnh.

### 2.4 Kiểm tra Goose đã cài thành công

1. Gõ:

   ```
   goose --version
   ```

2. Nhấn **Enter**.

3. Bạn sẽ thấy số phiên bản, ví dụ:
   ```
   goose 1.x.x
   ```
   (Con số cụ thể có thể khác tùy thời điểm bạn cài đặt.)

> ✅ Goose đã được cài đặt thành công!

---

## 3. Cấu hình Goose với GitHub Copilot

Goose cần một **AI provider** (nhà cung cấp AI) để hoạt động. Chúng ta sẽ dùng **GitHub Copilot** — miễn phí nếu bạn đã có tài khoản GitHub!

### 3.1 Chạy lệnh cấu hình

Trong cửa sổ **Ubuntu**, gõ:

```
goose configure
```

Nhấn **Enter**.

### 3.2 Chọn Provider

Goose sẽ hiện danh sách các AI provider. Dùng **phím mũi tên lên/xuống** để di chuyển, tìm và chọn:

```
github_copilot
```

Nhấn **Enter** để xác nhận.

### 3.3 Đăng nhập GitHub

Goose sử dụng **GitHub device code** để xác thực — bạn **không cần API key**!

1. Sau khi chọn `github_copilot`, Goose sẽ hiển thị một **mã code** và một **đường link** trên màn hình, ví dụ:
   ```
   Please go to https://github.com/login/device
   and enter the code: ABCD-1234
   ```

2. **Mở trình duyệt web** (Chrome, Edge, Firefox...) trên Windows.

3. Truy cập địa chỉ: **https://github.com/login/device**

4. Đăng nhập tài khoản GitHub nếu được yêu cầu.

5. Nhập **mã code** hiển thị trên terminal (ví dụ: `ABCD-1234`).

6. Nhấp **Authorize** (Cho phép).

7. Quay lại cửa sổ Ubuntu — Goose sẽ tự nhận biết bạn đã đăng nhập thành công.

> 💡 **Mẹo:** Quy trình đăng nhập này giống hệt cách bạn đăng nhập Netflix hoặc YouTube trên TV — nhập mã code trên điện thoại/máy tính, xong!

### 3.4 Chọn Model AI

Sau khi xác thực thành công, Goose sẽ hỏi bạn chọn **model** (mô hình AI). Một số lựa chọn phổ biến:

| Model | Mô tả |
|---|---|
| `gpt-4o` | Model của OpenAI, nhanh và thông minh |
| `claude-sonnet-4` | Model của Anthropic, giỏi viết code |

Dùng **phím mũi tên** để chọn model bạn muốn, rồi nhấn **Enter**.

> 💡 **Gợi ý cho người mới:** Chọn `gpt-4o` hoặc `claude-sonnet-4` đều tốt. Bạn có thể đổi model sau bằng cách chạy lại `goose configure`.

> ✅ Goose đã được cấu hình thành công với GitHub Copilot!

---

## 4. Sử dụng Goose cơ bản

### 4.1 Bắt đầu một phiên làm việc

Trong cửa sổ **Ubuntu**, gõ:

```
goose session
```

Nhấn **Enter**. Bạn sẽ thấy Goose sẵn sàng nhận lệnh, với dấu nhắc tương tự:

```
goose>
```

### 4.2 Ra lệnh cho Goose

Bây giờ bạn có thể **gõ yêu cầu bằng tiếng Việt hoặc tiếng Anh**. Goose sẽ hiểu và thực hiện!

**Ví dụ 1 — Tạo file:**
```
Tạo một file HTML đơn giản với tiêu đề Hello World
```

Goose sẽ tự tạo file, viết code HTML, và cho bạn biết file nằm ở đâu.

**Ví dụ 2 — Giải thích dự án:**
```
Giải thích cấu trúc thư mục của dự án này
```

Goose sẽ tự chạy lệnh `ls`, đọc file, và giải thích cho bạn.

**Ví dụ 3 — Sửa lỗi:**
```
Sửa lỗi trong file index.ts
```

Goose sẽ đọc file, phân tích lỗi, và tự sửa cho bạn.

### 4.3 Thoát phiên làm việc

Khi muốn kết thúc, bạn có thể:

- Gõ `exit` rồi nhấn **Enter**, hoặc
- Nhấn tổ hợp phím **Ctrl + C**

> 💡 **Lưu ý:** Mỗi phiên làm việc (`session`) là một cuộc hội thoại riêng. Khi bạn thoát và bắt đầu phiên mới, Goose sẽ **không nhớ** những gì đã nói trước đó. Hãy hoàn thành công việc trong cùng một phiên nếu có thể.

---

## 5. Cập nhật Goose

Goose được cập nhật thường xuyên với các tính năng mới và bản sửa lỗi. Để cập nhật lên phiên bản mới nhất:

```
curl -fsSL https://github.com/block/goose/releases/download/stable/download_cli.sh | CONFIGURE=false bash
```

**Giải thích:**
- Lệnh này giống hệt lệnh cài đặt ban đầu, nhưng có thêm `CONFIGURE=false` để **bỏ qua** bước cấu hình (vì bạn đã cấu hình rồi).

Sau khi cập nhật, kiểm tra phiên bản mới bằng:

```
goose --version
```

> 💡 **Mẹo:** Nên cập nhật Goose mỗi **1–2 tuần** để có trải nghiệm tốt nhất.

---

## 6. Goose vs GitHub Copilot trong Zed

Bạn có thể thắc mắc: "Đã có Copilot trong Zed rồi, sao cần thêm Goose?" Câu trả lời: **chúng bổ sung cho nhau!**

| | GitHub Copilot trong Zed | Goose |
|---|---|---|
| **Hoạt động** | Tích hợp trong editor | Chạy trong terminal |
| **Gợi ý code** | ✅ Gợi ý inline khi bạn gõ | ❌ Không gợi ý inline |
| **Chat** | ✅ Chat panel trong Zed | ✅ Chat trong terminal |
| **Chạy lệnh terminal** | ⚠️ Hạn chế | ✅ Tự chạy bất kỳ lệnh nào |
| **Tạo/sửa nhiều file** | ⚠️ Từng file một | ✅ Nhiều file cùng lúc |
| **Tác vụ phức tạp** | ⚠️ Cần hướng dẫn từng bước | ✅ Tự lập kế hoạch và thực hiện |
| **Phù hợp cho** | Viết code hàng ngày | Tự động hóa tác vụ lớn |

**Kết luận:** Dùng **cả hai**! 🎯

- Dùng **Copilot trong Zed** khi bạn đang viết code và cần gợi ý nhanh.
- Dùng **Goose** khi bạn cần AI tự động hoàn thành một tác vụ lớn (tạo dự án, refactor code, chạy test, v.v.).

---

## 🤖 Prompt thử với Copilot/Goose

Sau khi cài đặt xong, hãy thử các prompt sau để làm quen với Goose:

### Prompt 1 — Tạo trang web đầu tiên (dùng trong Goose)

```
Tạo một thư mục tên "hello-world", bên trong tạo file index.html với nội dung trang web đơn giản có tiêu đề "Xin chào Thế giới", một đoạn văn giới thiệu bản thân, và một hình nền màu gradient.
```

> Goose sẽ tự tạo thư mục, viết file HTML hoàn chỉnh với CSS đẹp mắt. Bạn chỉ cần ngồi xem! ✨

### Prompt 2 — Khám phá hệ thống (dùng trong Goose)

```
Kiểm tra môi trường phát triển của tôi: liệt kê hệ điều hành, phiên bản bun, wrangler, và goose. Cho biết có thiếu công cụ nào không.
```

> Goose sẽ tự chạy các lệnh kiểm tra và tổng hợp kết quả cho bạn.

### Prompt 3 — Tìm hiểu Goose (dùng trong Copilot Chat)

```
Giải thích sự khác nhau giữa AI code assistant (như Copilot) và AI coding agent (như Goose). Khi nào nên dùng cái nào? Trả lời bằng tiếng Việt đơn giản.
```

> Dùng prompt này trong Copilot Chat (Zed) để hiểu rõ hơn khi nào dùng công cụ nào.

### Prompt 4 — Tạo script tự động (dùng trong Goose)

```
Tạo một bash script tên "setup-check.sh" để kiểm tra tất cả công cụ đã cài (bun, wrangler, goose, git). Script hiển thị ✅ nếu đã cài và ❌ nếu chưa cài, kèm phiên bản.
```

> Goose sẽ tạo script, và bạn có thể chạy nó bất cứ lúc nào để kiểm tra môi trường!

---

## 📌 Tóm tắt nhanh

```
# Cài bzip2 (nếu cần)
sudo apt update && sudo apt install bzip2 -y

# Cài Goose
curl -fsSL https://github.com/block/goose/releases/download/stable/download_cli.sh | bash

# Kiểm tra
goose --version

# Cấu hình với GitHub Copilot
goose configure
# → Chọn github_copilot → Đăng nhập GitHub → Chọn model

# Bắt đầu sử dụng
goose session

# Cập nhật Goose
curl -fsSL https://github.com/block/goose/releases/download/stable/download_cli.sh | CONFIGURE=false bash
```

---

⬅️ Trước: [01 - Cài đặt WSL Ubuntu & công cụ](01-setup-wsl-ubuntu.md)

➡️ Tiếp theo: [03 - Cài đặt Zed Editor](03-setup-zed-editor.md)