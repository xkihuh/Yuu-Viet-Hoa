## Yuu Việt Hoá cho Android 8.0 trở lên · Bản thử nghiệm 1.1.3

**[Tải APK Android 1.1.3](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.1.3/Yuu-Viet-Hoa-Android-1.1.3.apk)** · [Mã SHA-256](https://github.com/xkihuh/Yuu-Viet-Hoa/blob/main/downloads/SHA256SUMS-Android-1.1.3.txt)

Cài APK cập nhật lên bản 1.1.2. Không cần root hay ứng dụng phụ. Kiểm tra Silver Palace **1.0.1.1**, đặt ngôn ngữ chữ thành **English** rồi thoát hẳn game.

### Nếu chưa biết đường dẫn

1. Mở Yuu và bấm **Tự tìm game**. Đọc thông báo rồi chọn **Cấp quyền** nếu đồng ý. Trên Android 11 trở lên, bật **Quản lý tất cả tệp** cho Yuu trong Cài đặt rồi quay lại. Android 8–10 dùng quyền Bộ nhớ.
2. Yuu tìm các thư mục game thường gặp trên bộ nhớ dùng chung và thẻ nhớ đang gắn, bao gồm các cấu trúc UnrealGame, UE4Game, Content và Saved. Nếu có nhiều thư mục Paks, hãy chọn đúng bản game đang dùng.
3. Nếu muốn kiểm tra trước, bấm **Thử quyền ghi**. Yuu tạo một tệp tạm nhỏ, ghi, đọc lại và xoá. Nếu đã cài gói cũ, bấm **Gỡ Việt hoá** trước khi cập nhật.
4. Bấm **Cài Việt hoá**, đọc cảnh báo và chọn **Cài thử**. Mở lại game để kiểm tra. Nếu có lỗi, đóng game và bấm **Gỡ Việt hoá**. Hãy gỡ gói trước khi cập nhật game hoặc xoá Yuu.

### Khi ứng dụng Tệp thấy game nhưng Yuu không thấy

- **Chọn thư mục game** dùng trình chọn của hệ thống, không yêu cầu quyền toàn bộ tệp. Chọn Paks hoặc thư mục game chứa Paks. Có thể chọn thư mục cha nếu cấu trúc được hỗ trợ.
- **Dán đường dẫn** dùng đường dẫn sao chép từ mục Chi tiết hoặc Thông tin trong trình quản lý tệp, chẳng hạn đường dẫn bắt đầu bằng `/storage/emulated/0/`. Cách này dùng cùng quyền với Tự tìm game.
- Android 11 trở lên hạn chế quyền truy cập thư mục riêng của ứng dụng khác, đặc biệt `Android/data` và `Android/obb`. Trình quản lý tệp của nhà sản xuất có thể có quyền khác Yuu. Bật Quản lý tất cả tệp hoặc nhập đường dẫn không đảm bảo Yuu sẽ truy cập được. [Tài liệu Android](https://developer.android.com/training/data-storage/manage-all-files)
- **Xuất PAK để chép thủ công** chỉ lưu gói ra thư mục bạn chọn. Dùng thư mục trống, giữ nguyên tên `pakchunk9999-YuuVietHoa-Android_99_P.pak`. Chỉ chép nếu trình quản lý tệp sẵn có cho phép ghi vào đúng Paks của Silver Palace Android. Không ghi đè tệp có sẵn. Chỉ xoá đúng tệp đã chép khi cần gỡ. Nếu cả hai ứng dụng đều bị chặn thì phương án này cũng không cài được.
- Khi gặp lỗi, bấm **Sao chép báo cáo** trong Yuu. Báo cáo có phiên bản Android, trạng thái quyền và kết quả kiểm tra, không kèm đường dẫn. Yuu không tự gửi báo cáo.

### Dữ liệu và giới hạn

- Quản lý tất cả tệp là quyền rộng đối với bộ nhớ dùng chung. Yuu dùng quyền này để tìm thư mục game, kiểm tra và quản lý gói Yuu. Có thể thu hồi trong Cài đặt sau khi sử dụng. Khi gỡ gói có thể cần cấp lại. APK hoạt động ngoại tuyến, không yêu cầu quyền Internet.
- Yuu nhận diện PAK Android Unreal v11 và thêm một tệp riêng. Yuu kiểm tra SHA-256 khi cài và gỡ, không ghi đè PAK gốc. Ứng dụng nhận diện cả gói đi kèm bản 1.1.2.
- Gói tham chiếu dùng ba bảng từ bản PC 1.0.0.17, đã đồng bộ 349 mục hiệu đính của Yuu PC 1.1.3. Có 28.342 mục khác tiếng Anh trong 29.408 mục. Giữ nguyên tên nhân vật đã nhận diện. Chưa dịch toàn bộ cốt truyện.
- Đã kiểm thử với thư mục mô phỏng. Chưa xác nhận Silver Palace Android thật nạp được gói. Game có thể thiếu chữ hoặc không khởi động được. Mod không chính thức có thể vi phạm điều khoản và khiến tài khoản bị khoá. Chỉ sử dụng khi được phép.
- Dữ liệu tham chiếu từ SilverPalaceTools Việt hóa 0.2.1 và hình vẽ lại theo ảnh tham khảo. Yuu là ứng dụng độc lập.

