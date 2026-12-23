# Phiếu kết quả kiểm

Họ tên: Phan Gia Hiển
Lớp: CNTT1
Trình duyệt và phiên bản: Microsoft Edge 159.0.4402.78 (chế độ headless, đo bằng Selenium/DevTools Protocol)

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 6` (số mục đạt) | 95/95 mục đạt. |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) |  HTML 0 lỗi, 0 cảnh báo. |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | CSS 0 lỗi; không cuộn ngang ở 390 px và 1280 px  |
| Hình hộp trong ngăn Computed của thẻ đèn K1 ở 390 px (bề rộng, đệm, viền) | Rộng ngoài 336 px; đệm 20 px mỗi phía; viền 1 px mỗi phía. |
| Bề rộng thẻ khi tạm tắt dòng `box-sizing: border-box` của quy tắc `*` ở 390 px; trang có cuộn ngang không | Rộng ngoài 378 px (= 336 + 40 đệm + 2 viền); có cuộn ngang, bề rộng nội dung trang 398 px. |
| Nhãn "SALE 30%" của đèn K1: cách mép trên và mép phải thẻ bao nhiêu px | 13 px từ mép ngoài thẻ đến mép ngoài nhãn ở cả hai phía (1 px viền + vị trí `top/right: 12px`). |
| Nhãn khi tạm tắt `position: relative` của `.product-card`: nhãn chạy tới đâu | Nhãn K1 chạy lên góc trên bên phải trang, cách mép trên và phải khung nhìn 12 px. |
| Cuộn xuống đèn S3 ở 390 px: phần đầu trang ở đâu, có thẻ nào đè lên không | Header vẫn ở y = 0, cao khoảng 87,78 px; thẻ S3 đi phía dưới header, không đè lên. Tạm tắt `z-index: 10` thì thẻ K1 đè lên header khi đi qua. |
| Tương phản chữ nhãn "SALE 30%" và chữ giá bán (tỷ lệ DevTools ghi) | Chữ trắng trên nền đỏ `#b42318`: 6,57 : 1; chữ giá đỏ `#b42318` trên nền trắng: 6,57 : 1. |
| Rendered Fonts của tên đèn K1 và của câu mô tả (tên phông) | Tên đèn: Quicksand Light, PostScript `QuicksandLight-Bold`; mô tả: Noto Sans. Cả hai là phông web đã tải. |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Không ở cả hai cỡ; `scrollWidth` lần lượt 390 px và 1265 px (khung nhìn 1280 px có thanh cuộn dọc 15 px). |
