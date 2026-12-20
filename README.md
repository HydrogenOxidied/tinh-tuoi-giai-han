# Tính Tuổi & Tra Sao Giải Hạn (Windows Portable)

Ứng dụng máy tính Windows hỗ trợ **tính tuổi mụ theo chu trình nửa cuối tháng 11**, **tra sao Cửu Diệu (Nam/Nữ)** và **điền tự động vào file đăng ký hộ gia đình `.docx`**, giữ nguyên **100% định dạng gốc** (font, cỡ chữ, căn lề, khung bảng và cột số thứ tự tự động).

> **Lưu ý:** Kho lưu trữ này là **bản phát hành nhị phân công khai (Portable Binary Release)**. Mã nguồn chương trình được giữ kín.

---

## Tải xuống phiên bản mới nhất (`v1.1.5`)

- Tải trực tiếp tại trang phát hành: **https://github.com/HydrogenOxidied/tinh-tuoi-giai-han/releases/latest**
- File cài đặt Portable: `TinhTuoiGiaiHan-v1.1.5-win64-portable.zip` (50.18 MB — chạy trực tiếp, không cần cài Python hay Microsoft Word).

---

## Tính năng chính

| Nhóm tính năng | Mô tả |
| :--- | :--- |
| **Giữ nguyên 100% định dạng Word** | Chỉ điền giá trị vào cột `TUỔI` và `SAO`, không làm lệch khung bảng, font `Times New Roman` hay cột đánh số tự động `TT`; luôn xuất ra file mới, không ghi đè file gốc. |
| **Chu trình nửa cuối tháng 11** | Mặc định từ ngày **15/11** hằng năm (chỉnh được trong app hoặc khóa năm thủ công), tự động chuyển năm giải hạn sang năm mới (ví dụ cuối tháng 11/2026 tự động tính cho năm **2027 — Đinh Mùi**). |
| **Tra sao Cửu Diệu & Tuổi hạn (`v1.1.3`)** | Phân biệt sao Nam/Nữ theo bảng chuẩn; 1–2 dòng đầu mỗi bảng thành viên để trống tự mặc định **`Tín chủ`** (không báo ghi chú cần kiểm tra, đồng thời dò `Vợ`/`Chồng` trong toàn bảng); nhận diện **`Dưỡng tử` / `Dưỡng nữ` / `Bác` / `Dì`** không báo cần kiểm tra; rút gọn hiển thị **`Em` → `E` (`E gái`/`E trai`), `Con` → `C` (`C gái`/`C trai`), `Cháu` → `C'` (`C'gái`/`C'trai`)**; **mọi ô trống ở cột `Quan hệ` tự động lấy quan hệ ở dòng ngay phía trên** (áp dụng liên tiếp qua nhiều dòng); đọc cột **`Địa chỉ`** và tự phân nhóm thành viên theo từng địa chỉ (sửa triệt để lỗi widget đè lên dòng tiêu đề địa chỉ khi chuyển file); và khi xuất `.docx` sẽ **bôi vàng cả 2 ô `TUỔI` và `SAO`** (kèm gạch chân ô `TUỔI` với các tuổi hạn `13, 25, 49, 53, 61, 85, 97`), bật mặc định ngay từ cấu hình đầu. |
| **Xử lý đơn lẻ & hàng loạt (`v1.1.1` / `v1.1.3`)** | Hỗ trợ kéo-thả 1 file `.docx`, **chọn nhiều thư mục cùng lúc** (giữ `Ctrl`/`Shift`) hoặc quét cả thư mục con (sắp xếp số tự nhiên, bỏ qua `~$*`); **làm nổi bật rõ file đang chọn hiện thời (`▶ ` + viền nhấn trái)** trong `Danh sách`; khi nạp từ thư mục, **kết quả xuất giữ nguyên cấu trúc từng thư mục tương ứng**, kèm cột `Thư mục` và `Địa chỉ` trong báo cáo `.csv` (`utf-8-sig`) và hỗ trợ đủ mọi bảng thành viên trong file `.docx` có nhiều nhánh. |
| **Kiểm tra trùng lặp, sai mẫu & lọc định dạng (`v1.1.0` / `v1.1.1` / `v1.1.2`)** | Tab **`4. Kiểm tra & Lọc file`** kiểm tra 3 mức trùng lặp (đường dẫn, SHA-256 nội dung, trùng hộ gia đình), **hỗ trợ chọn nhiều thư mục để kiểm tra cùng lúc**, **cho phép các file đánh số phụ dạng `x.x` (ví dụ `9` và `9.1`, `9.2`) cùng được tính tuổi & sao kể cả khi giống dữ liệu**, kiểm tra cấu trúc cột theo file mẫu `.docx`, lọc riêng tệp sai định dạng (`.doc`, `.pdf`, ...) và truyền nguyên cấu trúc thư mục khi nạp sang Tab `1. Xử lý Sớ`. |
| **Quản lý bảng tham chiếu** | Tích hợp sẵn bảng tính tuổi 100 năm và bảng tra sao; cho phép cập nhật/xuất file `Bang tinh tuoi to_<Năm>.docx` mới giữ nguyên mẫu gốc. |
| **Tra cứu nhanh theo năm sinh (`v1.1.5`)** | Tab **`5. Tra cứu nhanh`** cho phép nhập nhanh năm sinh dương lịch và chọn giới tính (`Nam`/`Nữ`) để xem ngay **Tuổi mụ**, **Sao chiếu mệnh** và **Tuổi Âm (Can Chi)**; tự động tô **nền vàng** nếu là sao xấu (`La hầu`, `Thái bạch`, `Kế đô`) hoặc tuổi hạn đặc biệt (kèm gạch chân). |
| **Giao diện Tối mặc định (Sáng / Tối) & Icon mới** | Khởi động mặc định ở **Giao diện Tối**, hỗ trợ chuyển nhanh qua lại với **Giao diện Sáng** (đồng bộ cả hộp thoại chọn nhiều thư mục), bổ sung biểu tượng ứng dụng mới cho cửa sổ, thanh tác vụ Windows và tệp `.exe`, tự động lưu cấu hình `config.json` ngay trong thư mục Portable. |
| **Kiểm tra & cập nhật tự động từ GitHub (`v1.1.4`)** | Tự kiểm tra nền khi mở app (có thể bật/tắt) hoặc bấm nút **`Cập nhật`** trên thanh tiêu đề để xem ghi chú phát hành, tải gói Portable mới, đối chiếu toàn vẹn `SHA256SUMS.txt` và đồng bộ đầy đủ các thư mục/tệp hệ thống của bản Portable trong khi **tuyệt đối giữ nguyên `config.json` cùng toàn bộ thư mục `output/`**. |

---

## Hướng dẫn sử dụng nhanh (3 bước)

1. **Giải nén** file `TinhTuoiGiaiHan-v1.1.5-win64-portable.zip` ra thư mục bất kỳ (ví dụ `D:\TinhTuoiGiaiHan-Portable` hoặc Desktop).
2. **Chạy ứng dụng:** Nháy đúp `TinhTuoiGiaiHan.exe`.
3. **Nếu Windows cảnh báo file tải từ Internet hoặc thiếu thư viện C++ Runtime:**
   - Nháy đúp file **`check_and_prepare.bat`** đi kèm trong thư mục để tự động gỡ chặn (`Unblock-File`), kiểm tra/cài đặt Microsoft VC++ Redistributable (x64) nếu thiếu và kiểm tra khởi chạy `--self-test`.

---

## Kiểm tra toàn vẹn file tải về (`SHA256SUMS.txt`)

Mở PowerShell tại thư mục chứa file `.zip` đã tải và chạy:

```powershell
Get-FileHash .\TinhTuoiGiaiHan-v1.1.5-win64-portable.zip -Algorithm SHA256
```

Đối chiếu kết quả với nội dung tệp `SHA256SUMS.txt` đính kèm trong bản phát hành `v1.1.5`:

```text
5135e1e982587d2455fcd4fe5c28b7edb0f04c0abf6f0f3cfafb1cd7bf0aad0a  TinhTuoiGiaiHan-v1.1.5-win64-portable.zip
```

---

## Yêu cầu hệ thống

- Hệ điều hành: **Windows 10 (1903 trở lên)** hoặc **Windows 11 (64-bit / x64)**.
- Không cần cài đặt Python, thư viện phụ trợ hay Microsoft Word.
