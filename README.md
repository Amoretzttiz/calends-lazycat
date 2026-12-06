# Calends for LazyCat MicroServer

[Calends](https://github.com/imetn/calends) 的懒猫微服（LazyCat MicroServer）LPK 自动打包与发版仓库。

## 自动化流程

本仓库基于 [`ca-x/lazycat-github-action@v1`](https://github.com/ca-x/lazycat-github-action) 运行每日定时追更与自动打包流水线：

1. 检查上游 OCI 镜像 `ghcr.io/imetn/calends` 的最新正式 SemVer 标签（`^\d+\.\d+\.\d+$`）；
2. 自动更新 `package.yml` 与 `lzc-manifest.yml` 版本号及镜像标签；
3. 构建并校验 `linux/amd64` LPK 包与 SHA256，创建对应 Git Tag 与 GitHub Release（附带 `community.lazycat.app.calends-v<version>.lpk`）；
4. 如需同步发布到自建喵喵私有商店，在仓库 Settings → Secrets 中配置 `APPSTORE_URL`、`APPSTORE_TOKEN`（可选 `APP_ID` / `PRIVATE_STORE_GROUP_CODES`），并将 `.github/lazycat-action.yml` 中 `stores.private.enabled` 设为 `true` 即可。

## 安全说明

- 仓库仅包含公开打包清单、图标与 CI 工作流，不含任何个人域名、令牌或运行数据。
- 默认关闭匿名遥测（`CALENDS_TELEMETRY=0`、`DO_NOT_TRACK=1`）。
