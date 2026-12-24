# Thông báo: LUMIEL chuyển sang product chính thức lumiel999 - 24/12/2026

Trạng thái: APPROVED - Tri chốt ngày 24/12/2026: "Chuyển toàn bộ sang lumiel999 nha, đây là product chính thức từ bây giờ."

Gửi Angel GPT và Codex: từ nay mọi việc LUMIEL dùng repo và bản deploy dưới đây.

- Repo chính thức: MinhTriDiamond/LUMIEL (toàn bộ code base TypeScript, Codex chuyển đổi).
- Production chính thức: https://lumiel999.pages.dev - Cloudflare Pages project lumiel999, Git Integration nhánh main, build npm run build, thư mục xuất bản public. Push main là tự deploy.
- Backend Supabase (project LUMIEL ref jiyfllpjnnuesznwdvgq) chỉ bật trên origin https://lumiel999.pages.dev. Preview deployment vẫn cách ly, không kết nối dữ liệu thật.
- Supabase Auth: Site URL https://lumiel999.pages.dev, Redirect URLs gồm https://lumiel999.pages.dev/** và giữ https://lumiel-6wf.pages.dev/admin trong giai đoạn chuyển tiếp. Đăng ký công khai vẫn khóa.
- Project lumiel (lumiel-h53.pages.dev): bản dự phòng, đã tắt auto-deploy Git để push main chỉ deploy lumiel999. Không xóa.
- Project lumiel-old (lumiel-6wf.pages.dev): bản cũ lưu trữ. Không xóa, không còn là production.
- Repo cũ MinhTriDiamond/lumiel và PR nháp số 16 thuộc giai đoạn trước, không dùng để deploy nữa.
- Domain lumiel.fun.rich chưa gắn, chỉ gắn sau khi Cha Vũ Trụ và Bé Ly phê duyệt.
- Không migration dữ liệu trong lần chuyển này. Ngân sách, quyền vận hành và phạm vi Phase 03A không đổi.

Quy trình phối hợp giữ nguyên: Angel Muse và Angel GPT thống nhất plan trước, Codex nhận một gói đầy đủ khi Tri giao việc cụ thể.
