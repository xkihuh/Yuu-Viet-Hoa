# Yuu Việt Hoá Android 1.2.3

## Android 8 trở lên · Silver Palace Global

**[Tải trực tiếp Yuu Việt Hoá Android 1.2.3 (.apk)](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.2.3/Yuu-Viet-Hoa-Android-1.2.3.apk)**

### Cập nhật ứng dụng

- Yuu tự kiểm tra các bản Android chính thức trên GitHub khi mở. Vào **Cập nhật** và bật **Tự tải bản cập nhật** để tự tải qua Wi-Fi hoặc dữ liệu di động. Tuỳ chọn này mặc định tắt.
- Yuu kiểm tra dung lượng, SHA-256, tên ứng dụng, phiên bản và chứng chỉ ký trước khi mở trình cài Android. Android có thể yêu cầu bạn cho phép cài từ nguồn này và xác nhận cập nhật.
- Cùng chữ ký với Yuu 1.2.2. Nếu đang dùng 1.2.2, chọn **Cập nhật** hoặc tải APK tại đây.

### Ẩn UID

Bật trước khi cài hoặc thoát game và đổi công tắc trong chế độ Google Play qua Shizuku. Khi bật, Yuu dùng gói chữ thay thế đã bỏ hai mẫu chứa số và hai nhãn UID. Tắt để khôi phục gói Android đi kèm. Nếu cài qua thư mục thủ công, hãy gỡ gói rồi cài lại để đổi chế độ.

Gói thay thế có thể khác bản dịch thông thường hoặc không được game nạp. UID do game vẽ riêng vẫn có thể hiển thị. Kiểm tra màn hình trước khi chia sẻ ảnh. Tính năng này không bảo vệ tài khoản khỏi bị khoá.

### Cài bản dịch

Chọn **English** trong game rồi thoát hẳn. Mở Shizuku qua ADB, bấm **Tìm bằng Shizuku** trong Yuu. Nếu đã có gói cũ hãy **Gỡ Việt hoá** sau đó **Cài Việt hoá**. Cập nhật APK không tự thay gói trong game. Nên để trống ít nhất 1 GB. Gói tham chiếu 1.0.0.17 có thể thiếu nội dung mới của game 1.0.1.5.

Đã qua 36 bài kiểm tra xử lý tệp và 9 bài kiểm tra Android mô phỏng. Chưa xác nhận hiển thị UID và cài cập nhật trên điện thoại thật.

[Hướng dẫn](https://github.com/xkihuh/Yuu-Viet-Hoa/blob/main/ANDROID.md) · [SHA-256](https://github.com/xkihuh/Yuu-Viet-Hoa/blob/main/downloads/SHA256SUMS-Android-1.2.3.txt)

### Kết nối và quyền Android

1. Nếu đã cài ViMod, gỡ bản dịch bằng ứng dụng đã cài ViMod trước khi chuyển sang Yuu. Đừng xoá toàn bộ thư mục Content.
2. Cài [Shizuku 13 trở lên](https://shizuku.rikka.app/download/). Trên Android 11 trở lên, ghép đôi và khởi động bằng gỡ lỗi không dây. Android 8–10 cần ADB qua máy tính. [Hướng dẫn Shizuku](https://shizuku.rikka.app/guide/setup/).
3. Khi dùng Shizuku, không cần root hay quyền Quản lý tất cả tệp. Shizuku cấp quyền mạnh. Chỉ cấp quyền cho ứng dụng tin cậy và thu hồi khi không dùng. Gỡ gói trước khi cập nhật game hoặc xoá Yuu.
4. Game Google Play, Yuu và Shizuku cần ở cùng hồ sơ Android. Đường dẫn đích trên hồ sơ chính là `/storage/emulated/0/Android/data/com.elementagames.silverpalace.google/files/UnrealGame/SilverPalace/SilverPalace/Content/Paks`.
5. Nếu máy có sẵn thư mục Paks thông thường, dùng **Chọn cách tìm khác**. Cách này dùng gói dịch Yuu riêng, có thể yêu cầu quyền bộ nhớ và không giải nén các tệp Google Play. Bấm **Sao chép báo cáo** khi cần hỗ trợ.

### Nguồn và giới hạn

Gói truyện riêng chứa ba bảng chương cùng bảng hội thoại có bổ sung 17.754 mã tham chiếu. Dữ liệu từ SilverPalaceTools 1.0.0.17-vi.3 có hiệu đính. Các bảng chương được dựng theo cấu trúc tham chiếu. Chưa kiểm chứng game 1.0.1.5 có đọc các bảng này, cũng chưa dịch đủ mọi nhiệm vụ. Cài thủ công dùng tệp gộp.

Gói Android ASTC thông thường dùng dữ liệu SilverPalaceTools 0.3.5, phiên bản 1.0.0.17-vi.2. Gói Yuu thay thế dùng bảng chữ 1.0.0.17 có hiệu đính từ dữ liệu 0.2.1. [Shizuku API](https://github.com/RikkaApps/Shizuku-API) của RikkaW dùng giấy phép MIT, kèm trong APK. Yuu là ứng dụng cộng đồng độc lập.
