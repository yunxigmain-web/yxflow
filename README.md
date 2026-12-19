# yxflow — 云曦网络工作室 GEOFlow 纯净环境备份

本仓库是虚拟机 `/opt/geoflow` 的 **GEOFlow 纯净环境快照**（2026-12-19），用于复用与恢复，包含本地修复过的 bug，**不包含任何账号、密钥、知识库或业务数据**。

## 目录结构

```text
.
├── README.md
├── RESTORE.md                 # 恢复步骤
├── deploy/
│   ├── env.example            # 脱敏后的环境变量模板（密钥均为占位符）
│   ├── docker-compose.yml     # geoflow-postgres（pgvector/pgvector:pg16）容器
│   ├── php-modules.txt        # 备份时 PHP 8.3 已装扩展清单
│   ├── nginx/geoflow.conf     # nginx 站点配置
│   └── systemd/               # 3 个常驻 worker 单元
└── geoflow/                   # GEOFlow 源码（已包含本地修复）
```

## 已包含

- `geoflow/`：GEOFlow 3.2.1 源码（app/config/routes/resources/database/migrations/public 构建产物等，3,290 个文件，约 60 MB）
- `public/build` 前端构建产物（免重新 npm build 即可打开页面）
- `deploy/`：nginx、systemd、PostgreSQL 容器配置与脱敏 `.env` 模板
- 用户此前修复的 bug（随源码整体快照一并保留）

## 明确不包含（防泄露）

- `.env` 内的 `APP_KEY`、数据库密码、管理员密码、Reverb 密钥、AWS/邮件等任何密钥（只保留占位符模板）
- 用户配置的大模型 API Key（原本加密存在数据库 `ai_models` 表，未导出数据库）
- 知识库（`knowledge_bases` / `knowledge_chunks` 表及 `storage/app/private/ai-workspace-knowledge-media` 附件）
- 站点用户数据、主题上传件、日志、缓存、session、数据库 dump、`vendor/`
- 爱约 WordPress 站点及其配置（与 GEOFlow 无关）

> 说明：GEOFlow 官方源码为 AGPL 开源项目（上游 `https://github.com/yaojingang/GEOFlow`）。API Key 在运行态使用 `APP_KEY` 派生密钥做 AES-256-CBC 加密后入库（`enc:v1`），后台仅脱敏展示；本备份不含数据库，因此也不存在密钥泄露。

## 恢复入口

见 [RESTORE.md](RESTORE.md)。