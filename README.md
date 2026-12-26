# 领克自动签到 · 社区方案调研报告

2026-12-26 对社区现有领克 App 自动签到方案的调研，以及基于 Cloudflare（Workers + D1 + Cron）的自建落地记录。

- 调研报告（本站首页）：https://zhoubuhong.github.io/lynk-checkin-report/
- 使用说明：https://zhoubuhong.github.io/lynk-checkin-report/guide.html
- 工具本体：https://jiangniao.me （访问口令不在此仓库）
- 工具源码（私有）：`zhoubuhong/lynk-checkin`

## 页面从哪来

- `site/index.html`：调研报告（单文件、自包含 CSS、无外部资源）
- `site/guide.html`：使用说明（由工具仓库的 README.md 转换）
- `.github/workflows/pages.yml`：push 到 `main` 自动用 GitHub Pages 部署 `site/`

## 更新方式

改 `site/` 下的 HTML 并 push 到 `main`，GitHub Actions 会自动重新构建并发布；也可以在 Actions 页手动点「Run workflow」。

## 说明

- 本站只包含调研报告与使用说明，**不包含任何 access token、refreshToken、口令或 Cloudflare API token**。
- 报告里提到的工具地址、社区仓库链接都是公开链接。
- 自动化签到存在风控与协议风险，详见报告「风险与合规」一节。
