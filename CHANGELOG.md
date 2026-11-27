# Changelog

## [v1.0.0] - 2026-11-27

### Phát hành lần đầu (Windows x64 Portable)
- **Xử lý bản đăng ký `.docx` giữ nguyên 100% định dạng gốc:** Hỗ trợ nạp 1 file lẻ hoặc cả thư mục nhiều hộ gia đình; xuất file mới kèm báo cáo rà soát `.csv` (`utf-8-sig`).
- **Tự động tính tuổi & chu trình nửa cuối tháng 11:** Tự chuyển năm giải hạn theo mốc cấu hình (mặc định `15/11` hằng năm), đối chiếu Can Chi cột Âm lịch và hỗ trợ xuất `Bang tinh tuoi to_<Năm>.docx` mới giữ nguyên mẫu.
- **Tra sao Cửu Diệu & Suy luận giới tính thông minh:** Nhận diện Nam/Nữ theo quan hệ, chủ hộ và tên gọi; chỉnh nhanh giới tính trực tiếp trên bảng; tùy chọn bật/tắt tô màu sao xấu và tuổi hạn đặc biệt (`13, 25, 49, 53, 61, 85, 97`) khi xuất Word.
- **Giao diện Desktop hoàn chỉnh (Sáng / Tối):** Kéo-thả file trực tiếp, bảng tra cứu 100 năm có tìm kiếm nhanh, hiển thị bảng tra sao trực quan, lưu bền vững cấu hình ngay trong thư mục Portable (`config.json`).
- **Bộ đóng gói Portable độc lập:** Kèm `check_and_prepare.bat` hỗ trợ gỡ chặn file tải từ Internet (`Unblock-File`), kiểm tra VC++ x64 và chạy `--self-test`.
