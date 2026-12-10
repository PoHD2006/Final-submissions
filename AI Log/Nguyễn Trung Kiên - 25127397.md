# **Khai báo sử dụng AI** 

- **Google Antigravity (Claude Sonnet 4.6 / Gemini 3.8 Flash)**, truy cập từ ngày 16/11/2026 đến ngày 18/11/2026, prompt:
  - 16/11/2026: "Tôi đang cần viết hai chức đề xuất món ăn cho người dùng (sinh viên) ăn trong 1 hoặc nhiều ngày trên một webside. File tôi đã gửi gồm nhiều chức năng nhưng chức năng mà tôi cần là ở mục 2.1.1 và 2.1.3 . Hãy đọc hết folder 'Project AI Assistant', viết code dựa trên các file đã có và tuyệt đối không được chỉnh sửa bất kì chi tiết nào trong các file đã có, chỉ được tạo thêm file/folder mới để hoàn thành chức năng."
  - 17/11/2026: "Bây giờ tôi muốn 2 chức năng vừa được xây dựng sẽ là thuật toán chính chạy trong mục 'bữa ăn hôm nay'. Có thể chỉnh sửa các file cần thiết cho mục đích này và tôi muốn lúc chạy chương trình sẽ chạy với index.html"
  - 17/11/2026: "Tôi không muốn phải bấm nút 'Đề xuất lại theo 2.1.1 & 2.1.3' mới sử dụng chức năng, mà ngay khi người dùng chọn các thông tin cần thiết xong thì thuật toán đó sẽ chạy luôn."
  - 17/11/2026: "tôi ko muốn hiển thị baner này" (kèm ảnh chụp banner đăng ký tự đề xuất)
  - 18/11/2026: "Hiện tại cách tính này đang bị sai. 'Dự kiến mua thêm ngày 1' là số tiền đã chi để mua nguyên liệu cho ngày đó, 'Ngân sách còn lại (cả kỳ)' là số tiền còn lại sau khi trừ đi tiền mua nguyên liệu của các ngày trước đó, 'Hạn mức còn trong chu kỳ' phải là số tiền mà hôm đó có thể chi."
  - 18/11/2026: "hiện tại vẫn đang hoạt động sai, số tiền ghi trên banner không đúng với giá tiền trong mục 'Món ăn trong ngày'"
- Mục đích: 
  - Xây dựng, tối ưu hóa và tích hợp thuật toán đề xuất món ăn theo Tư duy tính toán (Computational Thinking) mục 2.1.1 (1 nguyên liệu chính cho cả ngày) và mục 2.1.3 (Xử lý sở thích theo chu kỳ 3 ngày) vào chức năng "Bữa ăn hôm nay" của trang web Bếp Sinh Viên.
  - Tự động hóa thuật toán chạy ngầm khi người dùng thiết lập kế hoạch, loại bỏ banner CTA thừa và chuẩn hóa công thức tính toán ngân sách, hạn mức chi tiêu từng ngày đồng bộ với danh sách món ăn hiển thị.
- Nội dung do AI hỗ trợ tạo ra:
  + Lập trình module thuật toán đề xuất món ăn `js/meal-suggest-engine.js` (xử lý logic 2.1.1, 2.1.3, co giãn định lượng dinh dưỡng và xoay tua nguyên liệu).
  + Tích hợp thuật toán vào backend `backend/application.py` (viết lại hàm `_generate()` và thêm hàm phân nhóm `main_food_group()`) để lưu thực đơn chuẩn hóa vào database SQLite.
  + Xây dựng bộ kiểm thử đơn vị tự động `tests/test_meal_suggest.py` (Python unittest) kiểm tra tính đúng đắn của thuật toán.
  + Thêm CSS `css/meal-suggest.css` để ẩn banner quảng cáo "Đăng ký tự đề xuất" theo yêu cầu người dùng.
  + Cập nhật công thức tính toán và hiển thị của 3 thẻ thống kê ngân sách cùng alert box trong `js/menu-ui.js` để số tiền hiển thị khớp 100% với tổng giá món ăn trong ngày và logic trừ dần chi phí các ngày trước.
- Nội dung do sinh viên tự thực hiện và cách chỉnh sửa, kiểm chứng:
  - Đọc và phân tích tài liệu đặc tả dự án (Report/file docx), xác định cụ thể yêu cầu thuật toán ở mục 2.1.1 và 2.1.3.
  - Trực tiếp kiểm thử giao diện và vận hành web từ `index.html` sang `dashboard.html`.
  - Phát hiện các điểm chưa hợp lý trong trải nghiệm người dùng và đưa ra yêu cầu cải tiến: chạy tự động không cần nút bấm thủ công, gỡ bỏ banner thừa gây vướng víu.
  - Phát hiện lỗi tính toán sai lệch giữa số tiền dự kiến mua trên banner với tổng giá tiền thực tế của các món ăn hiển thị trong ngày, từ đó chỉ đạo điều chỉnh lại cách tính ngân sách và hạn mức chi tiêu.
  - Kiểm tra và xác minh kết quả cuối cùng: thực đơn sinh ra tuân thủ đúng nguyên liệu chính theo ngày, món yêu thích xuất hiện đúng chu kỳ 3 ngày, số tiền hiển thị trên thẻ và banner hoàn toàn khớp với từng món ăn.
- Link đoạn chat: https://antigravity.google/chat/b4590572-13e8-4d66-8d6c-25fb44720335


- **Claude**: Haiku 5.5, truy cập 18h41 đến 18h55 ngày 05/11/2026, prompt:
  - (trước 18h41) "Tôi đang cần viết báo có về những đống góp của tôi cho nhóm học tập vào tuần này. Tôi được giao trách nhiệm review tính năng mà các thành viên khác trong nhóm đã làm trong tuần này. Feedback1.pdf là feedback cho lần đầu tiên, sau khi các thành viên trong nhóm chỉnh lại tính năng thì có Feekback2.pdf, sau đó thì tất cả mọi người đã hoàn thành nhiệm vụ của mình. Policies.pdf có chứa quy tắt để viết report, hãy dựa vào đó để làm."
  - 18h55: "chuyển thành file pdf"
- Mục đích: Viết báo cáo đúng với yêu cầu trong file Policies.pdf
- Nội dung do AI hỗ trợ tạo ra:
  + Cấu trúc nội dung báo cáo
  + Xuất báo cáo từ file .md sang .pdf
- Nội dung do sinh viên tự thực hiện và cách chỉnh sửa, kiểm chứng:
  - Chỉnh sửa nội dung báo cáo do AI gợi ý để báo cáo phản ánh đúng với công việc em đã làm
- Link đoạn chat: https://claude.ai/share/f7bd54aa-553a-4cb2-b6f8-28d16efd9002