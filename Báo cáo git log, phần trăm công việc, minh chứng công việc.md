# **I. Summary"
### 1 . Nguyễn Hoàng Danh
* Mssv : 2527031 
* Git username: Nguyen Hoang Danh, PoHD2006
* Tổng lượng commit: 47 
* Tóm tắt công việc/ đóng góp: 
    * Dựng khung web ban đầu 
    * Là người gộp chính các tính năng của các thành viên ( bằng phương pháp rebase nên không hiện commit )
    * 	Xây dựng bản Quản lý ngân sách và Lịch sử ban đầu 
    * 	Triển khai tính năng xác định nơi ở trong form thiết lập kế hoạch 
    *   Tạo ra khung form output cuối cùng khi bấm vào tìm phương án cho kế hoạch mới 
    * Tinh gọn trang Thực đơn: Loại bỏ những luồng chức năng chưa làm khi demo 
    * Xây dựng tracking đi chợ 
    * Hoàn thiện thuật toán đổi món và giao diện đổi món.   
    * Triển khai thuật toán khẩu phần tăng khoảng 25%/50%
    * Chuẩn hóa chế độ ăn 
    * Thêm 11 cửa hàng vào database 
    * Thực hiện tính năng tạo ra thuật đơn cho đợt tiếp theo 
    * Chỉnh sủa logic cho thuật toán ban đầu để có thể tận dụng được nguyên liệu tồn có sẵn trong tủ lạnh
    * Viết nội dung team contract từ ý kiến của các thành viene


### 2. Trương Tấn Phúc
* Mssv : 25127467 
* Git username: ttphuc25
* Tổng lượng commit: 50
* Tóm tắt công việc/ đóng góp: 
    * Xây dựng bản thử nghiệm xác thực đầu tiên bằng Node.js/Express + SQLite.
    * Chuẩn hóa khoảng cách font tiếng Việt.
    * Phát triển tính năng Đăng ký, Đăng nhập.
    * Nút hiện/ẩn mật khẩu và xác thực phiên cookie vào kiến trúc Python/SQLite.
    * Xây dựng tính năng Quên mật khẩu qua 4 bước và tích hợp Resend API gửi mã OTP 6 chữ số.
    * Bổ sung tệp cấu hình .env.example, cập nhật .gitignore chặn lộ khóa bí mật/file rác và bổ sung hướng dẫn cấu hình OTP vào README.md.
    * Phát triển Chế độ Khách dùng thử 24h.
    * Nâng cấp 1 tk khách thành tài khoản chính thức để giữ nguyên toàn bộ kế hoạch.
    * Phát triển tính năng Đặt lại/Đổi mật khẩu ngay trong ngăn Tài khoản cá nhân.
    * Triển khai bảng màu Dark Mode.
    * Xây dựng Bảng trợ giúp người mới (9 bước tương tác bằng spotlight)
    * Thuyết trình và phụ làm vài phần trong report.


### 3. Hồ Hoàng Tiến Dũng 
* Mssv : 25127304
* Git username: zun3017
* Tổng lượng commit: 125
* Tóm tắt công việc/ đóng góp: 
    * Xây dựng khung giao diện web mới (trang chủ, đăng nhập, dashboard, giao diện sáng/tối Dark Mode & responsive) và tinh chỉnh UI 
    * Khởi tạo database món ăn ban đầu, xây dựng hệ thống tài khoản demo kèm dữ liệu mẫu phục vụ kiểm thử và demo nhóm
    * Tham gia gộp code và tích hợp luồng tính năng của các thành viên trên các nhánh phát triển
    * Xây dựng tính năng Khám phá món ăn (trang công khai và tab trong dashboard) kèm bộ lọc và tìm kiếm món
    * Thiết kế và triển khai trang Tổng quan 4 tầng: Hero chào cá nhân hóa & gợi ý hành động ưu tiên, hiệu ứng nổi lửa chuỗi đăng nhập kiểu TikTok, dải thói quen tự nấu 7 ngày, vòng tròn mục tiêu tuần, hệ thống 5 huy hiệu thành tích tự mở khóa và đồng bộ dữ liệu nấu ăn với đánh giá món
    * Nâng cấp phân tích tài chính trên trang Quản lý ngân sách và Lịch sử & Thống kê: mở rộng API lịch sử kế hoạch, thêm thẻ Định mức ngày hôm nay, biểu đồ vòng tròn đồng tâm 2 lớp Tốc độ đốt tiền (burn-rate), cụm 5 biểu đồ thống kê thuần SVG (Dự chi vs Thực chi, suy giảm ngân sách, cơ cấu nhóm thực phẩm, chi phí trung bình theo bữa, Top 5 món ăn) và ngăn Xem chi tiết từng lần mua
    * Phát triển Trợ lý AI Agent "Hỏi Bếp" (v1 & v2): tích hợp LLM (Gemini / Vertex AI / OpenAI), xây dựng API & dịch vụ Agent theo phiên tài khoản, bộ lọc phạm vi & chống ảo giác ID, tính năng tự động chuyển trang và thao tác trực tiếp trên web, biên soạn bộ tài liệu tri thức `tai-lieu-web/` tối ưu ~75% token và thiết kế giao diện khung chat AI mới
    * Nâng cấp cụm 3 nút thanh đầu trang (Thông báo, Cài đặt tự động lưu, Tài khoản), tích hợp hiệu ứng âm thanh tương tác Web Audio API 
    * Xây dựng và chuẩn hóa bộ 250 ảnh món ăn riêng biệt, cập nhật vào database và nối hiển thị trực tiếp từng món trên toàn bộ giao diện (Khám phá, Thực đơn hôm nay, Tổng quan, Đổi món)

### 4. Nguyễn Chí Vĩ
* MSSV : 25127549
* Git username: Nguyen Chi Vi
* Tổng lượng commit: 8
* Tóm tắt công việc/ đóng góp: 
    * Xây dựng phần nhập thông tin ở "Thiết Lập kế hoạch".
    * Xây dựng bước đầu tính năng đổi món (chưa phải bản cuối cùng nhưng có thể chạy được), đánh dấu món đã nấu, đánh giá món ăn, xem lịch sử món ăn đã nấu và đánh giá. 
    * Thêm tùy chọn cho người dùng có phượng tiện di chuyển hay không, có tủ lạnh hay không.
    * Thiết kế thuật toán để chọn cửa hàng S thông qua hàm Score(S), xây dựng thuật toán tính chi phí hiệu dụng của món hàng i ( C_eff(i) ).


### 5. Phạm Tiến Đạt
* Mssv : 25127034
* Git username: Pham Tien Dat, phamtiendat37-max
* Tổng lượng commit: 21
* Tóm tắt công việc/ đóng góp: 
    * Xây dựng cấu trúc database (`stores`, `store_items`) và chuẩn hóa dữ liệu thực tế cho 5 cửa hàng quanh khu vực ĐH Khoa học Tự nhiên
    * Phát triển thuật toán tính điểm khả thi cửa hàng $F(d,n)$ dựa trên khoảng cách và mức độ đáp ứng nguyên liệu cho tính năng đi chợ
    * Xây dựng giao diện Bento Box và logic theo dõi hạn sử dụng cho tính năng quản lý nguyên liệu tồn kho trong tủ lạnh (`pantry-inventory`)
    * Thiết kế lại giao diện và hoàn thiện nội dung trang giới thiệu (`about.html`) theo bố cục Bento Box cho hệ thống AI Assistant bếp sinh viên
    * Tham gia rà soát, đồng bộ và gộp code giữa các nhánh tính năng của nhóm (`feature/Dat`, `feature/Dung`)
    * Tham gia phân rã bài toán (problem decomposition) và đề xuất ý tưởng, định hướng giải pháp cho các bài toán con (sub-problems) cốt lõi của hệ thống trong giai đoạn thảo luận nhóm

### 6. Lê Minh Trí
* Mssv : 25127527
* Git username: Trí Lê, Trí Lê HCMUS
* Tổng lượng commit: 37 
* Tóm tắt công việc/ đóng góp: 
    * Thiết kế và xây dựng giao diện trang kết quả thực đơn: hiển thị tổng kết ngân sách, các tab thực đơn theo ngày và tính toán chi phí nấu ăn thực tế
    * Phát triển thuật toán tiền xử lý lọc nguyên liệu dị ứng phân theo vai trò: loại bỏ hoàn toàn nhóm món ăn nếu chất dị ứng ở vai trò chính; giữ lại món và tự động xóa nguyên liệu khỏi danh sách thành phần, công thức chế biến cũng như danh sách đi chợ nếu chất dị ứng ở vai trò phụ
    * Cập nhật logic bộ lập kế hoạch thực đơn, để đồng bộ và gợi ý bình thường các món có nguyên liệu dị ứng phụ sau khi đã lọc sạch thành phần đó
    * Xây dựng chế độ thiết lập "Không có tủ lạnh": tự động chuyển chu kỳ mua sắm từ mỗi 3 ngày sang mua hằng ngày và ẩn quản lý tồn kho nguyên liệu tươi sống cho phù hợp điều kiện sinh hoạt của sinh viên
    * Thiết kế lại và chuẩn hóa toàn bộ cơ sở dữ liệu món ăn và nguyên liệu từ đầu (reset dữ liệu cũ, loại bỏ trùng lặp và chuẩn hóa đơn vị đo lường, hạn sử dụng). 
    * Xây dựng cấu trúc cơ sở dữ liệu phân cấp 3 tầng: **10 nhóm nguyên liệu chính × 5 nhánh nguyên liệu cụ thể × 5 món ăn = 250 món ăn** (mỗi món chính đều đi kèm rau củ và tinh bột cân đối). 
    * Nghiên cứu và áp dụng tiêu chuẩn định lượng dinh dưỡng quân đội (~1.050 – 1.160 kcal/bữa chính) làm cơ sở tính toán khẩu phần, năng lượng, đạm, tinh bột và chất xơ cho toàn bộ 250 món ăn.

### 7.Nguyễn Trung Kiên
* Mssv : 25127397 
* Git username: The-Kice
* Tổng lượng commit: 10
* Tóm tắt công việc/ đóng góp: 
    * Review,feedback các chức năng trước khi nhóm trưởng gộp
    * Tester
    * Thuyết trình, làm/kiểm kê report. 
    * Tham gia xây dựng thuật toán của hệ thống
    * Review video thuyết trình
