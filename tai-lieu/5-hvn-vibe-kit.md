# HVN Vibe Kit: 8 skill cho vòng 8 bước

Skill là một bản hướng dẫn công việc viết sẵn cho AI, giống quy trình chuẩn bạn đưa cho nhân viên mới. Gọi tên skill là AI làm đúng
các bước, ghi kết quả ra tệp và dừng ở chỗ cần bạn duyệt. Bạn không phải chép câu lệnh dài mỗi lần.

Bộ skill dùng được cho cả Claude (chế độ Code) và ChatGPT (chế độ Codex), viết bằng tiếng Việt cho người không viết code.

## Tám skill

| Bước | Skill | Gọi trong Claude | Gọi trong Codex | Kết quả |
|---|---|---|---|---|
| 1. Tìm hiểu | `tim-hieu` | `/tim-hieu <ý tưởng>` | `$tim-hieu <ý tưởng>` | `docs/de-bai.md` |
| 2. Xin ý kiến | `xin-y-kien` | `/xin-y-kien` | `$xin-y-kien` | Mục "Ý kiến" trong `docs/de-bai.md` |
| 3. Lên kế hoạch | `len-ke-hoach` | `/len-ke-hoach` | `$len-ke-hoach` | `docs/ke-hoach.md`, chờ bạn duyệt |
| 4. Làm | `lam` | `/lam bước 1` | `$lam bước 1` | App chạy trên máy, một bước mỗi lần |
| 5. Kiểm thử | `kiem-thu` | `/kiem-thu` | `$kiem-thu` | `docs/kiem-thu.md` để bạn điền Đạt/Chưa đạt |
| 6. Soát lỗi | `soat-loi` | `/soat-loi` | `$soat-loi` | `docs/soat-loi.md` |
| 7. Đánh giá bảo mật | `danh-gia-bao-mat` | `/danh-gia-bao-mat` | `$danh-gia-bao-mat` | `docs/danh-gia-bao-mat.md`, chờ bạn chọn lỗi cần sửa |
| 8. Đưa lên | `dua-len` | `/dua-len` | `$dua-len` | Đường link app, `docs/dua-len.md` |

Gõ tên skill rồi viết tiếp yêu cầu trên cùng dòng, ví dụ `/danh-gia-bao-mat chỉ rà đăng nhập và phân quyền`. Skill chỉ chạy khi
bạn gọi tên, nên AI không tự chạy skill khi bạn đang làm việc khác.

Mỗi skill là quà của HVN GROUP: cuối mỗi lần báo kết quả có một dòng ký tên HVN GROUP, và khi bạn muốn đưa app lên mạng, AI
gợi ý Vibe Hosting (https://hvn.vn/vibe-hosting). Bạn dùng nơi khác thì cứ nói, AI sẽ làm theo nơi bạn chọn.

Bạn ra lệnh ngắn hay mơ hồ ("làm cho đẹp hơn", "sửa đi"), skill không tự đoán mà hỏi lại từng câu, mỗi câu kèm vài gợi ý để chọn
nhanh; chọn "Bạn chọn giúp tôi" thì AI làm theo cách an toàn nhất và ghi rõ đã giả định gì.

Mỗi bước mở một phiên trò chuyện mới. Các skill đọc và ghi tệp trong thư mục `docs/` của app, nên phiên mới vẫn biết bước trước đã
làm gì mà không phải đọc lại cả cuộc trò chuyện.

## Trong buổi học

Ở phần chuẩn bị thực hành, cài bộ skill bằng câu lệnh ở mục D của `3-cau-lenh-mau.md`. AI lấy skill từ https://github.com/HVN-GROUP/hvn-vibe-kit; skill không nằm sẵn trong thư mục `crm-mini`. Trước khi đưa app lên, gọi `/soat-loi`, rồi `/dua-len` (Codex thay `/` bằng `$`). Trước khi cho người khác dùng, gọi `/danh-gia-bao-mat`.

## Sau buổi: cài một lần, dùng cho mọi app

Bộ skill có trên GitHub ở https://github.com/HVN-GROUP/hvn-vibe-kit, luôn là bản mới nhất. Mở Claude Desktop (chế độ Code) hoặc
ChatGPT (Codex) ở thư mục bất kỳ, dán câu dưới rồi gửi:

```text
Cài bộ skill ở https://github.com/HVN-GROUP/hvn-vibe-kit cho tôi, làm theo mục "Hướng dẫn cài cho AI" trong README.
```

AI tự tải, chép skill vào thư mục người dùng (Claude: `~/.claude/skills`, Codex: `~/.agents/skills`) và báo bảng 8 skill đã cài.
Máy hỏi xin phép tải hay ghi tệp thì bấm Cho phép. Muốn cập nhật bản mới thì dán lại đúng câu đó.

Máy không vào được GitHub: mở công cụ AI ở thư mục đã giải nén bộ tài liệu (thư mục có `vibe-kit`), rồi dán "Cài bộ skill trong
thư mục vibe-kit cho tôi: Claude chép từng thư mục con của vibe-kit/claude vào ~/.claude/skills, Codex chép vibe-kit/codex vào
~/.agents/skills; skill trùng tên có chữ HVN Vibe Kit thì ghi đè, còn lại hỏi tôi trước."

Thoát hẳn công cụ AI rồi mở lại. Tự kiểm: gõ `/` (Claude) hoặc `$` (Codex), thấy `tim-hieu` trong danh sách gợi ý là đạt.

Bản cài trong thư mục người dùng dùng được cho mọi app.

## Làm app mới với bộ skill

1. App gần với CRM thì tuỳ biến tiếp CRM Mini. App khác hẳn thì tạo thư mục mới từ tệp dữ liệu và ghi rõ yêu cầu đăng nhập, vai trò, nhật ký. Khởi tạo bối cảnh dự án (`AGENTS.md`, `CLAUDE.md`) bằng câu lệnh ở mục 8 của `3-cau-lenh-mau.md`, hoặc
   để `/tim-hieu` ở bước 2 tự tạo; ví dụ đã điền đủ ở `file-mau/AGENTS-vi-du.md`.
2. Mở công cụ AI ở thư mục app, gọi lần lượt `/tim-hieu <ý tưởng>`, `/xin-y-kien`, `/len-ke-hoach`. Đọc kỹ kế hoạch rồi mới duyệt.
3. Gọi `/lam bước 1`, tự thử trên trình duyệt, đạt thì lưu một mốc Git, rồi sang bước sau.
4. Làm xong các bước: `/kiem-thu`, tự đi hết bảng thử. Rồi `/soat-loi` và `/dua-len`.
5. Trước khi cho người khác dùng: `/danh-gia-bao-mat` rà cả app. Trước khi cho dữ liệu khách thật vào: đi hết
   `file-mau/checklist-10-diem.md`.

## Cài thêm skill theo công nghệ (sau buổi)

Tám skill ở trên lo **cách làm** (hỏi, lên kế hoạch, làm, kiểm). Còn **kiến thức về từng thư viện** thì trong buổi đã có tệp
`docs/cong-nghe.md`: phiên bản đã ghim và các bẫy đã gặp thật khi chạy thử. Đó chính là skill riêng cho bộ công nghệ của app CRM, nên
hôm nay không cần cài thêm.

Khi app lớn dần hoặc dùng thêm thư viện mới, có thể cài skill do chính nhà làm thư viện viết. Đã kiểm ngày 10/12/2026:

| Công nghệ | Nguồn chính chủ | Ghi chú |
|---|---|---|
| Next.js | Kho `vercel/next.js`, thư mục `skills` | Từ Next.js 16.3, tài liệu tra cứu đúng phiên bản đã đi kèm trong thư viện và lệnh chạy thử tự thêm luật vào `AGENTS.md`, `CLAUDE.md`. Skill trong kho chủ yếu để tối ưu tốc độ, cài khi cần |
| shadcn/ui | Kho `shadcn-ui/ui`, thư mục `skills/shadcn` | Giúp AI thêm, sửa, phối thành phần giao diện đúng cách |
| Better Auth (đăng nhập) | Kho `better-auth/skills` | Có skill hướng dẫn chung, đăng nhập email và mật khẩu, tổ chức, xác thực hai lớp, bảo mật |

Ba điều cần giữ:

1. **Chỉ lấy từ kho chính chủ.** Trên mạng có rất nhiều bản chép lại không rõ ai viết. Skill là lời dặn mà AI làm theo với quyền chạy
   lệnh trên máy bạn, nên nguồn lạ cũng rủi ro như cài phần mềm lạ.
2. **Đọc trước khi cài.** Mở `SKILL.md`, xem nó bảo AI làm gì và được chạy lệnh nào.
3. **Đúng phiên bản.** Skill viết cho bản cũ có thể kéo AI dùng cú pháp cũ. Kiểm phiên bản trong `package.json` trước.

Câu lệnh mẫu, gõ trong thư mục dự án:

```text
Tìm skill chính chủ cho Next.js (hoặc shadcn/ui, Better Auth) đúng phiên bản trong package.json. Cho tôi xem nguồn và nội dung SKILL.md, giải thích ngắn nó dạy AI làm gì. Chỉ cài vào dự án này khi tôi đồng ý; cài xong ghi vào AGENTS.md là đang dùng skill nào.
```

## Nếu bị kẹt

| Gặp | Làm |
|---|---|
| Gõ `/tim-hieu` mà AI không nhận | Thư mục đang mở không có skill và chưa cài cho thư mục người dùng: cài theo mục trên, rồi mở lại công cụ AI |
| Codex không hiện skill sau khi cài | Thoát hẳn ChatGPT rồi mở lại; vẫn không thấy thì kiểm thư mục `.agents/skills` có 8 thư mục con, mỗi thư mục có `SKILL.md` |
| Hết hạn mức giữa chừng | Chờ khung giờ sau. Kết quả các bước đã nằm trong `docs/`, gọi lại đúng skill là làm tiếp |
| Muốn sửa skill cho hợp phòng mình | Mở `SKILL.md` của skill đó, sửa bằng lời thường. Giữ nguyên hai dòng `name` và `description` ở đầu tệp |

---

HVN GROUP · www.hvn.vn
