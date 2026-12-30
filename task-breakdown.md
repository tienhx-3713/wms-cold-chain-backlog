# Chia task

## 1. Nguyên tắc chia

- **Epic** là một mảng nghiệp vụ hoặc một ràng buộc lớn. **Issue** gom các việc của một màn hình hay một hàm xử lý. **Sub-issue** là việc giao cho một người. Epic nhỏ thì việc nằm thẳng dưới epic.
- **Độ hạt:** một việc có một đầu mối, một phần spec, một kết quả kiểm được. Việc code ở mức 2 đến 12 SWP. Màn hình, API và hàm DB tách riêng khi hai người làm song song được.
- **Điểm và giờ** ghi ở việc cuối cùng, trong hai trường SWP và Giờ ước tính. Issue gom và epic có hai trường riêng, Tổng SWP con và Tổng giờ con, để không cộng trùng.
- **Người phụ trách** là giả định. Issue gom và epic ghi người nhận nhiều giờ nhất trong các việc con.
- **Iteration** chỉ xếp cho việc của Sprint 1 và Sprint 2. Việc còn lại để trống, chờ tốc độ thật của đội.
- **Xong** nghĩa là: đủ các dòng "Xong khi" trong issue, có unit test, qua review, chạy được ở môi trường dev. Việc viết spec xong khi tech lead đã soát; việc hỏi khách xong khi có trả lời bằng văn bản.
- **Phụ thuộc** ghi ở cuối issue. Việc chưa đủ đầu vào thì để trạng thái Blocked.

## 2. Spec → issue

| Spec | Epic | Issue / sub-issue | Phần chưa thành issue và vì sao |
|---|---|---|---|
| ADR-009 | #1 | #2 Dựng hạ tầng AWS Tokyo (#3–#6) | — |
| LOGIN, `prototype-gaps` GAP-032 | #1 | #7 Đăng nhập và phân quyền (#8–#11) | — |
| HOME, `prototype-gaps` GAP-034, GAP-026 | #1 | #12 Khung API và màn hình dùng chung (#13–#17) | — |
| ADR-012, `prototype-gaps` GAP-015 | #18 | #19 Tách tồn kho thành stock_units (#20–#23) | — |
| STOCK_SEARCH, LOT_DETAIL, CORRECT_LOT | #18 | #24 Tra cứu và đính chính lô (#25–#27) | — |
| F-010, F-051 | #18 | #28 Chuyển vị trí và truy xuất (#29–#32) | Màn chuyển vị trí (SCR010) chưa có spec → #157; #29 làm phần API |
| INBOUND_LIST, INBOUND_EDIT | #33 | #34 Lịch nhập (#35) | — |
| RECEIVING_INSPECT, RECEIVING_APPROVAL | #33 | #36 Kiểm hàng nhập (#37–#41) | — |
| QUARANTINE_JUDGE | #33 | #42 Cách ly và phán định (#43–#45) | — |
| ORDER_LIST, ORDER_EDIT | #46 | #47 Đơn hàng (#48, #49) | — |
| ALLOCATION | #46 | #50 Phân bổ hàng (#51–#54) | — |
| PICK_CHECK, VERIFY_PICK | #46 | #55 Lấy hàng (#56, #57) | — |
| LOADING_CHECK, SHIP_CONFIRM | #46 | #58 Xếp xe và xuất hàng (#59–#64) | — |
| ROUTE_LIST, ROUTE_EDIT | #65 | #66 Soạn lịch (#67–#71) | — |
| GET_TRAVEL_TIME | #65 | #72 Thời gian di chuyển (#73, #74) | Màn nhập tay (SCR058) chưa có spec chi tiết; #74 giới hạn ở một form |
| ROUTE_PUBLISH | #65 | #75 Công bố lịch (#76, #77) | — |
| LABOR_RULE, ADR-004 | #78 | #79 Quy tắc và dữ liệu giờ lái (#80–#84) | — |
| EVALUATE_ROUTE | #78 | #85 Bộ máy xét giờ lái (#86–#94) | — |
| DRIVER_COMPLIANCE, DRIVER_LOG | #78 | #95 Theo dõi giờ thực tế (#96–#99) | Màn hình xác nhận sự cố và đính chính giờ (SCR028) chưa có spec → #158 |
| DRIVER_TODAY, POD_ENTRY, DELIVERY_LIST | #100 | #101 Giao hàng có mạng (#102–#105) | Đính chính POD (SCR035) chưa có spec màn hình → #158 |
| COMPLETE_DELIVERY 4.1, ADR-007 | #100 | #106 Giao hàng khi mất mạng (#107–#109) | — |
| TEMP_POLICY | #110 | #111 Ngưỡng ba dải nhiệt (#112, #113) | — |
| LOGGER_IMPORT, IMPORT_LOGGER | #110 | #114 Nhập số đo và cảnh báo (#115–#119) | — |
| ALARM_QUEUE, DEVIATION_CASE | #110 | #120 Xem cảnh báo và phiếu sai lệch (#121–#123) | — |
| HACCP_REVIEW, REVIEW_HACCP | #110 | #124 Hồ sơ HACCP tháng (#125, #126) | — |
| TRACE_SEARCH, SEARCH_TRACE | #127 | #128 Truy xuất hai chiều (#129, #130) | — |
| RECALL_LIST, RECALL_CASE, OPEN_RECALL, CLOSE_RECALL | #127 | #131 Thu hồi hàng (#132–#134) | Thông báo thu hồi (SCR046) và nhập lại hàng trả (SCR037) chưa có spec → #159, #158 |
| SKU_MASTER, CONTRACT_MASTER | #135 | #136 Master SKU và hợp đồng giao hàng (#137–#139) | Duyệt thay đổi master (SCR060) chưa có spec → #160 |
| USER_ROLE, AUDIT_SEARCH | #135 | #140 Người dùng và nhật ký (#141, #142) | — |
| `WMS_SYSTEM_DESIGN` EV1, EV2, EV4 | #143 | #144–#147 | Định dạng file ERP chưa có → #164 |
| `WMS_SYSTEM_DESIGN` mục 7, 9, N1–N5 | #148 | #149–#154 | UAT và đào tạo: thuộc kế hoạch chung ở LAB-1, không phải việc của đội dev |
| `wireframe/README` mục 3 | #155 | #156 (#157–#160) | Việc code của 27 màn hình: chưa có spec thì chia ra chỉ là đoán |
| PREMISE P-04…P-06, P-10, P-11, P-13, P-15, P-18, P-19, P-24…P-28 | #155 | #161 (#162–#167) | Các giả định khác: khách trả lời khác thì chỉ đổi cấu hình, không cần issue |

49 chỗ prototype lệch thiết kế ở `prototype-gaps` đều có issue nhận; mã GAP ghi ở dòng Spec của từng issue.

## 3. Hạng mục chịu ràng buộc đặc thù

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| **Giới hạn giờ lái xe tải từ 2024** | #67, #71, #76, #80, #81, #82, #83, #84, #86, #87, #88, #89, #90, #91, #92, #93, #94, #96, #97, #98, #99, #102, #150, #158, #162, #163 | Sai một phút cũng là vi phạm pháp luật. Mỗi giới hạn có cách tính riêng, cần test biên riêng và người hiểu quy định duyệt |
| **Ba dải nhiệt 15–25, 0–5, ≤ −18°C** | #21, #25, #29, #37, #39, #43, #44, #51, #60, #61, #62, #63, #64, #69, #112, #113, #115, #117, #118, #119, #121, #122, #123, #125, #126, #137, #147, #149, #157, #167 | Mỗi dải có ngưỡng và cách xử lý riêng; hàng sai nhiệt phải bị khóa ở mọi chỗ, không chỉ ở màn nhập |
| **Hạn dùng 消費期限, 賞味期限, quy tắc 1/3 và 1/2** | #25, #27, #31, #37, #49, #51, #54, #56, #59, #62, #64, #137, #139, #149 | Tính theo ngày, theo hợp đồng từng khách; dễ sai ở ngày biên |
| **Truy xuất gạo, bò** | #21, #26, #27, #30, #37, #44, #129, #130, #132, #133, #134, #137, #149, #151, #159, #165, #166 | Thiếu thông tin thì hàng phải cách ly; dữ liệu phải giữ để tra ngược |

Mỗi ràng buộc có một label, lọc được trên Project.

Riêng giờ lái, từng giới hạn là một việc:

| Giới hạn | Issue |
|---|---|
| Lái liên tục 4 giờ, nghỉ 30 phút | #87 |
| Ràng buộc ngày 13 đến 15 giờ, nghỉ giữa ca 9 giờ | #88 |
| Lái hai ngày 9 giờ/ngày, hai tuần 44 giờ/tuần | #89 |
| Tháng 284 giờ, năm 3.300 giờ, làm thêm 960 giờ | #90 |
| Làm ngày nghỉ 1 lần/2 tuần | #91 |
| Xét lại ngày liền kề khi đổi lịch | #92 |
| Test biên đối chiếu văn bản | #94, #150 |

## 4. Chỗ hở, mâu thuẫn của spec LAB-4

| Spec | Chỗ hở / mâu thuẫn | Xử lý |
|---|---|---|
| `wireframe/README` mục 3 | 27 trong 63 màn hình chưa có spec chi tiết. Cả 27 đều ngoài 35 màn chính đã chốt ở LAB-2 | Tạo issue làm rõ (#157, #158, #159, #160) |
| `RECORD_DRIVER_LOG` | Có quy tắc xác nhận sự cố và đính chính giờ nhưng không có màn hình, API (SCR028) | Tạo issue làm rõ (#158); #99 chỉ làm phần quy tắc và phần khai |
| `business-rules` mục 6; PREMISE P-04, P-25 | Ngày bắt đầu kỳ hai tuần, tháng, năm và ngày nghỉ theo luật đang là giả định | Tạo issue làm rõ (#162) |
| `GET_TRAVEL_TIME`; ADR-011 | Chưa chọn nhà cung cấp bản đồ, chưa rõ có được lưu kết quả 24 giờ | Tạo issue làm rõ (#163) |
| `WMS_SYSTEM_DESIGN` EV1; ADR-007, 009 | Chưa có mẫu file ERP, nhà cung cấp danh tính, dòng máy của tài xế | Tạo issue làm rõ (#164) |
| `INSPECT_INBOUND`; PREMISE P-24 | Thiếu truy xuất thì cách ly hay từ chối; một lô bò có thể có nhiều mã | Tạo issue làm rõ (#165) |
| `IMPORT_LOGGER`; PREMISE P-10, P-11 | Mỗi dải nhiệt có cần số lần vượt riêng, có miễn lúc xả đá không | Tạo issue làm rõ (#167) |
| `ORDER_EDIT`, `OPEN_RECALL`, `CLOSE_RECALL`; PREMISE P-26, P-27, P-28 | Đơn được sửa, hủy đến bước nào; ai mở, đóng phiếu thu hồi; công thức đối số lượng | Tạo issue làm rõ (#166) |
| ADR-007 | iOS có thể xóa dữ liệu của PWA; ADR chọn PWA khi chưa thử trên máy thật | Tạo issue làm rõ (#107), làm ở Sprint 1 vì có thể đổi hướng |
| `WMS_DB` mục 5 | F-007, F-014, F-015, F-046, F-054 chưa có bảng | Để mở: thiết kế cùng lúc viết spec ở #157 và #159, làm trước dễ phải sửa lại |
