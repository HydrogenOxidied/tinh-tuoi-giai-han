# Tính Tuổi & Tra Sao Giải Hạn (Windows Portable)

Ứng dụng máy tính Windows hỗ trợ **tính tuổi mụ theo chu trình nửa cuối tháng 11**, **tra sao Cửu Diệu (Nam/Nữ)** và **điền tự động vào file đăng ký hộ gia đình `.docx`**, giữ nguyên **100% định dạng gốc** (font, cỡ chữ, căn lề, khung bảng và cột số thứ tự tự động).

> **Lưu ý:** Kho lưu trữ này là **bản phát hành nhị phân công khai (Portable Binary Release)**. Mã nguồn chương trình được giữ kín.

---

## Tải xuống phiên bản mới nhất (`v1.1.0`)

- Tải trực tiếp tại trang phát hành: **https://github.com/HydrogenOxidied/tinh-tuoi-giai-han/releases/latest**
- File cài đặt Portable: `TinhTuoiGiaiHan-v1.1.0-win64-portable.zip` (49.68 MB — chạy trực tiếp, không cần cài Python hay Microsoft Word).

---

## Tính năng chính

| Nhóm tính năng | Mô tả |
| :--- | :--- |
| **Giữ nguyên 100% định dạng Word** | Chỉ điền giá trị vào cột `TUỔI` và `SAO`, không làm lệch khung bảng, font `Times New Roman` hay cột đánh số tự động `TT`; luôn xuất ra file mới, không ghi đè file gốc. |
| **Chu trình nửa cuối tháng 11** | Mặc định từ ngày **15/11** hằng năm (chỉnh được trong app hoặc khóa năm thủ công), tự động chuyển năm giải hạn sang năm mới (ví dụ cuối tháng 11/2026 tự động tính cho năm **2027 — Đinh Mùi**). |
| **Tra sao Cửu Diệu & Tuổi hạn** | Phân biệt sao Nam/Nữ theo bảng chuẩn, nhận diện giới tính tự động theo quan hệ/chủ hộ và cho phép đổi nhanh bằng dropdown ngay trên bảng; tùy chọn bật/tắt tô vàng sao xấu (`La hầu`, `Thái bạch`, `Kế đô`) và đánh dấu tuổi hạn (`13, 25, 49, 53, 61, 85, 97`). |
| **Xử lý đơn lẻ & hàng loạt** | Hỗ trợ kéo-thả 1 file `.docx` hoặc cả thư mục nhiều hộ gia đình (tự bỏ qua file khóa tạm `~$*.docx`), có tìm kiếm/lọc hộ gia đình ở danh sách bên trái và xuất kèm báo cáo `.csv` rà soát tiếng Việt trên Excel. |
| **Kiểm tra trùng lặp, sai mẫu & lọc định dạng (`v1.1.0`)** | Tab **`4. Kiểm tra & Lọc file`** kiểm tra 3 mức trùng lặp (đường dẫn, SHA-256 nội dung, trùng hộ gia đình), kiểm tra cấu trúc cột theo file mẫu `.docx`, tách riêng tệp sai định dạng (`.doc`, `.pdf`, ...) hoặc khóa tạm `~$*`, lọc tự động trước khi nạp vào Tab `1. Xử lý Sớ` và hỗ trợ xuất báo cáo kiểm tra `.csv` (`utf-8-sig`). |
| **Quản lý bảng tham chiếu** | Tích hợp sẵn bảng tính tuổi 100 năm và bảng tra sao; cho phép cập nhật/xuất file `Bang tinh tuoi to_<Năm>.docx` mới giữ nguyên mẫu gốc. |
| **Giao diện Sáng / Tối** | Hỗ trợ chuyển nhanh giữa **Giao diện Sáng** và **Giao diện Tối**, tự động lưu cấu hình `config.json` ngay trong thư mục Portable. |

---

## Hướng dẫn sử dụng nhanh (3 bước)

1. **Giải nén** file `TinhTuoiGiaiHan-v1.1.0-win64-portable.zip` ra thư mục bất kỳ (ví dụ `D:\TinhTuoiGiaiHan-Portable` hoặc Desktop).
2. **Chạy ứng dụng:** Nháy đúp `TinhTuoiGiaiHan.exe`.
3. **Nếu Windows cảnh báo file tải từ Internet hoặc thiếu thư viện C++ Runtime:**
   - Nháy đúp file **`check_and_prepare.bat`** đi kèm trong thư mục để tự động gỡ chặn (`Unblock-File`), kiểm tra/cài đặt Microsoft VC++ Redistributable (x64) nếu thiếu và kiểm tra khởi chạy `--self-test`.

---

## Kiểm tra toàn vẹn file tải về (`SHA256SUMS.txt`)

Mở PowerShell tại thư mục chứa file `.zip` đã tải và chạy:

```powershell
Get-FileHash .\TinhTuoiGiaiHan-v1.1.0-win64-portable.zip -Algorithm SHA256
```

Đối chiếu kết quả với nội dung tệp `SHA256SUMS.txt` đính kèm trong bản phát hành `v1.1.0`:

```text
b28a797404a21593770d59e5d5e45b872569288dee3b4cabfdfe077c6eb9796e  TinhTuoiGiaiHan-v1.1.0-win64-portable.zip
```

---

## Yêu cầu hệ thống

- Hệ điều hành: **Windows 10 (1903 trở lên)** hoặc **Windows 11 (64-bit / x64)**.
- Không cần cài đặt Python, thư viện phụ trợ hay Microsoft Word.
