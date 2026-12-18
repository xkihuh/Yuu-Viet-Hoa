# Yuu Việt Hoá

Công cụ cộng đồng cho Silver Palace Global trên Windows và Android. Yuu PC 1.3.8 tự sao lưu rồi thay các gói English khớp sau khi bạn xác nhận. **Chưa xác nhận hiển thị trên game thật 1.0.1.13.** Bản 1.3.8 được phát hành riêng để kiểm tra, không đẩy tự động đến người dùng bản ổn định.

**[Tải EXE chạy ngay 1.3.8](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.3.8/Yuu-Viet-Hoa-1.3.8.exe)** · [Bộ cài Windows 1.3.8](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.3.8/Yuu-Viet-Hoa-Setup-1.3.8.exe) · [Ghi chú phát hành](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.3.8) · [Đối chiếu bản dịch](DOI-CHIEU-PC.md)

## Android 8 trở lên · Silver Palace Global 1.0.1.5

**[Tải APK Android 1.2.3](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.2.3/Yuu-Viet-Hoa-Android-1.2.3.apk)** · [Hướng dẫn](ANDROID.md) · [Bản phát hành Android](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/android-v1.2.3)

Chọn **English** trong game, tải đủ tài nguyên rồi thoát hẳn. Với bản Google Play, khởi động [Shizuku 13 trở lên](https://shizuku.rikka.app/download/) qua ADB. Trong Yuu, chọn **Tìm bằng Shizuku** rồi **Gỡ Việt hoá** nếu đang dùng gói cũ. Chọn **Cài Việt hoá** để cài gói mới. Yuu có thể chuẩn bị 10 tệp từ dữ liệu game trên máy khi chưa có thư mục Paks.

- **Cập nhật** tự kiểm tra GitHub khi mở. Bật **Tự tải bản cập nhật** nếu muốn. Android sẽ yêu cầu bạn xác nhận khi cài.
- **Ẩn UID** dùng gói chữ thay thế. Nếu game không nhận, tắt lại để khôi phục gói thường. UID do game vẽ riêng vẫn có thể hiện. Chưa kiểm chứng trên điện thoại chạy game thật.

<img src="giao-dien-android.png" alt="Yuu Android 1.2.3 trên Android 15 mô phỏng" width="310">

## Windows x64 · Yuu 1.3.8

Chỉ cần tải một trong hai tệp EXE. Dùng bản chạy ngay nếu bạn đã có Yuu hoặc muốn mở trực tiếp. Bản Setup giúp cài ứng dụng và tạo lối tắt. Không cần bản cũ, SilverPalaceTools hay DLL nạp ngoài. Thao tác thay gói có thể bị game từ chối, bị launcher hoàn tác hoặc dẫn tới khoá tài khoản.

![Màn hình Yuu PC 1.3.8 trên máy mô phỏng](giao-dien.png)

1. Gỡ bản dịch cũ nếu còn bằng đúng công cụ đã dùng. Chọn **English** trong game, tải đủ tài nguyên, thoát game và launcher.
2. Mở Yuu. Kiểm tra đường dẫn rồi bấm **Kiểm Tra**. Ứng dụng so sánh tên, thư mục và SHA-256 của từng gói. Số phiên bản game khác vẫn có thể cài phần khớp. Chọn **Chi tiết gói** để xem phạm vi.
3. Bấm **Cài Việt hoá**. Đọc số gói đã sao lưu và xác nhận nếu đồng ý. Chọn **Không** để huỷ trước khi thay tệp.
4. Mở game, kiểm tra phần Cài đặt và hội thoại. Nếu còn tiếng Anh, bấm **Kiểm Tra** để xem gói có bị tải lại. Nút **In Log Lỗi** xuất báo cáo khi cần.
5. Trước khi cập nhật game, đổi phiên bản Yuu hoặc gỡ ứng dụng, đóng game và chọn **Gỡ Việt hoá**. Hãy giữ thư mục sao lưu trong `%LOCALAPPDATA%\YuuVietHoa`. Dùng chức năng sửa tệp của launcher nếu không thể phục hồi hoặc game báo lỗi.

![Các gói đã đối chiếu trước khi cài](kiem-tra-pc.png)

Gói chính gồm bốn bảng. Nếu gói này thay đổi, Yuu giữ nguyên giao diện. Tối đa 11 gói chương có thể được chọn riêng. **Ẩn mẫu UID** thay sáu mẫu chữ nếu gói chính khớp. UID do game tự hiển thị có thể vẫn còn.

![Chi tiết 15 bảng khi cả 12 gói đều khớp](chi-tiet-goi.png)

**Đã xác minh trên đĩa** chỉ cho biết Yuu đọc lại được tệp vừa ghi. Chưa xác nhận game đã nạp các bảng này. Bộ tham chiếu dựa trên Global 1.0.1.11 đã hiệu đính. Nội dung mới có thể vẫn bằng tiếng Anh.

![Sau khi cài trong thư mục mô phỏng](doi-chieu-pc.png)

[Hướng dẫn khôi phục](Yuu-Huong-Dan.txt) · [SHA-256](downloads/SHA256SUMS-1.3.8.txt) · [Bản 1.3.7 dùng công cụ ngoài](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.3.7) · [Bản 1.3.6 dùng gói rời](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.3.6) · [Nguồn và giấy phép](Yuu-Giay-Phep.txt)
