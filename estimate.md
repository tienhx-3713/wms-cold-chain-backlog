# Estimate

## 1. Báo cáo HTML

[`swp-report/report.html`](./swp-report/report.html), tạo bằng skill `tkm:estimate-swp`. Tải file về mở bằng trình duyệt để xem đủ bảng và bộ lọc. Báo cáo chỉ dùng để xem SWP: nút "Giờ" trong đó nhân một hệ số chung, mặc định 1, nên không khớp cách quy đổi ở phần 3.

Báo cáo chấm 123 việc ban đầu, tổng 693 SWP. Sau đó 23 việc dài hơn 80 giờ được tách thành 49 việc con, nên trên Project có 149 việc, tổng 695 SWP. Chênh 2 SWP: làm tròn khi tách ba việc 12 điểm thêm 3, chấm lại ba việc con bớt 1. Bảng tách nằm ở `task-breakdown.md` phần 2.

## 2. Issue mẫu để kiểm

Skill tự chọn 5 issue theo quy tắc cố định: nhỏ nhất, giữa, lớn nhất, lệch xa nhất, ít chắc chắn nhất.

| Issue | Skill chấm (Scope × Complexity → SWP) | Người chốt | Lý do |
|---|---|---|---|
| #162 Làm rõ kỳ tính và ngoại lệ giờ lái (nhỏ nhất) | 1 × 1 → 1 | 1 | Giữ nguyên. Một bộ câu hỏi, sửa một chỗ trong PREMISE; không tính thời gian chờ khách |
| #123 Màn hình 逸脱ケース (giữa) | 3 × 2 → 5 | 5 | Giữ nguyên. Một màn nhưng nhiều vùng, phiếu có nhiều trạng thái và phân quyền; API là issue khác |
| #153 Kiểm bảo mật và quyền theo 10 vai trò (lớn nhất) | 8 × 2 → 12 | 12 | Giữ nguyên. Ma trận 10 vai trò × 83 API nên rộng, cách thử lặp lại được |
| #11 Thay kiểm quyền theo Supabase bằng kiểm vai trò trong hàm DB (lệch xa mức giữa) | 8 × 2 → 12 | 12 | Giữ nguyên. Đụng mọi hàm và policy, cách sửa lặp lại; #153 kiểm quyền lại lần nữa |
| #157 Spec kho: dải nhiệt tạm, cất hàng, chuyển vị trí, kiểm kê (7 màn) (ít chắc chắn nhất) | 5 × 1 → 6 | 6 | Giữ nguyên. Bảy màn viết theo mẫu có sẵn; kiểm kê chưa có bảng là chỗ thiếu thông tin, không cộng vào độ khó |

**Vì sao không sửa issue nào.** Cả 5 điểm đúng thang của skill. Khi giải thích điểm, AI từng đề xuất nâng #157 lên 5 × 2 → 8 vì số giờ mỗi màn trông thấp. Đề xuất này sai quy tắc: skill không chấm theo giờ, và thiếu thông tin chỉ làm giảm độ tin cậy, không làm tăng điểm. Người làm bài quyết định giữ nguyên nếu điểm đã đúng theo skill.

Hai issue mẫu #153 và #11 sau đó được tách nhỏ. Việc con giữ Complexity đã chốt, chia Scope 8 thành 3, 3 và 2.

**Ba việc con được sửa điểm.** Lúc đầu mọi việc con giữ Complexity của việc gốc. Khi rà lại từng việc, ba điểm không khớp nội dung nên đã sửa:

| Việc con | Điểm khi tách | Người chốt | Lý do |
|---|---|---|---|
| #174 Test quyền của 10 vai trò cho 83 API | 2 × 2 → 3 | 3 × 2 → 5 | Cùng độ rộng với #214: mười vai trò × 83 API |
| #199 Ghi rõ ngày bị ảnh hưởng và chặn công bố | 1 × 5 → 3 | 1 × 2 → 2 | Dùng kết quả của #198, không tự tính giới hạn |
| #203 Hiện số bản ghi đang chờ gửi | 1 × 5 → 3 | 1 × 1 → 1 | Chỉ đếm và hiển thị; phần khó nằm ở #202 |


SWP lấy từ bảng tra của skill, không cộng hai trục. Complexity 1 nhân 1,25; 2 nhân 1,5; 3 nhân 2; 5 nhân 3. Kết quả làm tròn.

## 3. Quy ra giờ

**Cách đã chọn:** dùng quy ước đổi SWP ra giờ, không ước giờ trực tiếp từng issue.

**Vì sao chọn cách này.** Chưa có số giờ thật của đội, nên ước trực tiếp hơn một trăm việc sẽ thành hơn một trăm lần đoán, khó kiểm và khó nhất quán. Một tỷ lệ chung thì đối chiếu được với LAB-1 và chỉ cần sửa một chỗ khi có số thật. Đổi lại, giờ của từng việc riêng lẻ kém chính xác.

**Quy tắc.** Giờ = SWP × hệ số theo loại việc dưới đây. Áp cho mọi issue, không chỉnh tay issue nào.

| Loại việc | Giờ cho 1 SWP | Gồm |
|---|---|---|
| Có code (label `implement`) | **11** | 8 giờ làm và review, 3 giờ unit test |
| Test hệ thống, viết spec, hỏi khách | **8** | Không cần unit test |

**Vì sao 8 giờ.** Lấy mọi chức năng nghiệp vụ của LAB-1 trùng trọn với việc ở LAB-5: issue không gánh chức năng khác và không còn phần chờ spec. Có 17 chức năng như vậy:

| Chức năng LAB-1 | Cài đặt ở LAB-1 (ngày công) | Việc ở LAB-5 | SWP |
|---|---|---|---|
| F-001 Lịch nhập | 4,5 | #35 | 6 |
| F-004 Duyệt chênh lệch | 6 | #40, #41 | 8 |
| F-016 Đơn hàng | 10 | #48, #184, #185 | 12 |
| F-024 Kiểm khi lấy hàng | 7,5 | #56, #57 | 10 |
| F-027 Xác nhận xuất | 6 | #62, #64 | 9 |
| F-029 Thời gian di chuyển | 7 | #73, #74 | 9 |
| F-034 Lịch trong ngày của tài xế | 6,5 | #102 | 5 |
| F-041 Nhập file máy ghi | 8,5 | #116, #119 | 8 |
| F-042 Đánh giá nhiệt độ | 8 | #117 | 6 |
| F-043 Xem cảnh báo | 7,5 | #121 | 5 |
| F-052 Truy xuất | 18 | #130, #206, #207 | 15 |
| F-053 Thu hồi | 14 | #132, #208, #209, #210, #211 | 22 |
| F-057 Tìm nhật ký | 3,5 | #142 | 4 |
| F-060 Master SKU | 3,5 | #137, #138 | 9 |
| F-061 Master hợp đồng | 6,5 | #139 | 5 |
| F-072 Email | 3,5 | #147 | 5 |
| F-076 Xuất tồn cho ERP | 3,5 | #145 | 3 |
| **Tổng** | **124** |  | **141** |

Tức 1 SWP ≈ 7,0 giờ cài đặt. Mình làm tròn lên **8 giờ**, một ngày công. Từng dòng lệch nhiều, nên tỷ lệ này dùng cho tổng, không dùng để đánh giá một việc hay một người.

**Vì sao thêm 3 giờ.** LAB-1 cộng 70% cho detail design và unit test. Detail design đã làm ở LAB-4. Mình giả định unit test chiếm nửa còn lại, 35% của 8 giờ, làm tròn lên 3.

## 4. Tổng theo epic

| Epic | Số issue | Tổng SWP | Tổng giờ | Ghi chú |
|---|---|---|---|---|
| #1 Nền tảng, hạ tầng và đăng nhập | 17 | 79 | 869 |  |
| #18 Dữ liệu và tồn kho theo vị trí | 14 | 61 | 671 |  |
| #33 Nhập hàng và cách ly | 11 | 48 | 528 |  |
| #46 Phân bổ và xuất hàng | 15 | 73 | 803 |  |
| #65 Lịch xe: soạn và công bố | 12 | 53 | 583 |  |
| #78 Giới hạn giờ lái xe tải từ 2024 | 22 | 105 | 1.125 | Lớn nhất: giới hạn giờ lái tách thành từng việc |
| #100 Giao hàng và bằng chứng | 9 | 43 | 473 |  |
| #110 Nhiệt độ ba dải và HACCP | 13 | 61 | 671 |  |
| #127 Truy xuất và thu hồi | 8 | 37 | 407 |  |
| #135 Master, người dùng và nhật ký | 5 | 23 | 253 |  |
| #143 Kết nối ngoài | 5 | 22 | 242 |  |
| #148 Kiểm thử toàn hệ thống và chuyển đổi | 8 | 50 | 400 | Không gồm UAT |
| #155 Viết spec còn thiếu và làm rõ câu hỏi | 10 | 40 | 320 | Chưa gồm việc code của 27 màn hình |
| **Tổng** | **149** | **695** | **7.345** | 918 ngày công |

Số issue chỉ đếm việc có điểm, không đếm epic và issue gom.

## 5. So với estimate LAB-1

LAB-1 tính cả 80 chức năng; LAB-5 mới chia việc code cho phần đã có spec. Bảng dưới chỉ so các chức năng có ở cả hai bên, đơn vị ngày công. Số LAB-1 là phần cài đặt cộng 35% unit test, để cùng phạm vi với LAB-5.

| Phần | LAB-1 | LAB-5 | Chênh | Vì sao |
|---|---|---|---|---|
| Tồn kho, truy xuất | 36 | 84 | +48 | Tách tồn kho theo vị trí và chuyển dữ liệu cũ, LAB-1 chưa có |
| Nhập hàng, cách ly | 53 | 66 | +13 | Thêm chuyện giữ nhiều lý do cách ly, chờ duyệt chênh lệch |
| Phân bổ, xuất hàng | 101 | 100 | -1 | Prototype LAB-2 đã giải xong thứ tự xét lô; LAB-1 đặt hệ số phức tạp cao |
| Lịch xe | 65 | 73 | +8 | Phần xét giờ lái chuyển hết sang dòng dưới; việc soạn lịch rõ hơn sau LAB-4 |
| Giờ lái | 74 | 141 | +67 | LAB-1 coi việc xét luật là một chức năng. LAB-4 tìm ra cách tính riêng cho từng giới hạn, việc trước và sau ca, ngày nghỉ, xét lại ngày liền kề |
| Giao hàng | 72 | 59 | -13 | LAB-1 đặt hệ số phức tạp cao cho phần mất mạng; LAB-5 thử trên máy thật trước (#107) nên phần sau rõ hơn |
| Nhiệt độ, HACCP | 91 | 84 | -7 | Gần khớp |
| Truy xuất hai chiều, thu hồi | 43 | 51 | +8 | LAB-4 thêm bước đối đủ số lượng, hủy phiếu mở nhầm |
| Master, người dùng, nhật ký | 28 | 32 | +4 | Thêm phiên bản SKU có ngày hiệu lực |
| Kết nối | 30 | 30 | 0 | Khớp |
| **Tổng** | **593** | **720** | **+127** | Tăng chủ yếu ở giờ lái và tồn kho |

- PREMISE không đổi, nên không có chênh lệch nào đến từ thay đổi tiền đề.
- 17 chức năng còn lại của LAB-1 (125,5 ngày công cài đặt) giữ nguyên số cũ, chờ spec ở #157–#160.
- Chức năng mới có một phần spec thì LAB-5 chỉ gồm phần đó: F-010, F-033, F-038, F-039, F-063, F-065, F-067. Phần màn hình còn lại chưa có trong cột LAB-5, nên cột này thấp hơn thật một ít.
- Không so epic #1, #148 và #155. LAB-1 tính hạ tầng, test hệ thống và viết spec theo giai đoạn, không theo chức năng; 4 chức năng đăng nhập và phần chung (F-068, F-070, F-071, F-073) vì vậy cũng để ngoài bảng.
