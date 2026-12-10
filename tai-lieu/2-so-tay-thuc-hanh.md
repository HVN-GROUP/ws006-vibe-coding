# Sổ tay thực hành: xây CRM nội bộ trong 180 phút

Bạn xây một CRM nội bộ cho HVN Group (6 vai trò: Giám đốc, Sales Admin, Sales Manager, Sales, Kế toán, Super Admin; lead, deal kiểu Pipedrive, báo cáo) từ tệp Excel mẫu, theo từng phase, rồi đưa lên Vibe Hosting. Câu lệnh nguyên văn và bảng kiểm ở `3-cau-lenh-mau.md` (trên GitHub: github.com/HVN-GROUP/ws006-vibe-coding); phần kết nối và đưa lên ở `4-huong-dan-deploy.md`.

## Lịch 180 phút (9h00–12h00)

| Giờ | Việc bạn làm |
|---|---|
| 9h00–9h08 | Mở đầu. Bước 0: tạo `vibe-coding`, tải và giải nén gói; Bước 1: dán câu lệnh cài đặt, AI chạy nền. |
| 9h08–9h18 | Trong lúc AI cài: Bước 5, đăng ký Vibe Hosting dùng thử và chạy lệnh kết nối MCP (chưa thoát công cụ AI). |
| 9h18–9h48 | Nghe lý thuyết vibe coding và quy trình 20 bước, 5 chặng; bấm Cho phép khi AI hỏi. |
| 9h48–9h52 | Đọc bảng Đã sẵn sàng, thoát hẳn rồi mở lại công cụ AI; hỏi "Liệt kê các công cụ của hvn-vibe". |
| 9h52–10h02 | Bước 2: tạo bối cảnh dự án, đọc lướt AGENTS.md; so Excel với app. |
| 10h02–10h28 | Bước 3: `/tim-hieu`, `/xin-y-kien`, `/len-ke-hoach`; mở `ke-hoach.html`; duyệt màn mẫu `mau-giao-dien.html`. |
| 10h28–10h38 | Nghỉ. |
| 10h38–11h13 | Bước 4: `/lam` phase 1, trong lúc chờ đọc `ke-hoach.html`; `/kiem-thu phase 1`, tự thử bảng kiểm. |
| 11h13–11h19 | Làm phase tiếp theo nếu kịp. |
| 11h19–11h35 | Bước 6: `/soat-loi`, `/dua-len`, nhận quyền Super Admin; Bước 7 GitHub (tuỳ chọn). |
| 11h35–12h00 | Gợi ý tự động hoá, chia sẻ, bước tiếp theo, ưu đãi, khảo sát. |

## Những điều đáng nhớ trong buổi

1. **AI hỏi lại là phần đáng giá nhất.** Đọc kỹ AI hỏi gì và vì sao. Chưa chắc thì trả lời "theo khuyến nghị": AI chọn phương án nó
   khuyên và ghi giả định vào `docs/de-bai.md` để bạn xem lại.
2. **Làm theo phase.** Phase nào xong cũng dùng được và kiểm được ngay. Kiểm xong mới làm phase sau.
3. **Theo dõi bằng hai tệp:** `ke-hoach.html` (mở bằng trình duyệt, việc xong có dấu tích) và `nhat-ky/` (mỗi ngày một tệp: đã làm gì,
   kết quả kiểm, việc còn dở).
4. **Skill gọi bằng `/` trong Claude, `$` trong Codex.** Chữ trong `<...>` là chỗ bạn tự điền.
5. **Mật khẩu, khoá, token không dán vào khung chat.** Mã cài đặt Super Admin và mật khẩu tài khoản thử AI báo một lần: chép ra chỗ an
   toàn ngay.

## Kiểm phase 1 (mật khẩu thu-workshop-2026)

| Đăng nhập | Phải thấy |
|---|---|
| Chưa đăng nhập, mở trang chủ | Về trang đăng nhập |
| `an@crm-mini.test` (Sales Manager) | 15 lead của cả nhóm |
| `lan@crm-mini.test` (Sales) | 3 lead của Lan |
| `ketoan@crm-mini.test` (Kế toán) | Không có mục Lead; gõ thẳng đường link trang Lead thì bị chặn |
| `giamdoc@crm-mini.test` (Giám đốc) | Toàn bộ 15 lead (màn Thành viên làm ở phase sau) |

## Bị kẹt thì làm gì

| Tình huống | Cách làm |
|---|---|
| AI báo lỗi hoặc kết quả sai | Dùng câu "Báo lỗi cho AI" ở cuối `3-cau-lenh-mau.md`: ghi đang ở bước nào, mong đợi gì, thấy gì. |
| Lỡ làm hỏng | Câu "Quay về bản đã chạy được": AI quay về mốc Git gần nhất đã đạt. |
| Phiên trò chuyện dài, AI chậm hoặc quên | Mở phiên mới cùng thư mục, gõ "Đọc nhật ký mới nhất và cho tôi biết đang làm tới đâu". |
| Đăng nhập thử nhiều lần bị chặn | Chờ khoảng một phút rồi thử lại. |
| Hết hạn mức AI | Làm theo cặp với người bên cạnh, hoặc xem diễn giả làm trên màn hình chiếu. |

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
