---
doc: roles-permissions
status: draft
updated: 2026-12-15
---
# Vai trò và phân quyền

## 1. Vai trò
| Vai trò | Mô tả | Số lượng ước tính |
|---|---|---|
| Lễ tân | APT: xác nhận, nhập, walk-in, hủy/no-show. PAT: hồ sơ, liên hệ. Xem công nợ (C-034). Ghi thu; U trong ngày. Lương: xem mình. | 2 |
| Bác sĩ | CLR/FDI; catalog dịch vụ khi khám. Chiết khấu ≤ ngưỡng cài đặt. Ghi thu dịch vụ mình; % SAL. Xem công nợ BN điều trị. Lương: xem mình. | 2 |
| Phụ tá | Ghi chú hỗ trợ CLR (không xóa BS). Ghi thu. Xem công nợ BN điều trị. Lương: xem mình. | 2 |
| Thu ngân | Ghi thu; U trong ngày. Xem công nợ. Lương: xem mình. | 1 |
| Kế toán | Ghi thu; U/D thu sau ngày. Điều chỉnh công nợ. Catalog giá (cùng chủ). Báo cáo đầy đủ. Lương: xem mình. | 1 |
| Chủ / quản lý | Tài khoản NV (C-046). WEB. Cài đặt chiết khấu & % BS. Mở khóa CLR. U/D thu sau ngày; điều chỉnh nợ. Xem lương mọi NV. Báo cáo đầy đủ. | 1 |
| Bệnh nhân | Gửi yêu cầu đặt lịch (không đăng nhập GĐ1). | — |

## 2. Phân loại dữ liệu
| Nhóm | Mức nhạy cảm |
|---|---|
| WEB | công khai |
| Lịch hẹn | nội bộ |
| PAT, CLR, PLN, ảnh | nhạy cảm |
| Thu, nợ, lương, báo cáo | nhạy cảm (nội bộ) |

Bảo mật cao; DB mã hóa (C-030).

## 3. Ma trận quyền (tóm tắt đã xác nhận)
| Dữ liệu / chức năng | Lễ tân | Bác sĩ | Phụ tá | Thu ngân | Kế toán | Chủ / QL | BN |
|---|---|---|---|---|---|---|
| PAT hồ sơ | C/R/U | R/U lâm sàng | R | R | R | R/U | — |
| APT | C/R/U | R | R | R | R | R | Yêu cầu |
| CLR | R | C/U; khóa 24h | U ghi chú phụ | R | R | R; mở khóa | — |
| PLN / catalog | R | C/U; CK ≤ ngưỡng | R | R | C/U giá | C/U; duyệt CK > ngưỡng | — |
| Khoản thu | C; U ngày | C; U ngày | C; U ngày | C; U ngày | C; U/D sau ngày | C; U/D sau ngày | — |
| Công nợ | R | R (BN điều trị) | R (BN điều trị) | R | C/U điều chỉnh | C/U điều chỉnh | — |
| Lương / % BS | R mình | R mình | R mình | R mình | R mình | R tất cả; cấu hình % | — |
| WEB | — | — | — | — | — | C/U | R |
| Báo cáo tối thiểu | — | — | — | — | R | R | — |
| Tài khoản NV | — | — | — | — | — | C/D (vô hiệu) | — |

Điều kiện chi tiết (ngày làm việc, nhật ký): C-014, C-019.

## 4. Yêu cầu nhật ký truy cập (audit)
Bắt buộc: khoản thu, công nợ, lương, sửa/hủy thu, mở khóa CLR, điều chỉnh nợ. Truy cập dữ liệu nhạy cảm: bổ sung ở spec kỹ thuật (C-030).

## 5. Câu hỏi mở
- Ma trận chi tiết từng ô C/R/U/D khi spec module (C-031).
- LAB, RPT nâng cao, consent form, recall: module mode.