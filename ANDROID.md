## Yuu Việt Hoá Android 1.1.4 · Bản thử nghiệm

**[Tải APK cập nhật](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.1.4/Yuu-Viet-Hoa-Android-1.1.4.apk)** · [Mã SHA-256](https://github.com/xkihuh/Yuu-Viet-Hoa/blob/main/downloads/SHA256SUMS-Android-1.1.4.txt)

Có thể cài cập nhật trực tiếp lên Yuu 1.1.3. Gói dịch giữ nguyên từ bản 1.1.3. Nếu Yuu đã cài và xác minh đúng gói này, bạn không cần gỡ để cập nhật ứng dụng.

### Nếu Yuu 1.1.3 không thấy thư mục game

1. Mở Silver Palace, kiểm tra game **1.0.1.1**, tải đủ tài nguyên, chọn **English** cho phần chữ rồi thoát hẳn.
2. Cài [Shizuku từ nguồn chính thức](https://shizuku.rikka.app/download/), phiên bản 13 trở lên. Cách này cần ứng dụng Shizuku riêng. Yuu chỉ hỗ trợ chế độ ADB và không yêu cầu root.
3. Trên Android 11 trở lên, kết nối Wi-Fi tin cậy. Mở **Tùy chọn nhà phát triển → Gỡ lỗi không dây** rồi làm theo hướng dẫn ghép đôi trong Shizuku. Bấm **Khởi động** và đợi Shizuku báo đang chạy. Android 8–10 cần máy tính để khởi động qua ADB. [Xem hướng dẫn chính thức](https://shizuku.rikka.app/guide/setup/).
4. Mở Yuu, bấm **Tìm bằng Shizuku → Tiếp tục**. Nếu đồng ý, cấp quyền cho Yuu trong hộp thoại Shizuku. Cách này không cần bật Quản lý tất cả tệp. Nếu đã từ chối, có thể mở mục **Ứng dụng được ủy quyền** trong Shizuku để quản lý quyền.
5. Nếu có nhiều thư mục, chọn đúng Paks của game đang chơi. Bấm **Thử quyền ghi** để tạo, đọc lại và xoá một tệp tạm. Bước này chưa cài bản dịch.
6. Khi đã kiểm tra đúng thư mục và phiên bản game, bấm **Cài Việt hoá → Cài thử**. Mở lại game để kiểm tra. Khi cần gỡ, thoát game, kết nối lại qua Shizuku và bấm **Gỡ Việt hoá**. Gỡ gói trước khi cập nhật game hoặc xoá Yuu.

Shizuku chạy bằng ADB có quyền cao hơn ứng dụng thông thường. Chỉ cấp quyền cho ứng dụng bạn tin tưởng. Không gửi mã ghép đôi cho người khác. Bạn có thể thu hồi quyền của Yuu trong Shizuku và tắt gỡ lỗi sau khi dùng xong. Nếu thiết bị khởi động lại, bạn có thể phải khởi động lại Shizuku.

### Nếu chưa tìm thấy Paks

- Yuu dò thư mục game trong vùng lưu trữ dùng chung của hồ sơ Android hiện tại, gồm các vị trí phổ biến bên dưới `Android/data`, `Android/media` và `Android/obb`. Không cần tự nhập đường dẫn khi dùng Shizuku.
- Android hoặc nhà sản xuất vẫn có thể chặn quyền đọc hoặc ghi. Chỉ thấy OBB, UTOC hay UCAS cũng chưa đủ để cài. Yuu cần nhận diện thư mục Paks phù hợp và một gói Unreal PAK Android v11. Không hỗ trợ bộ nhớ riêng nội bộ của ứng dụng game.
- Bấm **Sao chép báo cáo** sau khi dò hoặc kiểm tra. Báo cáo ghi trạng thái kết nối, quyền và kết quả xử lý, không kèm tên thư mục, đường dẫn hay mã ghép đôi. Yuu không tự gửi báo cáo.
- Nếu không dùng Shizuku, các cách **Tự tìm game**, **Chọn thư mục game** và **Dán đường dẫn** vẫn khả dụng. **Xuất PAK** chỉ tạo tệp để chép thủ công khi trình quản lý tệp sẵn có cho phép. Không ghi đè tệp game.

### Phạm vi và kiểm thử

Yuu thêm tệp `pakchunk9999-YuuVietHoa-Android_99_P.pak` riêng và kiểm tra SHA-256 khi cài hoặc gỡ. Ứng dụng hoạt động ngoại tuyến. Cách dò thông thường hoặc dán đường dẫn có thể xin quyền quản lý tệp dùng chung. Quyền này độc lập với quyền Shizuku.

Gói tham chiếu dùng ba bảng từ PC 1.0.0.17 đã hiệu đính, giữ nguyên tên nhân vật đã nhận diện. Chưa dịch toàn bộ cốt truyện. Đã thử trên dữ liệu và Android mô phỏng. Chưa kiểm chứng kết nối với Shizuku trên điện thoại thật hoặc việc game nạp gói. Game có thể không hiện tiếng Việt hoặc gặp lỗi khi khởi động. Mod không chính thức có thể vi phạm điều khoản và khiến tài khoản bị khoá. Chỉ dùng khi được phép.

Dữ liệu tham chiếu từ SilverPalaceTools Việt hóa 0.2.1. [Shizuku API](https://github.com/RikkaApps/Shizuku-API) 13.1.5 của RikkaW được sử dụng theo giấy phép MIT, kèm trong APK. Yuu là ứng dụng độc lập.

