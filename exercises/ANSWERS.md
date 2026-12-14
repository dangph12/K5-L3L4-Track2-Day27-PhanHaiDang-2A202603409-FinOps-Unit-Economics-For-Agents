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

1. 
2. 
3. 
4. 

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
