# GitNexus 上手与部署计划

> 目标：(1) 快速吃透 GitNexus 架构；(2) 在 WSL2 Ubuntu Docker 上完成一次部署、被 Claude / Codex / Trae 等多家 Agent 共享；(3) 判定纯 code-agent 场景是否还需要 `--embeddings`。
> 现状：GitNexus 是 monorepo（`gitnexus/` + `gitnexus-web/` + `gitnexus-shared/`），核心是一条 12 段 DAG 索引流水线 + LadybugDB 图库 + MCP/HTTP 双前端。

---

## 一、快速熟悉系统架构（建议 1.5 ~ 2 天）

下面四步按顺序读，每一步都给出"读完应该能回答的问题"作为自测，以及对应改造任务的入口文件。**不需要先跑代码**，纯阅读 + 极少量探针式实验即可。

### Step 1 · 鸟瞰：3 份必读文档（约 1 小时）

| 文档 | 关键收获 |
|---|---|
| `README.md` | 产品定位（"为 AI agent 建神经系统"）、CLI vs Web UI 两种模式、16 个 MCP 工具列表、Docker 镜像情况 |
| `ARCHITECTURE.md` | **整篇精读**。Monorepo 布局、`index → graph → tools` 全流程、12 段 Pipeline DAG、Call-Resolution DAG（legacy）、Scope-Resolution Pipeline（RFC #909 Ring 3）、LadybugDB schema |
| `AGENTS.md` | 团队对 Agent 的硬规则（impact → edit → detect_changes → commit），写代码前怎么用 GitNexus 自身的工具，hook 环境变量 |

读完应该能回答：
1. 一次 `gitnexus analyze` 触发哪些阶段？数据最终落到哪里？（答案在 ARCHITECTURE §Pipeline Phase DAG + §Storage）
2. Legacy DAG 和 Scope-Resolution 两条路径如何并存？谁是 primary？（答案在 ARCHITECTURE §Coexistence + `registry-primary-flag.ts`）
3. 同一个 MCP 服务进程怎么服务多个 repo？（答案在 README §Multi-Repo MCP Architecture）

### Step 2 · 沿着 entry point 走一遍真实调用链（约 2 ~ 3 小时）

不要泛读 `src/`。沿着用户视角的 4 条主路径，每条只读 5 ~ 10 个关键文件即可拉通：

| 主路径 | 入口 → 关键文件链路 |
|---|---|
| **A. 索引一个 repo** | `gitnexus/src/cli/analyze.ts` → `runFullAnalysis` (`run-analyze.ts`) → `runPipelineFromRepo` (`pipeline.ts`) → `pipeline-phases/*` → `lbug-adapter.ts` |
| **B. MCP 工具响应** | `gitnexus/src/cli/mcp.ts` → `mcp/server.ts` → `LocalBackend` → `tools.ts` + `resources.ts` |
| **C. HTTP 服务（被 web/Docker 用）** | `gitnexus/src/cli/serve.ts` → `api.ts` + `mcp-http.ts` |
| **D. 一次调用如何被解析成 CALLS 边** | Legacy：`call-extractors/*` → `call-processor.ts`（6 stages：extract → classify → infer-receiver → select-dispatch → resolve-target → emit-edge）；Migrated（Python / C# / TS）：`scope-resolution/pipeline/run.ts` → `passes/*` → `graph-bridge/*` |

读完应该能回答：
- 增加一个新语言要改哪些位置？（命中 ARCHITECTURE §"Where to change what" 表 + §Per-language registration）
- 我要新增一种 MCP 工具，从哪改？（`src/mcp/server.ts` + `tools.ts`）
- 索引时跑了几十秒，时间花在哪？（看 `run-analyze.ts` 的 `[0-60%][60-85%][85-90%]` 阶段标注 + `PROF_SCOPE_RESOLUTION=1`）

### Step 3 · 把 GitNexus 自己当数据集"自指"探索（约 1 小时，立竿见影）

GitNexus 本仓库已经被自己索引过（`AGENTS.md` 里写明 4325 symbols / 10556 relationships / 300 flows）。用它自己分析自己是最高效的熟悉手段：

```bash
# 0. 确认本仓库已索引；没有就先建索引（见第二节）
gitnexus list
gitnexus status

# 1. 浏览所有功能社区（Leiden 聚类的结果）
# 在 MCP 客户端中 READ resource: gitnexus://repo/GitNexus/clusters

# 2. 查看具体某个流程的步骤
# READ gitnexus://repo/GitNexus/processes
# READ gitnexus://repo/GitNexus/process/<某个 process 名>

# 3. 对核心函数做 360° 上下文（直接在 Claude/Codex 里说出来即可）
gitnexus_context({ name: "runFullAnalysis" })
gitnexus_context({ name: "processCalls" })

# 4. 影响分析 - 改造前先看 blast radius
gitnexus_impact({ target: "lookupMethodByOwnerWithMRO", direction: "upstream", minConfidence: 0.7 })

# 5. 跨模块查询
gitnexus_query({ query: "embedding generation pipeline" })
gitnexus_query({ query: "language provider hook" })
```

这一步的目的是**用产品形态本身建立你的脑内模型**——比直接读 src 快一个数量级。

### Step 4 · 改造前的 "可修改区域" 速查（约 30 分钟）

把 ARCHITECTURE.md 的两张表当作脑内地图，按这两张表里的入口去改：

- `ARCHITECTURE.md` §"Where to change what"：CLI / 解析 / Schema / MCP / 跨 repo / 搜索 / Embedding / Wiki / 语言 / Import / Call / 类型 / Worker / Web UI / CI 一一对应文件夹。
- `ARCHITECTURE.md` §"How to add a new phase"：增加流水线阶段的标准模板（4 行代码 + 一处导出 + 一处注册）。

并务必读两条**硬约束**（CLAUDE.md / AGENTS.md 都提到）：
1. 共享 ingestion 代码（`gitnexus/src/core/ingestion/`）**不得**出现具体语言名称——通过 `LanguageProvider` 钩子接入。
2. 改任何代码前先跑 `gitnexus_impact({ target, direction: "upstream" })`，提交前跑 `gitnexus_detect_changes()`。

### 自测清单（完成上面四步后能勾的项）

- [ ] 能用一张图画出从 CLI 命令 → 内存图 → LadybugDB → MCP 工具响应的全流程
- [ ] 能说出 12 段 pipeline phase 中至少 8 段的输入输出
- [ ] 能区分 `Call-Resolution DAG` 与 `Scope-Resolution Pipeline` 各覆盖哪些语言、为什么并存、怎么平迁
- [ ] 能定位"如果我要支持一门新语言，最少改哪几个文件"
- [ ] 能区分一次 `analyze` 跑完后哪些产物来自磁盘缓存（`.gitnexus/parse-cache/`）、哪些是 Lbug 持久化、哪些是注册表

---

## 二、WSL2 Ubuntu Docker 部署，并让 Claude / Codex / Trae 共享同一份索引

### 关键设计取舍

GitNexus 有两种"服务端"形态，弄清楚再选：

| 形态 | 协议 | 启动方式 | 适用 |
|---|---|---|---|
| **MCP stdio**（推荐给本地 Agent） | stdio JSON-RPC | `gitnexus mcp` | Claude Code / Codex / Cursor / Windsurf / OpenCode — 这些工具原生支持 stdio MCP |
| **HTTP API** | REST / SSE | `gitnexus serve --host 0.0.0.0 --port 4747` | Web UI、跨主机调用、不支持 stdio 的工具（如 Trae 大概率走这条） |

> **核心机制**：所有 `gitnexus analyze` 都会把索引写到 `<repo>/.gitnexus/`，并在 `~/.gitnexus/registry.json` 里登记。**只要多个 Agent 进程共享同一个 `$HOME`（也就是同一份 `registry.json`），它们就自动看到同一组 repo 索引。** 这是跨 Agent 共享存储的关键。
>
> Docker 容器内对应的目录是 `/data/gitnexus`（通过 `GITNEXUS_HOME=/data/gitnexus` 指定，由 `gitnexus-data` 命名卷持久化）。

### 推荐部署拓扑

> **2026-05 实测修正：不要再把方案 A 作为推荐方案。**
>
> 结合本机验证结果（Windows 侧 Codex / Claude Code 作为主力 Agent，GitNexus 安装在 WSL 后通过 `wsl.exe` 暴露 stdio MCP），**WSL Ubuntu 原生安装 + Windows Agent 跨 WSL 调 stdio MCP 是当前最不合适的方案**。它理论上能共享 WSL 内的 `~/.gitnexus/registry.json`，但实际会引入终端输入、路径、HOME/registry、后台进程和代理配置等问题。
>
> 当前推荐顺序改为：
> 1. **方案 C：Windows 原生安装 GitNexus（推荐）** —— Windows Codex / Claude Code 直接调用 Windows 本地 `gitnexus mcp`。
> 2. **方案 B：Docker / HTTP API（备选）** —— 给 Trae、Web UI 或只支持 HTTP 的工具使用。
> 3. **方案 A：WSL Ubuntu 原生安装（不推荐，仅限 WSL 内部 Agent）** —— 不再用于 Windows 侧 Codex / Claude Code 的 MCP。

#### 方案 A — WSL Ubuntu 原生安装（已废弃，不推荐给 Windows 侧 Agent）

**结论：不要再采用本方案作为 Windows Codex / Claude Code 的 GitNexus MCP 接入方式。**

原设想是：GitNexus 安装在 WSL Ubuntu 内，Windows 侧 Agent 通过如下 stdio MCP 配置跨进 WSL：

```toml
[mcp_servers.gitnexus]
command = "wsl"
args = ["-d", "Ubuntu-22.04", "--", "/home/admin/bin/gitnexus-mcp"]
```

或通过 Claude Code：

```powershell
claude mcp add -s user gitnexus -- wsl -d Ubuntu-22.04 -- /home/admin/bin/gitnexus-mcp
```

实测后发现这条路线不适合当前环境，原因如下：

1. **会污染 Windows 侧 Codex TUI 的终端输入模式**。Windows 侧 MCP 子进程启动 `wsl.exe` 后，Codex 中 Backspace / Delete / 左右方向键可能被当作 ANSI 序列输入，表现为 `[3~`、`[D` 等字符。
2. **wrapper 方案不稳定**。为了让非交互 WSL 启动时加载 nvm，需要额外维护 `/home/admin/bin/gitnexus-mcp`；但 wrapper、`.profile`、nvm、pnpm/npm 全局包路径都可能成为故障点。
3. **Windows 与 WSL 的 registry/HOME 分裂**。Windows 原生 GitNexus 使用 `C:\Users\admin\.gitnexus\registry.json`，WSL GitNexus 使用 `/home/admin/.gitnexus/registry.json`；跨环境共享并不自然。
4. **路径语义不一致**。Windows repo 路径是 `D:\...`，WSL 里是 `/mnt/d/...`；索引、registry、错误信息和 Agent 传参都容易混杂。
5. **HTTP 兜底也会增加复杂度**。如果改成 WSL 常驻 `gitnexus serve` + Windows HTTP MCP，还要维护后台进程、端口、`NO_PROXY=localhost,127.0.0.1,::1` 等配置；对本地 Agent 日常开发来说过重。

因此，本方案只适合以下窄场景：

- Agent 本身也运行在 WSL 内；或
- 你只在 WSL shell 中直接使用 `gitnexus analyze/list/status`；或
- 临时用 WSL 做 Linux native binding 验证，不把它接到 Windows Codex / Claude Code。

如果已经按旧方案配置过，清理方向是：

```bash
# WSL 内停止残留进程
pkill -f 'gitnexus mcp' || true
pkill -f 'gitnexus serve' || true
pkill -f 'npm install gitnexus' || true

# 删除 WSL wrapper
rm -f ~/bin/gitnexus-mcp ~/bin/gitnexus-mcp.bak

# 卸载 WSL 内 GitNexus（按实际安装方式执行）
npm uninstall -g gitnexus || true
pnpm remove -g gitnexus || true
hash -r
which -a gitnexus || echo "gitnexus removed from WSL PATH"

# 可选：备份 WSL 全局 registry，确认 Windows 方案稳定后再删除
mv ~/.gitnexus ~/.gitnexus.backup-before-windows-migration 2>/dev/null || true
```

Windows 侧也要移除旧 MCP 配置：

```cmd
codex mcp remove gitnexus
claude mcp remove gitnexus -s user
```

> 后续不要再恢复 `C:\Users\admin\bin\gitnexus-mcp.cmd`、`/home/admin/bin/gitnexus-mcp`，也不要再把 Codex / Claude 的 MCP command 配成 `wsl -d Ubuntu-22.04 ...`。

#### 方案 B — Docker Compose / HTTP API（适合 Trae、Web UI 或只支持 HTTP 的工具）

如果 Trae（或某些不支持 stdio MCP 的工具）只能走 HTTP API，可以使用 Docker 或 `gitnexus serve` 提供 HTTP 服务：

```powershell
# Windows Docker Desktop 环境：从 GitNexus 仓库根目录启动官方 compose
cd D:\explore_project\abhigyanpatwari_GitNexus

# 指向需要让容器读取的宿主机代码目录；容器内映射为 /workspace（只读）
$env:WORKSPACE_DIR = "D:\explore_project"
docker compose up -d
```

官方 `docker-compose.yaml` 会启动两个容器：

| 服务 | 镜像 | 端口 | 用途 |
|---|---|---|---|
| `gitnexus-server` | `ghcr.io/abhigyanpatwari/gitnexus:latest` | `4747` | HTTP API / Streamable HTTP MCP / 索引后端 |
| `gitnexus-web` | `ghcr.io/abhigyanpatwari/gitnexus-web:latest` | `4173` | 静态 Web UI |

启动后验证：

```powershell
docker compose ps
curl http://localhost:4747/api/health
```

访问入口：
- Web UI：`http://localhost:4173`
- HTTP API：`http://localhost:4747`
- Streamable HTTP MCP：`http://localhost:4747/api/mcp`

首次索引容器可见的仓库时，进入 server 容器执行 `gitnexus analyze`。例如宿主机 `D:\explore_project\abhigyanpatwari_GitNexus` 在容器内对应 `/workspace/abhigyanpatwari_GitNexus`：

```powershell
docker compose exec gitnexus-server gitnexus analyze /workspace/abhigyanpatwari_GitNexus
docker compose exec gitnexus-server gitnexus list
```

> README 中也有 `gitnexus index /workspace/my-repo` 示例，但当前 CLI 的 `index` 命令语义是“注册已有 `.gitnexus/` 索引目录”，不是首次分析源码。首次建立索引仍应使用 `gitnexus analyze <path>`。

如果容器需要复用宿主 GitNexus registry，默认命名卷 `gitnexus-data` 与宿主 `~/.gitnexus` 是隔离的，需要改成 bind mount。Windows 下建议显式绑定到 `%USERPROFILE%\.gitnexus`：

```yaml
# docker-compose.override.yaml （新建即可，不动原文件）
services:
  gitnexus-server:
    volumes:
      - ${USERPROFILE}/.gitnexus:/data/gitnexus
      - ${WORKSPACE_DIR:-./workspace}:/workspace:ro
```

如果使用 Linux / WSL shell，bind mount 可以写成：

```yaml
services:
  gitnexus-server:
    volumes:
      - ${HOME}/.gitnexus:/data/gitnexus
      - ${WORKSPACE_DIR:-./workspace}:/workspace:ro
```

注意：如果 Windows 设置了 `http_proxy` / `https_proxy`，本地 HTTP MCP 还需要设置：

```powershell
setx NO_PROXY "localhost,127.0.0.1,::1"
setx no_proxy "localhost,127.0.0.1,::1"
```

> 容器、WSL、Windows 原生 GitNexus **不要同时对同一个 repo 跑 `gitnexus analyze`**，否则可能触发 LadybugDB 单写锁冲突（`.gitnexus/lbug.lock`）。约定：只让一个环境负责 analyze，其他环境只读或只提供 HTTP 服务。

停止服务：

```powershell
docker compose down
```

如需连索引数据一起清理，再删除命名卷；默认不要删卷，避免丢失 `/data/gitnexus` 下的 registry 和索引数据。

#### 方案 C — Windows 直接 npm 安装（当前推荐）

当前环境下，Codex / Claude Code 都主要运行在 Windows 侧，因此最稳的部署方式是：**GitNexus 也安装在 Windows 侧，Agent 通过本机 stdio MCP 直接调用 Windows 的 `gitnexus mcp`**。

理由：

- 不再启动 `wsl.exe`，避免破坏 Codex TUI 的 Backspace / Delete / 方向键输入。
- Codex、Claude Code、GitNexus 共享同一个 Windows HOME：`C:\Users\admin\.gitnexus\registry.json`。
- repo 路径统一使用 Windows 路径（如 `D:\explore_project\...`），避免 `/mnt/d/...` 与 `D:\...` 混用。
- 符合 README 推荐的 CLI + MCP 模式：全局安装 `gitnexus`，再用本地 `gitnexus mcp` 提供 stdio MCP。

2026-05-20 Windows 实测环境：

```powershell
node -v        # v24.15.0
npm -v         # 11.12.1
git --version  # git存在就可以，版本没要求
```

实测安装命令（使用 npmmirror，适合国内网络）：

```powershell
$env:GITNEXUS_SKIP_OPTIONAL_GRAMMARS = "1"
npm install -g gitnexus --registry=https://registry.npmmirror.com

gitnexus --version
gitnexus --help
```

实测结果：
- `npm install -g gitnexus --registry=https://registry.npmmirror.com` 约 1 分钟完成。
- 安装过程中出现 `boolean@3.2.0` deprecated warning，不影响使用。
- `gitnexus --version` 输出 `1.6.5`。
- `GITNEXUS_SKIP_OPTIONAL_GRAMMARS=1` 会跳过 Dart/Proto 可选 grammar 的原生编译，换取 Windows 上更稳定、更快的安装。

用 Windows 路径索引 repo：

```powershell
cd D:\explore_project\abhigyanpatwari_GitNexus
gitnexus analyze --force --skip-embeddings
gitnexus list
```

Codex 不要再使用 README 的 `npx -y gitnexus@latest mcp` 形式。2026-05-25 复测发现，Codex 能读取该配置，但 MCP 启动阶段会卡在 `npx` / npm 临时安装链路，导致 GitNexus MCP 没有真正连上：

```powershell
codex mcp remove gitnexus
codex mcp add gitnexus -- npx -y gitnexus@latest mcp
codex mcp get gitnexus
```

失败证据：

```text
MCP server stderr (npx): npm error Cannot destructure property 'package' of 'node.target' as it is null.
```

根因：这条命令每次让 Codex 通过 `npx` 执行 `npm exec gitnexus@latest mcp`，在本机 `node v24.15.0` + `npm 11.12.1` + Windows 环境下，npm Arborist 在 `_npx` 临时目录重建 GitNexus 依赖时崩溃。全局安装的 `gitnexus@1.6.5` 本身是正常的；直接启动全局 `gitnexus.cmd mcp` 可完成 MCP `initialize` 和 `tools/list` 握手，并返回 `list_repos` / `query` 等工具。

Codex 推荐改为和 Claude Code 一样调用已全局安装的 GitNexus：

```powershell
codex mcp remove gitnexus
codex mcp add gitnexus -- cmd /c gitnexus mcp
codex mcp get gitnexus
```

对应 `C:\Users\admin\.codex\config.toml`：

```toml
[mcp_servers.gitnexus]
command = "cmd"
args = ["/c", "gitnexus", "mcp"]
startup_timeout_sec = 120
```

实测修复结果：更新 `C:\Users\admin\.codex\config.toml` 后，Codex 可正常连接 GitNexus MCP。注意：直接在 PowerShell 中运行 `gitnexus` 可能命中 `gitnexus.ps1` 并被执行策略拦截；`cmd /c gitnexus mcp` 会走 Windows npm shim，绕开 PowerShell 执行策略。

Claude Code 同样不要直接照抄 README 的 Windows `npx -y` 命令。实测命令：

```powershell
claude mcp add gitnexus -- cmd /c npx -y gitnexus@latest mcp
```

会失败：

```text
error: unknown option '-y'
```

根因是当前 Claude Code / Windows PowerShell 组合下，`-y` 容易被 Claude Code 参数解析吞掉，而不是稳定地传给 `npx`。推荐改为调用已全局安装的 `gitnexus`：

```powershell
claude mcp remove gitnexus -s user
claude mcp add -s user gitnexus cmd /c gitnexus mcp
claude mcp list
```

实测结果：

```text
Added stdio MCP server gitnexus with command: cmd /c gitnexus mcp to user config
File modified: C:\Users\admin\.claude.json
gitnexus: cmd /c gitnexus mcp - ✓ Connected
```

如果希望进一步消除 PATH 歧义，也可以把 Claude / Codex 都配置成 `gitnexus.cmd` 的绝对路径。先定位：

```powershell
where gitnexus
```

本机示例路径：

```text
D:\develop_tools\nvm4w\nodejs\gitnexus.cmd
```

绝对路径形式：

```powershell
claude mcp remove gitnexus -s user
claude mcp add -s user gitnexus cmd /c D:\develop_tools\nvm4w\nodejs\gitnexus.cmd mcp

codex mcp remove gitnexus
codex mcp add gitnexus -- cmd /c D:\develop_tools\nvm4w\nodejs\gitnexus.cmd mcp
```

当前实测可用的最小稳定组合是：
- Codex：`codex mcp add gitnexus -- cmd /c gitnexus mcp`，已成功连接。
- Claude Code：`claude mcp add -s user gitnexus cmd /c gitnexus mcp`，已成功连接。

### 跨 Agent 共享存储清单（决策表）

| Agent | 协议 | 配置位置 | 让它看到同一索引的方法 |
|---|---|---|---|
| Claude Code | stdio MCP | `claude mcp add` | Windows 本地 `gitnexus.cmd mcp`（方案 C） |
| Codex | stdio MCP | `~/.codex/config.toml` / `codex mcp add` | Windows 本地 `gitnexus.cmd mcp`（方案 C） |
| Cursor | stdio MCP | `~/.cursor/mcp.json` | Windows 本地 `gitnexus.cmd mcp`（方案 C） |
| Windsurf / OpenCode | stdio MCP | 各自配置 | Windows 本地 `gitnexus.cmd mcp`（方案 C） |
| **Trae**（按 SOP 推测原生不支持 stdio MCP，或仅支持 HTTP） | HTTP | Trae 的工具/Agent 配置面板 | 指向 `http://127.0.0.1:4747/api/mcp` 或 `http://localhost:4747`（方案 B） |
| Web UI（gitnexus.vercel.app 或本地 4173） | HTTP | 自动检测 | `gitnexus serve` / Docker HTTP backend（方案 B） |

> Trae 的 MCP 支持情况请在你的版本里确认；如果它支持 stdio，优先复用方案 C 的 Windows 本地 `gitnexus.cmd mcp`。

### 一次性部署 Checklist

1. [ ] 清理旧 WSL bridge：停止 `gitnexus mcp/serve` 进程，删除 `~/bin/gitnexus-mcp*`，移除 Codex/Claude 中的 `wsl -d Ubuntu-22.04 ...` MCP 配置
2. [ ] 在 Windows 确认 Node 满足 GitNexus 要求：`node -v` 应为 `>=22.0.0`；本机实测为 `v24.15.0`
3. [ ] Windows 全局安装 GitNexus：`$env:GITNEXUS_SKIP_OPTIONAL_GRAMMARS="1"; npm install -g gitnexus --registry=https://registry.npmmirror.com`
4. [ ] 在 Windows repo 路径下跑：`gitnexus analyze --force --skip-embeddings`
5. [ ] `gitnexus list` / `gitnexus status` 验证 registry 与索引
6. [ ] Codex 配置 MCP：`codex mcp add gitnexus -- cmd /c gitnexus mcp`（不要用会触发 npm `_npx` 临时安装崩溃的 `npx -y gitnexus@latest mcp` 形式）
7. [ ] Claude Code 配置 MCP：`claude mcp add -s user gitnexus cmd /c gitnexus mcp`（不要用会报 `unknown option '-y'` 的 `cmd /c npx -y ...` 形式）
8. [ ] 在每个 Agent 里发一句 "list_repos" 试验，看到注册的所有 repo 即成功
9. [ ] 如需 Web UI / HTTP API / Trae：启动 Docker 方案 B，`$env:WORKSPACE_DIR="D:\explore_project"; docker compose up -d`，验证 `http://localhost:4173` 与 `http://localhost:4747/api/health`


---

## 三、是否需要 `--embeddings`？（结论 + 分场景判定）

### 结论先行

**给纯 code agent 用、并且已经有 LLM Wiki 类文档存在的场景：默认不跑 `--embeddings`，仅构建 AST + 图即可。** 具体理由：

1. **GitNexus 的核心能力不依赖 embeddings**。AST + 关系图（CALLS / IMPORTS / EXTENDS / IMPLEMENTS / HAS_METHOD / METHOD_OVERRIDES / MEMBER_OF / STEP_IN_PROCESS / HANDLES_ROUTE / QUERIES …）已经撑起所有"硬"工具：`context` / `impact` / `detect_changes` / `rename` / `cypher` / `api_impact` / `route_map` / `tool_map` / `shape_check`。这九个工具中没有一个需要向量。
2. **Embeddings 只额外加强一种工具：`query`（process-grouped 混合搜索 = BM25 + 语义 + RRF）**。没有 embeddings 时 `query` 自动退化到 BM25 + RRF，对**关键词/标识符级**查询命中率几乎不掉；只在做"概念检索"（如"哪里做了节流？"）时才有可感差距。
3. **Agent 自带的语义能力可以替代向量召回**。LLM 自身能把"概念"映射到候选标识符再调用 `query`/`context`/`cypher`。当 LLM Wiki 文档已经把模块名、关键 API、术语都翻译过一次后，agent 几乎不会直接用模糊概念去 `query`。
4. **代价不小**：embeddings 模型 Snowflake arctic-embed-xs（384D）；存放在独立 `Embedding` 表；首次生成会拖慢 analyze（`90-98%` 段）；磁盘也膨胀；默认在节点数 > 50,000 时自动跳过（见 `embedding-mode.ts` `DEFAULT_EMBEDDING_NODE_LIMIT = 50_000`）。

### 什么时候确实值得开 `--embeddings`

打勾两条及以上再开：

- [ ] 你会大量直接对 GitNexus 提自然语言概念查询（"找跟 retry 有关的代码"、"哪里在做幂等？"），而不是从 wiki 起步
- [ ] 仓库较小（< 50k 个图节点，否则会被默认上限自动跳过）
- [ ] 团队里有非 LLM 的人类用户也走 web UI / `query`
- [ ] 计划用 `gitnexus wiki` 生成或刷新 LLM Wiki —— 这个命令本身会从图取材，但 RAG 阶段有 embedding 会更稳

### 推荐操作流

```bash
# 默认上手：纯图，不要向量
gitnexus analyze --skip-embeddings

# 实际用一两周后做评估：
#   - 看 .gitnexus/meta.json 的 stats（节点数、关系数）
#   - 看 Agent 的 query 实际命中率，BM25 是否够用
# 真不够时，单独补一次（不会重建图）：
gitnexus analyze --embeddings

# 保持运行后续仍要"保留向量"，记住 RUNBOOK 提醒：
#   后续每次 analyze 都要带 --embeddings，否则 --drop-embeddings 之外的默认路径也可能丢
#   （`embedding-mode.ts` 的 deriveEmbeddingMode 给的兜底是 hasExisting 时默认 preserve，
#    但 RUNBOOK 仍然建议显式带上以防误操作）
```

### "AST 语法树就够了吗？"的精确回答

严格说，**不是只有 AST，而是 AST 衍生出来的关系图**。一次 `analyze` 即便加 `--skip-embeddings`，仍然会跑完：

1. **scan / structure** — 文件树、CONTAINS 边
2. **parse** — 用 tree-sitter 提取 Symbol（Function / Class / Method / Interface …）与本文件内的 IMPORTS / CALLS / EXTENDS
3. **routes / tools / orm** — 路由、工具、ORM 提取
4. **crossFile** — 跨文件类型传播（这是 GitNexus 比纯 AST 强的地方）
5. **mro** — METHOD_OVERRIDES / METHOD_IMPLEMENTS（含 MRO 走法：C3 / first-wins / ruby-mixin）
6. **communities** — Leiden 社区检测
7. **processes** — 从 entry point 抽出执行流

只有 **embeddings 流水线（pipeline 完成后的 88% ~ 98%）**会被跳过。换言之：跳过 embeddings ≠ 跳过任何"结构推理"，跳过的只是"语义搜索这一个增量能力"。这对 code agent 是非常划算的取舍。

---

## 附录：常用速查

### 故障速查
| 现象 | 第一步 |
|---|---|
| MCP 工具说 index stale | `gitnexus analyze`（增量；不丢向量） |
| `No indexed repos yet` | 在目标 repo 跑 `gitnexus analyze`，然后重启 Agent 会话 |
| LadybugDB lock 报错 | 关掉所有跑 analyze / serve / mcp 的进程，再重试（RUNBOOK §LadybugDB） |
| 多 repo 时工具用错了 repo | 显式传 `repo: "<name>"`；或先 `list_repos` |
| 多 agent 看到的 repo 不一样 | 检查它们的 `$HOME` 是否一致，看 `~/.gitnexus/registry.json` |

### 关键路径速查（按 ARCHITECTURE §"Where to change what" 整理）
| 想改什么 | 起点 |
|---|---|
| CLI 子命令 | `gitnexus/src/cli/<name>.ts` + `index.ts` |
| 流水线 | `gitnexus/src/core/ingestion/pipeline-phases/` |
| 图 schema / LadybugDB | `gitnexus/src/core/lbug/schema.ts` |
| MCP 工具 / 资源 | `gitnexus/src/mcp/server.ts` + `tools.ts` + `resources.ts` |
| 跨 repo group | `gitnexus/src/core/group/` |
| Embedding | `gitnexus/src/core/embeddings/` + `embedding-mode.ts` + `run-analyze.ts` |
| 一门新语言 | 实现 `LanguageProvider`（+ 可选 `ScopeResolver`），注册到 `languages/index.ts` 和 `SCOPE_RESOLVERS`；CI 平迁开关 `MIGRATED_LANGUAGES`（`registry-primary-flag.ts`） |
