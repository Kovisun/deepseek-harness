# 自建桌面版（Kovisun fork）

官方桌面端不发布 Intel（mac-x64）更新包，所以本 fork 从上游源码自己打包发布，升级只从本仓库的 release 手动替换。

## 基线（2027-01-01）

- 桌面端：上游 **`dsh-v0.4.1-alpha.2`**（2027-01-01 发布）
- **不再自带 `plugins/dsh-session-delete`**：DSH 0.4.1-alpha.2 已内置官方会话删除（菜单「删除」+ `workspace/deleteSession`，会同时清理子智能体、侧边对话、绑定定时任务），本 fork 不再修改上游源码或附带插件。
- 本机旧手机端（Kovisun DSH Go fork）仍通过中继调用 `session/deletion` / `session/delete`；由 `ds-harness-remote` **0.7.1-fork.1**（`Kovisun/ds-harness-remote`，上游 0.7.0 + 别名转发补丁）翻译到官方 `workspace/deleteSession`，本机不再安装 `dsh-session-delete`。

## 环境（Intel Mac / darwin-x64）

- Node **24.22.3**（必须带开发头文件 `include/node`，系统里的运行时不带 → 原生模块编译失败）
- pnpm 11.28.5（工程 `packageManager` 固定版本）
- 本机 Python 3.12（打包脚本需要 ≥3.10）
- 代理：`NODE_USE_ENV_PROXY=1`，否则脚本内 `fetch`（下载 Electron）不走 `HTTPS_PROXY`

## 命令

```bash
git clone --depth 1 --branch dsh-v0.4.1-alpha.2 https://github.com/deepseek-ai/deepseek-harness.git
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

## 历史说明

- 2026-11 ~ 2026-12：官方没有永久删除会话，本 fork 曾在 `plugins/dsh-session-delete` 自带插件（v0.3.0-rc.5 之前）；2027-01-01 的 0.4.1-alpha.2 起官方已内置，本 fork 删除该目录并从本机 profile 卸下。旧 release/tag 中的插件源码仍可在历史版本查阅。
