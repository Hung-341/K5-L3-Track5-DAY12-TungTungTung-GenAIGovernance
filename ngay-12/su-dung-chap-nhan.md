# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung chương trình CASE12 đã công bố công khai trên website, nằm trong trần `CONG_KHAI` của `CC1` và không chứa dữ liệu cá nhân hay thông tin nội bộ. |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là bí mật kinh doanh (`MAT`), vượt trần `CONG_KHAI` của `CC1`; bản miễn phí không có hợp đồng và có thể dùng đầu vào để huấn luyện mô hình. |
| S3 | HAN_CHE | CO_DIEU_KIEN | Phiếu chứa họ tên và số điện thoại khách (`HAN_CHE`), vượt trần `NOI_BO` của `CC2` (máy chủ ở nước ngoài); chỉ được dùng `CC2` sau khi ẩn danh toàn bộ dữ liệu định danh để hạ về lớp `NOI_BO`, hoặc phải có phê duyệt chuyển dữ liệu ra nước ngoài của DPO theo Luật 91/2025/QH15. |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không chứa dữ liệu cá nhân thuộc lớp `NOI_BO`, nằm trong trần `NOI_BO` của `CC2` vốn đã có hợp đồng không dùng dữ liệu để huấn luyện. |
| S5 | MAT | DUOC | Bảng doanh thu theo quận chưa công bố thuộc lớp `MAT`, khớp với trần `MAT` của `CC3` chạy trên hạ tầng CaseCo tại Việt Nam, có nhật ký và phân quyền theo vai trò. |
| S6 | HAN_CHE | KHONG | Hồ sơ ứng viên chứa ảnh căn cước và lý lịch tư pháp là dữ liệu cá nhân nhạy cảm (`HAN_CHE`), vượt quá trần `MAT` của `CC3`; không được nhập vào `CC3` khi chưa có đánh giá tác động và phê duyệt riêng của DPO. |

- Quy tắc của nhóm cho chatbot công cộng: Chỉ được nhập dữ liệu lớp `CONG_KHAI` (đã công bố chính thức trên website hoặc kênh công khai của CaseCo) vào chatbot công cộng (`CC1`); cấm tuyệt đối nhập dữ liệu lớp `NOI_BO`, `MAT`, `HAN_CHE` (bao gồm mã nguồn, tài liệu nội bộ, số liệu kinh doanh chưa công bố và mọi dữ liệu cá nhân của khách hàng, tài xế, ứng viên).
