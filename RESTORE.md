# GEOFlow 纯净环境恢复步骤

适用于 Ubuntu 22.04/24.04（备份机为 Ubuntu + PHP 8.3 + nginx + redis-server + Docker）。

## 1. 基础环境

```bash
# PHP 8.3 + 扩展（按需安装）
sudo apt-get update
sudo apt-get install -y php8.3-cli php8.3-fpm php8.3-pgsql php8.3-redis php8.3-mbstring \
  php8.3-xml php8.3-curl php8.3-zip php8.3-gd php8.3-intl php8.3-bcmath php8.3-sodium \
  nginx redis-server docker.io docker-compose-plugin composer unzip git
# 参考 deploy/php-modules.txt 核对 php -m
```

## 2. 放置源码

```bash
sudo mkdir -p /opt/geoflow /opt/geoflow-data/postgres /opt/geoflow/storage/logs \
  /opt/geoflow/storage/framework/{cache,sessions,views} \
  /opt/geoflow/storage/app/{private,public} /opt/geoflow/bootstrap/cache
# 假设本仓库已克隆/解压到 /path/to/yxflow
sudo cp -a /path/to/yxflow/geoflow/. /opt/geoflow/
sudo cp -a /path/to/yxflow/deploy /opt/geoflow/deploy
```

## 3. 配置 .env

```bash
cd /opt/geoflow
sudo cp deploy/env.example .env
sudo nano .env
```

至少修改：

- `APP_URL` / `ASSET_URL`：改为实际访问地址（例如 `http://你的服务器IP:18080`）
- `GEOFLOW_PRIMARY_HOSTS` / `GEOFLOW_NGINX_PRIMARY_HOST`：改为实际域名或 IP
- `DB_PASSWORD`：改为强密码（与 `.env` 中一致，供 PostgreSQL 容器初始化）
- `GEOFLOW_ADMIN_EMAIL` / `GEOFLOW_ADMIN_PASSWORD`：首次安装管理员账号
- `APP_KEY` 保持为空，下一步自动生成

```bash
sudo -u www-data php artisan key:generate
```

## 4. 启动 PostgreSQL 容器

```bash
cd /opt/geoflow
sudo docker compose -f /opt/geoflow/deploy/docker-compose.yml --env-file /opt/geoflow/.env up -d
sudo docker ps --filter name=geoflow-postgres
```

> 数据库结构由下面的 `migrate` 生成，此容器初始为空库。

## 5. 安装依赖并初始化

```bash
cd /opt/geoflow
sudo composer install --no-dev --optimize-autoloader --no-interaction
# 网络慢时可用镜像：composer config -g repo.packagist composer https://mirrors.aliyun.com/composer/

sudo chown -R www-data:www-data storage bootstrap/cache
sudo -u www-data php artisan storage:link

sudo -u www-data php artisan migrate --force
# 全新空库首次安装：写入默认管理员/基础配置（不会覆盖已有账号）
sudo -u www-data php artisan geoflow:install
sudo -u www-data php artisan optimize
```

## 6. nginx 与 systemd

```bash
sudo cp deploy/nginx/geoflow.conf /etc/nginx/sites-available/geoflow
# 按需修改 listen 18080 / server_name
sudo ln -sf /etc/nginx/sites-available/geoflow /etc/nginx/sites-enabled/geoflow
sudo nginx -t && sudo systemctl reload nginx

sudo cp deploy/systemd/geoflow-*.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now geoflow-queue geoflow-scheduler geoflow-ai-quality
sudo systemctl status geoflow-queue geoflow-scheduler geoflow-ai-quality --no-pager
```

## 7. 验证

```bash
curl -I http://127.0.0.1:18080/                       # 前台首页 200
curl -I http://127.0.0.1:18080/robots.txt
curl -I http://127.0.0.1:18080/geo_admin/login        # 后台登录页 200
```

登录后台后自行配置：

1. 「模型管理」填入自己的大模型 API Key（本备份不含）与 Embedding 模型
2. 「网站设置」修改站点名、Logo、SEO 信息等
3. 新建知识库并上传资料（本备份不含）
4. 选择/调整主题模板，开始发布文章

## 备注

- 备份快照已关闭遥测与更新检查（`GEOFLOW_TELEMETRY_ENABLED=false`、`GEOFLOW_UPDATE_CHECK_ENABLED=false`），恢复后可按需开启。
- 若部署到公网 HTTPS，请同时修改 `APP_URL` 为 https 地址并在 nginx 增加 443 配置。