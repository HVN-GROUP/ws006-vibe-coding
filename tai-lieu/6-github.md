# GitHub: cất mã app lên mạng (làm sau buổi)

Trong buổi, Git chỉ chạy trên máy của bạn: mỗi bước đạt, AI lưu một mốc vào lịch sử ngay trong thư mục `crm-mini`. Như vậy là đủ
để làm app. Tài liệu này dành cho lúc bạn muốn cất mã app lên mạng, làm cùng người khác, hoặc làm tiếp trên máy khác. Không bắt
buộc, kết nối lúc nào cũng được.

## Git và GitHub khác nhau thế nào

| | Git | GitHub |
|---|---|---|
| Là gì | Công cụ ghi lịch sử phiên bản, chạy trên máy bạn | Trang web cất bản sao lịch sử đó trên mạng (github.com) |
| Giống | Nút "lịch sử phiên bản" của Google Docs | Google Drive giữ bản sao của thư mục đó |
| Cần tài khoản | Không | Có, đăng ký miễn phí |
| Mất máy thì | Mất cả lịch sử | Lịch sử vẫn còn trên mạng |

## Khi nào nên kết nối GitHub

- App bắt đầu có dữ liệu hoặc quy trình quan trọng: muốn có bản sao mã ở nơi khác ngoài máy mình.
- Làm cùng đồng nghiệp hoặc nhờ người khác xem mã: mỗi người làm trên máy mình, gộp lại qua GitHub.
- Đổi máy, cài lại máy: tải mã về là làm tiếp, đủ lịch sử.
- Muốn Vibe Hosting lấy mã thẳng từ GitHub: Vibe Hosting hỗ trợ app lấy mã từ GitHub hoặc GitLab. Cách nối xem trên trang Vibe Hosting
  hoặc hỏi đội kỹ thuật HVN (kythuat@hvn.vn).

Mã app lên GitHub, dữ liệu thì không: dữ liệu nằm trong database trên Vibe Hosting, mật khẩu và khoá nằm ở biến môi trường. Cả hai
không đi theo mã.

## Bước 1. Tạo tài khoản (một lần)

1. Mở https://github.com/signup, đăng ký bằng email công việc. Gói miễn phí tạo được không giới hạn kho riêng tư.
2. Bật xác thực hai lớp (Settings › Password and authentication): GitHub yêu cầu việc này, và nó giữ mã app an toàn.

## Bước 2. Kết nối thư mục app (một lần cho mỗi app)

Mở thư mục app (ví dụ `crm-mini`) trong công cụ AI, dán câu dưới. AI tự cài công cụ GitHub nếu máy chưa có, mở trình duyệt để bạn đăng
nhập và bấm xác nhận; mật khẩu GitHub chỉ gõ trên trang GitHub, không gõ vào khung chat.

```text
Kết nối thư mục app này với GitHub giúp tôi. Cài GitHub CLI nếu máy chưa có, đăng nhập GitHub bằng trình duyệt (tôi tự đăng nhập và bấm xác nhận, không hỏi mật khẩu trong chat). Trước khi đẩy, kiểm .gitignore đã bỏ qua .env, .data, node_modules, .next và không có khoá hay mật khẩu nào trong mã. Tạo kho riêng tư (private) cùng tên thư mục, đẩy toàn bộ lịch sử lên, rồi đưa tôi đường link kho.
```

Kiểm: mở link kho AI đưa, thấy chữ **Private** cạnh tên kho, thấy các tệp mã và các mốc đã lưu; không thấy tệp `.env` hay thư mục
`.data`.

## Hằng ngày: lưu và đẩy lên

Mỗi lần làm xong một việc, ngoài câu "lưu một mốc Git" quen thuộc, thêm:

```text
Lưu một mốc Git cho việc vừa làm rồi đẩy lên GitHub.
```

Làm trên máy khác, hoặc đồng nghiệp vừa sửa:

```text
Lấy bản mới nhất từ GitHub về, cho tôi biết có gì thay đổi.
```

## Đổi máy hoặc làm tiếp trên máy khác

Máy mới cài Node.js, Git như câu lệnh A của buổi học, rồi mở một thư mục trống trong công cụ AI và dán:

```text
Tải kho crm-mini của tôi trên GitHub về thư mục này (đăng nhập GitHub bằng trình duyệt nếu cần), cài thư viện, tạo tệp .env từ .env.example (hỏi tôi giá trị nào cần điền, không tự bịa mật khẩu), rồi chạy thử app trên máy.
```

## Mời đồng nghiệp cùng làm

Trên trang kho: Settings › Collaborators › Add people, nhập tài khoản GitHub của đồng nghiệp. Chỉ mời người cần sửa mã; người chỉ dùng
app thì dùng tài khoản trong app, không cần GitHub.

## Lưu ý an toàn

- Luôn để kho **riêng tư**. Kho công khai thì ai trên mạng cũng đọc được mã, kể cả cách app kiểm quyền.
- Không bao giờ đẩy tệp `.env`, dữ liệu khách hay tệp Excel có dữ liệu thật lên GitHub. Lỡ đẩy khoá hay mật khẩu thì xoá trong mã chưa
  đủ, vì lịch sử vẫn giữ: đổi ngay khoá hay mật khẩu đó (tạo mới trên Vibe Hosting hoặc dịch vụ cấp khoá), rồi nhờ AI dọn lịch sử.
- Không dán mã hay token GitHub vào khung chat. Đăng nhập luôn qua trình duyệt.
- Bộ skill `soat-loi` đã kiểm khoá lộ trong mã trước mỗi lần đưa lên; nên chạy thêm trước lần đẩy GitHub đầu tiên.

---

HVN GROUP · www.hvn.vn
