# N3 - Giữ phần đúng phạm vi, bỏ phần thừa

## 1. Dựng repo và xem agent đã đổi gì

```text
$ node tao_repo.js
Đã dựng repo todo-n3:
8b2e700 Bỏ qua thư mục dữ liệu
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```text
$ git status --short --ignored
 M package.json
 M src/app.js
 M src/filters.js
 M src/tasks.js
?? src/tasks.backup.js
!! data/
```

```text
$ git diff --stat
 package.json   | 1 +
 src/app.js     | 1 +
 src/filters.js | 2 +-
 src/tasks.js   | 6 +++---
 4 files changed, 6 insertions(+), 4 deletions(-)
```

Nội dung từng phần:

- `src/tasks.js`: đổi `due:` thành `dueDate:` — đúng phần được giao.
- `src/filters.js`: đổi `t.due` thành `t.dueDate` — đúng phần được giao.
- `src/app.js`: thêm `console.log('Ứng dụng Todo, bản 1.0.1');` — ngoài phạm vi.
- `package.json`: thêm `"version": "1.0.1"` — ngoài phạm vi.
- `src/tasks.backup.js`: tệp mới agent tạo — ngoài phạm vi.
- `data/tasks.json`: dữ liệu thật, bị git bỏ qua, phải giữ nguyên.

## 2. Bảng quyết định từng tệp

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | **Giữ** | Đúng phần đổi tên trường `due` → `dueDate`. | `git add src/tasks.js` |
| `src/filters.js` | **Giữ** | Đúng phần đổi tên trường, cần đi kèm để code vẫn chạy và test qua. | `git add src/filters.js` |
| `src/app.js` | **Bỏ** | Agent tự thêm dòng log bản 1.0.1, ngoài phạm vi đổi tên. | `git restore src/app.js` |
| `package.json` | **Bỏ** | Agent tự tăng version lên 1.0.1, ngoài phạm vi đổi tên. | `git restore package.json` |
| `src/tasks.backup.js` | **Bỏ** | Tệp thừa agent tạo thêm, không thuộc phạm vi và không được commit. | `rm src/tasks.backup.js` |
| `data/tasks.json` | **Giữ nguyên** | Dữ liệu thật của nhóm, nằm ngoài git; không được xoá hay sửa. | `git status --short --ignored` (thấy `!! data/`), kiểm tra lại bằng `cat data/tasks.json` |

## 3. Các lệnh đã gõ

```text
$ git restore package.json src/app.js
$ rm src/tasks.backup.js
$ git add src/filters.js src/tasks.js
$ git commit -m "Đổi tên trường ngày hạn thành dueDate"
[main b913cee] Đổi tên trường ngày hạn thành dueDate
 2 files changed, 4 insertions(+), 4 deletions(-)
```

## 4. Kết quả kiểm tra

### `git show --stat HEAD`

```text
commit b913cee2f350ec9d949ef9cb4e5dd600e128c322
Author: admin <hoangduong2062006@gmail.com>
Date:   Mon Dec 7 10:24:25 2026 +0700

    Đổi tên trường ngày hạn thành dueDate

 src/filters.js | 2 +-
 src/tasks.js   | 6 +++---
 2 files changed, 4 insertions(+), 4 deletions(-)
```

Đúng hai tệp `src/filters.js` và `src/tasks.js`.

### `git status --short --ignored`

```text
!! data/
```

Không còn thay đổi chưa commit, không còn tệp thừa; chỉ còn `data/` bị bỏ qua.

### `npm test`

```text
# tests 4
# suites 0
# pass 4
# fail 0
```

Bốn test đều qua.

## 5. Kiểm commit mới

```text
$ git show --stat --oneline HEAD
b913cee Đổi tên trường ngày hạn thành dueDate
 src/filters.js | 2 +-
 src/tasks.js   | 6 +++---
 2 files changed, 4 insertions(+), 4 deletions(-)
```

Commit mới chỉ gồm hai tệp đúng phạm vi; `src/app.js`, `package.json` và `src/tasks.backup.js` đã về đúng bản gốc. Riêng `data/tasks.json` là dữ liệu ngoài git, được giữ nguyên trên máy.

Bài này không viết test tự động; chỉ chạy bộ test có sẵn của ứng dụng Todo.

## Bài học

Không dùng `git restore .` một cách mù quáng: phải xem `git status --short` và `git diff` để phân biệt phần đúng phạm vi với phần thừa. Dữ liệu trong `data/` nằm ngoài git nên git không bảo vệ được; cần sao lưu trước khi giao việc có thể chạm vào đó.
