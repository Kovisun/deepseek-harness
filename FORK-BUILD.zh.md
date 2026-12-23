# 自建桌面版（Kovisun fork）

官方桌面端不发布 Intel（mac-x64）更新包（公开的 `dsh-latest-macos-x64.dmg` 长期停在旧版，`dsh-desk/feeds/mac-x64/` 也没有稳定 feed），所以本 fork 从上游源码自己打包发布，升级只从本仓库的 release 手动替换。

## 基线（2026-12-23）

- 桌面端：上游 **`dsh-v0.3.0-rc.5`**（2026-12-23 发布）
- 会话删除插件：`plugins/dsh-session-delete`（Host 路由 `POST /api-ext/session.delete` + 客户端 ⋮ 菜单项 + 中继删除钩子）
- 中继插件：`ds-harness-remote` **0.6.13-fork.1**（`Kovisun/ds-harness-remote`，上游 0.6.12 + 删除补丁）

## 环境（Intel Mac / darwin-x64）

- Node **24.22.3**（必须带开发头文件 `include/node`，系统里的运行时不带 → 原生模块编译失败）
- pnpm 11.28.5（工程 `packageManager` 固定版本）
- 本机 Python 3.12（打包脚本需要 ≥3.10）
- 代理：`NODE_USE_ENV_PROXY=1`，否则脚本内 `fetch`（下载 Electron）不走 `HTTPS_PROXY`

## 命令

```bash
git clone --depth 1 --branch dsh-v0.3.0-rc.5 https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
export PATH=/path/to/node-v24.22.3-darwin-x64/bin:$PATH
export HTTPS_PROXY=http://127.0.0.1:2080 HTTP_PROXY=http://127.0.0.1:2080 NODE_USE_ENV_PROXY=1
export ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/
pnpm install --frozen-lockfile
pnpm run package:desktop:mac:x64:unsigned
```

产物在 `apps/desktop/.desktop-build/targets/mac-x64/unsigned-artifacts/`：

- `mac/DeepSeek Harness.app`（未签名，ad-hoc）
- `deepseek-harness-<version>-mac-x64-unsigned.dmg`

## 发布到本仓库

1. `ditto -c -k --sequesterRsrc --keepParent "DeepSeek Harness.app" deepseek-harness-<version>-mac-x64.zip`
2. 用 zip 的 `sha512`（base64）和大小写 `nightly-mac.yml`
3. 在 `Kovisun/deepseek-harness` 建 release（tag `dsh-v<version>`），上传 zip、dmg、`nightly-mac.yml`

未签名构建不写 `app-update.yml`，也就是**不会自动更新**，更不会去官方 feed 拿版本；升级＝下载本仓库新 release 后替换 `/Applications/DeepSeek Harness.app`。

## 顺带说明

- 没有自动更新是刻意的：官方 feed 不服务 Intel 构建，跟随它只会降级或收不到更新。
- 会话删除插件在 `plugins/dsh-session-delete`，装在 `~/.dsh/profiles/desktop`，不打包进 App；换 App 不影响它。
- DSH 0.3.0 默认仍使用 JSONL 会话持久化（`sessions/<project>/<sessionId>/session.v4.jsonl.zstd`），因此插件的目录删除、投影缓存清理逻辑继续有效；若将来切到 SQLite 持久化，需要同步改写删除实现。
