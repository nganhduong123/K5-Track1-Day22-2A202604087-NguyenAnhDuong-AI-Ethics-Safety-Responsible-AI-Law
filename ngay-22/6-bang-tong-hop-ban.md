# 6 · Bảng tổng hợp ngắn của cả bàn

> Điền theo [Bài tập 2](../docs/06-table-pattern.md). Cả bàn chốt chung hai phần: **A** tổng hợp theo ngành, **B** kết luận bốn câu hỏi rút ra từ phần A. **Mỗi người** chép cả hai phần vào file này trong repo của mình.

- Bàn số: <!-- Điền số bàn -->
- Thành viên và ngành: Nguyễn Ánh Dương — Mobility / autonomous driving; Vương Thu Thảo — HR / tuyển dụng

## A · Tổng hợp theo ngành

Mỗi ngành trong bàn một dòng; hai người cùng ngành thì gộp chung một dòng. Thêm hoặc xóa dòng cho vừa số ngành.

| Ngành | Mức độ high stakes | Harm hay lặp lại | Layer hay bắt đầu lỗi | Human in the loop hoặc guardrail |
|---|---|---|---|---|
| Mobility / autonomous driving (Nguyễn Ánh Dương) | Cao: AI trực tiếp điều khiển xe, hậu quả là tính mạng, không đảo ngược; người đi đường không biết và không phản đối được | Injury (cả 3 case: Uber ATG, Cruise, Tesla Autopilot) | Safety system (có căn cứ ở cả 3 case); UX và giám sát người lái (có căn cứ ở Uber, Tesla); Model chỉ là giả thuyết | Nhiều tầng: duyệt an toàn trước khi chạy đường công cộng; giám sát người lái liên tục (L2) hoặc điều phối từ xa nhận ca ngoại lệ, xe mặc định dừng an toàn; phanh khẩn cấp tự động không được tắt; đội an toàn review log và báo cáo đầy đủ sau sự cố |
| HR / tuyển dụng (Vương Thu Thảo) | Cao: AI thường quyết định ai được vào vòng phỏng vấn chứ không chỉ gợi ý, ảnh hưởng trực tiếp tới cơ hội việc làm và thu nhập; ứng viên thường không biết hồ sơ do AI chấm nên khó khiếu nại | Opportunity loss · Dignity loss (cả 2 case: Amazon lọc CV, iTutorGroup) | Giả thuyết: Model và dữ liệu huấn luyện (Amazon, dữ liệu CV phần lớn là nam); giả thuyết: quy tắc nghiệp vụ cài sẵn hoặc model (iTutorGroup, tiêu chí tuổi được đặt trước) | Cao: recruiter đọc lại mọi hồ sơ bị AI loại trước khi gửi thư từ chối, có quyền gạt kết quả AI và phải ghi lý do; review trước quyết định cuối; tỷ lệ gạt gần 0% là dấu hiệu duyệt cho có |

## B · Bốn câu hỏi

| Câu hỏi | Kết luận của bàn | Case dẫn chứng |
|---|---|---|
| Ngành nào high stakes hơn? | Cả hai ngành đều Cao, nhưng **Mobility high stakes hơn**: AI trực tiếp hành động, lỗi gây thương vong ngay và không đảo ngược được. HR ảnh hưởng tới cơ hội việc làm và thu nhập, nghiêm trọng nhưng còn có thể khiếu nại, kiện và sửa lại (iTutorGroup đã phải trả 365.000 USD và đổi quy trình) | Uber ATG Tempe 2018, 1 người đi bộ tử vong (Dương — Mobility); Tesla Autopilot EA22-002, 13 vụ tử vong (Dương — Mobility); iTutorGroup, hơn 200 ứng viên bị loại theo tuổi (Thảo — HR) |
| Harm nào hay lặp lại? | Mỗi ngành có một harm lặp lại riêng: Mobility là **injury** (3/3 case), HR là **opportunity loss** và **dignity loss** (2/2 case). Điểm chung giữa hai ngành: người chịu hại chính là người **không dùng** sản phẩm (người đi bộ; ứng viên) và thường không biết AI đang quyết định về mình | Uber ATG Tempe 2018; Cruise San Francisco 2023 (Dương — Mobility); Amazon lọc CV; iTutorGroup (Thảo — HR) |
| Layer nào hay bắt đầu lỗi? | Mobility: **Safety system** có căn cứ ở 3/3 case. HR: **Model, dữ liệu huấn luyện và quy tắc nghiệp vụ**, nhưng cả 2 case đều chỉ là **giả thuyết** vì nguồn không công bố hệ thống. Lớp Model là giả thuyết ở cả 5 case, nên bàn chưa đủ căn cứ để nói "lỗi do model"; lớp có căn cứ nhiều nhất là Safety system (các cơ chế chặn, dừng, giám sát) | Cruise San Francisco 2023, lỗi ở Collision Detection Subsystem (Dương — Mobility); Amazon lọc CV, layer giả thuyết (Thảo — HR) |
| Ngành nào cần human-in-the-loop hoặc guardrail chặt hơn? | **Mobility cần guardrail tự động chặt hơn** vì con người không kịp phản ứng trong 1–2 giây, nên không thể chỉ dựa vào người giám sát. **HR cần human-in-the-loop chặt hơn** vì quyết định không gấp: recruiter có thời gian đọc lại mọi hồ sơ bị loại trước khi từ chối. Cả hai ngành cho thấy duyệt cho có (người vận hành nhìn điện thoại; hồ sơ bị loại trước khi người xem) là điểm thất bại chung | Uber ATG Tempe 2018, hệ thống chỉ nhận ra khẩn cấp 1,2 giây trước va chạm (Dương — Mobility); iTutorGroup, ứng viên lớn tuổi bị loại trước khi có người xem (Thảo — HR) |
