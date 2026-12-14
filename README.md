# Yuu Việt Hoá

Ứng dụng cài và gỡ bản Việt hoá giao diện và lời thoại Silver Palace cho Android và Windows x64. Bạn có thể cài và gỡ gói ngoại tuyến. Cả hai bản kiểm tra cập nhật qua GitHub khi mở.

**PC 1.2.4** có thể cài thẳng hoặc cập nhật gói cũ. [Tải bản Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.2.4). UID trong khi chơi có thể vẫn hiện, kể cả khi đã chọn Ẩn mẫu UID.

## Android 8 trở lên · Silver Palace Global 1.0.1.5

**[Tải APK Android 1.2.3](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.2.3/Yuu-Viet-Hoa-Android-1.2.3.apk)** · [Hướng dẫn](ANDROID.md) · [Bản phát hành Android](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/android-v1.2.3)

Chọn **English** trong game, tải đủ tài nguyên rồi thoát hẳn. Với bản Google Play, khởi động [Shizuku 13 trở lên](https://shizuku.rikka.app/download/) qua ADB. Trong Yuu, chọn **Tìm bằng Shizuku** rồi **Gỡ Việt hoá** nếu đang dùng gói cũ. Chọn **Cài Việt hoá** để cài gói mới. Yuu có thể chuẩn bị 10 tệp từ dữ liệu game trên máy khi chưa có thư mục Paks.

- **Cập nhật** tự kiểm tra GitHub khi mở. Bật **Tự tải bản cập nhật** nếu muốn. Android sẽ yêu cầu bạn xác nhận khi cài.
- **Ẩn UID** dùng gói chữ thay thế. Nếu game không nhận, tắt lại để khôi phục gói thường. UID do game vẽ riêng vẫn có thể hiện. Chưa kiểm chứng trên điện thoại chạy game thật.

<img src="giao-dien-android.png" alt="Yuu Android 1.2.3 trên Android 15 mô phỏng" width="310">

## Windows 10/11 x64 · Silver Palace Global 1.0.1.5

**[Tải Yuu 1.2.4 chạy trực tiếp](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.2.4/Yuu-Viet-Hoa-1.2.4.exe)** · [Tải bộ Setup có lối tắt](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.2.4/Yuu-Viet-Hoa-Setup-1.2.4.exe) · [Bản phát hành](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.2.4)

Chọn một trong hai tệp. **Người mới có thể cài thẳng 1.2.4.** Cả hai tệp đều có sẵn bộ dịch ngoại tuyến. Bộ Setup cài ứng dụng vào Windows. Để áp dụng tiếng Việt, hãy mở Yuu và thực hiện các bước sau.

1. Mở game, chọn **English** cho ngôn ngữ chữ, tải đủ tài nguyên rồi thoát hẳn.
2. Mở Yuu. Kiểm tra đường dẫn tự tìm được. Nếu cần, bấm **Chọn Thư Mục** hoặc kéo thư mục game vào cửa sổ.
3. Bấm **Cài Việt hoá** khi cài mới. Nếu đã có gói Yuu, bấm **Cập nhật gói**.
4. Bấm **Kiểm Tra** rồi mở game với ngôn ngữ **English**. Nếu gặp lỗi, thoát game, bấm **In Log Lỗi** ngay sau khi kiểm tra để lưu báo cáo JSON rồi chọn **Gỡ Việt hoá** để khôi phục chữ gốc. Không đăng công khai ảnh có thông tin tài khoản.

![Kết quả Kiểm Tra trong môi trường mô phỏng có đủ 11 bảng tiếng Anh](kiem-tra-pc.png)

### Câu mới và bản cập nhật game

Vào **Cập nhật** ở thanh trên và bật **Tự cập nhật ứng dụng và bản dịch** nếu muốn Yuu kiểm tra lại gói đã cài khi mở ứng dụng và game đã đóng. Tuỳ chọn này cũng tự động tải và chạy bản mới của Yuu sau khi đối chiếu SHA-256 với GitHub. Nếu để tắt, bấm **Cập nhật gói** sau mỗi lần cập nhật game.

Yuu so cả mã lẫn văn bản tiếng Anh, ưu tiên bản đã có và dùng bộ dịch ngoại tuyến cho câu mới đọc được. Tin nhắn, thư, kỹ năng, phụ đề và sự kiện được xử lý khi nằm trong bảng chữ hỗ trợ. Các tên riêng đã nhận diện được giữ nguyên. Dịch máy có thể sai ngữ cảnh. Những phần không xác minh được sẽ giữ nguyên tiếng Anh. Gói mã hoá mới, nội dung từ máy chủ, chữ trong ảnh hay phim có thể nằm ngoài phạm vi này.

### Kết quả kiểm tra 1.2.4

- Cài từ đầu và cập nhật từ gói 1.2.3 cho cùng kết quả theo từng chế độ UID trên bộ tệp thử. [Bộ Setup đã được kiểm tra trên Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/49241042740).
- Đã đọc lại 64.775 mục trong 15 bảng, giữ nguyên mã và thứ tự. 11 bảng chương có 26.074 mục có chữ, trong đó 25.990 mục đã thay đổi. Bao gồm lời thoại, lựa chọn, tên và mô tả. Câu 1550594001 có trong bảng mở đầu. Không gộp lời thoại vào bảng chung.
- **11/11** là số bảng chương đối chiếu được với tài nguyên tham chiếu. Dữ liệu chữ 1.0.0.20 đến từ bộ cài Global 1.0.1.0. Gói tiếng Anh mã hoá phải khớp SHA-256. Yuu bỏ qua chương không khớp. Chưa kiểm tra trực tiếp trong game 1.0.1.5.
- **Ẩn mẫu UID** chỉnh sáu trường chữ khi dùng đủ bảng. Chữ UID và số ở góc màn hình vẫn có thể hiện. Kiểm tra kỹ trước khi chia sẻ ảnh. Đây là bản mod không chính thức và có rủi ro với tài khoản. Các tệp EXE chưa ký số.

[Mã SHA-256](downloads/SHA256SUMS-1.2.4.txt) · [Hướng dẫn đầy đủ](Yuu-Huong-Dan.txt) · [Nguồn và giấy phép](Yuu-Giay-Phep.txt)
