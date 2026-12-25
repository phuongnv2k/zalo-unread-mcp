<div align="center">

# 📬 Zalo Unread Messages — MCP Server

**Đọc và tóm tắt tin nhắn Zalo chưa đọc, ngay trong Claude / Cursor / Codex...**

[![npm](https://img.shields.io/npm/v/zalo-unread-mcp?color=cb3837&label=npm&logo=npm)](https://www.npmjs.com/package/zalo-unread-mcp)
[![platform](https://img.shields.io/badge/platform-Windows%2064--bit-0078D6?logo=windows)](#cài-đặt-không-cần-python)
[![license](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-repo-181717?logo=github)](https://github.com/phuongnv2k/zalo-unread-mcp)

</div>

---

Đọc và tóm tắt tin nhắn Zalo **có bật thông báo nhưng chưa đọc** — **read-only**, **không gắn cờ đã đọc** trên Zalo PC. Dùng được với Claude Desktop, Claude Code, Cursor, Codex CLI, Gemini CLI, Antigravity... qua giao thức [MCP](https://modelcontextprotocol.io/).

> ⚠️ Yêu cầu: **Windows 64-bit**, đã cài và đăng nhập **Zalo PC**.

## 🚀 Cài đặt (không cần Python)

Chọn 1 trong 3 cách — cách nào cũng tự dò các app AI có trên máy và tự ghi cấu hình MCP server, không cần sửa file tay.

| Cách | Dùng khi | Thao tác |
|---|---|---|
| **npx** | Có sẵn Node.js | `npx -y zalo-unread-mcp` |
| **`.mcpb`** | Chỉ dùng Claude Desktop | Tải [`zalo-unread-mcp.mcpb`](zalo-unread-mcp.mcpb) → **Settings → Extensions** → kéo thả vào |
| **`.exe`** | App khác (Claude Code, Cursor, Codex, Gemini CLI, Antigravity...) | Tải [`zalo-unread-mcp.exe`](zalo-unread-mcp.exe) → bấm đúp chạy |

Sau khi cài, **thoát hẳn** app AI rồi mở lại để nhận cấu hình mới.

> Lần đọc đầu tiên (hoặc khi phiên hết hạn), Zalo PC có thể tự tắt/bật lại trong vài giây để lấy session mới. Phiên đăng nhập lưu cục bộ tại `%LOCALAPPDATA%\zalo-unread-mcp` — không gửi đi đâu khác.

## 💬 Dùng thế nào

Chỉ cần nhắn:

> "Kiểm tra tin nhắn Zalo chưa đọc hôm nay"
> "Tóm tắt tin Zalo chưa đọc"

Tool tự lọc bỏ các cuộc trò chuyện đang tắt thông báo, kéo toàn bộ tin nhắn chưa đọc, và **không bao giờ** gọi API đánh dấu đã đọc.

## ⚠️ Lưu ý

Đây là công cụ cá nhân, dùng chính session Zalo PC của bạn, thông qua API nội bộ không chính thức của Zalo — **không phải** sản phẩm được Zalo hỗ trợ. Dùng theo rủi ro của bạn.

## 📄 License

[PolyForm Noncommercial License 1.0.0](LICENSE) — **được dùng, sửa, chia sẻ tự do cho mục đích phi thương mại**; **không được dùng vào mục đích thương mại** (bán, tích hợp vào sản phẩm/dịch vụ trả phí...). Chi tiết xem file [`LICENSE`](LICENSE).

## 🔗 Liên kết

- **npm:** https://www.npmjs.com/package/zalo-unread-mcp
- **GitHub:** https://github.com/phuongnv2k/zalo-unread-mcp

## ☕ Donate

Nếu công cụ này hữu ích, ủng hộ mình một ly cà phê qua MB Bank:

<div align="center">
<img src="assets/qr-donate.svg" alt="QR donate MB Bank" width="240" />

| Ngân hàng | Số tài khoản | Chủ tài khoản |
|---|---|---|
| MB Bank | `816357` | NGUYỄN VIỆT PHƯƠNG |

</div>
