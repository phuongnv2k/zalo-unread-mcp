# Zalo Unread Messages (MCP)

Đọc và tóm tắt tin nhắn Zalo **có bật thông báo nhưng chưa đọc** (read-only, không gắn cờ đã đọc trên Zalo PC) — dùng với Claude, Claude Code, Cursor, Codex, Gemini CLI, Antigravity... qua giao thức MCP.

- **GitHub:** https://github.com/phuongnv2k/zalo-unread-mcp
- **npm:** https://www.npmjs.com/package/zalo-unread-mcp

Yêu cầu: **Windows 64-bit**, đã cài và đăng nhập **Zalo PC**.

## Cài đặt (không cần Python)

### Cách 1 — npx (cần Node.js)
```powershell
npx -y zalo-unread-mcp
```
Tự dò các app AI có trên máy và ghi cấu hình MCP server cho từng app.

### Cách 2 — Claude Desktop: kéo thả `.mcpb`
1. Tải [`zalo-unread-mcp.mcpb`](zalo-unread-mcp.mcpb) ở trên.
2. Mở Claude Desktop → **Settings → Extensions** → kéo file vừa tải vào (hoặc bấm **Install from file**).
3. Thoát hẳn Claude Desktop rồi mở lại.

### Cách 3 — Mọi app khác (Claude Code, Cursor, Codex, Gemini CLI, Antigravity...)
1. Tải [`zalo-unread-mcp.exe`](zalo-unread-mcp.exe) ở trên.
2. Bấm đúp để chạy — nó tự dò các app AI có trên máy và tự ghi cấu hình MCP server cho từng app.
3. Thoát hẳn app AI rồi mở lại.

> Lần đọc đầu tiên (hoặc khi phiên hết hạn), Zalo PC có thể bị tắt và mở lại trong vài giây để lấy session mới. Phiên đăng nhập lưu cục bộ tại `%LOCALAPPDATA%\zalo-unread-mcp`, không gửi đi đâu khác.

## Dùng thế nào

Chỉ cần nhắn: **"Kiểm tra tin nhắn Zalo chưa đọc hôm nay"** (hoặc *"Tóm tắt tin Zalo chưa đọc"*). Tool tự lọc các cuộc trò chuyện đang tắt thông báo, kéo toàn bộ tin nhắn chưa đọc, và **không bao giờ** gọi API đánh dấu đã đọc.

## Lưu ý

Đây là công cụ cá nhân, dùng chính session Zalo PC của bạn, thông qua API nội bộ không chính thức của Zalo — không phải sản phẩm được Zalo hỗ trợ. Dùng theo rủi ro của bạn.

## ☕ Donate

Nếu công cụ này hữu ích, ủng hộ mình một ly cà phê qua MB Bank:

<img src="assets/qr-donate.svg" alt="QR donate MB Bank" width="260" />

- **Ngân hàng:** MB Bank
- **Số tài khoản:** `816357`
- **Chủ tài khoản:** NGUYỄN VIỆT PHƯƠNG
