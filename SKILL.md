---
name: cai-skill-code
description: Skill cài đặt môi trường lập trình chuyên nghiệp cho dự án hiện tại. Tự động thiết lập hệ thống bộ nhớ (Memory) và quy tắc Karpathy (Coding Guidelines) vào nội bộ dự án.
---

# Cai Skill Code (Project Initializer)

Skill này được sử dụng để "Agent-ize" một dự án, giúp Antigravity có bộ nhớ lâu dài và quy trình làm việc chuẩn mực trên dự án đó.

## Workflow thực hiện (Checklist)

### 1. Khởi tạo Local Skills Folder
- Tạo thư mục: `.gemini/antigravity/skills/` trong dự án hiện tại.

### 2. Cài đặt OpenClaw Memory (Hệ thống bộ nhớ 2 tầng)
- Tạo thư mục: `memory/` tại root dự án.
- Tạo file: `MEMORY.md` hoặc `SOURCE_OF_TRUTH.md` tại root dự án.
- Copy skill `openclaw-memory` vào `.gemini/antigravity/skills/openclaw-memory/SKILL.md`.
- **Tác dụng:** AI sẽ tự động ghi nhật ký công việc theo ngày và thực hiện bảo trì `HEARTBEAT` để không bao giờ quên bối cảnh dự án.

### 3. Cài đặt Karpathy Guidelines
- Copy nội dung của skill `coding-karpathy-guidelines` vào `.gemini/antigravity/skills/karpathy-guidelines/SKILL.md`.
- **Tác dụng:** Đảm bảo mọi thay đổi trên dự án này luôn tuân thủ tư duy "Think Before Coding" và "Surgical Changes".

### 4. Tạo file hướng dẫn sử dụng nhanh
- Tạo file `.gemini/antigravity/README.md` tóm tắt các skill đang được áp dụng cho dự án này.

## Cách sử dụng
Người dùng chỉ cần gõ: `"Antigravity, áp dụng cai-skill-code cho dự án này"` hoặc `"Setup project code"`.
