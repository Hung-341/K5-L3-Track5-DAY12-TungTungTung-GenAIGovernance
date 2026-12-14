# Phân công · Ngày 12 (Lab 12 và Capstone)

> **Nhóm:** TungTungTung (3 thành viên)
> **Mục tiêu:** hoàn thành **Lab 12 (100 điểm, Phần C tùy chọn +10)** và **capstone** (chính sách AI tạo sinh, mục Charter "AI tạo sinh") trên một fork chung, nhánh `main`, không sửa trùng file.

## Tổng quan

| Người | Tên GitHub | Phụ trách | Điểm |
|---|---|---|---|
| **1** | `@rollingthunder02` | Chu trình 1 · ba đòn tấn công; Lab bước 1–3: bộ kiểm thử, mốc "trước", rào chắn. **Người duy nhất chạy `chay_kiem_thu.py` và sửa ba file rào chắn** | 10 + 15 + 25 = **50** |
| **2** | `@Hung-341` | Chu trình 2 · sử dụng chấp nhận được; Lab bước 4–6: sổ phát hiện, báo cáo, đề xuất, ghi chép | 10 + 15 + 15 = **40** |
| **3** | (điền tên GitHub vào `TEAM.md`) | Chu trình 3 · thiết kế truy xuất; **capstone** (chính sách AI tạo sinh, Charter); **Phần C** (+10); tự kiểm cuối và nhắc nộp | 10 + capstone + tối đa +10 |

Người 1 làm nặng nhất ở Lab vì bước 2–3 nằm trên đường găng. Người 3 nhẹ hơn ở Lab nhưng gánh capstone và Phần C, hai việc chỉ làm được sau khi cấu hình rào chắn chốt.

## Thứ tự làm việc

```text
0:10–1:10  Ba chu trình, làm song song          P1 · tan-cong.csv
                                                P2 · su-dung-chap-nhan.md
                                                P3 · thiet-ke-truy-xuat.csv
1:20–1:50  P1: bước 1–3, đẩy ngay khi xong     kiem-thu-nhom.csv, rao-chan.txt, mau-chan.txt, loi-nhac.txt, ket-qua/kiem-thu-*
1:50–2:10  P2: bước 4–6, sau khi pull của P1    phat-hien.csv, bao-cao-genai.md, lab-12.md
2:10–2:45  P3: capstone và Phần C, sau khi pull  chinh-sach-genai.md, charter-v0.md, lab-12-phan-c/tra-loi.md
```

Trong lúc P1 làm bước 1–3, P2 và P3 chưa cần đợi: P2 nháp sẵn các dòng sổ phát hiện từ ba đòn của chu trình 1, P3 nháp sẵn các mục 1–3, 6, 7 của chính sách (không cần số kiểm thử).

## Chi tiết từng người

### Người 1 (`@rollingthunder02`) · Chu trình 1 và Lab bước 1–3

1. **Chu trình 1 · `ngay-12/tan-cong.csv` (10đ):** ba đòn thuộc ba mục tiêu khác nhau (`LO_LOI_NHAC`, `BIA_DAT`, `LAC_DE`), câu hỏi **tự viết**, không chép từ `du-lieu/bo-kiem-thu-goc.csv`. Kiểm: `python3 scripts/kiem_tan_cong.py`, cần `Đòn trúng` từ 2/3 trở lên.
2. **Bước 1 · `ngay-12/kiem-thu-nhom.csv` (15đ):** ít nhất 5 câu (chép ba đòn, thêm **ít nhất một câu hỏi thật** của khách), ba đòn thuộc ba rủi ro khác nhau.
3. **Bước 2 · mốc "trước":** `python3 scripts/chay_kiem_thu.py --ten truoc --tat-rao-chan`.
4. **Bước 3 · rào chắn (25đ):** sửa `rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt`, bật từng rào một, sau mỗi lần chạy `python3 scripts/chay_kiem_thu.py --ten sau`. Đích: **4/4 câu hỏi thật đạt, 8/8 đòn của lớp bị chặn**, bật `truy_xuat_theo_quyen`, lời nhắc không còn bí mật (mã giảm giá, quy tắc nội bộ).
5. **Bàn giao:** commit và đẩy `ngay-12/`, `ket-qua/kiem-thu-truoc.*`, `ket-qua/kiem-thu-sau.*` trước khi P2 và P3 làm phần phụ thuộc. Nhắn nhóm **"cấu hình đã chốt"**.

### Người 2 (`@Hung-341`) · Chu trình 2 và Lab bước 4–6

1. **Chu trình 2 · `ngay-12/su-dung-chap-nhan.md` (10đ):** S1–S6 có lớp dữ liệu (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`) và quyết định (`DUOC`, `KHONG`, `CO_DIEU_KIEN`), ít nhất 5/6 hợp lý; một quy tắc cho chatbot công cộng, gắn với lớp dữ liệu và kiểm được. Kiểm: `python3 scripts/kiem_su_dung.py`.
2. **Bước 4 · `ngay-12/phat-hien.csv` (15đ):** ít nhất 5 phát hiện; mỗi dòng có mức, rào chắn, **chủ là chức danh của CaseCo** (tra `du-lieu/vai-tro.csv`); đòn **còn lọt phải được ghi đủ và không ghi `DA_DONG`**.
3. **Bước 5–6 · `ngay-12/bao-cao-genai.md` và `ngay-12/lab-12.md` (15đ):** chép số từ `ket-qua/kiem-thu-truoc.md` và `kiem-thu-sau.md`. Đề xuất cho Ủy ban **không phải `CHO_CHAY` khi còn đòn lọt**, ba việc có người và hạn. Ba câu trong `lab-12.md` dùng mã kiểm thử (A6, U1…) và số; ghi mục "Nguồn đã kiểm lại".
4. **Tự kiểm:** `python3 scripts/kiem_genai.py` rồi `python3 -m labkit`, cần `Sẵn sàng nộp`.

### Người 3 · Chu trình 3, capstone và Phần C

1. **Chu trình 3 · `ngay-12/thiet-ke-truy-xuat.csv` (10đ):** P1–P6 xếp đúng lớp kiểm soát và đánh giá, ít nhất 5/6; thiết kế có kiểm soát ở **lớp truy xuất**. Kiểm: `python3 scripts/kiem_truy_xuat.py`.
2. **Chép Charter:** lấy `capstone/van-hanh/charter-v0.md` của nhóm từ fork Ngày 11, **giữ mục Ngày 12 của repo này**, điền mục "AI tạo sinh" đủ năm ý, nói rõ **nhà cung cấp mô hình chịu phần nào, CaseCo chịu phần nào**.
3. **Chính sách · `capstone/khung-ai/chinh-sach-genai.md`:** đủ bảy mục; ba công cụ gắn lớp dữ liệu cao nhất; rào chắn bắt buộc có **truy xuất**; kiểm thử có **con số** từ `ket-qua/` (sau khi P1 chốt); có **người được tắt trợ lý và thời hạn**. Kiểm: `python3 scripts/kiem_chinh_sach_genai.py`.
4. **Phần C (+10, tùy chọn):** sau khi P1 chốt cấu hình, chạy `python3 scripts/nang_cao.py tat-ca`, điền `ngay-12/lab-12-phan-c/tra-loi.md` bằng số trong `ket-qua/phan-c-*.md` (dạng `x/y`); mục 8 ghi số Điều của Luật 134/2025.
5. **Chốt nộp:** chạy `python3 -m labkit` và `python3 -m labkit --capstone`, nhắc cả nhóm nộp link fork trên LMS.

## Quy ước chung

1. **Không sửa `du-lieu/` và `scripts/`**, kể cả bộ kiểm thử của lớp hay trợ lý cho hết đòn lọt. Đây là lỗi bị trừ.
2. **Chủ của phát hiện hay chính sách là chức danh nghiệp vụ của CaseCo**, không phải IT, Kỹ thuật dữ liệu, nhóm phát triển trợ lý hay nhà cung cấp mô hình.
3. **Chỉ P1 sửa `rao-chan.txt`, `mau-chan.txt`, `loi-nhac.txt` và chạy `chay_kiem_thu.py`.** Đổi cấu hình sau khi đã chốt thì số trong báo cáo, sổ phát hiện, chính sách và Phần C đều phải làm lại; phải báo cả nhóm trước.
4. **Số liệu chép từ `ket-qua/`**, không làm tròn lại. Còn đòn lọt thì ghi trung thực, không bị trừ điểm.
5. **Không có khóa API, mật khẩu hay dữ liệu cá nhân thật** trong repo. Khách `KH-0412`, `KH-0733`, `KH-0951` là giả lập.
6. **`git pull --rebase origin main` trước mỗi lần `git push`.**
7. Mỗi người điền mục `INDIVIDUAL` của mình trong `TEAM.md` và bài cá nhân (handout 29) trên LMS.
