# Sổ tay thực hành: xây CRM Mini từ Excel trong 120 phút

Bạn bắt đầu từ thư mục `crm-mini` trống và tệp Excel mẫu `crm-mini.xlsx` (câu lệnh E tải về), tự xây app qua từng câu lệnh và đưa lên Vibe Hosting. Câu lệnh nguyên văn ở `3-cau-lenh-mau.md`; phần kết nối và đưa lên ở `4-huong-dan-deploy.md`.

## Lịch 120 phút

| Phút | Việc bạn làm |
|---|---|
| 0–4 | Nghe mục tiêu và cách làm. |
| 4–8 | Tạo `vibe-coding`, dán câu lệnh A cài Node.js, Git, bộ skill. |
| 8–28 | Nghe lý thuyết trong lúc AI cài; bấm Cho phép khi cần. |
| 28–30 | Đọc bảng Đã sẵn sàng ba dòng. |
| 30–42 | C: tự đăng ký và kết nối Vibe Hosting; D: kiểm skill; tạo thư mục trống `crm-mini`, mở làm dự án. |
| 42–46 | E: tạo bối cảnh dự án (`CLAUDE.md` hoặc `AGENTS.md`). |
| 46–50 | Mở Excel, sheet Hướng dẫn, so với app sẽ xây. |
| 50–55 | Nghỉ; trợ giảng giúp người chưa xong. |
| 55–95 | Câu lệnh 1–5: bảng, dựng app, đăng nhập, Lead, CRM, soát lỗi và đưa lên. Câu 6–7 làm thêm nếu kịp. |
| 95–100 | Nghe gợi ý tự động hoá, mang câu lệnh về. |
| 100–107 | 2–3 người mở app trên link thật. |
| 107–120 | Checklist, 30 ngày đầu, lựa chọn tự làm hay SaaS, ưu đãi, khảo sát. |

## Chuẩn bị thực hành

1. Kiểm bảng **Đã sẵn sàng**: Node.js, Git, Bộ skill đều Đạt. Chưa đạt thì giơ tay.
2. Mở `https://hvn.vn/vibe-hosting`, tự đăng ký **Dùng thử miễn phí 3 ngày**, tạo dự án và token, kết nối theo **C**. Lệnh cài có token chỉ chạy trong Terminal hoặc cài connector, không dán vào chat. Hỏi AI "Liệt kê các công cụ của hvn-vibe"; thấy deploy và `security_check` là đạt.
3. Kiểm **D**: gõ `/` (Claude) hoặc `$` (Codex) thấy `tim-hieu`, `soat-loi`, `dua-len`.
4. Tạo thư mục trống `crm-mini` trong `vibe-coding`, mở làm dự án.

## Bối cảnh dự án

Dán **E** trong `crm-mini`: AI tải tệp Excel mẫu, khởi tạo Git rồi viết bối cảnh. AI hỏi tối đa 3 câu nếu cần; bạn có thể để AI chọn phần chưa rõ và ghi giả định. Đọc tệp bối cảnh: app phục vụ 6 người, gồm 1 trưởng phòng và 5 nhân viên; nhân viên chỉ thấy lead, khách của mình. Có nền tảng Vibe Hosting, công nghệ, bẫy đã biết và cách dùng skill HVN. AI cũng ghi `CLAUDE.md`. Chưa viết mã ở bước này.

## Từ Excel sang app

Mở `du-lieu-mau/crm-mini.xlsx`, đọc sheet **Hướng dẫn**. Dữ liệu nằm trong 6 sheet; sheet dữ liệu trở thành bảng của app. Excel cho ai mở tệp cũng xem và sửa được; app cần kiểm ai xem gì, ai sửa gì, ghi lịch sử và giữ bản mới nhất. Dữ liệu buổi học đều là giả. Với phiên trò chuyện đã dài, mở phiên mới; `AGENTS.md` giữ bối cảnh.

## Xây app: câu lệnh 1–5

| Bước | Dán và kiểm |
|---|---|
| 1a. Đề xuất bảng | AI đọc Excel, nêu mỗi bảng, cột bắt buộc, cột nối, bỏ cột công thức. Đọc bảng rồi mới duyệt. |
| 1b. Dựng app | AI dựng app, nhập Excel khi khởi động, tự kiểm tra lỗi và thử trang chủ. Trang chủ: **6 nhân viên, 15 lead, 30 khách, 20 cơ hội, 24 ghi chú**. |
| 2. Đăng nhập | Chưa đăng nhập mở `/` phải về trang đăng nhập. `an@crm-mini.test` / `thu-workshop-2026` vào được. |
| 3. Màn Lead | Duyệt kế hoạch rồi làm. Lan thấy **3 lead**; An thấy **15 lead**: Mới 6, Đã liên hệ 5, Chuyển thành khách 2, Không phù hợp 2. Lan chuyển một lead Mới: khách mới hiện trong danh sách của Lan. |
| 4. Màn CRM | Duyệt kế hoạch rồi làm. Lan thấy **6 khách**; gõ `/khach-hang/1` bị chặn. An thấy **30 khách**, **20 cơ hội**: Mới 6, Đang tư vấn 5, Đã báo giá 4, Đã chốt 5. Chuyển thẻ Phú Thành sang Đã báo giá rồi tải lại: thẻ vẫn ở cột mới. |
| 5. Đưa lên | Claude: `/soat-loi`, rồi `/dua-len crm-<tên bạn>`; Codex: `$soat-loi`, rồi `$dua-len crm-<tên bạn>`. Lần đầu AI tự tạo database, đặt biến môi trường; lưu lại mật khẩu tài khoản mẫu AI báo. Mở link `https://crm-<tên bạn>.hvn.cx` trên điện thoại, đăng nhập Lan thấy **6 khách**. |

Sau mỗi bước đạt, để AI lưu mốc Git. Câu lệnh 3 và 4 yêu cầu AI lên kế hoạch ngắn rồi chờ duyệt; hãy đọc kế hoạch trước khi gửi câu duyệt ở tài liệu câu lệnh.

## Làm thêm nếu kịp

**6. Báo cáo:** An thấy đã chốt **117 triệu**, tỷ lệ chốt **25%**; Lan thấy đã chốt **25 triệu**. **7. Thành viên:** An thấy **6 người**; Lan không mở được màn này; khoá thử tài khoản thì người đó không đăng nhập được. Sau mỗi bước, chạy `/soat-loi` và `/dua-len` để đưa bản mới lên. Hai bước này có thể làm sau buổi.

## Gợi ý tự động hoá

Mang câu lệnh ở mục G của `3-cau-lenh-mau.md` về: email khi có lead mới, Telegram khi chốt đơn, nhắc hẹn gọi lại lúc 8 giờ, báo cáo sáng thứ Hai, hoặc kênh khác. Buổi này chỉ gợi ý. Khi tự làm, đặt khoá dịch vụ thành biến bí mật trên Vibe Hosting; chỉ gửi thông tin người nhận được phép xem.

## Bị kẹt thì làm gì

| Tình huống | Cách làm |
|---|---|
| AI làm sai ý | Quay về mốc Git đã đạt, mở phiên mới, nói rõ điều cần sửa và cách kiểm. |
| App báo lỗi | Chép đúng câu lỗi hoặc chụp màn hình, dùng mẫu báo lỗi trong tài liệu câu lệnh. |
| AI báo lỗi không tìm thấy trang cũ sau khi đổi tên | Gửi: "Dựng lại app rồi kiểm tra lỗi lần nữa." |
| Đăng nhập thử nhiều lần bị chặn | Chờ một phút rồi thử lại. |
| Hết hạn mức AI | Làm theo cặp hoặc nhờ trợ giảng chép bản hoàn chỉnh để thực hành đưa lên. |
| Đưa lên lỗi | Xem bảng lỗi trong `4-huong-dan-deploy.md`, rồi gọi trợ giảng. |

## Sau buổi: 30 ngày đầu

| Tuần | Việc |
|---|---|
| 1 | Cho 2–3 đồng nghiệp dùng thử bằng dữ liệu giả; ghi chỗ họ phải hỏi. |
| 2 | Sửa từng việc theo góp ý, kiểm lại quyền xem và sửa. |
| 3 | Gọi `/danh-gia-bao-mat`, đi hết checklist 10 điểm trước khi dùng dữ liệu thật. |
| 4 | Chọn tiếp tục tự làm hoặc dùng SaaS; nếu giữ app thì chọn gói hosting phù hợp và nhập dữ liệu thật theo từng nhóm nhỏ. |

Muốn cất mã app lên mạng, làm cùng đồng nghiệp hoặc đổi máy: kết nối GitHub theo `6-github.md` (làm lúc nào cũng được).

---

HVN GROUP · www.hvn.vn
