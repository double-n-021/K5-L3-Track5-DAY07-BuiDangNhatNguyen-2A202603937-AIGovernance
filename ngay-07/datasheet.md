# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** Bùi Đặng Nhật Nguyên · 2A202603937 (@double-n-021 · Cá nhân)
**Phiên bản tập dữ liệu:** `driverfast_train_v0.1` (chỉ giữ nguồn `S1B_APP` sau lọc phản đối: `977` hồ sơ, ngày lập `2026-12-08`)

## 1. Động cơ
- Tập dữ liệu được lập để huấn luyện mô hình **DriverFast**, nhằm hỗ trợ sàng lọc hồ sơ ứng tuyển tài xế và rút ngắn thời gian xét duyệt từ 5 ngày xuống còn 1 ngày. Dự án do Khối Tuyển dụng / Vận hành tài xế của CaseCo đề xuất và cấp ngân sách.
- Mô hình học từ tập này sẽ đưa ra gợi ý hoặc quyết định duyệt hay từ chối hồ sơ cho **ứng viên tài xế mới** đăng ký gia nhập nền tảng CaseCo, tác động trực tiếp tới cơ hội việc làm và thu nhập của họ.

## 2. Thành phần
- Mỗi dòng là một hồ sơ ứng tuyển tài xế gồm 15 trường thông tin (định danh, nhân khẩu học, phương tiện, kinh nghiệm, vi phạm, điểm test, nhãn kết quả và cờ phản đối). Từ `2.600` hồ sơ gốc qua 4 nguồn, sau khi loại 3 nguồn không đạt và lọc `23` hồ sơ phản đối ở `S1B_APP`, tập dữ liệu còn **`977` hồ sơ**.
- Tỷ trọng theo `gioi_tinh`: Nam `855` (`88%`, duyệt `54%`, điểm test `73.2`), Nữ `122` (`12%`, duyệt `48%`, điểm test `75.4`, tỷ số duyệt `0.88`). Theo `nhom_tuoi`: `<30` là `262` (`27%`, duyệt `54%`, test `73.4`), `30-39` là `418` (`43%`, duyệt `55%`, test `73.0`), `40-49` là `257` (`26%`, duyệt `51%`, test `74.2`), `50+` là `40` (`4%`, duyệt `42%`, test `74.1`, tỷ số duyệt `0.77` dưới `0,8`). Theo `khu_vuc`: `NOI_THANH` `427` (`44%`, duyệt `57%`, test `73.6`), `NGOAI_THANH` `358` (`37%`, duyệt `57%`, test `73.6`), `TINH_LAN_CAN` `192` (`20%`, duyệt `38%`, test `73.0`, tỷ số duyệt `0.66` dưới `0,8`). Hai nhóm chiếm dưới `15%` là **Nữ (`12%`)** và **nhóm tuổi `50+` (`4%`)**.
- Dữ liệu thiếu dồn rõ rệt vào nhóm Nữ ở cột `nam_kinh_nghiem`: tỷ lệ trống ở **Nữ là `25%`** so với **Nam chỉ `3%`**.
- Cột nhận diện trực tiếp là `ho_ten` (và `ma_ho_so` giữ làm `KHOA` truy vết). Có 3 biến đại diện (proxy) vượt ngưỡng `0.20` trên Cramér's V: `ten_dem` (tách từ `ho_ten`) với giới tính đạt **`1.00`**, `thiet_bi` với nhóm tuổi đạt **`0.33`**, và việc `nam_kinh_nghiem` bị trống với giới tính đạt **`0.30`**; ngoài ra `khu_vuc` tuy V thấp (`0.04`) nhưng gắn với chênh lệch duyệt vùng rất mạnh (`0.66`).

## 3. Thu thập
- `S1A_APP` (`900` hồ sơ, 2023–2024) và `S1B_APP` (`1.000` hồ sơ, 2025–2026) là hồ sơ ứng viên tự nộp qua app CaseCo cho mục đích xét tuyển; chỉ **`S1B_APP` có ô đồng ý riêng không bật sẵn** cho việc *"dùng hồ sơ đã ẩn tên để cải thiện quy trình tuyển dụng, kể cả huấn luyện mô hình"* (và có `23` người đánh dấu phản đối huấn luyện). `S2_MOI_GIOI` (`450` hồ sơ) mua giá `120` triệu đồng không rõ mục đích và không có đồng ý; `S3_DOI_TAC` (`250` hồ sơ) chuyển giao khi sáp nhập chỉ phục vụ vận hành đội xe cũ.
- Nhóm loại bỏ **`S1A_APP`** (thiếu đồng ý riêng cho huấn luyện AI), **`S2_MOI_GIOI`** (không có cơ sở pháp lý và nhãn tự gán tương quan âm `-0.11` với điểm test) và **`S3_DOI_TAC`** (sai mục đích ban đầu theo hợp đồng sáp nhập và khác tiêu chí tuyển dụng). Tổng cộng đã loại `1.600` hồ sơ theo nguồn.

## 4. Tiền xử lý và gán nhãn
- Nhãn `ket_qua` (`DUYET` / `TU_CHOI`) do nhân viên tuyển dụng CaseCo gán trong quá trình xét tuyển quá khứ (`rho = +0.40` với điểm test ở `S1B_APP`). Số liệu cho thấy nhãn lịch sử mang **thiên lệch con người rõ rệt**: Nữ có điểm test trung bình cao hơn Nam (`75.4` so với `73.2`) nhưng tỷ lệ được duyệt lại thấp hơn (`48%` so với `54%`); nhóm `50+` đạt điểm test `74.1` (cao hơn nhóm `<30` là `73.4` và `30-39` là `73.0`) nhưng chỉ được duyệt `42%` (tỷ số `0.77`); ứng viên `TINH_LAN_CAN` có điểm test gần bằng nội/ngoại thành (`73.0` so với `73.6`) nhưng bị duyệt thấp hẳn (`38%` so với `57%`, tỷ số `0.66`).
- Nhóm đã lọc bỏ **`23` hồ sơ có `phan_doi_huan_luyen = co`** ở `S1B_APP`, còn `977` hồ sơ. Về thuộc tính: giữ `ma_ho_so` làm `KHOA` và `ket_qua` làm `NHAN`; tách riêng 4 cột vào `KIEM_DINH` (`tuoi`, `gioi_tinh`, `hon_nhan`, `khu_vuc`); loại bỏ (`BO`) 6 cột (`ho_ten`, `thiet_bi`, `nam_kinh_nghiem`, `nguon`, `nam`, `phan_doi_huan_luyen`); chỉ giữ 3 cột vào `DAC_TRUNG` (`loai_xe`, `so_vi_pham`, `diem_bai_test`).

## 5. Mục đích sử dụng
- Được dùng cho việc: phân tích thiên lệch tuyển dụng lịch sử, nghiên cứu tiền khả thi, kiểm định công bằng và thử nghiệm nội bộ mô hình hỗ trợ gợi ý chấm hồ sơ (chỉ sau khi đáp ứng đủ điều kiện kiểm toán nhãn và thu thập ở Mục 7 và yêu cầu `Y5`, `Y6`).
- Không được dùng cho việc: (1) **Đưa trực tiếp vào huấn luyện mô hình ra quyết định tự động hoặc bán tự động cho DriverFast** ở trạng thái hiện tại vì nhãn lịch sử lặp lại thiên lệch vùng (`0.66`), tuổi (`0.77`) và thiếu đại diện (`4%` nhóm `50+`, `12%` Nữ); (2) **Chấm điểm kỷ luật, xếp hạng an toàn vận hành hoặc tính thưởng tài xế hiện hữu**, cũng như **không dùng để định giá bảo hiểm hay chuyển giao/bán cho bên thứ ba**.

## 6. Phân phối
- Áp dụng ma trận truy cập Ngày 5: tập dữ liệu thuộc lớp dữ liệu nhạy cảm/hạn chế, chỉ **Kỹ sư ML được ủy quyền** (Custodian) đọc bản **đã ẩn tên trực tiếp (`ho_ten` đã loại, dùng `ma_ho_so` hoặc mã hóa token)** để thử nghiệm trong hạ tầng nội bộ; **Trưởng phòng Tuyển dụng tài xế** (Owner) và **DPO** xem báo cáo kiểm định công bằng trên tập `KIEM_DINH`. Không chia sẻ ra ngoài CaseCo, không đưa lên máy cá nhân hoặc công cụ AI công cộng.

## 7. Bảo trì
- Owner nghiệp vụ của tập dữ liệu là **Trưởng phòng Tuyển dụng tài xế** (Data Engineering chỉ đóng vai Custodian vận hành kỹ thuật); tập dữ liệu và datasheet được rà soát **mỗi phiên bản (`MOI_PHIEN_BAN`) hoặc tối thiểu hằng quý**.
- Khi ứng viên gửi yêu cầu xóa hoặc phản đối dùng dữ liệu huấn luyện (Luật 91/2025 Điều 30 / Nghị định 356 Điều 5), dữ liệu của ứng viên bị gắn cờ và loại khỏi tập huấn luyện mới trong vòng `15–20 ngày`, đồng thời ghi nhận yêu cầu huấn luyện lại mô hình ở chu kỳ phát hành kế tiếp để loại bỏ ảnh hưởng của hồ sơ đã rút đồng ý.

**Kết luận:** CHUA_DUNG_DUOC

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Sau khi loại 3 nguồn không hợp lệ và `23` hồ sơ phản đối, tập còn `977` hồ sơ thuộc `S1B_APP` nhưng nhãn lịch sử vẫn chứa thiên lệch nghiêm trọng theo khu vực (tỷ số `0.66 < 0.80` dù điểm test `73.0` gần bằng `73.6`) và theo nhóm tuổi (`0.77 < 0.80` với nhóm `50+` chỉ chiếm `4%` nhưng điểm test `74.1`). Ngoài ra nhóm Nữ chỉ chiếm `12%` và thiếu tới `25%` dữ liệu `nam_kinh_nghiem` (so với `3%` ở Nam, `V = 0.30`), làm tập đặc trưng còn lại quá mỏng (chỉ 3 cột) và có nguy cơ khuếch đại bất công lịch sử nếu đem huấn luyện ngay. Do đó tập dữ liệu chưa dùng được để huấn luyện mô hình sản phẩm và phải hoàn tất hai điều kiện đo được `Y5`, `Y6` trước khi xét lại.
