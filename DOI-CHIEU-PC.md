# Đối chiếu Yuu Việt Hoá PC 1.3.8

### Cách cài

Các bảng chữ từ bộ tham chiếu 1.0.1.11 và dữ liệu 0.2.14 đã được hiệu đính trong 1.3.7. Bản 1.3.8 giữ các chỉnh sửa đó và tự chia bảng thành các gói theo tên gốc. Không mở ứng dụng khác và không phân phối DLL nạp gói rời.

Mỗi gói cần có một đường dẫn phù hợp và đúng mã SHA-256 đã xác minh. Sau khi kiểm tra bản sao, ứng dụng hỏi trước khi thay tệp. Nếu phiên bản thay đổi ngay trong khi cài, Yuu dừng thao tác. Không suy diễn khả năng tương thích từ riêng số phiên bản.

### Đối chiếu nội dung

- 19 bảng có 71.842 mục. 15 bảng có văn bản được thống kê dưới đây. Bốn bảng 002, 300, 600 và 999 trong nguồn nhị phân có tổng cộng 6.958 vị trí trống hoặc giá trị giữ chỗ. JSON của bốn chương có 6.954 mã nguồn None nhưng toàn bộ lại dùng chung câu “Là cái bẫy rồi.”. Bản hiệu đính phục hồi None cho 6.954 mã này.
- 61.888 mục có nội dung, trong đó 61.880 mục đối chiếu với en.json, 8 mục bổ sung theo đoạn văn gốc trong bảng stock. 10.233 mục nội dung khác bản tiếng Việt mẫu, gồm 149 mục từng giữ nguyên tiếng Anh. So với Yuu 1.3.6 có 869 mục hiệu đính, gồm 217 mục ở các chương và 652 mục ở các bảng khác.
- 26.074 mục ở 11 bảng chương có chữ cái Latin. 25.990 mục trong nhóm này khác nguyên văn. Mục giữ nguyên có thể là tên, mã, giờ hoặc câu chưa dịch. Chỉ số khác nguyên văn không đo mức độ chính xác.
- Không thấy chuỗi chẩn đoán TransInfo trong phần nội dung đã đối chiếu. Mã 1550594001 có câu “Phía trước có một ô cửa sổ đang mở. Mình có thể trèo qua đó để vào lại bên trong.” trong bản tham chiếu.

### Một số câu đã hiệu đính

| Tiếng Anh | Tiếng Việt |
|---|---|
| Grimm's Notes | Ghi chép của Grimm |
| You spent an afternoon skiving off work alongside Feys at the Voicepipe Café. | Bạn và Feys trốn việc cả buổi chiều ở Voicepipe Café. |
| You wanted to meet at the Quadric Emporium? Looking to buy something special? | Bạn muốn hẹn gặp ở Quadric Emporium à? Định mua gì đặc biệt sao? |
| The Siphon at her waist is chock-full of ounces. | Chiếc Siphon bên hông cô ấy đầy ắp đồng Ounce. |

## Kết quả theo bảng

| Bảng | Tổng mục | Có nội dung | Khác bản gốc | Có nội dung giữ nguyên | Trống hoặc None |
|---|---:|---:|---:|---:|---:|
| `c_en.data` | 28.428 | 28.426 | 27.327 | 1.099 | 2 |
| `c_startup_en.data` | 961 | 961 | 841 | 120 | 0 |
| `c_scenario_en.data` | 147 | 147 | 147 | 0 | 0 |
| `c_task_en.data` | 6.037 | 6.036 | 5.766 | 270 | 1 |
| `c_scenario_chapter000_en.data` | 282 | 261 | 259 | 2 | 21 |
| `c_scenario_chapter001_en.data` | 5.476 | 5.277 | 5.150 | 127 | 199 |
| `c_scenario_chapter400_en.data` | 5.120 | 4.749 | 4.727 | 22 | 371 |
| `c_scenario_chapter500_en.data` | 1.399 | 1.387 | 1.369 | 18 | 12 |
| `c_scenario_chapter700_en.data` | 2.423 | 2.423 | 2.411 | 12 | 0 |
| `c_scenario_chapter702_en.data` | 219 | 219 | 219 | 0 | 0 |
| `c_scenario_chapter703_en.data` | 859 | 859 | 856 | 3 | 0 |
| `c_scenario_chapter800_en.data` | 4.438 | 3.359 | 3.276 | 83 | 1.079 |
| `c_scenario_chapter801_en.data` | 3.574 | 3.572 | 3.548 | 24 | 2 |
| `c_scenario_chapter802_en.data` | 3.186 | 3.185 | 3.168 | 17 | 1 |
| `c_scenario_chapter900_en.data` | 2.335 | 1.027 | 1.007 | 20 | 1.308 |
| **Tổng gói** | 64.884 | 61.888 | 60.071 | 1.817 | 2.996 |

### Kiểm tra ứng dụng

- 68 nhóm kiểm thử Go đạt. Có kiểm tra máy mới, thay đổi số phiên bản, bỏ qua gói khác nội dung, huỷ sau khi sao lưu, thay đổi dữ liệu sau xác nhận, cài dở và khôi phục.
- Trong Wine trên thư mục mô phỏng với số phiên bản 1.0.1.13, ứng dụng tạo 12 bản sao trước hộp xác nhận. Khi huỷ, mã SHA-256 của các tệp game giữ nguyên. Khi cài, giải nén độc lập 12 gói cho đúng 15 bảng Yuu. Bật Ẩn mẫu UID chỉ đổi gói chính. Sau khi gỡ, 26 tệp đối chiếu đều khớp SHA-256 ban đầu.
- GitHub Actions kiểm tra cài mới, mở, gỡ ứng dụng và nâng cấp từ bộ cài 1.2.4 trên Windows.
- Chưa có kết quả chạy game thật 1.0.1.13. Các kiểm tra này không xác nhận game chấp nhận gói, UID đã biến mất hoặc toàn bộ nội dung mới đã dịch.

### SHA-256 đối chiếu

| Tệp | SHA-256 |
|---|---|
| Bộ cài 0.2.14 | `37f178a23056d1eddc69e27c4a44250c73ca0f092f9458a103c2bd364cc3371a` |
| Ứng dụng gốc 0.2.14 | `e9b5a1042cc0d1aa54f1991ef5e55fd7015a6af096a4ff079e15a0f53faf9c34` |
| PAK mẫu | `dce4f87be948a69581b3eaaad6717143b0c22155b1cc47851ba565e65ee3ae83` |
| textmap_vi_full.json hiệu đính | `a12f74ab66cef84b6ec3b5c42e4393cc354758674a4dc29680e5c856ddec9414` |
