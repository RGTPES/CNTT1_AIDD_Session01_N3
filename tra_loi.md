# Trả lời bài tập S01-N3: Giữ phần đúng phạm vi, bỏ phần thừa

## Bảng quyết định xử lý từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong danh sách `tasks`, đúng phạm vi yêu cầu. | `git add src/tasks.js` |
| `src/filters.js` | Giữ | Đổi `t.due` thành `t.dueDate` trong hàm `overdue`, đúng phạm vi yêu cầu. | `git add src/filters.js` |
| `package.json` | Bỏ | Agent tự ý thêm dòng `"version": "1.0.1"`, nằm ngoài phạm vi đổi tên trường ngày hạn. | `git restore package.json` |
| `src/app.js` | Bỏ | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');`, nằm ngoài phạm vi yêu cầu. | `git restore src/app.js` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tự tạo (chưa được Git theo dõi `??`), không cần giữ trong repo. | `rm src/tasks.backup.js` |
| `data/tasks.json` (`data/`) | Giữ nguyên (ngoài Git) | Dữ liệu thật của nhóm đang được `.gitignore` bỏ qua (`!! data/`); không xóa và không đưa vào Git. | Không tác động (kiểm tra bằng `git status --short --ignored`) |

## Lệnh tạo commit và kiểm tra cuối cùng

```bash
git commit -m "Đổi tên trường ngày hạn thành dueDate"
git show --stat HEAD
git status --short --ignored
npm test
```
