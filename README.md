# Workshop Vibe Coding: biến ý tưởng thành sản phẩm (WS-006)

Bộ tài liệu cho học viên workshop của HVN GROUP, Thứ Sáu 11/12/2026.

## Đầu buổi: kiểm tra và chuẩn bị máy

1. Tạo một thư mục trống tên `vibe-coding` trong thư mục **Tài liệu** (Documents) của máy.
2. Mở thư mục đó trong **Claude Desktop** (chế độ **Code**) hoặc **ChatGPT** (**Codex**). Ứng dụng hỏi quyền đọc thư mục thì đồng ý.
3. Bấm nút chép ở góc phải khối dưới, dán vào khung chat rồi gửi. Máy hỏi xin phép thì bấm **Cho phép**. AI làm khoảng 15–25 phút,
   trong lúc đó bạn nghe phần giới thiệu.

```text
Bạn là trợ lý cài đặt máy cho tôi ngay đầu một buổi workshop. Tôi không biết lập trình. Hãy tự làm hết các việc dưới đây theo đúng thứ tự.
Trước mỗi việc, nói ngắn một câu tiếng Việt là sắp làm gì. Chỉ dừng lại khi cần tôi bấm đồng ý trên màn hình máy, và khi đó nói rõ tôi
sẽ thấy hộp thoại gì, bấm nút nào.

Mục tiêu: máy có Node.js bản 24 và Git; gói workshop nằm trong thư mục này, thư viện đã tải sẵn để xây CRM Mini từ Excel.

1. Kiểm máy: hệ điều hành (Windows hay macOS), loại chip (Intel/AMD hay Apple), ổ đĩa còn trống bao nhiêu, đã có Node.js và Git chưa,
   bản nào. Báo tôi bằng một bảng ngắn. Ổ còn dưới 3 GB thì dừng và báo tôi.
2. Node.js: cần bản chính 24 (lệnh node -v ra v24). Đã có v24 thì giữ nguyên. Chưa có hoặc khác bản 24 thì cài bản 24 mới nhất, chỉ
   lấy từ https://nodejs.org/dist/latest-v24.x/ đúng loại máy, và kiểm mã SHA-256 của tệp tải về theo SHASUMS256.txt ở cùng chỗ.
   Windows dùng tệp .msi, macOS dùng tệp .pkg; để hệ điều hành tự hiện hộp thoại xin quyền (trên macOS chạy bộ cài qua osascript
   "with administrator privileges" để tôi gõ mật khẩu máy vào hộp thoại của hệ thống). Tôi không có quyền quản trị thì chuyển sang
   bản nén (.zip trên Windows, .tar.gz trên macOS), giải nén vào thư mục riêng của tài khoản tôi và thêm vào PATH của tài khoản tôi.
   Không gỡ bản Node.js khác đang có; nếu có, đặt bản 24 đứng trước trong PATH và nói cho tôi biết.
3. Git: chưa có thì cài. Windows: dùng winget với gói Git.Git nếu máy có winget, không có thì tải bộ cài từ https://git-scm.com và
   giữ mọi lựa chọn mặc định. macOS: chạy xcode-select --install, nhắc tôi bấm Install trên hộp thoại hiện ra, rồi chờ cài xong.
   Git chưa có tên người dùng thì đặt tên là tên tài khoản máy, email là <tên tài khoản>@hoc-vien.local.
4. Sau mỗi lần cài, nạp lại PATH trong phiên làm việc này rồi kiểm bằng node -v, npm -v, git --version. Trên Windows, nếu PowerShell
   chặn lệnh npm vì chính sách chạy script thì dùng npm.cmd, không đổi chính sách của máy.
5. Tải gói workshop https://github.com/HVN-GROUP/ws006-vibe-coding/releases/latest/download/ws006-vibe-coding.zip, giải nén vào thư mục này; kiểm có crm-mini/du-lieu-mau/crm-mini.xlsx.
6. Trong thư mục chuan-bi của gói chạy npm install để thư viện vào bộ nhớ đệm của máy, xong thì xoá thư mục chuan-bi/node_modules.
7. Trong crm-mini, tạo tệp .env có một dòng SEED_PASSWORD=thu-workshop-2026 (mật khẩu chỉ cho dữ liệu giả trên máy). Không chạy app: app chưa được xây.
8. Cuối cùng in bảng "Đã sẵn sàng" gồm bốn dòng: Node.js, Git, Gói workshop, Thư viện tải sẵn. Mỗi dòng ghi Đạt hoặc Chưa đạt; dòng chưa đạt ghi lý do bằng lời dễ hiểu và việc tôi cần làm. Sau bảng, nhắc tôi thoát hẳn ứng dụng AI rồi mở lại một lần để ứng dụng nhận ra Node.js và Git vừa cài.

Quy tắc: chỉ cài Node.js 24, Git và thư viện trong chuan-bi; không đổi cài đặt nào khác của máy; không xoá tệp nào ngoài thư mục này. Gặp lỗi thì tự thử cách khác tối đa hai lần, vẫn lỗi thì dừng và báo tôi bằng lời dễ hiểu. Không bao giờ xin tôi dán mật khẩu, khoá hay token vào khung chat.
```

Mật khẩu `thu-workshop-2026` trong câu lệnh chỉ dùng cho dữ liệu giả trên máy bạn. Mật khẩu thật, khoá, token thì không bao giờ dán vào
khung chat.

## Tải gói

**[Tải ws006-vibe-coding.zip](https://github.com/HVN-GROUP/ws006-vibe-coding/releases/latest/download/ws006-vibe-coding.zip)**
(câu lệnh trên đã tự tải; chỉ tải tay khi AI báo không tải được). Giải nén vào thư mục `vibe-coding`.

| Thư mục | Nội dung |
|---|---|
| `crm-mini/` | Thư mục bạn sẽ xây app CRM Mini: lúc đầu chỉ có tệp Excel dữ liệu mẫu `du-lieu-mau/crm-mini.xlsx` |
| `chuan-bi/` | Danh sách thư viện để câu lệnh trên tải sẵn vào máy |
| `tai-lieu/` | Kiểm tra máy, sổ tay thực hành, câu lệnh mẫu, hướng dẫn đưa app lên Vibe Hosting, HVN Vibe Kit, tệp mẫu. Mở `tai-lieu/tai-lieu.html` để đọc cả bộ trên một trang |
| `vibe-kit/` | 8 skill HVN Vibe Kit, dùng khi máy không vào được GitHub (bình thường cài bằng link https://github.com/HVN-GROUP/hvn-vibe-kit) |

Dữ liệu trong tệp Excel là dữ liệu giả.

## Hỗ trợ

kythuat@hvn.vn · 024.9999.7777

---

HVN GROUP · www.hvn.vn
