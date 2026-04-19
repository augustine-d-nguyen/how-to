# Bước 1: Cài đặt WSL Ubuntu & Công cụ phát triển trên Windows

> **Cập nhật:** 2026  
> **Dành cho:** Người dùng Windows 11 chưa có kinh nghiệm lập trình  
> **Thời gian ước tính:** 20–30 phút  
> **Yêu cầu:** Windows 11 (đã cập nhật mới nhất), kết nối Internet ổn định

---

## 📖 Tổng quan

Hướng dẫn này sẽ giúp bạn cài đặt môi trường phát triển web trên Windows bằng cách sử dụng **WSL** (Windows Subsystem for Linux). Sau khi hoàn thành, máy tính của bạn sẽ có cấu trúc như sau:

```
Windows 11
  └── WSL 2 (Ubuntu)
        ├── Bun (JavaScript runtime & trình quản lý gói)
        └── Wrangler (Cloudflare CLI)
```

**Giải thích đơn giản:**

- **WSL (Windows Subsystem for Linux):** Cho phép bạn chạy hệ điều hành Linux (cụ thể là Ubuntu) ngay bên trong Windows mà không cần cài máy ảo. Hầu hết các công cụ phát triển web hiện đại hoạt động tốt nhất trên Linux.
- **Ubuntu:** Một phiên bản Linux phổ biến, dễ dùng, miễn phí.
- **Bun:** Trình chạy JavaScript cực nhanh, thay thế Node.js. Dùng để chạy code và cài đặt các thư viện.
- **Wrangler:** Công cụ dòng lệnh (CLI) của Cloudflare, dùng để triển khai ứng dụng web lên Cloudflare Workers/Pages.

---

## Bước 1: Cài đặt WSL và Ubuntu

### 1.1 Mở PowerShell với quyền Administrator

Bạn cần mở **PowerShell** hoặc **Terminal** với quyền quản trị viên (Administrator). Làm theo **một trong hai cách** sau:

**Cách 1 – Dùng nút Start:**

1. Nhìn xuống góc **dưới bên trái** màn hình, bạn sẽ thấy **biểu tượng Windows** (nút Start).
2. **Nhấp chuột phải** vào biểu tượng Windows đó (nhấp chuột **phải**, không phải trái).
3. Một menu sẽ hiện lên. Tìm và nhấp vào **"Terminal (Admin)"** hoặc **"Windows PowerShell (Admin)"**.
4. Một hộp thoại sẽ hiện lên hỏi *"Do you want to allow this app to make changes to your device?"* (Bạn có muốn cho phép ứng dụng này thay đổi thiết bị?).
5. Nhấp **"Yes"** (Có).

**Cách 2 – Dùng thanh tìm kiếm:**

1. Nhấn phím **Windows** trên bàn phím (phím có biểu tượng cửa sổ, nằm giữa phím Ctrl và Alt).
2. Gõ: `PowerShell`
3. Trong kết quả tìm kiếm, bạn sẽ thấy **"Windows PowerShell"**.
4. Nhấp vào **"Run as administrator"** (Chạy với tư cách quản trị viên) ở phía bên phải.
5. Nhấp **"Yes"** khi được hỏi.

> 💡 **Mẹo:** Bạn sẽ biết mình đã mở đúng nếu tiêu đề cửa sổ có chữ **"Administrator"**.

### 1.2 Chạy lệnh cài đặt WSL

Sau khi cửa sổ PowerShell (Admin) đã mở, bạn sẽ thấy một màn hình đen (hoặc xanh đậm) với con trỏ nhấp nháy.

1. Gõ chính xác lệnh sau (hoặc sao chép và dán):

   ```
   wsl --install
   ```

2. Nhấn phím **Enter**.

3. Hệ thống sẽ bắt đầu tải và cài đặt. Bạn sẽ thấy các dòng chữ chạy trên màn hình, ví dụ:
   ```
   Installing: Virtual Machine Platform
   Installing: Windows Subsystem for Linux
   Installing: Ubuntu
   ```

4. **Chờ đợi** cho đến khi quá trình hoàn tất. Có thể mất **5–15 phút** tùy tốc độ mạng.

> ⚠️ **Lưu ý:** Lệnh `wsl --install` sẽ tự động cài đặt **WSL phiên bản 2** và hệ điều hành **Ubuntu** (phiên bản mới nhất). Bạn không cần làm gì thêm.

### 1.3 Khởi động lại máy tính

Sau khi cài đặt xong, hệ thống sẽ yêu cầu bạn khởi động lại máy tính.

1. **Lưu** tất cả công việc đang làm dở (đóng các file Word, Excel, v.v.).
2. Nhấp vào nút **Start** (biểu tượng Windows) → **Power** (biểu tượng nguồn) → **Restart** (Khởi động lại).
3. Chờ máy tính khởi động lại hoàn toàn.

### 1.4 Tạo tài khoản Ubuntu

Sau khi máy tính khởi động lại:

1. Cửa sổ **Ubuntu** có thể **tự động mở**. Nếu không, hãy:
   - Nhấn phím **Windows**.
   - Gõ: `Ubuntu`
   - Nhấp vào **Ubuntu** trong kết quả tìm kiếm.

2. Lần đầu tiên mở, Ubuntu sẽ yêu cầu bạn tạo tài khoản:
   ```
   Enter new UNIX username:
   ```
   - Gõ một **tên người dùng** (viết thường, không dấu, không khoảng trắng). Ví dụ: `minh`, `hoa`, `dev`.
   - Nhấn **Enter**.

3. Tiếp theo, hệ thống sẽ hỏi mật khẩu:
   ```
   New password:
   ```
   - Gõ một **mật khẩu** (bạn sẽ **không thấy** ký tự nào hiện lên khi gõ – đây là bình thường, Linux ẩn mật khẩu để bảo mật).
   - Nhấn **Enter**.

4. Nhập lại mật khẩu để xác nhận:
   ```
   Retype new password:
   ```
   - Gõ lại **chính xác** mật khẩu vừa nhập.
   - Nhấn **Enter**.

5. Nếu thành công, bạn sẽ thấy dòng chữ tương tự:
   ```
   minh@DESKTOP-ABCDEF:~$
   ```
   Đây là **dấu nhắc lệnh** (command prompt) của Ubuntu. Con trỏ nhấp nháy ở cuối dòng nghĩa là hệ thống đang sẵn sàng nhận lệnh.

> 💡 **Quan trọng:** Hãy **ghi nhớ** mật khẩu này! Bạn sẽ cần dùng nó mỗi khi cài đặt phần mềm (khi hệ thống yêu cầu nhập mật khẩu với lệnh `sudo`).

### 1.5 Kiểm tra phiên bản WSL

Mở lại **PowerShell** (không cần Admin lần này):

1. Nhấn phím **Windows**, gõ `PowerShell`, nhấp vào **Windows PowerShell**.
2. Gõ:
   ```
   wsl --list --verbose
   ```
3. Nhấn **Enter**.
4. Bạn sẽ thấy kết quả tương tự:
   ```
     NAME      STATE           VERSION
   * Ubuntu    Running         2
   ```

> ✅ **Kiểm tra:** Cột **VERSION** phải hiển thị số **2**. Nếu hiển thị số 1, xem phần [Xử lý sự cố](#-xử-lý-sự-cố) ở cuối tài liệu.

---

## Bước 2: Cập nhật Ubuntu

Giống như Windows cần Windows Update, Ubuntu cũng cần được cập nhật để có các bản vá bảo mật và phần mềm mới nhất.

### 2.1 Mở Ubuntu

1. Nhấn phím **Windows**.
2. Gõ: `Ubuntu`
3. Nhấp vào **Ubuntu** trong kết quả tìm kiếm.
4. Cửa sổ Ubuntu sẽ mở với dấu nhắc lệnh quen thuộc.

### 2.2 Chạy lệnh cập nhật

1. Gõ lệnh sau (hoặc sao chép và dán):

   ```
   sudo apt update && sudo apt upgrade -y
   ```

   **Giải thích từng phần:**
   - `sudo` = chạy lệnh với quyền quản trị viên (tương tự "Run as Administrator" trên Windows).
   - `apt update` = tải danh sách các bản cập nhật mới nhất.
   - `&&` = sau khi lệnh trước hoàn thành thì chạy lệnh tiếp theo.
   - `apt upgrade -y` = cài đặt tất cả bản cập nhật (`-y` nghĩa là tự động đồng ý, không hỏi lại).

2. Nhấn **Enter**.

3. Hệ thống sẽ hỏi mật khẩu:
   ```
   [sudo] password for minh:
   ```
   - Gõ **mật khẩu** bạn đã tạo ở Bước 1.4 (nhớ là sẽ không thấy ký tự nào hiện lên).
   - Nhấn **Enter**.

4. Chờ đợi. Quá trình này có thể mất **3–10 phút**. Bạn sẽ thấy nhiều dòng chữ chạy trên màn hình – đây là bình thường.

5. Khi hoàn tất, bạn sẽ thấy dấu nhắc lệnh xuất hiện lại:
   ```
   minh@DESKTOP-ABCDEF:~$
   ```

> ✅ Ubuntu đã được cập nhật!

---

## Bước 3: Cài đặt Bun (JavaScript runtime & trình quản lý gói)

### Bun là gì?

**Bun** là một trình chạy JavaScript (JavaScript runtime) cực kỳ nhanh, được thiết kế để **thay thế Node.js**. So với Node.js:

- ⚡ Bun **nhanh hơn đáng kể** (khởi động nhanh, cài đặt gói nhanh).
- 📦 Bun **tích hợp sẵn** trình quản lý gói (package manager), không cần cài `npm` riêng.
- 🧪 Bun có sẵn công cụ chạy test và bundler.

Nói đơn giản: Bun là "bộ não" giúp máy tính hiểu và chạy code JavaScript/TypeScript.

### 3.1 Cài đặt Bun

Trong cửa sổ **Ubuntu** (nếu đã đóng, mở lại từ Start menu):

1. Gõ lệnh sau:

   ```
   curl -fsSL https://bun.com/install | bash
   ```

   **Giải thích:**
   - `curl` = công cụ tải file từ Internet.
   - `-fsSL` = các tùy chọn để tải an toàn và im lặng (không hiển thị tiến trình tải).
   - `https://bun.com/install` = địa chỉ script cài đặt Bun.
   - `| bash` = chạy script vừa tải.

2. Nhấn **Enter**.

3. Chờ khoảng **30 giây đến 2 phút**. Khi hoàn thành, bạn sẽ thấy thông báo tương tự:
   ```
   bun was installed successfully to ~/.bun/bin/bun
   ```

### 3.2 Kích hoạt Bun trong terminal hiện tại

Sau khi cài xong, Bun chưa sẵn sàng sử dụng ngay trong cửa sổ terminal hiện tại. Bạn cần chạy:

```
source ~/.bashrc
```

Nhấn **Enter**.

> 💡 **Giải thích:** Lệnh `source ~/.bashrc` "nạp lại" cấu hình terminal. Nếu bạn không chạy lệnh này, bạn có thể đóng cửa sổ Ubuntu rồi mở lại – cũng có tác dụng tương tự.

### 3.3 Kiểm tra Bun đã cài thành công

1. Gõ:

   ```
   bun --version
   ```

2. Nhấn **Enter**.

3. Bạn sẽ thấy số phiên bản, ví dụ:
   ```
   1.2.3
   ```
   (Con số cụ thể có thể khác tùy thời điểm bạn cài đặt, miễn là bắt đầu bằng `1.` là được.)

> ✅ Bun đã được cài đặt thành công!

---

## Bước 4: Cài đặt Wrangler (Cloudflare CLI)

### Wrangler là gì?

**Wrangler** là công cụ dòng lệnh (CLI – Command Line Interface) chính thức của **Cloudflare**. Nó cho phép bạn:

- 🚀 **Triển khai** (deploy) ứng dụng web lên Cloudflare Workers và Cloudflare Pages.
- 🧪 **Chạy thử** ứng dụng trên máy tính trước khi đưa lên Internet.
- ⚙️ **Quản lý** cấu hình và tài nguyên Cloudflare từ terminal.

Nói đơn giản: Wrangler giúp bạn **đưa website/ứng dụng lên Internet** thông qua nền tảng Cloudflare.

### 4.1 Cài đặt Wrangler bằng Bun

Trong cửa sổ **Ubuntu**:

1. Gõ lệnh sau:

   ```
   bun add -g wrangler@latest
   ```

   **Giải thích:**
   - `bun add` = lệnh cài đặt gói (package) thông qua Bun.
   - `-g` = cài đặt **toàn cục** (global), nghĩa là bạn có thể dùng Wrangler ở bất kỳ thư mục nào.
   - `wrangler@latest` = cài phiên bản **mới nhất** của Wrangler.

2. Nhấn **Enter**.

3. Chờ khoảng **1–3 phút**. Bạn sẽ thấy nhiều dòng chữ chạy trên màn hình khi Bun tải và cài đặt các file cần thiết.

4. Khi hoàn tất, dấu nhắc lệnh sẽ xuất hiện lại.

### 4.2 Kiểm tra Wrangler đã cài thành công

1. Gõ:

   ```
   wrangler --version
   ```

2. Nhấn **Enter**.

3. Bạn sẽ thấy kết quả tương tự:
   ```
    ⛅️ wrangler 3.x.x
   ```

> ✅ Wrangler đã được cài đặt thành công!

---

## Bước 5: Kiểm tra toàn bộ môi trường

Bây giờ hãy kiểm tra lại **tất cả** các công cụ đã cài đặt. Trong cửa sổ **Ubuntu**, chạy từng lệnh sau:

### Bảng kiểm tra

| # | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|
| 1 | `wsl --list --verbose` *(chạy trong PowerShell)* | Ubuntu – VERSION 2 |
| 2 | `cat /etc/os-release` | Ubuntu + số phiên bản |
| 3 | `bun --version` | 1.x.y |
| 4 | `wrangler --version` | wrangler 3.x.y (hoặc mới hơn) |

### Chạy kiểm tra nhanh trong Ubuntu

Bạn có thể chạy tất cả kiểm tra cùng lúc bằng cách sao chép và dán đoạn lệnh sau:

```
echo "=== Kiểm tra môi trường phát triển ===" && echo "" && echo "1. Hệ điều hành:" && cat /etc/os-release | head -2 && echo "" && echo "2. Bun:" && bun --version && echo "" && echo "3. Wrangler:" && wrangler --version && echo "" && echo "=== Hoàn tất kiểm tra ==="
```

Nếu tất cả các mục đều hiển thị phiên bản, **môi trường của bạn đã sẵn sàng!** 🎉

---

## 🛠 Xử lý sự cố

### Vấn đề 1: Lệnh `wsl --install` bị lỗi

**Triệu chứng:** Khi chạy `wsl --install`, hệ thống báo lỗi hoặc không tải được Ubuntu.

**Cách khắc phục:** Thử dùng tùy chọn tải từ web:

```
wsl --install --web-download
```

Lệnh này sẽ tải Ubuntu trực tiếp từ Internet thay vì từ Microsoft Store, giúp tránh một số lỗi liên quan đến Store.

Nếu vẫn không được, hãy đảm bảo:
- Windows 11 đã được **cập nhật đầy đủ** (Settings → Windows Update → Check for updates).
- Tính năng **Virtualization** đã bật trong BIOS (thường đã bật sẵn trên máy tính đời mới).

---

### Vấn đề 2: WSL hiển thị VERSION 1 thay vì 2

**Triệu chứng:** Khi chạy `wsl --list --verbose`, cột VERSION hiển thị **1**.

**Cách khắc phục:** Chuyển đổi sang WSL 2 bằng lệnh (trong PowerShell Admin):

```
wsl --set-version Ubuntu 2
```

Chờ vài phút để hệ thống chuyển đổi. Sau đó kiểm tra lại bằng `wsl --list --verbose`.

---

### Vấn đề 3: Lệnh `bun` không tìm thấy sau khi cài

**Triệu chứng:** Sau khi cài Bun, khi gõ `bun --version` thì thấy lỗi:
```
bun: command not found
```

**Cách khắc phục:**

1. **Cách nhanh:** Đóng cửa sổ Ubuntu hoàn toàn, rồi mở lại từ Start menu.

2. **Cách thủ công:** Nếu cách trên không hiệu quả, thêm Bun vào PATH bằng cách chạy:

   ```
   echo 'export BUN_INSTALL="$HOME/.bun"' >> ~/.bashrc
   echo 'export PATH="$BUN_INSTALL/bin:$PATH"' >> ~/.bashrc
   source ~/.bashrc
   ```

   Sau đó thử lại `bun --version`.

---

### Vấn đề 4: Lệnh `wrangler` không tìm thấy sau khi cài

**Triệu chứng:** Sau khi cài Wrangler bằng `bun add -g`, khi gõ `wrangler --version` thì thấy lỗi:
```
wrangler: command not found
```

**Cách khắc phục:**

Kiểm tra xem thư mục global bin của Bun có trong PATH không:

```
echo $PATH | tr ':' '\n' | grep bun
```

Nếu không thấy dòng nào chứa `.bun`, chạy:

```
echo 'export PATH="$HOME/.bun/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Sau đó thử lại `wrangler --version`.

---

### Vấn đề 5: Quên mật khẩu Ubuntu

**Cách khắc phục:** Mở **PowerShell** (không cần Admin) và chạy:

```
wsl -u root
```

Sau đó đặt lại mật khẩu cho user của bạn (thay `minh` bằng username thật):

```
passwd minh
```

Nhập mật khẩu mới hai lần, sau đó gõ `exit` để thoát.

---

## 🤖 Prompt thử với Copilot

Sau khi hoàn thành cài đặt, bạn có thể thử các prompt sau trong **GitHub Copilot** (hoặc AI assistant khác) để kiểm tra và tìm hiểu thêm:

### Prompt 1 – Kiểm tra môi trường
```
Kiểm tra phiên bản bun và wrangler đã cài trong WSL Ubuntu. Nếu thiếu cái nào, hướng dẫn cài đặt lại.
```

### Prompt 2 – Hiểu về WSL
```
Giải thích WSL là gì và tại sao cần dùng nó để phát triển web. Trả lời bằng tiếng Việt, dùng ví dụ đơn giản cho người mới.
```

### Prompt 3 – Tạo dự án đầu tiên
```
Tạo một dự án Cloudflare Worker đơn giản bằng Bun và Wrangler trong WSL Ubuntu. Hướng dẫn từng bước từ tạo thư mục đến chạy thử trên máy.
```

---

## 📌 Tóm tắt nhanh

```
# Cài WSL + Ubuntu (trong PowerShell Admin)
wsl --install

# Cập nhật Ubuntu (trong Ubuntu terminal)
sudo apt update && sudo apt upgrade -y

# Cài Bun
curl -fsSL https://bun.com/install | bash
source ~/.bashrc

# Cài Wrangler
bun add -g wrangler@latest

# Kiểm tra
bun --version
wrangler --version
```

---

> **Bước tiếp theo:** Sau khi môi trường đã sẵn sàng, bạn có thể chuyển sang bài tiếp theo để tạo dự án đầu tiên trên Cloudflare! 🚀