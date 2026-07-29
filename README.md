# aure-runtime-release

aure-core Rust runtime 的公开发布通道。

- **源码**：私有 GitLab `gitlab.igora.ai/ty/aure-core`（本仓库不含源码）
- **产物**：GitHub Release `runtime-v<version>`，每平台一个归档 + `.sha256`
  - macOS：`aure-runtime-<version>-darwin-{x64,arm64}.tar.gz`
  - Windows：`aure-runtime-<version>-win32-x64.zip`
  - 平台无关：`aure-protocol-schema-<version>.tar.gz`
- **消费方**：`aure-desktop` 通过 runtime lock（`repo` + `baseUrl` + 各资产 sha256）按版本下载校验

## 触发构建

Actions → **Build Core Runtime Release** → Run workflow：

| 输入 | 说明 |
| --- | --- |
| `version` | 运行时版本号，如 `0.1.50`（Release tag 为 `runtime-v0.1.50`） |
| `ref` | 可选，aure-core 的分支/tag/commit，默认拉默认分支 HEAD |
| `os` | `all` / `macos-x64` / `macos-arm64` / `windows-x64` |

## Secrets

| 名称 | 用途 |
| --- | --- |
| `GITLAB_CORE_TOKEN_USER` | GitLab project access token 名称 |
| `GITLAB_CORE_TOKEN_PASS` | 对应 token 值（`read_repository`，Reporter 权限） |
