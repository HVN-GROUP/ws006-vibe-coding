# Thẻ thuật ngữ: nói đúng từ để AI làm đúng ý

## Một webapp có những gì: ví dụ nhà hàng

| Thành phần | Trong nhà hàng | Trong CRM Mini |
|---|---|---|
| Trình duyệt | Khách ngồi bàn | Điện thoại, laptop của nhân viên |
| Giao diện (frontend) | Phòng ăn, thực đơn | Bảng cơ hội, nút "Thêm khách hàng", ô tìm |
| Máy chủ (backend) | Bếp: nhận order, kiểm tra, nấu | Kiểm ai đang đăng nhập, khách có do người đó phụ trách không, rồi lưu |
| API | Phiếu order giữa phòng ăn và bếp | "Chuyển cơ hội số 12 sang Đã báo giá" |
| Database | Sổ sách của bếp | Bảng người dùng, khách hàng, cơ hội, ghi chú |
| Đăng nhập, phiên | Vòng đeo tay của khách đã gọi món | Trình duyệt giữ "vé" sau khi đăng nhập |
| Biến môi trường | Két sắt giữ chìa khoá kho | Mật khẩu database, khoá ký đăng nhập |
| Hosting, deploy | Thuê mặt bằng, khai trương | Đưa app lên Vibe Hosting |
| Tên miền, HTTPS | Biển hiệu và cửa có khoá | `crm-lan.hvn.cx` có ổ khoá trên trình duyệt |
| Nhật ký (log) | Camera, sổ giao ca | Ai sửa khách nào lúc mấy giờ; lỗi xảy ra ở đâu |

Hai điều cần nhớ:

- **Phân quyền và phép tính phải nằm ở bếp.** Thứ gì ở giao diện thì người dùng sửa được; ẩn nút không ngăn được ai gửi thẳng yêu
  cầu vào bếp.
- **App nội bộ làm web trước.** Sửa một lần là mọi người thấy ngay, không phải cài lại.

## Database nhìn như Excel nhiều sheet

- Mỗi sheet là một bảng, mỗi dòng là một bản ghi. Các bảng nối nhau bằng mã số, giống VLOOKUP: mỗi khách giữ mã của nhân viên phụ
  trách, không chép lại tên.
- Dùng database thật (PostgreSQL) cho app dùng lâu dài, không dùng Google Sheet làm nơi lưu.
- **Xoá mềm**: bản ghi bị xoá chỉ ẩn đi, vẫn khôi phục được. Dữ liệu quan trọng như giá, lương thì giữ **lịch sử thay đổi**.

## Những câu AI hay nói

| AI nói | Nghĩa là |
|---|---|
| "Chạy `npm install`" | Cài thư viện cho app |
| "Mở `localhost:3000`" | Xem app trên chính máy bạn; người khác không mở được link này |
| "Build lỗi" | Đóng gói app thất bại. Dán nguyên câu lỗi cho AI |
| "Tạo migration" | Đổi cấu trúc database (thêm bảng, thêm cột) |
| "Thêm vào `.env`" | Cất mật khẩu, khoá vào két trên máy. Trên Vibe Hosting thì đặt ở tab Biến môi trường |
| "Commit" | Lưu một mốc phiên bản bằng Git, kèm ghi chú |
| "Refactor" | Sắp xếp lại mã cho gọn, không đổi tính năng |

## Từ nên dùng khi ra lệnh

| Nhóm | Từ nên dùng | Ví dụ |
|---|---|---|
| Giao diện | trang, bảng (danh sách), thẻ, bảng Kanban, biểu mẫu, ô nhập, menu thả xuống, nút chính, hộp thoại xác nhận, thông báo nhỏ, bộ lọc, ô tìm kiếm, phân trang, trạng thái trống, vừa màn hình điện thoại | "Trang Cơ hội là bảng Kanban 4 cột; mỗi thẻ hiện tên khách, giá trị, ngày hẹn gọi lại; thẻ quá hẹn có nhãn đỏ." |
| Dữ liệu | bảng, trường, bắt buộc, kiểu (chữ, số, ngày, lựa chọn), giá trị mặc định, quan hệ, dữ liệu mẫu, xoá mềm, lịch sử thay đổi | "Khách hàng có tên (bắt buộc), số điện thoại, nguồn (mặc định Website), người phụ trách. Xoá khách là xoá mềm." |
| Quyền | vai trò, quyền, người phụ trách, kiểm ở máy chủ | "Nhân viên chỉ xem và sửa khách mình phụ trách; kiểm ở máy chủ, không chỉ ẩn nút." |
| Hành vi | khi … thì …, kiểm tra dữ liệu nhập, trường hợp lỗi, xác nhận trước khi xoá | "Khi qua ngày hẹn mà cơ hội chưa chốt thì thẻ có nhãn Quá hẹn." |
| Phiên bản và đưa lên | lưu mốc (commit), quay lại mốc trước, tách nhánh, deploy, biến môi trường | "Lưu một mốc với ghi chú 'Thêm bộ lọc quá hẹn', rồi deploy lên Vibe Hosting." |
| Báo lỗi | các bước tái hiện, mong đợi và thực tế, nguyên văn câu lỗi, ảnh chụp | "Bước: đăng nhập Bình, chuyển cơ hội sang Đã báo giá. Mong đợi: thẻ sang cột mới. Thực tế: báo lỗi 'Forbidden'." |

## Câu lệnh 5 phần

| Phần | Trả lời câu hỏi | Ví dụ |
|---|---|---|
| Vai trò | AI là ai với bạn | "Bạn là lập trình viên giúp phòng kinh doanh làm app nội bộ." |
| Bối cảnh | App gì, cho ai | "App CRM Mini cho 6 người, trưởng phòng và 5 nhân viên kinh doanh." |
| Việc | Làm gì | "Thêm bộ lọc Quá hẹn trên trang Cơ hội." |
| Ràng buộc | Không được làm gì | "Không sửa phần đăng nhập, không cài thư viện mới." |
| Thế nào là xong | Kiểm bằng gì | "Trưởng phòng thấy đúng 3 thẻ quá hẹn ngày 11/12." |

App có tệp `AGENTS.md` thì Vai trò và Bối cảnh đã nằm sẵn trong đó; câu lệnh chỉ cần Việc, Ràng buộc và Thế nào là xong.

Năm câu dặn AI cách làm việc ghi một lần trong mục "Cách làm việc với tôi" của `AGENTS.md`, AI tự đọc ở mỗi phiên, không phải gõ
lại sau mỗi lệnh:

- Chưa rõ thì hỏi tôi trước khi làm.
- Làm từng bước, chạy thử sau mỗi bước.
- Không sửa phần đăng nhập.
- Giải thích bằng tiếng Việt cho người không biết code.
- Cuối cùng liệt kê những gì đã đổi.

Dùng AI ở chỗ không có `AGENTS.md` (khung chat thường) thì dán năm câu này vào cuối lệnh.

Có bộ skill HVN Vibe Kit thì gọi tên skill thay cho câu lệnh dài: `/tim-hieu`, `/len-ke-hoach`, `/lam`, `/soat-loi`... (Codex: `$`).

---

HVN GROUP · www.hvn.vn
