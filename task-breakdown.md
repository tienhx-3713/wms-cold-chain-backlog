# Chia task

## 1. Nguyên tắc chia

- **Epic** là một mảng nghiệp vụ hoặc một ràng buộc lớn. **Issue** gom các việc của một màn hình hay một hàm xử lý. **Sub-issue** là việc giao cho một người. Epic nhỏ thì việc nằm thẳng dưới epic; việc lớn thì có thêm một tầng con.
- **Độ hạt:** một việc có một đầu mối, một phần spec, một kết quả kiểm được. Màn hình, API và hàm DB tách riêng khi hai người làm song song được.
- **Dừng chia** khi một người làm xong trong một sprint, tức không quá 80 giờ. **Tách tiếp thành sub-issue** khi dài hơn: 23 việc đã tách như vậy, xem bảng ở phần 2. Khi tách thì chia Scope, giữ Complexity của việc gốc, trừ khi nội dung việc con cho thấy khác.
- **Điểm và giờ** ghi ở việc cuối cùng, trong hai trường SWP và Giờ ước tính. Issue gom và epic có hai trường riêng, Tổng SWP con và Tổng giờ con, để không cộng trùng.
- **Người phụ trách** là giả định. Issue gom và epic ghi người nhận nhiều giờ nhất trong các việc con.
- **Iteration:** mọi việc có điểm đều được xếp vào Sprint 1 đến 9, theo thứ tự phụ thuộc và không ai quá 80 giờ một sprint. Sprint 8 và 9 dành cho test toàn hệ thống. Issue gom và epic trải qua nhiều sprint nên để trống.
- **Xong** nghĩa là: đủ các dòng "Xong khi" trong issue, có unit test, qua review, chạy được ở môi trường dev. Việc viết spec xong khi tech lead đã soát; việc hỏi khách xong khi có trả lời bằng văn bản.
- **Phụ thuộc** ghi ở cuối issue. Việc chưa đủ đầu vào thì để trạng thái Blocked.

## 2. Spec → issue

| Spec | Epic | Issue / sub-issue | Phần chưa thành issue và vì sao |
|---|---|---|---|
| ADR-009, ADR-010 | #1 | #2 Dựng hạ tầng AWS Tokyo (#3–#6) | — |
| LOGIN, `prototype-gaps` GAP-032, CREATE_SESSION, ADR-002 | #1 | #7 Đăng nhập và phân quyền (#8–#11) | — |
| HOME, `prototype-gaps` GAP-034, GAP-026, ADR-001 | #1 | #12 Khung API và màn hình dùng chung (#13–#17) | — |
| ADR-012, `prototype-gaps` GAP-015 | #18 | #19 Tách tồn kho thành stock_units (#20–#23) | — |
| STOCK_SEARCH, LOT_DETAIL, CORRECT_LOT | #18 | #24 Tra cứu và đính chính lô (#25–#27) | — |
| F-010, F-051 | #18 | #28 Chuyển vị trí và truy xuất (#29–#32) | Màn chuyển vị trí (SCR010) chưa có spec → #157; #29 làm phần API |
| INBOUND_LIST, INBOUND_EDIT | #33 | #34 Lịch nhập (#35) | — |
| RECEIVING_INSPECT, RECEIVING_APPROVAL, INSPECT_INBOUND, APPROVE_INSPECTION | #33 | #36 Kiểm hàng nhập (#37–#41) | — |
| QUARANTINE_JUDGE, JUDGE_LOT | #33 | #42 Cách ly và phán định (#43–#45) | — |
| ORDER_LIST, ORDER_EDIT | #46 | #47 Đơn hàng (#48, #49) | — |
| ALLOCATION, ALLOCATE_ORDER, ADR-003 | #46 | #50 Phân bổ hàng (#51–#54) | — |
| PICK_CHECK, VERIFY_PICK | #46 | #55 Lấy hàng (#56, #57) | — |
| LOADING_CHECK, SHIP_CONFIRM, CHECK_SHIPMENT, SHIP_ORDER | #46 | #58 Xếp xe và xuất hàng (#59–#64) | — |
| ROUTE_LIST, ROUTE_EDIT | #65 | #66 Soạn lịch (#67–#71) | — |
| GET_TRAVEL_TIME, ADR-011 | #65 | #72 Thời gian di chuyển (#73, #74) | Màn nhập tay (SCR058) chưa có spec chi tiết; #74 giới hạn ở một form |
| ROUTE_PUBLISH, PUBLISH_ROUTE, ADR-008 | #65 | #75 Công bố lịch (#76, #77) | — |
| LABOR_RULE, ADR-004 | #78 | #79 Quy tắc và dữ liệu giờ lái (#80–#84) | — |
| EVALUATE_ROUTE, ADR-005 | #78 | #85 Bộ máy xét giờ lái (#86–#94) | — |
| DRIVER_COMPLIANCE, DRIVER_LOG, RECORD_DRIVER_LOG | #78 | #95 Theo dõi giờ thực tế (#96–#99) | Màn hình xác nhận sự cố và đính chính giờ (SCR028) chưa có spec → #158 |
| DRIVER_TODAY, POD_ENTRY, DELIVERY_LIST | #100 | #101 Giao hàng có mạng (#102–#105) | Đính chính POD (SCR035) chưa có spec màn hình → #158 |
| COMPLETE_DELIVERY 4.1, ADR-007 | #100 | #106 Giao hàng khi mất mạng (#107–#109) | — |
| TEMP_POLICY, ADR-004 | #110 | #111 Ngưỡng ba dải nhiệt (#112, #113) | — |
| LOGGER_IMPORT, IMPORT_LOGGER, ADR-006 | #110 | #114 Nhập số đo và cảnh báo (#115–#119) | — |
| ALARM_QUEUE, DEVIATION_CASE, CLOSE_DEVIATION | #110 | #120 Xem cảnh báo và phiếu sai lệch (#121–#123) | — |
| HACCP_REVIEW, REVIEW_HACCP | #110 | #124 Hồ sơ HACCP tháng (#125, #126) | — |
| TRACE_SEARCH, SEARCH_TRACE | #127 | #128 Truy xuất hai chiều (#129, #130) | — |
| RECALL_LIST, RECALL_CASE, OPEN_RECALL, CLOSE_RECALL | #127 | #131 Thu hồi hàng (#132–#134) | Thông báo thu hồi (SCR046) và nhập lại hàng trả (SCR037) chưa có spec → #159, #158 |
| SKU_MASTER, CONTRACT_MASTER | #135 | #136 Master SKU và hợp đồng giao hàng (#137–#139) | Duyệt thay đổi master (SCR060) chưa có spec → #160 |
| USER_ROLE, AUDIT_SEARCH | #135 | #140 Người dùng và nhật ký (#141, #142) | — |
| `WMS_SYSTEM_DESIGN` EV1, EV2, EV4 | #143 | #144–#147 | Định dạng file ERP chưa có → #164 |
| `WMS_SYSTEM_DESIGN` mục 7, 9, N1–N5 | #148 | #149–#154 | UAT và đào tạo: thuộc kế hoạch chung ở LAB-1, không phải việc của đội dev |
| `wireframe/README` mục 3 | #155 | #156 (#157–#160) | Việc code của 27 màn hình: chưa có spec thì chia ra chỉ là đoán |
| PREMISE P-04…P-06, P-10, P-11, P-13, P-15, P-18, P-19, P-24…P-28 | #155 | #161 (#162–#167) | Các giả định khác: khách trả lời khác thì chỉ đổi cấu hình, không cần issue |

**23 việc dài hơn 80 giờ đã tách tiếp:**

| Việc lớn | SWP khi chấm | Tách thành (SWP) |
|---|---|---|
| #3 Dựng mạng, ALB, WAF và ECS Fargate bằng Terraform | 5 × 2 → 8 | #168 Dựng VPC, ALB và ECS Fargate cho 4 môi trường (5); #169 Bật WAF và chặn đường vào thẳng ECS (3) |
| #4 Dựng RDS PostgreSQL Multi-AZ, S3, KMS, Secrets Manager | 5 × 2 → 8 | #170 Dựng RDS PostgreSQL Multi-AZ và sao lưu liên tục (5); #171 Dựng S3, KMS và Secrets Manager (3) |
| #11 Thay kiểm quyền theo Supabase bằng kiểm vai trò trong hàm DB | 8 × 2 → 12 | #172 Đổi hàm DB sang kiểm vai trò của người dùng trong transaction (5); #173 Bỏ policy theo Supabase và thu quyền ghi thẳng bảng (5); #174 Test quyền của 10 vai trò cho 83 API (5) |
| #22 Chuyển dữ liệu lô cũ sang stock_units và đối chiếu tổng | 5 × 3 → 10 | #175 Viết script chuyển lô cũ thành đơn vị tồn (6); #176 Đổi khóa ngoại sang đơn vị tồn (4) |
| #23 Sửa các hàm và truy vấn đang đọc trạng thái trên lô | 8 × 2 → 12 | #177 Sửa hàm nhập, cách ly và phân bổ sang đọc stock_units (5); #178 Sửa hàm lấy hàng, xuất và giao sang đọc stock_units (5); #179 Sửa truy vấn tra cứu và bỏ cột cũ trên lô (3) |
| #37 Hàm inspect_inbound: chốt kiểm, tạo lô và đơn vị tồn | 5 × 3 → 10 | #180 inspect_inbound: kiểm số lượng, ngày, hạn, truy xuất và dải nhiệt (6); #181 inspect_inbound: tạo lô, đơn vị tồn và tự cách ly (4) |
| #39 Màn hình 入荷検品 trên tablet | 5 × 2 → 8 | #182 入荷検品: nhập số lượng, chênh lệch và nhiệt độ (5); #183 入荷検品: ô truy xuất theo loại hàng và chụp ảnh (3) |
| #49 API và màn hình 受注登録・詳細, sửa và hủy đơn | 5 × 2 → 8 | #184 API tạo, đọc, sửa và hủy đơn (5); #185 Màn hình 受注登録・詳細 (3) |
| #68 API tạo, sửa, đọc lịch và gợi ý đơn | 5 × 2 → 8 | #186 API tạo, sửa và đọc lịch, có chặn ghi đè (5); #187 API gợi ý đơn xếp được vào lịch (3) |
| #70 Trang soạn lịch: thứ tự dừng, thêm đơn, thêm nghỉ | 5 × 2 → 8 | #188 Soạn lịch: thứ tự dừng và thêm nghỉ (5); #189 Soạn lịch: danh sách đơn chưa xếp và thêm đơn (3) |
| #76 Hàm và API công bố, tạo phiên bản | 3 × 5 → 9 | #190 Hàm công bố: khóa tài xế, xe và tạo bản chụp (6); #191 Hủy lịch chưa chạy và trả đơn về danh sách (3) |
| #84 Bảng tổng giờ theo ca và việc tính lại | 3 × 5 → 9 | #192 Bảng tổng giờ theo ca, nối thực tế với kế hoạch (6); #193 Tính lại tổng giờ khi lịch hoặc giờ thay đổi (3) |
| #88 Xét ràng buộc ngày 24 giờ, phần trùng ca sau và giờ nghỉ | 3 × 5 → 9 | #194 Xét ràng buộc ngày 13 đến 15 giờ và phần trùng ca sau (6); #195 Xét giờ nghỉ giữa hai ca (3) |
| #90 Xét lũy kế tháng, năm và giờ làm thêm 960 | 3 × 5 → 9 | #196 Xét giờ làm thêm 960, không tính trùng (6); #197 Xét lũy kế tháng 284 giờ và năm 3.300 giờ (3) |
| #92 Xét lại ngày trước và ngày sau khi công bố | 3 × 5 → 9 | #198 Tính lại mọi giới hạn của hai ngày liền kề (6); #199 Ghi rõ ngày bị ảnh hưởng và chặn công bố (2) |
| #104 Màn hình 納品・POD trên điện thoại | 5 × 2 → 8 | #200 納品・POD: các bước giao, ảnh và chữ ký (5); #201 納品・POD: vị trí thiết bị và lý do từ chối (3) |
| #108 Hàng đợi mã hóa trên thiết bị | 3 × 5 → 9 | #202 Lưu bản ghi giao hàng đã mã hóa trên thiết bị (6); #203 Hiện số bản ghi đang chờ gửi (1) |
| #118 Tìm hàng có mặt lúc vượt ngưỡng và cách ly | 3 × 5 → 9 | #204 Dựng lại vị trí hàng lúc vượt ngưỡng (6); #205 Cách ly hàng trong kho và ghi hàng đã xuất vào phiếu (3) |
| #129 Hàm và API トレース検索 | 5 × 3 → 10 | #206 Truy xuất xuôi và ngược trong DB (6); #207 API トレース検索 và tốc độ trên dữ liệu một năm (4) |
| #133 Hàm và API đối số lượng, đóng phiếu thu hồi | 5 × 2 → 8 | #208 Ghi số thu, số hủy, liên hệ khách và việc cần làm (5); #209 Điều kiện đóng và hủy phiếu thu hồi (3) |
| #134 Màn hình 回収ケース一覧・詳細 | 5 × 2 → 8 | #210 Màn hình 回収ケース一覧 (3); #211 Màn hình 回収ケース詳細 (5) |
| #144 Nhập đơn và lịch nhập từ ERP qua SFTP | 5 × 3 → 10 | #212 Nhận file SFTP từ ERP và nhập đơn hàng (6); #213 Nhập lịch nhập hàng từ file ERP (4) |
| #153 Kiểm bảo mật và quyền theo 10 vai trò | 8 × 2 → 12 | #214 Thử vượt quyền 10 vai trò trên 83 API (5); #215 Quét phụ thuộc và thử tệp độc hại (5); #216 Kiểm nhật ký không lộ dữ liệu người nhận (3) |

49 chỗ prototype lệch thiết kế ở `prototype-gaps` đều có issue nhận; mã GAP ghi ở dòng Spec của từng issue.

## 3. Hạng mục chịu ràng buộc đặc thù

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| **Giới hạn giờ lái xe tải từ 2024** | #67, #71, #80, #81, #82, #83, #86, #87, #89, #91, #93, #94, #96, #97, #98, #99, #102, #150, #158, #162, #163, #190, #191, #192, #193, #194, #195, #196, #197, #198, #199 | Sai một phút cũng là vi phạm pháp luật. Mỗi giới hạn có cách tính riêng, cần test biên riêng và người hiểu quy định duyệt |
| **Ba dải nhiệt 15–25, 0–5, ≤ −18°C** | #21, #25, #29, #43, #44, #51, #60, #61, #62, #63, #64, #69, #112, #113, #115, #117, #119, #121, #122, #123, #125, #126, #137, #147, #149, #157, #167, #180, #181, #182, #183, #204, #205 | Mỗi dải có ngưỡng và cách xử lý riêng; hàng sai nhiệt phải bị khóa ở mọi chỗ, không chỉ ở màn nhập |
| **Hạn dùng 消費期限, 賞味期限, quy tắc 1/3 và 1/2** | #25, #27, #31, #51, #54, #56, #59, #62, #64, #137, #139, #149, #180, #181, #184, #185 | Tính theo ngày, theo hợp đồng từng khách; dễ sai ở ngày biên |
| **Truy xuất gạo, bò** | #21, #26, #27, #30, #44, #130, #132, #137, #149, #151, #159, #165, #166, #180, #181, #206, #207, #208, #209, #210, #211 | Thiếu thông tin thì hàng phải cách ly; dữ liệu phải giữ để tra ngược |

Mỗi ràng buộc có một label, lọc được trên Project.

Riêng giờ lái, từng giới hạn là một việc:

| Giới hạn | Issue |
|---|---|
| Lái liên tục 4 giờ, nghỉ 30 phút | #87 |
| Ràng buộc ngày 13 đến 15 giờ | #194 (thuộc #88) |
| Nghỉ giữa hai ca, tối thiểu 9 giờ | #195 (thuộc #88) |
| Lái hai ngày 9 giờ/ngày, hai tuần 44 giờ/tuần | #89 |
| Tháng 284 giờ, năm 3.300 giờ | #197 (thuộc #90) |
| Làm thêm 960 giờ một năm | #196 (thuộc #90) |
| Làm ngày nghỉ 1 lần/2 tuần | #91 |
| Xét lại ngày liền kề khi đổi lịch | #198, #199 (thuộc #92) |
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
