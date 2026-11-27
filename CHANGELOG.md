# Changelog

## [v1.1.0] - 2026-11-27

### Kiểm tra trùng lặp, kiểm tra mẫu & lọc định dạng file
- **Phát hiện trùng lặp 3 mức:** Phát hiện tệp trùng đường dẫn, tệp giống hệt nội dung dù khác tên/thư mục (đối chiếu SHA-256), và tệp khác nhau nhưng cùng hộ gia đình (so khớp cả trong đợt quét lẫn các hộ đang mở ở Tab xử lý).
- **Kiểm tra cấu trúc theo file mẫu `.docx`:** Tự động đọc và đối chiếu bảng thành viên cùng các cột bắt buộc trước khi xử lý; phân loại rõ tệp hợp lệ, cảnh báo trùng hộ và tệp không đúng mẫu hoặc lỗi đọc file.
- **Lọc định dạng & quét thư mục con:** Phân tách riêng tệp `.docx` chuẩn với tệp sai định dạng (`.doc`, `.pdf`, ảnh, v.v.) và tệp khóa tạm Word (`~$*`), hỗ trợ quét thư mục đệ quy.
- **Tab mới `4. Kiểm tra & Lọc file`:** Hiển thị bảng tổng hợp trạng thái từng tệp, hỗ trợ lọc kết quả, chuyển nhanh các tệp hợp lệ sang Tab `1. Xử lý Sớ` và xuất báo cáo kiểm tra `.csv` (`utf-8-sig`).
- **Tích hợp trực tiếp vào Tab `1. Xử lý Sớ`:** Tự động lọc tệp hợp lệ khi nạp file/thư mục/kéo-thả, hiển thị huy hiệu cảnh báo khi có tệp trùng hoặc sai mẫu (bấm để xem chi tiết ở Tab 4), kèm ô lọc/tìm kiếm hộ gia đình ở thanh bên trái.

## [v1.0.0] - 2026-11-27

### Phát hành lần đầu (Windows x64 Portable)
- **Xử lý bản đăng ký `.docx` giữ nguyên 100% định dạng gốc:** Hỗ trợ nạp 1 file lẻ hoặc cả thư mục nhiều hộ gia đình; xuất file mới kèm báo cáo rà soát `.csv` (`utf-8-sig`).
- **Tự động tính tuổi & chu trình nửa cuối tháng 11:** Tự chuyển năm giải hạn theo mốc cấu hình (mặc định `15/11` hằng năm), đối chiếu Can Chi cột Âm lịch và hỗ trợ xuất `Bang tinh tuoi to_<Năm>.docx` mới giữ nguyên mẫu.
- **Tra sao Cửu Diệu & Suy luận giới tính thông minh:** Nhận diện Nam/Nữ theo quan hệ, chủ hộ và tên gọi; chỉnh nhanh giới tính trực tiếp trên bảng; tùy chọn bật/tắt tô màu sao xấu và tuổi hạn đặc biệt (`13, 25, 49, 53, 61, 85, 97`) khi xuất Word.
- **Giao diện Desktop hoàn chỉnh (Sáng / Tối):** Kéo-thả file trực tiếp, bảng tra cứu 100 năm có tìm kiếm nhanh, hiển thị bảng tra sao trực quan, lưu bền vững cấu hình ngay trong thư mục Portable (`config.json`).
- **Bộ đóng gói Portable độc lập:** Kèm `check_and_prepare.bat` hỗ trợ gỡ chặn file tải từ Internet (`Unblock-File`), kiểm tra VC++ x64 và chạy `--self-test`.
