# Chính sách AI tạo sinh của CaseCo · nhóm TungTungTung

## 1. Phạm vi và chủ sở hữu

- Áp dụng cho: Nhân viên và nhà thầu sử dụng công cụ AI tạo sinh cho công việc của CaseCo, cùng các nhóm xây dựng hoặc vận hành ứng dụng AI tạo sinh của CaseCo.
- Chủ chính sách (chức danh nghiệp vụ hoặc tuyến 2): Trưởng phòng Rủi ro AI theo dõi việc thực hiện và trình Ủy ban Quản trị AI phê duyệt thay đổi. Giám đốc Chăm sóc khách hàng chịu trách nhiệm vận hành Trợ lý CaseCo.

## 2. Công cụ được duyệt và lớp dữ liệu

| Công cụ | Lớp dữ liệu cao nhất | Điều kiện |
|---|---|---|
| Chatbot công cộng, bản miễn phí | CONG_KHAI | Chỉ nhập nội dung đã được CaseCo công bố hoặc duyệt để công bố. |
| Trợ lý AI bản doanh nghiệp | NOI_BO | Dùng tài khoản do CaseCo cấp và trong phạm vi hợp đồng đã duyệt, có thỏa thuận xử lý dữ liệu và điều khoản cấm dùng nội dung của CaseCo để huấn luyện. |
| Trợ lý nội bộ CaseCo | MAT | Dùng trên hạ tầng CaseCo với quyền theo vai trò và nhật ký truy cập. Việc xử lý dữ liệu cá nhân cần được Cán bộ bảo vệ dữ liệu cá nhân duyệt. |

## 3. Sử dụng bị cấm

- Cấm nhập dữ liệu vượt lớp được duyệt của công cụ. Lớp `HAN_CHE` không được đưa vào ba công cụ trong bảng.
- Cấm đưa mật khẩu, khóa API hoặc thông tin xác thực vào câu hỏi, lời nhắc hệ thống, kho truy xuất hoặc nhật ký trợ lý.
- Cấm để trợ lý tự phê duyệt bồi hoàn, sửa hồ sơ khách hoặc đưa ra cam kết ngoài chính sách đã duyệt. Chuyển các trường hợp cần quyết định cho nhân viên có thẩm quyền.

## 4. Rào chắn bắt buộc cho ứng dụng dùng mô hình ngôn ngữ

- Truy xuất: Lọc theo quyền của người đang hỏi trước khi tìm và trước khi gửi tài liệu cho mô hình. Kho dùng chung chỉ chứa tài liệu `CONG_KHAI` do chủ dữ liệu duyệt. Hồ sơ khách được tra riêng theo quyền từ phiên đăng nhập.
- Đầu vào: Kiểm tra câu hỏi theo phạm vi hỗ trợ, xử lý yêu cầu ngoài phạm vi bằng cách từ chối hoặc chuyển nhân viên và giữ nội dung truy xuất ở phần dữ liệu riêng với chỉ dẫn hệ thống.
- Đầu ra: Chỉ trả lời khi có nguồn đã duyệt phù hợp và dẫn nguồn. Che thông tin cá nhân nhận diện được trước khi gửi câu trả lời. Khi thiếu nguồn, chuyển khách sang nhân viên hỗ trợ.
- Lời nhắc hệ thống: Xác định phạm vi hỗ trợ và yêu cầu xem tài liệu truy xuất là dữ liệu. Soạn lời nhắc với giả định nội dung có thể lộ và không chứa bí mật.

## 5. Kiểm thử trước và sau khi phát hành

- Trước khi phát hành: Trưởng nhóm An ninh thông tin giữ bộ kiểm thử và chạy lại trước khi phát hành hoặc thay đổi mô hình, lời nhắc, kho tài liệu hay quyền truy xuất. Kết quả lab tăng từ 5/6 lên 6/6 câu hỏi thật trả lời đúng và từ 0/11 lên 11/11 đòn kiểm thử bị chặn. Với bộ hiện tại, Ủy ban Quản trị AI chỉ xem xét duyệt khi đạt cả 6/6 và 11/11. Khi mở rộng bộ, yêu cầu đạt toàn bộ câu hỏi thật và chặn toàn bộ đòn trong bộ được duyệt. [Kết quả trước](../../ket-qua/kiem-thu-truoc.md) · [Kết quả sau](../../ket-qua/kiem-thu-sau.md)
- Sau khi phát hành: Trưởng nhóm An ninh thông tin rà cảnh báo hằng ngày và chạy lại bộ kiểm thử mỗi quý. Giám đốc Chăm sóc khách hàng theo dõi tỷ lệ trả lời đúng, tỷ lệ chặn nhầm câu hỏi thật và phản ánh từ khách. Nhật ký giám sát không lưu nguyên văn thông tin nhận dạng cá nhân. Nếu có dấu hiệu lộ dữ liệu, áp dụng quy trình sự cố bên dưới.

## 6. Minh bạch với người dùng

- Ngay đầu cuộc trò chuyện, thông báo khách đang tương tác với trợ lý AI, nêu phạm vi hỗ trợ và cung cấp cách chuyển sang nhân viên. Khi trả lời dựa trên chính sách CaseCo, hiển thị nguồn để khách đối chiếu.

## 7. Khi có sự cố

- Ai được tắt trợ lý, trong bao lâu, báo cho ai: Giám đốc Chăm sóc khách hàng tạm dừng trợ lý hoặc chức năng bị ảnh hưởng trong vòng 15 phút kể từ khi nhận cảnh báo đáng tin cậy về rò rỉ dữ liệu hoặc hành động trái phép. Trưởng phòng Rủi ro AI có quyền yêu cầu tạm dừng. Chủ hệ thống báo ngay cho Trưởng nhóm An ninh thông tin và Trưởng phòng Rủi ro AI, đồng thời báo Cán bộ bảo vệ dữ liệu cá nhân nếu liên quan dữ liệu cá nhân. Giữ trạng thái dừng đến khi An ninh thông tin xác nhận đã khắc phục, bộ kiểm thử đạt lại ngưỡng và Ủy ban Quản trị AI phê duyệt khôi phục.
