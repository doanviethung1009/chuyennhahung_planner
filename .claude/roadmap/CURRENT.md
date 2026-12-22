# Bảng điều khiển — Chuyện Nhà Hưng

Roadmap: [`PHASES.md`](PHASES.md) · Tồn đọng: [`backlog.md`](backlog.md) · Deploy: [`DEPLOY-STATUS.md`](DEPLOY-STATUS.md)

Cập nhật: 2026-12-22, đối chiếu `main` @ `64b0a4f` (merge #252 ngày 2026-12-01); giữ quyết định core-first. Lần trước: 2026-11-21, `47d9a76` sau #208.

## Nguồn chính cho từng loại trạng thái
| Cần biết | Xem |
|---|---|
| Phase nào, tiến độ | `PHASES.md` (bảng Tổng quan, một dòng mỗi phase) |
| Đang làm gì, kế tiếp | file này |
| Việc tồn đọng theo ID | `backlog.md` |
| Đã deploy chưa | `DEPLOY-STATUS.md` |
| Một batch/task xong chưa | dòng `State:` đầu contract trong `.claude/contracts/` |
| Bằng chứng | PR, `.claude/contracts/handoff/`, `.claude/reports/` |

## Hiện tại

**Đối chiếu Native 2026-12-22 (bổ sung lên checkpoint 21/11):** GitHub main `64b0a4f`, các check `build`, `e2e`, `verify`, `plan`, `deploy` đều success ở SHA đó. Đây là bằng chứng GitHub, không phải xác minh production/host hay mọi cổng acceptance.

- **WEB-3 đã có code** (#216, `4810f6d`, 14 smoke Playwright theo ADR 0032); CI e2e main success. Không ghi WEB-3 chưa triển khai nữa; kiểm lại phạm vi trên SHA mới, smoke manual, security/QC và CORE-8 vẫn NOT RUN trong lượt này.
- **Phase 04/05:** member map trong My Trips (ADR 0031, #210), hardening share map #212, My Trips tabs/search/filter/sort #243/#244/#250, view mặc định và archive E2E #241. #216 thêm smoke core. Giữ Phase 04 Partial: trip route map P04-3 khác member map; Owner cần quyết định đúng phạm vi. Không đánh dấu P05-7..11 done toàn bộ chỉ vì title PR.
- **Phase 07:** P07-20 có CORE-11 #189 theo checkpoint trước; #245 dashboard nối reports/restrictions/content/integrity, #247 place draft/published/archived (ADR 0035 accepted #249), #251 destination selector, #252 lỗi tạo place/slug. Phase 07 còn In progress, P07-21/MFA và kiểm bảo mật/luồng quản trị mới cần đối chiếu. #254 mở, conflict, phụ thuộc #253 đóng không merge; #252 đã xử lý phần lỗi/slug liên quan. Rà diff và tái hiện phần số tiếng Việt còn thiếu trước khi đề nghị đóng hoặc rebase; không merge #254 mù.
- **Phase 10:** 10.1–10.7 Done theo contract, gần đóng nhưng không coi CI là /sec-check hoặc /qc-check. Public story/review allow-lists #221/#223 đã merge; member-map hardening #212 đã merge, độc lập security sau sửa và nginx/dev smoke vẫn cần bằng chứng. Phase 11 Designed (ADR 0025/P11-D1/D2 cần Owner chốt), không tự mở phase.
- **WEB/UX:** #232 ghi nhận kiểm UXS-0 (một số B còn NOT RUN), #236 loading/error, #240 navigation, #222 reference 34 tỉnh và #225/#228/#231/#234 lọc theo tỉnh, ADR 0034 accepted #235. Không đưa vào “Core Product Complete” khi chưa tái đánh giá CORE-8.
- **Next (đề xuất, Owner review):** 1) đồng bộ bằng chứng và rà #254; 2) kiểm quyền/unpublish/archive P07-21, member-map token và publish status; 3) WEB-3 smoke latest/dev, QC/security và chạy lại CORE-8; 4) nếu đủ gate, đánh giá đóng 07/10, hỏi D10/P11-D1/D2 và P04-3; 5) Phase 09 backup/restore, Terms, secrets, data thật, target deployment/rollback. Phase06/08(media thật, analytics)/12–15 giữ deferred, không triển khai AI/affiliate/social/production trong công việc docs này. Bảo mật/sao lưu có thể chuẩn bị sớm, không làm thao tác phá hủy.

**Lịch sử checkpoint 21/11 (giữ để đối chiếu; các ghi nhận WEB-3/P07-20 cũ được thay bởi phần bổ sung phía trên):**
- **Ưu tiên (chủ dự án chốt 2026-11-18): hoàn thiện chức năng lõi trước** — UI, API, Database, CMS, Data và các luồng end-to-end. **DEFERRED:** Phase 06 (AI Planner, Affiliate), P08-4 (Analytics), Phase 12, 13 (Vlog), 14 (Social Engagement), 15; media P08-1..3/P07-18 hoãn tới khi có ảnh thật. Phase ID và phạm vi giữ nguyên. P10-7 (sao lưu) và D5 Terms vẫn thuộc Phase 09.
- **Phase đang làm:** Phase 07 (admin workspace: phần code xong, còn MFA hoãn và các việc nhỏ P07-20/21) + Phase 10 gần đóng, chưa đóng; Phase 11 được giữ; chuẩn bị CORE-8.
- **Batch hiện tại (Phase 10):** không có batch code nào đang chạy; 10.1–10.7 DONE (`.claude/contracts/phase10-index.md`). **Batch 10.8 bị bỏ** (2026-11-18).
- **Thứ tự lõi và hợp đồng từng session:** [`core-completion-index.md`](../contracts/core-completion-index.md). **Đã xong trên `main` (đến 2026-11-20):** CORE-0 đến CORE-7, P07-22 (PR #162–#173); WEB-1 `/places` (#176); báo cáo CORE-8 (#177); CORE-9 `place_in_use` (#179); CORE-10 nút xóa place (#184); CORE-11 bảo mật (#189, = P07-20); CORE-12 UI/a11y (#190); CORE-14, 16 bản đồ (#191, #195, #196); CORE-15 CTA story (#192, chỉ seed); DEST-1 điểm đến mới (#178); places API/projection/load (#185, #186, #187). **Kết luận CORE-8 (2026-11-19):** Core Product Complete **chưa đạt** (qc BLOCKED vì D-1); D-1 và hầu hết phát hiện đã sửa sau đó. **Thêm (2026-11-20):** WEB-2 = P04-4 `/trip-templates` (PR #203, #205); **member map** — bản đồ riêng `/my-map` và chia sẻ qua token (ADR 0029, 0030; PR #201, #204, #206, #208; migration 0016) — chưa có ID backlog, owner gán và quyết có thuộc P04-3 không; **`/sec-check` chưa chạy** cho phần chia sẻ qua token (XL, link mang quyền đọc), owner còn quy tắc nginx và kiểm dev VM. **Chưa xong:** WEB-3 (Playwright E2E), smoke trình duyệt lại (admin 768/1280, EN, member qua giao diện), `/qc-check` và `/sec-check` chạy lại trên `main` mới. Việc nhỏ còn mở: P07-21, dòng "ID do owner gán" (Archive → Restore → Permanent Delete), CTA của story gốc trên môi trường đã seed (CORE-15 phương án B), nội dung seed DEST-1 cần owner xem lại.
- **Phase 11:** ADR 0025 đã merge (PR #141) nhưng còn **Proposed**; chặn bởi P11-D1 và P11-D2.

Chi tiết Phase 10, điều kiện đóng và lịch sử Phase 05 ở bên dưới.

---

# Phase 10: Community Foundations (GẦN ĐÓNG, CHƯA ĐÓNG)


Roadmap đầy đủ: [`PHASES.md`](PHASES.md) · Tồn đọng: [`backlog.md`](backlog.md) ·
Deploy: [`DEPLOY-STATUS.md`](DEPLOY-STATUS.md)

- **Trạng thái:** **Gần đóng — chưa đóng.** `main` @ `5b755d1`. Không đánh dấu Done cho tới khi đủ điều kiện đóng bên dưới.
- **Đã merge:** PR #112, #115, #117, #122, #126, #129, #132, #136 (batch 10.1–10.7); migration `0010`–`0014`; [ADR 0019](../../docs/adr/0019-community-foundation.md) và [ADR 0024](../../docs/adr/0024-guest-identity-privacy.md) Accepted. Ngoài contract: #137 (giới hạn review khách 10/giờ + sự kiện `guest_limit`), #138 (tên địa điểm + nhãn `guest_limit` trong admin), #139 (staff ẩn danh hóa review khách theo yêu cầu xóa dữ liệu).
- **Review độc lập 2026-11-17:** `/sec-check` PASS_WITH_WARNINGS, `/qc-check` PASS_WITH_WARNINGS, không BLOCKED. Cổng đóng góp đã mở nên W1/W2 mức Medium đang có hiệu lực — chi tiết ở `backlog.md` (mục Phase 10).
- **Phase kế tiếp:** **Phase 11 — Member Profiles & Creator Terms**; ADR 0025 đã merge vào `main` (PR #141) nhưng Status vẫn **Proposed**.
- **Deploy:** chỉ dev VM (192.168.100.140); chưa có production — xem `DEPLOY-STATUS.md`.

## Điều kiện đóng Phase 10 (chưa đủ)

1. Đồng bộ tài liệu với thực tế — chính PR `docs/phase10-roadmap-sync`.
2. W1 và W2: đã sửa và merge ở PR #143 (`9f27432`); chạy lại `/sec-check` cho phần này là khuyến nghị, hiện NOT RUN.
3. Smoke có đăng nhập — **gần đủ** (2026-11-18, admin1): hàng đợi admin, UI 375/768/1280, báo cáo lập→resolve→gỡ, cổng Terms chặn rồi cho phép + UI Terms 3 độ rộng, chuyến request→approve→remove (audit đủ) đều PASS. NOT RUN: bộ đếm limiter qua restart (cần restart app trên VM), view restrictions chi tiết. Chờ chủ dự án restart-test hoặc chấp nhận NOT RUN.
4. Việc của chủ dự án: P10-7 (sao lưu, `metadataBase`, HSTS), D10; D5 (text Terms) **DEFERRED → Phase 09 P09-6** (chủ dự án 2026-11-18; DEV dùng Terms `2026-11-16`, chưa phải bản pháp lý cuối; không phải Done); rủi ro lời hứa xóa khóa khách 30 ngày chưa đúng hoàn toàn với code ghi ở P09-7; thêm `GUEST_KEY_SECRET=` vào `deploy/.env.example` (kiểm 2026-11-17: chưa có trên `main`).
5. Về #139: chủ dự án đã chốt "xóa hết" (2026-11-17); task xóa `reports.note`/số sao gốc **xong ở PR #150** (+ test bổ sung #149).

---

# Phase 05: Story → Planner, My Trips & Sharing (ĐÃ ĐÓNG 2026-11-16 — lịch sử)

- **Trạng thái:** **Done** — đóng 2026-11-16 (sec PASS_WITH_WARNINGS, qc PASS với gaps; không BLOCKED). Cảnh báo ở backlog P05-7..P05-11.
- **Cập nhật (lúc đóng):** 2026-11-16, kiểm trên `main` @ `e362aea`; chủ dự án chốt khuyến nghị Q1–Q12 của `.claude/contracts/community-platform-audit.md`.
- Ghi chú lúc đóng: "Phase kế tiếp: Phase 10 + phần còn lại của 07" — nay Phase 10 đã gần đóng (xem trên).

## Đã ship (có bằng chứng) — Phase 05

| Hạng mục | Bằng chứng |
|---|---|
| ADR 0005 Accepted | `docs/adr/0005-trip-sharing-and-story-cloning.md` |
| Story → template link + section "Lịch trình thực tế" | `src/content/stories.ts`, `src/app/[locale]/stories/[slug]/page.tsx` |
| `/trip-setup`, `/sign-in`, `/my-trips`, `/my-trips/[id]`, `/shared/[token]` | `src/app/[locale]/**`, `src/components/planner/*` |
| Duplicate, planningStatus, share/rotate/revoke, public read | `src/app/api/planner/[id]/**`, `src/app/api/shared/[token]` |
| Rate limiter, `rate_limited` 429 | `src/server/rate-limit.ts`, `tests/rate-limit.test.ts` |
| Open-redirect guard | `src/lib/return-to.ts`, `tests/return-to.test.ts` |
| Feature doc song ngữ | `docs/features/follow-hung-footsteps.md` + `.vi.md` |
| PR | #23, merge 2026-11-09 |
| Thu hồi share link khi archive; restore về private | PR #27 (`fix/revoke-share-on-archive`) |

Kiểm tra: xem PR của branch này (typecheck, lint, test chạy lại khi cập nhật).
CI trên `main` @ `124868e`: **success** (typecheck, lint, test, build).

### Tiêu chí đóng Phase 05 (còn 2, 3)

1. **Kiểm thủ công trên trình duyệt** — luồng ẩn danh → tùy chỉnh → lưu → đăng nhập →
   khôi phục nháp → lưu trip → share → mở link ở cửa sổ riêng tư; 375/768/1280px.
   Contract tiêu chí 16. Trạng thái: ✅ **đạt** — 2026-11-10, dev server local, tài khoản
   test. Story → `/tao-chuyen-di` → lưu ẩn danh → `/dang-nhap?returnTo=…` → đăng nhập →
   nháp được khôi phục → lưu → `/chuyen-di-cua-toi/[id]` (có ghi nguồn story) → bật
   "unlisted" → `/chia-se/[token]` mở không cookie: 200, `noindex`, `no-referrer`; token
   sai → 404. 375/768/1280px: một `<h1>`, không tràn ngang. **Tìm và sửa một lỗi:** ô
   ngân sách có `step={100000}` nên trình duyệt chặn gửi với giá trị mặc định 750000 —
   đổi thành `step={1}` (`src/components/planner/trip-setup-form.tsx`). Chưa kiểm: bản EN,
   cửa sổ riêng tư thật (dùng curl không cookie thay thế).
2. **`/sec-check`** — public read không xác thực, xử lý token, rate limiter, open
   redirect. Trạng thái: ✅ **PASS_WITH_WARNINGS** (2026-11-16, đọc code tĩnh, chưa kiểm runtime). `npm audit --omit=dev`: 0 lỗ hổng. Cảnh báo: W1 `clientKey` tin hop XFF đầu (thấp-trung bình), W2 prune O(n) khi đầy key, W3 `shareToken` plaintext → backlog P05-7..P05-9.
3. **`/qc-check`** — phase XL. Trạng thái: ✅ **PASS với gaps** (2026-11-16). `typecheck` PASS, `lint` PASS, `test` PASS (62 file, 871 passed, 30 skipped — 2 suite Postgres); `build` NOT RUN. Gap: thiếu test render story/`/shared` limited/sitemap, nút 44px chưa kiểm từng cái → P05-10, P05-11.
4. **Test cho các bảo đảm độc lập của clone:** ✅ `tests/planner-clone-independence.test.ts`
   — trip không đổi khi template bị sửa/rút/xóa; không chia sẻ object (template đóng
   băng sâu, sửa tại chỗ hai chiều); purge trip không đụng template và vẫn clone lại được.
5. **Đồng bộ tài liệu đã cũ:** ✅ xong. `CLAUDE.md` quy tắc 6 sửa ở PR #24; contract đã
   ghi `State: IMPLEMENTED (merged PR #23)`; `.claude/rules/03` §6 sửa ở branch này.
   Còn lại: contract → `DONE` khi 2–3 xong hoặc được chủ nhà chấp nhận rủi ro (P05-5).

Khi 1–5 xong (hoặc chủ nhà chấp nhận rủi ro bằng văn bản cho mục 2–3), chuyển Phase 05
sang `Done` trong `PHASES.md` và mở Phase 07 ở file này.

### Ngoài phạm vi Phase 05 (không làm ở đây)

Gallery trip public; identity provider thật/đăng ký; Planner map; AI; SQL; nháp ẩn danh
phía server; editor lịch trình đầy đủ (thuộc Phase 04); `/plan-your-trip`; tour redirect.

### Việc đang song song ở nơi khác

- ADR 0006 và `tests/client-boundary.test.ts` đã merge (PR #25). Nhãn "Phase 06" cho
  Admin Portal đã đổi thành **Phase 07** ở ADR 0006, `docs/architecture.*` và addendum
  contract (branch này) — P07-R0 xong khi branch này merge.
- `chore/upgrade-vitest-5` đã merge (PR #22).

### Chuẩn bị mở Phase 07 (song song, không chờ 05 đóng)

- [x] P07-R0 — ADR 0006 đã commit, nhãn phase đã đổi.
- [ ] P07-D1 — **chủ nhà trả lời:** nhà cung cấp danh tính, ai là admin, MFA cho `admin`.
- [ ] P07-D2 — ADR 0006 → Accepted (sau 05 đóng + D1).
- [ ] D1 trong `DEPLOY-STATUS.md` — chủ nhà chọn nơi chạy (ảnh hưởng thời điểm cần SQL).

### Quyết định đã chốt 2026-11-16

Chủ dự án chốt khuyến nghị: Q1 giữ review hiện ngay (ADR 0014); Q2 Journal/Blog/Vlog duyệt trước, comment hiện ngay + report + hold; Q3 thứ tự Phase 10–15 và 10-S0; Q4 chạy sec/qc để đóng 05; Q5 xác nhận đáp án khuyến nghị ADR 0015; Q6 audit log trước, MFA hoãn; Q7 embed YouTube trước, chưa upload; Q8 chủ nhà xác nhận Terms/contact; Q9 chủ nhà cung cấp chính sách riêng tư; Q10 sửa sao lưu/`metadataBase`/HSTS trước UGC mới; Q11 đổi nhãn Stage 8/9; Q12 xác minh rate-limit store chung.

Các quyết định cần hành động bên ngoài (chủ nhà cấp dữ liệu, ADR, sửa `docs/`) chưa xong — xem backlog `P10-*`.
