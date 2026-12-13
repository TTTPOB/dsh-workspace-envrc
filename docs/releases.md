# 构建与交付

使用 Node 24.22.3、原生 direnv、DSH 0.3.0-rc.1 和 Cordis 4.2.0。测试通过真实的 SessionData、投影、原生工具注册器、Bash jobs 及 MCP 进程验证工作区选择；只对临时 fixture 进行授权测试。

源码与 CI 使用 [overlay 0.4.2](https://github.com/TTTPOB/dsh-workspace-overlay/releases/download/v0.4.2/dsh-workspace-overlay-0.4.2.tgz)。不设置 `DSH_RELEASE_DEPENDENCIES`，依次运行 `pnpm prepare:release`、`pnpm typecheck`、`pnpm test`、`pnpm release:pack`、`pnpm verify:consumer`。最后一步在隔离目录验证两个插件的打包入口和 Host 共享解析。

升级时先发布 overlay，再用实际资产 URL 更新 `.github/release-dependencies.json` 与 `pnpm-workspace.yaml`，同步开发依赖和 peer 范围，由 pnpm 重建锁。主线 CI 通过后再推送版本标签触发发布。profile 关闭自动 peer 安装，按 overlay、envrc 的顺序声明。
