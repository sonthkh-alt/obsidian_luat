---
title: "LLM Wiki pattern"
type: concept
tags: [second-brain, llm, pkm]
created: 2026-06-17
updated: 2026-06-17
source: "[[2026-06-17-llm-wiki-idea]]"
related: ["[[rag-vs-compiled-knowledge]]", "[[3-tang-kien-truc-wiki]]", "[[second-brain]]"]
---

# LLM Wiki pattern

## Ý chính
LLM **xây dựng tăng dần và bảo trì** một wiki markdown bền vững nằm giữa tôi và nguồn thô. Mỗi nguồn mới không chỉ được index — nó được đọc, trích xuất, và **tích hợp** vào wiki: cập nhật entity page, sửa tóm tắt chủ đề, đánh dấu mâu thuẫn, củng cố/thách thức synthesis. Kiến thức được **biên dịch một lần rồi giữ cập nhật**.

3 operation vận hành wiki:
- **Ingest** — nạp 1 nguồn; LLM đọc → thảo luận takeaway → viết summary → cập nhật index → cập nhật entity/concept pages → append log. Một nguồn chạm 10–15 trang.
- **Query** — hỏi; LLM đọc index trước → drill vào trang → trả lời có trích dẫn. Câu trả lời tốt được **file trở lại wiki** thành trang mới (khám phá tích lũy).
- **Lint** — kiểm tra sức khỏe: mâu thuẫn, claim cũ, orphan, khái niệm thiếu trang, cross-ref thiếu, data gap.

## Vì sao quan trọng / khi nào dùng
Đây chính là pattern wiki của tôi đang chạy (xem [[CLAUDE]]). Dùng khi tích lũy kiến thức theo thời gian và muốn nó **có tổ chức, compounding** thay vì rải rác. Phân biệt với cách làm cũ: [[rag-vs-compiled-knowledge]].

## Liên quan
- [[rag-vs-compiled-knowledge]] — vì sao pattern này thắng RAG.
- [[3-tang-kien-truc-wiki]] — kiến trúc 3 tầng.
- [[second-brain]] — MOC chủ đề tổng.
- [[zettelkasten]] — cách viết atomic notes bên trong wiki.

---
Nguồn: [[2026-06-17-llm-wiki-idea]]
