# Yuu Việt Hoá

Ứng dụng cài và gỡ bản Việt hoá giao diện và lời thoại Silver Palace cho Android và Windows x64. Bạn có thể cài và gỡ gói ngoại tuyến. Cả hai bản kiểm tra cập nhật qua GitHub khi mở.

**PC 1.2.6** sửa lỗi dừng khi kiểm tra EnglishText trên Silver Palace Global 1.0.1.5. Nếu đã cài Yuu, bấm **Cập nhật** ở góc trên bên phải trong ứng dụng. [Tải bản Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.2.6). UID trong khi chơi có thể vẫn hiện, kể cả khi đã chọn Ẩn mẫu UID.

## Android 8 trở lên · Silver Palace Global 1.0.1.5

**[Tải APK Android 1.2.3](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.2.3/Yuu-Viet-Hoa-Android-1.2.3.apk)** · [Hướng dẫn](ANDROID.md) · [Bản phát hành Android](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/android-v1.2.3)

Chọn **English** trong game, tải đủ tài nguyên rồi thoát hẳn. Với bản Google Play, khởi động [Shizuku 13 trở lên](https://shizuku.rikka.app/download/) qua ADB. Trong Yuu, chọn **Tìm bằng Shizuku** rồi **Gỡ Việt hoá** nếu đang dùng gói cũ. Chọn **Cài Việt hoá** để cài gói mới. Yuu có thể chuẩn bị 10 tệp từ dữ liệu game trên máy khi chưa có thư mục Paks.

- **Cập nhật** tự kiểm tra GitHub khi mở. Bật **Tự tải bản cập nhật** nếu muốn. Android sẽ yêu cầu bạn xác nhận khi cài.
- **Ẩn UID** dùng gói chữ thay thế. Nếu game không nhận, tắt lại để khôi phục gói thường. UID do game vẽ riêng vẫn có thể hiện. Chưa kiểm chứng trên điện thoại chạy game thật.

<img src="giao-dien-android.png" alt="Yuu Android 1.2.3 trên Android 15 mô phỏng" width="310">

## Windows 10/11 x64 · Silver Palace Global 1.0.1.5

### Đã có Yuu trên PC

Mở đúng bản đang dùng, chọn **Cập nhật** hoặc **Có bản 1.2.6** ở thanh trên, bấm **Cập nhật lên 1.2.6** rồi xác nhận. Yuu sẽ mở lại trong thư mục cũ. Bạn không cần tải thêm tệp ở mục cài mới.

- Khi chuyển từ 1.2.4 đã cài bằng Setup, Yuu vẫn tải bộ cài chuyển tiếp một lần. Bộ cài tự chạy khi nhận diện đúng thư mục cập nhật và bản cài cũ. Lối tắt chuyển sang tên cố định **Yuu Việt Hoá**.
- Kể từ 1.2.5, cả bản cài và bản chạy trực tiếp chỉ tải tệp ứng dụng. Yuu đối chiếu dung lượng và SHA-256, giữ bản dự phòng trong lúc mở lại và thử khôi phục nếu khởi động thất bại. Thư mục hiện tại cần có quyền ghi. Bản sao bạn từng tải vào thư mục khác vẫn được giữ nguyên.
- Nút **Cập nhật gói** bên dưới dùng để áp dụng bản dịch vào game. Hãy đóng game trước khi bấm.

Nếu 1.2.5 từng báo **Gói tiếng Anh đã thay đổi**, hãy thoát game và bấm **Cài Việt hoá** sau khi nâng cấp. Lần cài bị chặn ở bước kiểm tra chưa ghi tệp vào game. Nếu đã có gói, hãy bấm **Cập nhật gói** rồi **Kiểm Tra**.

### Cài lần đầu trên PC

**[Tải Yuu 1.2.6 chạy trực tiếp](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.2.6/Yuu-Viet-Hoa-1.2.6.exe)** · [Tải bộ Setup có lối tắt](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.2.6/Yuu-Viet-Hoa-Setup-1.2.6.exe) · [Bản phát hành](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.2.6)

Chọn một trong hai tệp. **Người mới có thể cài thẳng 1.2.6.** Cả hai tệp đều có sẵn bộ dịch ngoại tuyến. Bộ Setup cài ứng dụng vào Windows. Để áp dụng tiếng Việt, hãy mở Yuu và thực hiện các bước sau.

1. Mở game, chọn **English** cho ngôn ngữ chữ, tải đủ tài nguyên rồi thoát hẳn.
2. Mở Yuu. Kiểm tra đường dẫn tự tìm được. Nếu cần, bấm **Chọn Thư Mục** hoặc kéo thư mục game vào cửa sổ.
3. Bấm **Cài Việt hoá** khi cài mới. Nếu đã có gói Yuu, bấm **Cập nhật gói**.
4. Bấm **Kiểm Tra** rồi mở game với ngôn ngữ **English**. Nếu gặp lỗi, thoát game, bấm **In Log Lỗi** ngay sau khi kiểm tra để lưu báo cáo JSON rồi chọn **Gỡ Việt hoá** để khôi phục chữ gốc. Không đăng công khai ảnh có thông tin tài khoản.

![Kết quả Kiểm Tra trong môi trường mô phỏng có đủ 11 bảng tiếng Anh](kiem-tra-pc.png)

### Câu mới và bản cập nhật game

Vào **Cập nhật** ở thanh trên và bật **Tự cập nhật ứng dụng và bản dịch** nếu muốn Yuu kiểm tra lại gói đã cài khi mở ứng dụng và game đã đóng. Tuỳ chọn này cũng tự động tải và chạy bản mới của Yuu sau khi đối chiếu SHA-256 với GitHub. Nếu để tắt, bấm **Cập nhật gói** sau mỗi lần cập nhật game.

Yuu so cả mã lẫn văn bản tiếng Anh, ưu tiên bản đã có và dùng bộ dịch ngoại tuyến cho câu mới đọc được. Tin nhắn, thư, kỹ năng, phụ đề và sự kiện được xử lý khi nằm trong bảng chữ hỗ trợ. Các tên riêng đã nhận diện được giữ nguyên. Dịch máy có thể sai ngữ cảnh. Những phần không xác minh được sẽ giữ nguyên tiếng Anh. Gói mã hoá mới, nội dung từ máy chủ, chữ trong ảnh hay phim có thể nằm ngoài phạm vi này.

### Kết quả kiểm tra 1.2.6

- [Cập nhật trực tiếp từ 1.2.5 trên Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/49290420532) đã thay đúng tệp trong thư mục cũ, giữ thiết lập và trình gỡ cũ, chỉ mở một cửa sổ Yuu mới.
- [Kiểm tra trên Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/49290232272) đã xác nhận cài mới, gỡ ứng dụng và nâng cấp từ 1.2.4 tại thư mục cũ. Sau khi nâng cấp, Yuu tự mở lại, có một lối tắt trên Desktop và một trong Start.
- Trên bộ tệp thử có 5 chỉ mục PAK mã hoá, 1.2.5 dừng ở bước kiểm tra. Với cùng dữ liệu, 1.2.6 ghi và xác minh gói có 11/11 bảng chương. Các bài thử gồm cài mới, nâng cấp, bật và tắt mẫu UID, xử lý tệp cũ còn sót, gói hỏng và dữ liệu thay đổi trong lúc ghi.
- 15 bảng có chữ từ bộ tham chiếu 1.0.1.5 gồm 64.883 mục. Đã đọc lại cả hai gói, giữ đủ mã và thứ tự, trong đó 60.003 mục có nội dung khác bản tiếng Anh. 11 bảng chương có 26.074 mục có chữ, gồm lời thoại, lựa chọn, tên và mô tả. Câu 1550594001 có trong chương mở đầu. Bốn bảng chương còn lại chỉ có ô trống hoặc `None`, nên game vẫn dùng bản gốc.
- **11/11** là số bảng chương khớp. Yuu chưa kiểm chứng việc game nạp PAK trên thiết bị thật. Tỉ lệ mục đã thay đổi không cho biết độ chính xác của từng câu.
- **Còn thiếu** nghĩa là một số bảng chưa được xác minh. Khi giao diện chính chưa khớp trên 1.0.1.5, Yuu chỉ cài các chương khớp cùng bảng khởi động, nhiệm vụ và cốt truyện chung nếu có ít nhất một chương khớp. Bảng giao diện chính vẫn dùng tiếng Anh. Nếu không đủ dữ liệu, Yuu dừng trước khi ghi.
- Nếu vẫn gặp lỗi, bấm **In Log Lỗi** sau khi cài hoặc kiểm tra. Mục `LanguageFiles` ghi tên PAK tiếng Anh, số byte, SHA-256, phiên bản tài nguyên nếu có và kết quả đối chiếu. Không cần đăng công khai dữ liệu tài khoản hoặc tệp game.
- **Ẩn mẫu UID** chỉnh sáu trường chữ khi dùng đủ bảng. Chữ UID và số ở góc màn hình vẫn có thể hiện. Kiểm tra kỹ trước khi chia sẻ ảnh. Đây là bản mod không chính thức và có rủi ro với tài khoản. Các tệp EXE chưa ký số.

[Mã SHA-256](downloads/SHA256SUMS-1.2.6.txt) · [Hướng dẫn đầy đủ](Yuu-Huong-Dan.txt) · [Nguồn và giấy phép](Yuu-Giay-Phep.txt)
