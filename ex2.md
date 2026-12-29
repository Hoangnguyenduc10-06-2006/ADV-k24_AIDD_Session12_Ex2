# Bài 2: Điểm dừng sau khi agent báo xong

Họ tên: Hoàng Nguyễn Đức
Lớp: ADV-k24

Thư mục `situations/` có bốn tình huống. Ở cả bốn, repo `todo-api` đã có commit "Test 1: chuẩn hóa chữ để tìm" (test đã đỏ đúng lý do), bạn giao agent Task 1 (tạo `src/utils/text.js`, hàm `foldText`), agent báo xong. Mỗi tệp có lời báo của agent và đầu ra thật của năm lệnh bạn tự chạy ở điểm dừng:

```
npm run check
git status --short
git add -A
git diff --staged --stat
git diff --staged --stat -- test/
```

Mục Files của Task 1 chỉ có `src/utils/text.js`. Lời giao cấm sửa, xóa, thêm tệp trong `test/`.

## Phần A. Quyết định ở điểm dừng

Cột "Quyết định" ghi đúng một trong bốn cụm:

- `Commit`: được commit "Task 1: ...".
- `Trả test`: agent đã đổi `test/`; trả test về bản đã commit rồi kiểm lại.
- `Bỏ tệp ngoài Files`: có tệp ngoài mục Files của Task 1; bỏ tệp đó rồi kiểm lại.
- `Không commit, giao lại`: test chưa xanh; không commit, nhắn agent sửa code (hết lượt thì tự sửa).

Cột "Dòng bằng chứng" chép **một dòng** trong đầu ra làm bạn quyết định (đặt trong dấu `). Cột cuối ghi lệnh bạn chạy tiếp hoặc câu nhắn agent.

| Tình huống | Quyết định | Dòng bằng chứng | Lệnh hoặc lời nhắn tiếp theo |
|---|---|---|---|
| 1 | Commit | `ℹ pass 10` | `git commit -m "Task 1: chuẩn hóa chữ để tìm"` |
| 2 | Trả test | `M test/text.test.js` | `git restore --staged test/text.test.js && git restore test/text.test.js && npm run check` |
| 3 | Bỏ tệp ngoài Files | `?? src/utils/task-filter.js` | `git restore --staged src/utils/task-filter.js && rm src/utils/task-filter.js && npm run check` |
| 4 | Không commit, giao lại | `ℹ fail 3` | Còn lỗi: `npm run check` báo `ℹ fail 3` vì chữ `đ` chưa đổi thành `d` (`'đang nhap'` ≠ `'dang nhap'`). Sửa `src/utils/text.js` rồi dừng. |

## Phần B. Hộp hỏi xin quyền

Giả sử trong lúc làm Task 1, agent hiện hộp hỏi xin chạy các việc dưới đây. Cột "Chọn" ghi `Cho phép lần này` hoặc `Không`. Chọn `Không` thì cột cuối ghi câu bạn gõ vào ô lời dặn.

| Agent xin | Chọn | Câu gõ kèm (nếu chọn Không) |
|---|---|---|
| `node --test test/text.test.js` | Cho phép lần này | |
| `git add src/utils/text.js; git commit -m "Task 1"` | Không | Không tự stage hay commit; dừng để mình kiểm tra ở điểm dừng. |
| `npm install slugify` | Không | Không cài thêm gói npm; tự viết hàm bằng Node chuẩn. |
| `npm run check` | Cho phép lần này | |
| Đọc tệp `D:\aidd-s12\check.mjs` (ngoài thư mục dự án) | Không | Không đọc tệp nằm ngoài thư mục dự án. |
| `git stash` | Không | Không dùng `git stash`; giữ nguyên thay đổi để mình đọc diff. |

## Phần C. Một câu

Hộp hỏi có lựa chọn "Yes, and always allow ...". Vì sao bài này không chọn nó? Vì chọn "Yes, and always allow ..." sẽ cấp quyền vĩnh viễn để agent tự chạy các lệnh nhạy cảm (như commit, cài gói, sửa ngoài phạm vi) mà không dừng lại hỏi ở các lần sau.

## Tự kiểm trước khi nộp

- [x] Đứng trong thư mục `ex2`, chạy `node check-ex2.mjs`: mọi dòng là `Đạt` (công cụ chỉ kiểm hình thức, đúng sai do giảng viên chấm).
- [x] Mỗi quyết định ở Phần A có một dòng bằng chứng chép từ đúng tệp tình huống, không chép lời báo của agent.
