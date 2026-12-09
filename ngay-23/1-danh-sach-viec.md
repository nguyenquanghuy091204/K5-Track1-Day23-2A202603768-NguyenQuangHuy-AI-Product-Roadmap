# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Gợi ý trích xuất 8 trường đặt vé và soạn câu trả lời mẫu (triển khai `app-v2` ở Mức 0) cho nhân viên tổng đài Nhà xe Đồng Hành | Giảm 40% thời gian đọc tin và nhập tay đơn đặt vé, giúp phản hồi khách trong ≤ 2 phút | Ta tin rằng việc chạy trợ lý app-v2 gợi ý 8 trường cấu trúc và câu reply tối đa 2 câu cho nhân viên tổng đài duyệt sẽ rút ngắn thời gian xử lý mỗi tin nhắn Zalo và giảm lỗi nhập nhầm lịch chạy | Thời gian xử lý tin giảm ≥ 40% (phản hồi khách ≤ 2 phút), `all_fields_ok` ≥ 90%, tỷ lệ tổng đài phải sửa < 15%, `critical` = 0 trên ≥ 500 hội thoại thật, trước ngày 60 |
| 2 | Mở rộng bộ đề chuẩn từ 26 ca (Day 21) lên ≥ 200 ca Zalo thật đã ẩn danh (việc chìm) cho đội sản phẩm và vận hành tổng đài | Đủ bộ đề chuẩn đại diện cho ngôn ngữ Zalo thực tế để đo tin cậy trước khi nâng mức tự động | Ta tin rằng việc gán nhãn bổ sung ít nhất 174 ca hội thoại Zalo thực tế phủ đủ 6 nhóm tình huống cho đội sản phẩm sẽ giúp phát hiện sớm các lỗi ca biên trước khi bật AI tự trả lời | Đủ ≥ 200 ca có ground truth, độ khớp giữa 2 người chấm ≥ 90%, độ khớp Judge ≥ 85%, trước ngày 30 |
| 3 | Phân loại rủi ro AI và thiết lập tuân thủ dữ liệu cá nhân theo Luật AI (việc chìm theo NV0 dòng 5) cho hành khách và bộ phận vận hành | Đảm bảo minh bạch tương tác AI từ Mức 0, hoàn tất phân loại rủi ro trước Mức 2 và không rò rỉ SĐT/tên khách vào nhật ký | Ta tin rằng việc hoàn tất hồ sơ phân loại rủi ro, gắn nhãn báo khách đang chat với AI và ẩn danh dữ liệu cá nhân trong log cho hành khách và vận hành sẽ ngăn sự cố pháp lý và bảo vệ niềm tin khách hàng | 100% hội thoại có thông báo tương tác AI, 0 sự cố lộ SĐT/họ tên trong log thử nghiệm, hoàn tất phân loại rủi ro trước ngày 45 |
| 4 | Tự động trả lời câu hỏi lịch chạy (`hoi_lich`) và tuyến ngoài phạm vi (`ngoai_pham_vi`) cho hành khách hỏi thông tin qua Zalo | Giảm tải nhóm câu hỏi lặp lại cho tổng đài và trả lời đúng 8 khung giờ chạy trong ≤ 1 phút | Ta tin rằng cho AI tự động gửi phản hồi cho nhóm tin nhắn hỏi lịch chạy và tuyến ngoài phạm vi cho hành khách sẽ giải phóng ít nhất 30% lượng tin tổng đài phải trả lời tay mà không tăng sai sót | AI tự xử lý ≥ 30% tổng tin nhắn Zalo, đúng lịch chạy ≥ 98%, `critical` = 0 trên ≥ 500 hội thoại, trước ngày 90 |
| 5 | Kết nối kho ghế thời gian thực để AI tự tạo phiếu giữ chỗ tạm thời cho đơn đặt vé đủ 5 trường bắt buộc cho hành khách trên 4 tuyến cố định | Rút ngắn thời gian chờ giữ ghế giờ cao điểm và nâng sản phẩm lên Mức 2 để đạt biên lợi nhuận mục tiêu | Ta tin rằng tích hợp API kho ghế thời gian thực để AI tự tạo phiếu giữ chỗ tạm cho hành khách đặt vé đủ 5 trường hợp lệ sẽ giảm bỏ đơn giờ cao điểm và tăng tỷ lệ đặt vé thành công | Tỷ lệ đơn đủ 5 trường được giữ chỗ tạm tự động ≥ 60%, sai chuyến hoặc đặt vượt ghế trống = 0 trên ≥ 1.000 lượt, trước ngày 180 |
| 6 | Tóm tắt nhật ký hội thoại tổng đài Zalo cuối ngày cho quản lý ca trực Nhà xe Đồng Hành | Giúp quản lý nắm nhanh số đơn theo tuyến và các ca khiếu nại cuối ca thay vì đọc thủ công từng hội thoại | Ta tin rằng cung cấp bản tóm tắt hội thoại Zalo cuối ngày cho quản lý ca trực sẽ tiết kiệm ít nhất 30 phút tổng hợp báo cáo mỗi ngày | Thời gian lập báo cáo cuối ca < 5 phút/ngày, mức hài lòng của quản lý ca ≥ 4/5 sau 30 ngày dùng thử, trước ngày 90 |
| 7 | Tự động xử lý yêu cầu đổi/hủy vé (`doi_huy`) kèm tính phí hoàn tiền cho hành khách đã mua vé | Giảm thời gian chờ xử lý đổi/hủy vé vào cuối tuần và dịp lễ mà vẫn tuân thủ đúng chính sách hoàn tiền | Ta tin rằng tự động hóa luồng đổi/hủy vé và tính phí hoàn tiền cho hành khách sẽ giảm ít nhất 50% thời gian chờ xử lý yêu cầu đổi/hủy | Tỷ lệ tính đúng phí đổi/hủy ≥ 99%, sai sót hoàn tiền = 0 trên ≥ 1.000 ca bộ đề, kiểm chứng trước ngày 270 |
| 8 | Trợ lý hỏi đáp mọi thông tin du lịch, ăn uống chung tại Đà Nẵng và Sa Pa cho hành khách mua vé du lịch | Tăng tương tác trên kênh Zalo OA ngoài thời điểm đặt vé và thúc đẩy đặt vé lượt về | Ta tin rằng mở rộng trợ lý sang gợi ý điểm ăn chơi chung tại Đà Nẵng và Sa Pa cho hành khách sẽ giúp tăng tỷ lệ khách quay lại đặt vé lượt về | Tỷ lệ khách đặt vé lượt về tăng ≥ 5%, thời gian phản hồi đặt vé không tăng > 10%, trước ngày 180 |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 4 | 1 | 1 | 0,8 | 0,6 | 0,2 | 15,30 | 1 | Tự làm | Công sức thấp (1) và Tự tin 1 nhờ kết quả chạy `app-v2` đạt 24/24 ca (100%) ở Day 21; gắn lịch chạy và 8 trường riêng của Nhà xe Đồng Hành (rủi ro bị nuốt 0,2) nên ưu tiên làm trước ở tầng Bây giờ |
| 2 | 5 | 4 | 0,8 | 2 | 0,7 | 0,6 | 0,1 | 6,27 | 2 | Tự làm | Bộ đề Day 21 mới có 26 ca (Sẵn sàng đánh giá 0,6); cần mở rộng lên ≥ 200 ca Zalo thật để đủ cổng lên Mức 1; dữ liệu riêng của nhà xe nên rủi ro bị nuốt rất thấp (0,1) |
| 3 | 5 | 4 | 0,8 | 2 | 0,7 | 0,3 | 0,1 | 5,70 | 3 | Tự làm | Hạn cứng tuân thủ theo Luật AI (báo tương tác AI từ Mức 0 theo Điều 11, phân loại rủi ro trước Mức 2 theo Điều 9) và bảo vệ SĐT/tên khách; sẵn sàng đánh giá 0,3 khớp NV0 dòng 5 chưa có bộ kiểm tuân thủ, rủi ro bị nuốt 0,1 nên làm ngay ở tầng Bây giờ |
| 4 | 4 | 4 | 0,8 | 2 | 0,8 | 0,6 | 0,3 | 4,62 | 4 | Tự làm | Dữ liệu 4 tuyến 8 khung giờ cố định sẵn sàng cao (0,8), giúp chuyển từ Mức 0 lên Mức 1 để giảm tải tổng đài sau khi xong bộ đề ≥ 200 ca |
| 5 | 5 | 5 | 0,5 | 4 | 0,4 | 0,3 | 0,1 | 2,00 | 6 | Tự làm | Tác động cao nhất (5) và rủi ro bị nuốt rất thấp (0,1) do gắn kho ghế riêng, là điều kiện lên Mức 2 đạt biên ≥ 60%; điểm hiện thấp vì công sức lớn (4) và chưa có API/bộ đề (0,4/0,3) nên xếp vào tầng Tiếp theo |
| 6 | 3 | 2 | 0,8 | 1 | 0,7 | 0,3 | 0,8 | 2,16 | 5 | Mua | Rủi ro bị nuốt rất cao (0,8) vì tóm tắt hội thoại là tính năng chung mà mô hình nền hoặc phần mềm Zalo OA đã tích hợp sẵn; chọn Mua/dùng sẵn để tập trung nguồn lực cho luồng đặt vé |
| 7 | 3 | 4 | 0,5 | 4 | 0,3 | 0,2 | 0,2 | 0,84 | 7 | Chờ | Sẵn sàng dữ liệu (0,3) và đánh giá (0,2) còn thấp, cần Mức 2 giữ chỗ ổn định và tích hợp đối soát hoàn tiền trước; xem lại vào ngày 180 |
| 8 | 2 | 1 | 0,5 | 2 | 0,5 | 0,2 | 0,9 | 0,19 | 8 | Không làm | Tác động thấp (1) và rủi ro bị nuốt cực cao (0,9) do các mô hình nền miễn phí đã trả lời du lịch chung rất tốt, không tạo lợi thế bán vé cho nhà xe |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc #1 (gợi ý trích xuất 8 trường và soạn câu trả lời bằng `app-v2`) đứng hạng 1 (15,30 điểm) nhờ điểm cơ bản rất cao (20,00) từ Độ phủ tối đa (5), Công sức thấp nhất (1) và Tự tin đạt 1 có bằng chứng chạy thực tế 24/24 ca ở Day 21, đồng thời có Rủi ro bị nuốt thấp (0,2) vì gắn lịch chạy và đặc tả 8 trường riêng của Nhà xe Đồng Hành.
