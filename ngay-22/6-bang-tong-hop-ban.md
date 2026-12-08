# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: <!-- Điền số bàn -->
- Thành viên và ngành: Nguyễn Ánh Dương — Mobility / autonomous driving; <!-- Điền: Họ tên — ngành của các thành viên khác -->

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Mobility / autonomous driving (Nguyễn Ánh Dương) | Cao: AI trực tiếp điều khiển xe, hậu quả là tính mạng, không đảo ngược; người đi đường không biết và không phản đối được | Injury (cả 3 case: Uber ATG, Cruise, Tesla Autopilot) | Safety system (có căn cứ ở cả 3 case); UX và giám sát người lái (có căn cứ ở Uber, Tesla); Model chỉ là giả thuyết | Nhiều tầng: duyệt an toàn trước khi chạy đường công cộng; giám sát người lái liên tục (L2) hoặc điều phối từ xa nhận ca ngoại lệ, xe mặc định dừng an toàn; phanh khẩn cấp tự động không được tắt; đội an toàn review log và báo cáo đầy đủ sau sự cố |
| <!-- Điền: ngành (người mang) --> | <!-- Điền: Snapshot dòng 2 --> | <!-- Điền: harm lens trong case đã làm --> | <!-- Điền: Harm Map trường 4, ghi rõ nếu là giả thuyết --> | <!-- Điền: Snapshot dòng 4 --> |
| <!-- Điền --> | <!-- Điền --> | <!-- Điền --> | <!-- Điền --> | <!-- Điền --> |

## B · Bốn câu hỏi

> Phần dưới là kết luận rút từ ngành Mobility của tôi, dùng để mang vào thảo luận. Sau khi bàn chốt, cập nhật bằng kết luận chung và thêm case của các thành viên khác.

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Mobility thuộc nhóm high stakes cao nhất: AI **ra quyết định và hành động** chứ không chỉ gợi ý, lỗi gây thương vong ngay và không sửa lại được, người chịu hại thường là người không dùng sản phẩm. <!-- So sánh với ngành của các thành viên khác sau khi thảo luận --> | Uber ATG Tempe 2018, 1 người đi bộ tử vong (Dương — Mobility); Tesla Autopilot EA22-002, 13 vụ tử vong (Dương — Mobility) |
| Harm nào hay lặp lại? | Injury lặp lại ở cả 3 case Mobility; nạn nhân trực tiếp ở 2/3 case là người đi bộ, tức người không dùng sản phẩm | Uber ATG Tempe 2018; Cruise San Francisco 2023; Tesla Autopilot EA22-002 (Dương — Mobility) |
| Layer nào hay bắt đầu lỗi? | Safety system (có căn cứ ở 3/3 case: tắt phanh khẩn cấp, quy tắc sau va chạm sai, giám sát người lái yếu), tiếp theo là UX và tương tác người–máy (2/3). Lớp Model chỉ là giả thuyết ở cả 3 case, vì nguồn không công bố kiến trúc | Uber ATG Tempe 2018 (Safety system, UX); Cruise San Francisco 2023 (Safety system); Tesla Autopilot EA22-002 (UX, Safety system) (Dương — Mobility) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | Mobility cần guardrail **tự động** chặt nhất, vì con người không kịp phản ứng trong 1–2 giây: không được dựa vào một người giám sát duy nhất. Cả 3 case cho thấy "con người trong vòng lặp" thất bại khi chỉ có trên giấy (người vận hành nhìn điện thoại, xe không có tài xế, người lái phó mặc) | Uber ATG Tempe 2018, hệ thống chỉ nhận ra khẩn cấp 1,2 giây trước va chạm (Dương — Mobility); Cruise San Francisco 2023, không có người để dừng xe (Dương — Mobility) |
