# agnes

Hermes Agent 插件：Agnes AI 文本模型 provider（国际站 / 国内站）

## 安装

```bash
hermes plugins install linkaixiang4883/agnes --enable
```

- 要求 Hermes `>=0.23.1`（使用 `ProviderProfile.static_models` / `provider_overlay` 正式面）。
- 本仓库根目录就是插件；安装时不要再带子目录。
- 安装后按插件类型重启承载进程（dashboard / gateway / 桌面 App），详见安装文档。
- 从本地源码安装：`hermes plugins install "file://C:/path/to/agnes" --enable`（Windows 上 `file://` 必须两斜杠）。

## 文档

- [AGENT-INSTALL.md](AGENT-INSTALL.md)：完整安装、依赖与验收步骤
- [CHANGELOG.md](CHANGELOG.md)：版本变更

## 版本

当前 `1.1.1`。状态数据写在 `$HERMES_HOME/plugin-data/agnes/`，不写插件目录。
