# Kết quả đối chiếu bản dịch PC 1.3.1

**Silver Palace Global 1.0.1.11** · [Tải bản PC](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.3.1) · [Nguồn tham chiếu SilverPalaceTools](https://assets.silverpalacetools.com/vi-tools/manifest.json)

Bộ nguồn 1.0.1.11-vi.5 có 19 bảng tiếng Anh. Yuu đã kiểm tra SHA-256 của từng tệp so với danh mục nguồn, đọc từng mã và giữ thứ tự. Bản 1.0.1.11 bổ sung 1 mục và thay đổi 14 mục ở bảng chính so với 1.0.1.5. Mười tám tệp còn lại giống bản trước.

## Kết quả theo bảng

| Bảng | Tổng mục | Có nội dung | Khác bản gốc | Có nội dung giữ nguyên | Trống hoặc None |
|---|---:|---:|---:|---:|---:|
| `c_en.data` | 28.428 | 28.426 | 27.318 | 1.108 | 2 |
| `c_startup_en.data` | 961 | 961 | 839 | 122 | 0 |
| `c_scenario_en.data` | 147 | 147 | 147 | 0 | 0 |
| `c_task_en.data` | 6.037 | 6.036 | 5.763 | 273 | 1 |
| `c_scenario_chapter000_en.data` | 282 | 261 | 259 | 2 | 21 |
| `c_scenario_chapter001_en.data` | 5.476 | 5.277 | 5.149 | 128 | 199 |
| `c_scenario_chapter400_en.data` | 5.120 | 4.749 | 4.727 | 22 | 371 |
| `c_scenario_chapter500_en.data` | 1.399 | 1.387 | 1.369 | 18 | 12 |
| `c_scenario_chapter700_en.data` | 2.423 | 2.423 | 2.411 | 12 | 0 |
| `c_scenario_chapter702_en.data` | 219 | 219 | 219 | 0 | 0 |
| `c_scenario_chapter703_en.data` | 859 | 859 | 856 | 3 | 0 |
| `c_scenario_chapter800_en.data` | 4.438 | 3.359 | 3.276 | 83 | 1.079 |
| `c_scenario_chapter801_en.data` | 3.574 | 3.572 | 3.548 | 24 | 2 |
| `c_scenario_chapter802_en.data` | 3.186 | 3.185 | 3.168 | 17 | 1 |
| `c_scenario_chapter900_en.data` | 2.335 | 1.027 | 1.007 | 20 | 1.308 |
| **Tổng gói** | 64.884 | 61.888 | 60.056 | 1.832 | 2.996 |

Có 71.842 mục nếu đếm cả 19 bảng. Bốn bảng chương 002, 300, 600 và 999 có tổng cộng 6.958 mục, tất cả đều trống hoặc mang giá trị `None`. Yuu để nguyên bốn bảng đó. Hai bản sao Client và Patch trong PAK chứa cùng bản dịch và được tính một lần.

Con số **26.074** trên bản cũ chỉ đếm các mục có ít nhất một chữ cái A–Z trong 11 bảng chương sau khi loại `None`. Con số này bao gồm cả tên nhân vật, biến và mã. Nó không thể hiện tổng số câu thoại.

Trong **1.832 mục có nội dung giữ nguyên**, 929 mục không còn chữ cái A–Z sau khi bỏ thẻ định dạng và biến, 443 mục khớp toàn bộ một tên trong danh sách bảo vệ. 460 mục khác gồm tên kèm dấu câu, địa danh, tên vật liệu, từ viết tắt và nhãn ngắn. Đây là cách phân loại tự động. Vẫn có thể còn mục cần dịch và câu đã thay đổi nhưng chưa đúng nghĩa.

## Những gì đã kiểm tra

- Gói tiếng Việt và gói chỉnh mẫu UID đều giải nén được. Cả hai bản sao của mỗi bảng trùng nhau. So từng mã trong 64.884 mục với nguồn không thấy mất mã, đổi thứ tự hay thay nội dung có chữ thành rỗng.
- Đối chiếu biến số, biến tên người chơi và các thẻ định dạng. Thẻ xưng hô theo giới tính được xử lý riêng. Mã hội thoại 1550594001 có nội dung tiếng Việt.
- Đã thử cài mới, nâng cấp từ các gói trước, kiểm tra tài nguyên không khớp và gỡ gói trên thư mục mô phỏng. [Kiểm tra bộ cài trên Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/49998736080).
- Dữ liệu kiểm thử ở đây gồm bảng văn bản tham chiếu và tệp mô phỏng. Chưa kiểm chứng thứ tự nạp PAK hoặc câu thoại trong phiên chơi thật. Chữ trong ảnh, video, dữ liệu gửi từ máy chủ hoặc gói chưa đọc được có thể không nằm trong các bảng này.

## Đối chiếu trên máy của bạn

Mở game, đặt chữ thành **English**, tải đủ tài nguyên rồi đóng game. Trong Yuu, chọn **Cài Việt hoá** hoặc **Cập nhật gói**, tiếp theo chọn **Kiểm Tra → Chi tiết gói**. Dòng mô tả phía trên bảng cho biết bạn đang xem dữ liệu đi kèm, gói đề xuất hay tệp đã xác minh trên máy. Nếu có cảnh báo **Còn thiếu**, chọn **In Log Lỗi** để lưu báo cáo chi tiết.

![Chi tiết gói trên thư mục mô phỏng sau khi cập nhật](chi-tiet-goi.png)
