# agent-audit-skills

> Two custom skills for Claude Code (and other agent CLIs): a plan-grilling skill and a code-audit skill.

Bộ sưu tập 2 skill dùng cho Claude Code (hoặc Codex / Gemini / agents SDK). Mỗi skill nằm trong một thư mục riêng, nguyên vẹn, sẵn sàng copy vào thư mục skills của agent.

---

## Nội dung

```
agent-audit-skills/
├── grill-plan/            # custom fork của grill-with-docs (xem nguồn gốc bên dưới)
│   ├── SKILL.md
│   ├── CONTEXT-FORMAT.md  # lấy nguyên vẹn từ skill gốc
│   └── ADR-FORMAT.md      # lấy nguyên vẹn từ skill gốc
└── audit-code-ai/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

---

## 1. `grill-plan` — "nướng" kế hoạch để mài giũa thiết kế

> ⚠️ **Đây là bản custom, KHÔNG phải bản gốc.** Xem mục [Nguồn gốc](#nguồn-gốc-grill-plan) bên dưới.

Một phiên "grilling" (phỏng vấn dồn dập) để stress-test một plan/spec/thiết kế dựa trên domain model và tài liệu sẵn có của dự án (`CONTEXT.md`, ADR). Trong quá trình thảo luận, skill sẽ:

- **Hỏi nhiều câu cùng lúc** theo batch — mỗi câu là một block riêng (Options → Recommend → Why) kèm dòng `> _Why I'm asking:_` giải thích ngữ cảnh.
- **Đề xuất một đáp án** bằng chữ cái (A/B/C…) kèm lý do, thay vì "tuỳ thuộc".
- Ghi lại toàn bộ vào một **grill-journal markdown** (snapshot ngữ cảnh ban đầu + log Q&A + tóm tắt cuối phiên).
- Cập nhật `CONTEXT.md` / ADR **inline** ngay khi một thuật ngữ hoặc quyết định được chốt.
- Viết văn phong (ngữ cảnh, gợi ý, lời kết) bằng **tiếng Việt thân thiện**.

### Nguồn gốc `grill-plan`

`grill-plan` là **fork tuỳ biến** từ skill **[`grill-with-docs`](https://github.com/mattpocock/skills/blob/main/skills/engineering/grill-with-docs/SKILL.md)** của **[Matt Pocock](https://github.com/mattpocock/skills)** (repo `mattpocock/skills`).

**Toàn bộ công cho ý tưởng gốc** (phiên grilling + quy trình `CONTEXT.md`/ADR inline) **thuộc về Matt Pocock**. Bản này chỉ là một biến thể cá nhân hoá. Khác biệt so với bản gốc:

| Bản gốc `grill-with-docs` | Bản này `grill-plan` |
| --- | --- |
| Mỗi câu gồm Options → Recommend → Why | Thêm heading `### Q{n}.` + block `> _Why I'm asking:_` cho mỗi câu, ngăn bằng `---` |
| Không giữ journal | Bắt buộc giữ một file **grill-journal** markdown (snapshot + log + summary) |
| Văn phong trung lập | Văn phong **tiếng Việt thân thiện**, có đoạn "How to close the session" |

Các file `CONTEXT-FORMAT.md` và `ADR-FORMAT.md` được giữ **nguyên vẹn** từ skill gốc để bản fork tự đứng độc lập. Vui lòng tôn trọng [repo gốc](https://github.com/mattpocock/skills) và licence của tác giả.

### Cách dùng

Kích hoạt khi bạn muốn "nướng" một plan/spec: chỉ cho agent vào file plan rồi nói kiểu _"grill plan này"_ / _"stress-test this plan"_.

---

## 2. `audit-code-ai` — audit code thay đổi

Dùng để **audit / review các thay đổi code chưa commit hoặc vừa commit** trên một hoặc nhiều repo. Kích hoạt bởi các câu kiểu: _"audit this"_, _"review code changes"_, _"is this safe to merge"_, hoặc sau một refactor/feature/fix loang nhiều file.

Skill sẽ kiểm tra: tính toàn vẹn import, dead code, vị trí đặt code, trùng lặp, tuân thủ architecture, chất lượng code, và các rủi ro. Nó **spawn các review subagent song song** (mỗi repo / module lớn một con) rồi tổng hợp thành một báo cáo duy nhất có gắn nhãn mức độ nghiêm trọng.

### Cách dùng

Sau khi có thay đổi (chưa commit hoặc vừa commit), nói: _"audit code thay đổi"_ / _"audit this"_.

---

## Cài đặt

Cấu trúc repo là thư mục thường — chỉ cần copy thư mục skill vào nơi agent đọc skills.

### Claude Code

```bash
# Personal (dùng cho mọi project)
cp -r grill-plan    ~/.claude/skills/
cp -r audit-code-ai ~/.claude/skills/

# Hoặc chỉ cho project hiện tại
cp -r grill-plan    ./.claude/skills/
cp -r audit-code-ai ./.claude/skills/
```

### Codex / agents SDK

```bash
cp -r grill-plan    ~/.agents/skills/
cp -r audit-code-ai ~/.agents/skills/
```

### Gemini CLI

```bash
cp -r grill-plan    ~/.gemini/config/skills/
cp -r audit-code-ai ~/.gemini/config/skills/
```

Sau khi copy, khởi động lại session rồi gọi skill (ví dụ Claude Code: gõ `/grill-plan` hoặc mô tả nhu cầu để agent tự kích hoạt).

---

## Licence & attribution

Repo này phát hành theo **MIT Licence** — xem file [LICENSE](./LICENSE).

- **`grill-plan`**: fork từ [`grill-with-docs`](https://github.com/mattpocock/skills) của **Matt Pocock**. Toàn bộ công cho ý tưởng gốc thuộc tác giả; `CONTEXT-FORMAT.md` và `ADR-FORMAT.md` được giữ nguyên từ upstream. Theo tinh thần MIT, attribution trong README này (và block Provenance ở đầu `grill-plan/SKILL.md`) giữ lại thông báo nguồn của phần gốc.
- **`audit-code-ai`**: skill tuỳ chỉnh.
