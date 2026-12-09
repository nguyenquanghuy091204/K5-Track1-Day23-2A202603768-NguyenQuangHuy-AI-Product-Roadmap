# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Chạy `app-v2` phân loại 4 ý định, trích xuất 8 trường đặt vé theo 4 tuyến 8 khung giờ và soạn sẵn câu `reply` tối đa 2 câu | Đọc tin nhắn gốc, đối chiếu 8 trường trích xuất, sửa câu trả lời nếu cần, tự bấm gửi mọi tin và tự lập đơn đặt vé | Không cần: điểm xuất phát | Dữ liệu: bảng 4 tuyến 8 khung giờ cố định và bộ đề 26 ca Day 21; Hạ tầng: kết nối Zalo OA ở chế độ gợi ý và lưu log ẩn danh; Tuân thủ: thông báo khách đang tương tác với AI từ Mức 0 (Luật AI Điều 11) và ẩn danh SĐT/họ tên khách; Con người: 100% nhân viên tổng đài đọc, sửa và duyệt gửi | 100% | Nhân viên tổng đài trực ca |
| Mức 1 · Hỗ trợ có duyệt | Tự động gửi phản hồi cho nhóm tin `hoi_lich` và `ngoai_pham_vi`; với `dat_ve` và `doi_huy` vẫn chỉ gợi ý 8 trường và soạn nháp `reply` | Duyệt mẫu ngẫu nhiên 20% nhóm tự gửi, duyệt 100% mọi ca `dat_ve`, `doi_huy` và mọi ca AI gắn cờ không chắc chắn | `all_fields_ok` ≥ 90% (vượt Quality bar ≥ 85% của `ngay-21/3-rubric.md`), `judge_score` ≥ 1,50/2,00, tỷ lệ tổng đài phải sửa < 15% và 0 lỗi nghiêm trọng (`critical` = 0) trên ≥ 500 hội thoại (chứng minh lỗi thật < 0,6% theo Quy tắc ba 3/500); Trưởng nhóm sản phẩm và Quản lý tổng đài xác nhận | Dữ liệu: mở rộng bộ đề chuẩn từ 26 ca lên ≥ 200 ca Zalo thật có 2 người chấm khớp ≥ 90%; Hạ tầng: hàng chờ duyệt, bộ lọc regex chặn từ khóa cấm (`đã đặt`, `đã giữ chỗ`, `thành công`) và nút dừng khẩn cấp; Tuân thủ: hoàn tất hồ sơ phân loại rủi ro AI (Điều 9) và cơ chế đồng ý xử lý dữ liệu; Con người: phân công lịch duyệt mẫu và cài 5% ca bẫy sai để chống thiên lệch tự động | 35% | Nhân viên tổng đài và Tổ trưởng ca |
| Mức 2 · Tự động một phần | Tự xử lý `hoi_lich`, `ngoai_pham_vi` và tự tạo phiếu giữ chỗ tạm thời cho đơn `dat_ve` đủ 5 trường khớp lịch chạy; tự động chuyển tổng đài khi thiếu thông tin, mơ hồ hoặc `doi_huy` | Xử lý các ca AI chuyển lên (thiếu trường, `doi_huy`, khiếu nại) và kiểm tra ngẫu nhiên 5% các phiếu giữ chỗ AI tạo | `all_fields_ok` ≥ 97% trên ≥ 500 ca bộ đề chuẩn (độ tin cậy > 95%), `judge_score` ≥ 1,80/2,00, 0 lỗi nghiêm trọng (`critical` = 0) và 0 ca sai chuyến hoặc đặt vượt ghế trống trên ≥ 1.000 lượt (chứng minh lỗi thật < 0,3% theo Quy tắc ba 3/1.000); Trưởng nhóm sản phẩm và Giám đốc vận hành nhà xe xác nhận | Dữ liệu: bộ đề chuẩn ≥ 500 ca (bổ sung nhóm ca trùng ghế/cao điểm) và API đồng bộ kho ghế thời gian thực; Hạ tầng: luồng chuyển tiếp sang tổng đài kèm ngữ cảnh và đường lùi về Mức 1 trong < 15 phút; Tuân thủ: kiểm toán định kỳ phân loại rủi ro và lưu vết đầy đủ phiếu giữ chỗ; Con người: bố trí nhân sự trực xử lý ca chuyển lên và kiểm mẫu 5% hằng ngày | 12% | Tổ trưởng ca trực và Nhân viên tổng đài |
| Mức 3 · Tự động có giám sát | Xử lý trọn luồng đặt vé đơn giản trên 4 tuyến cố định gồm giữ ghế và gửi mã thanh toán QR; mọi ca đổi/hủy có hoàn tiền hoặc ngoại lệ vẫn chuyển người | Theo dõi bảng chỉ số thời gian thực, xử lý các ca ngoại lệ, khiếu nại và thực hiện kiểm tra mẫu định kỳ | `all_fields_ok` ≥ 98% trên ≥ 500 ca kiểm thử mới, tỷ lệ khiếu nại < 0,5% so với nhóm đối chứng không dùng AI, 0 lỗi nghiêm trọng (`critical` = 0) và 0 ca đặt sai chuyến trên ≥ 3.000 lượt (chứng minh lỗi thật < 0,1% theo Quy tắc ba 3/3.000); Ban giám đốc Nhà xe Đồng Hành và Trưởng nhóm sản phẩm xác nhận | Dữ liệu: bộ đề hồi quy ≥ 500 ca cập nhật hằng quý theo lịch chạy mùa lễ; Hạ tầng: tích hợp thanh toán QR, bảng giám sát thời gian thực và cảnh báo tự động khi khiếu nại > 1%; Tuân thủ: quy trình bồi hoàn rõ ràng khi AI sai và báo cáo tuân thủ định kỳ; Con người: trưởng ca giám sát dashboard, giữ quyền tắt tự động ngay lập tức và luân phiên duyệt tay để giữ kỹ năng | 5% | Trưởng ca trực tổng đài |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 120
- Chi phí hạ tầng, công cụ khác mỗi việc: 250
- Số phút mỗi lần duyệt: 2
- Chi phí một giờ của người duyệt: 54.000
- Doanh thu hoặc giá trị mỗi việc: 2.400
- Nguồn các số trên: Ước lượng của cá nhân cho Nhà xe Đồng Hành (chưa có file CS9): mô hình 120 đ/lượt (~1.000 token tiếng Việt cho `app-v2` và kiểm tra regex/Judge); hạ tầng 250 đ/lượt (gói Zalo OA, cloud webhook tính theo lượt, lưu log ẩn danh và đồng bộ kho ghế ước tính ở quy mô vận hành ~15.000 lượt/tháng); 2 phút mỗi lần duyệt × 54.000 đ/giờ (lương tổng đài viên ~9,5 triệu/tháng ÷ 176 giờ) = 1.800 đ/lần duyệt; giá trị mỗi lượt hội thoại 2.400 đ (giá vé bình quân 300.000 đ × tỷ lệ chốt đơn 40% × 2% phân bổ chi phí vận hành tổng đài).

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 2.170 | 10% |
| Mức 1 | 35% | 1.000 | 58% |
| Mức 2 | 12% | 586 | 76% |
| Mức 3 | 5% | 460 | 81% |

- Kết luận từ bảng C: Biên lợi nhuận chỉ đạt mục tiêu ≥ 60% từ Mức 2 (biên 76%, chi phí 586 đ/việc) và tăng lên 81% ở Mức 3 (460 đ/việc); Mức 0 (biên 10%, 2.170 đ/việc) và Mức 1 (biên 58%, 1.000 đ/việc) đều dưới ngưỡng 60% nên phải giữ giai đoạn Mức 0–1 ngắn, quy mô thử nhỏ và lấy Mức 2 làm đích kinh tế chính.
