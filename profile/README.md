# MZD Connect Pro

Phần mềm bổ sung cho màn hình trung tâm (CMU) trên Mazda CX-5. Cài bằng USB.

| Dự án | Làm gì | Tình trạng |
|---|---|---|
| **Map HUD** (`mzd-cx5-vietmap`) | Đưa chỉ đường Google Maps từ CarPlay, giới hạn tốc độ và cảnh báo của VietMap lên HUD. Kêu tít tít khi chạy quá tốc độ. | v11, đã chạy trên CX-5 2025 Premium Exclusive, CMU 74.00.324A N |
| **TPMS** (`mzd-cx5-tpms`) | Hiện áp suất và nhiệt độ bốn bánh. Cảnh báo khi lốp non, quá nóng hoặc đang xì hơi. | Chạy được trên bộ giả lập, chưa thử trên xe |

Mã nguồn và file cài của hai dự án hiện không công khai.

## Dùng được cho xe nào
Chỉ làm cho CMU **74.00.324**. Xe khác hoặc firmware khác thì chưa thử, đừng cài.

## Trước khi cài
- Đây là cách làm ngoài hướng dẫn của hãng, bạn tự chịu rủi ro.
- Chỉ cắm USB và cài khi xe đang đỗ.
- Số liệu trên màn hình chỉ để tham khảo. Hãy theo biển báo thực tế và kiểm tra lốp bằng đồng hồ đo.

## Nguồn gốc
Cả hai dự án là bản sửa trên gói có sẵn: Map HUD dựa trên gói Mazda Map HUD, TPMS dựa trên gói `tpms_mzd_connect_pro` của tác giả khác. Tên org gần giống tên gói TPMS đó, nhưng org này không phải trang của tác giả gói.

Dự án cá nhân, không liên kết với Mazda, Google, Apple hay VietMap.
