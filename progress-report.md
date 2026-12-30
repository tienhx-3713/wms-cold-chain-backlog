# Báo cáo tiến độ — Sprint 5

Iteration: **Sprint 5** · Thời gian giả lập: 2027-01-25 (thứ Hai) đến 2027-02-04 (thứ Năm), 9 ngày làm việc vì nghỉ Tết từ 2027-02-05 · Số liệu cuối ngày 2027-02-02, ngày thứ 7

**Sprint 5 đang trễ.** Đã xong 35/94 SWP, theo kế hoạch phải xong 54. Dự kiến cuối sprint còn 23 SWP chuyển sang Sprint 6. Bốn sprint trước đều xong đúng kế hoạch.

## 1. Trạng thái

| Trạng thái | Số issue | Tổng SWP | Ghi chú |
|---|---|---|---|
| Done | 9 | 35 | #41, #57, #64, #87, #98, #105, #157, #199, #210 |
| In Review | 2 | 9 | #59, #91 |
| In Progress | 8 | 44 | #56, #97, #132, #176, #178, #196, #204, #211 |
| Blocked | 1 | 6 | #212. Chờ khách mở SFTP thử nghiệm |
| Todo | 0 | 0 | Mọi việc trong sprint đã bắt đầu |
| **Tổng** | **20** | **94** | 1.016 giờ |

**Các sprint trước:**

| Sprint | Thời gian | Ngày làm việc | Kế hoạch (SWP) | Đã xong (SWP) |
|---|---|---|---|---|
| Sprint 1 | 2026-11-30 đến 2026-12-11 | 10 | 88 | 88 |
| Sprint 2 | 2026-12-14 đến 2026-12-25 | 10 | 117 | 117 |
| Sprint 3 | 2026-12-28 đến 2027-01-08 | 9 | 103 | 103 |
| Sprint 4 | 2027-01-11 đến 2027-01-22 | 10 | 111 | 111 |
| **Tổng** |  |  | **419** | **419** |

Tính cả Sprint 5, dự án đã xong 454/695 SWP. Đội giả định có 24 người: 3 hạ tầng, 11 backend, 7 frontend, 2 test, 1 BA.

## 2. Burndown

![Burndown Sprint 5](./swp-report/burndown-sprint-5.svg)

| Cuối ngày | Kế hoạch còn | Thực tế còn | Lệch | Xong trong ngày |
|---|---|---|---|---|
| 25/01 | 94 | 94 | 0 | — |
| 26/01 | 94 | 94 | 0 | — |
| 27/01 | 92 | 92 | 0 | #199 |
| 28/01 | 92 | 92 | 0 | — |
| 29/01 | 83 | 86 | +3 | #64, #210 |
| 01/02 | 65 | 77 | +12 | #41, #157 |
| 02/02 | 40 | 59 | +19 | #57, #87, #98, #105 |
| 03/02 | 40 | — | — | — |
| 04/02 | 0 | — | — | — |

Đường kế hoạch tính theo ngày xong dự kiến của từng việc, nên đi theo bậc. Điểm chỉ được tính khi việc xong hẳn.

- **Ngày 1 đến 4:** đúng kế hoạch.
- **Từ ngày 5:** lệch tăng từ 3 lên 19 SWP. Ba việc #59, #91, #178 đáng ra đã xong nhưng còn đang review hoặc đang làm; #211 dừng giữa chừng.
- **#212 bị chặn:** khách chưa mở tài khoản SFTP thử nghiệm của ERP. Phần đọc file đã viết, chưa chạy thử được với máy chủ thật.
- **#196 chậm:** kết quả làm thêm giờ lệch với bảng tính mẫu của khách ở các ca vắt qua hai tuần. Đang chờ khách xác nhận cách cộng.
- **#132 chậm, kéo theo #211:** người phụ trách nghỉ ốm 3 ngày. Màn hình thu hồi cần dữ liệu từ hàm này nên cũng phải chờ.
- **#178 chậm:** tìm thấy thêm hàm còn đọc trạng thái cũ trên lô, nhiều hơn lúc lập kế hoạch.
- **Dự báo:** hai ngày cuối xong thêm 36 SWP. #196, #132, #211, #212 (23 SWP) chuyển sang Sprint 6.

## 3. Rủi ro trễ

Mốc theo lịch LAB-1: M-02 xong phần code 2027-03-12; M-04 xong test 2027-04-02; go-live 2027-06-01. Theo kế hoạch, việc code cuối cùng xong ngày 2027-03-04, còn dư 6 ngày làm việc trước M-02.

| Rủi ro | Issue | Ảnh hưởng tới mốc nào | Hành động | Ai làm, khi nào |
|---|---|---|---|---|
| Việc chuyển sang dồn vào Sprint 6, chỉ có 6 ngày làm việc vì Tết | #196, #132, #211, #212 | M-02. Không xong trong Sprint 6 thì mất 6 ngày dư | Lùi #209 và #213 sang Sprint 7, giao BE-11 (77 giờ). Trong Sprint 6, giao #205 cho BE-4 và #113 cho FE-6 để BE-8, FE-1 làm nốt #132, #211 | PM, 2027-02-03 |
| Khách chưa mở SFTP thử nghiệm | #212 → #213, #149 | M-02 của phần kết nối; sau đó M-04 | Gửi lại yêu cầu kèm hạn. Trong lúc chờ, chạy thử trên máy chủ SFTP nội bộ | BA-1 gửi 2027-02-03, hạn khách mở 2027-02-12 |
| **Giờ làm thêm 960** tính lệch với bảng của khách | #196 → #93, #94 | M-02. Sai cách tính thì công bố lịch trái luật | Gửi khách ba ca ví dụ để chốt cách cộng. BE-1 làm #93 trước với các giới hạn đã xong, ghép #196 sau | BA-1 gửi 2027-02-03; BE-5 sửa xong 2027-02-16 |
| Phần thu hồi chậm dây chuyền | #132 → #208, #209, #211 | M-02 của epic #127 | BE-7 hỗ trợ BE-8 sau khi xong #176. FE-1 làm trước phần không cần dữ liệu thu hồi | BE-8 và BE-7, 2027-02-15 |
| Bỏ cột cũ trên lô khi còn hàm đang đọc | #178 → #179 | M-02. Bỏ sớm làm hỏng tra cứu tồn kho | Chỉ bắt đầu #179 khi toàn bộ test DB đạt trên bản đã sửa | BE-9 và BE-3, 2027-02-12 |
| 27 màn hình đã có spec nhưng chưa chia việc code | #157–#160 | M-02. Theo LAB-1 cần khoảng 170 ngày công (125,5 cài đặt cộng 35% unit test), trong khi tuần cuối trước M-02 chỉ trống khoảng 90 | Trình khách danh sách màn làm trước M-02 và màn lùi lại; chia issue sau khi khách duyệt spec | PM trình 2027-02-15, khách chốt 2027-02-19 |

**Đề nghị cho Sprint 6:** kế hoạch ban đầu 45 SWP, cộng 23 SWP chuyển sang, trừ 7 SWP lùi sang Sprint 7, còn 61 SWP. BE-5 và BE-10 không có việc mới ở Sprint 6 nên làm tiếp #196 và #212.
