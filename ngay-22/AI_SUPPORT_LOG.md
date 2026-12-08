# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ: Claude (Anthropic), có tìm kiếm web và đọc trực tiếp tài liệu gốc.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Chọn ngành, tìm case | Gợi ý ngành Mobility vì có báo cáo chính thức (NTSB, NHTSA); tìm 3 sự kiện khác nhau: Uber ATG Tempe 2018, Cruise San Francisco 2023, Tesla Autopilot EA22-002 | Đồng ý chọn ngành Mobility và 3 case | Kiểm 3 case là 3 sự kiện khác nhau, cùng ngành, mỗi case có nguồn gốc từ cơ quan điều tra hoặc hồ sơ nộp cho cơ quan quản lý |
| Trích số liệu từ nguồn gốc | Đọc trang điều tra NTSB, báo cáo HAR-19/03, thông cáo NHTSA, recall report 23E-086, ODI resume EA22002 và trích các con số | Mở lại từng đường dẫn ở mục 6 của mỗi case, dò từng con số | Số **1,2 giây** và **37 vụ** không có trên trang tóm tắt NTSB nên đối chiếu lại trong báo cáo đầy đủ HAR-19/03 (tr. 1, 13, 19) và ghi số trang. Số **10–100 triệu dặm** không có trong recall report, chỉ có trên bài FOX Business dẫn lời Cruise, nên ghi rõ là ước tính Cruise tự công bố |
| Soạn nháp Snapshot, Brief Case, Harm Map | Viết nháp theo khung 7 mục và 11 trường, tách đã xác nhận, nhận định, chưa có bằng chứng | Đọc lại, sửa câu chữ, quyết định giữ hay bỏ từng nhận định | Trường 7–10 chỉ chấm khi có số trong nguồn; các trường không có mẫu số ghi "Chưa đủ dữ liệu để đánh giá". Layer Model ở cả 3 case ghi là giả thuyết |
| Bảng tổng hợp của bàn | Điền dòng ngành Mobility ở phần A và nháp phần B từ 3 case của tôi | Bổ sung số bàn, ngành và case của các thành viên khác, sửa phần B theo kết luận chung của bàn | Kiểm mỗi kết luận phần B có case dẫn chứng cụ thể |
