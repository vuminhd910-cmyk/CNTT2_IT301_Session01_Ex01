Phân tích lỗi và cải tiến hàm find_order
1. Lỗi trong code cũ
Code cũ tồn tại các lỗi sau:
Bỏ qua phần tử cuối: Điều kiện while i < len(orders) - 1 khiến vòng lặp dừng sớm một bước và không kiểm tra đơn hàng cuối cùng (ví dụ: đơn DH1004 trong danh sách today).
Vòng lặp vô hạn: Khi gặp đơn hàng có trạng thái "Đã hủy", lệnh continue nhảy thẳng sang lượt lặp tiếp theo và bỏ qua lệnh i += 1, khiến biến i giữ nguyên một giá trị và chương trình lặp mãi tại vị trí đó (ví dụ: kẹt tại DH0902 ở vị trí 1 trong danh sách week).
Đếm thiếu số đơn đã xét: Lệnh checked += 1 đặt sau khối kiểm tra "Đã hủy", dẫn đến các đơn đã hủy không được tính vào số đơn đã xét.
Trả về sai kết quả: Khi không tìm thấy đơn hàng hợp lệ, hàm trả về -1 thay vì None như quy ước.

2. Cách sửa

Mở rộng điều kiện lặp: Sử dụng while i < len(orders) để kiểm tra toàn bộ danh sách, bao gồm cả phần tử cuối cùng.
Đếm đầy đủ số đơn đã xét: Tăng biến checked += 1 ngay đầu mỗi lượt lặp để tính cả các đơn hàng "Đã hủy".
Lọc điều kiện khớp đơn: Chỉ kiểm tra mã orders[i]["code"] == code khi trạng thái đơn hàng khác "Đã hủy".
Đảm bảo biến đếm luôn tăng: Đặt i += 1 ở cuối thân vòng lặp (bên ngoài câu lệnh if, không dùng continue) để mọi lượt lặp đều chuyển sang đơn hàng tiếp theo.
Chuẩn hóa giá trị trả về: Nếu duyệt hết danh sách mà không tìm thấy đơn hợp lệ, trả về (None, checked) 

