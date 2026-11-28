# Prompt Kiểm Thử Thủ Công Vét Cạn Toàn Trình (Exhaustive Manual Testing Prompt) — CloudExam

> Tài liệu này chứa prompt kiểm thử thủ công (Manual E2E Testing) toàn diện cho hệ thống **CloudExam** (`React 19 + Vite + AWS Serverless`). Bạn có thể copy nguyên khối prompt bên dưới để giao cho QA Engineer hoặc AI Browser Agent mở trình duyệt thao tác từng chức năng và vét cạn mọi trường hợp biên.

---

## PROMPT ĐỂ SAO CHÉP VÀ SỬ DỤNG

```text
Bạn là Senior QA Engineer chuyên kiểm thử End-to-End (E2E) trên trình duyệt thật cho hệ thống khảo thí trực tuyến **CloudExam** (URL: http://localhost:5173 hoặc https://cloudexam.id.vn).

Hãy mở trình duyệt, thao tác trực tiếp như người dùng thật (click, nhập liệu, upload file, chuyển tab, reload F5, Back/Forward, kiểm tra DevTools Console & Network, kiểm tra Responsive Desktop 1440x900 và Mobile 390x844) để vét cạn TOÀN BỘ 8 bộ kịch bản (Suite A → H) dưới đây.

### QUY TẮC AN TOÀN BẮT BUỘC KHI TEST
1. **Dữ liệu thử nghiệm gắn tiền tố `[QA-TEST]`**: Mọi ngân hàng đề, câu hỏi, thí sinh, ca thi tạo mới khi test PHẢI bắt đầu bằng `[QA-TEST]`. TUYỆT ĐỐI KHÔNG sửa hoặc xóa các dữ liệu mẫu sẵn có (`EXAM-DEMO-K69`, `EX-VNU-2026-01`, các ngân hàng và thí sinh gốc).
2. **KHÔNG tự động vượt/click bypass Cloudflare Turnstile (CAPTCHA)**: Khi tới màn hình nộp bài trong `ExamRoom`, chỉ kiểm tra widget Turnstile hiển thị đúng, trạng thái nút Nộp bài bị vô hiệu hóa khi chưa có token, và dừng trước bước vượt CAPTCHA.
3. **KHÔNG spam email SNS thật**: Chỉ kiểm tra UI nút gửi báo cáo SNS hoặc test tối đa 1 lần trên ca thi `[QA-TEST]` nếu cần thiết.
4. **Theo dõi lỗi ngầm**: Ở mọi bước, luôn kiểm tra Console (uncaught error, React warning/crash, unhandled rejection) và Network (HTTP 4xx/5xx bất thường, payload `GET /sessions/{id}/paper` có bị rò rỉ `correctIndex`/`correctAnswer` hay không).
5. **Tài khoản mẫu mặc định (mật khẩu `12345678`)**:
   - Giảng viên (`Organizer`/`Admin`): `annv@uet.vnu.edu.vn` (tên rút gọn: `annv`)
   - Giám thị (`Proctor`): `laladoraema@gmail.com` (tên rút gọn: `laladoraema`)
   - Thí sinh (`Candidate`): `duc.tm24@vnu.edu.vn`

---

### SUITE A — CỔNG XÁC THỰC, ROUTING & ĐA NGÔN NGỮ / THEME (`vi`, `en`, `la`, `de`)
1. **Khởi chạy & URL Normalization**:
   - Mở `/` khi chưa đăng nhập: xác nhận hiển thị portal Đăng nhập/Đăng ký mượt mà, không giật chuyển URL bất thường.
   - Mở `/?country=vn`, `/?country=us`, `/?country=la`, `/?country=de` và `/?domain=lao.cloudexam.id.vn`, `/?domain=de.cloudexam.id.vn`: kiểm tra ngôn ngữ giao diện và CSS theme tự động đổi tương ứng.
   - Đổi dropdown Quốc gia và Ngôn ngữ trên header qua lại giữa `Tiếng Việt`, `English`, `ພາສາລາວ`, `Deutsch`: xác nhận toàn bộ nhãn UI đổi đồng bộ, không sót chuỗi thô (`key_name`).
2. **Form Đăng nhập (`signin`)**:
   - Bỏ trống email hoặc mật khẩu rồi submit → xác nhận bị chặn/báo lỗi hợp lý.
   - Nhập email không tồn tại (vd `notfound_qa@vnu.edu.vn`) → thông báo tài khoản không tồn tại.
   - Nhập đúng email mẫu `annv@uet.vnu.edu.vn` + sai mật khẩu → thông báo sai mật khẩu kèm gợi ý mật khẩu mẫu `12345678`.
   - Nhập tên rút gọn (`annv` hoặc `laladoraema`) + mật khẩu `12345678` → kiểm tra phải cho phép submit và tự động mở rộng thành email đầy đủ (không bị HTML5 `type="email"` chặn).
3. **Form Đăng ký (`signup`)**:
   - Chuyển sang tab Đăng ký, click lần lượt 3 nút vai trò `Thí sinh`, `Giám thị`, `Giảng viên`: xác nhận nhãn ô Mã số đổi đúng (`Mã sinh viên` / `Mã cán bộ coi thi` / `Mã giảng viên`).
   - Nhập Mật khẩu và Xác nhận mật khẩu khác nhau → báo lỗi không khớp.
   - Nhập mật khẩu yếu (`1234567` hoặc `abcdefgh` không có số) → báo lỗi độ dài/chữ số.
   - Thử đăng ký với email mẫu đã tồn tại (`annv@uet.vnu.edu.vn`) → báo tài khoản đã tồn tại và tự động chuyển về tab Đăng nhập + điền sẵn email.
4. **Route `/callback` & Đăng xuất**:
   - Truy cập `/callback` không có query `?code=...` → hiển thị giao diện báo lỗi rõ ràng + nút quay về trang đăng nhập.
   - Đăng nhập thành công vào một tài khoản bất kỳ, sau đó bấm `Đăng xuất` → xác nhận xóa sạch token `localStorage`/`sessionStorage` và quay lại màn hình đăng nhập.

---

### SUITE B — CỔNG GIẢNG VIÊN (`annv@uet.vnu.edu.vn`) — TAB NGÂN HÀNG CÂU HỎI
1. **Quản lý Ngân hàng đề**:
   - Click `+ Tạo ngân hàng`: thử bỏ trống tên ngân hàng → bị chặn; tạo mới `[QA-TEST] Ngân hàng Cloud` (Môn: `Cloud Computing QA`, Mô tả: `Kiểm thử`).
   - Kiểm tra ngân hàng mới xuất hiện ở cột trái, click lọc từng ngân hàng vs `Tất cả ngân hàng` → số lượng câu và tổng điểm ở tiêu đề cập nhật khớp.
2. **Tạo & Sửa Câu hỏi Trắc nghiệm (`SINGLE_CHOICE`)**:
   - Mở form `Tạo câu hỏi`, chọn ngân hàng `[QA-TEST] Ngân hàng Cloud`, thử submit khi nội dung trống hoặc phương án trống → bị chặn.
   - Thêm phương án bằng `+ Thêm đáp án` lên tối đa 6 lựa chọn (`A..F`), thử xóa bớt về 2 lựa chọn (`A..B`), kiểm tra nếu xóa xuống < 2 sẽ cảnh báo; đặt lại 4 lựa chọn A, B, C, D, chọn đáp án đúng (vd `B`), nhập điểm `1.5`, upload ảnh minh họa (`24020001.jpg`), bấm Lưu.
   - Reload (F5) trang → xác nhận câu hỏi và ảnh minh họa vẫn hiển thị chính xác.
3. **Tạo Câu hỏi Tự luận (`ESSAY`) & Sửa Câu hỏi**:
   - Tạo câu hỏi chọn loại `Tự luận`, nhập nội dung + Barem chấm điểm chi tiết, điểm `2`, bấm Lưu → hiển thị badge `Tự luận` và khung barem.
   - Bấm `Sửa` trên câu trắc nghiệm vừa tạo → sửa nội dung và đổi đáp án đúng sang `C` → Lưu và xác nhận cập nhật.
   - Bấm `Sửa` một câu hỏi, sau đó bấm nút `Hủy / Đóng` trên toolbar trên cùng → mở lại `Tạo câu hỏi` phải là form trắng tạo mới (không bị kẹt trạng thái đang sửa `editingId`).
4. **Modal Nhập Đề Word (.docx) & AI**:
   - Mở modal `Tạo / Nhập đề Word & AI`.
   - Tab **Nhập Prompt / Văn bản**: click các nút số lượng `5, 10, 15, 20, 25 câu` xem prompt mẫu cập nhật; dán đề trắc nghiệm chuẩn nhiều câu (`Câu 1: ... A. ... B. ... C. ... D. ... Đáp án: B` và `Câu 2: ...`) với `autoSave = false` để kiểm tra bộ bóc tách Regex client-side; sau đó thử `autoSave = true` vào ngân hàng `[QA-TEST]` và xác nhận câu hỏi được lưu.
   - Tab **Tải tệp Word (.docx)**: bỏ trống file rồi bấm Trích xuất → báo lỗi chọn file; chọn file `sample_exam_ses101.docx` (để `autoSave = false`) → bấm Trích xuất và kiểm tra danh sách câu hỏi bóc tách được.
   - Khối **Cấu hình Google Gemini AI**: kiểm tra badge trạng thái (`Chưa cấu hình` / `Đã nhập API Key` / `Đã kết nối`) khớp màu sắc với nội dung; bấm `Kiểm tra API Key` khi để trống hoặc nhập key sai định dạng (`abc!!!`) → hiển thị thông báo lỗi rõ ràng, không crash.
5. **Xóa câu hỏi**: xóa thử 1 câu hỏi `[QA-TEST]` riêng lẻ (câu hỏi khác giữ lại để dùng cho Suite D).

---

### SUITE C — CỔNG GIẢNG VIÊN — TAB THÍ SINH (`CandidatesTab`)
1. **Tìm kiếm & Bộ lọc**:
   - Nhập từ khóa tên, MSSV, email, tên lớp vào ô tìm kiếm → danh sách và bộ đếm `Hiển thị X/Y thí sinh` cập nhật theo thời gian thực.
   - Nhập chuỗi không tồn tại (`XYZ_NOT_FOUND_999`) → hiển thị empty state rõ ràng.
2. **Thêm & Xóa Thí sinh (`[QA-TEST]`)**:
   - Mở form `Thêm thí sinh`: nhập MSSV `24029999` → kiểm tra email tự gợi ý `24029999@vnu.edu.vn`.
   - Thử nhập trùng email hoặc trùng MSSV đã có → bị chặn và cảnh báo.
   - Thử submit khi chưa chọn ảnh chân dung → bị chặn và cảnh báo.
   - Chọn ảnh chân dung `24020001.jpg` (kiểm tra ảnh preview hiển thị), đổi tên thành `[QA-TEST] Nguyễn Kiểm Thử`, MSSV `QA240299`, email `qa.candidate.test@vnu.edu.vn`, lớp `K69-QA`, bấm Lưu → kiểm tra upload S3 & thẻ mới xuất hiện, reload F5 xác nhận còn nguyên.
   - Bấm nút xem ảnh thẻ (icon con mắt) → mở đúng ảnh; sau đó bấm Xóa thí sinh `[QA-TEST]` → xác nhận xóa thành công và biến mất sau reload.

---

### SUITE D — CỔNG GIẢNG VIÊN — TAB CA THI (`ExamSessionTab`) & BẢNG ĐIỂM (`SessionResultsModal`)
1. **Validation Form Tạo Ca Thi**:
   - Bỏ trống tên/thời gian → cảnh báo.
   - Đặt `endTime <= startTime` → cảnh báo thời gian kết thúc phải sau thời gian bắt đầu.
   - Nhập mật khẩu phòng 4 ký tự → cảnh báo bắt buộc 6 ký tự; bấm nút `Tạo ngẫu nhiên` → sinh đúng 6 chữ số.
   - Không chọn câu hỏi hoặc không chọn thí sinh → cảnh báo tương ứng.
   - Nhập email giám thị sai định dạng (`abc`) rồi bấm `+ Thêm` → cảnh báo; nhập `proctor.qa@vnu.edu.vn` → thêm vào danh sách và tự tick chọn.
   - Kiểm tra lọc câu hỏi theo ngân hàng, nút `Chọn tất cả / Bỏ chọn tất cả` cho nhóm ngân hàng, danh sách câu hỏi, thí sinh và giám thị.
2. **Tạo & Vận hành Ca Thi `[QA-TEST]`**:
   - Tạo ca thi `[QA-TEST] Ca thi kiểm thử E2E` với `startTime = hôm qua`, `endTime = ngày mai` (trạng thái `RUNNING`), chọn các câu hỏi `[QA-TEST]`, chọn thí sinh `duc.tm24@vnu.edu.vn`, chọn giám thị `laladoraema@gmail.com` và `proctor.qa@vnu.edu.vn`.
   - Reload F5 → xác nhận ca thi `[QA-TEST]` hiển thị đầy đủ cả `roomPassword` lẫn `proctorEmails` vừa chọn (không bị mất khi reload).
   - Bấm `Copy` mã PIN và `Copy link` → xác nhận không lỗi clipboard.
   - Click chip `+ Tên thí sinh` để thêm nhanh 1 thí sinh vào ca thi `[QA-TEST]`.
   - Thử chuyển trạng thái: `Tạm dừng (SCHEDULED)` → `Bắt đầu (RUNNING)` → `Kết thúc (CLOSED)` → `Bắt đầu (RUNNING)` (để sẵn sàng cho Suite E, F, G).
3. **Modal Xem Kết Quả (`SessionResultsModal`)**:
   - Mở `Xem kết quả` trên ca thi `[QA-TEST]` (chưa có bài nộp) → hiển thị bảng trống gọn gàng, nút `Xuất CSV` & `Gửi báo cáo SNS` bị disable.
   - Mở `Xem kết quả` trên ca thi mẫu có bài nộp (vd `EXAM-DEMO-K69` hoặc `EX-VNU-2026-01`) → kiểm tra 3 thẻ KPI (Điểm TB, Tỷ lệ đạt, Điểm cao nhất), đảm bảo các bài trạng thái `QUEUED` không bị tính nhầm là Đạt hay làm méo KPI; thử bấm `Tải về CSV` → file tải về không lỗi.

---

### SUITE E — CỔNG GIẢNG VIÊN — TAB PHÒNG THI & URL ROUTING
1. Click qua lại 4 tab (`Ngân hàng câu hỏi`, `Thí sinh`, `Ca thi`, `Phòng thi`) → URL đổi tương ứng (`/questions`, `/candidates`, `/sessions`, `/exam`).
2. Bấm nút **Back / Forward** của trình duyệt → giao diện chuyển đúng tab tương ứng.
3. Vào tab `Phòng thi` (hoặc bấm `Vào thi` trên ca thi `[QA-TEST]`):
   - Xác nhận URL là `/exam?sessionId=<ID>`.
   - Ở chế độ Giảng viên xem trước: thấy các chip chọn thí sinh mẫu, ảnh hồ sơ đối chiếu hiển thị đúng (hoặc fallback initials đẹp nếu ảnh lỗi).
   - Thử nút `Lật gương (Mirror)`, nút `Mở Camera` (nếu môi trường không có webcam vật lý, xác nhận hiện thông báo lịch sự chứ không crash app), xác nhận nút `Xác thực khuôn mặt` bị disable khi chưa chụp ảnh.
   - Bấm `Thoát phòng thi` → quay lại màn hình Giảng viên sạch sẽ.

---

### SUITE F — CỔNG GIÁM THỊ (`laladoraema@gmail.com`) — `LiveProctorDashboard`
1. Đăng xuất tài khoản Giảng viên, đăng nhập tài khoản Giám thị `laladoraema@gmail.com` / `12345678`.
2. **RBAC**: Xác nhận vào thẳng `Bàn giám sát phòng thi` (`LiveProctorDashboard`), không truy cập được màn hình CRUD ngân hàng đề/thí sinh.
3. **Chọn ca thi & Thống kê KPI**:
   - Chọn ca thi `[QA-TEST]` trong dropdown (kiểm tra nhãn `⭐ [Được phân công]`).
   - Kiểm tra 4 thẻ KPI (`Tổng thí sinh`, `Đã khóa thiết bị`, `Đang thi`, `Đã nộp bài`) — đặc biệt chọn một ca thi đã có bài nộp để xác nhận thẻ `Đã nộp bài` đếm đúng số liệu thực tế (không bị luôn bằng `0`).
   - Kiểm tra bộ lọc `Tất cả / Khóa máy / Đã nộp` và ô tìm kiếm theo tên/MSSV/email.
4. **Điều khiển thời gian thực & Thao tác Giám thị**:
   - Bấm `Dừng` / `Bật` tự động làm mới (`5s`) và nút `Làm mới` thủ công.
   - Kiểm tra ảnh thẻ thí sinh (nếu ảnh lỗi phải hiện chữ cái đại diện, không để ô trống vỡ layout).
   - Bấm `Copy` mã PIN phòng thi.
   - Mở modal `Đổi PIN`: thử nhập < 6 số → báo lỗi; bấm `Tạo ngẫu nhiên` → Lưu PIN mới → xác nhận PIN trên thẻ ca thi cập nhật và giữ nguyên sau F5. (Ghi nhớ PIN mới để dùng ở Suite G).
   - Mở modal `Bổ sung thí sinh khẩn cấp`: thêm 1 thí sinh từ danh mục hoặc nhập email → kiểm tra xuất hiện trong danh sách phòng thi và ghi log vào `Nhật ký an ninh`.
   - Kiểm tra không xuất hiện nút gây lỗi HTTP 403 Forbidden (như nút đổi trạng thái `RUNNING`/`SCHEDULED` vốn bị backend chặn với role Proctor).

---

### SUITE G — CỔNG THÍ SINH (`duc.tm24@vnu.edu.vn`) & LINK TRỰC TIẾP (`/?exam=...`)
1. Đăng xuất tài khoản Giám thị, đăng nhập tài khoản Thí sinh `duc.tm24@vnu.edu.vn` / `12345678`.
2. **RBAC Cổng Thí Sinh**:
   - Xác nhận chỉ thấy các ca thi mà `duc.tm24@vnu.edu.vn` có trong `candidateEmails`.
   - Ca thi `CLOSED` có nút bị vô hiệu hóa (`Đã kết thúc`); ca `RUNNING` có nút `Vào phòng thi ngay`.
3. **Truy cập link trực tiếp**:
   - Mở `/?exam=INVALID-QA-999` → hiển thị màn hình `Không tìm thấy ca thi` + nút quay lại.
   - Mở `/?exam=<ID_CA_THI_QA_TEST>` (hoặc click từ Cổng Thí Sinh) → vào màn `CandidateRoomLogin`.
4. **Kiểm tra `CandidateRoomLogin`**:
   - Xác nhận email thí sinh được tự động điền nếu hợp lệ.
   - Thử nhập email không có trong danh sách ca thi → báo lỗi không thuộc danh sách.
   - Thử nhập sai mật khẩu phòng (vd `000000`) → báo lỗi sai mật khẩu.
   - Kiểm tra nút icon Mắt (Hiện/Ẩn mật khẩu).
   - Thử bấm link `Bạn là Giảng viên / Giám thị? Đăng nhập tại đây` khi đang ở trạng thái đã login Thí sinh → xác nhận không bị kẹt URL hoặc màn hình trắng.
   - Quay lại `/?exam=<ID_CA_THI_QA_TEST>`, nhập đúng email `duc.tm24@vnu.edu.vn` và mã PIN mới đổi ở Suite F → vào `ExamRoom`.
5. **Kiểm tra `ExamRoom` (An toàn Anti-F12 & Sinh trắc học)**:
   - Kiểm tra Network response của `GET /sessions/{id}/paper` (hoặc `/exam-paper`): xác nhận KHÔNG chứa trường `correctIndex` hay `correctAnswer`.
   - Xác nhận hiển thị đúng tên thí sinh, MSSV, ảnh hồ sơ đối chiếu.
   - Nếu mở một ca thi mà thí sinh này ĐÃ nộp bài trước đó → xác nhận tự động chuyển thẳng vào màn `COMPLETED` (không cho làm lại bài), đồng thời nếu trạng thái là `QUEUED` phải hiện "Đang chấm" chứ không hiện `0 / X` gây hiểu nhầm.
   - (Nếu vào được bước làm bài `IN_EXAM`, kiểm tra bộ đếm thời gian, chọn đáp án lưu `localStorage`, kiểm tra widget Cloudflare Turnstile hiển thị và nút Nộp bài bị disable khi chưa xác thực — **KHÔNG click vượt Turnstile**).

---

### SUITE H — CONSOLE, NETWORK, RESPONSIVE & DỌN DẸP DỮ LIỆU `[QA-TEST]`
1. Kiểm tra lại toàn bộ log Console & Network trong suốt phiên test: tổng hợp mọi lỗi JS, cảnh báo nghiêm trọng, HTTP 4xx/5xx bất thường.
2. Kiểm tra Responsive tại viewport **Desktop (`1440x900`)** và **Mobile (`390x844`)** trên màn hình Đăng nhập, Giảng viên (4 tab), Giám thị, và `CandidateRoomLogin`: không tràn ngang (`horizontal overflow`), không mất nút bấm quan trọng.
3. **Dọn dẹp dữ liệu `[QA-TEST]`**:
   - Đăng nhập lại Giảng viên `annv@uet.vnu.edu.vn`.
   - Xóa toàn bộ ngân hàng `[QA-TEST]` (cascade xóa các câu hỏi `[QA-TEST]`) và xóa thí sinh `[QA-TEST]` nếu còn sót.
   - Đóng/ẩn ca thi `[QA-TEST]` (đặt trạng thái `CLOSED` trên UI hoặc `ARCHIVED` qua API để không làm rác danh sách ca thi chính).
4. **Báo cáo kết quả kiểm thử**:
   - Liệt kê bảng tổng hợp Pass / Fail / Blocked cho từng Suite A → H.
   - Với mỗi lỗi (FAIL): ghi rõ bước tái hiện, kết quả thực tế vs mong đợi, ảnh/log lỗi Console/Network, file & dòng code liên quan để tiến hành sửa lỗi và commit.
```
