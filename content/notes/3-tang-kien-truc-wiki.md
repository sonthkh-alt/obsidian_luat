---
title: "3 tầng kiến trúc wiki"
type: concept
tags: [pkm, architecture]
created: 2026-06-17
updated: 2026-06-17
source: "[[2026-06-17-llm-wiki-idea]]"
related: ["[[llm-wiki-pattern]]"]
---

# 3 tầng kiến trúc wiki

## Ý chính
1. **Raw sources** (`raw/`) — nguồn gốc: bài viết, paper, ảnh, data. **BẤT BIẾN** — LLM chỉ đọc, không bao giờ sửa. Đây là source of truth.
2. **Wiki** — thư mục file markdown do LLM sinh: summaries, entity pages, concept pages, MOC, synthesis. **LLM sở hữu hoàn toàn** tầng này: tạo trang, cập nhật khi có nguồn mới, giữ cross-reference nhất quán. Tôi đọc; LLM viết.
3. **Schema** ([[CLAUDE]]) — tài liệu dạy LLM wiki cấu trúc ra sao, quy ước gì, workflow nào khi ingest/query/lint. Đây là file biến LLM thành **wiki maintainer kỷ luật** thay vì chatbot chung chung. Tôi và LLM **co-evolve** nó theo thời gian.

## Vì sao quan trọng / khi nào dùng
Ranh giới sở hữu rõ ràng là điều giữ wiki sạch: không bao giờ động vào `raw/`; mọi suy diễn nằm ở tầng wiki và truy được về nguồn. Hiện thực hóa trong [[CLAUDE]] qua các thư mục `raw/`, `sources/`, `notes/`, v.v.

## Liên quan
- [[llm-wiki-pattern]] — pattern tổng.
- [[CLAUDE]] — schema cụ thể của wiki này.

---
Nguồn: [[2026-06-17-llm-wiki-idea]]
