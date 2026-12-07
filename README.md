# CNTT3_AIDD_Session01_N3

Bài **N3 — Giữ phần đúng phạm vi, bỏ phần thừa** (mức AI-0).

## Cấu trúc

```
CNTT3_AIDD_Session01_N3/
├── tra_loi.md              # Bảng quyết định từng tệp: giữ/bỏ, lý do, lệnh đã dùng
├── todo-n3/                # Repo bài làm (đầy đủ mã nguồn + data/)
│   ├── src/
│   ├── test/
│   ├── data/tasks.json     # Dữ liệu thật của nhóm (ngoài git)
│   ├── package.json
│   └── .gitignore
├── todo-n3_git.bundle      # Toàn bộ lịch sử git (3 commit) — tương đương thư mục .git
└── todo-n3_dot_git.zip     # Bản nén nguyên thư mục .git của repo todo-n3
```

## Khôi phục thư mục `.git`

Git không cho phép commit một thư mục tên `.git` vào repo khác, nên phần lịch sử
được nộp kèm dưới dạng bundle và file nén:

```powershell
# Cách 1: clone lại repo kèm đầy đủ lịch sử từ bundle
git clone todo-n3_git.bundle todo-n3

# Cách 2: giải nén .git vào cạnh thư mục todo-n3
Expand-Archive todo-n3_dot_git.zip -DestinationPath todo-n3 -Force
```

## Kết quả kiểm tra

| Lệnh | Kết quả |
|---|---|
| `git log --format=%s` | 3 commit, commit mới nhất: `Đổi tên trường ngày hạn thành dueDate` |
| `git show --stat HEAD` | chỉ `src/filters.js`, `src/tasks.js` |
| `git status --short --ignored` | chỉ `!! data/` |
| `npm test` | `# tests 4`, `# pass 4`, `# fail 0` |
| `node kiem_tra.js` | 10/10 mục đạt |
