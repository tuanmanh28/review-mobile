# Ghi chú cho Claude: dạy học review-mobile

File này để session Claude Code mới (ví dụ ở máy nhà) tiếp tục đúng chỗ đang dừng.
Cập nhật lần cuối: 2026-10-22.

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
- Mỗi buổi là một thẻ; buổi sau chỉ mở khi buổi trước được bấm "Xong". Buổi thêm theo cặp: demo + bài tập.
- Tiến độ lưu trong database của trang, doc `progress/learner`, các field:
  - `done`: buổi đã xong và ngày xong
  - `guesses`: dự đoán và ghi chú người học gõ
  - `revealed`: đáp án đã mở và số gợi ý đã xem
  - `quiz`: lựa chọn cho từng câu quiz
  Đọc doc này (ArtifactData `get`) để biết người học đang ở đâu và đoán sai chỗ nào.
- **Thêm buổi mới:** `Artifact read` URL trên để lấy HTML hiện tại, thêm phần tử vào mảng `SESSIONS` (cùng cấu trúc: `steps` P/R/I/M hoặc `tasks`, `quiz` 6 câu, `kotlin`), bỏ dòng tương ứng trong mục "Sắp tới", rồi publish lại **đúng URL đó** để giữ tiến độ. Chạy thử các đáp án khó bằng `swift` trước khi đăng.
- Chỉ thêm buổi tiếp theo khi người học đã xong buổi hiện tại.

## Tiến độ (2026-10-22)

| Buổi | Nội dung | Trạng thái |
|---|---|---|
| 1 | D01 Optional | ✅ xong, quiz 6/6 |
| 2 | Ex01 Optional | ✅ xong cả 3 hàm, quiz 6/6 |
| 3 | D02 extension | vừa thêm, chưa học |
| 4 | Ex02 extension | vừa thêm, chưa học |
| 5–16 | D03 struct … D08 generics, Ex03 … Ex08 | chưa tạo trên trang |

Những chỗ đã giải thích thêm ngoài trang:
- `Double.init` là tham chiếu tới hàm khởi tạo; `raw.flatMap(Double.init)` ≈ `raw.flatMap { Double($0) }` ≈ Kotlin `String::toDoubleOrNull`.
- `Double??` (Optional lồng): `map` bọc thêm một lớp, `flatMap` làm phẳng. Kotlin không có kiểu lồng này.
- `String?` vẫn 16 byte nhờ spare bits. Người học từng nghĩ là "1 byte Optional + 15 byte String", đã sửa.
- Regex `range(of: #"^…$"#, options: .regularExpression) != nil`: raw string `#"…"#`, `^`/`$` bắt khớp cả chuỗi; Kotlin `matches` luôn khớp cả chuỗi.
- Một lần Xcode hiện dấu ✗ cũ ở `parseBid("-1.2")` dù code đúng: nhắc ⌘S rồi chạy lại riêng test đó.

## Repo và máy

- Ba repo GitHub của tài khoản `tuanmanh28`: `review-mobile` (thư mục này), `review-mobile-ios` → `ios/`, `review-mobile-android` → `android/`. `ios/` và `android/` bị `.gitignore` của repo này bỏ qua.
- Chạy một test bằng dòng lệnh (trong `ios/`):

  ```bash
  xcodebuild test -project MobileLearning.xcodeproj -scheme MobileLearning -destination 'platform=iOS Simulator,name=iPhone 17' -only-testing:MobileLearningTests/Ex02ExtensionTests/test_2_1_compactString
  ```

- Máy công ty dùng host SSH `github-personal` và cấu hình git riêng cho `~/StudioProjects/personal/`. Máy khác nếu chỉ có tài khoản GitHub cá nhân thì dùng `git@github.com:tuanmanh28/...` bình thường.
- Commit trong các repo này dùng tên `tuanmanh28` và email `124643778+tuanmanh28@users.noreply.github.com`.
