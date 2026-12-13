# Yuu Việt Hoá

Ứng dụng cài và gỡ bản Việt hoá giao diện Silver Palace cho Android và Windows x64. Yuu hoạt động ngoại tuyến và thêm một tệp PAK riêng vào thư mục game.

## Android 8.0 trở lên

**[Tải APK Android 1.1.4](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.1.4/Yuu-Viet-Hoa-Android-1.1.4.apk)** · [Hướng dẫn](ANDROID.md) · [Bản phát hành Android](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/android-v1.1.4)

**Nếu không mở được thư mục game**, bạn có thể dùng **Tìm bằng Shizuku**. Cài [Shizuku bản 13 trở lên](https://shizuku.rikka.app/download/), khởi động bằng gỡ lỗi không dây trên Android 11 trở lên hoặc ADB trên máy tính, rồi cấp quyền cho Yuu khi được hỏi. Không yêu cầu root. Hãy đọc [hướng dẫn và giới hạn](ANDROID.md) trước khi cấp quyền.

Khi tìm thấy Paks, bấm **Thử quyền ghi** rồi **Cài Việt hoá**. Các cách tìm game thông thường vẫn hoạt động khi không cài Shizuku. Android vẫn có thể chặn dữ liệu game. Chưa xác nhận trên điện thoại chạy Silver Palace thật. Bản này dùng cùng gói dịch với Yuu Android 1.1.3.

<img src="giao-dien-android.png" alt="Màn hình chọn thư mục trên Android 15 mô phỏng" width="310">

## Windows 10/11 x64

**[Tải Yuu 1.1.3 để chạy ngay (.exe)](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.1.3/Yuu-Viet-Hoa-1.1.3.exe)** · [Tải bộ cài (.exe)](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.1.3/Yuu-Viet-Hoa-Setup-1.1.3.exe) · [Bản phát hành](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.1.3)

> **Bản thử nghiệm cho game 1.0.1.1.** Khi mọi chỉ mục PAK đều mã hoá, Yuu sẽ hỏi trước khi cài thử gói 1.0.0.17. Chưa xác nhận game 1.0.1.1 nạp được gói này. Các mục mới hoặc đã thay đổi có thể bị thiếu hoặc hiển thị sai.

![Giao diện của Yuu Việt Hoá 1.1.3 trên thư mục game mô phỏng](giao-dien.png)

## Thay đổi trong bản PC 1.1.3

Đã hiệu đính 349 mục so với 1.1.2, gồm 105 mô tả kỹ năng của 21 nhân vật. Trong **Cách điều khiển**, hai mục **Chạy nhanh (nhân vật)** và **Tăng tốc (thú cưỡi)** cho phép chọn cách dùng nút.

| Tùy chọn | Cách dùng |
| --- | --- |
| Nhấn giữ | Thả nút để ngừng chạy nhanh hoặc tăng tốc. |
| Giữ rồi thả | Giữ nút đủ lâu rồi thả ra để tiếp tục chạy nhanh hoặc tăng tốc. |
| Nhấn để bật/tắt | Nhấn một lần để bật, nhấn lần nữa để tắt. |

## Cài và gỡ

1. Tắt Yuu cũ. Trong game, đặt ngôn ngữ chữ thành **English** rồi thoát hẳn.
2. Mở **Yuu-Viet-Hoa-1.1.3.exe**. Nếu thấy **Gỡ Việt hoá**, bấm để gỡ gói cũ trước. Chỉ tải EXE mới sẽ chưa đổi chữ trong game. Bấm **Cài Việt hoá** để cài. Có thể chọn **Không** khi Yuu hỏi dùng gói cũ.
3. Nếu Windows yêu cầu quyền quản trị, hãy kiểm tra đúng EXE vừa tải và chỉ chọn **Có** nếu bạn tin cậy tệp.
4. Mở game từ trình khởi chạy và kiểm tra chữ. Nếu game không vào được hoặc chữ hiển thị sai, đóng game rồi bấm **Gỡ Việt hoá** trong Yuu.

Chỉ tải một EXE. Bộ cài tuỳ chọn tạo lối tắt và mặc định đặt ứng dụng ở `D:\Sliver VietHoa`. Nhấn **F1** để mở hướng dẫn ngay trong Yuu.

## Sửa lỗi Windows từ chối ghi tệp

Bản 1.1.3 chạy với quyền thông thường. Khi Windows chặn ghi hoặc gỡ gói đi kèm trong thư mục mặc định dưới `C:\Program Files\SilverPalaceLauncherGlobal`, Yuu xin quyền qua hộp thoại UAC cho riêng thao tác đó. Yuu không thay đổi quyền thư mục. Nếu không lưu được biên nhận, Yuu vẫn nhận diện gói đi kèm bằng tên và SHA-256.

Bấm **Xem báo cáo** sau khi cài. Với gói đi kèm, tệp `Yuu-1.1.3-install-Kiem-tra-*.json` ghi bước xử lý, mã lỗi hệ thống ban đầu và kết quả xin quyền. Bản thử nghiệm đã qua kiểm tra với lỗi quyền ghi mô phỏng trong Wine. Chưa kiểm chứng trên Windows thật.

## Phạm vi bản dịch và kiểm thử

- Khi đọc được dữ liệu game, Yuu chỉ dịch các mục trùng mã và câu tiếng Anh. Những câu mới hoặc đã thay đổi vẫn là tiếng Anh.
- Gói đi kèm dùng dữ liệu 1.0.0.17, gồm 29.408 mục, trong đó 28.342 mục đã đổi. Các tên nhân vật đã nhận diện giữ theo nguyên bản. Bản dịch chưa bao gồm toàn bộ cốt truyện.
- Đã kiểm thử tệp EXE trong Wine với 3 PAK mô phỏng có cờ mã hoá chỉ mục. Đã thử gỡ gói 1.1.2 trước khi cài 1.1.3. Khi cài, công cụ đọc PAK độc lập trích xuất được đủ ba bảng ngôn ngữ. Sau khi gỡ, mã SHA-256 của các PAK gốc không đổi.
- **Đã kiểm tra tệp** trong giao diện là kết quả kiểm tra tệp trên ổ đĩa. Yuu không theo dõi game để xác nhận hiển thị chữ.

Các EXE chưa ký số. Mod không chính thức có thể vi phạm điều khoản và khiến tài khoản bị khoá. Chỉ sử dụng khi được phép. Dữ liệu tham chiếu từ SilverPalaceTools Việt hóa 0.2.1. Yuu là ứng dụng độc lập.

[Mã SHA-256](downloads/SHA256SUMS-1.1.3.txt) · [Hướng dẫn đầy đủ](Yuu-Huong-Dan.txt) · [Nguồn và giấy phép](Yuu-Giay-Phep.txt)
