# lynse-desktop-feedback

Public bug tracker for the **Lynse desktop app** (Windows / macOS). The app's
source code is closed — this repository exists only so the in-app bug reporter
and the browser fallback form have a public place to file issues.

Lynse 桌面应用（Windows / macOS）的公开问题反馈仓库。应用源码闭源，此仓库仅用于
承接应用内「问题反馈」提交的 issue。

## How reports get here / 反馈如何到达这里

- **In-app (preferred)**: Settings → About → Report a problem. The reporter
  attaches a screenshot, an automatic log tail and the environment block, then
  files the issue through the report channel.
  **应用内（推荐）**：设置 → 关于 → 问题反馈。会自动附上截图、日志末尾和环境信息。
- **Browser fallback**: if the in-app channel fails, the app opens a prefilled
  form on this repository (`?template=bug_report.yml`) using your own GitHub
  session. Nothing is prefilled unless the template fields match, so please
  keep `.github/ISSUE_TEMPLATE/bug_report.yml` field IDs in sync with the app.

## Scope / 范围

- 🐛 **Bug reports only** — keep issues actionable; logs/screenshot attachments help.
- 💡 **Feature requests** do not belong here — use the in-app feedback center
  (应用内反馈中心), which routes to the product team with progress tracking.
- 🔒 **Security issues**: do not post exploit details publicly; use the private
  channel in the app or official support instead.

The maintainers triage issues here but do not discuss source code, since none
of it lives in this repository.
