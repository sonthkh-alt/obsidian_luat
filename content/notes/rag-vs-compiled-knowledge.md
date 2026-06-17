---
title: "RAG vs Compiled knowledge"
type: concept
tags: [llm, pkm, rag]
created: 2026-06-17
updated: 2026-06-17
source: "[[2026-06-17-llm-wiki-idea]]"
related: ["[[llm-wiki-pattern]]"]
---

# RAG vs Compiled knowledge

## Ý chính
Hai cách LLM làm việc với tài liệu:

| | **RAG** (NotebookLM, ChatGPT upload) | **Compiled wiki** (pattern này) |
|---|---|---|
| Khi nào xử lý | Lúc hỏi (query time) | Lúc nạp (ingest time), một lần |
| Tích lũy | Không — tìm lại từ đầu mỗi lần | Có — wiki giàu dần |
| Cross-reference | Tái dựng mỗi lần | Đã có sẵn |
| Mâu thuẫn | Phải tự phát hiện lại | Đã được đánh dấu trước |
| Synthesis | Re-derived mỗi query | Phản ánh mọi nguồn đã đọc |

Câu hỏi tinh tế cần tổng hợp 5 tài liệu: RAG phải tìm + ghép lại mảnh mỗi lần; wiki đã ghép sẵn.

## Vì sao quan trọng / khi nào dùng
Đây là lý do nền tảng để chọn [[llm-wiki-pattern]] thay vì chỉ upload file vào 1 chatbot. Trade-off: tốn công ingest trước, nhưng mọi query sau đó nhanh, nhất quán, và compounding.

## Liên quan
- [[llm-wiki-pattern]] — pattern hiện thực hóa ý này.

---
Nguồn: [[2026-06-17-llm-wiki-idea]]
