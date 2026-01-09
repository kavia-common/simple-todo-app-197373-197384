# Database schema changelog (SQLite)

This container uses a file-based SQLite database at:

`/home/kavia/workspace/code-generation/simple-todo-app-197373-197384/database/myapp.db`

(as documented in `db_connection.txt`).

## 2026-01-09 — Add `todos` table

Applied via SQLite CLI using a single idempotent statement:

```sql
CREATE TABLE IF NOT EXISTS todos (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  completed INTEGER NOT NULL DEFAULT 0,
  created_at TEXT NOT NULL DEFAULT (datetime('now')),
  updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

Notes:
- This change is **idempotent** (`IF NOT EXISTS`) and **preserves existing tables**.
- `created_at` / `updated_at` are stored as **ISO8601 TEXT** values (the application layer should write them).
