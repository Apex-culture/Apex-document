# Apex AI Skills Kit – Dự án Làng nghề Việt Nam

Bộ tài liệu `.md` (`SKILL.md`) chuẩn **Google Antigravity** (`.agents/skills/`) và **Gemini**, thiết kế riêng cho nhóm 3 (Apex) trong chương trình Enosta Specialize Module (6 tuần / Gates 1–6).

## 1. Cấu trúc thư mục trong gói này

Giải nén trực tiếp gói này vào thư mục gốc (root) của repository GitHub dự án:

```text
.agents/
└── skills/
    ├── craft-heritage-guardrails/SKILL.md  # Quy tắc nghiệp vụ cốt lõi (phi thương mại, ghi công nghệ nhân)
    ├── apex-po-workflow/SKILL.md           # Product Owner (Gates 1, 2, 6)
    ├── apex-ba-workflow/SKILL.md           # Business Analyst (Gates 1, 2)
    ├── apex-design-workflow/SKILL.md       # Product Designer UI/UX (Gate 2)
    ├── apex-dev-workflow/SKILL.md          # Developer Full-stack (Gates 2, 3, 4, 5)
    └── apex-qa-workflow/SKILL.md           # QA Engineer (Gates 4, 5)
```

## 2. Cài bổ sung các Open-Source Skills uy tín (khuyến nghị)

Chạy chọn lọc các lệnh sau trong terminal để bổ sung kỹ năng kỹ thuật chuẩn production cho Antigravity (không cài `--all` để tránh phình token ngữ cảnh):

```bash
# UI/UX, React/Next.js và Deploy từ Vercel
npx skills add vercel-labs/agent-skills --skill web-design-guidelines
npx skills add vercel-labs/agent-skills --skill react-best-practices
npx skills add vercel-labs/agent-skills --skill composition-patterns
npx skills add vercel-labs/agent-skills --skill deploy-to-vercel

# Thiết kế giao diện thẩm mỹ cao từ Anthropic
npx skills add anthropics/skills --skill frontend-design

# Thiết kế PostgreSQL & RLS từ Supabase
npx skills add supabase/agent-skills --skill supabase

# Quy trình Brainstorming, Debugging khoa học và TDD từ Obra Superpowers
npx skills add obra/superpowers --skill brainstorming
npx skills add obra/superpowers --skill systematic-debugging
npx skills add obra/superpowers --skill test-driven-development

# Tự động hóa kiểm thử trình duyệt (Playwright)
npx skills add vercel-labs/agent-browser
```

*(Nếu CLI cài vào thư mục mặc định khác, copy các thư mục skill đó vào `.agents/skills/` để Google Antigravity tự động nhận diện.)*
