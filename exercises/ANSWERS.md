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

1. **Hit rate hoà vốn (Sonnet 5.5) và khi nào dùng TTL 1 giờ:**
   - **TTL 5 phút:** `20.8%` (`0.25 / 1.20`).
   - **TTL 1 giờ:** `51.3%` (`1.00 / 1.95`).
   - **Khi nào nên trả thêm cho TTL 1 giờ:** Khi khoảng cách giữa các request dùng chung prefix thường dài hơn 5 phút nhưng dưới 1 giờ (ví dụ traffic thưa, phiên làm việc kéo dài của người dùng, hoặc agent chạy định kỳ cách nhau 10-45 phút). Khi đó TTL 5 phút liên tục bị hết hạn (miss), còn TTL 1 giờ giữ được cache nóng với hit rate vượt xa mức hoà vốn 51.3%.
2. **Vì sao layout "order ID lên đầu" làm hit rate gần về 0 mà vẫn tốn write premium:**
   - Prefix cache chỉ tái sử dụng được phần token **khớp chính xác từ đầu prompt**. Khi đặt `order_id` (thay đổi theo từng đơn) lên đầu, ngay đoạn đầu đã khác nhau nên toàn bộ 8,000 token ổn định phía sau (`system`, `policy`, `tools`) đều không thể khớp (`shared_prefix_tokens = 0`; trong 10 request mô phỏng chỉ đạt `2 hit / 8 miss` so với `9 hit / 1 miss` khi đặt prefix ổn định lên trước).
   - Vì cache breakpoint vẫn bật, mỗi lần miss hệ thống vẫn ghi lại toàn bộ prefix vào cache và thu **write premium** (`1.25x` với TTL 5m hoặc `2.0x` với TTL 1h), khiến chi phí đắt hơn cả khi không bật cache.
3. **Tỉ trọng output sau khi cache và đòn bẩy tiếp theo:**
   - Ở cấu hình cache hit 80% trên Sonnet 5.5 (`$0.01004/request`, giảm từ `$0.0214/request`), riêng 500 output tokens tốn `$0.00500`, chiếm **49.8%** (gần một nửa) tổng chi phí request.
   - **Đòn bẩy tiếp theo:** Tối ưu **output tokens** (ép định dạng trả lời ngắn gọn, dùng JSON/structured output, đặt `max_tokens`, hạn chế reasoning tokens không cần thiết) kết hợp **routing/cascade** đẩy các câu hỏi đơn giản sang model rẻ hơn (Haiku).
4. (tuỳ chọn) Không thực hiện phần tuỳ chọn trên llama.cpp.

## Bài 5 · Semantic-cache trap

1. **False-hit rate ở ngưỡng 0.85 và hậu quả:**
   - Ở ngưỡng `0.85` (không có guard), hệ thống có `8 hits` nhưng tới `7 false hits` (chỉ `1 true hit`), tức **false-hit rate = 87.5%**. Khi bật `entity_guard`, `false hits` giảm về `0`.
   - **Hậu quả cho khách hàng:** Trả sai thông tin cá nhân/đơn hàng (ví dụ: lấy trạng thái đơn của người khác trả cho khách, đọc nhầm số điện thoại hoặc mã giảm giá), vừa gây sai nghiệp vụ vừa có nguy cơ **rò rỉ dữ liệu giữa các khách hàng (data leakage / privacy breach)**.
2. **Vì sao tăng ngưỡng lên 0.95 không phải là lời giải tốt:**
   - Ở ngưỡng `0.95`, số hit trên tập này tụt về **`0 hits` (`hit_rate = 0%`)**: các cặp paraphrase hợp lệ bị chặn hết, khiến cache không tiết kiệm được gì mà vẫn tốn chi phí tính embedding và tra cứu.
   - Ngược lại, với các câu hỏi dài chỉ khác 1-2 chữ số ở mã đơn, điểm similarity vẫn có thể vượt `0.95` nên tăng ngưỡng cao vẫn không đảm bảo loại bỏ hoàn toàn false hit.
3. **Các khác biệt mà `entity_guard` (dựa trên chữ số) sẽ bỏ sót:**
   - Từ phủ định hoặc đối nghĩa làm đảo ngược ý (ví dụ: "đã thanh toán" và "chưa thanh toán", "có" và "không").
   - Thực thể không chứa số: tên sản phẩm, tên người, địa điểm, ngày tháng viết bằng chữ ("tháng Mười" và "tháng Mười Một", "hôm qua" và "hôm nay").
   - Ngữ cảnh người dùng / trạng thái phiên (ví dụ hai khách khác nhau cùng hỏi "đơn gần nhất của tôi giao chưa?" có cùng tập entity rỗng nhưng đáp án hoàn toàn khác nhau, cần tách cache theo `user_id`/`tenant`).
4. (tuỳ chọn) Với embedding ngữ nghĩa thật (như Gemini), các cặp paraphrase có điểm cao hơn, nhưng các cặp near-miss chỉ khác mã đơn hoặc số điện thoại cũng có similarity rất cao (thường 0.95 đến 0.99 vì embedding ngữ nghĩa tập trung vào ý định câu chứ không phân biệt mã số). Do đó **bẫy near-miss nặng hơn** nếu chỉ dựa vào ngưỡng cosine mà không có guard theo entity và phạm vi người dùng.

## Bài 6 · Log sampling

1. **Mức giảm volume đo được và lý do thấp hơn mức 10-100x trên slide:**
   - Từ `50,000` log giảm xuống còn `8,538` log, tức giảm **5.9x** (giữ trọn `98/98` log ERROR; chi phí cho 1M log/ngày giảm từ `$2.10/ngày` xuống `$0.36/ngày`).
   - **Lý do thấp hơn 10-100x:** Trong tập giả lập này, tỉ lệ trace bất thường phải giữ 100% khá cao (`567/5,000` trace = **11.3%**, gồm 5% WARN, 2% ERROR, 3% chậm > 10s và 1% cost > $1), riêng nhóm này đã chiếm 11.3% tổng số log. Cộng thêm 10% INFO của nhóm bình thường (~5.3% tổng log) nên tổng giữ lại là 17.1% (chỉ giảm ~5.9x). Trên production ổn định, tỉ lệ lỗi/chậm thường dưới 1-2% và tỷ lệ sample INFO/DEBUG thấp hơn nên mới đạt 10-100x.
2. **Vì sao dùng chung một `bucket(trace_id)` cho mọi log của một trace thay vì tung đồng xu riêng từng log:**
   - Nếu tung đồng xu riêng từng log, một trace gồm 10 bước sẽ bị "răng cưa" (chỉ giữ lẻ tẻ 1-2 bước giữa chừng, mất đầu mất đuôi), không thể đọc hiểu chuỗi suy luận hay chuỗi tool call của agent khi debug.
   - Dùng `bucket(trace_id)` đảm bảo **tính nhất quán theo trace (trace-level consistency)**: đã giữ trace nào thì giữ đủ toàn bộ log INFO (hoặc cả DEBUG) của trace đó để tái dựng trọn vẹn luồng chạy.
3. **Head sampling sẽ bỏ sót gì đối với hai luật "chậm hơn 10s" và "cost > $1":**
   - **Head sampling** phải quyết định giữ hay bỏ ngay lúc request vừa bắt đầu, khi đó hệ thống **chưa thể biết** trace này sẽ chạy mất bao lâu hay gọi bao nhiêu vòng lặp/token (nên chưa biết latency > 10s hay cost > $1).
   - Kết quả là head sampling sẽ **bỏ sót khoảng 90% các trace chậm bất thường và các trace tiêu tiền bất thường (outlier)** (chỉ vô tình giữ lại được phần nhỏ rơi vào bucket 10%). Cần **tail sampling** (đợi trace kết thúc rồi mới quyết định) để giữ đủ 100% các outlier này.
4. **Chỉnh policy khi đội debug cần xem pattern của request bình thường mà không vỡ ngân sách log:**
   - Giữ nguyên sample thấp ở mức toàn cục, chỉ **tăng tạm thời tỉ lệ sample (hoặc bật debug) theo phạm vi hẹp có điều kiện**: ví dụ chỉ tăng cho 1 `feature` cụ thể, 1 `tenant`/`user_id` test, hoặc chỉ áp dụng trong một khung thời gian ngắn (time-boxed 1-2 giờ) với mức trần rate limit (ví dụ tối đa 100 trace/phút).
   - Ngoài ra có thể **rút trích metrics/summary nhẹ** (latency, token, số bước, tool names) từ 100% trace thay vì index toàn bộ payload log nặng.

## Bài 7 · Cut-validation gate

1. **Ứng viên rẻ nhất và lý do bị loại:**
   - Ứng viên rẻ nhất là **`cut_haiku_only.json` (100% Haiku 5.5)**, giảm tới **-94%** cost per resolved ticket (p95 latency `1900 ms`, p95 TTFT `300 ms`).
   - Nó vẫn bị loại vì fail cả 2 kiểm tra chất lượng: **`eval_below_min`** và **`eval_regression`** (`eval_score` tụt xuống `0.818`, thấp hơn mức tối thiểu `0.90` và giảm `0.102` so với baseline `0.920`, vượt quá mức sụt giảm cho phép). Cắt chi phí bằng cách phá vỡ chất lượng sẽ làm tăng escalation và mất khách hàng.
2. **Cách giữ phần lớn tiết kiệm của scale-to-zero mà vẫn qua SLO TTFT:**
   - `cut_scale_to_zero.json` tiết kiệm `-17%` và giữ nguyên eval `0.920`, nhưng bị fail **`latency_p95` (`9400 ms`)** và **`ttft_p95` (`8900 ms`)** do cold start khi đánh thức GPU từ 0.
   - **Giải pháp:** Dùng **hybrid fallback / warm-up**: tắt GPU self-hosted ban đêm (scale-to-zero để giữ phần lớn khoản tiết kiệm) nhưng **chuyển (route) các request đầu tiên trong lúc chờ GPU warm-up sang API serverless** (Anthropic/OpenAI), hoặc dùng **scheduled pre-warming** bật sẵn 1 replica nhỏ trước khung giờ có traffic. Nhờ đó người dùng không bao giờ phải chờ 8.9 giây cold start.
3. **Vì sao gate phải fail khi cost không giảm (`cut_prefix_order_id_first.json`):**
   - Ứng viên này có cost **tăng thêm +11%** (do bật cache nhưng đặt `order_id` lên đầu làm miss liên tục và phải trả write premium).
   - Mục đích của một lần "cost cut" là giảm chi phí trong khi giữ nguyên chất lượng/SLO. Nếu thay đổi làm tăng phức tạp vận hành mà **không giảm (hoặc thậm chí tăng) chi phí**, gate phải chặn lại ngay để phát hiện sớm lỗi cấu hình (như đặt sai thứ tự prefix) và tránh ship một thay đổi vô ích hoặc phản tác dụng lên production.
4. **Vị trí gắn script trong quy trình và quyền override:**
   - **Vị trí gắn:** Gắn làm bước bắt buộc trong **CI/CD pipeline** trước khi merge PR thay đổi cấu hình model/router/prompt-cache/infra, và chạy lại ở **staging / shadow-eval gate** trước khi promote cấu hình mới ra production.
   - **Ai được quyền override:** Không để cá nhân dev tự tắt gate. Chỉ **Tech Lead / Engineering Manager kết hợp với Product Owner (và FinOps owner nếu liên quan ngân sách)** mới được quyền override có lý do ghi nhận rõ ràng (audit trail) và thời hạn khắc phục (ví dụ trong tình huống khẩn cấp cần cắt giảm khẩn cấp do sự cố hạn mức/provider).
