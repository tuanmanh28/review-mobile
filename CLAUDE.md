# Ghi chú cho Claude: dạy học review-mobile

File này để session Claude Code mới (ví dụ ở máy nhà) tiếp tục đúng chỗ đang dừng.
Cập nhật lần cuối: 2026-10-29.

## Người học

- Lập trình viên Android, đã quen Kotlin; đang học **Swift/iOS**. Trả lời bằng **tiếng Việt**.
- Dễ bị ngợp khi có quá nhiều thứ cùng lúc. Mỗi lần chỉ đưa **một việc**, mỗi buổi khoảng 20–30 phút.
- Tập trung vào repo `ios/`. Kotlin (`android/`) chỉ dùng làm điểm tựa để so sánh, không bắt làm bài bên Android.

## Cách dạy: PRIMM

Predict → Run → Investigate → Modify → Make.

- **Predict:** hỏi đoán output *trước*; chưa nói đáp án khi người học chưa đoán.
- **Run:** chạy đúng một hàm trong `MobileLearningTests/Lesson01/DemoTests.swift` (◇ cạnh tên hàm, xem Console ⇧⌘Y).
- **Investigate:** câu hỏi "vì sao", nhất là chỗ Swift khác Kotlin.
- **Modify:** sửa vài dòng trong demo, đoán lại, chạy lại (⌃⌥⌘G), rồi ⌘Z.
- **Make:** điền `TODO` trong `Exercises/`, mỗi lần chạy **một** hàm test. Gợi ý từng bước; chỉ trỏ tới `Solutions/` khi bí quá 15 phút.
- Kết thúc mỗi buổi có quiz trắc nghiệm 6 câu.

## Trang học "Lộ trình Swift"

- Link: https://claude.ai/artifact/VuB46Lgis6HLyCHgaWENdu (tài khoản Claude công ty, chỉ chủ sở hữu mở được).
- Mỗi buổi là một thẻ; buổi sau chỉ mở khi buổi trước được bấm "Xong". Buổi thêm theo cặp: demo + bài tập. Mỗi buổi có field `lesson` (mặc định 1); tên bài nằm trong object `LESSONS`, các bài chưa soạn trong mảng `LATER`.
- Tiến độ lưu trong database của trang, doc `progress/learner`, các field:
  - `done`: buổi đã xong và ngày xong
  - `guesses`: dự đoán và ghi chú người học gõ
  - `revealed`: đáp án đã mở và số gợi ý đã xem
  - `quiz`: lựa chọn cho từng câu quiz
  Đọc doc này (ArtifactData `get`) để biết người học đang ở đâu và đoán sai chỗ nào.
- **Thêm buổi mới:** `Artifact read` URL trên để lấy HTML hiện tại, thêm phần tử vào mảng `SESSIONS` (cùng cấu trúc: `steps` P/R/I/M hoặc `tasks`, `quiz` 6 câu, `kotlin`), bỏ dòng tương ứng trong mục "Sắp tới", rồi publish lại **đúng URL đó** để giữ tiến độ. Chạy thử các đáp án khó bằng `swift` trước khi đăng.

## Tiến độ (2026-10-29)

Trang có 27 buổi: Bài 01 (s1–s16, Ngôn ngữ) và Bài 02 (s17–s27, Quản lý bộ nhớ, field `lesson: 2`).

| Buổi | Nội dung | Trạng thái |
|---|---|---|
| s1–s2 | D01 / Ex01 Optional | ✅ xong, quiz 6/6 cả hai |
| s3 | D02 extension | đang học (đã đoán phần Predict) |
| s4–s16 | Ex02 … D08 / Ex08 | có trên trang, chưa học |
| s17–s27 | Bài 02: D01 ARC … D06 tìm leak, Ex01–Ex05 | có trên trang, chưa học |

Bài 03–08 (vòng đời, threading, concurrency, structured concurrency, reactive stream, background) theo syllabus của team. Bài 03, 04, 07, 08 chưa soạn.

## Chuẩn bị sharing "Structured concurrency" (2026-11-30)

Người học (TuanTM) trình bày cùng DuongLP buổi sharing 2 tiếng ngày 3/12/2026, tạm gác lộ trình s3… để chuẩn bị. Người nghe là **cùng nhóm** với buổi "Concurrency trong Android và iOS" ngày 23/11/2026 (video private trên kênh iKame L&D: `_HwkWo8EiMA`). Buổi đó đã nói kỹ phần nền (lock, CAS, suspend, continuation, MainActor), nên phần Bài 05 chỉ ôn 10 phút.

- Bài 05 bản thu gọn: `ios/MobileLearning/Lessons/Lesson05/` (4 demo async), test `Lesson05DemoTests`.
- Bài 06: `ios/MobileLearning/Lessons/Lesson06/` (5 demo), test `Lesson06DemoTests`. Kiểu chung `AsyncDemo` ở `App/AsyncDemo.swift`.
- `ios/Lesson06Sharing/`: `OUTLINE.md` (dàn ý 2 tiếng), `HOC_TRUOC.md` (5 buổi Predict/Run), `GHI_CHU_RIENG.md` (nhận xét buổi trước, không chiếu), `swift6/check.sh` (cùng snippet: Swift 5 im lặng, Swift 6 báo lỗi).
- **Deck trình bày:** https://claude.ai/artifact/EpajG3M6Zc5txCvwBr1HHk (Slides, 47 slide, design system IResources nền tối). Lời thoại đầy đủ nằm trong ghi chú từng slide. `KICH_BAN.md` là kịch bản theo slide, sinh từ deck.
- Lúc trình bày **chỉ chiếu slide**, không chuyển sang Xcode/Terminal: code và output thật đặt sẵn trên slide, bấm để hiện. `swift6/run_race.sh` chạy thật đoạn data race ở Swift 5 (ra 995–999).
- Deck đang được làm lại từng phần theo khuôn: tiêu đề là một câu, code Kotlin trái / Swift phải, một sơ đồ cây task, dòng chốt “Android / iOS”; mỗi phần có slide mở bằng câu hỏi; không dùng nhãn cam trên tiêu đề, không có slide bảng dịch. Cả 9 phần đã làm theo khuôn mới. Ngày 2/12 đã sửa theo 25 bình luận của TuanTM và DuongLP (bỏ recap, actor-result, main-version, s6-migrate, summary; thêm slide cancel-check), còn 47 slide, khoảng 94 phút nội dung. Các bình luận chưa được đánh dấu xong: người học muốn tự xem lại rồi mới đóng. Bản sao file slide nằm ở `ios/Lesson06Sharing/deck-src/project/` và là bản gốc để sửa tiếp (các script part1.py … part5_8.py, openers.py đã cũ so với các slide sửa ngày 2/12; fix_comments.py ghi lại các thay đổi đó). Sau khi đổi thứ tự hay lời thoại: chạy timing.py rồi kichban.py trong thư mục deck-src. File chạy thử đoạn group làm mất lỗi: `ios/Lesson06Sharing/playground/GroupDropsError.swift`.
- Người học muốn: tiếng Việt tự nhiên, có code trên slide đủ ngữ cảnh, có animation minh họa, có phần “dùng khi nào / nên và tránh”, không ghi tên test ở chân slide.
- Người học chưa bắt đầu `HOC_TRUOC.md`. Bài 05–06 và `Lesson06Sharing/` đã commit, push lên `review-mobile-ios` ngày 2/12 (56ddc6c).

Trang tóm tắt để ôn: **Sổ tay Swift ↔ Kotlin** https://claude.ai/artifact/S4P6R1cN5R96sZJF35ex8N (tab `#bai1`, `#bai2`).

Những chỗ đã giải thích thêm ngoài trang:
- `Double.init` là tham chiếu tới hàm khởi tạo; `raw.flatMap(Double.init)` ≈ `raw.flatMap { Double($0) }` ≈ Kotlin `String::toDoubleOrNull`.
- `Double??` (Optional lồng): `map` bọc thêm một lớp, `flatMap` làm phẳng. Kotlin không có kiểu lồng này.
- `String?` vẫn 16 byte nhờ spare bits. Người học từng nghĩ là "1 byte Optional + 15 byte String", đã sửa.
- Regex `range(of: #"^…$"#, options: .regularExpression) != nil`: raw string `#"…"#`, `^`/`$` bắt khớp cả chuỗi; Kotlin `matches` luôn khớp cả chuỗi.
- Một lần Xcode hiện dấu ✗ cũ ở `parseBid("-1.2")` dù code đúng: nhắc ⌘S rồi chạy lại riêng test đó.

## Repo và máy

- Ba repo GitHub của tài khoản `tuanmanh28`: `review-mobile` (thư mục này), `review-mobile-ios` → `ios/`, `review-mobile-android` → `android/`. `ios/` và `android/` bị `.gitignore` của repo này bỏ qua.
- Bài 02 iOS: test demo ở `MobileLearningTests/Lesson02/Lesson02DemoTests.swift`, kiểu bài tập nằm trong namespace `L02`. Bài 02 Android: package `lesson02`, test GC dùng helper `awaitCleared` trong `GcTestSupport.kt`.
- Chạy một test bằng dòng lệnh (trong `ios/`):

  ```bash
  xcodebuild test -project MobileLearning.xcodeproj -scheme MobileLearning -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:MobileLearningTests/Ex02ExtensionTests/test_2_1_compactString
  ```

- Máy công ty dùng host SSH `github-personal` và cấu hình git riêng cho `~/StudioProjects/personal/`. Máy khác nếu chỉ có tài khoản GitHub cá nhân thì dùng `git@github.com:tuanmanh28/...` bình thường.
- Commit trong các repo này dùng tên `tuanmanh28` và email `124643778+tuanmanh28@users.noreply.github.com`.
