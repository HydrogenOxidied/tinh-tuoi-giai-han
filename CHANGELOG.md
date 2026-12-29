# Changelog

## [v1.1.6] - 2026-12-29
- Bản thử nghiệm kiểm chứng trình tự động cập nhật nền từ `v1.1.5` (giữ nguyên `config.json` và `output/`).

## [v1.1.5] - 2026-12-20

### Bổ sung Tab `5. Tra cứu nhanh` & thay thế nguyên tử `TinhTuoiGiaiHan.exe` khi cập nhật
- **Tab mới `5. Tra cứu nhanh`:** Cho phép nhập nhanh **Năm sinh (Dương lịch)** và chọn **Giới tính** (`Nam`/`Nữ`) để tính tức thì **Tuổi mụ**, **Sao chiếu mệnh** và **Tuổi Âm (Can Chi)** theo năm giải hạn và bảng tra sao đang áp dụng.
- **Tô nền vàng cảnh báo trực quan:** Nếu gặp **sao xấu** (`La hầu`, `Thái bạch`, `Kế đô`, đồng bộ theo bảng tra sao) thì ô Sao tự động hiện **nền vàng**; nếu gặp **tuổi hạn đặc biệt** (`13, 25, 49, 53, 61, 85, 97`) thì ô Tuổi tự động tô **nền vàng + gạch chân**. Hỗ trợ đồng bộ cả giao diện Sáng và Tối.
- **Thay thế nguyên tử `TinhTuoiGiaiHan.exe` & sửa lỗi `DETACHED_PROCESS` trong trình tự cập nhật:** Bỏ cờ `DETACHED_PROCESS` khi gọi `powershell.exe` (nguyên nhân khiến PowerShell thoát sớm `rc=0` trên Windows 11 mà không chạy script cập nhật), đổi tên file `.exe` cũ sang `.old_<ticks>` trước khi chép file mới và **đối chiếu SHA-256** ngay sau khi chép (tự hoàn tác nếu lỗi), bảo toàn tuyệt đối `output/` và `config.json`.

## [v1.1.4] - 2026-12-05

### Sửa triệt để cơ chế tự động cập nhật bản Portable & bảo vệ tuyệt đối thư mục `output/`
- **Cập nhật đầy đủ mọi thư mục/tệp của bản Portable:** Sửa lỗi trình tự đóng ứng dụng trước khi chạy script cập nhật (chỉ khởi chạy script sau khi người dùng bấm OK), sửa cấu hình stdio/môi trường PyInstaller (`--windowed`) khi gọi `powershell.exe`, và đồng bộ đệ quy toàn bộ `TinhTuoiGiaiHan.exe`, `_internal/`, `references/`, `samples/`, `tools/`, `HUONG_DAN.txt`, `check_and_prepare.bat`.
- **Tuyệt đối không ghi đè `output/` và `config.json`:** Cơ chế cập nhật luôn loại trừ hoàn toàn `output/` và `config.json`, đồng thời tự gỡ thuộc tính `ReadOnly` ở các tệp hệ thống khi thay thế để quá trình nâng cấp diễn ra sạch sẽ và tự mở lại đúng phiên bản mới.

## [v1.1.3] - 2026-11-30

### Kế thừa toàn bộ ô trống cột Quan hệ từ dòng trên, cột `Địa chỉ`, sửa lỗi UI gộp dòng/chọn danh sách & bôi vàng cả 2 ô Tuổi/Sao
- **Kế thừa quan hệ cho mọi ô trống từ dòng phía trên:** Bất kỳ ô nào bị để trống ở cột `Quan hệ` (kể cả `C trai`/`C gái`, `C dâu`/`C rể`, `E gái`/`E trai`, `C'gái`/`C'trai`, `Mẹ`, `Bác`, `Dì`, `Dưỡng tử`, `Tín chủ`...) đều tự động lấy nguyên quan hệ từ dòng ngay phía trên và suy luận giới tính tương ứng (vẫn giữ nguyên ô trống gốc trong file `.docx` khi xuất).
- **Mặc định `'Tín chủ'` cho 1–2 dòng đầu mỗi Table (không báo ghi chú):** Nếu 1 hoặc 2 dòng đầu của từng bảng thành viên để trống cột quan hệ, ứng dụng tự động gán `Tín chủ` trên giao diện & `.csv` và không báo ghi chú cần kiểm tra, đồng thời dò `Vợ`/`Chồng` trong toàn bảng kể cả khi có `Bố`/`Mẹ` đứng xen trước.
- **Đọc `Địa chỉ:` & phân nhóm theo từng địa chỉ + Sửa triệt để lỗi UI:** Bổ sung cột `Địa chỉ` trên Tab `1. Xử lý Sớ` và báo cáo `.csv`; tự động phân nhóm tiêu đề theo từng địa chỉ trong file nhiều bảng, đồng thời xóa sạch widget cũ (`QComboBox`) khi chuyển file để không còn lỗi dropdown đè lên dòng tiêu đề `📍 Địa chỉ`.
- **Làm nổi bật mục đang chọn trong `Danh sách`:** Hiển thị tiền tố `▶ `, viền màu nhấn bên trái, chữ đậm và tự động cuộn để file đang xem luôn nổi bật rõ kể cả khi bảng chính đang được focus.
- **Rút gọn hiển thị quan hệ (`Em` → `E`, `Con` → `C`, `Cháu` → `C'`) & nhận diện `Dưỡng tử`, `Bác`, `Dì`:** Chuẩn hóa hiển thị `Em` → `E gái`/`E trai`, `Con` → `C gái`/`C trai`, `Cháu` → `C'gái`/`C'trai`; `Dưỡng tử`/`Dưỡng nữ`, `Bác`, `Dì` được nhận diện với độ tin cậy cao (`needs_review = False`).
- **Xuất Word bôi vàng cả ô `TUỔI` và ô `SAO`:** Khi bật tùy chọn tô màu (được bật mặc định cho cấu hình mới), mọi dòng có sao xấu (`La hầu`, `Thái bạch`, `Kế đô`) hoặc tuổi hạn (`13, 25, 49, 53, 61, 85, 97`) đều được tô nền vàng (`#FFFF00`) cho cả hai ô `TUỔI` và `SAO`, riêng ô `TUỔI` của tuổi hạn giữ thêm gạch chân.

## [v1.1.2] - 2026-11-29

### Cập nhật tự động từ GitHub, Icon mới, Chọn nhiều thư mục, Dark Mode mặc định & Kế thừa phân cấp gia đình
- **Kiểm tra & tự động cập nhật từ GitHub Releases:** Bổ sung nút `Cập nhật` trên thanh tiêu đề cùng cơ chế tự động kiểm tra nền khi mở ứng dụng (có tùy chọn bật/tắt). Hộp thoại cập nhật hiển thị ghi chú phát hành, tiến trình tải, **đối chiếu tự động mã toàn vẹn `SHA256SUMS.txt`**, tự giải nén an toàn (chống Zip Slip) và cập nhật bản Portable trong khi **giữ nguyên hoàn toàn `config.json` và thư mục `output/`**.
- **Biểu tượng ứng dụng mới (Nano Banana):** Tích hợp bộ icon mới cho tệp `TinhTuoiGiaiHan.exe`, cửa sổ chính và thanh taskbar Windows.
- **Chọn nhiều thư mục cùng lúc (`Ctrl` / `Shift`):** Bổ sung hộp thoại chọn đồng thời nhiều thư mục ở cả Tab `1. Xử lý Sớ` và Tab `4. Kiểm tra & Lọc file`, mỗi thư mục được nạp giữ nguyên cấu trúc thư mục đầu ra tương ứng khi xuất hàng loạt.
- **Mặc định Giao diện Tối (Dark Mode):** Ứng dụng mở mặc định ở Giao diện Tối dịu mắt ngay từ lần chạy đầu tiên (đồng bộ bảng màu cho cả hộp thoại chọn nhiều thư mục) và vẫn cho phép chuyển đổi linh hoạt với Giao diện Sáng.
- **Kế thừa trực tiếp tên phân cấp trong gia đình:** Khi gặp các dòng `C trai`, `C’trai`, `Con trai`, `Cháu trai`, `Chắt trai` hoặc `C gái`, `C’gái`, `Con gái`, `Cháu gái`, `Chắt gái` mà các dòng liên tiếp ngay bên dưới để trống cột quan hệ (chỉ ghi tên), ứng dụng tự động lấy nguyên tên phân cấp ở dòng trên áp dụng xuống cho tới khi gặp phân cấp mới (như `C dâu`, `Vợ`, `C rể`...).
- **Hiển thị đầy đủ trên bảng & báo cáo `.csv`:** Cột `Quan hệ` ở Tab `1. Xử lý Sớ` và báo cáo `Bao_cao_ra_soat_<năm>.csv` hiển thị rõ đúng phân cấp kế thừa (kèm tooltip ghi chú ô gốc trong Word để trống), giúp tra đúng bảng sao Nam/Nữ; file Word `.docx` xuất ra vẫn giữ nguyên ô quan hệ trống gốc của mẫu.
- **Nhận diện mở rộng:** Hỗ trợ thêm biến thể dấu chấm hoặc gạch ngang trong cột quan hệ (ví dụ `C.trai`, `C.gái`).
- **Đồng bộ `Bang tra sao.doc` mới nhất:** Cập nhật bảng quy chuẩn và bộ nạp `.doc` (Word COM) để đồng bộ tuổi hạn `97` tô vàng + gạch chân cùng `13, 25, 49, 53, 61, 85` và đọc trực tiếp định dạng tô vàng/gạch chân khi nạp file `.doc`.

## [v1.1.1] - 2026-11-27

### Giữ cấu trúc thư mục Input → Output, duyệt file số `x.x` & hỗ trợ nhiều bảng trong `.docx`
- **Luồng Input Folder → Output Folder giữ nguyên cấu trúc thư mục:** Khi nạp một thư mục (gồm các thư mục con), kết quả `.docx` sau khi điền tuổi/sao được xuất sang thư mục tương ứng (`<output_dir>/<tên_thư_mục>/...`) cùng báo cáo `Bao_cao_ra_soat_<năm>.csv` (bổ sung cột `Thư mục`), có chống đè thư mục gốc và sắp xếp số tự nhiên (`2 < 9 < 9.1 < 9.2 < 10`). Chuyển file hợp lệ từ Tab `4. Kiểm tra & Lọc file` sang Tab `1. Xử lý Sớ` giữ nguyên cấu trúc thư mục nguồn.
- **Duyệt và xử lý các file đánh số phụ dạng `x.x`:** Tự nhận diện mã số dạng `x.x` từ tên file và trường `Bản số:` (ví dụ `9` và `9.1`, `9.2`), cho phép các bản số phụ này cùng được nạp, tính tuổi và gán sao kể cả khi dữ liệu hoặc nội dung giống nhau, trong khi vẫn chặn bản copy trùng đúng mã số.
- **Hỗ trợ file `.docx` có nhiều bảng thành viên:** Tự động duyệt, tính tuổi và điền sao cho toàn bộ các bảng thành viên trong cùng một file mà vẫn giữ nguyên 100% định dạng gốc.
- **Tối ưu hiển thị Tab `1. Xử lý Sớ`:** Danh sách bên trái hiển thị rõ tên thư mục con trên dòng riêng, cân lại độ rộng các cột để cột `Họ tên` và `Ghi chú` hiển thị đầy đủ hơn.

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
