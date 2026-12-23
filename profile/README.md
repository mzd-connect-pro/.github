# MZD Connect Pro

Phần mềm bổ sung cho màn hình trung tâm (CMU) trên Mazda CX-5. Cài bằng USB; riêng Ting HUD cần thêm một mạch ESP32-S3.

| Dự án | Làm gì | Tình trạng |
|---|---|---|
| **Map HUD** (`mzd-cx5-vietmap`) | Đưa chỉ đường Google Maps từ CarPlay, giới hạn tốc độ và cảnh báo của VietMap lên HUD. Kêu tít tít khi chạy quá tốc độ. | v11, đã chạy trên CX-5 2025 Premium Exclusive, CMU 74.00.324A N |
| **TPMS** (`mzd-cx5-tpms`) | Hiện áp suất và nhiệt độ bốn bánh. Cảnh báo khi lốp non, quá căng, quá nóng hoặc đang xì hơi. Chia được Bluetooth với HUD VietMap. | v1.1.2, bản thử: chạy được trên bộ giả lập, chưa thử trên xe. [Tải](https://github.com/mzd-connect-pro/releases/releases/tag/tpms-v1.1.2) |
| **Ting HUD** (`ting-hud`) | Một mạch ESP32-S3 cắm cổng USB của xe, nhận dữ liệu từ điện thoại và cảm biến lốp qua Bluetooth rồi đưa lên màn hình và HUD: giới hạn tốc độ, cảnh báo, áp suất lốp. | Đang phát triển, mới chạy giả lập trên máy tính, chưa thử trên xe |

Gói cài TPMS nằm ở [releases](https://github.com/mzd-connect-pro/releases). Mã nguồn của cả ba dự án, và file cài của Map HUD và Ting HUD, hiện không công khai.

## Dùng được cho xe nào
Chỉ làm cho CMU **74.00.324**. Xe khác hoặc firmware khác thì chưa thử, đừng cài.

## Trước khi cài
- Đây là cách làm ngoài hướng dẫn của hãng, bạn tự chịu rủi ro.
- Chỉ cắm USB và cài khi xe đang đỗ.
- Số liệu trên màn hình chỉ để tham khảo. Hãy theo biển báo thực tế và kiểm tra lốp bằng đồng hồ đo.

## Nguồn gốc
Các dự án đều dựa trên gói có sẵn: Map HUD dựa trên gói Mazda Map HUD, còn TPMS và phần cài trên xe của Ting HUD dựa trên gói `tpms_mzd_connect_pro` của tác giả khác. Tên org gần giống tên gói TPMS đó, nhưng org này không phải trang của tác giả gói.

Dự án cá nhân, không liên kết với Mazda, Google, Apple hay VietMap.
