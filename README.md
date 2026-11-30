# Loomio for TerraMaster TOS


## 应用信息

- 上游项目：https://www.loomio.org/
- Docker 镜像：`loomio/loomio:master`（官方 Compose 同源）
- 架构：linux/amd64、linux/arm64（已通过 Docker Hub 多架构标签核验）

## 运行示例

Compose 按 Loomio 官方部署结构包含 Web、worker、PostgreSQL 与 Redis；Web 端口 3000 映射为 TOS 端口 10542。上传、附件、PostgreSQL、Redis 等数据均使用持久化挂载，未启用 host network 或 privileged。仓库不包含密码、令牌或私钥。

## 状态


## 真实 NAS 预检证据

- x86_64 NAS 运行截图：`precheck-screenshots/loomio/x86_64/reprecheck.png`
- 预检结果：Loomio 登录页 HTTP 200；Web、PostgreSQL、Redis 依赖均正常运行。
