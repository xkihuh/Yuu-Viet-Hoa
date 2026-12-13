# Yuu Việt Hoá

Ứng dụng cài và gỡ bản Việt hoá giao diện Silver Palace cho Android và Windows x64. Bạn có thể cài và gỡ gói ngoại tuyến. Bản Windows kiểm tra cập nhật qua GitHub khi mở.

## Android 8.0 trở lên

**[Tải APK Android 1.1.4](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.1.4/Yuu-Viet-Hoa-Android-1.1.4.apk)** · [Hướng dẫn](ANDROID.md) · [Bản phát hành Android](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/android-v1.1.4)

**Nếu không mở được thư mục game**, bạn có thể dùng **Tìm bằng Shizuku**. Cài [Shizuku bản 13 trở lên](https://shizuku.rikka.app/download/), khởi động bằng gỡ lỗi không dây trên Android 11 trở lên hoặc ADB trên máy tính, rồi cấp quyền cho Yuu khi được hỏi. Không yêu cầu root. Hãy đọc [hướng dẫn và giới hạn](ANDROID.md) trước khi cấp quyền.

Khi tìm thấy Paks, bấm **Thử quyền ghi** rồi **Cài Việt hoá**. Các cách tìm game thông thường vẫn hoạt động khi không cài Shizuku. Android vẫn có thể chặn dữ liệu game. Chưa xác nhận trên điện thoại chạy Silver Palace thật. Bản này dùng cùng gói dịch với Yuu Android 1.1.3.

<img src="giao-dien-android.png" alt="Màn hình chọn thư mục trên Android 15 mô phỏng" width="310">

## Windows 10/11 x64 · Silver Palace 1.0.1.1

Chọn một trong hai tệp EXE.

- [Chạy trực tiếp](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.2.0/Yuu-Viet-Hoa-1.2.0.exe)
- [Bộ cài có lối tắt](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.2.0/Yuu-Viet-Hoa-Setup-1.2.0.exe)

![Giao diện Yuu Việt Hoá 1.2.0 với thư mục game mô phỏng](giao-dien.png)

### Cách dùng

Chọn **English** cho phần chữ rồi thoát game. Mở Yuu để tự tìm thư mục. Nếu chưa tìm thấy, kéo thư mục game vào cửa sổ hoặc bấm **Chọn Thư Mục**. Bấm **Kiểm Tra** để xem kết quả ngay trên giao diện. Chỉ khi bấm **In Log Lỗi**, Yuu mới lưu báo cáo JSON.

**Ẩn UID** thay trực tiếp hai mẫu chứa số và hai nhãn UID trong gói chữ. Bật trước khi bấm **Cài Việt hoá** hoặc đổi công tắc khi đã cài gói tương thích. Đóng game trước khi đổi. Tắt để khôi phục. Nếu Yuu báo gói cũ, gỡ gói bằng Yuu rồi cài lại.

**Cập nhật** nằm trên thanh trên cùng. Yuu kiểm tra GitHub mỗi lần mở, chỉ tự cài khi bạn bật tuỳ chọn này. Trước khi chạy bản mới, Yuu đối chiếu dung lượng và SHA-256 với GitHub.

### Giới hạn

- Đã kiểm tra bộ cài và khởi động ứng dụng trên Windows qua GitHub Actions. Đã kiểm tra thao tác với PAK mô phỏng trong Wine. Chưa xác minh HUD trong game thật. UID được game vẽ riêng vẫn có thể hiện. Kiểm tra màn hình và ảnh chụp trước khi chia sẻ.
- Khi không đọc được các chỉ mục PAK do mã hoá, Yuu hỏi trước khi dùng gói 1.0.0.17. Gói có thể thiếu chữ, sai nội dung hoặc không được game nạp. Nếu gặp lỗi, đóng game và bấm **Gỡ Việt hoá**.
- EXE chưa ký số. Yuu là ứng dụng cộng đồng. Dùng mod có thể khiến tài khoản bị khoá, kể cả khi đã ẩn UID.

### Thư mục và quyền ghi

Bộ cài ưu tiên thư mục đã cài trước đó, sau đó là `D:\Sliver VietHoa` hoặc thư mục ứng dụng người dùng khi không có ổ D. Nếu Windows chặn thao tác với gói đi kèm trong thư mục mặc định dưới `C:\Program Files\SilverPalaceLauncherGlobal`, Yuu có thể hỏi quyền qua UAC. Chỉ cấp quyền khi bạn tin cậy EXE.

Bấm **In Log Lỗi** ngay sau thao tác cần hỗ trợ. Tệp JSON được lưu cạnh ứng dụng, nếu không ghi được sẽ thử Desktop rồi thư mục dữ liệu Yuu. Xem vị trí ở cuối cửa sổ.

### Bản dịch

Yuu giữ các hiệu đính điều khiển, 105 mô tả kỹ năng và tên nhân vật đã nhận diện của bản PC 1.1.3. Với bảng đọc được, Yuu chỉ đổi các mục khớp cả mã và câu tiếng Anh. Gói 1.0.0.17 có 29.408 mục, trong đó 28.342 mục đã đổi. Bản dịch chưa bao gồm toàn bộ cốt truyện.

Dữ liệu tham chiếu từ SilverPalaceTools Việt hóa 0.2.1. Nhấn **F1** trong ứng dụng để xem hướng dẫn và giấy phép.

[Mã SHA-256](downloads/SHA256SUMS-1.2.0.txt) · [Hướng dẫn đầy đủ](Yuu-Huong-Dan.txt) · [Nguồn và giấy phép](Yuu-Giay-Phep.txt)
