# Yuu Việt Hoá

Ứng dụng cài và gỡ bản Việt hoá giao diện và lời thoại Silver Palace cho Android và Windows x64. Bạn có thể cài và gỡ gói ngoại tuyến. Cả hai bản kiểm tra cập nhật qua GitHub khi mở.

**[PC 1.3.6 cho Silver Palace Global 1.0.1.11](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.3.6)** · [Tải EXE chạy trực tiếp](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.3.6/Yuu-Viet-Hoa-1.3.6.exe) · [Đối chiếu 15 bảng có chữ](DOI-CHIEU-PC.md)

## Android 8 trở lên · Silver Palace Global 1.0.1.5

**[Tải APK Android 1.2.3](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.2.3/Yuu-Viet-Hoa-Android-1.2.3.apk)** · [Hướng dẫn](ANDROID.md) · [Bản phát hành Android](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/android-v1.2.3)

Chọn **English** trong game, tải đủ tài nguyên rồi thoát hẳn. Với bản Google Play, khởi động [Shizuku 13 trở lên](https://shizuku.rikka.app/download/) qua ADB. Trong Yuu, chọn **Tìm bằng Shizuku** rồi **Gỡ Việt hoá** nếu đang dùng gói cũ. Chọn **Cài Việt hoá** để cài gói mới. Yuu có thể chuẩn bị 10 tệp từ dữ liệu game trên máy khi chưa có thư mục Paks.

- **Cập nhật** tự kiểm tra GitHub khi mở. Bật **Tự tải bản cập nhật** nếu muốn. Android sẽ yêu cầu bạn xác nhận khi cài.
- **Ẩn UID** dùng gói chữ thay thế. Nếu game không nhận, tắt lại để khôi phục gói thường. UID do game vẽ riêng vẫn có thể hiện. Chưa kiểm chứng trên điện thoại chạy game thật.

<img src="giao-dien-android.png" alt="Yuu Android 1.2.3 trên Android 15 mô phỏng" width="310">

## Windows 10/11 x64 · Silver Palace Global 1.0.1.11

### Đã có Yuu trên PC

Mở đúng bản đang dùng, chọn **Cập nhật** hoặc **Có bản 1.3.6** ở thanh trên, bấm **Cập nhật lên 1.3.6** rồi xác nhận. Yuu sẽ mở lại trong thư mục cũ. Bạn không cần tải thêm tệp ở mục cài mới.

- Khi chuyển từ 1.2.4 đã cài bằng Setup, Yuu vẫn tải bộ cài chuyển tiếp một lần. Bộ cài tự chạy khi nhận diện đúng thư mục cập nhật và bản cài cũ. Lối tắt chuyển sang tên cố định **Yuu Việt Hoá**.
- Kể từ 1.2.5, cả bản cài và bản chạy trực tiếp chỉ tải tệp ứng dụng. Yuu đối chiếu dung lượng và SHA-256, giữ bản dự phòng trong lúc mở lại và thử khôi phục nếu khởi động thất bại. Thư mục hiện tại cần có quyền ghi. Bản sao bạn từng tải vào thư mục khác vẫn được giữ nguyên.
- Nút **Cập nhật gói** bên dưới dùng để áp dụng bản dịch vào game. Hãy đóng game trước khi bấm.

### Cài xong nhưng cả Cài đặt và nhiệm vụ vẫn là tiếng Anh

1. Chọn **English** cho ngôn ngữ chữ trong game và thoát hẳn. Trong Yuu **1.3.6**, bấm **Cập nhật gói** nếu còn gói cũ. Nếu chưa có tệp, bấm **Cài Việt hoá**. Gói 1.3.5 cần được thay để dùng chỉ mục mới.
2. Mở game bằng launcher, vào **Cài đặt**. Nếu còn tiếng Anh, giữ game đang chạy, chuyển sang Yuu và bấm **Kiểm Tra**. Nếu báo khác thư mục, đóng riêng Yuu và mở lại. Khi Windows cho phép, Yuu sẽ chọn thư mục game đang chạy. Thoát hẳn game trước khi cài, chuyển hoặc gỡ gói.
3. Nếu thư mục đúng nhưng game vẫn chưa hiển thị chữ Việt, có thể thử **Chi tiết gói → Chuyển sang Saved/Paks** khi game đã đóng. Nút này dành cho gói đi kèm đã xác minh. Yuu di chuyển một tệp, giữ nguyên SHA-256 và dừng nếu đích đã có tệp. Chưa xác nhận game nhận gói tại vị trí này.
4. Mở lại game để kiểm tra. Nếu vẫn gặp lỗi, bấm **Kiểm Tra → In Log Lỗi** khi game đang chạy. Dùng tệp `Yuu-1.3.6-check-Log-….json`. Sau đó đóng game để **Chuyển về Content/Paks** hoặc **Gỡ Việt hoá**.
5. Nếu phát hiện ViMod trong `Binaries/Win64`, hãy dùng đúng ứng dụng đã cài ViMod để gỡ. Yuu không di chuyển hoặc xoá tệp ở đó.

[Hướng dẫn xử lý lỗi cập nhật .yuu-previous](Yuu-Huong-dan-khi-cap-nhat-bi-ket.txt) · [Xem gói cũ được nhận diện](doi-chieu-pc.png)

**Đã có tệp** xác nhận tệp trên ổ đĩa. Trong báo cáo, `RunningGame` cho biết thư mục có khớp với game đang mở, `PatchLocation` ghi vị trí tương đối của gói. `GameFileUse` ghi nhận Windows có thấy game đang dùng tệp lúc kiểm tra hay không. `MountEvidence` ghi kết quả tìm thao tác nạp gói trong nhật ký gần nhất. Thiếu tín hiệu chưa đủ để kết luận game bỏ qua gói. Yuu không đọc màn hình, `GameLoadVerified` luôn là `false`.

### Khi Yuu báo “Không đọc được bảng tiếng Anh”

Bản 1.3.4 có thể dừng trước khi kiểm tra gói tiếng Anh nếu một số tệp PAK có chỉ mục mã hoá còn những tệp khác chỉ mã hoá bảng dữ liệu. Từ 1.3.5, Yuu phân biệt hai trường hợp này với lỗi đọc tệp.

1. Trong Yuu, chọn **Cập nhật → Cập nhật lên 1.3.6**. Không cần chạy lại Setup hay xoá bất kỳ tệp PAK gốc nào.
2. Trong game, đặt ngôn ngữ chữ thành **English**, tải đủ tài nguyên và thoát hẳn game.
3. Bấm **Kiểm Tra**. Nếu gói phù hợp, bấm **Cài Việt hoá**. Nếu đã có gói cũ, bấm **Cập nhật gói** khi Yuu yêu cầu.
4. Chọn **Kiểm Tra → Chi tiết gói** để xác nhận tệp đã cài. Nếu vẫn thiếu EnglishText, kiểm tra tài nguyên bằng launcher. Nếu vẫn gặp lỗi, chọn **In Log Lỗi** ngay sau lần kiểm tra đó.

### Khi Yuu báo “Có gói Việt hoá khác”

Chọn **Kiểm Tra**. Yuu 1.3.6 sẽ hiển thị tên tệp và vị trí tương đối trong thư mục game. Bước kiểm tra không thay đổi tệp.

| Trạng thái hoặc nút | Thao tác |
|---|---|
| **Cần cập nhật** | Yuu đã nhận diện gói cũ. Đóng game rồi bấm **Cập nhật gói**. |
| **Tạm tắt gói** | Nếu bạn nhận ra gói cũ, bấm nút và xác nhận. Yuu đổi đuôi tệp, giữ nguyên dữ liệu và đối chiếu SHA-256. Tiếp theo, chọn **Cài Việt hoá** hoặc **Cập nhật gói**. |
| **Mở thư mục** | Xác định tệp được báo. Chỉ gỡ mod bạn nhận ra, tốt nhất bằng ứng dụng đã cài mod. Khi chưa rõ, giữ nguyên và chọn **In Log Lỗi**. |
| **Khôi phục gói** | Muốn dùng lại một gói đã tạm tắt, hãy gỡ gói Yuu đang hoạt động rồi chọn **Khôi phục gói**. Chỉ khôi phục tệp đáng tin cậy và tương thích với game. |

![Màn hình báo xung đột tệp trên thư mục mô phỏng](xung-dot.png)

Yuu chỉ hỗ trợ tạm tắt hai tên tệp cố định trong `SilverPalace/Content/Paks`. Đó là `pakchunk9999-YuuVietHoa-WindowsClient_99_P.pak` và `pakchunk9999-ViMod-WindowsClient_99_P.pak`. Tệp được giữ tại chỗ với đuôi `.yuu-off-` kèm SHA-256. Nếu có nhiều tệp, mỗi lần xác nhận chỉ áp dụng cho một tệp. Không xoá cả thư mục Paks. Các bản tạm tắt có thể bị launcher dọn khi sửa game.

### Cài lần đầu trên PC

**[Tải Yuu 1.3.6 chạy trực tiếp](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.3.6/Yuu-Viet-Hoa-1.3.6.exe)** · [Tải bộ Setup có lối tắt](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.3.6/Yuu-Viet-Hoa-Setup-1.3.6.exe) · [Bản phát hành](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.3.6)

Chọn một trong hai tệp. **Người mới có thể cài thẳng 1.3.6.** Cả hai tệp đều có sẵn bộ dịch ngoại tuyến. Bộ Setup cài ứng dụng vào Windows. Để áp dụng tiếng Việt, hãy mở Yuu và thực hiện các bước sau.

1. Mở game, chọn **English** cho ngôn ngữ chữ, tải đủ tài nguyên rồi thoát hẳn.
2. Mở Yuu. Kiểm tra đường dẫn tự tìm được. Nếu cần, bấm **Chọn Thư Mục** hoặc kéo thư mục game vào cửa sổ.
3. Bấm **Cài Việt hoá** khi cài mới. Nếu đã có gói Yuu, bấm **Cập nhật gói**.
4. Mở game với ngôn ngữ **English**. Nếu chữ chưa đổi, giữ game mở và bấm **Kiểm Tra → In Log Lỗi**. Thoát game trước khi chọn **Gỡ Việt hoá** để khôi phục chữ gốc. Không đăng công khai ảnh có thông tin tài khoản.

![Đối chiếu vị trí khi tiến trình mô phỏng đang chạy, chưa xác nhận game nạp gói](kiem-tra-pc.png)

### Vì sao Yuu từng hiển thị 26.074 mục?

Đó là số mục chứa chữ cái A–Z trong riêng 11 bảng chương. Bản PC 1.3.6 hiển thị cả gói và phân biệt tệp cài trên máy với dữ liệu đi kèm. 15 bảng có chữ của bản 1.0.1.11 gồm **64.884 mục**, trong đó **61.888 mục có nội dung** và 2.996 mục để trống hoặc ghi `None`. Có 60.070 mục khác nguyên bản. Các mục giữ nguyên gồm tên, ký hiệu, mã và có thể còn câu chưa dịch.

[Đọc báo cáo từng bảng và cách đếm](DOI-CHIEU-PC.md) · [Xem ảnh Chi tiết gói](chi-tiet-goi.png)

### Câu mới và bản cập nhật game

Vào **Cập nhật** ở thanh trên và bật **Tự cập nhật ứng dụng và bản dịch** nếu muốn Yuu kiểm tra lại gói đã cài khi mở ứng dụng và game đã đóng. Tuỳ chọn này cũng tự động tải và chạy bản mới của Yuu sau khi đối chiếu SHA-256 với GitHub. Nếu để tắt, bấm **Cập nhật gói** sau mỗi lần cập nhật game.

Yuu so cả mã lẫn văn bản tiếng Anh, ưu tiên bản đã có và dùng bộ dịch ngoại tuyến cho câu mới đọc được. Tin nhắn, thư, kỹ năng, phụ đề và sự kiện được xử lý khi nằm trong bảng chữ hỗ trợ. Các tên riêng đã nhận diện được giữ nguyên. Dịch máy có thể sai ngữ cảnh. Những phần không xác minh được sẽ giữ nguyên tiếng Anh. Gói mã hoá mới, nội dung từ máy chủ, chữ trong ảnh hay phim có thể nằm ngoài phạm vi này.

### Kết quả kiểm tra 1.3.6

Bản 1.3.6 giữ nguyên nội dung dịch của 1.3.5, sửa chỉ mục PAK và bổ sung kiểm tra trong lúc game chạy. Lần hiệu đính 115 mục trước đó bao gồm lời thoại của Alf, manh mối về chiếc mũ, cuộc đua của các hiệp sĩ và cách xưng hô với ông chủ Williams. Những địa danh đã nhận diện như Morgue Street và Dayfair Way được giữ nguyên.

- Đã tái hiện lỗi đọc bảng tiếng Anh trên 1.3.4 với 10 tệp mô phỏng. Từ 1.3.5, ứng dụng nhận diện 7 tệp có chỉ mục mã hoá và 2 tệp có bảng mã hoá, sau đó đối chiếu được 15 bảng khi có đủ tài nguyên khớp. Cả 10 tệp ban đầu giữ nguyên SHA-256 sau khi cài rồi gỡ.
- [Kiểm tra trên Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/50141807948) đã xác nhận cài mới, khởi chạy, gỡ ứng dụng và nâng cấp từ 1.2.4.
- [Cập nhật tại chỗ từ 1.3.5](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/50142055238) giữ lại thư mục cài, trình gỡ và tuỳ chọn cập nhật.
- Trên thư mục mô phỏng, Yuu đã nâng cấp các gói 1.2.10, 1.3.1, 1.3.3 và 1.3.5, xác minh tệp và kiểm tra hai bản sao của mỗi bảng ở Client và Patch. Cả hai nằm trong cùng một PAK. Bản dịch có dùng máy và hiệu đính. Chưa kiểm tra hiển thị trực tiếp trong game.
- **Còn thiếu** nghĩa là một số bảng chưa được xác minh. Khi giao diện chính chưa khớp trên 1.0.1.11, Yuu chỉ cài các chương khớp cùng bảng khởi động, nhiệm vụ và cốt truyện chung nếu có ít nhất một chương khớp. Bảng giao diện chính vẫn dùng tiếng Anh. Nếu không đủ dữ liệu, Yuu dừng trước khi ghi.
- Nếu vẫn gặp lỗi, bấm **In Log Lỗi** sau khi cài hoặc kiểm tra. Hai mục `Conflicts` và `Backups` ghi tệp xung đột và gói tạm tắt. Xem lại tên tệp trước khi chia sẻ. Mục `LanguageFiles` ghi tên PAK tiếng Anh, số byte, SHA-256, phiên bản tài nguyên nếu có và kết quả đối chiếu. Không cần đăng công khai dữ liệu tài khoản hoặc tệp game.
- **Ẩn mẫu UID** chỉnh sáu trường chữ khi dùng đủ bảng. Chữ UID và số ở góc màn hình vẫn có thể hiện. Kiểm tra kỹ trước khi chia sẻ ảnh. Đây là bản mod không chính thức và có rủi ro với tài khoản. Các tệp EXE chưa ký số.

[Mã SHA-256](downloads/SHA256SUMS-1.3.6.txt) · [Hướng dẫn đầy đủ](Yuu-Huong-Dan.txt) · [Nguồn và giấy phép](Yuu-Giay-Phep.txt)
