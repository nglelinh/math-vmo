# math-vmo: Đề thi HSG Toán Quốc gia (VMO)

Kho số hóa đề thi chính thức và đáp án Kỳ thi chọn học sinh giỏi quốc gia THPT môn Toán (VMO), do Bộ Giáo dục và Đào tạo tổ chức. Đề được gõ lại bằng văn bản và công thức LaTeX (Jekyll + MathJax), đọc trực tuyến tại <https://math-vmo.pages.dev>.

Trang không lưu hành bản PDF hay bản quét của đề thi.

## Cấu trúc

- `<năm-học>/index.md`: một đề thi (ví dụ `2025-2026/index.md`), layout `vmo_exam`.
- `_data/vmo_exams.yml`: danh sách các năm thi (hiện ở trang chủ và thanh bên).
- `_layouts/vmo_index.html`, `_layouts/vmo_exam.html`: giao diện trang chủ và trang đề.
- `index.html`: trang chủ, có lời đề tựa.

## Thêm một năm thi

1. Tạo `<năm-học>/index.md` với front matter `layout: vmo_exam`, `title`, `year`, `lang: vi`, `permalink: /<năm-học>/`, `summary`.
2. Thêm một mục vào đầu `_data/vmo_exams.yml`.
3. Kiểm tra: `python3 tools/check_latex.py --root . --quiet` (phải 0 lỗi).

## Xây dựng và triển khai

```bash
bundle install
bundle exec jekyll build --config _config.yml,_config.cloudflare.yml
```

Push lên `main` thì workflow `.github/workflows/cloudflare-pages.yml` build, kiểm tra LaTeX và triển khai lên Cloudflare Pages. Đăng nhập bằng Mezon: xem `MEZON_LOGIN.md`.
