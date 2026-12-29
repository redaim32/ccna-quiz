# CCNA 200-301 Question Practice

Static, mobile-friendly quiz website generated from the user-provided `Dump200-301_14_5_2026 (1).pdf`.

## Features
- 1,242 questions retained in original order.
- Answer reveal only after clicking Check / Show solution.
- Multi-answer selection, explanation display, progress saved in browser localStorage.
- Search and question jump, filters for all/unseen/wrong.
- PWA cache for offline use after the first successful load.
- Known answer-key corrections applied to Q9, Q22, Q410, Q494, Q665, Q915, Q1003, Q1169, with correction notes; caveats for Q19, Q659, Q883.

## Limitations
- The source PDF has 127 drag/drop or simulation-style questions without ordinary A-E choices; their original interactive widgets are not recreated.
- Exhibits and embedded diagrams are not extracted into this version. Questions that reference exhibits or image-only options show a warning; consult the original PDF for those visuals.
- The remaining answer keys and explanations are carried over from the source PDF and are not all independently verified.

## Publish with GitHub Pages
1. Create/connect a GitHub account.
2. Push these files to a repository.
3. In repository Settings → Pages, select Deploy from a branch, branch `main`, folder `/root`.
4. Open the published `https://<username>.github.io/<repository>/` URL.

Note: GitHub Pages is public. Anyone with the URL can view and download the question bank in `questions.json`.


## Bản dựng đầy đủ có PDF gốc đã hiệu chỉnh

Website chứa `questions.json` (1.242 câu theo thứ tự) và file `CCNA_200-301_Dump_with_Verified_Corrections.pdf` (998 trang: 996 trang dump gốc + 2 trang phụ lục hiệu chỉnh). PDF được giữ nguyên để người học xem tất cả hình minh họa, topology, Exhibit, bảng biểu và dạng câu hỏi tương tác đặc biệt không thể tái tạo bằng giao diện trắc nghiệm. Trên website chọn **Mở PDF đầy đủ** hoặc mở phần xem PDF nhúng.

Khi cập nhật GitHub Pages, tải lên cả file PDF cùng các file website ở thư mục gốc.
