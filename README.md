# Workshop Vibe Coding: biến ý tưởng thành sản phẩm (WS-006)

Bộ tài liệu cho học viên workshop của HVN GROUP, Thứ Sáu 11/12/2026.

## Đầu buổi: chuẩn bị thư mục và cài đặt máy

1. Trong thư mục **Tài liệu** (Documents), tạo thư mục `vibe-coding`.
2. Tải gói [ws006-vibe-coding.zip](https://github.com/HVN-GROUP/ws006-vibe-coding/releases/latest/download/ws006-vibe-coding.zip),
   giải nén thành thư mục `ws006-vibe-coding` nằm trong `vibe-coding`. Mở `ws006-vibe-coding` thấy ba thư mục `crm-mini`,
   `tai-lieu`, `vibe-kit` là đúng.
3. Mở thư mục `vibe-coding` trong Claude (chế độ **Code**) hoặc ChatGPT (**Codex**). Ứng dụng hỏi quyền đọc thư mục thì đồng ý.
4. Bấm nút chép ở góc phải khối dưới, dán vào khung chat rồi gửi. Máy hỏi xin phép thì bấm **Cho phép**. AI cài Node.js 24, Git và chép bộ skill vào dự án trong khoảng 10–20 phút.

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

Máy hỏi mật khẩu thì chỉ gõ vào hộp thoại của máy. Mật khẩu thật, khoá, token thì không bao giờ dán vào khung chat.

## Câu lệnh trong buổi

Mở **[Câu lệnh xây CRM nội bộ](tai-lieu/3-cau-lenh-mau.md)** (Bước 0 tới Bước 7), bấm nút chép ở góc mỗi khối câu lệnh, dán vào khung chat của công cụ AI.

| Tài liệu | Dùng khi |
|---|---|
| [1. Cài đặt máy đầu buổi](tai-lieu/1-huong-dan-chuan-bi.md) | Phút đầu: câu lệnh A, bảng "Đã sẵn sàng" |
| [2. Sổ tay thực hành](tai-lieu/2-so-tay-thuc-hanh.md) | Lịch 120 phút, từng bước, bị kẹt thì làm gì |
| [3. Câu lệnh xây CRM nội bộ](tai-lieu/3-cau-lenh-mau.md) | Mọi câu lệnh trong buổi (Bước 0–7), bảng kiểm, khi gặp sự cố |
| [4. Hướng dẫn đưa app lên Vibe Hosting](tai-lieu/4-huong-dan-deploy.md) | Kết nối Vibe Hosting, đưa lên, quay lại bản cũ |
| [5. HVN Vibe Kit](tai-lieu/5-hvn-vibe-kit.md) | Bộ skill 8 bước, dùng cho app của riêng bạn sau buổi |
| [6. GitHub](tai-lieu/6-github.md) | Sau buổi: cất mã app lên GitHub, làm cùng đồng nghiệp, đổi máy |
| [Tệp mẫu](tai-lieu/file-mau/) | Mẫu AGENTS.md, CLAUDE.md, checklist 10 điểm, thẻ thuật ngữ, công nghệ CRM Mini |

## Tải gói

**[Tải ws006-vibe-coding.zip](https://github.com/HVN-GROUP/ws006-vibe-coding/releases/latest/download/ws006-vibe-coding.zip)**
Trong buổi không cần tải gói: mọi người bắt đầu từ thư mục `crm-mini` trống, câu lệnh bối cảnh tự tải tệp Excel mẫu ([crm-mini.xlsx](https://github.com/HVN-GROUP/ws006-vibe-coding/releases/latest/download/crm-mini.xlsx)). Gói chứa tài liệu, bộ skill và bản dự phòng.

| Thư mục | Nội dung |
|---|---|
| `crm-mini/` | Bản dự phòng của thư mục khởi đầu: chỉ có tệp Excel dữ liệu mẫu `du-lieu-mau/crm-mini.xlsx` |
| `chuan-bi/` | Danh sách thư viện của app, dùng để tải sẵn khi mạng yếu |
| `tai-lieu/` | Kiểm tra máy, sổ tay thực hành, câu lệnh mẫu, hướng dẫn đưa app lên Vibe Hosting, HVN Vibe Kit, tệp mẫu. Mở `tai-lieu/tai-lieu.html` để đọc cả bộ trên một trang |
| `vibe-kit/` | 8 skill HVN Vibe Kit, dùng khi máy không vào được GitHub (bình thường cài bằng link https://github.com/HVN-GROUP/hvn-vibe-kit) |

Dữ liệu trong tệp Excel là dữ liệu giả.

## Hỗ trợ

kythuat@hvn.vn · 024.9999.7777

---

HVN GROUP · www.hvn.vn
