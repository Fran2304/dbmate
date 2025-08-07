# Using DBmate for migrations

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- A database (PostgreSQL, MySQL, SQLite, etc.)
- dbmate CLI tool

```bash
brew install dbmate
```

- Run npm install

## 📦 Available Scripts

| Script                   | Description                 |
| ------------------------ | --------------------------- |
| `npm run migrate:save`   | Create a new migration file |
| `npm run migrate:up`     | Apply pending migrations    |
| `npm run migrate:status` | Check migration status      |
