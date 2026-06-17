---
title: "Log — Nhật ký hoạt động"
type: moc
tags: [log]
created: 2026-06-17
updated: 2026-06-17
---

# 🕒 Log — Nhật ký wiki (append-only)

> [!tip] Quy ước
> Mỗi entry bắt đầu bằng `## [YYYY-MM-DD] <op> | <Tiêu đề>` (op ∈ ingest/query/lint/refactor).
> `grep "^## \[" log.md | tail -5` → 5 hoạt động gần nhất.

---

## [2026-06-17] refactor | Khởi tạo wiki
- Tạo cấu trúc PARA + Zettelkasten: `raw/ 00_inbox/ 10_projects/ 20_areas/ 30_resources/ 40_archive/ notes/ sources/ _templates/ _meta/`.
- Viết [[CLAUDE]] (schema & rules), [[index]], [[log]].
- Tạo 6 template trong `_templates/` (source, note, project, area, resource, entity).

## [2026-06-17] ingest | LLM Wiki — A pattern for building personal knowledge bases
- Lưu raw: `raw/2026-06-17-llm-wiki-idea.md` (bất biến).
- Source summary: [[2026-06-17-llm-wiki-idea]].
- Atomic notes mới: [[llm-wiki-pattern]], [[rag-vs-compiled-knowledge]], [[3-tang-kien-truc-wiki]], [[zettelkasten]].
- Entity mới: [[obsidian]].
- Resource MOC mới: [[second-brain]].
- Cập nhật [[index]].

## [2026-06-17] ingest | Luật 72/2025/QH15 — Tổ chức chính quyền địa phương
- Nguồn: `raw/72-2025-qh15.pdf` (61 trang, có text layer). Thông qua 16/6/2025, hiệu lực ngay.
- Source summary: [[72-2025-qh15]].
- Atomic notes mới: [[chinh-quyen-dia-phuong-2-cap]], [[phan-quyen-phan-cap-uy-quyen]].
- Entities mới: [[quoc-hoi]], [[hoi-dong-nhan-dan]], [[uy-ban-nhan-dan]].
- Resource hub mới: [[phap-luat-vn-2025]] (gom các luật 2025).
- Cập nhật [[index]].
- ⏳ TODO: 3 file scan (`64_2025_qh15.signed`, `30.signed`, `VanBanGoc...BHVBQPPL`) chưa có text layer — chờ cài pymupdf để render & đọc/OCR.

## [2026-06-17] refactor | Hạ tầng đọc PDF scan (pymupdf + OCR)
- Cài `pymupdf` (render PDF) + `pypdf`, `pdftotext` để trích text/ảnh.
- Pivot OCR: winget tesseract tải chậm + cần admin → chuyển `EasyOCR` (pip, `vi`, không admin). Model đang tải nền.
- Viết 2 công cụ tái dùng: [[_meta/tools/ocr_pdf.py]] (tesseract) & [[_meta/tools/ocr_pdf_easyocr.py]] (EasyOCR).
- Phương pháp ingest scan: render trang bằng pymupdf rồi **đọc thị giác** (đáng tin cậy, không phụ thuộc download model); lớp OCR text-search bổ sung sau khi model tải xong.

## [2026-06-17] ingest | Luật 64/2025/QH15 — Ban hành văn bản quy phạm pháp luật
- Nguồn scan 46 trang (`raw/64_2025_qh15.signed.pdf`), đọc thị giác. Thông qua 19/02/2025 (Kỳ họp bất thường 9), hiệu lực 01/4/2025; thay Luật 80/2015; bị Luật 87 sửa.
- Source: [[64-2025-qh15]]. Atomic notes: [[he-thong-vbqppl]], [[quy-trinh-xay-dung-chinh-sach]].

## [2026-06-17] ingest | Luật 87/2025/QH15 — Sửa đổi Luật Ban hành VBQPPL
- Nguồn scan 11 trang (`raw/VanBanGoc_Luat sdbs msd Luật BHVBQPPL.pdf`), đọc thị giác. Thông qua 25/6/2025, hiệu lực 01/7/2025.
- Source: [[87-2025-qh15]]. Cập nhật [[he-thong-vbqppl]] (thêm cấp xã, bỏ cấp huyện). Chuyển tiếp văn bản cấp huyện đến 28/02/2027.

## [2026-06-17] ingest | Nghị định 30/2020/NĐ-CP — Công tác văn thư
- Nguồn scan 76 trang (`raw/30.signed.pdf`), đọc thị giác (trang 21–76 là Phụ lục mẫu). Ban hành 05/3/2020 (TT Nguyễn Xuân Phúc), thay NĐ 110/2004.
- Source: [[30-2020-nd-cp]]. Atomic notes: [[cong-tac-van-thu]], [[the-thuc-van-ban-hanh-chinh]].

## [2026-06-17] refactor | Đồng bộ wiki sau batch ingest pháp luật
- Cập nhật hub [[phap-luat-vn-2025]] (bảng 4 văn bản + sơ đồ quan hệ), [[index]] (5 nguồn, 10 atomic notes).

## [2026-06-17] ingest | Luật 121/2025/QH15 — Hoạt động giám sát của QH và HĐND
- Nguồn scan 31 trang (`raw/121-qh15.signed.pdf`), đọc thị giác. Thông qua 12/12/2025 (Kỳ họp 10), hiệu lực 01/3/2026; thay Luật 87/2015/QH13 (lưu ý khác Luật 87/2025).
- Source: [[121-2025-qh15]]. Atomic note: [[giam-sat-quoc-hoi-hdnd]]. Cập nhật [[hoi-dong-nhan-dan]], hub [[phap-luat-vn-2025]], [[index]] (6 nguồn, 11 atomic notes).

## [2026-06-17] ingest | Nghị định 187/2025/NĐ-CP — Sửa NĐ 78 & NĐ 79 (chi tiết Luật BH VBQPPL)
- Nguồn scan 152 trang (`raw/VanBanGoc_187-ndcp.signed.pdf`), đọc thị giác phần điều khoản (tr.1–39); tr.40–152 là Phụ lục I–IV biểu mẫu. Ban hành & hiệu lực 01/7/2025 (Phó TT Lê Thành Long).
- Source: [[187-2025-nd-cp]]. Atomic note: [[the-thuc-vbqppl]]. Cập nhật hub [[phap-luat-vn-2025]] (thêm tầng nghị định hướng dẫn), [[index]] (7 nguồn, 12 atomic notes).
- ⚠️ Phát sinh: NĐ 78/2025 & NĐ 79/2025 (bị sửa) chưa ingest — ghi vào câu hỏi mở của hub.
- Thêm 187 vào batch OCR ([[_meta/tools/ocr_batch.py]]).

## [2026-06-17] ingest | Nghị định 78/2025/NĐ-CP — Chi tiết & hướng dẫn Luật BH VBQPPL
- Nguồn `.docx` có text (`raw/NGHI DINH SO 78.2025.NĐ-CP.docx`, ~253k ký tự), đọc trực tiếp. Hiệu lực 01/4/2025; thay NĐ 34/2016; bị NĐ 187 sửa.
- Source: [[78-2025-nd-cp]]. Cập nhật [[the-thuc-vbqppl]] (nguồn gốc = Phụ lục I NĐ 78), hub [[phap-luat-vn-2025]] (lấp mắt xích NĐ 78), [[index]] (8 nguồn).
- Còn thiếu: **NĐ 79/2025** (kiểm tra/rà soát VBQPPL).

## [2026-06-17] ingest | Nghị định 79/2025/NĐ-CP — Kiểm tra, rà soát, hệ thống hóa & xử lý VBQPPL
- Nguồn `.docx` có text (`raw/79 CHÍNH PHỦ.docx`, ~75k ký tự), đọc trực tiếp. Hiệu lực 01/4/2025; chi tiết Điều 63–64 Luật 64; bị NĐ 187 sửa.
- Source: [[79-2025-nd-cp]]. Atomic note: [[kiem-tra-ra-soat-vbqppl]]. Cập nhật hub (đủ cặp NĐ 78+79), [[index]] (9 nguồn, 13 atomic notes).
- ✅ Họ văn bản VBQPPL đã đầy đủ: Luật 64+87 → NĐ 78+79 → NĐ 187.

## [2026-06-17] lint | Kiểm tra sức khỏe wiki
- Chạy [[_meta/tools/lint.py]]: 0 link gãy thật, 0 orphan, frontmatter đủ. Báo cáo: [[lint-2026-06-17]].
- Thêm link "toàn văn OCR" vào 5 source scan (trỏ `_meta/ocr/*.ocr.txt`).
