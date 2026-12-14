# Bài làm Ngày 27 · FinOps

Họ tên: Phan Hải Đăng
Mã sinh viên: 2A202603409

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. **So sánh cấu hình B (Haiku) và A (Sonnet):**
   - **Per call:** B tốn `$0.0005/call`, A tốn `$0.0100/call`, tức là B rẻ hơn A **20 lần** per call.
   - **Per resolved ticket:** B tốn `$0.6486/resolved ticket` (`$45.40 / 70`), A tốn `$0.1652/resolved ticket` (`$15.20 / 92`), tức là B đắt hơn A **3.93 lần** per resolved ticket.
   - **Term chiếm phần lớn cost của B:** **Human escalation cost** chiếm `$45.00 / $45.40` (**99.12%** tổng chi phí của B; trong khi model calls chỉ tốn `$0.20` và tool cost tốn `$0.20`).
2. **Mức chi phí escalation hoà vốn giữa A và B:**
   - Giải phương trình `(3.20 + 8h) / 92 = (0.40 + 30h) / 70`, ta có `224 + 560h = 36.8 + 2760h`, suy ra `2200h = 187.2`, nên **`h ≈ $0.0851 / ticket`** (~8.5 cent/ticket, lúc đó cả A và B đều tốn `$0.0422/resolved ticket`).
3. **Vì sao đo theo "requests served" hay "per token" dễ đánh lừa đội vận hành:**
   - Các chỉ số này chỉ phản ánh chi phí kỹ thuật của từng lượt gọi lẻ, bỏ qua **kết quả kinh doanh (ticket có được giải quyết hay không)** và các **chi phí ẩn ngoài model** (số vòng lặp/retry, chi phí tool, và đặc biệt là chi phí escalate sang con người). Tối ưu model rẻ hơn per token có thể làm giảm tỷ lệ tự giải quyết, dẫn đến tổng chi phí trên mỗi đơn vị giá trị thực tế tăng mạnh.

## Bài 2 · Visibility & attribution

1. **Tenant tốn nhất và ảnh hưởng của `(untagged)`:**
   - Theo report prod (tổng `$0.3237`), tenant tốn nhất là **`acme`** với `$0.1320` (**40.8%**), tiếp theo là **`lawfirm`** với `$0.1160` (**35.8%**) và **`startup_x`** với `$0.0488` (**15.1%**).
   - Nhóm **`(untagged)`** chiếm `$0.0270` (**8.3%**, từ `req-012` thiếu cả tag `tenant` và `team_id`). Vì khoảng cách giữa `acme` và `lawfirm` chỉ là `$0.0160` (nhỏ hơn `$0.0270`), nếu phần `(untagged)` thực chất thuộc về `lawfirm` thì `lawfirm` sẽ lên `$0.1430` và vượt `acme`. Vì vậy `(untagged)` làm kết luận "ai tốn nhất" chưa đủ độ tin cậy. (Ngoài ra, tỉ lệ spend prod thiếu tag bắt buộc `user_id`/`feature`/`model` là **5.8%**.)
2. **Luật ở gateway để đưa `untagged_share` về 0 mà không chặn nhầm request hợp lệ:**
   - **Tự động suy ra (auto-enrich) tag từ API key / JWT token** tại gateway (ví dụ: map mỗi virtual key sang `tenant`, `team_id`, `env`, `user_id` mặc định) thay vì tin vào client tự gửi tay.
   - Áp dụng **lộ trình 2 giai đoạn**: đầu tiên chạy chế độ *warn-only* (cảnh báo và ghi log các request thiếu `feature`/`user_id` trong 1-2 tuần để các team cập nhật SDK), sau đó mới bật **reject (HTTP 400)** đối với request prod thiếu tag bắt buộc nhưng vẫn cho phép fallback ở môi trường dev/staging.
3. **Bắt đầu bằng showback hay chargeback và rủi ro:**
   - Nên bắt đầu bằng **showback** (minh bạch chi phí cho từng team/tenant xem nhưng chưa trừ ngân sách thật) để kiểm chứng độ chính xác của hệ thống tag, dọn sạch phần `(untagged)` và thống nhất cách tính chi phí dùng chung trước khi tính tiền thật.
   - **Rủi ro của showback:** Vì chưa đụng trực tiếp vào ngân sách (P&L) của các team, họ có thể **thiếu động lực tối ưu** và bỏ qua báo cáo chi phí nếu không có cơ chế review định kỳ cùng lãnh đạo.

## Bài 3 · Routing & cascade theo Pareto

1. **Ngưỡng được chọn với gate 90% (khi `human_cost_usd=0`):**
   - Ngưỡng được chọn là **`0.6`** (tỉ lệ escalate `17.4%`, resolution rate `90.5%`, cost `$0.00199/resolved`).
   - So với baseline gọi thẳng Sonnet (`98.3%` resolution, `$0.00819/resolved`), ngưỡng `0.6` tiết kiệm được **75.6%** cost per resolved ticket.
2. **Khi chạy lại với `human_cost_usd=1.5`:**
   - Ngưỡng tối ưu trong danh sách quét nhảy từ `0.6` lên **`1.0`** (`$0.03454/resolved`, resolution `98.3%`), trong khi ngưỡng `0.6` vọt lên `$0.15945/resolved`. Thực tế gọi thẳng Sonnet (`$0.03413/resolved`) lúc này còn rẻ hơn cả cascade.
   - **Lý do:** Chi phí cho mỗi ticket thất bại (`$1.50`) lớn hơn chi phí gọi Sonnet (~`$0.008`) gần 200 lần. Chỉ cần để lọt thêm vài phần trăm ticket sai ở ngưỡng thấp (từ `98.3%` xuống `90.5%`), chi phí escalate sang người tăng vọt và áp đảo hoàn toàn khoản tiền tiết kiệm được nhờ dùng Haiku.
3. **Ngưỡng nào cascade đắt hơn gọi thẳng Sonnet:**
   - Với `human_cost_usd=0`, cascade đắt hơn gọi thẳng Sonnet ở ngưỡng **`1.0`** (`$0.00859/resolved` so với `$0.00819/resolved`).
   - **Giải thích:** Ở ngưỡng `1.0`, 100% ticket đều bị escalate lên Sonnet. Vì cơ chế cascade **trả cả hai lần call** (luôn tốn tiền gọi Haiku trước rồi mới gọi thêm Sonnet), tổng chi phí bằng `cost(Haiku) + cost(Sonnet)`, luôn đắt hơn gọi thẳng Sonnet trong khi resolution rate không đổi (`98.3%`).
4. **Cần kiểm thêm gì trước khi đưa ngưỡng vào production:**
   - **Calibration của confidence trên traffic thật:** Kiểm tra xem điểm tự tin của Haiku có bị "tự tin sai" (overconfident) trên dữ liệu thực tế khác phân phối giả lập hay không.
   - **Độ trễ (p95 latency và TTFT):** Các ticket bị escalate phải chờ nối tiếp 2 lần gọi model nên dễ vượt SLA độ trễ.
   - **Chất lượng theo từng phân khúc (slice):** Đảm bảo không có nhóm ticket quan trọng/nhạy cảm nào bị tụt chất lượng sâu dù mức trung bình chung vẫn đạt 90%.
   - **Shadow mode / Canary rollout:** Chạy thử trên một phần nhỏ traffic thật và theo dõi drift trước khi bật toàn bộ.

## Bài 4 · Prompt caching

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 6 · Log sampling

1. 
2. 
3. 
4. 

## Bài 7 · Cut-validation gate

1. 
2. 
3. 
4.
