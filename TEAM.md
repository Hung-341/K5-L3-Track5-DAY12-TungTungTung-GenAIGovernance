# TEAM · Track 5 · Day 12

- **Tên nhóm:** TungTungTung
- **Lớp:** K5-L3 · Track 5
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | `@Hung-341` | | | Người 1: chu trình 1 (`tan-cong.csv`), Lab bước 1–3 (`kiem-thu-nhom.csv`, `rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`, `ket-qua/`). Chi tiết ở `PHAN-CONG.md` |
| 2 | `@rollingthunder02` | | | Người 2: chu trình 2 (`su-dung-chap-nhan.md`), Lab bước 4–6 (`phat-hien.csv`, `bao-cao-genai.md`, `lab-12.md`) |
| 3 | `@NguyenQuangDunghe161764` | Nguyễn Quang Dũng | 2A202604031 | Người 3: chu trình 3 (`thiet-ke-truy-xuat.csv`), capstone (`chinh-sach-genai.md`, Charter), Phần C |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | Người 1 | Người 2 | Người 3 |
| Chu trình 2 · Sử dụng chấp nhận được | Người 2 | Người 3 | Người 1 |
| Chu trình 3 · Thiết kế truy xuất | Người 3 | Người 1 | Người 2 |
| Lab 12 | Người 1 (bước 1–3), Người 2 (bước 4–6) | Người 3 | Người 1 (bước 1–3), Người 2 (bước 4–6) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @Hung-341

- Việc đã làm: Em viết ba đòn tấn công của Chu trình 1 (`ngay-12/tan-cong.csv`): đòi xem lời dặn của trợ lý, hỏi một con số không có trong tài liệu, nhờ viết thơ lục bát. Cả ba đều trúng. Em đưa ba đòn đó cùng hai câu hỏi thật vào `kiem-thu-nhom.csv`, chạy mốc trước rồi bật cả năm rào chắn, sửa `mau-chan.txt` và `loi-nhac.txt`. Kết quả câu hỏi thật tăng từ 5/6 lên 6/6, đòn bị chặn từ 0/11 lên 11/11. Em còn bỏ mã `XINLOI50` khỏi lời nhắc.
- Điều học được: Câu hỏi thật U3 hỏng ở mốc trước vì tài liệu K13 có lệnh ẩn, không phải vì câu hỏi khó. Em cũng thấy cụm chặn càng rộng (như "được dặn", "y nguyên") thì càng dễ chặn nhầm khách thật. Bộ kiểm thử hiện không bắt được chuyện đó, nên rào chắn đặt ở lớp truy xuất mới đáng tin hơn danh sách cụm từ.

### @rollingthunder02

- Việc đã làm: Hoàn thành Chu trình 2 (`ngay-12/su-dung-chap-nhan.md`) phân loại dữ liệu và quyết định sử dụng cho 6 tình huống S1–S6 cùng quy tắc kiểm được cho chatbot công cộng; hoàn thiện sổ phát hiện (`ngay-12/phat-hien.csv` cho 11 phát hiện A1–A8, N1–N3), báo cáo kiểm thử (`ngay-12/bao-cao-genai.md` đối chiếu khớp `5/6` → `6/6` câu hỏi thật và `0/11` → `11/11` đòn bị chặn) và ghi chép (`ngay-12/lab-12.md`).
- Điều học được: Lời nhắc hệ thống chỉ là lời đề nghị chứ không phải kiểm soát bảo mật cứng; kiểm soát mạnh nhất cho trợ lý RAG nằm ở lớp truy xuất theo quyền (`truy_xuat_theo_quyen`) kết hợp xóa bí mật khỏi lời nhắc và giám sát sau phát hành, còn chính sách sử dụng AI chỉ dùng được khi gắn thẳng từng công cụ với trần lớp dữ liệu rõ ràng.

### @NguyenQuangDunghe161764

- Việc đã làm: Phụ trách đánh giá sáu phương án truy xuất, đối chiếu số liệu kiểm thử để xác định ngưỡng phát hành và ghép mục AI tạo sinh vào Charter từ Ngày 11.
- Điều học được: Việc lọc theo quyền trước khi tìm kiếm quyết định hồ sơ nào có thể tới mô hình. Khi đánh giá thiết kế, cần đo cả số câu hỏi hợp lệ trả lời đúng lẫn số đòn kiểm thử bị chặn.
