# Yuu Việt Hoá

Ứng dụng cài và gỡ bản Việt hoá giao diện và lời thoại Silver Palace cho Android và Windows x64. Bạn có thể cài và gỡ gói ngoại tuyến. Cả hai bản kiểm tra cập nhật qua GitHub khi mở.

**Lưu ý cho bản game 1.0.1.5** Việc cập nhật ứng dụng không tự thay gói đang cài. Bản PC 1.2.2 có báo cáo phụ đề vẫn hiện tiếng Anh và UID vẫn hiện ở góc màn hình. Yuu 1.2.3 đã thay đổi cách tra cứu và sửa lỗi đổi UID trên gói cũ. Đã kiểm tra tệp, chưa xác nhận kết quả trong game thật.

## Android 8 trở lên · Silver Palace Global 1.0.1.5

**[Tải APK Android 1.2.3](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/android-v1.2.3/Yuu-Viet-Hoa-Android-1.2.3.apk)** · [Hướng dẫn](ANDROID.md) · [Bản phát hành Android](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/android-v1.2.3)

Chọn **English** trong game, tải đủ tài nguyên rồi thoát hẳn. Với bản Google Play, khởi động [Shizuku 13 trở lên](https://shizuku.rikka.app/download/) qua ADB. Trong Yuu, chọn **Tìm bằng Shizuku** rồi **Gỡ Việt hoá** nếu đang dùng gói cũ. Chọn **Cài Việt hoá** để cài gói mới. Yuu có thể chuẩn bị 10 tệp từ dữ liệu game trên máy khi chưa có thư mục Paks.

- **Cập nhật** tự kiểm tra GitHub khi mở. Bật **Tự tải bản cập nhật** nếu muốn. Android sẽ yêu cầu bạn xác nhận khi cài.
- **Ẩn UID** dùng gói chữ thay thế. Nếu game không nhận, tắt lại để khôi phục gói thường. UID do game vẽ riêng vẫn có thể hiện. Chưa kiểm chứng trên điện thoại chạy game thật.

<img src="giao-dien-android.png" alt="Yuu Android 1.2.3 trên Android 15 mô phỏng" width="310">

## Windows 10/11 x64 · Silver Palace 1.0.1.5

Chọn một trong hai tệp EXE.

- [Chạy trực tiếp](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.2.3/Yuu-Viet-Hoa-1.2.3.exe)
- [Bộ cài có lối tắt](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/download/v1.2.3/Yuu-Viet-Hoa-Setup-1.2.3.exe)

![Yuu 1.2.3 khi nhận diện gói 1.2.2 trong thư mục mô phỏng](cap-nhat-goi.png)

### Cách dùng

Chọn **English** cho phần chữ rồi thoát game. Mở Yuu để tự tìm thư mục. Nếu chưa tìm thấy, kéo thư mục game vào cửa sổ hoặc bấm **Chọn Thư Mục**. Bấm **Kiểm Tra** để xem kết quả ngay trên giao diện. Chỉ khi bấm **In Log Lỗi**, Yuu mới lưu báo cáo JSON.

Nếu thấy **Cập nhật gói**, bấm để thay gói cũ và giữ lựa chọn Ẩn UID. Nếu muốn bật Ẩn UID khi gói cũ đang tắt, chỉ cần bật công tắc rồi xác nhận. Nếu chưa cài, chọn **Cài Việt hoá**. Bấm **Kiểm Tra** sau khi cài để xác nhận tệp trên máy.

**Ẩn UID** thay trực tiếp hai mẫu chứa số, hai nhãn UID và một mẫu Online ID trong gói chữ. Bật trước khi bấm **Cài Việt hoá** hoặc đổi công tắc khi đã cài gói tương thích. Đóng game trước khi đổi. Tắt để khôi phục. Tính năng này không che màn hình.

**Cập nhật** nằm trên thanh trên cùng. Yuu kiểm tra GitHub mỗi lần mở, chỉ tự cài khi bạn bật tuỳ chọn này. Trước khi chạy bản mới, Yuu đối chiếu dung lượng và SHA-256 với GitHub.

### Giới hạn

- Đã kiểm tra bộ cài và khởi động ứng dụng trên Windows qua GitHub Actions. Đã kiểm tra thao tác với PAK mô phỏng trong Wine. Chưa xác minh HUD trong game thật. UID được game vẽ riêng vẫn có thể hiện. Kiểm tra màn hình và ảnh chụp trước khi chia sẻ.
- Khi không đọc được các chỉ mục PAK do mã hoá, Yuu hỏi trước khi dùng gói 1.0.0.17. Gói có thể thiếu chữ, sai nội dung hoặc không được game nạp. Nếu gặp lỗi, đóng game và bấm **Gỡ Việt hoá**.
- EXE chưa ký số. Yuu là ứng dụng cộng đồng. Dùng mod có thể khiến tài khoản bị khoá, kể cả khi đã ẩn UID.

### Thư mục và quyền ghi

Bộ cài ưu tiên thư mục đã cài trước đó, sau đó là `D:\Sliver VietHoa` hoặc thư mục ứng dụng người dùng khi không có ổ D. Nếu Windows chặn thao tác với gói đi kèm trong thư mục mặc định dưới `C:\Program Files\SilverPalaceLauncherGlobal`, Yuu có thể hỏi quyền qua UAC. Chỉ cấp quyền khi bạn tin cậy EXE.

Bấm **In Log Lỗi** ngay sau thao tác cần hỗ trợ. Tệp JSON được lưu cạnh ứng dụng, nếu không ghi được sẽ thử Desktop rồi thư mục dữ liệu Yuu. Xem vị trí ở cuối cửa sổ.

### Bản dịch

Yuu giữ các hiệu đính điều khiển, 105 mô tả kỹ năng và tên nhân vật đã nhận diện của bản PC 1.1.3. Với bảng đọc được, Yuu chỉ đổi các mục khớp cả mã và câu tiếng Anh. Gói có sẵn dựa trên dữ liệu 1.0.0.17 gồm 47.162 mục, trong đó 46.025 mục khác tiếng Anh. Ba bảng theo chương gồm 17.754 mục Mở đầu, Chương 1 và các phần phụ. Đây là số mục tham chiếu, có cả tên và ký hiệu. Bản dịch chưa bao gồm toàn bộ cốt truyện.

Để hỗ trợ trường hợp game tra cứu theo mã chung, Yuu bổ sung các mã truyện vào cả c_en.data và c_scenario_en.data. Mục đã tồn tại trong bảng đích được giữ nguyên. Cấu trúc bảng chương được dựng theo dữ liệu tham chiếu. Game có thể lấy phụ đề từ nguồn khác. Nếu vẫn còn tiếng Anh, kiểm tra bản gói đang cài, gửi báo cáo bằng **In Log Lỗi** cùng tên nhiệm vụ và câu thoại. Hãy che UID trước khi gửi ảnh.

Dữ liệu tham chiếu từ SilverPalaceTools Việt hóa 0.2.1 và 1.0.0.17-vi.3. Nhấn **F1** trong ứng dụng để xem hướng dẫn và giấy phép.

[Mã SHA-256](downloads/SHA256SUMS-1.2.3.txt) · [Hướng dẫn đầy đủ](Yuu-Huong-Dan.txt) · [Nguồn và giấy phép](Yuu-Giay-Phep.txt)
