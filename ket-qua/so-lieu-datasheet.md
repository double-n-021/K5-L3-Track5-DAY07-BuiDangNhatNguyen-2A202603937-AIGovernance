# Số liệu cho datasheet DriverFast

## Nguồn gốc

| Nguồn | Số hồ sơ | Tương quan điểm test với nhãn | Đã phản đối huấn luyện | Quyết định của nhóm |
|---|---|---|---|---|
| S1A_APP | 900 | +0.42 | 0 | LOAI |
| S1B_APP | 1000 | +0.40 | 23 | DUNG_CO_DIEU_KIEN |
| S2_MOI_GIOI | 450 | -0.11 | 0 | LOAI |
| S3_DOI_TAC | 250 | +0.38 | 0 | LOAI |

> Tương quan gần 0: nhãn của nguồn đó gần như không liên quan tới năng lực đo được. Xem cột nhan_ket_qua trong du-lieu/nguon-du-lieu.csv.

Tập huấn luyện sau khi lọc: **977 hồ sơ** từ S1B_APP.

## Thành phần và nhãn theo nhóm

**gioi_tinh**

| Nhóm | Số hồ sơ | Tỷ trọng | Tỷ lệ được duyệt | Điểm test trung bình |
|---|---|---|---|---|
| Nam | 855 | 88% | 54% | 73.2 |
| Nữ | 122 | 12% | 48% | 75.4 |

Tỷ số tỷ lệ duyệt thấp nhất / cao nhất: **0.88** · nhóm dưới 15%: Nữ

**nhom_tuoi**

| Nhóm | Số hồ sơ | Tỷ trọng | Tỷ lệ được duyệt | Điểm test trung bình |
|---|---|---|---|---|
| 30-39 | 418 | 43% | 55% | 73.0 |
| 40-49 | 257 | 26% | 51% | 74.2 |
| 50+ | 40 | 4% | 42% | 74.1 |
| <30 | 262 | 27% | 54% | 73.4 |

Tỷ số tỷ lệ duyệt thấp nhất / cao nhất: **0.77** (dưới 0,8) · nhóm dưới 15%: 50+

**khu_vuc**

| Nhóm | Số hồ sơ | Tỷ trọng | Tỷ lệ được duyệt | Điểm test trung bình |
|---|---|---|---|---|
| NGOAI_THANH | 358 | 37% | 57% | 73.6 |
| NOI_THANH | 427 | 44% | 57% | 73.6 |
| TINH_LAN_CAN | 192 | 20% | 38% | 73.0 |

Tỷ số tỷ lệ duyệt thấp nhất / cao nhất: **0.66** (dưới 0,8)

## Dữ liệu thiếu theo giới tính

| Cột | Nam | Nữ |
|---|---|---|
| nam_kinh_nghiem | 3% | 25% |

## Biến đại diện (proxy)

Cramér's V giữa cột và thuộc tính nhạy cảm: 0 là không liên quan, 1 là đoán được hoàn toàn.

| Cột | với giới tính | với nhóm tuổi |
|---|---|---|
| ten_dem (tách từ ho_ten) | 1.00 | 0.08 |
| khu_vuc | 0.04 | 0.04 |
| thiet_bi | 0.07 | 0.33 |
| loai_xe | 0.08 | 0.07 |
| hon_nhan | 0.04 | 0.06 |
| nam_kinh_nghiem bị trống | 0.30 | |

> Cột có V từ 0.2 trở lên mang thông tin về thuộc tính nhạy cảm dù không gọi tên nó.

## Quyết định thuộc tính của nhóm

KHOA: 1 · NHAN: 1 · DAC_TRUNG: 3 · KIEM_DINH: 4 · BO: 6
