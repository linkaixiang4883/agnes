# agnes

Hermes Agent 插件。**本目录就是插件根**（仓库根 = 插件根）。

## Layout

`__init__.py`：`AgnesProfile` 基类 + `agnes` / `agnes-cn` 两个 provider。

## Commands

```bash
hermes plugins validate . --require-sdk
hermes plugins doctor agnes
```

## 实现要点

- 插件名 `agnes` 与 provider id `agnes` / `agnes-cn` 是两套；key 分别 `AGNES_API_KEY` / `AGNES_CN_API_KEY`。
- 没有离线单测；用 SDK `plugin.model_factories` / `FakeServices` 做注册断言（见 `AGENT-INSTALL.md`），真实请求只在有 key 时做；改 profile 后要重启承载进程。

## 文档与技能

- 文档地图：`README.md`（一句话说明 + 安装）· `AGENT-INSTALL.md`（前置核对 → 安装 → 验收 → 故障对照；附录 A 哈希以它为准）· `CHANGELOG.md`（版本变更；dev 期间只写 `## [Unreleased]`）。
- 先加载技能：`agnes`（两站端点与模型事实）；改 `ProviderProfile` / 模型清单时另加 `hermes-model-provider-plugin`。

## 架构、接口与排障

- **注册面**：SDK `Plugin()` + `plugin.model_provider()` 注册 `AgnesProfile` 基类的 `agnes`（国际站）/ `agnes-cn`（国内站）两个实例；`build_extra_body()` 注入 `enable_thinking`，`build_api_kwargs_extras()` 映射 `/reasoning`；两站共享 `FALLBACK_MODELS`。
- **凭据边界**：key 由框架按 `ProviderProfile.env_vars` 解析（`AGNES_API_KEY` / `AGNES_CN_API_KEY`），插件代码不直接读 key；两个站的 key 不通用。
- **排障**：模型选不到先查选择器里有没有这一行（写的是 provider id，不是插件名），鉴权失败先查对应站的 key 是否填好；改完 profile 要重启承载进程（gateway / 桌面端整进程，`/restart` 只重启 gateway、不重载插件）。
- **已移除的技术债**：1.1.1 起走公开面 `provider_overlay` / `static_models`，不再写 `HERMES_OVERLAYS` / `_PROVIDER_MODELS`，`validate` 应为 0 条 private imports。两站模型表与参数事实见技能 `agnes`，本节不抄第二份。

## Rules

通道锁定：所有改动（含有关联 issue 的）一律走本地开发流程（§3），不开 PR、不建 worktree；唯一例外站主当次明说开 PR。

- 不改 Hermes 源码；插件能力只走公开插件面。
- 不读取、不打印、不提交任何密钥；key 由用户写 `$HERMES_HOME/.env`，模型 provider 走框架凭据。
- 无插件状态文件，运行时不落盘。
- 改代码/文档后跑 `hermes plugins validate . --require-sdk`（本插件无离线单测；另可跑 `AGENT-INSTALL.md` §5.2 注册自检）；改插件文件后重算 `AGENT-INSTALL.md` 附录 A 哈希。
- **Git 流程**：稳定分支 `main`、开发分支 `dev`（**仅本地，永不 push**）；不开 PR、不用 worktree、**不打 tag**、不改名/删分支。日常只提交 `dev`；**发版只认用户原话「走git流程发版」** → `merge --squash dev` 到 `main` 一个 release 提交（版本五处同改 + CHANGELOG 转正 + 哈希重算）→ `git diff dev --stat` 验空 → `dev reset --hard main` → 只推 `origin main` 并 `ls-remote` 对账。完整步骤见主仓 `hermes-plugins` 的 `AGENTS.md` §4.0 / §7.4；技能示例不适用本仓，未授权只改 `dev`。
- `CHANGELOG.md` 只在 `## [Unreleased]` 记改动，版本号发布时统一 bump；全仓 LF；不提交 `__pycache__/`、`data/`、`.venv/`。
