# Câu lệnh mẫu: chép là chạy

Sau câu lệnh A (cài Node.js, Git, bộ skill), làm C, kiểm D, rồi tạo thư mục trống `vibe-coding/crm-mini` và mở làm dự án. Câu lệnh A nằm ở `1-huong-dan-chuan-bi.md`. Với phiên trò chuyện đã dài, mở phiên mới; `AGENTS.md` giữ bối cảnh dự án.

## 1. Cách viết một câu lệnh tốt

Nói rõ việc cần làm, ai dùng, giới hạn, cách kiểm và lúc nào AI phải chờ bạn duyệt. Khi đã có tệp bối cảnh (`CLAUDE.md` hoặc `AGENTS.md`), bạn không cần nhắc lại toàn bộ bối cảnh ở mỗi câu. Bước đạt thì lưu một mốc Git.

## 2. Chuẩn bị thực hành và xây CRM Mini

### C. Đăng ký và kết nối Vibe Hosting

Mở `https://hvn.vn/vibe-hosting`, bấm **Dùng thử miễn phí 3 ngày**, tự đăng ký; tạo dự án và token theo bước 1 của hướng dẫn deploy. Chạy lệnh cài do trang đưa ra trong Terminal hoặc cài custom connector. Lệnh có token không dán vào chat. Hỏi AI: "Liệt kê các công cụ của hvn-vibe". Thấy deploy và `security_check` là đạt.

### D. Kiểm bộ skill

Bộ skill đã cài ở câu lệnh A. Gõ `/` (Claude) hoặc `$` (Codex) trong khung chat, thấy `tim-hieu`, `soat-loi`, `dua-len` là đạt. Chưa thấy thì gửi lại câu dưới, rồi mở phiên mới:

```text
Cài bộ skill ở https://github.com/HVN-GROUP/hvn-vibe-kit cho tôi, làm theo mục "Hướng dẫn cài cho AI" trong README.
```

### Mở dự án

Tạo thư mục trống `crm-mini` trong `vibe-coding`, mở làm dự án trong công cụ AI. Mọi người bắt đầu từ thư mục trống; câu lệnh E tải tệp Excel mẫu và khởi tạo Git.

### E. Tạo bối cảnh dự án

```text
Tải tệp Excel mẫu https://github.com/HVN-GROUP/ws006-vibe-coding/releases/latest/download/crm-mini.xlsx vào thư mục du-lieu-mau, khởi tạo Git và lưu mốc đầu tiên.
Hãy tạo bối cảnh dự án chung giúp tôi. App CRM Mini quản lý lead, khách hàng, cơ hội bán hàng và ghi chú của phòng kinh doanh
6 người (1 trưởng phòng, 5 nhân viên kinh doanh), thay cho tệp Excel trên mà ai mở cũng thấy và sửa được hết. Nhân viên chỉ xem
và sửa lead, khách của mình; trưởng phòng xem hết. Tải tài liệu công nghệ
https://raw.githubusercontent.com/HVN-GROUP/hvn-vibe-kit/main/tai-lieu/crm-mini-cong-nghe.md vào docs/cong-nghe.md; công nghệ, phong cách giao diện, nơi đưa app lên (Vibe Hosting) và các lưu ý lấy theo tài liệu đó. Trong lúc làm, dùng các skill HVN Vibe Kit. Hỏi tôi tối đa 3 câu nếu cần. Chưa viết mã.
```

AI hỏi lại thì trả lời, hoặc gửi: "Bạn chọn giúp tôi những gì còn chưa rõ, ghi rõ giả định vào bối cảnh dự án. Xong thì lưu một mốc Git." Đọc tệp bối cảnh (`CLAUDE.md` hoặc `AGENTS.md`) trước khi tiếp tục.

### 1a. Đề xuất bảng từ Excel

```text
Đọc tệp du-lieu-mau/crm-mini.xlsx. Đề xuất các bảng dữ liệu cho app: mỗi sheet dữ liệu là một bảng; ghi các cột, cột bắt buộc, cột
nối sang bảng nào; cột công thức thì không lưu. Trình bày bằng bảng để tôi duyệt. Chưa viết mã.
```

### 1b. Dựng app và nhập dữ liệu

```text
Đồng ý thiết kế bảng. Dựng app theo công nghệ và giao diện trong bối cảnh dự án, tạo các bảng đó, khi app khởi động lần đầu thì tự
nhập dữ liệu từ tệp Excel. Giao diện: thanh bên trái có các mục Tổng quan, Lead, Khách hàng, Cơ hội, Báo cáo, Thành viên, thu gọn
được; trang Tổng quan là hàng thẻ số liệu ghi số dòng mỗi bảng; nội dung hiện ra mượt khi chuyển trang. Làm luôn, xong thì tự kiểm
tra lỗi, chạy thử trang chủ rồi lưu một mốc Git.
```

Kiểm trang chủ: 6 nhân viên, 15 lead, 30 khách, 20 cơ hội, 24 ghi chú.

### 2. Đăng nhập

```text
Thêm đăng nhập: tài khoản là email trong sheet Nhân viên, mật khẩu chung lấy từ SEED_PASSWORD trong .env (chưa có thì tạo .env với
SEED_PASSWORD=thu-workshop-2026). Hai vai trò Trưởng phòng và Nhân viên kinh doanh. Chưa đăng nhập mở trang nào cũng về trang đăng
nhập. Trang đăng nhập gọn ở giữa màn hình: tên app, ô email, ô mật khẩu, nút Đăng nhập; sai mật khẩu thì báo rõ ngay dưới ô. Góc
dưới thanh bên hiện người đang đăng nhập và nút Đăng xuất. Làm luôn, chạy thử với an@crm-mini.test, lưu một mốc Git.
```

Kiểm: chưa đăng nhập mở `/` thì về trang đăng nhập; `an@crm-mini.test` / `thu-workshop-2026` vào được.

### 3. Màn Lead

```text
Làm giao diện và tính năng Lead: bảng danh sách lead có ô tìm và các tab lọc theo trạng thái kèm số đếm, trạng thái hiện bằng nhãn
màu nhạt; nhân viên chỉ thấy lead mình phụ trách, trưởng phòng thấy hết; nút Chuyển thành khách hàng tạo khách mới từ lead, ghi mã
khách vào lead, hỏi lại trước khi chuyển và báo thành công ở góc màn hình. Lên kế hoạch ngắn, chờ tôi duyệt.
```

Duyệt kế hoạch bằng câu: "Đồng ý, làm luôn. Xong thì chạy thử và lưu một mốc Git."

| Đăng nhập | Phải thấy |
|---|---|
| `lan@crm-mini.test` | 3 lead |
| `an@crm-mini.test` | 15 lead: Mới 6, Đã liên hệ 5, Chuyển thành khách 2, Không phù hợp 2 |
| Lan chuyển một lead Mới thành khách | Lead đổi sang Chuyển thành khách và có mã khách mới; sau câu lệnh 4, khách đó hiện trong danh sách khách của Lan |

### 4. Màn CRM

```text
Làm giao diện và tính năng Khách hàng và Cơ hội. Khách hàng: bảng danh sách có ô tìm, bấm một dòng mở trang chi tiết khách có
thông tin liên hệ và các cơ hội; nhân viên chỉ thấy khách mình phụ trách, mở khách của người khác bằng đường link thì thấy trang
Không có quyền. Cơ hội: bảng Kanban kiểu Pipedrive 4 cột Mới, Đang tư vấn, Đã báo giá, Đã chốt; đầu cột ghi số thẻ và tổng giá
trị; mỗi thẻ có tên khách, giá trị, avatar người phụ trách, ngày hẹn (quá hẹn thì chữ đỏ); kéo thả thẻ sang cột khác để đổi giai
đoạn, thẻ đang kéo nghiêng nhẹ và nổi bóng; trên điện thoại dùng menu Chuyển sang trên thẻ; ghi lại ai đổi, lúc nào. Lên kế hoạch
ngắn, chờ tôi duyệt.
```

Duyệt kế hoạch bằng câu như bước 3.

| Đăng nhập | Phải thấy |
|---|---|
| `lan@crm-mini.test` | 6 khách: VP Sao Mai, Mầm non Ban Mai, Phú Thành, Gạo sạch Đồng Quê, Siêu thị mini 24h, Studio Ánh Sáng |
| Lan gõ `/khach-hang/1` | Trang "Không có quyền" (khách 1 là Cty Phú Gia của Dung) |
| `an@crm-mini.test` | 30 khách; 20 thẻ cơ hội: Mới 6, Đang tư vấn 5, Đã báo giá 4, Đã chốt 5 |
| Lan kéo thẻ Phú Thành sang cột Đã báo giá | Tải lại trang vẫn ở cột mới |

### 5. Soát lỗi và đưa lên

Claude gõ `/soat-loi`, rồi `/dua-len crm-<tên bạn>`; Codex dùng `$soat-loi`, rồi `$dua-len crm-<tên bạn>`. Lần đầu, skill tự tạo database, đặt các biến môi trường và deploy lại; AI báo mật khẩu tài khoản mẫu một lần, bạn lưu lại. Kiểm link `https://crm-<tên bạn>.hvn.cx` trên điện thoại: đăng nhập Lan thấy 6 khách.

### Báo lỗi cho AI

```text
Tôi đang làm bước <số bước>. Tôi đã <việc vừa làm>. Kết quả mong đợi: <điều phải thấy>. Kết quả thực tế: <điều thấy được>. Đây là câu lỗi chính xác hoặc ảnh chụp: <lỗi>. Hãy tìm nguyên nhân, sửa, chạy lại cách kiểm; chưa đưa lên nếu chưa đạt.
```

## 3. Lưu mốc và quay lại

Sau mỗi bước đạt, yêu cầu AI lưu một mốc Git. Khi kết quả mới sai, nhờ AI quay về mốc gần nhất đã đạt, rồi gửi câu lệnh rõ hơn trong phiên mới. Trước khi quay lại, lưu riêng thay đổi bạn muốn giữ.

## 4. Soát lỗi trước khi đưa lên

Gõ `/soat-loi` trong Claude hoặc `$soat-loi` trong Codex. Đọc kết quả, sửa lỗi Nghiêm trọng và Cao, rồi kiểm lại bước vừa làm.

## 5. Đưa lên Vibe Hosting

Gõ `/dua-len crm-<tên bạn>` trong Claude hoặc `$dua-len crm-<tên bạn>` trong Codex. Tài khoản và kết nối đã chuẩn bị ở mục 2. Cách tự làm tay khi AI báo thiếu quyền, cập nhật và quay lại bản cũ nằm ở `4-huong-dan-deploy.md`.

## 6. Làm thêm và tự động hoá

### 6. Màn Báo cáo

```text
Làm giao diện và tính năng Báo cáo: hàng thẻ số liệu (cơ hội đang theo, tổng giá trị đã chốt, tỷ lệ chốt) và biểu đồ thanh doanh
thu đã chốt theo tháng vẽ bằng HTML, thanh mọc dần lên khi mở trang; nhân viên chỉ thấy số của mình, trưởng phòng thấy cả phòng.
Làm luôn, chạy thử, lưu một mốc Git.
```

Kiểm: An thấy đã chốt 117 triệu, tỷ lệ chốt 25%; Lan thấy đã chốt 25 triệu.

### 7. Màn Thành viên

```text
Làm giao diện và tính năng Thành viên cho trưởng phòng: bảng nhân viên có avatar chữ cái, họ tên, email, nhãn vai trò, nhãn trạng
thái; nút Thêm nhân viên mở ngăn kéo bên phải có biểu mẫu; khoá tài khoản thì hỏi lại bằng hộp thoại, người bị khoá không đăng
nhập được. Nhân viên kinh doanh gõ thẳng đường link màn này thì bị chặn. Làm luôn, chạy thử, lưu một mốc Git.
```

Kiểm: An thấy 6 người; Lan mở màn Thành viên bị chặn; khoá thử một tài khoản thì người đó không đăng nhập được. Sau mỗi bước làm thêm, `/soat-loi` rồi `/dua-len` để đưa bản mới lên.

### G. Gợi ý tự động hoá

Chỉ ghi ý tưởng mang về, không làm trong buổi. Mỗi ý tưởng cần khoá dịch vụ đặt ở biến bí mật trên Vibe Hosting, không dán vào chat.

| Gợi ý | Câu lệnh mẫu | Cần có |
|---|---|---|
| Email khi có lead mới | "Khi có lead mới, gửi email cho trưởng phòng gồm tên công ty, nhu cầu, người phụ trách." | Tài khoản gửi email (SMTP của Google Workspace hoặc Microsoft 365) |
| Telegram khi chốt đơn | "Khi cơ hội chuyển sang Đã chốt, nhắn vào nhóm Telegram phòng kinh doanh: tên khách, giá trị, người chốt." | Bot Telegram và mã nhóm |
| Nhắc hẹn gọi lại | "Mỗi sáng 8 giờ, gửi mỗi nhân viên danh sách khách quá ngày hẹn gọi lại của họ." | Việc chạy theo lịch |
| Báo cáo tuần | "Sáng thứ Hai gửi trưởng phòng báo cáo tuần trước: lead mới, cơ hội chốt, doanh thu." | Việc chạy theo lịch, email |
| Kênh khác | Zalo OA, Slack, Microsoft Teams, Google Chat: cùng cách, đổi kênh nhận | Khoá của kênh đó |

Thông báo chỉ gửi thông tin người nhận được phép xem; không gửi số điện thoại, email khách ra nhóm chat đông người.

### Tuỳ biến cho phòng của bạn


Mỗi tuỳ biến có sẵn đề bài ngắn và ba dòng "Kiểm như thế nào". Bạn có thể sửa cho đúng việc của phòng mình, nhưng hãy viết xong ba
dòng kiểm trước khi bảo AI làm. Tuỳ biến cần thêm bảng hoặc cột nên hãy làm sau khi phần chính đã đạt.

App dùng hai vai trò: **Trưởng phòng** là trưởng bộ phận, **Nhân viên kinh doanh** là nhân viên của bộ phận.

**Kế toán: theo dõi công nợ**

```text
Thêm trang "Công nợ" cho CRM Mini. Mỗi cơ hội Đã chốt có thêm: số đã thu, hạn thu. App tự tính số còn nợ.
Trang Công nợ liệt kê cơ hội Đã chốt còn nợ: khách, giá trị, đã thu, còn nợ, hạn thu. Còn từ 3 ngày trở xuống tới hạn thì nhãn vàng
"Sắp tới hạn", quá hạn thì nhãn đỏ "Quá hạn". Nhân viên chỉ thấy khách mình phụ trách, trưởng phòng thấy hết.
Thêm cột vào bảng opportunity, không tạo bảng mới. Số tiền là số nguyên không âm, đã thu không lớn hơn giá trị.
Kiểm như thế nào:
- An nhập đã thu 10 triệu, hạn thu 13/12/2026 cho "Microsoft 365 cho 10 người" (VP Sao Mai): trang Công nợ hiện còn nợ 15 triệu,
  nhãn "Sắp tới hạn" khi xem ngày 11/12.
- Lan chỉ thấy dòng VP Sao Mai; Bình thấy dòng của Kế toán Minh Bạch và Anh ngữ Ngôi Sao, không thấy VP Sao Mai.
- Nhập đã thu 30 triệu cho cơ hội 25 triệu thì không lưu được, có câu báo rõ.
Lên kế hoạch ngắn trước, chờ tôi duyệt.
```

**Nhân sự: theo dõi ứng viên**

```text
Thêm phần "Ứng viên" cho app, dùng lại cách làm của bảng cơ hội. Bảng mới ung_vien: họ tên, vị trí ứng tuyển, nguồn, số điện thoại,
giai đoạn (Nhận hồ sơ, Phỏng vấn, Gửi đề nghị, Nhận việc), ngày hẹn, người phụ trách tuyển, kèm xoá mềm và nhật ký.
Trang /ung-vien là bảng 4 cột, đổi giai đoạn bằng menu. Nhân viên chỉ thấy ứng viên mình phụ trách, trưởng phòng thấy hết.
Kiểm quyền ở máy chủ theo cùng quy tắc đang dùng cho khách hàng. Dữ liệu thử chỉ dùng tên và số điện thoại giả.
Kiểm như thế nào:
- Lan thêm ứng viên "Ứng viên Thử, vị trí Kế toán": thẻ hiện ở cột Nhận hồ sơ, An cũng thấy.
- Bình không thấy thẻ đó; Bình gõ thẳng đường link chi tiết của ứng viên đó thì bị chặn.
- Lan chuyển thẻ sang Phỏng vấn, tải lại trang vẫn ở cột Phỏng vấn, nhật ký có dòng đổi giai đoạn.
Lên kế hoạch ngắn trước, chờ tôi duyệt.
```

**Hành chính: danh bạ nhà cung cấp**

```text
Thêm trang "Nhà cung cấp". Bảng mới nha_cung_cap: tên, mặt hàng hoặc dịch vụ, người liên hệ, điện thoại, lần mua gần nhất,
đánh giá 1–5 sao, ngày hết hạn hợp đồng, kèm xoá mềm và nhật ký. Mọi người đã đăng nhập đều xem được, chỉ trưởng phòng
thêm, sửa, xoá. Hợp đồng còn 30 ngày trở xuống thì nhãn vàng "Sắp hết hạn", đã hết thì nhãn đỏ.
Kiểm như thế nào:
- An thêm "Văn phòng phẩm Thử", hết hạn hợp đồng 31/12/2026: xem ngày 11/12 thấy nhãn "Sắp hết hạn".
- Lan xem được danh sách nhưng không có nút thêm, sửa; Lan gõ thẳng đường link trang thêm mới thì bị chặn.
- Đánh giá 6 sao thì không lưu được.
Lên kế hoạch ngắn trước, chờ tôi duyệt.
```

**Sales: báo giá đơn giản**

```text
Thêm báo giá gắn với cơ hội. Mỗi cơ hội có thể có một báo giá: số báo giá (tự tăng, dạng BG-2026-001), ngày gửi, hiệu lực đến,
giá trị, ghi chú điều khoản. Trong trang chi tiết khách có nút "Tạo báo giá" ở từng cơ hội và trang "Xem để in" gọn trên khổ A4.
Tạo báo giá thì cơ hội tự chuyển sang Đã báo giá. Quyền theo khách: nhân viên chỉ tạo và xem báo giá khách mình phụ trách.
Kiểm như thế nào:
- Lan tạo báo giá 45 triệu, hiệu lực 7 ngày cho "Gói phần mềm 20 người dùng" (Phú Thành): trang in hiện tên khách,
  người liên hệ Đoàn Văn Phú, 45.000.000 đ; thẻ cơ hội sang cột Đã báo giá.
- Bình gõ thẳng đường link trang in báo giá đó thì bị chặn.
- An thấy báo giá của Lan.
Lên kế hoạch ngắn trước, chờ tôi duyệt.
```

**Marketing: khách đến từ chiến dịch nào**

```text
Thêm trường "Chiến dịch" (chữ, không bắt buộc) cho khách hàng, nhập ở biểu mẫu thêm và sửa khách. Thêm trang "Kênh và chiến dịch":
theo từng nguồn và từng chiến dịch, đếm số khách, số cơ hội, số cơ hội Đã chốt và tổng giá trị đã chốt. Số liệu lọc theo quyền:
nhân viên chỉ thấy số của khách mình, trưởng phòng thấy cả phòng. Thêm cột vào bảng customer, không tạo bảng mới.
Kiểm như thế nào:
- An đặt chiến dịch "Khai trương T12" cho Spa Hồng Nhung và Cà phê Góc Phố: dòng "Khai trương T12" có 2 khách.
- Nguồn Hội chợ của An có 7 khách.
- Huy chỉ thấy số của khách mình; Huy không thấy khách của người khác trong trang này.
Lên kế hoạch ngắn trước, chờ tôi duyệt.
```

**Chủ doanh nghiệp: báo cáo tuần**

```text
Thêm trang "Báo cáo tuần" cho trưởng phòng: chọn tuần (mặc định tuần này, thứ Hai tới Chủ nhật), hiện theo từng nhân viên
số cơ hội chuyển sang Đã chốt trong tuần và tổng giá trị, số cơ hội đang theo, số quá hẹn; dòng cuối là tổng cả phòng.
Ghi ngày chốt để lọc theo tuần và kiểm quyền tại máy chủ. Chỉ trưởng phòng vào được.
Kiểm như thế nào:
- Lan chuyển "Gói phần mềm 20 người dùng" (Phú Thành) sang Đã chốt: báo cáo tuần của An có dòng Lan đã chốt 45 triệu.
- Chọn tuần 16–22/11/2026: tổng đã chốt cả phòng là 32 triệu (Google Workspace 15 người, Hưng Long).
- Lan gõ thẳng đường link báo cáo tuần thì bị chặn.
Lên kế hoạch ngắn trước, chờ tôi duyệt.
```

## 7. Đánh giá bảo mật

Trước khi cho đồng nghiệp dùng, gọi `/danh-gia-bao-mat` (Codex: `$danh-gia-bao-mat`). Tự thử đăng nhập Lan, gõ `/khach-hang/1`: trang phải chặn ở máy chủ. Sửa lỗi mức Cao trước khi cho dữ liệu thật.

## 8. Sau buổi: làm app của riêng bạn

Sao chép dự án CRM Mini hoặc bắt đầu từ một tệp dữ liệu của phòng bạn. Ghi bối cảnh bằng `AGENTS.md` và `CLAUDE.md`, rồi dùng các skill HVN Vibe Kit theo từng bước. Viết ba dòng kiểm được trước khi cho AI làm.

---

HVN GROUP · www.hvn.vn
