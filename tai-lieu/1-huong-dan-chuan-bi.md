# Cài đặt máy đầu buổi

Thứ Sáu 11/12/2026 · 120 phút · Diễn giả: Nguyễn Minh Vượng · HVN GROUP

Hôm nay bạn sẽ tự xây CRM Mini từ tệp Excel, rồi đưa app lên một đường link thật. Phần kiểm tra và cài đặt máy diễn ra ngay đầu buổi, trong lúc nghe phần kiến thức nền. Bạn không cần làm trước ở nhà.

Mang laptop có sạc và công cụ AI đã đăng nhập gói trả phí: Claude Desktop (chế độ Code) hoặc ChatGPT (Codex).

## Bước 1. Mở công cụ AI

1. Tạo thư mục trống `vibe-coding` trong Tài liệu (Documents).
2. Mở thư mục đó trong Claude Desktop ở chế độ Code hoặc ChatGPT ở Codex. Cho phép công cụ đọc thư mục khi được hỏi.

## Bước 2. Dán câu lệnh cài đặt

Chép câu lệnh dưới đây (in trên slide và ở đầu trang `https://github.com/HVN-GROUP/ws006-vibe-coding`, có nút chép), dán vào khung chat rồi gửi. AI cài Node.js 24, Git và bộ skill HVN Vibe Kit; thứ gì máy đã có thì bỏ qua.

```text
Cài giúp tôi ba thứ. Tự làm hết, chỉ dừng khi cần tôi bấm đồng ý. Cần mật khẩu máy thì để hệ điều hành tự hiện hộp thoại, không
hỏi trong chat. Thứ gì đã có thì bỏ qua.
1. Node.js 24: Windows cài bằng PowerShell, macOS cài qua Homebrew (chưa có Homebrew thì cài Homebrew trước).
2. Git: Windows cài bằng PowerShell, macOS cài qua Homebrew.
3. Bộ skill HVN Vibe Kit: làm theo mục "Hướng dẫn cài cho AI" ở https://github.com/HVN-GROUP/hvn-vibe-kit
4. Xong thì in bảng "Đã sẵn sàng" ba dòng Node.js, Git, Bộ skill; mỗi dòng ghi Đạt hoặc Chưa đạt kèm lý do dễ hiểu.
```

## Bước 3. Bấm đồng ý khi được hỏi

| Bạn thấy | Làm gì |
|---|---|
| Công cụ AI xin chạy lệnh, tải hoặc ghi tệp | Bấm Cho phép (Allow, Approve). |
| Windows xin quyền thay đổi máy | Bấm Yes. |
| macOS xin mật khẩu máy | Chỉ gõ vào hộp thoại hệ thống, không gõ vào chat. |
| macOS hỏi cài command line developer tools | Bấm Install rồi Agree. |

AI có thể chạy 10–20 phút (macOS chưa có Homebrew lâu hơn). Muốn biết đang ở đâu, hỏi: "Đang làm tới bước nào rồi?"

## Bước 4. Kiểm bảng Đã sẵn sàng

| Dòng | Kết quả cần thấy |
|---|---|
| Node.js | Đạt, phiên bản chính 24 |
| Git | Đạt |
| Bộ skill | Đạt, gõ `/` (Claude) hoặc `$` (Codex) thấy `tim-hieu` |

Nếu dòng nào Chưa đạt, giơ tay để trợ giảng giúp. Khi cả ba dòng đạt, thoát hẳn công cụ AI rồi mở lại để công cụ nhận bộ skill. App bắt đầu từ thư mục trống; tệp Excel mẫu được tải ở phần bối cảnh dự án (câu lệnh E).

## Nếu bị kẹt

| Tình huống | Cách làm |
|---|---|
| AI không cài được bộ skill | Trợ giảng chép thư mục `vibe-kit/` từ USB; hoặc cứ làm tiếp, bộ skill chỉ cần từ bước soát lỗi và đưa lên. |
| macOS không cài được Homebrew | Tải Node.js 24 bản `.pkg` ở `https://nodejs.org/dist/latest-v24.x/`, cài bằng tay; Git có sẵn sau khi bấm Install cho command line developer tools. |
| Máy công ty không cho cài phần mềm | Nhờ AI cài Node.js 24 bản nén vào thư mục tài khoản của bạn; vẫn không được thì làm theo cặp hoặc nhờ IT cài Node.js 24 và Git. |
| Claude trên Windows cần Git trước khi chạy | Tải Git từ `https://git-scm.com/download/win`, cài với lựa chọn mặc định, mở lại Claude. |
| Hết hạn mức AI | Làm theo cặp hoặc nhận bản app hoàn chỉnh từ trợ giảng để tiếp tục phần đưa lên. |

Chỉ dùng dữ liệu giả trong buổi. Mật khẩu `thu-workshop-2026` là mật khẩu thử; không dán mật khẩu thật, khoá hay token vào chat.

---

HVN GROUP · www.hvn.vn
