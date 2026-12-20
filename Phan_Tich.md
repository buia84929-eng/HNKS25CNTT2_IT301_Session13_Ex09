Phân tích và thiết kế: sổ tài xế

1. Input / Output
- Hàm / phương thức : is_valid_code
Đầu vào (kiểu dữ liệu) : str – mã tài xế đã chuẩn hóa
Trả về khi hợp lệ : True nếu mã có dạng TX và theo sau là 4 hoặc 5 chữ số
Trả về trong các bẫy : False nếu mã rỗng, sai tiền tố hoặc sai số lượng chữ số

- Hàm / phương thức : register
Đầu vào (kiểu dữ liệu) : code: str, name: str
Trả về khi hợp lệ : Đã đăng ký TX1001: Nguyễn Văn An
Trả về trong các bẫy : 
 Mã sai: Mã không hợp lệ: TX12A4
 Mã trùng: Mã đã tồn tại: TX1001

- Hàm / phương thức : set_status
Đầu vào (kiểu dữ liệu) : code: str, status: str
Trả về khi hợp lệ : TX1001: Sẵn sàng
Trả về trong các bẫy : 
 Sai trạng thái: Trạng thái không hợp lệ: Bay
 Không có tài xế: Không có tài xế TX9999

- Hàm / phương thức : lookup
Đầu vào (kiểu dữ liệu) : code: str
Trả về khi hợp lệ : TX1002 | Trần Thị Bình | Đang chở khách
Trả về trong các bẫy : Không có tài xế TX7777 nếu không tìm thấy mã

- Hàm / phương thức : count_available
Đầu vào (kiểu dữ liệu) : Không có
Trả về khi hợp lệ : Số lượng tài xế đang Sẵn sàng
Trả về trong các bẫy : Trả về 0 nếu chưa có tài xế sẵn sàng
		
2. Chạy tay set_status của kịch bản
- Lệnh : TX1001: Sẵn sàng
Trạng thái TX1001 : Sẵn sàng
Trạng thái TX1002 : Nghỉ
Bộ đếm : 1

- Lệnh : TX1002: Sẵn sàng
Trạng thái TX1001 : Sẵn sàng
Trạng thái TX1002 : Sẵn sàng
Bộ đếm : 2

- Lệnh : TX1002: Đang chở khách
Trạng thái TX1001 : Sẵn sàng
Trạng thái TX1002 : Đang chở khách
Bộ đếm : 1

- Lệnh : TX1001: Sẵn sàng
Trạng thái TX1001 : Sẵn sàng
Trạng thái TX1002 : Đang chở khách
Bộ đếm : 1

- Lệnh : TX9999
Trạng thái TX1001 : Sẵn sàng
Trạng thái TX1002 : Đang chở khách
Bộ đếm : 1

- Lệnh : Trạng thái Bay
Trạng thái TX1001 : Sẵn sàng
Trạng thái TX1002 : Đang chở khách
Bộ đếm : 1

3. Giá trị lưu trong HashTable
- Mỗi mã tài xế lưu một đối tượng Driver gồm tên và trạng thái
- Khi đăng ký, trạng thái mặc định là Nghỉ
- Khi đổi trạng thái, cập nhật trực tiếp thuộc tính của đối tượng, không cần put lại HashTable

4. Vì sao count_available là O(1)
- Sử dụng biến available_count lưu sẵn số tài xế đang sẵn sàng
- Khi đổi trạng thái, chỉ tăng hoặc giảm bộ đếm khi trạng thái thực sự thay đổi
- count_available() chỉ trả về biến này, không duyệt HashTable
- Nếu duyệt bảng, 100.000 lần gọi với 100.000 tài xế có thể cần khoảng 10 tỷ lượt kiểm tra

5. Kiểm tra mã đã tồn tại
- Chuẩn hóa mã bằng normalize() trước khi kiểm tra
- Dùng HashTable.get() để kiểm tra mã đã tồn tại hay chưa
- Nếu đã tồn tại thì từ chối đăng ký
- HashTable có thời gian tìm kiếm trung bình O(1)
- Phải chuẩn hóa trước để các mã tx1002, Tx1002, TX1002 được xem là cùng một tài xế

6. Bộ dữ liệu thử
- Đầu vào: register("TX1001", "Nguyễn Văn An")
Kết quả mong đợi: Đã đăng ký TX1001: Nguyễn Văn An
Kết quả chạy thật: Đã đăng ký TX1001: Nguyễn Văn An

- Đầu vào: register("TX1001", "Nguyễn Văn An")
Kết quả mong đợi: Mã đã tồn tại: TX1001
Kết quả chạy thật: Mã đã tồn tại: TX1001

- Đầu vào: register("TX12A4", "An")
Kết quả mong đợi: Mã không hợp lệ: TX12A4
Kết quả chạy thật: Mã không hợp lệ: TX12A4

- Đầu vào: set_status("TX1001", "Sẵn sàng")
Kết quả mong đợi: TX1001: Sẵn sàng
Kết quả chạy thật: TX1001: Sẵn sàng

- Đầu vào: set_status("TX1001", "Bay")
Kết quả mong đợi: Trạng thái không hợp lệ: Bay
Kết quả chạy thật: Trạng thái không hợp lệ: Bay

- Đầu vào: lookup("TX9999")
Kết quả mong đợi: Không có tài xế TX9999
Kết quả chạy thật: Không có tài xế TX9999

7. Độ phức tạp
- Hàm is_valid_code(code)
Thời gian: O(1)
Bộ nhớ phụ: O(1)

- Hàm register(code, name)
Thời gian: Trung bình O(1), xấu nhất O(n)
Bộ nhớ phụ: O(1)

- Hàm set_status(code, status)
Thời gian: Trung bình O(1), xấu nhất O(n)
Bộ nhớ phụ: O(1)

- Hàm lookup(code)
Thời gian: Trung bình O(1), xấu nhất O(n)
Bộ nhớ phụ: O(1)

- Hàm count_available()
Thời gian: O(1)
Bộ nhớ phụ: O(1)