# Ghi Chú Học Tập · Day 07 – From Data Governance to AI Governance

## 1. Khái niệm cốt lõi cần nhớ
- **AI Governance (Quản trị AI):** Hệ thống vai trò chịu trách nhiệm, chính sách, tiêu chuẩn đánh giá rủi ro và kiểm soát đo được cho toàn bộ vòng đời hệ thống AI (từ định hình đến thu hồi).
- **Data Governance vs AI Governance:** Data Governance (Ngày 3–6) bảo vệ dữ liệu khi nằm yên hoặc luân chuyển (catalog, chất lượng, phân loại, truy cập, cơ sở pháp lý). AI Governance mở rộng sang hệ thống biết học từ dữ liệu, trả lời theo xác suất, tự trôi theo thời gian (drift), khó giải thích và có thể gây hại quy mô lớn; do đó cần thêm kiểm định trước phát hành (`KIEM_DINH`) và giám sát sau phát hành (`GIAM_SAT`).
- **AI System Inventory (Danh mục AI):** Sổ tổng kê mọi hệ thống AI chính thức và Shadow AI, phân biệt với quy tắc viết tay cố định (`la_ai = KHONG`), gắn rõ loại quyết định (`HO_TRO` / `TU_DONG`), mức tác động nội bộ, người có quyền đảo quyết định và một Owner là chức danh nghiệp vụ.
- **Shadow AI:** Công cụ AI nhân viên tự ý dùng ngoài quy trình phê duyệt (extension lập trình, chatbot web miễn phí, trình dịch trực tuyến, app ghi âm họp). Nguyên nhân gốc thường là thiếu công cụ hợp lệ cho nhu cầu công việc thật.
- **Datasheet for Datasets:** Hồ sơ minh bạch 7 mục cho tập dữ liệu huấn luyện (động cơ, thành phần, thu thập, tiền xử lý và gán nhãn, mục đích được và không được dùng, phân phối, bảo trì), giúp ngăn dùng dữ liệu sai mục đích hoặc mang thiên lệch ẩn.
- **Protected Attributes & Proxy Variables (Thuộc tính được bảo vệ và Biến đại diện):** Giới tính, tuổi, tình trạng hôn nhân không đưa vào tập đặc trưng (`DAC_TRUNG`) nhưng bắt buộc giữ riêng ở tập `KIEM_DINH` để đo công bằng. Biến đại diện là cột tưởng vô hại nhưng đoán được thuộc tính nhạy cảm (đo bằng Cramér's V >= 0,20).
- **Risk Classification (Phân loại rủi ro theo luật vs Tác động nội bộ):** Theo Luật 134/2025/QH15 và NĐ 142/2026/NĐ-CP Điều 6 khoản 3, mức `CAO` chỉ áp khi hệ thống khớp đúng một mục cụ thể trong Danh mục QĐ 33/2026/QĐ-TTg; mức `TRUNG_BINH` áp khi người dùng có thể không nhận ra AI (Điều 9 NĐ 142); còn lại là `THAP`. Mức luật `THAP` vẫn có thể có tác động nội bộ `CAO`.

## 2. Bài học thực tế từ CaseCo và DriverFast
- **Nguồn gốc dữ liệu quyết định tính hợp pháp (`quyet-dinh-nguon.csv`):** Trong `2.600` hồ sơ DriverFast từ 4 nguồn, chỉ `S1B_APP` (`1.000` hồ sơ) có ô đồng ý riêng cho huấn luyện mô hình; sau khi lọc `23` hồ sơ phản đối còn `977` hồ sơ. `S1A_APP` (`900`), `S2_MOI_GIOI` (`450`, nhãn tương quan âm `-0.11`) và `S3_DOI_TAC` (`250`) đều bị loại.
- **Thiên lệch ẩn trong nhãn lịch sử:** Trên `977` hồ sơ `S1B_APP`, ứng viên nữ có điểm test cao hơn nam (`75.4` vs `73.2`) nhưng duyệt thấp hơn (`48%` vs `54%`, tỷ số `0.88`); nhóm `50+` chỉ chiếm `4%` và tỷ số duyệt `0.77` (`42%` vs `55%`); khu vực `TINH_LAN_CAN` chỉ đạt tỷ số `0.66` (`38%` vs `57%`) dù điểm test `73.0` gần bằng `73.6`. Huấn luyện trực tiếp trên nhãn này sẽ tự động hóa bất công lịch sử.
- **Bẫy biến đại diện và dữ liệu thiếu:** Xóa `gioi_tinh` và `tuoi` vẫn không làm mô hình sạch vì `ten_dem` (từ `ho_ten`) có Cramér's V `= 1.00` với giới tính, `thiet_bi` có V `= 0.33` với tuổi, và tình trạng thiếu `nam_kinh_nghiem` (Nữ thiếu `25%`, Nam thiếu `3%`) có V `= 0.30` với giới tính. Vì vậy nhóm kết luận `CHUA_DUNG_DUOC` cho tới khi đạt điều kiện `Y5` và `Y6`.
- **Phân biệt tác động nội bộ và mức luật ở CaseCo:** `A05`, `A08`, `A10`, `A11` đều xếp `THAP` theo Luật 134/QĐ 33/2026 nhưng có tác động nội bộ `CAO`, bắt buộc ghi vào `risk-register.csv` kèm kiểm soát cụ thể và người đảo quyết định.
- **Shadow AI là rủi ro cao nhất:** Trên bản đồ nhiệt 5×5 của CaseCo, rủi ro điểm cao nhất là `R08` (`A12` tiện ích lập trình dán chuỗi DB, điểm `25/25`) và `R09` (`A13` dán SĐT khách vào web miễn phí, điểm `20/25`). Giải pháp là cơ chế (danh mục + công cụ duyệt thay thế + chính sách 1 trang + tự báo không phạt), không phải cấm suông.

## 3. Các sai lầm phổ biến cần tránh
- Gán `owner` trong danh mục AI, sổ rủi ro hoặc yêu cầu kiểm được cho `Data Engineering` hay `IT` (đây là Custodian, không phải Business Owner).
- Xóa sạch mọi thuộc tính nhạy cảm khỏi mọi nơi rồi kết luận mô hình công bằng (làm mất khả năng kiểm định công bằng ở Ngày 10).
- Dùng ngôn từ mơ hồ làm yêu cầu kiểm soát ("AI phải công bằng", "tăng cường nhận thức") mà thiếu chỉ số, ngưỡng số, dữ liệu đo và tần suất.
- Xếp mức `CAO` theo luật chỉ vì thấy hệ thống quan trọng mà không đối chiếu đúng mục trong Danh mục QĐ 33/2026/QĐ-TTg.
- Trộn nhóm rủi ro AI tạo sinh (`NIST AI 600-1`) với đặc tính chung (`RMF_`) cho cùng một hệ thống không phù hợp bản chất công nghệ.

## 4. Câu hỏi tự kiểm sau Day 07
1. Tại sao hai hệ thống cùng là `CO` trong danh mục AI (`A10` DriverFast và `A06` Chatbot CSKH) lại có bộ nhóm rủi ro NIST khác nhau (`RMF_` vs `600-1`) và mức rủi ro theo Luật 134 khác nhau (`THAP` vs `TRUNG_BINH`)?
2. Tại sao sau khi bỏ `S1A_APP`, `S2_MOI_GIOI`, `S3_DOI_TAC` và lọc `23` hồ sơ phản đối ở `S1B_APP`, nhóm vẫn kết luận `CHUA_DUNG_DUOC` cho `DriverFast`?
3. Nếu bỏ `ho_ten`, `gioi_tinh`, `tuoi` nhưng giữ `thiet_bi` và `nam_kinh_nghiem`, mô hình tuyển dụng vẫn có thể phân biệt đối xử qua cơ chế nào?
4. Trong `4` công cụ Shadow AI của CaseCo (`A12–A15`), công cụ nào có điểm rủi ro cao nhất và tại sao lệnh cấm tuyệt đối không kèm công cụ thay thế lại thất bại?
5. Hai giai đoạn nào của vòng đời AI không được kiểm soát cũ của Ngày 3–6 bảo vệ, và hai kiểm soát mới `M1`, `M2` giải quyết khoảng trống gì?
