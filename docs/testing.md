# 测试指南

必跑门禁：`pnpm lint`、`pnpm typecheck`、`pnpm test`、`pnpm build`、两项 Native Host 脚本、`cargo test --workspace`、Clippy `-D warnings`、rustfmt check 和 Playwright。

Fixture E2E 不依赖注册表，覆盖 popup 状态和截图；生产 E2E 需要先注册 Host。真实供应商 smoke 默认禁用，必须显式 `Test-DeepSeekConnection.ps1 -ConfirmBilling`。

测试结果以 `docs/test-results.md` 为唯一最新记录；未运行的真实网站、真实 API、安装/卸载和 GUI 项不得标记通过。

### Linux 上的扩展回归

使用仓库指定的 Node.js 和 pnpm 版本，安装 PowerShell 7 并确保 `pwsh` 位于 PATH。运行 `pnpm test` 时发布审计会使用它。Windows 仍默认使用 `powershell.exe`。

执行 `pnpm --filter @yanyi/edge-extension build:test` 后，可以设置 `YANYI_EDGE_EXECUTABLE` 指向支持加载未打包扩展的浏览器，`YANYI_HEADLESS=1` 启用无头测试，`YANYI_SCREENSHOTS` 指定单独的截图目录。运行 `pnpm exec playwright test -g 'scanner queues'` 检查扫描、渲染与恢复。使用 Chromium 测试版只能验证扩展逻辑，Windows Native Host 和正式版 Edge 仍需单独验收。
