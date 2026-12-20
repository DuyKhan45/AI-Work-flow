---
doc: vision
status: draft
updated: 2026-12-15
---
# Tầm nhìn dự án

## 1. Bối cảnh và vấn đề
Phòng khám nha khoa tư nhân; **nền tảng mới hoàn toàn**. Trước đây: hồ sơ và lịch **giấy + Excel/Google Sheet** (C-022). Tên WEB tạm **"Khan Deltal"** (C-029, sẽ đổi).

**Bảo mật:** ưu tiên **hàng đầu**, mức **cao** (C-030). Cơ sở dữ liệu **cần mã hóa** (yêu cầu chủ; cụm kỹ thuật triển khai).

Chủ **không phỏng vấn thêm**; chấp nhận đề xuất BA cho phần còn lại và **điều chỉnh khi làm từng chức năng** (C-031).

## 2. Mục tiêu (đo được)
- Một chi nhánh (GĐ1); lưu đủ tài liệu (mục 8).
- Đặt lịch web + lễ tân; walk-in (C-043).
- Thu tiền, công nợ, lương (% bác sĩ), báo cáo tối thiểu.

## 3. Người dùng và vai trò chính
~9 tài khoản nội bộ (C-021). Chủ/quản lý quản lý tài khoản (C-046).

Bệnh nhân: yêu cầu đặt lịch công khai. Trẻ em: không bắt buộc giám hộ; ghi liên hệ thêm (C-026).

## 4. Phạm vi giai đoạn 1 (trong phạm vi)

### WEB
Nội dung công khai; chủ/quản lý sửa. Tên tạm Khan Deltal.

### PAT
SĐT + họ tên; cảnh báo trùng SĐT. Ngày sinh, giới tính, địa chỉ, dị ứng/tiền sử: tùy chọn (C-045). Liên hệ bổ sung.

### APT
Form web; lễ tân xác nhận, nhập, hủy/đổi/no-show (C-036). Walk-in (C-043). Gắn **bác sĩ** (C-044). Nhắc thủ công (C-038). Không cọc bắt buộc (C-042).

### CLR
Hồ sơ khám; sơ đồ răng **FDI** (C-025). Bác sĩ ghi chính; khóa sau 24h; chủ mở khóa có nhật ký (C-033). Ảnh/X-quang gắn hồ sơ; nội bộ (C-039). Phụ tá ghi chú hỗ trợ.

### PLN
Kế hoạch & báo giá; catalog dịch vụ + giá (C-032). Chiết khấu: cài đặt, đổi được; mặc định ngưỡng 10% (C-028, C-040).

### LAB
Một module vật tư + labo (chi tiết đơn lab khi spec module LAB).

### BIL
Thu sau khám; tiền mặt/CK/thẻ (C-035). Công nợ (C-034). Sửa/hủy & audit như C-014, C-019. Hóa đơn ĐT: chưa rõ pháp lý (C-023).

### SAL
Lương từ khoản thu; % doanh thu bác sĩ cấu hình; mặc định 30% (C-027, C-041). Xem lương: C-012.

### RPT
Doanh thu/kỳ, công nợ, lịch ngày/tuần (C-020).

### Nhập liệu
Không bắt buộc import Excel (C-037).

## 5. Ngoài phạm vi (giai đoạn 1)
Đa chi nhánh; Zalo/Messenger đặt lịch & nhắc tự động; cọc lịch; cổng BN đầy đủ; hóa đơn điện tử bắt buộc (chờ U-001).

## 6. Danh sách module và thứ tự ưu tiên
| Mã | Module | Thứ tự |
|---|---|---|
| WEB, PAT | Trang công khai + hồ sơ BN | 1 |
| APT | Lịch hẹn | 2 |
| CLR | Hồ sơ khám (FDI) | 3 |
| PLN | Kế hoạch & báo giá | 4 |
| LAB | Vật tư / labo | 5 |
| BIL | Thu & công nợ | 6 |
| SAL | Lương | 7 |
| RPT | Báo cáo | 8 |

## 7. Ràng buộc
- Pháp lý: checklist C-024; hóa đơn U-001.
- Bảo mật & mã hóa DB: C-030.
- Stack: NestJS, Next.js, PostgreSQL (`AGENTS.md`).

## 8. Tiêu chí thành công
C-006: phục vụ phòng khám + lưu đủ tài liệu (gồm khoản thu, công nợ).

## 9. Câu hỏi mở (không interview thêm ở project)
- Hóa đơn điện tử với kế toán/cố vấn (U-001).
- Tên thương hiệu chính thức thay Khan Deltal (U-003).
- Số nhân sự thật nếu khác ước tính (U-002).
- Chi tiết từng module: discovery **module mode**; thay đổi nghiệp vụ theo C-031 khi spec.