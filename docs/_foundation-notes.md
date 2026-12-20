---
scope: project
updated: 2026-12-15 (discovery project — closed to interview)
---
# Discovery notes: project

## Current state (consolidated; rewrite every round)

### Confirmed
| Ref | Topic | Content | Source IDs |
|---|---|---|---|
| C-001 | Bối cảnh dự án | Nền tảng mới hoàn toàn. Chủ dự án chưa chọn một việc làm trước các việc khác khi bắt đầu. | Q-PRJ-001 |
| C-002 | Tổ chức | Giai đoạn 1 phục vụ một chi nhánh. Sau này sẽ thêm chi nhánh khác. | Q-PRJ-002, Q-PRJ-009, Q-PRJ-012 |
| C-003 | Người dùng nội bộ | Sáu vai trò: lễ tân, bác sĩ, phụ tá, thu ngân, kế toán, chủ phòng khám hoặc quản lý. Tất cả đều cần hệ thống; nghiệp vụ theo vai trò. Thu ngân vẫn có trong giai đoạn 1. | Q-PRJ-003, Q-PRJ-012, Q-PRJ-014 |
| C-004 | Bệnh nhân | Bệnh nhân gửi yêu cầu đặt lịch (không cổng tài khoản BN đầy đủ trong giai đoạn 1). | Q-PRJ-005, Q-PRJ-012, A-001 |
| C-005 | Mảng giai đoạn 1 | Chín mảng/module: WEB, PAT, APT, CLR, PLN, LAB (vật tư + labo một mảng), RPT, BIL, SAL. Cùng giai đoạn 1; có thứ tự xây dựng (C-016). | Q-PRJ-012, P-PRJ-003 |
| C-006 | Tiêu chí xong | Phục vụ phòng khám + lưu đủ tài liệu, gồm khoản thu và công nợ. | Q-PRJ-006, Q-PRJ-021 |
| C-007 | Tài liệu phải lưu | Hồ sơ BN, lịch hẹn, hồ sơ khám, kế hoạch & báo giá, vật tư/labo, báo cáo, nội dung WEB, khoản thu, công nợ. | Q-PRJ-010, Q-PRJ-021 |
| C-008 | Lịch hẹn | Yêu cầu đặt lịch từ BN; lễ tân xác nhận. Kênh: form WEB + lễ tân nhập trực tiếp; chưa bắt buộc Zalo/Messenger GĐ1. | Q-PRJ-027, P-PRJ-007 |
| C-009 | Thu tiền | Thu sau khám; khoản thu chỉ cho lương và báo cáo. | Q-PRJ-013, Q-PRJ-015, Q-PRJ-017, Q-PRJ-019 |
| C-010 | Công nợ | Giai đoạn 1 theo dõi công nợ. | Q-PRJ-018, Q-PRJ-019 |
| C-011 | Lương | Module SAL riêng; tính từ khoản thu cho mọi nhân viên kể cả chủ/quản lý. | Q-PRJ-016–Q-PRJ-024 |
| C-012 | Xem lương | Nhân viên (lễ tân, BS, phụ tá, thu ngân, KT): chỉ lương mình. Chủ/quản lý: **xem lương tất cả nhân viên**. | Q-PRJ-026, Q-PRJ-029, P-PRJ-001 |
| C-013 | Ghi khoản thu | Cả sáu vai trò nội bộ được ghi khoản thu. | Q-PRJ-025, A-002 |
| C-014 | Sửa/hủy khoản thu | Người ghi **sửa trong cùng ngày làm việc**; **hủy** hoặc sửa **sau ngày ghi**: chỉ kế toán và chủ/quản lý. | Q-PRJ-033, P-PRJ-011 |
| C-015 | Định danh bệnh nhân | Tìm kiếm chính: SĐT + họ tên; cảnh báo trùng SĐT khi tạo mới. | P-PRJ-004 |
| C-016 | Thứ tự xây dựng | 1 WEB+PAT → 2 APT → 3 CLR → 4 PLN → 5 LAB → 6 BIL → 7 SAL → 8 RPT. | P-PRJ-002 |
| C-017 | Phân loại nhạy cảm | WEB: công khai. Lịch hẹn: nội bộ. Hồ sơ BN, khám, kế hoạch, hình ảnh: nhạy cảm. Thu, nợ, lương, báo cáo tài chính: nhạy cảm nội bộ. | P-PRJ-005 |
| C-018 | Trang giới thiệu | Chủ/quản lý tạo/sửa nội dung WEB. | P-PRJ-006 |
| C-019 | Nhật ký tài chính | Bắt buộc nhật ký (ai, khi nào, thao tác) cho khoản thu, điều chỉnh công nợ, bản ghi lương. | P-PRJ-008 |
| C-020 | Báo cáo tối thiểu | Doanh thu/khoản thu theo kỳ; công nợ còn lại; lịch hẹn theo ngày/tuần. Chủ/quản lý và kế toán xem đầy đủ. | P-PRJ-009 |
| C-021 | Quy mô nhân sự (ước tính) | Lễ tân 2, bác sĩ 2, phụ tá 2, thu ngân 1, kế toán 1, chủ/quản lý 1 (~9 tài khoản nội bộ) — dùng lập kế hoạch cho đến khi có số thật. | Q-PRJ-030, Round 8c |
| C-022 | Thực trạng trước nền tảng mới | Hồ sơ và lịch: **hỗn hợp giấy + Excel/Google Sheet**. | Q-PRJ-031, Round 8c |
| C-023 | Hóa đơn GTGT/điện tử | **Chưa rõ**; cần hỏi kế toán/cố vấn. GĐ1: ghi nhận thu tiền/chứng từ nội bộ; **chưa** bắt buộc tích hợp hóa đơn điện tử cho đến khi chủ chốt. | Q-PRJ-032, Round 8c |
| C-024 | Pháp lý | Chủ chưa rõ yêu cầu cụ thể. Đồng ý **danh sách kiểm tra** xác minh với cố vấn: dữ liệu CN/SK, lưu trữ hồ sơ y tế, chứng từ khi thu dịch vụ (không coi là luật). | Q-PRJ-007, P-PRJ-010 |
| C-025 | Sơ đồ răng | Hệ **FDI (11–48)** trên sơ đồ răng (chủ ủy quyền BA đề xuất Q-034). | Q-PRJ-034, P-PRJ-012 |
| C-026 | Trẻ em / liên hệ | **Không** bắt buộc hồ sơ người giám hộ; chỉ **ghi thêm liên hệ** khi cần. | Q-PRJ-035 |
| C-027 | Lương bác sĩ | Bác sĩ **có hưởng % doanh thu** từ khoản thu dịch vụ mình thực hiện; tính trong module SAL. **% cấu hình** (theo bác sĩ), có thể thay đổi. | Q-PRJ-036 |
| C-028 | Chiết khấu báo giá | Quy tắc chiết khấu (ngưỡng, ai duyệt) nằm trong **cài đặt** hệ thống; **có thể thay đổi** (không cố định một con số trong spec). | Q-PRJ-037, supersedes P-PRJ-018 |
| C-029 | Tên thương hiệu WEB | Tạm hiển thị **"Khan Deltal"** trên trang công khai; **sẽ đổi sau**. | Q-PRJ-038 |
| C-030 | Bảo mật (ưu tiên) | **Bảo mật thông tin đặt lên hàng đầu**; yêu cầu **mức bảo mật cao** đối với dữ liệu nhạy cảm. | Ghi chú chủ Round 9b |
| C-031 | Cách làm discovery | Chủ **không trả lời thêm câu hỏi**; chấp nhận **toàn bộ đề xuất BA** còn lại. **Được điều chỉnh** khi làm spec/từng chức năng (ghi thay đổi có traceability). | Round 11 |
| C-032 | Danh mục dịch vụ | Catalog dịch vụ/thủ thuật có giá niêm yết; chủ/quản lý hoặc kế toán duy trì; bác sĩ chọn khi khám và báo giá. | P-PRJ-013 |
| C-033 | Hồ sơ khám | Bác sĩ tạo/sửa ghi chú khám; khóa sửa sau 24h kể từ đóng ca, trừ chủ/quản lý mở khóa (có nhật ký). Phụ tá: ghi chú hỗ trợ, không xóa ghi chú bác sĩ. | P-PRJ-014 |
| C-034 | Quyền công nợ | Xem: lễ tân, thu ngân, kế toán, chủ/quản lý. Điều chỉnh công nợ: kế toán và chủ/quản lý. Bác sĩ/phụ tá: xem công nợ BN đang điều trị. | P-PRJ-015 |
| C-035 | Hình thức thanh toán | Tiền mặt, chuyển khoản, thẻ trên từng khoản thu. | P-PRJ-016 |
| C-036 | Hủy / no-show | Lễ tân đánh dấu hủy, đổi lịch, no-show; lý do tùy chọn. | P-PRJ-017 |
| C-037 | Nhập liệu ban đầu | Không bắt buộc import Excel GĐ1; nhập tay dần, song song giấy. | P-PRJ-019 |
| C-038 | Nhắc lịch | Không bắt buộc SMS/Zalo GĐ1; lễ tân nhắc thủ công. | P-PRJ-020 |
| C-039 | Ảnh / X-quang | File ảnh gắn hồ sơ khám; chỉ nội bộ. | P-PRJ-021 |
| C-040 | Mặc định chiết khấu | Cài đặt ban đầu ngưỡng **10%** (đổi được): ≤ ngưỡng BS tự ghi; > ngưỡng cần chủ/quản lý duyệt. | P-PRJ-022, C-028 |
| C-041 | Mặc định % bác sĩ | % hoa hồng mặc định **30%** khi tạo bác sỹ mới (đổi được từng người). | P-PRJ-023, Q-PRJ-039 |
| C-042 | Đặt cọc lịch | Không bắt buộc tiền cọc đặt lịch GĐ1. | Round 11, BA đề xuất |
| C-043 | Khách vãng lai | Lễ tân tạo lịch/khách walk-in không cần yêu cầu web trước. | Round 11 |
| C-044 | Lịch theo bác sĩ | Lịch hẹn GĐ1 gắn **bác sĩ** phụ trách (chưa bắt buộc quản lý ghế/phòng chi tiết). | Round 11 |
| C-045 | Hồ sơ BN bổ sung | Ngày sinh, giới tính, địa chỉ (tùy chọn); dị ứng/tiền sử (tùy chọn). | Round 11 |
| C-046 | Tài khoản nội bộ | Đăng nhập mật khẩu; chủ/quản lý tạo và vô hiệu hóa tài khoản nhân viên. | Round 11 |

### Proposed (awaiting the owner)
| Ref | Topic | Proposal | Source IDs |
|---|---|---|---|
| — | *(Không còn mục chờ chốt ở cấp project.)* | | Round 11 |

### Assumptions (my reading of ambiguous input)
| Ref | Reading | Source IDs |
|---|---|---|
| A-001 | Q-PRJ-005 C = chỉ yêu cầu đặt lịch, không portal BN đầy đủ GĐ1. | Q-PRJ-005 |

### Unknown / open
| Ref | Topic | What is missing |
|---|---|---|
| U-001 | Hóa đơn điện tử (pháp lý) | Chờ kế toán/cố vấn; không chặn GĐ1 (C-023). | Q-PRJ-032 |
| U-002 | Số nhân sự thật | Có thể cập nhật khi triển khai (C-021). | Q-PRJ-030 |
| U-003 | Tên thương hiệu chính thức | Thay "Khan Deltal" khi chủ đổi (C-029). | Q-PRJ-038 |

### Risks and proposed mitigations
| ID | Risk | Proposed mitigation | Status |
|---|---|---|---|
| R-PRJ-001 | Phạm vi chín mảng GĐ1 lớn | Thứ tự xây C-016; giao theo module. | confirmed |
| R-PRJ-002 | Nhiều vai trò ghi thu | Nhật ký C-019; quy tắc sửa/hủy C-014. | confirmed |
| R-PRJ-003 | Pháp lý chưa rõ | Checklist C-024 + cố vấn trước spec bắt buộc. | confirmed |
| R-PRJ-004 | SK + lương chung hệ thống | Phân loại C-017; phân quyền lương C-012. | confirmed |
| R-PRJ-005 | Khóa hồ sơ khám gây vướng sửa sai | Chủ/quản lý mở khóa có nhật ký (C-033). | confirmed |
| R-PRJ-007 | Đề xuất BA có thể lệch vận hành thật | C-031: chỉnh lại từng module khi làm spec; không phải interview lại toàn bộ. | confirmed |
| R-PRJ-006 | Rò rỉ dữ liệu SK/tài chính | C-030 ưu tiên bảo mật; mã hóa DB (technical); phân quyền + audit C-019. | confirmed (yêu cầu); mitigation partial |

## Log (append only)

### Round 1 — 2026-12-11
**Questions**
- Q-PRJ-001 | Phần mềm này cần giải quyết việc gì trước tiên? | Owner answer: Khác — "Nền tảng mới hoàn toàn, tôi cũng chưa rõ ưu tiên gì." | Status: confirmed
- Q-PRJ-002 | Phòng khám đang vận hành theo mô hình nào? | Owner answer: A — "Bắt đầu bằng 1 chi nhánh." | Status: superseded (Round 2)
- Q-PRJ-003 | Ai dùng hệ thống nội bộ hàng ngày? | Owner answer: A–F — "tất cả đều cần dùng, các nghiệp vụ phù hợp với role của mình." | Status: confirmed
- Q-PRJ-004 | Giai đoạn 1 bắt buộc có những mảng nào? | Owner answer: A, B, C, D, G, H | Status: superseded
- Q-PRJ-005 | Bệnh nhân tương tác với hệ thống ở mức nào? | Owner answer: C | Status: confirmed
- Q-PRJ-006 | Giai đoạn 1 được coi là xong khi điều nào xảy ra? | Owner answer: E — không mô tả kèm theo | Status: superseded (Round 2)
- Q-PRJ-007 | Yêu cầu pháp lý đã biết? | Owner answer: A — Chưa rõ | Status: confirmed

### Round 2 — 2026-12-11
**Questions**
- Q-PRJ-002 | Mô hình chi nhánh (làm rõ) | Owner answer: "Trước tiên là 1 chi nhánh, nhưng sau này sẽ thêm chi nhánh khác." | Status: confirmed
- Q-PRJ-004 | Mảng giai đoạn 1 (làm rõ) | Owner answer: "Tôi nghĩ sẽ làm tất cả trong giai đoạn 1..." | Status: superseded
- Q-PRJ-006 | Tiêu chí xong (làm rõ) | Owner answer: "Giai đoạn 1 xong khi phần mềm có thể phục vụ cho phòng khám, lưu lại tất cả tài liệu." | Status: confirmed
- Q-PRJ-008 | "Làm tất cả" gồm mảng nào? | Owner answer: A | Status: superseded
- Q-PRJ-009 | Giai đoạn 1 một hay nhiều chi nhánh? | Owner answer: A — một chi nhánh | Status: confirmed
- Q-PRJ-010 | "Tất cả tài liệu" gồm gì? | Owner answer: A, B, C, D, F, G, H | Status: confirmed

### Round 3 — 2026-12-11
**Questions**
- Q-PRJ-011 | Thu tiền/công nợ vs tám mảng | Owner answer: C — Bỏ khỏi giai đoạn 1 | Status: superseded
- Q-PRJ-012 | Khối tóm tắt có đúng không? | Owner answer: A — Đúng cả khối | Status: confirmed
- Q-PRJ-013 | Thu tiền sau khi bỏ khỏi GĐ1 thuộc đâu? | Owner answer: C — "làm luôn phần thu tiền, khám xong phải thu tiền để tính lương, báo cáo,..." | Status: confirmed
- Q-PRJ-014 | Giai đoạn 1 còn vai trò thu ngân không? | Owner answer: A — Có | Status: confirmed

### Round 4 — 2026-12-12
**Questions**
- Q-PRJ-015 | Giai đoạn 1 có gồm thu tiền không? | Owner answer: A — Có | Status: confirmed
- Q-PRJ-016 | "Tính lương" trong phần mềm giai đoạn 1 là gì? | Owner answer: A | Status: confirmed
- Q-PRJ-017 | Khoản thu còn dùng để làm gì? | Owner answer: A — Chỉ tính lương và báo cáo | Status: confirmed
- Q-PRJ-018 | Giai đoạn 1 có theo dõi công nợ không? | Owner answer: B — Có | Status: confirmed

### Round 5 — 2026-12-12
**Questions**
- Q-PRJ-019 | Khối tóm tắt thu tiền, công nợ, tính lương | Owner answer: A — Đúng cả khối | Status: confirmed
- Q-PRJ-020 | Phần mềm tính lương cho ai? | Owner answer: "Tất cả nhân viên cần có lương." | Status: confirmed
- Q-PRJ-021 | Khoản thu và công nợ có phải tài liệu phải lưu? | Owner answer: A — Có | Status: confirmed
- Q-PRJ-022 | Tính lương nằm trong mảng nào? | Owner answer: C — "Lương là 1 module riêng." | Status: confirmed

### Round 6 — 2026-12-12
**Questions**
- Q-PRJ-023 | Khối tóm tắt nhân viên và module lương | Owner answer: A — Đúng cả hai ý | Status: confirmed
- Q-PRJ-024 | "Nhân viên" có gồm chủ/quản lý không? | Owner answer: A — Có | Status: confirmed
- Q-PRJ-025 | Ai được ghi khoản thu? | Owner answer: "Tất cả." | Status: confirmed
- Q-PRJ-026 | Ai được xem lương? | Owner answer: F — "Nhân viên chỉ được xem lương của mình." | Status: confirmed
- Q-PRJ-027 | Ai xác nhận yêu cầu đặt lịch? | Owner answer: A — Lễ tân | Status: confirmed

### Round 7 — 2026-12-12
**Questions**
- Q-PRJ-028 | Chủ phòng khám hoặc quản lý xem lương của ai? | Owner answer: chưa trả lời | Status: superseded (Round 8c)

### Round 8 — 2026-12-15
**Proposals**
- P-PRJ-001 … P-PRJ-010 | Owner reply: none at round time | Status: superseded by Round 8c confirmation
**Questions**
- Q-PRJ-029 … Q-PRJ-033 | Owner answer: chưa trả lời | Status: superseded by Round 8c

### Round 8b — 2026-12-15
Chủ yêu cầu BA tự phân tích. BA ghi đề xuất (trước khi chốt Round 8c).

### Round 8c — 2026-12-15
**Owner:** "Chốt tất cả, vòng tiếp thep" — chấp nhận toàn bộ đề xuất Round 8/8b (P-PRJ-001…011) và câu trả lời BA cho Q-PRJ-029…033, kể cả trạng thái **chưa rõ** hóa đơn điện tử và cách làm GĐ1 trong C-023.

- P-PRJ-001 … P-PRJ-011 | Owner: chốt tất cả ✓ | Status: confirmed → C-012, C-014–C-024
- Q-PRJ-028 | superseded by Q-PRJ-029 | Owner: chốt A (qua chốt tất cả) | Status: confirmed
- Q-PRJ-029 | A — Tất cả nhân viên | Owner: chốt tất cả ✓ | Status: confirmed
- Q-PRJ-030 | A-004 ước tính nhân sự | Owner: chốt tất cả ✓ | Status: confirmed → C-021
- Q-PRJ-031 | D — Hỗn hợp giấy + Excel/Sheet | Owner: chốt tất cả ✓ | Status: confirmed → C-022
- Q-PRJ-032 | D — Chưa rõ + cách GĐ1 C-023 | Owner: chốt tất cả ✓ | Status: confirmed (fact + approach)
- Q-PRJ-033 | P-PRJ-011 (sửa trong ngày / KT+chủ sau) | Owner: chốt tất cả ✓ | Status: confirmed

### Round 9 — 2026-12-15
**Proposals**
- P-PRJ-012 | Sơ đồ răng FDI | Owner reply: none | Status: proposed
- P-PRJ-013 | Catalog dịch vụ + giá | Owner reply: none | Status: proposed
- P-PRJ-014 | Hồ sơ khám: BS sửa; khóa 24h | Owner reply: none | Status: proposed
- P-PRJ-015 | Quyền xem/điều chỉnh công nợ | Owner reply: none | Status: proposed
- P-PRJ-016 | Tiền mặt / CK / thẻ | Owner reply: none | Status: proposed
- P-PRJ-017 | Hủy / no-show: lễ tân | Owner reply: none | Status: proposed
- P-PRJ-018 | Chiết khấu >10% cần chủ duyệt | Owner reply: none | Status: proposed
- P-PRJ-019 | Không bắt buộc import Excel GĐ1 | Owner reply: none | Status: proposed
- P-PRJ-020 | Nhắc lịch thủ công GĐ1 | Owner reply: none | Status: proposed
- P-PRJ-021 | Ảnh/X-quang gắn hồ sơ khám | Owner reply: none | Status: proposed

**Questions**
- Q-PRJ-034 | Phòng khám muốn sơ đồ răng theo hệ nào? | A — FDI / B — US / C — Không cần sơ đồ răng GĐ1 / Khác | Owner answer: chưa trả lời | Status: unknown
- Q-PRJ-035 | Trẻ em dưới 18 tuổi: hồ sơ gắn **người giám hộ** bắt buộc? | A — Có / B — Không, chỉ ghi thêm liên hệ / C — Hiếm, không ưu tiên GĐ1 | Owner answer: chưa trả lời | Status: unknown
- Q-PRJ-036 | Bác sĩ có **hưởng % doanh thu** từ khoản thu dịch vụ mình làm không (ảnh hưởng SAL)? | A — Có, theo % / B — Không, lương cố định + thưởng ngoài hệ thống / C — Chưa rõ | Owner answer: chưa trả lời | Status: unknown
- Q-PRJ-037 | Ngưỡng chiết khấu 10% trong P-PRJ-018 có phù hợp? | A — Đúng / B — Sửa ngưỡng (ghi %) / C — Mọi chiết khấu đều cần chủ duyệt | Owner answer: chưa trả lời | Status: unknown
- Q-PRJ-038 | Tên thương hiệu / tên phòng khám hiển thị công khai (cho WEB) — tên gì? | Owner answer: chưa trả lời | Status: unknown

### Round 9b — 2026-12-15
**Owner answers**
- Q-PRJ-034 | Sơ đồ răng | Owner: BA tự đề xuất → BA đề xuất **FDI**; chủ chấp nhận qua câu trả lời | Status: confirmed → C-025
- Q-PRJ-035 | Trẻ em / giám hộ | Owner: **B — Không bắt buộc giám hộ, chỉ ghi thêm liên hệ** | Status: confirmed → C-026
- Q-PRJ-036 | % doanh thu bác sĩ | Owner: **A — Có, theo %** | Status: confirmed → C-027
- Q-PRJ-037 | Ngưỡng chiết khấu | Owner: **Chiết khấu cài đặt, có thể thay đổi** (không chốt 10% cố định) | Status: confirmed → C-028; P-PRJ-018 superseded
- Q-PRJ-038 | Tên WEB | Owner: tạm **"Khan Deltal"** (sẽ thay đổi sau) | Status: confirmed → C-029
**Owner note (bảo mật):** Yêu cầu bảo mật thông tin cao; database cần mã hóa; bảo mật đặt lên hàng đầu → C-030 + technical constraints.

### Round 10 — 2026-12-15
**Proposals** (chờ chủ — có thể `✓ tất cả` nếu đồng ý gói nghiệp vụ còn lại)
- P-PRJ-013 … P-PRJ-017, P-PRJ-019 … P-PRJ-021 | Status: proposed
- P-PRJ-022 | Mặc định cài đặt chiết khấu 10% (đổi được) | Status: proposed
- P-PRJ-023 | Mặc định % hoa hồng BS 30% (đổi được) | Status: proposed

**Questions**
- Q-PRJ-039 | % hoa hồng **mặc định** khi tạo tài khoản bác sĩ mới? | A — Chấp nhận đề xuất 30% / B — Ghi % khác / C — Không đặt mặc định | Owner answer: chưa trả lời | Status: unknown

### Round 11 — 2026-12-15
**Owner:** "Tôi không muốn trả lời câu hỏi nào nữa cả, bạn hãy tự đề xuất tất cả, sau đó khi làm từng chức năng có thể sẽ sửa đổi sau."

**Proposals (BA bổ sung)**
- P-PRJ-024 | Không cọc lịch GĐ1 | Status: confirmed → C-042
- P-PRJ-025 | Walk-in do lễ tân | Status: confirmed → C-043
- P-PRJ-026 | Lịch gắn bác sĩ | Status: confirmed → C-044
- P-PRJ-027 | PAT trường tùy chọn | Status: confirmed → C-045
- P-PRJ-028 | Tài khoản nội bộ | Status: confirmed → C-046

- C-031 | Chấp nhận toàn bộ đề xuất BA; điều chỉnh khi làm từng chức năng | Status: confirmed
- P-PRJ-013 … P-PRJ-017, P-PRJ-019 … P-PRJ-023 | Owner: ủy quyền BA | Status: confirmed → C-032–C-041
- Q-PRJ-039 | BA mặc định 30% | Owner: ủy quyền | Status: confirmed → C-041

**Discovery project:** đóng phỏng vấn; chuyển sang module spec / chỉnh theo C-031 khi triển khai.

## Technical constraints mentioned
- **Chủ dự án (Round 9b):** bảo mật là ưu tiên hàng đầu; **cơ sở dữ liệu cần mã hóa** (để cụm kỹ thuật quyết định cách triển khai).
- Chủ chưa nêu ràng buộc kỹ thuật nghiệp vụ khác.
- AGENTS.md: NestJS, Next.js, PostgreSQL (chưa được chủ nhắc lại).

## Proposed glossary additions (terms only)
- mã module: WEB, PAT, APT, CLR, PLN, LAB, RPT, BIL, SAL
- ngày làm việc (khoản thu): ngày lịch của chi nhánh khi ghi khoản thu; hết ngày thì quy tắc sửa/hủy theo C-014
- danh sách kiểm tra pháp lý: chủ đề C-024 cần xác minh với cố vấn, chưa phải yêu cầu phần mềm
- no-show: bệnh nhân không đến lịch hẹn đã xác nhận
- FDI: hệ đánh số răng Quốc tế (11–48)
- Khan Deltal: tên hiển thị tạm trên trang công khai (sẽ đổi sau)
- cài đặt chiết khấu: tham số ngưỡng và quy tắc duyệt chiết khấu báo giá, do chủ/quản lý chỉnh được

## Coverage
- Checklist areas `confirmed`: Tổ chức; nhân sự; lịch (web, lễ tân, walk-in, bác sĩ, hủy/no-show); PAT (SĐT, liên hệ, trường tùy chọn); CLR (FDI, khóa 24h, ảnh); PLN (catalog, chiết khấu cài đặt); LAB (một module — chi tiết lab ở module mode); BIL (thu, nợ, PT, CK, thẻ); SAL (% BS, mặc định 30%); RPT; WEB; bảo mật; audit tài chính; tài khoản nội bộ.
- Areas out of scope GĐ1: cọc lịch; SMS/Zalo nhắc tự động; import Excel bắt buộc; cổng BN; đa chi nhánh; hóa đơn ĐT bắt buộc (U-001).
- Open (không phỏng vấn thêm): U-001 pháp lý hóa đơn; U-002 quy mô thật; U-003 tên thương hiệu. Chi tiết từng module: **module mode** + chỉnh theo C-031.