# Trả lời bài N3

## Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Thuộc đúng phạm vi: đổi tên trường `due` thành `dueDate` trong danh sách việc. | `git add src/tasks.js` |
| `src/filters.js` | Giữ | Thuộc đúng phạm vi: đổi `t.due` thành `t.dueDate` để hàm `overdue` vẫn đọc đúng trường. | `git add src/filters.js` |
| `package.json` | Bỏ | Ngoài phạm vi: agent tự thêm `"version": "1.0.1"` không được giao. | `git restore --worktree -- package.json` |
| `src/app.js` | Bỏ | Ngoài phạm vi: agent tự thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`. | `git restore --worktree -- src/app.js` |
| `src/tasks.backup.js` | Bỏ | Tệp agent tự tạo thêm, không nằm trong yêu cầu đổi tên. | `Remove-Item -Force src/tasks.backup.js` |
| `data/tasks.json` | Giữ | Dữ liệu thật của nhóm, nằm ngoài git; phải giữ nguyên, không xóa/khôi phục bằng git. | Kiểm tra bằng `git status --short --ignored` và `Get-FileHash data/tasks.json -Algorithm SHA256`, không đụng tới tệp |

## Các bước đã làm

1. Dựng repo luyện tập:

   ```powershell
   cd N3/starter
   node tao_repo.js
   ```

2. Xem hiện trạng và từng thay đổi:

   ```powershell
   cd ../todo-n3
   git status --short --ignored
   git diff
   ```

3. Hoàn nguyên các thay đổi ngoài phạm vi và xóa tệp thừa:

   ```powershell
   Remove-Item -Force src/tasks.backup.js
   git restore --worktree -- package.json src/app.js
   ```

4. Chỉ đưa hai tệp thuộc phạm vi đổi tên vào commit:

   ```powershell
   git add src/tasks.js src/filters.js
   git commit -m "Đổi tên trường ngày hạn thành dueDate"
   ```

5. Kiểm tra lại:

   ```powershell
   git show --stat HEAD
   git status --short --ignored
   npm test
   ```

## Kết quả kiểm tra

- `git show --stat HEAD`: commit mới chỉ có `src/filters.js` và `src/tasks.js`.
- `git status --short --ignored`: chỉ còn `!! data/`.
- `npm test`: `# tests 4`, `# pass 4`, `# fail 0`.
- `data/tasks.json` vẫn còn nguyên nội dung gốc (SHA-256 trước và sau khi làm: `2F9947FD620EA990179BF3460CA71B5AB49F14BE58BACA6F2F091287C3661BF1`).
