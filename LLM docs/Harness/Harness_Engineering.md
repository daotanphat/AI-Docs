# Harness Engineering: Cách xây dựng môi trường để AI Agent làm việc đáng tin cậy hơn

> **Nguồn:** [Facebook - EZ AI for Study](https://www.facebook.com/ezaiforstudy/posts/pfbid02yuSta6chF5c9p8VVRB63qo9zPCHE1TtURh9jX28TPiRhJv3EHRvwGGKwnkXDZ1L2l)  
> **Tài liệu gốc:** *Harness Engineering in 5 pages* của `@vineerpasam` (gồm 5 phần: **Harness**, **Context**, **Tools**, **Feedback**, và **Long-running Agents**)

Một AI Agent tốt không chỉ phụ thuộc vào model mạnh. Nó còn phụ thuộc vào cách chúng ta thiết kế môi trường để model làm việc.

---

## 1. Harness Engineering là gì?

Một AI Agent có thể hiểu đơn giản là:

$$\text{Agent} = \text{Model} + \text{Harness}$$

**Model** là bộ não xử lý thông tin. **Harness** là toàn bộ môi trường hỗ trợ model hoạt động, bao gồm:
- **Instructions:** Hướng dẫn agent cần tuân theo.
- **Tools:** Công cụ để đọc file, viết code, chạy lệnh và tương tác với hệ thống.
- **Memory:** Thông tin cần lưu lại giữa các bước.
- **Loop:** Vòng lặp thực hiện, kiểm tra và sửa lỗi.
- **Permissions:** Quyền truy cập và hành động.
- **Checks:** Các bước kiểm tra kết quả.

### Phân biệt 3 cấp độ kỹ thuật
- **Prompt Engineering:** Viết instruction tốt để model hiểu yêu cầu.
- **Context Engineering:** Kiểm soát thông tin model được cung cấp ở mỗi bước.
- **Harness Engineering:** Thiết kế toàn bộ môi trường để agent có thể làm việc, sử dụng tools, kiểm tra kết quả và xử lý lỗi.

> **Điểm quan trọng:** Cùng một model nhưng có thể cho kết quả rất khác nhau tùy vào harness. *Claude Code* và *Codex* cũng là những ví dụ về harness được xây dựng xung quanh các model AI.

**Nguyên tắc cải tiến:** Mỗi lỗi agent mắc phải nên trở thành một cải tiến lâu dài. Nếu agent liên tục quên chạy test, hãy thêm rule hoặc check để lần sau lỗi đó không lặp lại — không nên chỉ sửa lỗi ở task hiện tại rồi bỏ qua nguyên nhân.

---

## 2. Context Engineering: Quản lý những gì AI được nhìn thấy

Model chỉ có thể sử dụng thông tin nằm trong **context window** tại thời điểm làm việc (bao gồm instructions, source code, kết quả từ tools và lịch sử hội thoại — tất cả dùng chung một lượng context có giới hạn).
- Đưa vào **quá nhiều** thông tin $\rightarrow$ nội dung quan trọng có thể bị chìm.
- Đưa vào **quá ít** $\rightarrow$ agent phải tự suy đoán những phần còn thiếu.

### Các cách quản lý context hiệu quả
- **`AGENTS.md` nên là bản đồ, không phải cuốn hướng dẫn khổng lồ:**  
  Giữ file chính ngắn gọn (~100 dòng theo ví dụ của OpenAI), rồi liên kết đến tài liệu chuyên sâu để agent chỉ đọc phần liên quan đến task đang làm:
  - `docs/architecture.md`
  - `docs/testing.md`
  - `docs/development.md`
- **Đưa tài liệu quan trọng vào repository:**  
  Agent không tự biết nội dung từ cuộc họp, tin nhắn hay công cụ khác. Vì vậy *plans, specifications, design decisions* và *technical debt* nên được lưu thành file trong repo và quản lý bằng Git.
- **Chỉ tải thông tin khi cần thiết:**  
  Skills và tool documentation có thể được giới thiệu bằng một mô tả ngắn; khi cần, agent mới đọc nội dung chi tiết.
- **Tối ưu dung lượng context:** Dùng **compaction** để tóm tắt lịch sử khi context window gần đầy, lưu output lớn thành file, và giao các side tasks cho **subagents** với context riêng.

---

## 3. Tool Engineering: Thiết kế công cụ cho Agent

**Tools** là cách agent tương tác với thế giới bên ngoài. Mỗi tool thường có tên, mô tả và input rõ ràng:
- **Shell:** Chạy command, build project và thực hiện tests.
- **Browser:** Mở website, thao tác giao diện và kiểm tra kết quả.
- **MCP:** Kết nối agent với các tools và nguồn dữ liệu bên ngoài.

> **Lưu ý:** Không phải cứ có nhiều tools là tốt. Tools có chức năng chồng chéo khiến model khó chọn đúng công cụ. Kết quả trả về nên ngắn gọn, tập trung vào thông tin cần thiết và hiển thị lỗi rõ ràng.

### Chạy agent trong môi trường Sandbox & Phân quyền
Agent có thể thực thi code do chính nó tạo ra, vì vậy không nên chạy trực tiếp trong môi trường có quyền truy cập quá rộng. Có thể dùng **container**, **VM** hoặc **Git Worktree** để tạo môi trường riêng cho từng task rồi xóa khi xong.

Mô hình phân quyền đề xuất (chỉ cấp quyền cần thiết cho task):
- **Always allowed (Luôn cho phép):** Đọc file, tìm kiếm, chạy tests và linters.
- **Ask a human first (Hỏi con người trước):** Cài đặt phần mềm, push code, deploy, gửi tin nhắn hoặc thực hiện giao dịch tốn tiền.
- **Never (Không bao giờ):** Truy cập production data hoặc đọc secrets.

*(Những hành động rủi ro cao cần được con người phê duyệt và ghi log để review).*

### Khả năng quan sát & Hooks
- **Cho agent khả năng quan sát hệ thống:** Nếu không thấy kết quả chạy ứng dụng, logs hay metrics, agent sẽ phải đoán. Hãy cung cấp browser, screenshots, application logs (ví dụ truy vấn bằng **LogQL**) và monitoring data (**PromQL**).
- **Sử dụng Hooks cho các quy tắc bắt buộc:** Instructions có thể bị agent bỏ qua, nhưng **hooks** tự động chạy tại các thời điểm xác định (như trước tool call hoặc sau khi sửa file) để tự động format code, chạy lint hoặc chặn command không được phép.

---

## 4. Feedback Engineering: Giúp Agent biết khi nào nó làm sai

Một agent không có feedback có thể tiếp tục làm theo giả định ban đầu dù kết quả đã sai. Feedback càng nhanh và rõ ràng, agent càng có nhiều cơ hội sửa lỗi trước khi hoàn thành task.

Tài liệu chia feedback thành **2 nhóm**:
- **Guides (Trước hành động):** Hướng dẫn trước khi agent làm — *instructions, examples, templates* (hạn chế lỗi ngay từ đầu).
- **Sensors (Sau hành động):** Công cụ kiểm tra sau khi agent thực hiện — *tests, linters, type checks, reviews* (phát hiện lỗi còn tồn tại).

### Nguyên tắc quan trọng
- **Ưu tiên checks viết bằng code:** Nhanh, ít tốn chi phí và nhất quán. *Model-based checks* chỉ nên dùng cho vấn đề cần phán đoán (như đánh giá code có dễ đọc hay không).
- **Viết error message có tính hướng dẫn sửa lỗi:** Thay vì chỉ báo test fail, hãy cho agent biết lỗi nằm ở đâu và có thể sửa như thế nào. Dùng *structural tests* để kiểm tra kiến trúc (ví dụ ngăn một layer gọi trực tiếp layer không được phép).
- **Biến lỗi review lặp lại thành rule:** Nếu reviewer liên tục phát hiện cùng một lỗi, hãy đưa nó vào test hoặc lint rule để agent tự phát hiện trước.
- **Kiểm tra ứng dụng như người dùng thực tế:** Unit tests là chưa đủ; agent cần thực hiện thao tác **end-to-end** (mở ứng dụng, click qua các màn hình và kiểm tra kết quả).

---

## 5. Long-running Agents: Quản lý Agent làm việc dài hạn

Khi làm task dài, mỗi context window mới có thể bắt đầu mà không còn đủ lịch sử trước đó — dễ dẫn đến làm lại việc cũ, ghi đè thay đổi hoặc báo xong khi chưa hoàn thành.

### Các giải pháp đề xuất
- **Lưu tiến độ sau mỗi phiên làm việc:**  
  Tạo **progress file** ghi rõ: *đã hoàn thành gì, việc tiếp theo cần làm, phần đang gặp lỗi, quyết định quan trọng cần giữ lại* — kết hợp với **Git commits** có message rõ ràng. Khi bắt đầu phiên mới, agent đọc progress file, xem `git log` và chạy lại ứng dụng.
- **Chuyển mục tiêu lớn thành checklist kiểm tra được:**  
  Chia nhỏ thành từng feature và chỉ đánh dấu `true` sau khi đã kiểm tra:
  ```json
  [
    { "feature": "sign up", "passes": true },
    { "feature": "log in", "passes": true },
    { "feature": "search", "passes": false },
    { "feature": "checkout", "passes": false }
  ]
  ```
- **Làm từng feature một** theo vòng lặp:  
  `1. Chọn 1 feature` $\rightarrow$ `2. Implement` $\rightarrow$ `3. Chạy test & kiểm tra` $\rightarrow$ `4. Commit code` $\rightarrow$ `5. Chuyển sang feature tiếp theo`.
- **Tách vai trò giữa các agent:**
  - **Planner:** Chuyển yêu cầu thành specification và checklist.
  - **Builder:** Implement từng phần theo kế hoạch.
  - **Evaluator:** Kiểm tra độc lập kết quả (tránh để agent tự đánh giá toàn bộ công việc của chính nó).
- **Dành thời gian kiểm soát chất lượng code:**  
  Agent hay sao chép các pattern có sẵn trong repo (kể cả pattern xấu). OpenAI từng dành mỗi thứ Sáu để dọn code do agent tạo, sau đó chuyển một phần sang *background agents* tạo các PR nhỏ cải thiện codebase liên tục.

---

## Tổng kết: Đừng chỉ cải thiện Prompt, hãy cải thiện Harness

5 nguyên tắc cốt lõi rút ra từ tài liệu:
1. **Context:** Cung cấp đúng thông tin, đúng thời điểm.
2. **Tools:** Thiết kế công cụ rõ ràng, đủ quyền nhưng không quá quyền.
3. **Feedback:** Có tests, logs và checks để agent biết kết quả đúng hay sai.
4. **Persistence:** Lưu tiến độ để agent tiếp tục công việc qua nhiều phiên.
5. **Evaluation:** Tách việc triển khai và kiểm tra để giảm tình trạng agent tự xác nhận kết quả.

> Thay vì chỉ hỏi làm sao để AI viết code tốt hơn, hãy hỏi **làm sao để xây dựng một môi trường giúp AI liên tục làm đúng, tự phát hiện lỗi và cải thiện qua từng task**.

---

## Ảnh đính kèm từ bài viết

![Trang 1](01.jpg)
![Trang 2](02.jpg)
![Trang 3](03.jpg)
![Trang 4](04.jpg)
![Trang 5](05.jpg)

---

## Tài liệu chuyên sâu để đọc thêm

5 trang cheat sheet ở trên được **Vineer Pasam** ([vineer.dev](https://vineer.dev)) tổng hợp từ các bài viết kỹ thuật gốc rất chi tiết của OpenAI và Anthropic:

- **OpenAI — Harness engineering: leveraging Codex in an agent-first world:**  
  https://openai.com/index/harness-engineering/  
  *(Chi tiết cách team OpenAI xây dựng codebase 1 triệu dòng hoàn toàn bằng Codex agent, thiết kế `AGENTS.md` gọn nhẹ, `ExecPlans`, và cải tiến môi trường mỗi khi agent gặp lỗi).*
- **Anthropic — Effective harnesses for long-running agents:**  
  https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents  
  *(Chi tiết kiến trúc Initializer + Coding Agent, file `feature_list.json`, `claude-progress.txt`, và kiểm thử end-to-end qua nhiều phiên làm việc dài hạn).*
- **Anthropic — Building effective agents:**  
  https://www.anthropic.com/engineering/building-effective-agents  
  *(Cẩm nang nền tảng phân biệt Workflows vs Agents, Prompt Chaining, Routing, Orchestrator-Workers, Evaluator-Optimizer và thiết kế Tool/ACI).*

