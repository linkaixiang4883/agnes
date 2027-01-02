# agnes 安装指导（写给 agent 执行）

> 你是执行安装的 agent：按 §2 → §3 → §5 顺序执行；§5 每条都要真跑并贴出真实输出。卡住就问用户，不要猜、不要绕过。
> 下文 `$HH` = Hermes 主目录（`HH="$(dirname "$(hermes config path)")"`）；`$VENV` = `$HH/hermes-agent/venv/Scripts/python.exe`（Windows）或 `$HH/hermes-agent/venv/bin/python`（macOS/Linux）。

| 项 | 值 |
|---|---|
| 包版本 | `1.3.0`（sha256 见附录 A） |
| 安装目标 | `<HERMES_HOME>/plugins/agnes/`（旧布局 `plugins/model-providers/agnes/` 请删掉） |
| 插件身份 | `kind: model-provider`，`requires_hermes: ">=1.1.0"`，注册两个 provider：`agnes`（国际站）与 `agnes-cn`（国内站） |
| 需要人做的事 | 把 key 填进 `$HH/.env`；重启桌面 App / gateway（含 Webapp） |
| 数据 | 无状态文件、不写插件目录 |

## 1. 概述

Agnes AI 的**文本模型 provider**，一次提供国际站与国内站两个并列 provider。模型：`agnes-3.1-flash`（1M，最新，reasoning）、`agnes-3.0-flash` / `agnes-2.5-flash`（512K）、`agnes-2.5-pro`（1M，reasoning），另有 `agnes-2.5-pro-beta` / `agnes-3.0-pro`（预览）。支持 vision、tool calling 与 thinking。**3.1-flash 限量开放，以账户 `/v1/models` 为准。**

边界：不改 Hermes 源码 / `config.yaml` / `auth.json`；不读写 Hermes 内部数据库；不发遥测；不读 key（由 Hermes 框架按 `env_vars` 解析）。**一个插件两个 provider 是设计**（Hermes 没有子选项），选择器里是两个并列条目。

## 2. 前置条件

- Hermes `>=1.1.0`（SDK；`hermes --version`，不满足会被干净跳过）。
- `git` 可用（Git 安装用；没有就走 §3 手工复制）。
- 至少有一把 key（只用一家就填一把）：

| provider | 站点 | 环境变量 | 申请 |
|---|---|---|---|
| `agnes` | 国际站 apihub.agnes-ai.com | `AGNES_API_KEY` | https://agnes-ai.com/ |
| `agnes-cn` | 国内站 api.agnes-ai.cn | `AGNES_CN_API_KEY` | https://platform.agnes-ai.cn/ |

**不要向用户索取 key 明文，也不要代填。** 让用户自己写进 `$HH/.env`（或自己执行 `hermes auth add agnes` / `hermes auth add agnes-cn`）。可先补占位行：

```bash
grep -q '^AGNES_API_KEY=' "$HH/.env" 2>/dev/null || echo 'AGNES_API_KEY=' >> "$HH/.env"
grep -q '^AGNES_CN_API_KEY=' "$HH/.env" 2>/dev/null || echo 'AGNES_CN_API_KEY=' >> "$HH/.env"
```

补完只检查非空（不要打印值）：`awk -F= '/^AGNES_API_KEY=|^AGNES_CN_API_KEY=/ {print $1"=" ($2=="" ? "(空)" : "(已填)")}' "$HH/.env"`。

## 3. 安装

```bash
hermes plugins install linkaixiang4883/agnes --enable
```

- 本地源码（仓库根）：`hermes plugins install "file://$PWD" --enable`（Windows 用 `file://<盘符>:/<路径>`（`file://` 后保留两斜杠））。
- 离线：复制本目录到 `$HH/plugins/agnes/`（排除 `.git` / `data` / `__pycache__`），再 `hermes plugins enable agnes`。
- 请用户重启承载进程（桌面 App / `hermes gateway run` / Webapp）；agent 不要替用户重启。

## 4. 使用

装好并重启后，在 `hermes model` 里选 `agnes` 或 `agnes-cn`（两个并列条目）；脚本里可 `hermes config set model.provider agnes`（国内站用 `agnes-cn`）。上下文窗口已由插件正式声明，不会掉回 200K 兜底。

## 5. 验收

### 5.1 清单与门禁

```bash
hermes plugins list | grep -i agnes            # 期望 enabled，版本 1.3.0
hermes plugins validate "$HH/plugins/agnes"    # 期望 Validation passed.
hermes plugins doctor "$HH/plugins/agnes"      # 期望 OK: runtime discovery, manifest parsing, import, and registration passed
```

### 5.2 注册自检（不依赖重启）

```bash
"$VENV" - "$HH" <<'PY'
import importlib.util, pathlib, sys
HH = pathlib.Path(sys.argv[1]); sys.path.insert(0, str(HH / "hermes-agent"))
p = HH / "plugins" / "agnes" / "__init__.py"
assert p.is_file(), f"缺 {p}"
spec = importlib.util.spec_from_file_location("p", p); mod = importlib.util.module_from_spec(spec); spec.loader.exec_module(mod)
from hermes_sdk.testing import FakeServices
fake = FakeServices(); svcs = fake.to_services()
profiles = {pr.name: pr for pr in (factory(svcs) for factory in mod.plugin.model_factories)}
for name, base, env in [("agnes", "https://apihub.agnes-ai.com/v1", "AGNES_API_KEY"),
                        ("agnes-cn", "https://api.agnes-ai.cn/v1", "AGNES_CN_API_KEY")]:
    assert name in profiles, f"{name} 没注册上"
    pr = profiles[name]
    assert pr.base_url == base, f"{name} base_url={pr.base_url}"
    assert tuple(pr.env_vars) == (env,), f"{name} env_vars={pr.env_vars}"
    assert pr.model_capabilities["agnes-3.1-flash"]["context_window"] == 1_048_576, f"{name} agnes-3.1-flash ctx"
    print(f"✅ {name}: {pr.base_url} env={env}")
print("OK: 两个 provider 均注册")
fake.dispose()
PY
```

### 5.3 重启后确认

`hermes plugins show agnes | grep -E '^agnes v|Status:'` → `agnes v1.3.0`、`Status: enabled`。再实际发一次聊天确认 key 可用（模型按用户套餐选择）。

## 6. 故障对照

| 症状 | 处理 |
|---|---|
| `plugins list` 没有 `agnes` | 确认目录名是 `agnes`、`$HH/plugins/agnes/plugin.yaml` 存在；旧分类布局删掉重装 |
| 显示 `disabled` | `hermes plugins enable agnes`（用 CLI，别手编 `config.yaml`） |
| 版本门控 `requires hermes >=1.1.0` | 升级 Hermes；或装匹配的旧版本 |
| 重启后注册过了但聊天鉴权失败 | key 没填 / 填错站点；回 §2 检查（只查非空） |
| `validate` 出现 private core imports | 说明装机的是旧版；按 §3 重装 1.3.0 |

## 7. 更新 / 卸载

```bash
hermes plugins update agnes
hermes plugins disable agnes
hermes plugins remove agnes
```

无数据文件需要保留。注意 `agnes` / `agnes-cn` 是 provider id，`agnes` 是插件名，不要混用。

## 8. 红线

1. 不索取、不打印、不代填 API key。
2. 不改 `config.yaml` / `auth.json` / `hermes-agent/` 下文件；不改插件源码（哈希对不上）。
3. 不绕过版本门控；装不上如实报告，不伪造输出。

---

## 附录 A：文件清单与校验和

安装完在 `$HH/plugins/agnes/` 下应恰好是这 7 个文件（含仓库根 `README.md` / `LICENSE` / `.gitignore` / `.gitattributes`） + 两份文档 `AGENT-INSTALL.md`、`CHANGELOG.md`（文档不参与校验；`__pycache__/` 是运行期产物）：

| 文件 | 字节 | sha256 |
|---|---|---|
| `__init__.py` | 6999 | `030795e87eb7ea8ab894ac4f16d52fe18d7f454a791d7832cb359b80089c73d3` |
| `plugin.yaml` | 761 | `deb5d77d85568d97b212ceec35779f4fc9108587a7a3acd0f6180de52dfbc0e4` |
| `README.md` | 1349 | `8514f96b83f8e6208202f034685349c1755d203b0f97289f58fe595a111f4d69` |
| `LICENSE` | 1072 | `fabba658a257662ac24e4dcd12ef5aa7fe947b81595098efd6f88242dc730de9` |
| `.gitignore` | 73 | `e1c067a59d37b185cca7a72105cee017f7c201052f07a0b38737eb3892d8b412` |
| `.gitattributes` | 125 | `61aad4d332ad86cf49f25e2bcc9b5b9cac06b5e60115b3b15530a672a68248cd` |
| `AGENTS.md` | 3418 | `c8d2aa00642ba03c6b9b169025bbecf7a420f9169807998d5bc80b1bc5dff945` |

自查（可选）：

```bash
cd "$HH/plugins/agnes" && find . -type f -not -name 'AGENT-INSTALL.md' -not -name 'CHANGELOG.md' -not -path '*__pycache__*' -print0 | xargs -0 sha256sum | sort
```

---
