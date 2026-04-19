# 📦 Bài 3: GitHub & Git — Quản lý mã nguồn cho người mới bắt đầu

> **Mục tiêu:** Sau bài này, bạn sẽ có tài khoản GitHub, biết kết nối an toàn từ máy tính đến GitHub, và sử dụng được các lệnh Git cơ bản để quản lý code của mình.

---

## 📖 GitHub là gì? Git là gì?

Trước khi bắt đầu, hãy hiểu đơn giản:

- **Git** = Một công cụ giúp bạn **theo dõi mọi thay đổi** trong code. Giống như tính năng "Version History" trong Google Docs — bạn có thể xem lại, quay về phiên bản cũ bất cứ lúc nào.
- **GitHub** = Một **kho lưu trữ mã nguồn trên đám mây** (cloud). Giống như Google Drive nhưng dành riêng cho code. Bạn lưu code lên đó để:
  - 💾 Không sợ mất dữ liệu
  - 👥 Làm việc nhóm dễ dàng
  - 🌍 Chia sẻ code với cộng đồng
  - 🤖 AI Copilot có thể đọc và hỗ trợ code của bạn tốt hơn

---

## 1. 🆕 Tạo tài khoản GitHub

### Bước 1: Truy cập trang GitHub

Mở trình duyệt web (Chrome, Edge, Firefox...) và truy cập:

👉 **https://github.com**

### Bước 2: Bấm "Sign up"

Ở góc trên bên phải trang web, bạn sẽ thấy nút **"Sign up"** (Đăng ký). Bấm vào đó.

### Bước 3: Nhập thông tin đăng ký

GitHub sẽ hỏi bạn từng bước một:

#### 📧 a) Nhập địa chỉ email

```
Enter your email address: your.email@gmail.com
```

- Dùng email cá nhân thật của bạn (Gmail, Outlook, Yahoo... đều được)
- Đây là email bạn sẽ dùng để đăng nhập và nhận thông báo

#### 🔑 b) Tạo mật khẩu

```
Create a password: ********
```

- Mật khẩu phải **ít nhất 8 ký tự**
- Nên kết hợp chữ hoa, chữ thường, số và ký tự đặc biệt
- Ví dụ: `MyGitHub@2024!` (đừng dùng đúng mật khẩu này nhé 😄)
- **Ghi nhớ mật khẩu này** — viết ra giấy hoặc lưu vào trình quản lý mật khẩu

#### 👤 c) Chọn tên người dùng (username)

```
Enter a username: tên-bạn-chọn
```

- Đây là **tên hiển thị công khai** của bạn trên GitHub
- Chỉ dùng chữ cái, số và dấu gạch ngang (`-`)
- Không dùng dấu tiếng Việt, không có khoảng trắng
- Ví dụ: `nguyen-van-a`, `andev2024`, `my-coding-journey`
- **Chọn cẩn thận** vì tên này sẽ xuất hiện trong link profile của bạn: `github.com/tên-bạn-chọn`

#### ✅ d) Xác minh bạn không phải robot

- GitHub sẽ cho bạn giải một câu đố nhỏ (puzzle) để xác minh
- Làm theo hướng dẫn trên màn hình (thường là chọn hình ảnh hoặc xoay hình)

#### 📩 e) Bấm "Create account"

Bấm nút xanh **"Create account"** để hoàn tất đăng ký.

### Bước 4: Xác minh email

- Mở hộp thư email bạn đã đăng ký
- Tìm email từ **GitHub** với tiêu đề kiểu "Please verify your email address"
- Nếu không thấy, kiểm tra thư mục **Spam/Junk**
- Mở email và bấm vào **nút xác nhận** hoặc nhập mã code được gửi
- Sau khi xác nhận, tài khoản GitHub của bạn đã sẵn sàng! 🎉

### Bước 5: Hoàn tất thiết lập (tùy chọn)

GitHub có thể hỏi thêm một số câu hỏi:
- "What kind of work do you do?" → Chọn **Student** hoặc **Personal**
- "What are you interested in?" → Bỏ qua hoặc chọn tùy thích
- Bạn có thể bấm **"Skip"** để bỏ qua tất cả

> 💡 **Mẹo:** Sau khi tạo tài khoản, hãy vào **Settings → Profile** để thêm ảnh đại diện và mô tả ngắn về bản thân. Điều này giúp profile của bạn chuyên nghiệp hơn.

---

## 2. 🛠️ Cài đặt Git trong WSL Ubuntu

> **Lưu ý:** Bạn cần đã cài WSL Ubuntu từ bài trước. Nếu chưa, hãy quay lại bài trước để cài đặt.

### Mở Ubuntu

- Bấm phím **Windows** trên bàn phím
- Gõ **Ubuntu**
- Bấm Enter để mở cửa sổ terminal Ubuntu

### Kiểm tra Git đã được cài chưa

Trong cửa sổ Ubuntu, gõ lệnh sau và bấm **Enter**:

```
git --version
```

**Nếu thấy kết quả kiểu như:**

```
git version 2.43.0
```

→ ✅ Git đã được cài sẵn! (con số phiên bản có thể khác, không sao cả)

**Nếu thấy thông báo lỗi kiểu "command not found":**

→ ❌ Git chưa được cài. Gõ lệnh sau để cài đặt:

```
sudo apt update && sudo apt install git -y
```

- `sudo` = chạy với quyền quản trị (admin)
- `apt update` = cập nhật danh sách phần mềm
- `apt install git` = cài đặt Git
- `-y` = tự động đồng ý cài đặt (không cần bấm Y xác nhận)
- Hệ thống có thể hỏi mật khẩu → gõ mật khẩu Ubuntu của bạn (khi gõ sẽ **không hiện ký tự** gì trên màn hình, đây là bình thường, cứ gõ xong bấm Enter)

Sau khi cài xong, kiểm tra lại:

```
git --version
```

### Cấu hình thông tin cá nhân cho Git

Git cần biết bạn là ai để ghi nhận vào lịch sử thay đổi code. Gõ **2 lệnh sau** (thay bằng tên và email thật của bạn):

```
git config --global user.name "Tên của bạn"
```

```
git config --global user.email "email@example.com"
```

**Ví dụ cụ thể:**

```
git config --global user.name "Nguyen Van A"
git config --global user.email "nguyenvana@gmail.com"
```

> ⚠️ **Quan trọng:** Email ở đây phải **trùng với email** bạn đã đăng ký GitHub ở bước 1. Điều này giúp GitHub nhận diện đúng bạn khi bạn đẩy code lên.

**Kiểm tra lại cấu hình:**

```
git config --global --list
```

Bạn sẽ thấy kết quả kiểu:

```
user.name=Nguyen Van A
user.email=nguyenvana@gmail.com
```

→ ✅ Nếu đúng tên và email, bạn đã cấu hình thành công!

---

## 3. 🔐 Thiết lập SSH Key (để kết nối an toàn với GitHub)

### SSH Key là gì?

Hãy tưởng tượng SSH Key như một **cặp chìa khóa và ổ khóa**:
- **Private key** (khóa riêng) = chìa khóa, lưu trên máy bạn, **không bao giờ chia sẻ**
- **Public key** (khóa công khai) = ổ khóa, bạn đưa cho GitHub giữ

Khi bạn kết nối đến GitHub, máy bạn dùng chìa khóa (private key) để chứng minh "đây là tôi" mà không cần gõ mật khẩu mỗi lần.

### Bước 1: Tạo SSH Key

Trong cửa sổ Ubuntu, gõ lệnh sau (thay email bằng email GitHub của bạn):

```
ssh-keygen -t ed25519 -C "email@example.com"
```

**Ví dụ:**

```
ssh-keygen -t ed25519 -C "nguyenvana@gmail.com"
```

Hệ thống sẽ hỏi 3 câu — **bấm Enter cho tất cả** (dùng giá trị mặc định):

```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/username/.ssh/id_ed25519):  ← Bấm Enter
Enter passphrase (empty for no passphrase):                            ← Bấm Enter
Enter same passphrase again:                                           ← Bấm Enter
```

Bạn sẽ thấy một hình ảnh ngẫu nhiên kiểu:

```
Your identification has been saved in /home/username/.ssh/id_ed25519
Your public key has been saved in /home/username/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx nguyenvana@gmail.com
The key's randomart image is:
+--[ED25519 256]--+
|       .o+..     |
|      . o.=      |
|       + = +     |
|        B * o    |
+----[SHA256]-----+
```

→ ✅ SSH Key đã được tạo thành công!

### Bước 2: Khởi động SSH Agent

SSH Agent là chương trình chạy ngầm giúp quản lý khóa SSH. Gõ:

```
eval "$(ssh-agent -s)"
```

Bạn sẽ thấy kết quả kiểu:

```
Agent pid 12345
```

(con số có thể khác, không sao cả)

### Bước 3: Thêm khóa vào SSH Agent

```
ssh-add ~/.ssh/id_ed25519
```

Kết quả:

```
Identity added: /home/username/.ssh/id_ed25519 (nguyenvana@gmail.com)
```

### Bước 4: Sao chép Public Key

Gõ lệnh sau để **hiển thị** nội dung public key:

```
cat ~/.ssh/id_ed25519.pub
```

Bạn sẽ thấy một dòng dài bắt đầu bằng `ssh-ed25519`:

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI... nguyenvana@gmail.com
```

> 🖱️ **Cách sao chép:** Dùng chuột **bôi đen toàn bộ dòng** (từ `ssh-ed25519` đến hết email), sau đó:
> - Bấm chuột phải → **Copy**
> - Hoặc bấm **Ctrl + Shift + C** (trong terminal Ubuntu)

### Bước 5: Thêm Public Key vào GitHub

Chuyển sang trình duyệt web và làm theo các bước sau:

1. Đăng nhập vào **https://github.com**
2. Bấm vào **ảnh đại diện** của bạn (góc trên bên phải)
3. Chọn **"Settings"** (Cài đặt)
4. Ở menu bên trái, tìm và bấm **"SSH and GPG keys"**
5. Bấm nút xanh **"New SSH key"**
6. Điền thông tin:
   - **Title** (Tiêu đề): Đặt tên để nhận biết, ví dụ `My Windows Laptop WSL`
   - **Key type**: Giữ nguyên là **Authentication Key**
   - **Key**: **Dán (Ctrl + V)** nội dung public key bạn đã sao chép ở bước trước
7. Bấm **"Add SSH key"**
8. GitHub có thể yêu cầu nhập lại mật khẩu GitHub để xác nhận

→ ✅ SSH Key đã được thêm vào GitHub!

### Bước 6: Kiểm tra kết nối

Quay lại cửa sổ Ubuntu, gõ:

```
ssh -T git@github.com
```

**Lần đầu** kết nối, bạn sẽ thấy câu hỏi:

```
The authenticity of host 'github.com (...)' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

→ Gõ **yes** rồi bấm **Enter**

Nếu thành công, bạn sẽ thấy:

```
Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

→ 🎉 **Chúc mừng!** Máy tính của bạn đã kết nối an toàn với GitHub!

> ⚠️ **Nếu gặp lỗi "Permission denied":**
> - Kiểm tra lại xem bạn đã copy đúng **toàn bộ** public key chưa
> - Đảm bảo key trên GitHub không bị thừa khoảng trắng hoặc xuống dòng
> - Thử xóa key trên GitHub và thêm lại từ đầu

---

## 4. 📚 Các lệnh Git cơ bản

Đây là những lệnh Git bạn sẽ dùng hàng ngày. Hãy **không cần học thuộc** — dùng bảng này làm tài liệu tra cứu:

### 🗂️ Bảng lệnh Git thường dùng

| Lệnh | Ý nghĩa | Giải thích dễ hiểu |
|-------|----------|---------------------|
| `git init` | Khởi tạo repository mới | Biến một thư mục thường thành thư mục Git (bắt đầu theo dõi thay đổi) |
| `git clone <url>` | Tải repository từ GitHub về máy | Tải toàn bộ code + lịch sử từ GitHub về máy tính của bạn |
| `git status` | Xem trạng thái các file đã thay đổi | Kiểm tra xem file nào đã sửa, file nào chưa lưu |
| `git add .` | Đánh dấu tất cả file để chuẩn bị lưu | Chọn các file muốn lưu vào "bản nháp" (dấu `.` = tất cả) |
| `git commit -m "mô tả"` | Lưu thay đổi với ghi chú | Lưu "bản nháp" thành một mốc lịch sử kèm ghi chú |
| `git push` | Đẩy code lên GitHub | Upload code từ máy bạn lên GitHub |
| `git pull` | Tải code mới nhất từ GitHub về | Download code mới nhất từ GitHub về máy bạn |
| `git branch` | Xem nhánh hiện tại | Xem bạn đang làm việc trên nhánh nào |
| `git checkout -b <tên>` | Tạo nhánh mới | Tạo "bản sao" để thử nghiệm mà không ảnh hưởng code chính |
| `git log --oneline` | Xem lịch sử commit | Xem danh sách tất cả các lần lưu (commit) trước đó |

### 🔄 Hiểu quy trình Git qua sơ đồ

Hãy hình dung quy trình làm việc với Git như sau:

```
  Bạn viết code        Chọn file để lưu      Lưu thành mốc        Đẩy lên đám mây
       │                     │                     │                     │
       ▼                     ▼                     ▼                     ▼
┌──────────────┐       ┌───────────┐       ┌────────────┐       ┌──────────────┐
│   Working    │       │  Staging  │       │   Local    │       │              │
│  Directory   │──────▶│   Area    │──────▶│   Repo     │──────▶│   GitHub     │
│  (Thư mục   │  git  │  (Khu vực │  git  │  (Kho lưu  │  git  │  (Kho lưu   │
│  làm việc)   │  add  │  chuẩn bị)│ commit│  trữ máy)  │  push │  trữ đám    │
└──────────────┘       └───────────┘       └────────────┘       │  mây)        │
                                                  ▲              └──────────────┘
                                                  │                     │
                                                  │      git pull       │
                                                  └─────────────────────┘
                                                   Tải code mới nhất về
```

**Giải thích từng bước:**

1. **Working Directory** (Thư mục làm việc): Nơi bạn viết và chỉnh sửa code trên máy tính
2. **`git add`**: Chọn những file bạn muốn lưu → đưa vào Staging Area
3. **Staging Area** (Khu vực chuẩn bị): Như một "giỏ hàng" — bạn chọn xong rồi mới "thanh toán"
4. **`git commit`**: "Thanh toán" — lưu tất cả file trong Staging Area thành một mốc lịch sử
5. **Local Repo** (Kho lưu trữ trên máy): Nơi Git lưu toàn bộ lịch sử trên máy bạn
6. **`git push`**: Đẩy lịch sử từ máy bạn lên GitHub (đám mây)
7. **`git pull`**: Kéo code mới nhất từ GitHub về máy bạn (khi người khác đã thay đổi)

### 💡 Giải thích thêm một số lệnh

#### `git add` — Có nhiều cách dùng:

```
git add .                   # Thêm TẤT CẢ file đã thay đổi
git add ten-file.txt        # Chỉ thêm 1 file cụ thể
git add src/                # Thêm tất cả file trong thư mục src/
```

#### `git commit` — Ghi chú nên rõ ràng:

```
git commit -m "Thêm trang chủ"              # ✅ Tốt — mô tả rõ làm gì
git commit -m "Sửa lỗi hiển thị menu"       # ✅ Tốt
git commit -m "update"                        # ❌ Không tốt — không biết update gì
git commit -m "fix"                           # ❌ Không tốt — sửa cái gì?
```

#### `git log --oneline` — Xem lịch sử gọn:

```
a1b2c3d Sửa lỗi hiển thị menu
e4f5g6h Thêm trang chủ
i7j8k9l Commit đầu tiên
```

Mỗi dòng là một commit với mã ngắn và ghi chú.

---

## 5. 🚀 Tạo Repository đầu tiên

Hãy thực hành tạo repository (repo) đầu tiên từ đầu đến cuối!

### Bước 1: Tạo Repository trên GitHub

1. Đăng nhập **https://github.com**
2. Bấm dấu **"+"** ở góc trên bên phải
3. Chọn **"New repository"**
4. Điền thông tin:
   - **Repository name** (Tên repo): `my-first-repo` (hoặc tên bạn thích, không dấu tiếng Việt, không khoảng trắng)
   - **Description** (Mô tả — tùy chọn): `Repository đầu tiên của tôi`
   - **Public** ✅ (chọn cái này — ai cũng có thể xem)
   - ☑️ Đánh dấu **"Add a README file"** (tạo sẵn file README)
5. Bấm nút xanh **"Create repository"**

→ ✅ Repository đã được tạo trên GitHub!

### Bước 2: Clone Repository về WSL

Quay lại cửa sổ Ubuntu:

1. Trước tiên, tạo thư mục để chứa code (nếu chưa có):

```
mkdir -p ~/projects
cd ~/projects
```

2. Sao chép link SSH của repo:
   - Trên trang repo GitHub, bấm nút xanh **"<> Code"**
   - Chọn tab **"SSH"**
   - Copy link (dạng `git@github.com:username/my-first-repo.git`)

3. Clone về máy (thay `username` bằng tên GitHub của bạn):

```
git clone git@github.com:username/my-first-repo.git
```

4. Di chuyển vào thư mục repo:

```
cd my-first-repo
```

5. Kiểm tra nội dung:

```
ls -la
```

Bạn sẽ thấy file `README.md` đã có sẵn.

### Bước 3: Thực hiện thay đổi đầu tiên

1. Mở và chỉnh sửa file README:

```
echo "# My First Repository" > README.md
echo "" >> README.md
echo "Đây là repository đầu tiên của tôi! 🎉" >> README.md
echo "" >> README.md
echo "Tôi đang học Git và GitHub." >> README.md
```

2. Tạo thêm một file mới:

```
echo "console.log('Hello World!');" > hello.js
```

### Bước 4: Kiểm tra trạng thái

```
git status
```

Bạn sẽ thấy:

```
On branch main
Changes not staged for commit:
  modified:   README.md

Untracked files:
  hello.js
```

- **modified: README.md** = file đã sửa nhưng chưa đánh dấu để lưu
- **Untracked: hello.js** = file mới chưa được Git theo dõi

### Bước 5: Thêm file vào Staging Area

```
git add .
```

Kiểm tra lại:

```
git status
```

Bạn sẽ thấy các file chuyển sang màu xanh:

```
Changes to be committed:
  modified:   README.md
  new file:   hello.js
```

### Bước 6: Commit (lưu thay đổi)

```
git commit -m "Cập nhật README và thêm file hello.js"
```

Kết quả:

```
[main abc1234] Cập nhật README và thêm file hello.js
 2 files changed, 6 insertions(+), 1 deletion(-)
 create mode 100644 hello.js
```

### Bước 7: Push lên GitHub

```
git push
```

Hoặc đầy đủ hơn (lần đầu tiên):

```
git push origin main
```

Kết quả:

```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
...
To github.com:username/my-first-repo.git
   1234567..abc1234  main -> main
```

### Bước 8: Kiểm tra trên GitHub

1. Quay lại trình duyệt
2. Mở lại trang repo: `https://github.com/username/my-first-repo`
3. **Refresh** trang (bấm F5)
4. Bạn sẽ thấy:
   - File `README.md` đã được cập nhật nội dung mới
   - File `hello.js` đã xuất hiện
   - Dòng commit "Cập nhật README và thêm file hello.js" hiển thị bên cạnh mỗi file

→ 🎉 **Tuyệt vời! Bạn đã hoàn thành quy trình Git đầu tiên!**

### 📝 Tóm tắt quy trình bạn vừa làm

```
Tạo repo trên GitHub
        │
        ▼
git clone (tải về máy)
        │
        ▼
Viết code / Chỉnh sửa file
        │
        ▼
git add . (đánh dấu file)
        │
        ▼
git commit -m "ghi chú" (lưu lại)
        │
        ▼
git push (đẩy lên GitHub)
        │
        ▼
Kiểm tra trên GitHub ✅
```

> 💡 **Từ giờ mỗi khi bạn thay đổi code, chỉ cần lặp lại 3 bước cuối:**
> 1. `git add .`
> 2. `git commit -m "mô tả thay đổi"`
> 3. `git push`

---

## ❓ Câu hỏi thường gặp

**Q: Tôi quên mật khẩu GitHub thì sao?**
A: Vào https://github.com → bấm "Sign in" → bấm "Forgot password?" → làm theo hướng dẫn qua email.

**Q: `git push` bị lỗi "rejected" thì sao?**
A: Thường do code trên GitHub mới hơn máy bạn. Chạy `git pull` trước, rồi `git push` lại.

**Q: Tôi lỡ commit sai thì có sửa được không?**
A: Có! Dùng `git commit --amend -m "ghi chú mới"` để sửa commit gần nhất. Nhưng chỉ dùng khi **chưa push**.

**Q: Tôi muốn bỏ qua một số file (không đẩy lên GitHub)?**
A: Tạo file `.gitignore` trong thư mục repo và liệt kê tên file/thư mục muốn bỏ qua. Ví dụ:

```
node_modules/
.env
*.log
```

---

## 🤖 Prompt thử với Copilot

Sau khi đã thiết lập xong GitHub và Git, hãy thử hỏi AI Copilot những câu sau để hiểu sâu hơn:

> **"Hướng dẫn tôi tạo một repository mới trên GitHub và clone về máy"**

> **"Giải thích sự khác nhau giữa git add, git commit và git push"**

> **"Tạo file .gitignore phù hợp cho dự án Node.js/Bun"**

---

## ✅ Checklist — Bạn đã hoàn thành bài này khi:

- [ ] Có tài khoản GitHub và đã xác minh email
- [ ] Git đã được cài đặt trong WSL Ubuntu
- [ ] Đã cấu hình `user.name` và `user.email` cho Git
- [ ] Đã tạo SSH Key và thêm vào GitHub
- [ ] `ssh -T git@github.com` hiển thị "Hi username!"
- [ ] Đã tạo repository đầu tiên trên GitHub
- [ ] Đã clone, chỉnh sửa, commit và push thành công

---

> **Bài tiếp theo:** Chúng ta sẽ bắt đầu tạo dự án thực tế đầu tiên! 🚀