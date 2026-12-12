# 构建与交付

使用 Node 24.22.3、原生 direnv、DSH 0.3.0-rc.1 和 Cordis 4.2.0。测试通过真实的 SessionData、投影、原生工具注册器、Bash jobs 及 MCP 进程验证工作区选择；只对临时 fixture 进行授权测试。

源码安装暂用已发布的 overlay 0.4.1 测试共用接口。该版本的旧 peer 声明不适用于 RC1 正式交付。先在 overlay 仓库构建并运行 `pnpm release:pack`。在本仓库执行 `pnpm prepare:release`、`pnpm typecheck`、`pnpm test`、`pnpm release:pack`。复制依赖合同至忽略目录，将 overlay 的 version 改为 0.4.2，source 改为 `file:` 加本地 tgz 绝对路径，设置 `DSH_RELEASE_DEPENDENCIES` 指向副本，再运行 `pnpm verify:consumer`。检查器从该 tgz 读取实际 peer，在隔离目录验证两个插件的打包入口和正式 Host 共享解析。

先发布 overlay，再用其真实不可变 URL 更新依赖合同与 workspace overrides，同步 devDependency 版本并由 pnpm 重建锁。正式验证不设置本地合同环境变量；通过后再发布 envrc。profile 关闭自动 peer 安装，按 overlay、envrc 的顺序声明。
