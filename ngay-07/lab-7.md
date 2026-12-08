# Lab 7: ghi chép cá nhân

**Nhóm:** Bùi Đặng Nhật Nguyên · 2A202603937 (@double-n-021 · Cá nhân)   **Thành viên có mặt:** Bùi Đặng Nhật Nguyên (@double-n-021)

## Bốn câu hỏi trọng tâm
1. **Nguồn dữ liệu nào được cân nhắc lâu nhất trước khi quyết định? Điều gì làm chốt phương án?**  
   Điểm cân nhắc lâu nhất là **`S1A_APP`** (900 hồ sơ, `rho = +0.42`) và **`S1B_APP`** (1.000 hồ sơ, `rho = +0.40`). `S1A_APP` có tương quan năng lực tốt nhất (`+0.42`), nếu loại sẽ mất gần nửa dữ liệu ứng tuyển tự nộp; tuy nhiên điều khoản 2023–2024 chỉ ghi chung *"cải thiện dịch vụ"*, không có ô đồng ý riêng cho huấn luyện mô hình theo Luật BVDLCN 91/2025 Điều 9, nên chốt **`LOAI` `S1A_APP`**, `LOAI` `S2_MOI_GIOI` (`rho = -0.11`, không đồng ý) và `LOAI` `S3_DOI_TAC` (chỉ chuyển giao để vận hành đội xe cũ). Chỉ giữ **`S1B_APP` theo mức `DUNG_CO_DIEU_KIEN`** và lọc bỏ `23` hồ sơ có `phan_doi_huan_luyen = co` (còn `977` hồ sơ).

2. **Số liệu nào trong `ket-qua/so-lieu-datasheet.md` gây bất ngờ nhất, và nó thay đổi quyết định nào?**  
   Hai số liệu gây bất ngờ nhất là tỷ số tỷ lệ duyệt theo `khu_vuc` chỉ đạt **`0.66`** (`TINH_LAN_CAN` duyệt `38%` so với `NOI_THANH` `57%` dù điểm test gần bằng nhau: `73.0` vs `73.6`) và tỷ lệ thiếu `nam_kinh_nghiem` ở **Nữ là `25%` so với Nam `3%`** (Cramér's V `= 0.30`). Các con số này khiến kết luận chốt là **`CHUA_DUNG_DUOC`** cho huấn luyện mô hình sản phẩm, đưa `khu_vuc` vào `KIEM_DINH`, tạm `BO` `nam_kinh_nghiem` và bổ sung 2 điều kiện đo được `Y5`, `Y6` trong `ngay-07/yeu-cau-kiem-duoc.csv`.

3. **Bỏ cột `gioi_tinh` có làm mô hình hết thiên lệch theo giới không? Dẫn một con số để trả lời.**  
   **Không.** Ngay cả khi bỏ trực tiếp cột `gioi_tinh`, mô hình vẫn học được giới tính thông qua các biến đại diện (proxy), rõ nhất là `ten_dem` tách từ `ho_ten` có Cramér's V với giới tính bằng **`1.00`** và trạng thái bị trống của cột `nam_kinh_nghiem` có Cramér's V bằng **`0.30`** (Nữ thiếu `25%`, Nam thiếu `3%`). Đồng thời, bắt buộc giữ riêng `gioi_tinh` ở cột quyết định `KIEM_DINH` để có thể đo lường công bằng sau huấn luyện.

4. **Hệ thống nào có mức theo luật (NĐ 142) khác xa tác động nội bộ? Mục nào của Danh mục QĐ 33/2026 phải đọc kỹ phạm vi mới chốt được?**  
   Bốn hệ thống **`A05` (Phát hiện gian lận)**, **`A08` (SafeScore)**, **`A10` (DriverFast)** và **`A11` (FaceCheck)** đều có tác động nội bộ **`CAO`** (ảnh hưởng trực tiếp tới việc làm, thu nhập, quyền mở ca của tài xế/ứng viên) nhưng mức rủi ro theo Luật 134/2025 và NĐ 142/2026 chỉ xếp **`THAP`**. Phải đọc kỹ phạm vi **`mục VI.5`** (chấm điểm hồ sơ chỉ áp dụng cho quản lý nhà nước, dịch vụ công thuộc Bộ Xây dựng) và **`mục VI.6`** (nhận diện sinh trắc học thời gian thực chỉ áp tại đầu mối giao thông công cộng để xử lý vi phạm) trong Danh mục QĐ 33/2026/QĐ-TTg để không xếp nhầm `A10` hay `A11` thành `CAO` theo luật, trong khi vẫn giữ quản trị rủi ro cao trong nội bộ tại `ngay-07/risk-register.csv`.

## Ghi nhận rà soát các gợi ý từ trợ lý AI (theo quy định `RULES.md`)
- Mọi phân tích sơ bộ, gợi ý ánh xạ kiểm soát (`vong-doi.csv`), đối chiếu sự cố (`su-co.csv`), phân loại Shadow AI (`khao-sat-phan-loai.csv`), nhận diện rủi ro (`risk-register.csv`) và bản thảo datasheet/charter có sự hỗ trợ tổng hợp của trợ lý AI đã được đối chiếu trực tiếp với:
  1. Dữ liệu thực tế và số liệu xuất tự động từ `scripts/kiem_datasheet.py` tại `ket-qua/so-lieu-datasheet.md` (100% số liệu `977`, `0.66`, `0.77`, `0.88`, `1.00`, `0.33`, `0.30`, `25%` vs `3%`, `-0.11`, `+0.40` khớp tuyệt đối).
  2. Quy định pháp lý và tiêu chí trong `du-lieu/nguon-du-lieu.csv`, `du-lieu/su-co.csv`, `du-lieu/khao-sat-ai.csv`, `docs/handouts/18-huong-dan-lab-7.md`, `RUBRIC.md` và cổng công bố quốc gia `ai.dda.gov.vn`.
  3. Toàn bộ 7 script kiểm tra đơn lẻ và `python -m labkit --capstone`.

## Câu hỏi mang sang Ngày 8
- DriverFast (`A10`) không thuộc Danh mục QĐ 33/2026 nên theo luật là `THAP`, dù tác động lên ứng viên là `CAO`. Nếu muốn đề xuất bổ sung hệ thống tuyển dụng lao động tự động vào Danh mục (NĐ 142 Điều 7 khoản 2, Điều 8 khoản 1), cần cung cấp bằng chứng định lượng về quy mô ứng viên bị ảnh hưởng (hàng nghìn hồ sơ/năm), mức chênh lệch tỷ lệ duyệt phi năng lực (`0.66` theo vùng, `0.77` theo tuổi) và nguy cơ lặp lại thiên lệch qua biến đại diện (`V = 1.00` ở `ten_dem`). Về giám sát thực chất (Điều 8 khoản 2 điểm b): nếu DriverFast giảm thời gian duyệt từ 5 ngày xuống 1 ngày, nhân viên tuyển dụng dễ rơi vào hiệu ứng "duyệt theo máy" (*automation bias*), nên bắt buộc phải có chỉ số ghi đè thủ công, giới hạn tỷ lệ đồng thuận mù và audit ngẫu nhiên hằng tháng mới chứng minh được con người thực sự giám sát.
