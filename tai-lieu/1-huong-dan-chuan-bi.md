# Cài đặt máy đầu buổi

Thứ Sáu 11/12/2026 · 9h00–12h00 · Diễn giả: Nguyễn Minh Vượng · HVN GROUP

Hôm nay bạn sẽ tự xây một CRM nội bộ từ tệp Excel mẫu, rồi đưa app lên một đường link thật. Phần kiểm tra và cài đặt máy diễn ra ngay đầu buổi, trong lúc nghe phần kiến thức nền. Bạn không cần làm trước ở nhà.

Mang laptop có sạc và công cụ AI đã đăng nhập gói trả phí: Claude Desktop (chế độ Code) hoặc ChatGPT (Codex).

## Bước 1. Chuẩn bị thư mục và mở công cụ AI

1. Trong thư mục **Tài liệu** (Documents), tạo thư mục `vibe-coding`.
2. Tải gói [ws006-vibe-coding.zip](https://github.com/HVN-GROUP/ws006-vibe-coding/releases/latest/download/ws006-vibe-coding.zip),
   giải nén thành thư mục `ws006-vibe-coding` nằm trong `vibe-coding`. Mở `ws006-vibe-coding` thấy ba thư mục `crm-mini`,
   `tai-lieu`, `vibe-kit` là đúng.
3. Mở thư mục `vibe-coding` trong Claude (chế độ **Code**) hoặc ChatGPT (**Codex**). Ứng dụng hỏi quyền đọc thư mục thì đồng ý.

## Bước 2. Dán câu lệnh cài đặt

Chép câu lệnh dưới đây (in trên slide, và ở đầu trang `https://github.com/HVN-GROUP/ws006-vibe-coding` có nút chép), dán vào khung chat rồi gửi. AI cài Node.js 24, Git và chép bộ skill HVN Vibe Kit từ gói vào dự án; thứ gì máy đã có thì bỏ qua.

```text
Cài giúp tôi ba thứ. Tự làm hết, chỉ dừng khi cần tôi bấm đồng ý. Cần mật khẩu máy thì để hệ điều hành tự hiện hộp thoại, không hỏi
trong chat. Thứ gì đã có thì bỏ qua.
1. Node.js 24: Windows cài bằng PowerShell, macOS cài qua Homebrew (chưa có Homebrew thì cài Homebrew trước).
2. Git: Windows cài bằng PowerShell, macOS cài qua Homebrew.
3. Bộ skill HVN Vibe Kit, cài riêng cho dự án này: nếu bạn là Claude thì chép từng thư mục con của ws006-vibe-coding/vibe-kit/claude/
   vào .claude/skills/; nếu bạn là Codex thì chép từng thư mục con của ws006-vibe-coding/vibe-kit/codex/ vào .agents/skills/. Giữ
   nguyên mọi tệp bên trong. Kiểm đủ 8 skill: tim-hieu, xin-y-kien, len-ke-hoach, lam, kiem-thu, soat-loi, danh-gia-bao-mat, dua-len;
   mỗi skill có tệp SKILL.md.
Xong thì in bảng "Đã sẵn sàng" ba dòng Node.js, Git, Bộ skill; mỗi dòng ghi Đạt hoặc Chưa đạt kèm lý do dễ hiểu.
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

Nếu dòng nào Chưa đạt, giơ tay để trợ giảng giúp. Khi cả ba dòng đạt, thoát hẳn công cụ AI rồi mở lại thư mục `vibe-coding` để công cụ nhận bộ skill. Bước tiếp theo (bối cảnh dự án) ở `3-cau-lenh-mau.md`, Bước 2.

## Nếu bị kẹt

| Tình huống | Cách làm |
|---|---|
| AI không cài được bộ skill | Kiểm gói đã giải nén đúng chỗ (`vibe-coding/ws006-vibe-coding/vibe-kit`), rồi gửi lại câu thứ 3 của câu lệnh; vẫn lỗi thì nhờ trợ giảng. |
| Không tải được gói | Trợ giảng chép `ws006-vibe-coding.zip` từ USB. |
| macOS không cài được Homebrew | Tải Node.js 24 bản `.pkg` ở `https://nodejs.org/dist/latest-v24.x/`, cài bằng tay; Git có sẵn sau khi bấm Install cho command line developer tools. |
| Máy công ty không cho cài phần mềm | Nhờ AI cài Node.js 24 bản nén vào thư mục tài khoản của bạn; vẫn không được thì làm theo cặp hoặc nhờ IT cài Node.js 24 và Git. |
| Claude trên Windows cần Git trước khi chạy | Tải Git từ `https://git-scm.com/download/win`, cài với lựa chọn mặc định, mở lại Claude. |
| Hết hạn mức AI | Làm theo cặp hoặc nhận bản app hoàn chỉnh từ trợ giảng để tiếp tục phần đưa lên. |

Chỉ dùng dữ liệu giả trong buổi. Mật khẩu `thu-workshop-2026` là mật khẩu thử; không dán mật khẩu thật, khoá hay token vào chat.

---

HVN GROUP · www.hvn.vn
