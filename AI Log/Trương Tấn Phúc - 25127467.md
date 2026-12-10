# **Khai báo sử dụng AI**

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 23h21 ngày 01/11/2026 (tiếp tục triển khai lúc 15h59 ngày 02/11/2026).
* Prompt sử dụng khi bắt đầu:
    * `"Trước khi chỉnh sửa dự án website, hãy: 1. Đọc và phân tích cấu trúc thư mục hiện tại. 2. Xác định dự án đang sử dụng Framework và Library nào. 3. Kiểm tra package.json để biết các Dependency chính. 4. Xác định những file liên quan trực tiếp đến tính năng tôi yêu cầu..."`
    * Tiếp theo chọn kiến trúc và yêu cầu triển khai: `"# TASK: Build Login/Register Authentication for Existing Vanilla JS Website ..."` (Modal Đăng nhập/Đăng ký, Node.js + Express, SQLite, `bcryptjs`, `express-session`, CSRF protection, rate limit, kiểm thử CSRF/Session và đẩy lên nhánh `feature/Phuc`).
* Mục đích sử dụng: Khảo sát mã nguồn ban đầu và áp dụng quy trình Phased Vibe-Coding để xây dựng hoàn chỉnh tính năng Đăng nhập, Đăng ký, Đăng xuất cho dự án.
* Nội dung do AI tạo: Các tệp backend và cấu hình `server.js`, `db.js`, `package.json`, `package-lock.json`, `.env.example`, `.gitignore`; tích hợp giao diện auth modal và xử lý phiên trong `index.html`, `about.html`, `styles.css`, `script.js`; các script kiểm thử API/SQLite, vòng đời CSRF/Session và headless Microsoft Edge; cập nhật `PROGESS.md`.
* Nội dung tự thực hiện và sửa / kiểm chứng: Tự rà soát và duyệt đề xuất kiến trúc trước khi AI viết code; trực tiếp cài đặt Node.js LTS lên máy Windows; kiểm tra các bài test CSRF/Session và yêu cầu tạo nhánh `feature/Phuc` theo từng commit riêng biệt.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 01/11–02/11/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 23h17 ngày 02/11/2026 (chỉnh sửa & xử lý sự cố trong ngày 03/11/2026).
* Prompt sử dụng khi bắt đầu:
    * `"hiện tại thì ở giao diện người dùng ở phần frontend thì font chữ đang bị lỗi khá nhiều, phần này la do font chữ mà ta đã xác định ở file agent.md đúng ko"` -> `"ok nhóm tôi đã thống nhất rồi và nhánh tôi sẽ đảm nhận luốn vai trò hotfix font chữ..."`
    * Tiếp theo điều chỉnh UI và debug báo lỗi của reviewer: `"ở giao diện frontend phần đăng ký hay đăng nhập, ở phần nhấp mặt khẩu thì có nút hiện mặt khẩu, lúc nhấn vào thì hiện icon con khỉ, hãy chỉnh lại thành icon hình mắt gạch chéo"` và `"Hãy điều tra và sửa vấn đề Đăng ký/Đăng nhập của dự án Smart Budget Meal Planner dựa trên mã nguồn hiện tại và ảnh Console đính kèm."`
* Mục đích sử dụng: Sửa lỗi dính dấu tiếng Việt trên giao diện (bổ sung `Segoe UI`, nới `letter-spacing: -0.015em`, `line-height: 1.15`), chuẩn hóa icon ẩn/hiện mật khẩu thành SVG và điều tra nguyên nhân reviewer chạy sai cổng qua VS Code Live Server (`5500`) thay vì Express (`3001`).
* Nội dung do AI tạo: Cập nhật CSS/JS trong `styles.css`, `script.js` (`EYE_ICON_SVG`, `EYE_SLASH_ICON_SVG`, `parseApiResponse`, `getAuthErrorMessage`), cập nhật quy chuẩn font trong `AGENTS.md` và tiến độ trong `PROGESS.md`.
* Nội dung tự thực hiện và sửa / kiểm chứng: Thảo luận thống nhất phạm vi hotfix với nhóm; tự chạy `npm.cmd start` kiểm tra trực tiếp hiển thị dấu tiếng Việt và nút hiện/ẩn mật khẩu; yêu cầu dừng push để kiểm tra local trước, thực hiện `git reset --hard` khi điều tra xong lỗi cổng `5500` và rà soát lại commit `da sua icon` trước khi đẩy lên `feature/Phuc`.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 02/11–03/11/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 16h32 ngày 04/11/2026.
* Prompt sử dụng khi bắt đầu: `"đọc và phân tích file tôi gửi cho bạn, ở phần 3.submission hãy giúp tôi viết 1 development report dựa trên những gì tôi đã prompt (ngoại trừ các prompt push code, chỉ tính các prompt mang tính xây dựng tính năng log in)"` *(kèm yêu cầu tạo `README.md` và `AI usage.md` đúng cấu trúc mẫu tiếng Anh).*
* Mục đích sử dụng: Tổng hợp chuỗi prompt xây dựng tính năng thành báo cáo phát triển kỹ thuật (Development Report) và tạo tệp khai báo ngắn `AI usage.md` đúng yêu cầu nộp bài Lab 04.
* Nội dung do AI tạo: `DEVELOPMENT_REPORT.md` (kèm sơ đồ Mermaid), `README.md` (tiếng Anh) và `AI usage.md`.
* Nội dung tự thực hiện và sửa / kiểm chứng: Đọc đối chiếu từng phần với ảnh đề bài nộp; tự điền thời gian truy cập thực tế và kiểm tra phạm vi thư mục đồng bộ trước khi nộp.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 04/11/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 23h31 ngày 15/11/2026 (tiếp tục rebase lúc 08h11 ngày 17/11/2026).
* Prompt sử dụng khi bắt đầu: `"tôi mới vùa pull code từ main về và hiện tại thì đang bị conflict khá nhiều, hãy tóm tắt các conflict ayas để tôi ra quyết định tiếp theo"` -> chọn phương án 1 (`git rebase`) -> `"pull nhánh feature/Dung về và rebase lại sao cho giữa đc tính năng đăng nhặp như hiện tại và kiểm tra xác thực tính toàn vẹn"`.
* Mục đích sử dụng: Giải quyết xung đột hợp nhất mã nguồn từ `origin/main` và `feature/Dung`, giữ nguyên tính năng xác thực khi nhóm chuyển nền tảng từ Node.js/Express sang Python stdlib (`run_local.py`) và SQLite (`var/auth.sqlite3`).
* Nội dung do AI tạo: Báo cáo phân tích conflict, thực hiện `git merge --abort` + `git rebase`, đồng bộ tính năng xác thực vào kiến trúc mới (`login.html`, `js/account.js`, `backend/accounts.py`, `run_local.py`) và chạy kiểm thử xác thực `test_auth_integrity.py` (16/16 PASS).
* Nội dung tự thực hiện và sửa / kiểm chứng: Xem danh sách file conflict do AI phân tích để tự chọn chiến lược rebase tuyến tính; kiểm tra lại cách khởi chạy máy chủ mới (`python -B run_local.py` thay cho `npm.cmd start`) và thử đăng nhập tài khoản demo trực tiếp trên trình duyệt.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 15/11–17/11/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 09h29 ngày 17/11/2026.
* Prompt sử dụng khi bắt đầu:
    * `"Hãy triển khai hoàn chỉnh tính năng Quên mật khẩu bằng OTP gửi qua email bằng Resend, tích hợp vào giao diện đăng nhập hiện tại trong ảnh đính kèm."`
    * Tiếp theo kiểm tra và sửa lỗi giao diện: `"Hãy kiểm tra và sửa lỗi viền focus trong toàn bộ popup Quên mật khẩu, dựa trên các ảnh đính kèm..."`
* Mục đích sử dụng: Xây dựng luồng Quên mật khẩu 4 bước gửi OTP 6 chữ số qua Resend email bằng Python stdlib (`urllib.request`, không cài dependency ngoài) và sửa triệt để lỗi viền focus đè nút bấm trong modal.
* Nội dung do AI tạo: Tạo mới `backend/password_reset.py`; cập nhật `backend/accounts.py`, `run_local.py` (`/api/account/reset-request`, `reset-verify`, `reset-password`), `login.html`, `js/login.js`, `js/account.js`, `.env.example`, `.gitignore`, `README.md` và CSS scoped `.modal-card` trong `css/style.css`; kiểm thử 24/24 ca Password Reset.
* Nội dung tự thực hiện và sửa / kiểm chứng: Trực tiếp kiểm thử luồng modal trên trình duyệt, chụp 5 ảnh lỗi viền focus để AI sửa dứt điểm; tự kiểm tra thay đổi và chỉ định danh sách 10 commit cụ thể trước khi push lên `feature/Phuc`.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 17/11/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 13h01 ngày 25/11/2026 (triển khai lúc 13h57 ngày 25/11/2026).
* Prompt sử dụng khi bắt đầu:
    * `"Mình vừa pull code mới và chưa cho agent nào phân tích. Mình muốn thêm tính năng 'Tiếp tục với tư cách khách' (Continue as guest) cho Bếp Sinh Viên. Ở bước này CHỈ PHÂN TÍCH VÀ ĐỀ XUẤT, KHÔNG sửa file, KHÔNG commit, KHÔNG chạy seed/migration."`
    * Sau khi chốt phương án: `"Triển khai tính năng 'Tiếp tục với tư cách khách' cho Bếp Sinh Viên theo các quyết định đã chốt dưới đây..."` (`1C / 2A / 3B / 4A / 5A / 6A`).
* Mục đích sử dụng: Cho phép người dùng trải nghiệm ngay đầy đủ chức năng lập kế hoạch trong 24 giờ không cần tạo tài khoản trước (giới hạn quota 5 lượt geocode / 5 lượt tìm phương án, cô lập quyền, dọn khách hết hạn và nâng cấp sang tài khoản chính thức giữ nguyên toàn bộ kế hoạch).
* Nội dung do AI tạo: Cập nhật `backend/accounts.py` (tự động migrate cột khách và bảng `guest_quotas`), thêm `purge_accounts()` trong `backend/application.py`, cấu hình API/rate-limit/403/429 trong `run_local.py`, thêm UI chế độ khách và nâng cấp tài khoản trên `login.html`, `js/login.js`, `js/app.js`, `css/style.css`, và cập nhật `PROGESS.md`.
* Nội dung tự thực hiện và sửa / kiểm chứng: Đọc báo cáo phân tích hiện trạng của AI để trực tiếp quyết định cả 6 phương án nghiệp vụ (`1C/2A/3B/4A/5A/6A`), khóa chặt phạm vi để không ảnh hưởng thuật toán thành viên khác và tự kiểm thử thực tế luồng khách tại `http://127.0.0.1:8000`.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 25/11/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 19h02 ngày 28/11/2026.
* Prompt sử dụng khi bắt đầu:
    * `"Nhiệm vụ: viết và chạy test cho các tính năng mới trên nhánh feature/Phuc (chế độ khách + phần tích hợp với code vừa rebase từ origin/feature/Dung). Test nào fail thì tìm nguyên nhân và sửa theo đúng phân loại ở mục 4. Không commit, không push."`
    * Tiếp theo lúc `19h51`: sửa căn hàng tick box trong popup "Đánh dấu đã nấu nhiều món", đổi nhãn `"Chọn tất cả"`, phân tích lỗi ô chọn trắng chữ trắng ở chế độ tối và chọn `"Bộ 2 — Đá Phiến Ấm & Trà Xanh"`.
* Mục đích sử dụng: Xây dựng bộ kiểm thử tự động trong thư mục `tests/` chạy trên DB tạm, phát hiện và vá lỗi thứ tự xóa dữ liệu khách, sửa lỗi hiển thị checkbox và đồng bộ bảng màu Dark Mode dễ đọc, đủ độ tương phản.
* Nội dung do AI tạo: Tạo bộ kiểm thử `tests/` (`TESTING.md`, `run.py`, `_helpers.py`, `test_guest_mode.py`, `test_guest_integration.py`, `guest-ui.test.cjs`), sửa thứ tự `purge_accounts` trong `backend/accounts.py`, sửa `.batch-item-row` trong `css/menu.css` và `js/menu-ui.js`, triển khai Bộ 2 Dark Mode trên `css/style.css`, `css/menu.css`, `css/setup-extra.css`, `css/dashboard.css`, và cập nhật `PROGESS.md`.
* Nội dung tự thực hiện và sửa / kiểm chứng: Trực tiếp trải nghiệm giao diện nền tối để phát hiện và chụp ảnh lỗi ô chọn trắng mất chữ cùng lỗi lệch tick box; xem trước và lựa chọn trực tiếp phương án bảng màu Bộ 2 trong 3 đề xuất do AI tạo.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 28/11/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 02h14 ngày 29/11/2026 (nâng cấp qua các đợt ngày 29/11/2026 và 01/12/2026).
* Prompt sử dụng khi bắt đầu:
    * `"Triển khai tính năng 'Bảng trợ giúp người mới' (onboarding) cho Bếp Sinh Viên trên nhánh feature/Phuc..."`
    * Các lượt nâng cấp tiếp theo: rebase lên `origin/feature/Dung`, chuyển linh vật sang phải bong bóng, tự động chuyển Bước 2→3 sau khi xác nhận vị trí, thêm Bước 8 `"Điều chỉnh bảng kế hoạch"` kèm 3 pop-up callout, cuộn về đầu trang khi đóng hộp chúc mừng pháo hoa, khóa cuộn thông minh theo form Tủ lạnh/Dinh dưỡng/Phương tiện từ `main` (tự bỏ qua Bước 6 khi Không tủ lạnh), và bổ sung nút `"Quay lại"`.
* Mục đích sử dụng: Xây dựng hệ thống hướng dẫn tương tác trực tiếp 9 bước giúp người mới lập được kế hoạch ăn uống đầu tiên mà không khóa thao tác nhập liệu thật, kèm hiệu ứng spotlight và hộp chúc mừng pháo hoa canvas thuần.
* Nội dung do AI tạo: Tạo mới độc lập `js/onboarding.js` và `css/onboarding.css`, thêm thẻ nạp tối thiểu vào `dashboard.html`, bổ sung kiểm thử trong `tests/`, chạy kiểm thử trình duyệt thật Edge Headless ở 1280px/768px/360px (Sáng/Tối) cùng hồi quy `tests/run.py` (`31/31 Python + 8/8 UI PASS`) và cập nhật `PROGESS.md`.
* Nội dung tự thực hiện và sửa / kiểm chứng: Cung cấp ảnh thiết kế từng trang làm mẫu đối chiếu; tự trải nghiệm từng bước để phát hiện nhu cầu quay lại bước trước, tự chuyển bước khi xác nhận vị trí và nâng cấp cho khớp form mới sau khi kéo code từ `main`; kiểm tra diff trước khi duyệt AI commit & push lên `feature/Phuc`.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 29/11–01/12/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 20h31 ngày 29/11/2026.
* Prompt sử dụng khi bắt đầu: `"Triển khai tính năng 'Đặt lại mật khẩu tài khoản' bên trong ngăn Tài khoản cá nhân cho tài khoản chính thức trên nhánh feature/Phuc. Mình đã duyệt yêu cầu, không cần xin xác nhận lại. Không commit, không push."`
* Mục đích sử dụng: Cho phép tài khoản chính thức đổi mật khẩu trực tiếp trong ngăn Tài khoản bằng mật khẩu cũ hoặc mã OTP 6 chữ số qua Resend email, đồng thời giữ phiên đang dùng và thu hồi ngay toàn bộ phiên ở các thiết bị khác.
* Nội dung do AI tạo: Thêm `change_password()` trong `backend/accounts.py`, mở rộng `reset_password(..., keep_token_hash, reject_same_password)` trong `backend/password_reset.py`, thêm route `/api/account/change-password` & cờ `in_app` trong `run_local.py`, modal 2 tab `<dialog>` trong `js/topbar-account.js` và `css/topbar-account.css`, sửa selector nút submit trong `js/app.js`, cùng kịch bản kiểm thử đa phiên và Edge Headless.
* Nội dung tự thực hiện và sửa / kiểm chứng: Đính kèm ảnh chụp ngăn tài khoản cá nhân để xác định đúng vị trí đặt nút; chỉ rõ yêu cầu kỹ thuật tách HTTP 400/401 và cảnh báo `querySelector('button')` trong `#profile-form` của `js/app.js`; tự kiểm tra hoạt động lưu tên hiển thị và modal đổi mật khẩu.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 29/11/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 00h09 ngày 02/12/2026.
* Prompt sử dụng khi bắt đầu: `"Nhiệm vụ: CHỈ PHÂN TÍCH VÀ BÁO CÁO nguyên nhân gây ra lỗi ở bước 'Tìm phương án' như trong ảnh đính kèm. TUYỆT ĐỐI KHÔNG sửa code, KHÔNG sửa DB, KHÔNG commit, không cập nhật PROGESS.md ở bước này."`
* Mục đích sử dụng: Đọc và truy vết luồng Frontend–Backend (`js/setup-extra.js`, `js/setup-service.js`, `js/suggestion-ui.js`, `js/onboarding.js`) để xác định chính xác nguyên nhân gây kẹt thông báo lỗi lưu và cảnh báo đổi trạng thái máy chủ mà không sửa nhầm code của thành viên khác.
* Nội dung do AI tạo: Báo cáo phân tích kỹ thuật chỉ rõ file/hàm/dòng code gây ra `saveFlow.blocked` (`baselineVersion` lệch với server version) và đề xuất phương án xử lý theo đúng ranh giới phân công trong `AGENTS.md` (không chỉnh sửa mã nguồn trong repo).
* Nội dung tự thực hiện và sửa / kiểm chứng: Trực tiếp gặp lỗi khi thử nghiệm tính năng Tìm phương án, chụp lại ảnh màn hình làm bằng chứng và đọc báo cáo truy vết để phối hợp sửa đúng phần sở hữu trong nhóm.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 02/12/2026).

### **Google Antigravity IDE**: Gemini, Google, truy cập vào 22h41 ngày 07/12/2026.
* Prompt sử dụng khi bắt đầu: `"Nhiệm vụ: Phân tích toàn bộ thay đổi mới vừa pull từ nhánh main để nắm chính xác những tính năng hệ thống HIỆN ĐANG CÓ và CHƯA CÓ, sau đó thiết kế và làm mới hoàn toàn giao diện Trang chủ cho đúng thực tế hệ thống, đẹp mắt, cân đối màu sắc và hiệu ứng. Không commit, không push."`
* Mục đích sử dụng: Đối chiếu lại toàn bộ code thực tế từ `origin/main` để loại bỏ các phần mô tả sai/đã bỏ (`#premium`, quét hóa đơn, chất xơ/vitamin, nút neo chết), đồng bộ đúng các tính năng đang hoạt động (77 món, trợ giúp 9 bước, Có/Không tủ lạnh, Tổng quan 4 tầng + 5 biểu đồ, Hỏi Bếp, Khách 24h, OTP) và thiết kế lại toàn diện Trang chủ.
* Nội dung do AI tạo: Viết lại `index.html`, `css/home.css`, `js/home.js`, `js/home-effects.js`, cập nhật `PROGESS.md`, chạy kiểm tra liên kết/tài nguyên/cú pháp JS và kiểm thử trình duyệt thật Edge Headless tại 1280px, 768px, 360px + `prefers-reduced-motion` (gồm cả sửa lỗi kế thừa màu tiêu đề `.explore-hero h1` dùng chung `css/home.css` với `kham-pha-mon-an.html` và `login.html`).
* Nội dung tự thực hiện và sửa / kiểm chứng: Lập bảng đối chiếu rõ các phần phải bỏ và phải giữ từ code thực tế của nhóm sau khi pull `main`; kiểm soát phạm vi file sửa không chạm vào `var/*.sqlite3` đang có conflict merge dở, xem ảnh chụp kết quả ở các kích thước và yêu cầu tổng hợp lại file `AI_Log.md` theo đúng định dạng nộp bài.
* Lịch sử đoạn chat: Phiên làm việc trực tiếp trên Google Antigravity IDE (Conversation ID: `46f0d86f-7d09-4d4f-b5a9-5f7ce7c97fde`, lưu nhật ký cục bộ ngày 07/12/2026).
