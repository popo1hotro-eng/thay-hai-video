# Web tải video Thầy Hải (không dùng R2)

Kiến trúc sếp chốt 2027-01-01: **GitHub + Cloudflare, không R2**.

- Mã web: `site/index.html` (danh sách 373 video, tìm kiếm, nút Tải MP4,
  nút chép caption+hashtag, đánh dấu đã tải bằng localStorage).
  Đẩy file này lên repo `popo1hotro-eng/thay-hai-video` (thư mục gốc).
- Video: 373 file MP4 V2 (~3,14GB, mỗi file ≤8,8MB) để ở **GitHub Releases**,
  chia 8 lô: `videos-001-050`, `videos-051-100`, ..., `videos-351-373`.
  Link tải dạng:
  `https://github.com/popo1hotro-eng/thay-hai-video/releases/download/<tag>/<file>.mp4`
  (index.html đã gắn sẵn đúng link này cho từng video).
- Web chạy trên Cloudflare Pages `thay-hai-video.pages.dev`:
  nối Pages với repo GitHub (nhánh main, build command trống, output `/`)
  hoặc Direct Upload thư mục chứa index.html.

## QUAN TRỌNG: repo Public hay Private?
Repo **Private** thì link tải asset Releases bắt đăng nhập GitHub mới tải được,
trên điện thoại bấm Tải MP4 sẽ bị chặn/đòi login. Muốn bấm là ra video ngay
thì repo phải **Public** (ai có link cũng tải được video).
Cần sếp chốt điểm này trước khi tạo repo.

## Chạy upload Releases
1. Sếp bấm Create repository `thay-hai-video` (trang đã mở sẵn) +
   chọn repo trong GitHub App (meta-muse-ai).
2. Đăng nhập gh CLI trên máy Rio: `gh auth login`
   (GitHub.com → HTTPS → Login with a web browser, sếp nhập mã xác nhận).
   Lý do cần gh: connector GitHub hiện tại không có công cụ tạo Release /
   upload release asset.
3. `python3 upload_releases.py` — resume được qua `upload_state.json`,
   cuối chạy tự đếm asset thật trên GitHub (mục tiêu 373/373).
4. Push `site/index.html` lên repo, deploy Pages, tải thử đầu/giữa/cuối.

Dữ liệu: `videos.json` = manifest 373 video kèm downloadUrl thật.
Không dùng R2, không chi tiền, không tự đăng TikTok.
