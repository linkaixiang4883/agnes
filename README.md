# agnes

[![Hermes](https://img.shields.io/badge/Hermes-%E2%89%A5%201.1.0-6e56cf?style=flat-square)](https://github.com/NousResearch/hermes-agent)
![version](https://img.shields.io/badge/version-1.3.0-2f81f7?style=flat-square)
![license](https://img.shields.io/badge/license-MIT-3fb950?style=flat-square)

把 Agnes AI 的文本模型接进 Hermes：同时提供两个并列的模型提供方（provider）—— `agnes`（国际站）与 `agnes-cn`（国内站）。内置 `agnes-3.1-flash`（1M，最新；限量开放，以账户目录为准）、`agnes-3.0-flash`、`agnes-2.5-flash`（512K，免费）和 `agnes-2.5-pro`（1M，支持 reasoning）；另有预览模型 `agnes-2.5-pro-beta` / `agnes-3.0-pro`。

## 安装

```bash
hermes plugins install linkaixiang4883/agnes --enable
```

需要 Hermes `>=1.1.0`。

## 配置

- API key：国际站用 `AGNES_API_KEY`，国内站用 `AGNES_CN_API_KEY`；写进 `$HERMES_HOME/.env`，或用 `hermes auth add agnes` / `hermes auth add agnes-cn`。
- 选择：安装后重启桌面 App 或 `hermes gateway run`；在 `hermes model` 里选 provider `agnes` 或 `agnes-cn`（两个是并列条目，按需选）。

## 数据

无插件状态文件，运行时不写盘。

## 文档

- [AGENT-INSTALL.md](AGENT-INSTALL.md)：安装、依赖与验收
- [CHANGELOG.md](CHANGELOG.md)：版本变更
