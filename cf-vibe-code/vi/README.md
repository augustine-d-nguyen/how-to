# Hướng Dẫn Vibe Code Web App với Cloudflare Developer Platform

Chào bạn! 👋 Đây là hướng dẫn **từng bước** dành cho người **không chuyên về lập trình** trên Windows, giúp bạn xây dựng và triển khai một web app hoàn chỉnh lên internet — chỉ cần mô tả ý tưởng bằng lời, để AI viết code giúp bạn.

> **Vibe Code** = Bạn mô tả → AI viết code → Bạn duyệt & deploy. Đơn giản vậy thôi!

---

## 🏗️ Kiến trúc tổng quan

```
┌─────────────────────────────────────────────────────────┐
│                      Máy tính của bạn (Windows)         │
│                                                         │
│   ┌───────────────────────────────────┐                 │
│   │  Zed Editor + GitHub Copilot (AI) │                 │
│   │  (Viết code trong WSL Ubuntu)     │                 │
│   └──────────────┬────────────────────┘                 │
│                  │ git push                             │
└──────────────────┼──────────────────────────────────────┘
                   │
                   ▼
          ┌────────────────┐     GitHub Actions
          │     GitHub      │────(tự động deploy)────┐
          └────────────────┘                         │
                                                     ▼
                                    ┌────────────────────────────┐
                                    │   Cloudflare Workers       │
                                    │   (Astro + Svelte SSR)     │
                                    │                            │
                                    │   ┌──────┐  ┌──────────┐  │
                                    │   │  D1  │  │ KV Store │  │
                                    │   │ (SQL)│  │ (cache)  │  │
                                    │   └──────┘  └──────────┘  │
                                    └────────────────────────────┘
                                              │
                                              ▼
                                        🌐 Người dùng
                                     truy cập web app
```

---

## 📚 Mục lục

| # | Chủ đề | Mô tả |
|---|--------|-------|
| 1 | [Cài đặt WSL Ubuntu & công cụ](01-setup-wsl-ubuntu.md) | Cài WSL, Ubuntu, Bun, Wrangler trên Windows |
| 2 | [Cài đặt Goose — Trợ lý AI tự động](02-setup-goose-copilot.md) | Cài đặt và cấu hình Goose AI agent với GitHub Copilot |
| 3 | [Cài đặt Zed Editor, Copilot & MCP Servers](03-setup-zed-editor.md) | Thiết lập trình soạn thảo code và trợ lý AI |
| 4 | [Tạo tài khoản GitHub & sử dụng Git](04-github-git.md) | Quản lý code với GitHub và các lệnh Git cơ bản |
| 5 | [Tạo tài khoản Cloudflare miễn phí](05-cloudflare-account.md) | Đăng ký và cấu hình tài khoản Cloudflare |
| 6 | [Khởi tạo dự án Astro + Svelte SSR](06-init-astro-project.md) | Tạo project web app đầu tiên của bạn |
| 7 | [Cấu hình tự động deploy với GitHub Actions](07-github-actions-deploy.md) | Push code lên GitHub → tự động lên internet |
| 8 | [Thêm D1 Database & KV Storage](08-d1-kv-bindings.md) | Lưu trữ dữ liệu với database và cache |

---

## ✅ Yêu cầu trước khi bắt đầu

- **Windows 10** (phiên bản 2004 trở lên) hoặc **Windows 11**
- **Kết nối internet** ổn định
- Không cần biết lập trình — hướng dẫn sẽ đi từng bước một! 🎉

---

## 🛠️ Công nghệ sử dụng

| Công nghệ | Mô tả |
|-----------|-------|
| **WSL (Windows Subsystem for Linux)** | Chạy môi trường Linux (Ubuntu) ngay trên Windows, nơi các công cụ lập trình hoạt động tốt nhất |
| **Bun** | Trình chạy JavaScript cực nhanh, thay thế Node.js — dùng để cài đặt thư viện và chạy project |
| **Wrangler** | Công cụ dòng lệnh của Cloudflare — dùng để quản lý và deploy ứng dụng |
| **Zed** | Trình soạn thảo code nhẹ, nhanh, hỗ trợ AI tích hợp sẵn |
| **GitHub Copilot** | Trợ lý AI viết code — bạn mô tả bằng lời, Copilot viết code giúp bạn |
| **Cloudflare Workers** | Nền tảng chạy web app trên hạ tầng toàn cầu của Cloudflare — nhanh, miễn phí cho mức sử dụng cơ bản |
| **Astro** | Framework xây dựng website hiện đại, tối ưu hiệu năng, hỗ trợ nhiều ngôn ngữ UI |
| **Svelte** | Thư viện giao diện người dùng — viết ít code, chạy nhanh, dễ hiểu |
| **D1** | Database SQL của Cloudflare — lưu trữ dữ liệu có cấu trúc (bảng, hàng, cột) |
| **KV (Key-Value)** | Bộ nhớ cache phân tán của Cloudflare — lưu trữ dữ liệu dạng key-value, truy xuất cực nhanh |

---

Bạn đã sẵn sàng chưa? Bắt đầu với **[Bước 1: Cài đặt WSL Ubuntu & công cụ →](01-setup-wsl-ubuntu.md)**

Chúc bạn vibe code vui vẻ! 🚀