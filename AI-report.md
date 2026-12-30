# AI report

Toàn bộ nội dung repo do AI (Claude Code) soạn. Phần 2 ghi rõ con người đã xem gì.

## 1. Dùng AI cho từng việc

| Việc | Skill, công cụ | Cách làm |
|---|---|---|
| Chia task | Claude Code, không dùng skill riêng | Đưa bộ spec LAB-4, yêu cầu mỗi việc chỉ có một phần spec, một đầu mối và một điều kiện xong kiểm được. Từng giới hạn giờ lái phải là một việc. Backlog là một file dữ liệu; script sinh nội dung issue và các bảng Markdown |
| Chấm SWP | `tkm:estimate-swp` | AI chấm Scope và Complexity kèm lý do cho từng việc. Script của skill tra bảng ra SWP, kiểm phép tính, chọn 5 issue mẫu và tạo báo cáo HTML |
| Quy ra giờ | Script đối chiếu với LAB-1 | Tìm chức năng LAB-1 trùng trọn với việc LAB-5, so ngày công với SWP rồi rút ra tỷ lệ |
| Báo cáo tiến độ | Script | Trạng thái và ngày xong là dữ liệu giả lập. Số còn lại mỗi ngày, burndown, bảng trạng thái đều tính từ dữ liệu đó |
| Ghi lên GitHub Project | Agent chạy `gh` (GitHub CLI) | Agent chạy một script theo từng bước: tạo issue đúng thứ tự số, nối cha con, tạo trường, rồi ghi SWP và giờ từ file kết quả chấm. Điểm không gõ tay. Mỗi bước lưu tiến độ để chạy lại không tạo trùng |

**Cách viết prompt.** Người làm bài đưa nguyên đề LAB-5, yêu cầu làm sau LAB-4 và dựa trên toàn bộ output LAB-4, rồi ra quyết định ở từng điểm dừng. AI tự cụ thể hóa thành các ràng buộc cho từng việc:

- **Chia task:** nguồn duy nhất là spec LAB-4; mỗi màn hình, hàm xử lý và chỗ lệch prototype phải có issue nhận; thiếu spec thì tạo issue viết spec, không đoán việc code.
- **Chấm SWP:** chấm riêng Scope và Complexity theo thang của skill, mỗi điểm một câu lý do; không nhìn số giờ khi chấm; thiếu thông tin thì giảm độ tin cậy, không tăng điểm.
- **Quy giờ:** một quy tắc cho mọi issue, rút từ số LAB-1; không sửa giờ riêng từng việc.
- **Báo cáo tiến độ:** viết cho khách đọc, nêu trễ ngay dòng đầu; mỗi rủi ro có mốc, hành động, người làm và hạn.
- **Đưa lên GitHub:** người làm bài đặt điều kiện không lộ thông tin mật; AI quét nội dung trước, tạo sau, rồi đọc lại để so.

## 2. Soát kết quả

| Bước | Máy kiểm | Người |
|---|---|---|
| Chia task | Đủ 80 chức năng, đủ 49 chỗ lệch, đủ 36 màn hình có spec, không việc nào quá 80 giờ, không việc nào phụ thuộc vào việc không tồn tại | Đã duyệt chung, 2026-12-30; không xem từng issue |
| Chấm SWP | Skill kiểm công thức và quy tắc | Đã review một lượt cách chấm điểm và phê duyệt, 2026-12-30. Giữ nguyên 5 issue mẫu, sửa 3 trong 49 việc con |
| Quy giờ, so LAB-1 | Tổng epic bằng tổng việc | Đã duyệt chung, 2026-12-30 |
| Tạo repo và Project | Đọc lại cả 216 issue từ GitHub, so với backlog gốc: cha con, trạng thái, SWP, giờ, người phụ trách, Iteration đều khớp. Quét trước khi đăng: không có tên khách, thông tin cá nhân, khoá bí mật, đoạn chép từ RFP. Đã mở repo và Project khi không đăng nhập | Đã đồng ý tạo repo và Project công khai, với điều kiện không lộ thông tin mật |

Vấn đề đã gặp:

- **Spec thiếu thì task thiếu.** Backlog bản đầu có 94 việc, chia từ bản LAB-4 chỉ có 14 màn hình. Người làm bài phát hiện LAB-4 thiếu so với 35 màn đã chốt ở LAB-2. Sau khi bổ sung spec, backlog tăng lên 123 việc, thêm hai epic truy xuất, thu hồi và master. Điểm, giờ và phần so LAB-1 đều tính lại.
- **Tỷ lệ giờ dựa trên mẫu chọn tay.** Bản trước lấy 7 chức năng do AI tự chọn. Nay chọn theo quy tắc cố định, ra 17 chức năng; tỷ lệ giảm từ 8 xuống 7,0 giờ, vẫn làm tròn lên 8.
- **Giờ thiếu unit test.** Ban đầu 1 SWP được quy bằng 8 giờ, nhưng con số LAB-1 dùng để so không gồm unit test, còn điều kiện xong của issue lại có. Mình tách thành 11 giờ cho việc có code và 8 giờ cho việc khác.
- **Skill không có nhóm cho việc viết tài liệu.** 10 việc viết spec, hỏi khách phải xếp vào nhóm Unknown với độ tin cậy thấp. Báo cáo HTML vì vậy hiện nhiều việc "ít chắc chắn" hơn thực tế.
- **Sprint giả lập không khả thi.** Bản đầu có việc 88 giờ mà một người xong trong 6 ngày, và Sprint 2 giao một người hơn 400 giờ. Đã tách việc, rồi dùng script xếp cả 149 việc vào 9 sprint theo phụ thuộc và số giờ của từng người.
- **Kịch bản trễ đặt sai chỗ.** AI giả lập trễ ngay ở Sprint 1, khi đội chưa có tốc độ nào để so. Người làm bài yêu cầu chuyển sang sprint sau. Nay Sprint 1–4 xong đúng kế hoạch, Sprint 5 mới trễ.
- **Task quá lớn.** Lần soát lại theo đề, sau khi đã đưa lên Project, cho thấy 23 việc dài hơn 80 giờ, một người không xong trong một sprint. Đã tách thành 49 việc con. Đáng ra phải kiểm điều này trước khi đăng.
- **Việc con thừa hưởng độ khó và thiếu phụ thuộc.** Khi tách, AI giữ nguyên Complexity của việc gốc nên việc hiện một con số cũng thành 33 giờ. 11 việc con cũng chưa ghi phải chờ việc nào. Rà lại từng việc rồi sửa 3 điểm và bổ sung phụ thuộc.
- **Gán nhầm spec.** README từng xếp ADR-005 (xét giờ lái) vào epic tồn kho, và bảng Spec → issue thiếu tên một số hàm. Đã đối chiếu lại đủ danh sách spec của LAB-4.

## 3. Nhìn lại

**Hiệu quả**

- Issue, bảng và báo cáo sinh từ một nguồn, nên số ở Project, `estimate.md` và `progress-report.md` khớp nhau.
- So với LAB-1 cho thấy đúng chỗ bị ước thiếu: phần giờ lái tăng nhiều nhất, vì mỗi giới hạn có cách tính riêng.

**Chưa tốt**

- 3 giờ unit test cho mỗi SWP là giả định, chưa có số đo thật.
- 4 việc viết spec (#157–#160) còn to. Khi đến lượt phải chia theo từng màn hình.
- Cả 5 sprint là giả lập nên burndown không nói gì về tốc độ thật của đội.
- Đội 24 người là giả định, chọn để kịp mốc M-02. Lịch chưa gồm việc code của 27 màn hình vừa viết xong spec.
