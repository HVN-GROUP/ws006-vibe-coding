# Câu lệnh xây CRM nội bộ bằng AI: chép là chạy

Tài liệu này dẫn bạn từ một thư mục trống tới một CRM nội bộ chạy trên mạng. Bạn không cần biết viết code: mỗi bước có một khối câu
lệnh, chép nguyên khối, dán vào khung chat của công cụ AI rồi gửi.

**Chép cho sạch:** bấm nút chép ở góc mỗi khối trong bản trên
[GitHub](https://github.com/HVN-GROUP/ws006-vibe-coding/blob/main/tai-lieu/3-cau-lenh-mau.md). Chép từ PDF hay bị xuống dòng giữa câu; AI
vẫn hiểu đúng.

**Cách đọc câu lệnh**

- Câu lệnh viết cho **Claude** (chế độ Code). Dùng **Codex** (ChatGPT) thì đổi dấu `/` ở đầu câu lệnh thành `$`, ví dụ `/tim-hieu`
  thành `$tim-hieu`.
- Chữ trong `<...>` là chỗ bạn tự điền, ví dụ `<tên bạn>` thành `lan`. Xoá cả dấu `<` và `>`.
- Mật khẩu, khoá, token: không bao giờ dán vào khung chat. Máy hỏi mật khẩu thì chỉ gõ vào hộp thoại của máy.

**Khi AI hỏi mà bạn chưa chắc:** trả lời "theo khuyến nghị". AI sẽ chọn phương án nó khuyên và ghi lại để bạn xem sau. Đây là phần
đáng giá của buổi: hãy đọc kỹ AI hỏi gì và vì sao nó hỏi.

## Bước 0. Chuẩn bị thư mục

1. Trong thư mục **Tài liệu** (Documents), tạo thư mục `vibe-coding`.
2. Tải gói [ws006-vibe-coding.zip](https://github.com/HVN-GROUP/ws006-vibe-coding/releases/latest/download/ws006-vibe-coding.zip),
   giải nén thành thư mục `ws006-vibe-coding` nằm trong `vibe-coding`. Mở `ws006-vibe-coding` thấy ba thư mục `crm-mini`,
   `tai-lieu`, `vibe-kit` là đúng.
3. Mở thư mục `vibe-coding` trong Claude (chế độ **Code**) hoặc ChatGPT (**Codex**). Ứng dụng hỏi quyền đọc thư mục thì đồng ý.

## Bước 1. Cài công cụ và bộ skill

Bộ skill là 8 quy trình làm app soạn sẵn (tìm hiểu, xin ý kiến, lên kế hoạch, làm, kiểm thử, soát lỗi, đánh giá bảo mật, đưa lên).

```text
Cài giúp tôi ba thứ. Tự làm hết, chỉ dừng khi cần tôi bấm đồng ý. Cần mật khẩu máy thì để hệ điều hành tự hiện hộp thoại, không hỏi trong chat. Thứ gì đã có thì bỏ qua.
1. Node.js 24: Windows cài bằng PowerShell, macOS cài qua Homebrew (chưa có Homebrew thì cài Homebrew trước).
2. Git: Windows cài bằng PowerShell, macOS cài qua Homebrew.
3. Bộ skill HVN Vibe Kit, cài riêng cho dự án này: nếu bạn là Claude thì chép từng thư mục con của ws006-vibe-coding/vibe-kit/claude/ vào .claude/skills/; nếu bạn là Codex thì chép từng thư mục con của ws006-vibe-coding/vibe-kit/codex/ vào .agents/skills/. Giữ nguyên mọi tệp bên trong. Kiểm đủ 8 skill: tim-hieu, xin-y-kien, len-ke-hoach, lam, kiem-thu, soat-loi, danh-gia-bao-mat, dua-len; mỗi skill có tệp SKILL.md.
Xong thì in bảng "Đã sẵn sàng" ba dòng Node.js, Git, Bộ skill; mỗi dòng ghi Đạt hoặc Chưa đạt kèm lý do dễ hiểu.
```

Gửi xong, trong lúc AI cài, làm luôn **Bước 5** (đăng ký và kết nối Vibe Hosting, ở gần cuối tài liệu này) trên trình duyệt.

Bảng ghi đủ ba dòng Đạt thì **thoát hẳn** công cụ AI rồi mở lại thư mục `vibe-coding`. Gõ `/` (Claude) hoặc `$` (Codex), thấy
`tim-hieu` trong danh sách gợi ý là đạt. Hỏi thêm "Liệt kê các công cụ của hvn-vibe", thấy deploy và `security_check` là kết nối Vibe
Hosting đạt. Hỏi tiếp "Máy đã đăng nhập GitHub chưa?"; chưa thì nhờ AI mở trang đăng nhập GitHub trên trình duyệt, bạn tự gõ mật khẩu ở
trang đó (chưa có tài khoản thì làm sau theo tài liệu số 6, GitHub chỉ cần ở Bước 7).

## Bước 2. Tạo bối cảnh dự án

Bối cảnh là tệp AI đọc lại ở đầu mỗi phiên, để bạn không phải nhắc lại từ đầu.

```text
Tạo bối cảnh dự án giúp tôi, ghi vào AGENTS.md và CLAUDE.md (CLAUDE.md mở đầu bằng @AGENTS.md). Khởi tạo Git và lưu mốc đầu tiên.
Chưa viết mã.

Về app:
- CRM nội bộ của HVN Group (website hvn.vn), công ty bán tên miền, hosting và các dịch vụ gia hạn theo kỳ như Google Workspace.
- Giao diện tham khảo CRM Pipedrive, màu chủ đạo đỏ, dựng bằng thư viện shadcn/ui (https://github.com/shadcn-ui/ui).
- Công nghệ, nền tảng triển khai và các bẫy đã biết: chép ba mục "Nền tảng triển khai", "Công nghệ", "Bẫy đã biết" của tệp ws006-vibe-coding/tai-lieu/file-mau/crm-mini-cong-nghe.md vào docs/cong-nghe.md và làm đúng theo đó. Công nghệ đã chọn, không đổi; nếu tôi hỏi thì giải thích vì sao chọn.
- App được đưa lên HVN Vibe Hosting.

Cách làm việc với tôi:
- Tôi không viết code. Giải thích bằng tiếng Việt dễ hiểu, không dùng từ chuyên môn khi không cần.
- Chỗ nào tôi chưa nói rõ, hãy chỉ ra và cho mỗi chỗ 2 phương án kèm ưu nhược điểm, ghi rõ phương án bạn khuyên chọn. Tôi trả lời "theo khuyến nghị" thì chọn phương án đó và ghi giả định vào docs/de-bai.md.
- Kế hoạch nằm ở docs/ke-hoach.md, kèm bản ke-hoach.html ở thư mục gốc để tôi mở bằng trình duyệt: chia theo phase, mỗi việc một ô tích. Làm xong việc nào thì tích việc đó trong cả hai tệp và ghi ngày.
- Cuối mỗi lượt làm việc, ghi nhật ký vào thư mục nhat-ky/, mỗi ngày một tệp YYYY-MM-DD.md: đã làm gì, kết quả kiểm, việc còn dở.
- Dùng Git: bước nào đạt thì lưu một mốc với lời ghi rõ ràng.
- Mật khẩu, khoá, token để trong .env hoặc biến bí mật trên Vibe Hosting, không ghi vào mã, không in ra chat.
- Thư mục ws006-vibe-coding/ chỉ để tham khảo: không sửa, bỏ qua các tệp AGENTS.md, CLAUDE.md mẫu trong đó, và thêm thư mục này vào .gitignore.
```

Mở `AGENTS.md` đọc lướt. Thấy đúng ý thì sang bước 3.

## Bước 3. Tìm hiểu, xin ý kiến, lên kế hoạch, duyệt màn mẫu

### 3a. Đề bài

```text
/tim-hieu CRM nội bộ cho HVN Group.
Tệp ws006-vibe-coding/crm-mini/du-lieu-mau/crm-mini.xlsx là bảng Excel quản lý khách hàng tôi đang dùng. Chép tệp này vào du-lieu-mau/ của dự án; app tự nhập dữ liệu từ tệp này ở lần chạy đầu.

Tôi cần các phần sau.
1. Thành viên và phân quyền, năm vai trò dựng sẵn:
- Giám đốc: xem toàn bộ thông tin, quản trị toàn bộ hệ thống.
- Sales Admin: giao lead cho Sales Manager hoặc Sales; quản lý đường nhận lead tự động từ biểu mẫu trên các website khác (mỗi website một khoá bí mật riêng), kèm một trang biểu mẫu thử để tôi gửi thử lead.
- Sales Manager: xem lead và deal của các Sales do mình quản lý.
- Sales: xử lý lead và deal được giao cho mình.
- Kế toán: chỉ xem báo cáo doanh thu dịch vụ.
- Super Admin: có quyền như Giám đốc. Trang tạo Super Admin chỉ mở khi hệ thống chưa có Super Admin và phải nhập đúng mã cài đặt SETUP_CODE lưu trong .env hoặc biến bí mật; tạo xong thì trang này đóng, thành viên mới do Super Admin thêm.

Tài khoản thử, mật khẩu chung lấy từ SEED_PASSWORD trong .env (chưa có thì tạo .env với SEED_PASSWORD=thu-workshop-2026 và SETUP_CODE=ma-cai-dat-2026):
- Nhân viên trong sheet Nhân viên: Trưởng phòng thành Sales Manager quản lý cả nhóm, Nhân viên kinh doanh thành Sales.
- Thêm giamdoc@crm-mini.test (Giám đốc), salesadmin@crm-mini.test (Sales Admin), ketoan@crm-mini.test (Kế toán).

2. Lead: danh sách lead, giao người phụ trách, chấm lead nóng hay lạnh theo tiêu chí rõ ràng.
3. Deal: xem theo giai đoạn kiểu Pipedrive; trang chi tiết deal có ghi chú, các hoạt động liên quan và lịch sử thay đổi.
4. Báo cáo: các báo cáo phù hợp với một phần mềm CRM; mỗi vai trò chỉ thấy số liệu mình được phép xem.
5. Chung cho lead, deal, khách hàng, thành viên: có đủ thêm, sửa, lưu trữ. Không cho xoá hẳn khỏi hệ thống: bản ghi lưu trữ ẩn khỏi danh sách nhưng vẫn xem lại và khôi phục được, ghi rõ ai lưu trữ và lúc nào.

Những gì tôi chưa nói rõ (tiêu chí lead nóng lạnh, các giai đoạn deal, loại hoạt động, bộ báo cáo, bố cục màn hình), hãy hỏi tôi kèm phương án bạn khuyên chọn.
```

AI hỏi lần lượt từng câu, mỗi câu có phương án A, B và phương án nó khuyên. Trả lời từng câu (ví dụ "A"); muốn đi
nhanh thì gõ "Theo khuyến nghị cho tất cả các câu còn lại". AI ghi các lựa chọn vào `docs/de-bai.md`.

### 3b. Nghe AI tư vấn

```text
/xin-y-kien Đóng vai người đã làm nhiều CRM cho công ty bán dịch vụ gia hạn. Chỉ ra chỗ đề bài còn thiếu hoặc rủi ro về dữ liệu, phân quyền, bảo mật; đề xuất việc nên làm trước và việc nên để lần sau. Giải thích ngắn vì sao công nghệ trong docs/cong-nghe.md hợp với app này.
```

Đọc ý kiến của AI. Đồng ý thì trả lời "theo khuyến nghị", muốn khác thì nói rõ bạn muốn gì.

### 3c. Kế hoạch

```text
/len-ke-hoach Chia kế hoạch theo phase; phase nào xong cũng dùng được và kiểm được ngay. Phase 1 chỉ gồm đăng nhập, năm vai trò và danh sách lead.
Trình bày bố cục giao diện: menu, các màn chính, vai trò nào thấy màn nào. Tạo luôn ke-hoach.html từ docs/ke-hoach.md. Chờ tôi duyệt.
```

Mở `ke-hoach.html` bằng trình duyệt để xem. Đồng ý thì làm màn mẫu ở 3d.

### 3d. Màn giao diện mẫu

Trước khi AI viết app thật, cho nó dựng một màn mẫu để bạn duyệt thiết kế và logic phân quyền. Sửa ở màn mẫu nhanh và rẻ hơn nhiều so
với sửa app đã làm xong.

```text
Trước khi làm phase 1, dựng một màn giao diện mẫu để tôi duyệt thiết kế và logic. Ghi vào tệp mau-giao-dien.html ở thư mục gốc, mở thẳng bằng trình duyệt, không cần cài gì, không sửa mã app.
- Khung chung của app theo bố cục trong kế hoạch: menu bên trái, thanh trên cùng, màu và phong cách trong docs/cong-nghe.md.
- Màn danh sách lead với khoảng 10 dòng dữ liệu giả theo tệp Excel mẫu, có ô tìm, lọc trạng thái, nhãn nóng hoặc lạnh; bấm một dòng mở khung chi tiết lead.
- Một ô chọn vai trò ở góc trên: đổi giữa Giám đốc, Sales Admin, Sales Manager, Sales, Kế toán thì menu, dữ liệu và nút thao tác đổi theo đúng bảng ai được làm gì trong kế hoạch.
Xong thì liệt kê 5 điểm tôi nên xem, rồi chờ tôi góp ý. Tôi góp ý đến đâu thì sửa màn mẫu và cập nhật docs/ke-hoach.md đến đó.
```

Mở `mau-giao-dien.html` bằng trình duyệt, đổi lần lượt từng vai trò. Chỗ nào chưa đúng ý thì nói bằng lời, ví dụ "Kế toán không được
thấy menu Lead", "nút Giao lead để ở đầu mỗi dòng". Ưng rồi thì sang bước 4.

## Bước 4. Làm từng phase

```text
/lam Đồng ý kế hoạch và màn giao diện mẫu, làm phase 1 theo đúng màn mẫu. Xong phase thì chạy thử, tích các việc đã xong trong ke-hoach.html, ghi nhật ký, lưu một mốc Git, rồi dừng chờ tôi kiểm.
```

Khi AI báo xong, nhờ AI đưa danh sách việc cần tự thử:

```text
/kiem-thu phase 1
```

Kiểm phase 1 (mật khẩu `thu-workshop-2026`):

| Đăng nhập | Phải thấy |
|---|---|
| Chưa đăng nhập, mở trang chủ | Về trang đăng nhập |
| `an@crm-mini.test` (Sales Manager) | 15 lead của cả nhóm |
| `lan@crm-mini.test` (Sales) | 3 lead của Lan |
| `ketoan@crm-mini.test` (Kế toán) | Không có mục Lead; gõ thẳng đường link trang Lead thì bị chặn |
| `giamdoc@crm-mini.test` (Giám đốc) | Toàn bộ 15 lead (màn Thành viên làm ở phase sau) |

Đạt hết thì làm phase tiếp theo; chưa đạt thì dùng câu "Báo lỗi cho AI" ở cuối tài liệu.

```text
/lam Phase <số> đã đạt. Làm phase <số tiếp theo> theo cách như phase trước.
```

Mỗi phase xong lại gõ `/kiem-thu phase <số>` và tự thử theo danh sách AI đưa.

## Bước 5. Kết nối Vibe Hosting

Làm bước này ngay sau khi gửi câu lệnh Bước 1, trong lúc AI đang cài, để tới lúc đưa lên không phải chờ.

1. Mở https://hvn.vn/vibe-hosting, bấm **Dùng thử miễn phí 3 ngày**, tự đăng ký, tạo dự án, mở tab **AI agent**.
2. Gõ **Tên gợi nhớ**, mở **Cho AI làm thêm**, tích **Tạo database**, bấm **Tạo lệnh cài cho AI**, chọn đúng công cụ AI và hệ điều hành.
3. Chạy lệnh cài trang đưa ra trong Terminal (macOS) hoặc PowerShell (Windows). Lệnh có token: không dán vào khung chat.
4. Chưa thoát công cụ AI lúc này (AI đang cài, thoát sẽ cắt ngang). Chờ AI in bảng "Đã sẵn sàng" rồi mới thoát hẳn, mở lại, hỏi:
   "Liệt kê các công cụ của hvn-vibe". Thấy deploy và `security_check` là đạt.

Chi tiết từng bước có ảnh: `ws006-vibe-coding/tai-lieu/4-huong-dan-deploy.md`.

## Bước 6. Đưa lên mạng và nhận quyền Super Admin

Soát lỗi trước:

```text
/soat-loi
```

Sửa hết lỗi mức Nghiêm trọng và Cao, rồi đưa lên:

```text
/dua-len crm-<tên bạn> Đặt thêm biến bí mật SETUP_CODE với giá trị ngẫu nhiên, báo tôi mã này đúng một lần.
```

Tên app chỉ gồm chữ thường, số, dấu gạch ngang, ví dụ `crm-lan`; Vibe Hosting không cho đặt tên có chữ `hvn`.

AI báo mã cài đặt và mật khẩu tài khoản thử một lần: chép ra chỗ an toàn ngay. Sau đó:

1. Mở link AI đưa, vào trang tạo Super Admin, nhập mã cài đặt, tạo tài khoản của bạn.
2. Mở lại trang tạo Super Admin lần nữa: phải báo đã có Super Admin, không tạo thêm được.
3. Đăng nhập lần lượt bằng tài khoản thử của từng vai trò, kiểm như bảng ở bước 4.
4. Mở link trên điện thoại để thử.

## Bước 7 (tuỳ chọn). Lưu dự án lên GitHub

Cần có tài khoản GitHub. Dự án để chế độ riêng tư (private), chỉ bạn xem được.

```text
Đẩy dự án lên một kho GitHub riêng tư (private) tên crm-hvn. Nếu máy chưa đăng nhập GitHub thì hướng dẫn tôi đăng nhập bằng trình duyệt, không hỏi mật khẩu trong chat. Kiểm không có tệp .env hay khoá bí mật nào bị đẩy lên.
```

## Khi gặp sự cố

**Báo lỗi cho AI**

```text
Tôi đang làm bước <số bước>. Tôi đã <việc vừa làm>. Kết quả mong đợi: <điều phải thấy>. Kết quả thực tế: <điều thấy được>.
Đây là câu lỗi chính xác hoặc ảnh chụp: <lỗi>. Hãy tìm nguyên nhân, sửa, chạy lại cách kiểm; chưa đưa lên nếu chưa đạt.
```

**Quay về bản đã chạy được**

```text
Kết quả vừa rồi sai. Liệt kê các mốc Git gần nhất, quay về mốc gần nhất đã đạt. Trước khi quay, lưu riêng các thay đổi hiện tại để tôi xem lại nếu cần.
```

**Phiên trò chuyện đã quá dài, AI trả lời chậm hoặc quên:** mở phiên mới trong cùng thư mục. AI đọc lại `AGENTS.md`,
`docs/ke-hoach.md` và `nhat-ky/` để biết đang làm tới đâu; gõ "Đọc nhật ký mới nhất và cho tôi biết đang làm tới đâu".

## Hỗ trợ

kythuat@hvn.vn · 024.9999.7777

---

HVN GROUP · www.hvn.vn
