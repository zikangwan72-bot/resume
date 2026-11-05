# Enterprise AI Suite

B 端企业工作台：全资产管理、招聘、流程审批和统一工作台。当前版本明确不接入 AI，AI 能力是后续嵌入项。

技术栈：Vue 3 + TypeScript + Vite + Ant Design Vue（`frontend/`）；FastAPI + SQLAlchemy + Alembic（`backend/`）；本地 SQLite，云端 Supabase PostgreSQL。

## 常用命令

后端（在 `backend/` 下，Python 3.12–3.13）：

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\ruff.exe check . --extend-ignore E501,E701,E702
```

前端（在 `frontend/` 下）：

```powershell
npm run dev
npm run typecheck
npm run build
npm run test:e2e
```

完整检查（在仓库根目录）：`.\scripts\check.ps1`。CI 见 `.github/workflows/ci.yml`。

## 数据库迁移

表结构分主业务和审批两套，改模型后必须写迁移，`tests/test_migrations.py` 会校验。在 `backend/` 下：

```powershell
.\.venv\Scripts\alembic.exe upgrade head
.\.venv\Scripts\alembic.exe -n approval upgrade head
.\.venv\Scripts\alembic.exe revision --autogenerate -m "说明"
```

## 必须遵守

- 这是公开仓库。不要提交 `.env`、真实个人简历或任何密钥。
- Supabase service role 和模型 API 密钥只能放在后端。
- 开发和测试环境启动时会写入种子，并重置演示账号。连接共享数据库（如 Supabase）前，先在 `.env` 设 `SEED_DEMO=false`。
- 试用账号接口只在 `APP_ENV=development` 或 `test` 开放，改动时不要放宽。
- 不要伪造外部服务连接状态；健康检查必须反映真实状态。
- `artifacts/` 是验收截图和原型，除非任务相关，否则不要读取或修改。

## 参考

- `README.md`：启动和账号说明
- `docs/architecture.md`、`docs/database.md`：架构和数据库
