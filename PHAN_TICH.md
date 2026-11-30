Phân tích và thiết kế: check-in Vietjet
1. Input / Output
Chức năng	Dữ liệu nhập (kiểu)	Kết quả in ra khi hợp lệ	Thông báo trong các bẫy
1 (3 cách xem)	Cách xem (1, 2, 3); nếu chọn 2 hoặc 3 nhập thêm số hành khách k (str -> int > 0)	Cách 1: in toàn bộ và "Tổng: <n> hành khách"; Cách 2: k người đầu; Cách 3: k người cuối (k > n in tất cả)	k sai: "Lỗi: Số hành khách phải là số nguyên dương"; cách xem sai: "Lựa chọn không hợp lệ."
2	Mã đặt chỗ (str), họ tên (str), hành lý kg (str -> int 0..40)	"Đã check-in <MÃ> ở vị trí <i>/<n>."	"Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số", "Lỗi: Mã đặt chỗ <MÃ> đã check-in", "Lỗi: Họ tên không được để trống", "Lỗi: Hành lý phải là số nguyên từ 0 đến 40 kg"
3 (2 cách tìm)	Cách tìm (1 hoặc 2), mã đặt chỗ (str)	"<Cách tìm>: <MÃ> | <Họ tên> | <kg> kg (so sánh <s> mã)." hoặc "<Cách tìm>: không có <MÃ> (so sánh <s> mã)."	Mã sai định dạng: "Lỗi: Mã đặt chỗ phải gồm 2 chữ cái và 3 chữ số"; cách tìm sai: "Lựa chọn không hợp lệ."
4	Không nhập	"Tổng hành lý: <tổng> kg. Vượt 20 kg: <số> hành khách."	Danh sách rỗng: tổng 0 kg, vượt 20 kg: 0 hành khách
Menu chính, menu phụ	Menu chính: 1-5; menu phụ: 1-3 (chức năng 1) hoặc 1-2 (chức năng 3)	Thực hiện chức năng tương ứng; chọn 5 in "Đóng quầy check-in. Chúc chuyến bay tốt đẹp!" và thoát	Menu chính sai: "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."; menu phụ sai: "Lựa chọn không hợp lệ."

2. Luồng chương trình
- Khởi tạo danh sách hành khách mẫu bằng make_passengers() (đã xếp tăng dần theo mã).
- Lặp vô hạn: in menu chính (show_menu), đọc lựa chọn từ bàn phím.
- Nếu chọn 1: gọi view_menu(passengers) -> chọn 1 (toàn bộ), 2 (first_k), 3 (last_k).
- Nếu chọn 2: gọi checkin_menu(passengers) -> nhập mã, tên, hành lý -> gọi check_in để kiểm tra hợp lệ, tìm vị trí thích hợp và chèn giữ thứ tự tăng dần.
- Nếu chọn 3: gọi find_menu(passengers) -> chọn tìm tuần tự (find_linear) hoặc dừng sớm (find_early_stop), nhập và chuẩn hóa mã rồi in kết quả kèm số lần so sánh.
- Nếu chọn 4: gọi baggage_stats(passengers) tính tổng kg và số khách vượt 20 kg với O(1) bộ nhớ phụ.
- Nếu chọn 5: in thông báo đóng quầy và thoát vòng lặp.
- Nếu lựa chọn không thuộc 1-5: in thông báo lỗi và hỏi lại.

3. Số lần so sánh của hai cách tìm
Mã	Tìm tuần tự	Tìm có dừng sớm
DN452	4	4
CA000	6	3
AA000	6	1
ZZ999	6	6
Nhận xét và Big-O:
- Khi nào dừng sớm có lợi: khi mã cần tìm không tồn tại và nhỏ hơn các mã ở đầu/giữa danh sách (như AA000 chỉ tốn 1 lần so sánh, CA000 tốn 3 lần thay vì 6 lần).
- Khi nào không có lợi: khi mã có trong danh sách (cả hai đều dừng ngay tại vị trí tìm thấy, như DN452 đều là 4) hoặc khi mã không tồn tại nhưng lớn hơn mọi mã trong danh sách (như ZZ999 đều tốn 6 lần).
- Big-O xấu nhất của cả hai cách đều là O(n).

4. Chi phí check-in giữ thứ tự; bộ nhớ phụ của thống kê
- Chi phí check-in giữ thứ tự theo n: tốn tối đa O(n) bước, gồm:
  + Tìm vị trí chèn (duyệt từ đầu hoặc dừng sớm khi gặp mã lớn hơn): tối đa n bước, O(n).
  + Chèn vào vị trí pos bằng passengers.insert(pos, ...): phải dịch tối đa n phần tử phía sau sang phải một ô, O(n).
  + Tổng cộng: O(n) + O(n) = O(n).
- Vì sao chức năng 4 chỉ cần bộ nhớ phụ O(1): hàm baggage_stats chỉ dùng hai biến đếm đơn lẻ (total_kg và over_limit) để cộng dồn khi duyệt trực tiếp qua danh sách passengers, không tạo thêm bất kỳ list phụ nào theo n.

- Chi phí check-in giữ thứ tự theo n: tốn tối đa O(n) bước, gồm:
  + Tìm vị trí chèn (duyệt từ đầu hoặc dừng sớm khi gặp mã lớn hơn): tối đa n bước, O(n).
  + Chèn vào vị trí pos bằng passengers.insert(pos, ...): phải dịch tối đa n phần tử phía sau sang phải một ô, O(n).
  + Tổng cộng: O(n) + O(n) = O(n).
- Vì sao chức năng 4 chỉ cần bộ nhớ phụ O(1): hàm baggage_stats chỉ dùng hai biến đếm đơn lẻ (total_kg và over_limit) để cộng dồn khi duyệt trực tiếp qua danh sách passengers, không tạo thêm bất kỳ list phụ nào theo n.