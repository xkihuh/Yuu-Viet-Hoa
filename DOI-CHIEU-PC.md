# Kết quả đối chiếu bản dịch PC 1.3.5

**Silver Palace Global 1.0.1.11** · [Tải bản PC](https://github.com/xkihuh/Yuu-Viet-Hoa/releases/tag/v1.3.5) · [Nguồn tham chiếu SilverPalaceTools](https://assets.silverpalacetools.com/vi-tools/manifest.json)

Bộ nguồn 1.0.1.11-vi.5 có 19 bảng tiếng Anh. Yuu đã kiểm tra SHA-256 của từng tệp so với danh mục nguồn, đọc từng mã và giữ thứ tự. Bản 1.0.1.11 bổ sung 1 mục và thay đổi 14 mục ở bảng chính so với 1.0.1.5. Mười tám tệp còn lại giống bản trước.

## Bản sửa 1.3.5

Gói dịch giữ nguyên từ 1.3.4. Bản sửa này thay đổi cách Yuu nhận diện dữ liệu đã mã hoá khi quét PAK và cách báo lỗi nếu không thể kiểm tra tài nguyên.

| Tình huống trên bộ thử | Kết quả |
|---|---|
| 7 PAK mã hoá chỉ mục, 2 PAK có bảng mã hoá, 1 PAK không có bảng tiếng Anh | Bản 1.3.4 dừng ở bước đọc game. Bản 1.3.5 chuyển sang đối chiếu tài nguyên. |
| Có đủ gói tiếng Anh tham chiếu | Xác minh 15 bảng gồm 11 bảng chương. Kiểm tra không tự ghi bản dịch. |
| Không tìm thấy EnglishText hoặc không có tài nguyên phù hợp | Dừng trước khi ghi tệp, không báo nhầm số mục đã cài. |
| Chỉ mục sai mã kiểm tra, cờ mã hoá mâu thuẫn hoặc tệp bị cắt ngắn | Dừng trước khi cài gói đi kèm. |
| Tệp game thay đổi giữa lúc kiểm tra và ghi gói | Huỷ thao tác ghi. |
| Cài và gỡ trên thư mục mô phỏng | Đối chiếu SHA-256 của 10 tệp ban đầu, không có thay đổi. |

Trong báo cáo JSON, `EncryptedIndexes` và `EncryptedTablePackages` đếm số tệp PAK chính theo hai loại mã hoá. `UnreadablePackages` đếm các PAK chính còn lỗi đọc khi quét. `LanguageFiles` liệt kê tài nguyên tiếng Anh đã đối chiếu. `BundleEntries` và `TableCounts` cho biết số mục thuộc gói được chọn khi quá trình đối chiếu thành công. `bundle_available` nghĩa là có gói phù hợp để cài. `installed_file_verified` xác nhận tệp trên ổ đĩa. Vẫn cần mở game để xác nhận hiển thị.

## Kết quả theo bảng

| Bảng | Tổng mục | Có nội dung | Khác bản gốc | Có nội dung giữ nguyên | Trống hoặc None |
|---|---:|---:|---:|---:|---:|
| `c_en.data` | 28.428 | 28.426 | 27.327 | 1.099 | 2 |
| `c_startup_en.data` | 961 | 961 | 841 | 120 | 0 |
| `c_scenario_en.data` | 147 | 147 | 147 | 0 | 0 |
| `c_task_en.data` | 6.037 | 6.036 | 5.766 | 270 | 1 |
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
| **Tổng gói** | 64.884 | 61.888 | 60.070 | 1.818 | 2.996 |

Có 71.842 mục nếu đếm cả 19 bảng. Bốn bảng chương 002, 300, 600 và 999 có tổng cộng 6.958 mục, tất cả đều trống hoặc mang giá trị `None`. Yuu để nguyên bốn bảng đó. Hai bản sao Client và Patch trong PAK chứa cùng bản dịch và được tính một lần.

Con số **26.074** trên bản cũ chỉ đếm các mục có ít nhất một chữ cái A–Z trong 11 bảng chương sau khi loại `None`. Con số này bao gồm cả tên nhân vật, biến và mã. Nó không thể hiện tổng số câu thoại.

Trong **1.818 mục có nội dung giữ nguyên**, 929 mục không còn chữ cái A–Z sau khi bỏ thẻ định dạng và biến, 443 mục khớp toàn bộ một tên trong danh sách bảo vệ. 446 mục khác gồm tên kèm dấu câu, địa danh, tên vật liệu, từ viết tắt và nhãn ngắn. Đây là cách phân loại tự động. Vẫn có thể còn mục cần dịch và câu đã thay đổi nhưng chưa đúng nghĩa.

## Các thay đổi so với 1.3.1

Đối chiếu cùng mã và cùng câu tiếng Anh cho thấy 529 mục có bản dịch khác 1.3.1. Con số này bao gồm cả những lần sửa cách diễn đạt ở câu đã có tiếng Việt. Sau khi chọn các thay đổi từ 1.3.3 và khôi phục những tên riêng đã nhận diện, 115 mục được hiệu đính thêm.

| Mã | Ngữ cảnh | Điều chỉnh |
|---|---|---|
| 1550593003 | Lời bàn trong lô riêng | “portrait” là bức chân dung Nữ hoàng. |
| 1665017004 | Bình luận đua ngựa | Kay bứt tốc sau khúc cua cuối. Giữ tên Bors, Gerhard và Kay. |
| 1665009008 | Alf nói về lò nướng | Alf xưng tên và gọi người chơi là “chủ nhân”. |
| 1665521006 | Tìm chiếc mũ | Chiếc mũ tuột ra sau khi ông cụ leo bậc thang gần Fountain Square. |

## Những gì đã kiểm tra

- Gói tiếng Việt và gói chỉnh mẫu UID đều giải nén được. Cả hai bản sao của mỗi bảng trùng nhau. So từng mã trong 64.884 mục với nguồn không thấy mất mã, đổi thứ tự hay thay nội dung có chữ thành rỗng.
- Đối chiếu biến số, biến tên người chơi và các thẻ định dạng. Thẻ xưng hô theo giới tính được xử lý riêng. Mã hội thoại 1550594001 có nội dung tiếng Việt.
- Đã thử cài mới, nâng cấp từ các gói trước, kiểm tra tài nguyên không khớp và gỡ gói trên thư mục mô phỏng. [Kiểm tra bộ cài trên Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/50134229156).
- Dữ liệu kiểm thử ở đây gồm bảng văn bản tham chiếu và tệp mô phỏng. Chưa kiểm chứng thứ tự nạp PAK hoặc câu thoại trong phiên chơi thật. Chữ trong ảnh, video, dữ liệu gửi từ máy chủ hoặc gói chưa đọc được có thể không nằm trong các bảng này.
- Với một tệp mô phỏng chưa xác minh, đã thử huỷ xác nhận, tạm tắt, cài Yuu, kiểm tra, gỡ Yuu và khôi phục tệp. Kết quả khớp từng byte với tệp ban đầu. [Kiểm tra cập nhật tại chỗ từ ứng dụng 1.3.4 trên Windows](https://github.com/xkihuh/Yuu-Viet-Hoa/actions/runs/50134539106).

## Đối chiếu trên máy của bạn

Mở game, đặt chữ thành **English**, tải đủ tài nguyên rồi đóng game. Trong Yuu, chọn **Cài Việt hoá** hoặc **Cập nhật gói**, tiếp theo chọn **Kiểm Tra → Chi tiết gói**. Dòng mô tả phía trên bảng cho biết bạn đang xem dữ liệu đi kèm, gói đề xuất hay tệp đã xác minh trên máy. Nếu có cảnh báo **Còn thiếu**, chọn **In Log Lỗi** để lưu báo cáo chi tiết.

![Chi tiết gói trên thư mục mô phỏng sau khi cài](chi-tiet-goi.png)
