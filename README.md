# Yuu Việt Hoá

Ứng dụng cài và gỡ bản Việt hoá giao diện và lời thoại Silver Palace cho Android và Windows x64. Bạn có thể cài và gỡ gói ngoại tuyến. Cả hai bản kiểm tra cập nhật qua GitHub khi mở.

**[PC 1.3.5 cho Silver Palace Global 1.0.1.11](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.3.5)** · [Tải EXE chạy trực tiếp](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.3.5/Yuu-Viet-Hoa-1.3.5.exe) · [Đối chiếu 15 bảng có chữ](DOI-CHIEU-PC.md)

## Android 8 trở lên · Silver Palace Global 1.0.1.5

**[Tải APK Android 1.2.3](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.2.3/Yuu-Viet-Hoa-Android-1.2.3.apk)** · [Hướng dẫn](ANDROID.md) · [Bản phát hành Android](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/android-v1.2.3)

Chọn **English** trong game, tải đủ tài nguyên rồi thoát hẳn. Với bản Google Play, khởi động [Shizuku 13 trở lên](https://shizuku.rikka.app/download/) qua ADB. Trong Yuu, chọn **Tìm bằng Shizuku** rồi **Gỡ Việt hoá** nếu đang dùng gói cũ. Chọn **Cài Việt hoá** để cài gói mới. Yuu có thể chuẩn bị 10 tệp từ dữ liệu game trên máy khi chưa có thư mục Paks.

- **Cập nhật** tự kiểm tra GitHub khi mở. Bật **Tự tải bản cập nhật** nếu muốn. Android sẽ yêu cầu bạn xác nhận khi cài.
- **Ẩn UID** dùng gói chữ thay thế. Nếu game không nhận, tắt lại để khôi phục gói thường. UID do game vẽ riêng vẫn có thể hiện. Chưa kiểm chứng trên điện thoại chạy game thật.

<img src="giao-dien-android.png" alt="Yuu Android 1.2.3 trên Android 15 mô phỏng" width="310">

## Windows 10/11 x64 · Silver Palace Global 1.0.1.11

### Đã có Yuu trên PC

Mở đúng bản đang dùng, chọn **Cập nhật** hoặc **Có bản 1.3.5** ở thanh trên, bấm **Cập nhật lên 1.3.5** rồi xác nhận. Yuu sẽ mở lại trong thư mục cũ. Bạn không cần tải thêm tệp ở mục cài mới.

- Khi chuyển từ 1.2.4 đã cài bằng Setup, Yuu vẫn tải bộ cài chuyển tiếp một lần. Bộ cài tự chạy khi nhận diện đúng thư mục cập nhật và bản cài cũ. Lối tắt chuyển sang tên cố định **Yuu Việt Hoá**.
- Kể từ 1.2.5, cả bản cài và bản chạy trực tiếp chỉ tải tệp ứng dụng. Yuu đối chiếu dung lượng và SHA-256, giữ bản dự phòng trong lúc mở lại và thử khôi phục nếu khởi động thất bại. Thư mục hiện tại cần có quyền ghi. Bản sao bạn từng tải vào thư mục khác vẫn được giữ nguyên.
- Nút **Cập nhật gói** bên dưới dùng để áp dụng bản dịch vào game. Hãy đóng game trước khi bấm.

**Đã cập nhật ứng dụng nhưng game vẫn còn chữ cũ** — Đặt ngôn ngữ chữ thành **English**, tải đủ tài nguyên rồi đóng game. Bấm **Cập nhật gói** nếu Yuu báo đã có gói, hoặc **Cài Việt hoá** nếu đây là lần đầu. Sau đó chọn **Kiểm Tra → Chi tiết gói**.

### Khi Yuu báo “Không đọc được bảng tiếng Anh”

Bản 1.3.4 có thể dừng trước khi kiểm tra gói tiếng Anh nếu một số tệp PAK có chỉ mục mã hoá còn những tệp khác chỉ mã hoá bảng dữ liệu. Bản **1.3.5** phân biệt hai trường hợp này với lỗi đọc tệp.

1. Trong Yuu, chọn **Cập nhật → Cập nhật lên 1.3.5**. Không cần chạy lại Setup hay xoá bất kỳ tệp PAK gốc nào.
2. Trong game, đặt ngôn ngữ chữ thành **English**, tải đủ tài nguyên và thoát hẳn game.
3. Bấm **Kiểm Tra**. Nếu gói phù hợp, bấm **Cài Việt hoá**. Nếu đã có gói cũ, bấm **Cập nhật gói** khi Yuu yêu cầu.
4. Chọn **Kiểm Tra → Chi tiết gói** để xác nhận tệp đã cài. Nếu vẫn thiếu EnglishText, kiểm tra tài nguyên bằng launcher. Nếu vẫn gặp lỗi, chọn **In Log Lỗi** ngay sau lần kiểm tra đó.

![Yuu 1.3.5 đối chiếu được gói trước khi cài trên thư mục mô phỏng](doi-chieu-pc.png)

### Khi Yuu báo “Có gói Việt hoá khác”

Chọn **Kiểm Tra**. Yuu 1.3.5 sẽ hiển thị tên tệp và vị trí tương đối trong thư mục game. Bước kiểm tra không thay đổi tệp.

| Trạng thái hoặc nút | Thao tác |
|---|---|
| **Cần cập nhật** | Yuu đã nhận diện gói cũ. Đóng game rồi bấm **Cập nhật gói**. |
| **Tạm tắt gói** | Nếu bạn nhận ra gói cũ, bấm nút và xác nhận. Yuu đổi đuôi tệp, giữ nguyên dữ liệu và đối chiếu SHA-256. Tiếp theo, chọn **Cài Việt hoá** hoặc **Cập nhật gói**. |
| **Mở thư mục** | Xác định tệp được báo. Chỉ gỡ mod bạn nhận ra, tốt nhất bằng ứng dụng đã cài mod. Khi chưa rõ, giữ nguyên và chọn **In Log Lỗi**. |
| **Khôi phục gói** | Muốn dùng lại một gói đã tạm tắt, hãy gỡ gói Yuu đang hoạt động rồi chọn **Khôi phục gói**. Chỉ khôi phục tệp đáng tin cậy và tương thích với game. |

![Màn hình báo xung đột tệp trên thư mục mô phỏng](xung-dot.png)

Yuu chỉ hỗ trợ tạm tắt hai tên tệp cố định trong `SilverPalace/Content/Paks`. Đó là `pakchunk9999-YuuVietHoa-WindowsClient_99_P.pak` và `pakchunk9999-ViMod-WindowsClient_99_P.pak`. Tệp được giữ tại chỗ với đuôi `.yuu-off-` kèm SHA-256. Nếu có nhiều tệp, mỗi lần xác nhận chỉ áp dụng cho một tệp. Không xoá cả thư mục Paks. Các bản tạm tắt có thể bị launcher dọn khi sửa game.

### Cài lần đầu trên PC

**[Tải Yuu 1.3.5 chạy trực tiếp](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.3.5/Yuu-Viet-Hoa-1.3.5.exe)** · [Tải bộ Setup có lối tắt](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.3.5/Yuu-Viet-Hoa-Setup-1.3.5.exe) · [Bản phát hành](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.3.5)

Chọn một trong hai tệp. **Người mới có thể cài thẳng 1.3.5.** Cả hai tệp đều có sẵn bộ dịch ngoại tuyến. Bộ Setup cài ứng dụng vào Windows. Để áp dụng tiếng Việt, hãy mở Yuu và thực hiện các bước sau.

1. Mở game, chọn **English** cho ngôn ngữ chữ, tải đủ tài nguyên rồi thoát hẳn.
2. Mở Yuu. Kiểm tra đường dẫn tự tìm được. Nếu cần, bấm **Chọn Thư Mục** hoặc kéo thư mục game vào cửa sổ.
3. Bấm **Cài Việt hoá** khi cài mới. Nếu đã có gói Yuu, bấm **Cập nhật gói**.
4. Bấm **Kiểm Tra** rồi mở game với ngôn ngữ **English**. Nếu gặp lỗi, thoát game, bấm **In Log Lỗi** ngay sau khi kiểm tra để lưu báo cáo JSON rồi chọn **Gỡ Việt hoá** để khôi phục chữ gốc. Không đăng công khai ảnh có thông tin tài khoản.

![Kết quả kiểm tra trên thư mục game mô phỏng sau khi xử lý xung đột](kiem-tra-pc.png)

### Vì sao Yuu từng hiển thị 26.074 mục?

Đó là số mục chứa chữ cái A–Z trong riêng 11 bảng chương. Bản PC 1.3.5 hiển thị cả gói và phân biệt tệp cài trên máy với dữ liệu đi kèm. 15 bảng có chữ của bản 1.0.1.11 gồm **64.884 mục**, trong đó **61.888 mục có nội dung** và 2.996 mục để trống hoặc ghi `None`. Có 60.070 mục khác nguyên bản. Các mục giữ nguyên gồm tên, ký hiệu, mã và có thể còn câu chưa dịch.

[Đọc báo cáo từng bảng và cách đếm](DOI-CHIEU-PC.md) · [Xem ảnh Chi tiết gói](chi-tiet-goi.png)

### Câu mới và bản cập nhật game

Vào **Cập nhật** ở thanh trên và bật **Tự cập nhật ứng dụng và bản dịch** nếu muốn Yuu kiểm tra lại gói đã cài khi mở ứng dụng và game đã đóng. Tuỳ chọn này cũng tự động tải và chạy bản mới của Yuu sau khi đối chiếu SHA-256 với GitHub. Nếu để tắt, bấm **Cập nhật gói** sau mỗi lần cập nhật game.

Yuu so cả mã lẫn văn bản tiếng Anh, ưu tiên bản đã có và dùng bộ dịch ngoại tuyến cho câu mới đọc được. Tin nhắn, thư, kỹ năng, phụ đề và sự kiện được xử lý khi nằm trong bảng chữ hỗ trợ. Các tên riêng đã nhận diện được giữ nguyên. Dịch máy có thể sai ngữ cảnh. Những phần không xác minh được sẽ giữ nguyên tiếng Anh. Gói mã hoá mới, nội dung từ máy chủ, chữ trong ảnh hay phim có thể nằm ngoài phạm vi này.

### Kết quả kiểm tra 1.3.5

Bản 1.3.5 giữ nguyên bộ dịch của 1.3.4. Lần hiệu đính 115 mục trước đó bao gồm lời thoại của Alf, manh mối về chiếc mũ, cuộc đua của các hiệp sĩ và cách xưng hô với ông chủ Williams. Những địa danh đã nhận diện như Morgue Street và Dayfair Way được giữ nguyên.

- Đã tái hiện lỗi đọc bảng tiếng Anh trên 1.3.4 với 10 tệp mô phỏng. Trên 1.3.5, ứng dụng nhận diện 7 tệp có chỉ mục mã hoá và 2 tệp có bảng mã hoá, sau đó đối chiếu được 15 bảng khi có đủ tài nguyên khớp. Cả 10 tệp ban đầu giữ nguyên SHA-256 sau khi cài rồi gỡ.
- [Kiểm tra trên Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/50134229156) đã xác nhận cài mới, khởi chạy, gỡ ứng dụng và nâng cấp từ 1.2.4.
- [Cập nhật tại chỗ từ 1.3.4](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/50134539106) giữ lại thư mục cài, trình gỡ và tuỳ chọn cập nhật.
- Trên thư mục mô phỏng, Yuu đã nâng cấp các gói 1.2.10, 1.3.1 và 1.3.3, xác minh tệp và kiểm tra hai bản sao của mỗi bảng ở Client và Patch. Cả hai nằm trong cùng một PAK. Bản dịch có dùng máy và hiệu đính. Chưa kiểm tra hiển thị trực tiếp trong game.
- **Còn thiếu** nghĩa là một số bảng chưa được xác minh. Khi giao diện chính chưa khớp trên 1.0.1.11, Yuu chỉ cài các chương khớp cùng bảng khởi động, nhiệm vụ và cốt truyện chung nếu có ít nhất một chương khớp. Bảng giao diện chính vẫn dùng tiếng Anh. Nếu không đủ dữ liệu, Yuu dừng trước khi ghi.
- Nếu vẫn gặp lỗi, bấm **In Log Lỗi** sau khi cài hoặc kiểm tra. Hai mục `Conflicts` và `Backups` ghi tệp xung đột và gói tạm tắt. Xem lại tên tệp trước khi chia sẻ. Mục `LanguageFiles` ghi tên PAK tiếng Anh, số byte, SHA-256, phiên bản tài nguyên nếu có và kết quả đối chiếu. Không cần đăng công khai dữ liệu tài khoản hoặc tệp game.
- **Ẩn mẫu UID** chỉnh sáu trường chữ khi dùng đủ bảng. Chữ UID và số ở góc màn hình vẫn có thể hiện. Kiểm tra kỹ trước khi chia sẻ ảnh. Đây là bản mod không chính thức và có rủi ro với tài khoản. Các tệp EXE chưa ký số.

[Mã SHA-256](downloads/SHA256SUMS-1.3.5.txt) · [Hướng dẫn đầy đủ](Yuu-Huong-Dan.txt) · [Nguồn và giấy phép](Yuu-Giay-Phep.txt)
