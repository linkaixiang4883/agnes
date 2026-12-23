# agnes

Hermes Agent 插件。**本目录就是插件根**；本文件位于该仓库的 git 根，Hermes 会在本仓库任意子目录作为 cwd 时自动把它（以及路径上的嵌套 `AGENTS.md`）拼进系统提示词。其他 agent 也可读取本文件。

## Layout

`__init__.py`：`AgnesProfile` 基类 + `agnes` / `agnes-cn` 两个 provider。

## Commands

```bash
hermes plugins validate .
hermes plugins doctor agnes
```

## 实现要点

- 插件名 `agnes` 与 provider id `agnes` / `agnes-cn` 是两套；key 分别 `AGNES_API_KEY` / `AGNES_CN_API_KEY`。
- 没有离线单测；用假 ctx 做注册断言，真实请求只在有 key 时做。
- 改 profile 后重启 gateway / 桌面端（整进程）。

## 文档与技能

- 文档地图：`README.md`（一句话说明 + 安装）· `AGENT-INSTALL.md`（前置核对 → 安装 → 验收 → 故障对照；附录 A 哈希以它为准）· `CHANGELOG.md`（版本变更；dev 期间只写 `## [Unreleased]`）。
- 先加载技能：`agnes`（两站端点与模型事实）；改 `ProviderProfile` / 模型清单时另加 `hermes-model-provider-plugin`。

## 架构、接口与排障

- **注册面**：`AgnesProfile` 基类 + `agnes`（国际站）/ `agnes-cn`（国内站）两个实例；`build_extra_body()` 注入 `enable_thinking`，`build_api_kwargs_extras()` 映射 `/reasoning`；两站共享 `FALLBACK_MODELS`。
- **凭据边界**：key 由框架按 `ProviderProfile.env_vars` 解析（`AGNES_API_KEY` / `AGNES_CN_API_KEY`），插件代码不直接读 key；两个站的 key 不通用。
- **排障**：模型选不到先查选择器里有没有这一行（写的是 provider id，不是插件名），鉴权失败先查对应站的 key 是否填好；改完 profile 要重启承载进程（gateway / 桌面端整进程，`/restart` 只重启 gateway、不重载插件）。
- **已移除的技术债**：1.1.1 起走公开面 `provider_overlay` / `static_models`，不再写 `HERMES_OVERLAYS` / `_PROVIDER_MODELS`，`validate` 应为 0 条 private imports。两站模型表与参数事实见技能 `agnes`，本节不抄第二份。

## Rules

通道锁定：所有改动（含有关联 issue 的）一律走本地开发流程（§3），不开 PR、不建 worktree；唯一例外站主当次明说开 PR。

- 不修改 Hermes 源码；插件能力只走公开插件面。
- 不读取、不打印、不提交任何密钥；key 由用户写入 `$HERMES_HOME/.env`，模型 provider 走框架凭据。
- 无插件状态文件：运行时不落盘（key 由框架按 `env_vars` 解析）；不写本仓库。
- 改代码/文档后跑对应测试与 `hermes plugins validate .`；改插件文件后重算 `AGENT-INSTALL.md` 附录 A 哈希。
- **Git 流程铁律（本仓写死；与 `git-workflow` 技能示例冲突时以本条为准）**：稳定分支 `main`、开发分支 `dev`（**仅本地，永不 push**，远端永远只有 `main`）；日常改动只提交 `dev`，`dev` 领先 `main` 是未发版正常状态；**不开 PR、不用 worktree、不打任何 tag、不改名/删除分支**（技能示例里的 PR/annotated tag/push tag/`develop` 占位名对本仓一律不执行）。发版唯一触发是用户原话「走git流程发版」（「发版吧」不算，先请用户说口令）→ `merge --squash dev` 到 `main` 一个 release 提交（五处版本 + CHANGELOG 转正 + 哈希重算）→ `git diff dev --stat` 验空 → `dev reset --hard main` → 只推 `origin main` 并 `ls-remote` 对账。完整编号步骤见主仓 `hermes-plugins` 的 `AGENTS.md` §4.0 / §7.4；不要提议切换流程，不要把技能示例步骤抄成本仓规则。
- **发版红线（2026-12-09）**：任何 `version` bump、`main` 更新、`git push`、公开发布前，必须先听到用户说「走git流程发版」；「开整」「重启好了」「改页面 / 加图表 / 修 bug」都不是授权。未批准只改 `dev` / 工作区并跑测试。
- `CHANGELOG.md` 的 `## [Unreleased]` 记录改动；版本号只在发布时统一 bump。
- 全仓 LF；不提交 `__pycache__/`、`data/`、`.venv/`。

