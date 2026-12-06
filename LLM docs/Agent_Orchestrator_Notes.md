# Ghi chú học tập: Agent Orchestrator (Kiến trúc điều phối AI Agent)

> **Tài liệu liên quan:** [Harness Engineering](Harness/Harness_Engineering.md)

---

## 1. Agent Orchestrator là gì?

**Agent Orchestrator** là **bộ điều phối trung tâm** (nhạc trưởng) quản lý vòng lặp suy nghĩ, gọi công cụ (`Tools`), quản lý trạng thái và điều phối sự phối hợp giữa nhiều Agent với nhau để hoàn thành một nhiệm vụ phức tạp.

### Phân biệt nhanh: Model vs. Orchestrator vs. Harness
- **Model (LLM):** Bộ não xử lý ngôn ngữ và suy luận (stateless: nhận input $\rightarrow$ trả output).
- **Agent Orchestrator:** Bộ điều khiển luồng chạy — quản lý vòng lặp `Agent Loop`, phân chia công việc cho các Agent con, thu kết quả và quyết định bước tiếp theo.
- **Harness:** Toàn bộ môi trường bao quanh Model (gồm **Orchestrator** + `Context/AGENTS.md` + `Tools/MCP` + `Sandbox` + `Permissions` + `Hooks` + `Tests/Feedback` + `Memory`).

---

## 2. Tư duy cốt lõi: Main Agent + Specialized Subagents

Thay vì dùng 1 Agent duy nhất làm mọi thứ từ đầu đến cuối (rất dễ tràn Context Window và rối logic), kiến trúc Orchestrator tách thành **2 lớp**:

### A. Main Agent (Orchestrator)
- Chỉ đóng vai trò **điều phối, theo dõi tiến độ và ra quyết định**.
- **Không** trực tiếp đọc hàng chục file code hay chạy debug dài dòng (để giữ Context Window chính luôn sạch).
- Luồng hoạt động: `Nhận yêu cầu` $\rightarrow$ `Giao việc cho Agent con` $\rightarrow$ `Nhận kết quả tóm tắt` $\rightarrow$ `Đánh giá & quyết định bước tiếp theo` $\rightarrow$ `Lặp lại đến khi xong`.

### B. Các Agent chuyên biệt (Subagents)
Về bản chất kỹ thuật, tất cả Agent con đều chạy trên **cùng 1 động cơ vòng lặp (`Loop`)**, nhưng khác nhau ở **4 cấu hình**:
1. **Hướng dẫn vai trò (`.md` / `SKILL.md`):** Quy định nhiệm vụ và tiêu chuẩn (vd: *Analyzer*, *Implementer*, *Reviewer*).
2. **Tập Tool được cấp (Tools Subset):** Giới hạn đúng quyền cần thiết:
   - *Analyzer / Reviewer:* Chỉ cấp tool **đọc & tìm kiếm** (không cấp quyền sửa file để đảm bảo khách quan và an toàn).
   - *Implementer:* Cấp tool **sửa file, chạy terminal/test**.
3. **Context Window riêng (Isolated Context):** Mỗi Agent con chạy trong "phòng riêng" sạch sẽ, chỉ nhận đúng đề bài từ Main Agent và trả lại bản tóm tắt — xong việc là giải phóng.
4. **Model phù hợp (tùy chọn):** Có thể chọn model nhanh/rẻ cho việc đọc lọc tài liệu nhiều, và model suy luận mạnh cho việc lập kế hoạch hoặc review.

---

## 3. Hai xu hướng kết hợp: Code Loop + Markdown Orchestration

| Tầng | Viết bằng gì? | Vai trò |
| :--- | :--- | :--- |
| **Động cơ chạy (`Runtime / Loop`)** | **Code** (Python / TS / Go) | Vòng lặp `while` gọi API LLM, chạy tool, bắt lỗi, đếm token (`Compact`), giới hạn `MAX_STEPS`. |
| **Chiến thuật điều phối (`Orchestration`)** | **Markdown (`.md`)** | Mô tả quy trình làm việc, khi nào gọi subagent nào, điều kiện lặp và tiêu chí hoàn thành (dễ đọc, dễ sửa, linh hoạt). |
| **Chốt chặn bắt buộc (`Hooks`)** | **Code / Script** | Ép buộc những rule **không được phép quên** (auto-lint, chạy test trước khi xong, chặn `rm -rf` / đọc `.env`). |

> **Nguyên tắc vàng:** Rule nào kiểm tra được bằng code (bảo mật, format, lint, test) $\rightarrow$ đưa vào **Hook**. Rule nào cần tư duy ngữ nghĩa, quy trình linh hoạt $\rightarrow$ viết trong **`.md`**.

---

## 4. Cấu trúc Folder mẫu (Ví dụ: Xử lý Jira Ticket trên Repo)

```text
jira-agent-orchestrator/
├── AGENTS.md                        # Bản đồ tổng quan repo & quy tắc chung
│
├── orchestrator/                    # 1. MAIN AGENT (chỉ điều phối, nhận kết quả & loop)
│   ├── main_agent.md                # Kịch bản điều phối: Jira ID -> Analyzer -> Implementer -> Reviewer
│   └── commands/
│       └── fix-jira.md              # Slash command /fix-jira <TICKET_ID> ép chạy đúng quy trình
│
├── agents/                          # 2. CÁC AGENT CHUYÊN BIỆT (Config + Skill .md)
│   ├── analyzer/
│   │   ├── agent.yaml               # model, allowed_tools: [jira_get, read_file, grep]
│   │   └── SKILL.md                 # Hướng dẫn đọc Jira ticket & khoanh vùng file liên quan
│   │
│   ├── implementer/
│   │   ├── agent.yaml               # model, allowed_tools: [read_file, edit_file, run_shell]
│   │   └── SKILL.md                 # Hướng dẫn viết code, viết test & chạy test
│   │
│   └── reviewer/
│       ├── agent.yaml               # model, allowed_tools: [git_diff, read_file, run_lint]
│       └── SKILL.md                 # Tiêu chí review độc lập (cấm quyền sửa code)
│
├── tools/                           # 3. KHO CÔNG CỤ DÙNG CHUNG
│   ├── delegate_tool.py             # Tool để Main Agent gọi & truyền task cho Subagent
│   ├── jira_tools.py                # Đọc ticket, comment, đổi trạng thái Jira (hoặc MCP)
│   └── repo_tools.py                # Đọc/sửa file, tìm kiếm code, git diff, tạo PR
│
├── hooks/                           # 4. CHỐT CHẶN BẮT BUỘC (Guardrails)
│   ├── hooks.json                   # Gắn sự kiện PreToolUse / PostToolUse / Stop
│   ├── block_unsafe.py              # Chặn xóa file, đọc .env, git push --force
│   └── auto_check.py                # Tự chạy lint/test mỗi khi Implementer sửa file
│
├── runtime/                         # 5. ĐỘNG CƠ LOOP DÙNG CHUNG (viết 1 lần)
│   ├── loop.py                      # Vòng lặp while (Reason -> Act -> Observe)
│   ├── runner.py                    # Nạp agent.yaml + SKILL.md + đúng tools rồi chạy loop.py
│   └── compactor.py                 # Nén context khi lịch sử quá dài
│
└── state/                           # 6. LƯU KẾT QUẢ TRUNG GIAN THEO TICKET
    └── PROJ-123/
        ├── analysis.md              # Báo cáo phân tích do Analyzer xuất ra
        ├── checklist.json           # Các bước triển khai (passes: true/false)
        └── review.md                # Kết quả review do Reviewer xuất ra
```

---

## 5. Luồng chạy thực tế (End-to-End Flow)

```mermaid
flowchart TD
    U["User: Xử lý Jira PROJ-123"] --> M["Main Agent (Orchestrator)"]
    M -->|"1. delegate(analyzer)"| A["Analyzer Agent (Read-only)"]
    A -->|"Đọc Jira + Repo -> state/PROJ-123/analysis.md"| M
    M -->|"2. delegate(implementer)"| I["Implementer Agent (Read/Write + Hooks)"]
    I -->|"Code + Auto Lint/Test -> Báo xong"| M
    M -->|"3. delegate(reviewer)"| R["Reviewer Agent (Read-only)"]
    R -->|"Review độc lập -> state/PROJ-123/review.md"| M
    M -->|"Nếu còn lỗi (Loop < Max)"| I
    M -->|"Nếu Pass toàn bộ"| Done["Trả kết quả / Tạo PR cho User"]
```

### Có cần gõ `/main-agent` khi prompt không?
- **Không cần:** Main Agent là điểm tiếp nhận mặc định cho mọi tin nhắn.
- **Slash command (như `/fix-jira PROJ-123`):** Dùng khi muốn **ép thẳng** vào quy trình chuẩn (tránh AI hiểu nhầm thành chỉ hỏi thông tin, hoặc dùng để kích hoạt tự động qua Webhook/CI).

---

## 6. 5 Lưu ý quan trọng khi tự xây dựng Agent Orchestrator
1. **Cách ly Context (Context Isolation):** Tuyệt đối không nhét log thô hay toàn bộ file dài từ Subagent vào Main Agent — chỉ trả về bản tóm tắt và lưu chi tiết ra `state/`.
2. **Phân quyền tối thiểu (Least Privilege):** Agent nào chỉ đọc thì tuyệt đối không cấp tool ghi/sửa.
3. **Giới hạn vòng lặp (`MAX_STEPS`):** Luôn đặt giới hạn số bước cho cả Main Agent và Subagent để tránh vòng lặp vô tận gây tốn chi phí API.
4. **Tách người làm và người chấm (Builder vs. Evaluator):** Không để Agent tự viết code rồi tự khẳng định code mình đúng; luôn có bước kiểm tra độc lập bằng code (`tests`, `linters`) và/hoặc `Reviewer` agent.
5. **Lưu trạng thái ra file (`state/`):** Giúp tác vụ dài không bị mất dấu nếu hết Context Window hoặc phải chạy qua nhiều phiên.
