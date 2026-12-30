# Báo cáo tiến độ — Sprint 1

Iteration: **Sprint 1** · Thời gian giả lập: 2026-11-30 (thứ Hai) đến 2026-12-11 (thứ Sáu), 10 ngày làm việc · Số liệu cuối ngày 2026-12-09, ngày thứ 8

**Sprint đang trễ.** Đã xong 40/65 SWP, theo kế hoạch phải xong 52. Dự kiến cuối sprint còn 16 SWP chuyển sang Sprint 2.

## 1. Trạng thái

| Trạng thái | Số issue | Tổng SWP | Ghi chú |
|---|---|---|---|
| Done | 10 | 40 | #3, #4, #13, #14, #20, #80, #115, #162, #165, #167 |
| In Review | 1 | 6 | #16 |
| In Progress | 3 | 15 | #5, #21, #107 |
| Blocked | 2 | 4 | #163, #164. Chờ khách trả lời |
| Todo | 0 | 0 | Mọi việc trong sprint đã bắt đầu |
| **Tổng** | **16** | **65** | 694 giờ |

## 2. Burndown

![Burndown Sprint 1](./swp-report/burndown-sprint-1.svg)

| Cuối ngày | Kế hoạch còn | Thực tế còn | Lệch | Xong trong ngày |
|---|---|---|---|---|
| 30/11 | 58,5 | 65 | +6,5 | — |
| 01/12 | 52 | 64 | +12 | #162 |
| 02/12 | 45,5 | 63 | +17,5 | #167 |
| 03/12 | 39 | 60 | +21 | #80 |
| 04/12 | 32,5 | 57 | +24,5 | #115 |
| 07/12 | 26 | 45 | +19 | #3, #14 |
| 08/12 | 19,5 | 40 | +20,5 | #20 |
| 09/12 | 13 | 25 | +12 | #4, #13, #165 |
| 10/12 | 6,5 | — | — | — |
| 11/12 | 0 | — | — | — |

- **Ngày 1 đến 5:** lệch tăng dần tới 24,5 SWP. Các việc lớn (#3, #4, #13, #20) bắt đầu cùng lúc và chỉ tính điểm khi xong hẳn, nên đường thực tế gần như nằm ngang.
- **Ngày 6 đến 8:** xong 32 SWP, lệch giảm còn 12.
- **Nhân lực giả định:** 3 người hạ tầng cùng làm #3 và #4, tên trên Project là người đầu mối. Các việc khác mỗi việc một người.
- **Phần trễ thật:** #5 phải chờ #3 xong nên ngày thứ 7 mới bắt đầu được; #163 và #164 chưa có câu trả lời của khách; #107 mất thêm thời gian vì iOS xóa dữ liệu khi máy đầy.
- **Câu trả lời đã có (giả lập):** ở #162, #165, #167 khách giữ nguyên các giả định P-04, P-10, P-11, P-24, P-25, nên PREMISE không đổi.
- **Dự báo:** hai ngày cuối xong #16 và #21 (9 SWP), có thể thêm một phần nhỏ. #5, #107, #163, #164 (16 SWP) nhiều khả năng chuyển sprint.

## 3. Rủi ro trễ

Mốc tham chiếu theo lịch LAB-1: M-02 xong phần code 2027-03-12; M-04 xong test 2027-04-02; go-live 2027-06-01.

| Rủi ro | Issue | Ảnh hưởng tới mốc nào | Hành động | Ai làm, khi nào |
|---|---|---|---|---|
| Tốc độ thấp hơn mức cần: 40 SWP sau 8 ngày | Toàn bộ; còn 653 SWP | M-02. Còn 6,5 sprint, cần khoảng 100 SWP mỗi sprint, chưa tính 27 màn hình thiếu spec | Đo lại tốc độ sau Sprint 2. Không đạt 100 thì trình phương án thêm người hoặc lùi các màn không thuộc ràng buộc luật và nhiệt độ | PM, 2026-12-25 |
| PWA trên iOS không giữ được dữ liệu 8 giờ | #107 → #108, #109 | M-02. Đổi sang ứng dụng native thì phải estimate lại epic #100 | Chốt kết quả thử, chọn giữ hay đổi ADR-007 | FE-2 và tech lead, 2026-12-14 |
| Khách chưa trả lời về SSO, file ERP, dòng máy | #164 → #8, #144, #107 | Sprint 2 (#8), rồi M-02 | Gửi lại với hạn trả lời. Quá hạn thì làm #8 trên nhà cung cấp giả lập | BA-1, hạn 2026-12-11 |
| Chưa chốt dịch vụ bản đồ | #163 → #73 | M-02 của phần lập lịch | Làm #73 với dịch vụ giả, giữ phần nối riêng để thay sau | BE-6, từ 2026-12-14 |
| Pipeline chậm làm mọi việc của Sprint 2 phát hành bằng tay | #5 | Sprint 2 | Chỉ làm dev và test trước, hai môi trường còn lại sang Sprint 2 | Infra-1, 2026-12-11 |
| **Bộ xét giờ lái** dồn vào một người | #86–#92 | M-02. Đây là việc chặn công bố lịch và test luật #94, #150 | Giữ #86, #87, #88 ở Sprint 2, không nhường chỗ cho việc chuyển sprint. BE-2 cùng review để có người thứ hai hiểu phần này | PM và BE-1, 2026-12-14 |

**Đề nghị cho Sprint 2:** đang xếp 70 SWP. Khi nhận thêm phần chuyển sang, đưa #15 và #116 về backlog.
