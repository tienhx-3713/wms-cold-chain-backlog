# WMS chuỗi kho lạnh — backlog và tiến độ (LAB-5)

Mã học viên: sẽ bổ sung sau · Đề: Product B

## Tổng quan

- Backlog chia từ bộ spec LAB-4, bản nộp ngày 2026-12-30. PREMISE không đổi so với bản đó.
- 13 epic, 54 issue gom việc (gồm 23 việc lớn đã tách), 149 việc có điểm và giờ. Tổng 695 SWP, 7.345 giờ.
- Sprint chạy giả lập: **Sprint 1 đến 5**. Sprint 1–4 xong đúng kế hoạch. Báo cáo lập ở **Sprint 5**, 2027-01-25 đến 2027-02-04, số liệu cuối ngày làm việc thứ 7 (2027-02-02).
- Dự án, khách hàng, người phụ trách và tiến độ đều là giả định. Repo chỉ chứa nội dung tự viết. Spec nằm ở bài nộp LAB-4, ở đây chỉ nhắc tên file.

## Link

- Repo: https://github.com/tienhx-3713/wms-cold-chain-backlog
- GitHub Project: https://github.com/users/tienhx-3713/projects/1
- Báo cáo chấm SWP: [`swp-report/report.html`](./swp-report/report.html)
- Kiểm cửa sổ ẩn danh: đã mở thử repo, Project, issue và báo cáo trên trình duyệt không đăng nhập GitHub, 2026-12-30

## Cấu trúc repo

| File / thư mục | Nội dung |
|---|---|
| `README.md` | File này |
| `PREMISE.md` | Thay đổi so với tiền đề LAB-4 (không có) |
| `task-breakdown.md` | Cách chia việc, spec nào thành issue nào, việc chịu ràng buộc đặc thù |
| `estimate.md` | Điểm SWP, cách quy ra giờ, so với LAB-1 |
| `progress-report.md` | Báo cáo Sprint 5, burndown, rủi ro trễ |
| `AI-report.md` | Dùng AI ở đâu, soát thế nào |
| `swp-report/` | Báo cáo HTML của skill chấm SWP và ảnh burndown |

## Spec → epic

| Spec | Epic trên Project | Ghi chú |
|---|---|---|
| ADR-001, 002, 009, 010; `WMS_SYSTEM_DESIGN` mục 3, 7, 8, 10; `_common/`; `LOGIN`, `HOME`; `CREATE_SESSION` | #1 — Nền tảng, hạ tầng và đăng nhập |  |
| ADR-012; `WMS_DB`; `business-rules` mục 3, 4; `STOCK_SEARCH`, `LOT_DETAIL`; `CORRECT_LOT` | #18 — Dữ liệu và tồn kho theo vị trí | Truy xuất gạo, bò |
| `INBOUND_LIST`, `INBOUND_EDIT`, `RECEIVING_INSPECT`, `RECEIVING_APPROVAL`, `QUARANTINE_JUDGE`; `INSPECT_INBOUND`, `APPROVE_INSPECTION`, `JUDGE_LOT` | #33 — Nhập hàng và cách ly | Ba dải nhiệt, truy xuất |
| `ORDER_LIST`, `ORDER_EDIT`, `ALLOCATION`, `PICK_CHECK`, `LOADING_CHECK`, `SHIP_CONFIRM`; `ALLOCATE_ORDER`, `VERIFY_PICK`, `CHECK_SHIPMENT`, `SHIP_ORDER`; ADR-003 | #46 — Phân bổ và xuất hàng | Hạn dùng, ba dải nhiệt |
| `ROUTE_LIST`, `ROUTE_EDIT`, `ROUTE_PUBLISH`; `PUBLISH_ROUTE`, `GET_TRAVEL_TIME`; ADR-008, 011 | #65 — Lịch xe: soạn và công bố | Lịch phải qua bộ xét giờ lái |
| `LABOR_RULE`, `DRIVER_COMPLIANCE`, `DRIVER_LOG`; `EVALUATE_ROUTE`, `RECORD_DRIVER_LOG`; `business-rules` mục 5, 6; ADR-004, 005 | #78 — Giới hạn giờ lái xe tải từ 2024 | **Giới hạn giờ lái xe tải từ 2024**, tách thành epic riêng |
| `DRIVER_TODAY`, `POD_ENTRY`, `DELIVERY_LIST`; `COMPLETE_DELIVERY`; ADR-007 | #100 — Giao hàng và bằng chứng | Mất mạng tới 8 giờ |
| `TEMP_POLICY`, `LOGGER_IMPORT`, `ALARM_QUEUE`, `DEVIATION_CASE`, `HACCP_REVIEW`; `IMPORT_LOGGER`, `CLOSE_DEVIATION`, `REVIEW_HACCP`; ADR-004, 006 | #110 — Nhiệt độ ba dải và HACCP | **Ba dải nhiệt** |
| `TRACE_SEARCH`, `RECALL_LIST`, `RECALL_CASE`; `SEARCH_TRACE`, `OPEN_RECALL`, `CLOSE_RECALL` | #127 — Truy xuất và thu hồi | Truy xuất hai chiều, đối đủ số lượng |
| `SKU_MASTER`, `CONTRACT_MASTER`, `USER_ROLE`, `AUDIT_SEARCH`; EV11 | #135 — Master, người dùng và nhật ký | Dữ liệu nền của quy tắc hạn dùng |
| `WMS_SYSTEM_DESIGN` mục sự kiện EV1, EV2, EV4 | #143 — Kết nối ngoài |  |
| `WMS_SYSTEM_DESIGN` mục 7, 9 và bảng yêu cầu N1–N5 | #148 — Kiểm thử toàn hệ thống và chuyển đổi | Có kịch bản riêng cho giờ lái |
| `wireframe/README` mục 3 (27 màn hình chưa đặc tả); PREMISE P-04…P-28 | #155 — Viết spec còn thiếu và làm rõ câu hỏi | Viết spec và hỏi khách, chưa code |
