# BiSheng Docker Compose 部署指南（Windows 环境）

在 Windows 上通过 Docker Desktop + WSL Ubuntu 一键部署 BiSheng 全栈服务。

> **为什么必须用 WSL Ubuntu？** `install.sh` 的凭据管理依赖 Linux 路径 `/opt/bisheng/.credential-security`，Git Bash 无法创建。Docker Desktop 的 WSL Integration 会让 WSL 里的 `docker` 命令连接到 Windows 上的 Docker daemon。

---

## 一、前置条件

1. **Docker Desktop**：安装并启动，确认右下角图标为运行状态。
2. **WSL Ubuntu**：

   ```powershell
   wsl --install -d Ubuntu
   wsl --set-default-version 2
   wsl -l -v          # 确认 Ubuntu，VERSION 为 2
   ```

3. **开启 WSL Integration**：Docker Desktop → Settings → Resources → WSL Integration → 打开 **Ubuntu** 开关 → Apply & Restart。
4. **验证**：

   ```powershell
   wsl -d Ubuntu
   docker info --format '{{.ServerVersion}}'   # 输出版本号即可
   ```

   报 `The command 'docker' could not be found in this WSL 2 distro` 说明第 3 步未生效。

---

## 二、部署

### 1. 把数据目录放到 WSL 原生磁盘（ext4）— 必须

`/mnt/c`、`/mnt/d` 是 9p 文件系统，**不能**存放 Docker 数据，否则：

- MySQL 因 InnoDB redo log 无法持久化而反复重启（`container bisheng-mysql is unhealthy`）；
- 若 `/mnt/*` 挂载带 `fmask=077`（本机 `/etc/wsl.conf` 即如此），仓库文件会变成 0700，非 root 的容器用户读不到挂载的配置文件。

仓库可以留在 D 盘，只把两个数据目录软链到 WSL 原生 ext4：

```bash
VOL=~/bisheng-docker-volume
mkdir -p "$VOL"/mysql-data
mkdir -p "$VOL"/data/{redis,bisheng,es,milvus-etcd,milvus-minio,milvus,finetune_output,llm}
mkdir -p "$VOL"/data/sandbox/code-runner-1 "$VOL"/data/sandbox/code-runner-2
chmod -R 0777 "$VOL"

# sandbox runner 以 root 运行但没有 CAP_FOWNER，/sessions 必须属 root 才能 chmod
sudo chown -R 0:0 "$VOL"/data/sandbox/code-runner-1 "$VOL"/data/sandbox/code-runner-2
sudo chmod 0755 "$VOL"/data/sandbox/code-runner-1 "$VOL"/data/sandbox/code-runner-2

cd /mnt/d/GITHUB_3d/bisheng/docker
ln -sfn "$VOL"/data       data
ln -sfn "$VOL"/mysql-data mysql/data
```

> 直接把整个仓库放进 WSL 文件系统（如 `~/bisheng`）也可一次性绕开以上两个问题。

### 2. 运行安装脚本

```bash
cd /mnt/d/GITHUB_3d/bisheng

# 如所在网络需要代理（可选）
# export http_proxy=http://<proxy>:<port>
# export https_proxy=$http_proxy all_proxy=$http_proxy

bash docker/install.sh
```

脚本依次完成：复制 `.env` → 交互输入 5 项中间件密码（MySQL / Redis / MinIO / Elasticsearch / Milvus）→ 生成凭据并写入 `/opt/bisheng/.credential-security` → 登录并拉取镜像 → `docker compose up -d`。

首次拉取约 5–10 GB。已有 `.env` 时会复用原密码，逐项 `[y/N]` 回车保留、输入 `y` 修改。

### 3. 访问

浏览器打开 **`http://localhost:3001`**（或 `http://<Windows_IP>:3001`）。

---

## 三、常用命令

```bash
cd docker
docker compose ps                  # 容器状态
docker compose logs -f backend     # 后端日志
docker compose stop / start        # 停止 / 启动（保留数据）
docker compose restart backend     # 重启单个服务
docker compose down                # 删除容器（保留数据）
docker compose down -v             # ⚠️ 连同数据一起删除
```

服务与端口（中间件默认只绑 `127.0.0.1`）：

| 容器 | 说明 | 端口 |
|------|------|------|
| bisheng-frontend | 前端 | `:3001` |
| bisheng-backend | 后端 API | `:7860` |
| bisheng-mysql | MySQL | `:3306` |
| bisheng-redis | Redis | `:6379` |
| bisheng-milvus-standalone | Milvus | `:19530` |
| bisheng-es | Elasticsearch | `:9200` |
| bisheng-milvus-minio | MinIO | `:9100` |
| bisheng-openfga | OpenFGA | `:8080` |

> 需局域网访问：将 `docker/.env` 的 `BISHENG_MIDDLEWARE_BIND_IP` 改为 `0.0.0.0` 后重启。

健康检查：

```bash
curl http://localhost:7860/health
docker exec bisheng-mysql mysql -uroot -p<密码> -e "SELECT 1"
docker exec bisheng-redis redis-cli -a <密码> ping
```

---

## 四、故障排查

### 镜像拉取报 `error getting credentials - err: exit status 1`

Docker Desktop 写入的 `credsStore` 读取失败。改用内联凭据：

```bash
cp ~/.docker/config.json ~/.docker/config.json.bak
printf '{\n  "auths": {}\n}\n' > ~/.docker/config.json
printf 'dataelem\n' | docker login cr.dataelem.com -u docker --password-stdin
```

### `container bisheng-mysql is unhealthy` / InnoDB `Cannot create redo log files`

数据目录落在 9p（`/mnt/*`）。按 §二.1 把 `docker/mysql/data`、`docker/data` 指向 ext4，然后：

```bash
cd /mnt/d/GITHUB_3d/bisheng/docker
docker compose down
bash docker/install.sh
```

### 容器内 `Permission denied`（读 `my.cnf` / `redis.conf` / entrypoint）

`/mnt/*` 的 `fmask=077` 让仓库文件成为 0700。放宽组权限即可：

```bash
cd /mnt/d/GITHUB_3d/bisheng/docker
chmod -R g+rX mysql redis milvus nginx gateway bisheng bisheng-ft
```

> `/mnt` 挂载带 `metadata` 选项，改动可持久。

### install.sh 报 `cannot create directory '/opt'`

在 Git Bash 中运行了脚本。必须在 WSL Ubuntu 中执行。

### WSL 内找不到 docker

Docker Desktop → Settings → Resources → WSL Integration → 启用 Ubuntu。

### Elasticsearch 健康检查失败

```bash
sudo sysctl -w vm.max_map_count=262144     # 永久生效：写入 /etc/sysctl.conf
docker compose restart elasticsearch
```

### 后端报 `permission_catalog_release` 表不存在

backend_worker 早于 backend 建表启动：

```bash
docker compose restart backend
# 待 backend 健康后
docker compose restart backend_worker
```

### Milvus 启动失败

先查 etcd（Milvus 依赖它）：`docker compose ps etcd` / `docker compose logs etcd`，再 `docker compose restart etcd milvus`。

### 端口被占用

```powershell
netstat -ano | findstr :3001
```

---

## 五、数据、备份与升级

数据都在 §二.1 的 ext4 目录（`~/bisheng-docker-volume`）：

```
mysql-data/        # MySQL
data/redis/        # Redis 持久化
data/es/           # Elasticsearch 索引
data/milvus/       # Milvus（同目录下还有 milvus-etcd、milvus-minio）
data/bisheng/      # 后端数据（上传文件、知识库等）
data/sandbox/      # 沙箱会话
```

```bash
# 备份 MySQL 与配置
docker exec bisheng-mysql mysqldump -uroot -p<密码> --all-databases > backup_$(date +%Y%m%d).sql
cp docker/.env docker/.env.backup
```

升级：

```bash
cd /mnt/d/GITHUB_3d/bisheng
git pull origin main
bash docker/install.sh     # 复用现有密码与凭据，仅更新镜像并重启
```

---

## 六、相关文档

- 安装与启动总指南：`README_install.md`
- Docker 部署详细说明：`docker/README.md`
- 系统架构总览：`docs/architecture/01-architecture-overview.md`
- 部署与运维：`docs/architecture/08-deployment.md`
