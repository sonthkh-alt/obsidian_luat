---
title: "LLM Wiki — A pattern for building personal knowledge bases"
type: source
tags: [second-brain, llm, knowledge-management, pkm]
created: 2026-06-17
updated: 2026-06-17
author: "Idea file (cộng đồng)"
url: ""
raw: "[[raw/2026-06-17-llm-wiki-idea]]"
related: ["[[llm-wiki-pattern]]", "[[second-brain]]", "[[rag-vs-compiled-knowledge]]"]
---

# LLM Wiki — A pattern for building personal knowledge bases

> [!info] Metadata
> **Loại:** idea file / pattern · **Ngày đọc:** 2026-06-17 · **Nguồn gốc:** `raw/2026-06-17-llm-wiki-idea.md`

## TL;DR
Một pattern để xây personal knowledge base bằng LLM: thay vì RAG (tìm lại chunk mỗi lần hỏi), LLM **biên dịch kiến thức một lần** vào một wiki markdown bền vững, liên kết chéo, rồi giữ nó luôn cập nhật. Con người lo sourcing + đặt câu hỏi; LLM lo toàn bộ bookkeeping. Đây chính là pattern wiki này đang chạy.

## Key takeaways
- **Khác biệt cốt lõi**: wiki là artifact **tích lũy, compounding** — cross-reference đã có sẵn, mâu thuẫn đã được đánh dấu, synthesis đã phản ánh mọi nguồn đã đọc. Xem [[rag-vs-compiled-knowledge]].
- **3 tầng kiến trúc**: Raw sources (bất biến) · Wiki (LLM sở hữu) · Schema (CLAUDE.md). Xem [[3-tang-kien-truc-wiki]].
- **3 operation**: Ingest (nạp nguồn, chạm 10–15 trang) · Query (hỏi, file câu trả lời tốt trở lại wiki) · Lint (kiểm tra sức khỏe). Xem [[llm-wiki-pattern]].
- **index.md vs log.md**: index = catalog nội dung; log = timeline append-only, grep được bằng prefix nhất quán.
- **Vai trò**: "Obsidian là IDE, LLM là programmer, wiki là codebase." Xem [[obsidian]].
- **Vì sao hiệu quả**: phần mệt mỏi của KB là bookkeeping, không phải đọc/nghĩ. LLM không chán, không quên cập nhật cross-reference. Tinh thần kế thừa **Memex (Vannevar Bush, 1945)** — phần Bush không giải được là "ai bảo trì"; LLM giải.

## Trích dẫn quan trọng
> [!quote]
> "The knowledge is compiled once and then kept current, not re-derived on every query."

> [!quote]
> "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

## Liên kết vào wiki
- [[llm-wiki-pattern]] — ý cốt lõi + 3 operation.
- [[rag-vs-compiled-knowledge]] — so sánh RAG vs biên dịch kiến thức.
- [[3-tang-kien-truc-wiki]] — 3 tầng raw/wiki/schema.
- [[second-brain]] — MOC chủ đề tổng.
- [[obsidian]] — tool nền tảng.
- [[zettelkasten]] — phương pháp note nguyên tử dùng trong `notes/`.

## Mâu thuẫn / cần kiểm chứng
> [!warning]
> Chưa có mâu thuẫn (đây là nguồn đầu tiên). `qmd` (search engine on-device) được nhắc tới như tùy chọn khi wiki > ~100 nguồn — cần kiểm chứng cài đặt khi tới ngưỡng đó.
