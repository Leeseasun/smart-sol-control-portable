# Smart Sol Control Portable

Smart Sol Control Portable 是一个面向 Codex 的自动成本路由 overlay。它保留 canonical [Sol Control](https://github.com/yehyakin/codex-sol-control) 的 `$sol-control` 工作流，同时让普通 coding/repository task 默认采用 `Luna -> Terra -> Sol`：Luna 处理大量清晰执行，Terra 处理普通与困难实现，Sol 只负责高价值规划和必要审核。

Portable source 与 installed runtime 完全分离。此仓库不包含 Codex 登录、API key、session、token 或其他 credentials，也不会复制整个 `~/.codex`。安装器只通过 allowlist 管理 `smart-*` agents、`smart-route` skill、一个很短的 global AGENTS block、三个用户配置键和自己的 state。

## Architecture

```text
User request
  -> Luna Low router
     -> Luna Direct (simple/mechanical)
     -> Terra Medium (normal feature/integration)
     -> Terra High (difficult bounded implementation)
     -> Sol Planner -> Luna/Terra workers -> Sol Reviewer (complex/high-risk)
```

默认用户模型是 `gpt-5.6-luna`，reasoning 是 `low`。Custom agents 固定为 Luna Medium、Terra Medium、Terra High、Sol Planner High 和 Sol Reviewer High。并发上限使用当前 Codex 支持的 `agents.max_concurrent_threads_per_session = 4`；是否真正并行仍由实时容量和 write-scope 独立性决定。

## First install

需要 Git、Codex CLI 和 Python 3.11+。macOS 上如果系统 Python 较旧，wrapper 会自动发现 Codex bundled Python；不会修改系统 Python。

macOS / Linux：

```bash
cd ~/Developer/smart-sol-control-portable
./install.sh
```

Windows PowerShell：

```powershell
cd $HOME\Developer\smart-sol-control-portable
.\install.ps1
```

安装器会获取并验证 `UPSTREAM_VERSION` 中 pinned 的 upstream commit，先运行 upstream validation 与 install check，再安装原版 Sol Control 和 Smart overlay。它不会默认跟随 `main`。

## Daily use

重新启动 Codex 后，普通 coding/repository task 会自动使用 `$smart-route`，开头只显示一条简短 route 信息。一般不需要手动指定模型。

显式 override 永远优先：

- `use Luna`：Luna。
- `use Terra`：Terra。
- `use Sol`：Sol planner。
- `do not use subagents`：不委派。
- `$sol-control`：完整使用原版 Sol Control。
- `$smart-route`：显式使用 Smart Router。

## Doctor

```bash
./doctor.sh
```

Doctor 检查 Codex、登录、pinned upstream、Smart skill、五个 agents、默认模型、TOML、managed block、ownership、secrets 和当前目录的 project override。文件/config 校验与真实模型调用证据分开报告；不会为了诊断大量消耗 credits。

## Update

同一 pin 的安全重装/同步：

```bash
./update.sh
```

只查看 upstream 状态，不修改：

```bash
./update.sh --check-upstream
```

只有显式升级才更新稳定版 pin，并在安装前运行 upstream 与 portable tests：

```bash
./update.sh --upgrade-upstream
```

## Uninstall

```bash
./uninstall.sh
```

只移除 Smart Router 自己拥有的内容，并恢复安装前的 model、reasoning 和 managed concurrency 值。原版 Sol Control、其他 skills、agents、MCP、sandbox、approval、providers 与 project config 保留不变。

恢复最近一个 Smart backup：

```bash
./uninstall.sh --restore-latest
```

## Backups and ownership

Backups 位于：

```text
~/.codex/smart-sol-control/backups/
```

State 位于 `~/.codex/smart-sol-control/state.json`，记录 source/installed hashes、portable/upstream version、install time 和 backup path。至少保留最近五份（当前实现保留十份）。如果 managed runtime 文件或 managed config key 被手工修改，后续 install/update/uninstall 会先备份，然后以 `User-modified managed file detected` 阻止覆盖。

## New computer

```bash
git clone <your-private-repository> ~/Developer/smart-sol-control-portable
cd ~/Developer/smart-sol-control-portable
./install.sh
```

Windows 使用 `.\install.ps1`。每台电脑分别运行 `codex login`；不同 OpenAI account 会使用该账号自己的认证、模型权限和 quota。Router 本身 account agnostic。如果账号没有 Luna/Terra/Sol 权限，doctor 不会静默改用更昂贵模型。

## Security

在 commit 或 push 前运行：

```bash
./test.sh
./doctor.sh
```

测试会扫描常见 OpenAI/GitHub tokens、bearer tokens、private keys、auth/session 文件和 cookies。Private GitHub 也不能保存 credentials。不要把整个 `~/.codex`、`auth.json`、cookies、history 或 machine state 放入本仓库。
