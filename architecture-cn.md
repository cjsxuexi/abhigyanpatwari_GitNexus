# 架构 — GitNexus

单仓库：**CLI/MCP**（`gitnexus/`）+ **浏览器 UI**（`gitnexus-web/`）。

> 本文以 `ARCHITECTURE.md` 的整体架构为基础，补充并细化 `gitnexus analyze` 的完整执行流程。路径若未特别说明，均相对于 `gitnexus/`。

## 仓库结构

| 路径 | 作用 |
| --- | --- |
| `gitnexus/` | npm 包 `gitnexus`：CLI、MCP server（stdio）、HTTP API、ingestion pipeline、LadybugDB 图、embeddings。 |
| `gitnexus-web/` | Vite + React 薄客户端：图浏览器 + AI 聊天。所有查询经由 `gitnexus serve` HTTP API。 |
| `gitnexus-shared/` | CLI 与 Web 共享的 TypeScript 类型和常量。 |
| `.claude/`、`gitnexus-claude-plugin/`、`gitnexus-cursor-integration/` | Agent skills 与插件元数据。 |
| `eval/` | 评估与 benchmark 工具。 |
| `.github/` | CI workflows 与 composite actions（`setup-gitnexus/`、`setup-gitnexus-web/`）。 |

## 端到端流程：索引 → 图 → 工具

1. **摄取 / Ingestion**：`analyze.ts` → `runFullAnalysis`（`run-analyze.ts`）→ `runPipelineFromRepo`（`pipeline.ts`）。pipeline phase DAG 在内存中构建 `KnowledgeGraph`，随后写入 `.gitnexus/` 下的 LadybugDB，并把仓库注册到 `~/.gitnexus/registry.json` 供 MCP 发现。
2. **持久化 / Persistence**：`repo-manager.ts` 负责路径、registry、旧 KuzuDB 清理；`lbug-adapter.ts` 负责图加载、查询、embedding 批量写入。
3. **查询层 / Query layer**：三种入口共用同一后端：
   - **MCP（stdio）**：`mcp.ts` → `LocalBackend` → tools（`tools.ts`）+ resources（`resources.ts`）
   - **HTTP bridge**：`serve.ts` → Express（`api.ts`、`mcp-http.ts`），供 Web UI 使用
   - **CLI direct**：`tool.ts` 中的 `gitnexus query|context|impact|cypher`
4. **陈旧性检查 / Staleness**：`staleness.ts` 比较索引中的 `lastCommit` 与当前 `HEAD`，给出重新 analyze 的提示。

## MCP 工具

| 工具 | 用途 |
| --- | --- |
| `list_repos` | 发现已索引仓库 |
| `query` | 图上的 BM25 + vector 混合搜索 |
| `cypher` | 针对 schema 的临时 Cypher 查询 |
| `context` | 查看某个 symbol 的 callers、callees、processes |
| `impact` | 上游/下游 blast radius 与风险摘要 |
| `detect_changes` | 把 git diff 映射到受影响 symbols 和 processes |
| `rename` | 图辅助多文件重命名，支持 `dry_run` 预览 |
| `api_impact` | API route handler 的变更前影响报告 |
| `route_map` | API route → handler → consumer 映射 |
| `tool_map` | MCP/RPC tool definitions 与 handlers |
| `shape_check` | 响应 shape 与 consumer 属性访问不匹配检查 |
| `group_list` | 列出 repo group 或某个 group 的详情 |
| `group_sync` | 重建 group Contract Registry（`contracts.json`）与 bridge graph |

`query`、`context`、`impact` 支持 group-aware 模式：传入 `repo: "@<groupName>"`，也可以用 `"@<groupName>/<memberPath>"` 限定到某个成员，并可传 `service: "<monorepo/path>"`。group 查询通过 Reciprocal Rank Fusion 合并各 repo 结果；group impact 会在选定成员内做本地遍历，并通过 Contract Bridge（`src/core/group/cross-impact.ts`）跨边界扩散。

group-level 状态不通过独立 `group_query` / `group_context` / `group_impact` 工具暴露，而是通过 resources：

| Resource URI | 用途 |
| --- | --- |
| `gitnexus://group/{name}/contracts` | Contract Registry（provider/consumer rows + cross-links） |
| `gitnexus://group/{name}/status` | 每个成员 index 与 Contract Registry 的 staleness |

## 修改入口速查

| 关注点 | 起点 |
| --- | --- |
| CLI 命令/参数 | `src/cli/`（`index.ts`、各命令模块） |
| 解析/图构建 | `src/core/ingestion/pipeline-phases/` + `pipeline.ts` |
| 图 schema / DB | `src/core/lbug/`（`schema.ts`、`lbug-adapter.ts`） |
| MCP tools/resources | `src/mcp/server.ts`、`tools.ts`、`resources.ts` |
| 跨 repo groups | `src/core/group/`（`service.ts`、`cross-impact.ts`、`sync.ts`、`bridge-db.ts`） |
| 搜索排序 | `src/core/search/`（BM25、hybrid fusion） |
| Embeddings | `src/core/embeddings/` + `src/core/run-analyze.ts` |
| Wiki 生成 | `src/core/wiki/` |
| 语言支持 | `src/core/ingestion/languages/` + `tree-sitter-queries.ts` + `gitnexus-shared/src/languages.ts` |
| Import resolution | `src/core/ingestion/import-processor.ts` + `import-resolvers/configs/` + `model/resolution-context.ts` |
| Call resolution / MRO | `src/core/ingestion/call-processor.ts` + `model/resolve.ts` |
| Type extraction | `src/core/ingestion/type-extractors/` |
| Worker pool | `src/core/ingestion/workers/` |
| Web UI | `gitnexus-web/src/` |
| CI | `.github/workflows/*.yml`、`.github/actions/` |

## Pipeline Phase DAG

Pipeline phases 位于 `gitnexus/src/core/ingestion/pipeline-phases/`，每个 phase 都有显式 `deps` 与 typed output。`pipeline.ts` 的 `buildPhaseList()` 会把 phase 组装成静态 DAG，再由 `runner.ts` 执行。

当前代码中的 phase 列表包含 `scopeResolution`，因此实际顺序比旧文档中的 12 phase 多一步：

```text
scan → structure → [markdown, cobol] → parse → [routes, tools, orm]
  → crossFile → scopeResolution → mro → communities → processes
```

| Phase | 文件 | Deps | 输出/作用 |
| --- | --- | --- | --- |
| `scan` | `scan.ts` | root | 遍历仓库，返回 file paths + sizes；不读文件内容 |
| `structure` | `structure.ts` | `scan` | 创建 File/Folder 节点、CONTAINS 边、`allPathSet` |
| `markdown` | `markdown.ts` | `structure` | 从 `.md/.mdx` 提取 Section 节点与 cross-link 边 |
| `cobol` | `cobol.ts` | `structure` | 用 regex 提取 COBOL/JCL program、paragraph、section、job/step |
| `parse` | `parse.ts` + `parse-impl.ts` | `structure`,`markdown`,`cobol` | 解析源码，写 symbol 节点，产生 imports/calls/heritage/routes/tools/ORM 原始数据 |
| `routes` | `routes.ts` | `parse` | 创建 Route 节点、HANDLES_ROUTE、FETCHES_FROM 等 |
| `tools` | `tools.ts` | `parse` | 创建 Tool 节点与 HANDLES_TOOL |
| `orm` | `orm.ts` | `parse` | 创建 model/table 节点与 QUERIES 边 |
| `crossFile` | `cross-file.ts` + `cross-file-impl.ts` | `parse`,`routes`,`tools`,`orm` | 按 import 拓扑顺序做跨文件类型传播，并释放 `BindingAccumulator` |
| `scopeResolution` | `scope-resolution/pipeline/phase.ts` | `parse`,`crossFile`,`structure` | 对 registry-primary 语言发射 IMPORTS/CALLS/ACCESSES/INHERITS/USES |
| `mro` | `mro.ts` | `crossFile`,`structure` | 创建 METHOD_OVERRIDES、METHOD_IMPLEMENTS |
| `communities` | `communities.ts` | `mro`,`structure` | Leiden 社区检测，创建 Community 与 MEMBER_OF |
| `processes` | `processes.ts` | `communities`,`routes`,`tools`,`structure` | 执行流检测，创建 Process 与 STEP_IN_PROCESS |

### DAG runner

`runner.ts` 是静态 phase runner，没有插件系统。

1. **校验**：Kahn 拓扑排序；拒绝重复 phase 名、缺失 deps、cycle。发现 cycle 时，DFS 给出具体路径，如 `A -> B -> C -> A`。
2. **执行**：按拓扑顺序顺序执行。每个 phase 收到：
   - `ctx: PipelineContext`：共享 mutable `KnowledgeGraph`、`repoPath`、progress callback、options、pipelineStart。
   - `deps: ReadonlyMap<string, PhaseResult>`：只包含声明过的直接依赖，避免隐藏耦合。
3. **错误处理**：phase 错误会带 phase 名包装，并发出 terminal `error` progress；progress handler 的错误会被吞掉，以保留原始错误。
4. **计时**：每个 phase 的 `durationMs` 会保存在 `PhaseResult`，dev 模式下打印。

设计模式：

- **单图累加器**：所有 phase 都向同一个 `KnowledgeGraph` 写节点和边。
- **Typed phase access**：用 `getPhaseOutput<T>(deps, 'name')` 获取上游输出。
- **BindingAccumulator 生命周期**：由 `parse` 创建，由 `crossFile` 在 `finally` 中释放。
- **可跳过 graph phases**：`skipGraphPhases` 用于测试时跳过 MRO / communities / processes；`skipWorkers` 强制顺序解析。

## Call-Resolution DAG

Call-Resolution DAG 是 legacy call resolution 路径，位于 `call-processor.ts`，运行在 `parse` phase 内。它解析 method/function calls 并发射 CALLS 边；语言差异通过 `LanguageProvider` hooks 注入，共享代码不写语言分支。

```text
extract-call → classify-form → infer-receiver → select-dispatch → resolve-target → emit-edge
     (1)            (2)             (3) hook          (4) hook          (5)           (6)
```

| Stage | 产物 | 位置 |
| --- | --- | --- |
| `extract-call` | `ExtractedCallSite`：name、form、receiver、argCount | `call-extractors/`，通常在 worker 中运行 |
| `classify-form` | free/member/constructor + arity | `call-analysis.ts` |
| `infer-receiver` | `ReceiverEnriched` | `call-processor.ts`，可由 `inferImplicitReceiver` hook 覆盖 |
| `select-dispatch` | `DispatchDecision` | `selectDispatch` hook 或 shared default |
| `resolve-target` | `TieredCandidates` | `model/resolve.ts` 的 MRO lookup |
| `emit-edge` | CALLS 边 | `call-processor.ts` |

Ruby 目前实现了两个 hook：裸调用会被重写为 implicit `self.method`，并根据 instance/singleton 语境选择 MRO 视图。未迁移语言继续使用这条 legacy 路径。

## Scope-Resolution Pipeline（RFC #909 Ring 3）

Scope-resolution 是 registry-primary 语言的新解析路径，用一个语言无关的 `ScopeResolver` 接口替代 legacy Call-Resolution DAG。新增语言只需实现接口并注册，不需要改共享 pipeline phase。

```text
ParsedFile[]
  → finalizeScopeModel (+ provider hooks)
  → ScopeResolutionIndexes
  → resolveReferenceSites
  → emitReceiverBoundCalls
  → emitFreeCallFallback
  → emitReferencesViaLookup
  → emitImportEdges
  → KnowledgeGraph (IMPORTS / CALLS / ACCESSES / INHERITS / USES)
```

入口：

- Orchestrator：`scope-resolution/pipeline/run.ts` 的 `runScopeResolution(input, provider)`。
- Pipeline phase：`scope-resolution/pipeline/phase.ts` 的 `scopeResolutionPhase`。
- 注册表：`scope-resolution/pipeline/registry.ts` 的 `SCOPE_RESOLVERS`。
- 开关：`registry-primary-flag.ts` 的 `MIGRATED_LANGUAGES` 与 `isRegistryPrimary(lang)`。

### `ScopeResolver` contract

| Hook | 作用 |
| --- | --- |
| `languageProvider` | 基础 `LanguageProvider`：tree-sitter query、scope captures、imports/bindings 等 |
| `populateOwners(parsed)` | 填充 method defs 的延迟 `ownerId` |
| `buildMro(graph, parsed, nodeLookup)` | 生成 `mroByClassDefId`，按语言选择 C3 / Ruby mixin / first-wins |
| `resolveImportTarget(target, fromFile, allFiles)` | 语言特定 import path → file path |
| `mergeBindings(existing, incoming, scopeId)` | 处理 shadowing / LEGB 优先级 |
| `arityCompatibility` | MethodRegistry lookup 的 arity 兼容规则 |
| `importEdgeReason` | IMPORTS 边的 reason 字符串 |
| `propagatesReturnTypesAcrossImports?` | 是否跨 import 传播 return type，默认开启 |
| `fieldFallbackOnMethodLookup?` | 静态类型语言可关闭 field fallback，避免过连接 |
| `unwrapCollectionAccessor?` | 支持集合访问器，如 Dictionary-like receiver |
| `collapseMemberCallsByCallerTarget?` | 将同 caller-target 的多个 call site 合并为一条 CALLS |
| `populateNamespaceSiblings?` | 支持 compiler-implicit namespace sharing |
| `hoistTypeBindingsToModule?` | 在 module scope 存储 bindings 的语言可开启 |

### 与 legacy DAG 的共存

- 未迁移语言：legacy Call-Resolution DAG 发射 CALLS；`scopeResolution` 对该语言 no-op。
- 迁移语言：legacy import/call emitter 会通过 `isRegistryPrimary(lang)` gating 跳过，`scopeResolution` 负责 IMPORTS/CALLS/ACCESSES/INHERITS/USES。
- `SemanticModel` 是 symbol-level source of truth；legacy DAG 与 scope-resolution 都从同一模型读取 symbol/method/type 信息。
- `ParsedFile` 是 AST-level source of truth；scope-resolution 尽量复用 parse phase 的 `scopeTreeCache` 或 worker 产出的 `ParsedFile`，避免重复 parse。

## 语言无关图构建

GitNexus 将多语言代码喂入同一个 unified graph。抽象层如下：

```text
Unified Graph Schema
        ↑
Unified Resolution（3-tier lookup + MRO）
        ↑
Language Providers（import 语义、type config、export checker、MRO strategy）
        ↑
Tree-Sitter Queries（每种语言的 S-expression，统一 capture tags）
```

### Language providers

每种语言实现 `LanguageProvider`（`language-provider.ts`）：

| 字段 | 作用 |
| --- | --- |
| `id`, `extensions` | 语言标识与文件匹配 |
| `treeSitterQueries` | AST 提取查询 |
| `importSemantics` | `named` / `wildcard-leaf` / `wildcard-transitive` / `namespace` |
| `importResolver` | 语言特定路径解析 |
| `exportChecker` | public/exported symbol 检测 |
| `typeConfig` | 类型注解提取规则 |
| `mroStrategy` | `first-wins` / `c3` / `ruby-mixin` / `none` |

`languages/index.ts` 使用 `satisfies Record<SupportedLanguages, LanguageProvider>`，缺少语言实现会在编译期暴露。

### Unified capture tags

不同语言 tree-sitter AST 节点名不同，但 query 输出相同的语义 capture tags，例如 `@definition.class`、`@definition.function`、`@call.name`、`@import.source`、`@heritage.extends`。下游 extraction 不需要语言分支。

### Import resolution

Import resolution 使用 configs + factory 模式。每种语言在 `import-resolvers/configs/` 声明 `ImportResolutionConfig`，包含一组有序的 `ImportResolverStrategy`；`resolver-factory.ts` 组合后按 first non-null result 解析。

统一三层查找算法位于 `model/resolution-context.ts`：

| Tier | Confidence | 机制 |
| --- | --- | --- |
| 1 — same-file | 0.95 | caller 所在文件的 symbol table |
| 2 — import-scoped | 0.9 | named import chains 或 importMap 中的 wildcard files |
| 3 — global | 0.5 | O(1) index lookup：class、impl、callable；仅 fallback |

## Chunked parse-and-resolve

`parse` 以约 20 MB 的字节预算分 chunk 处理文件，降低峰值内存。每个 chunk 大致流程：

1. worker pool 分发文件；小仓库或 `skipWorkers` 使用 sequential fallback。
2. worker 检测语言、加载 grammar、执行 tree-sitter queries，返回 unified `ParseWorkerResult`。
3. 合成 wildcard bindings（`wildcard-synthesis.ts`）。
4. 解析 imports 与 heritage。
5. 收集 `BindingAccumulator` entries，供 `crossFile` 做跨文件传播。

相关文件：

- `workers/worker-pool.ts`
- `workers/parse-worker.ts`
- `pipeline-phases/parse-impl.ts`

## Heritage 与 MRO

所有语言都输出统一 `ExtractedHeritage`（child、parent、`EXTENDS` / `IMPLEMENTS`）。MRO phase 依据语言策略遍历 heritage graph：

- `first-wins`：Java、C#、C++、TypeScript、Ruby、Go 等
- `c3`：Python
- `ruby-mixin`：Ruby mixin 语义
- `none`：不需要 MRO 的语言

统一 lookup 位于 `model/resolve.ts` 的 `lookupMethodByOwnerWithMRO()`。

## 完整 analyze 流程（补充细化）

`runFullAnalysis` 是 analyze 的共享核心。CLI 和 Web worker 都调用它；它本身不 `process.exit()`，只通过 callbacks 汇报进度与日志。

### 1. CLI 入口

`src/cli/index.ts` 注册：

```text
gitnexus analyze [path]
```

常用参数：

| 参数 | 作用 |
| --- | --- |
| `--force` | 强制完整重建 pipeline / DB 写入路径 |
| `--embeddings [limit]` | 生成语义向量；`0` 取消默认节点数安全上限 |
| `--drop-embeddings` | 重建时不保留旧 embeddings |
| `--skills` | 生成社区 skill files；为了拿到 fresh `pipelineResult` 会强制重跑 pipeline |
| `--index-only` | 纯索引模式，跳过 `AGENTS.md`、`CLAUDE.md`、skills 注入 |
| `--skip-git` | 不寻找 git root，直接索引指定目录/cwd |
| `--name` | registry 中的自定义 repo 名 |
| `--allow-duplicate-name` | 允许重复 registry name，不等同于 `--force` |
| `--max-file-size`、`--worker-timeout`、`--embedding-*` | 通过环境变量影响 ingestion / embedding 执行 |

`src/cli/analyze.ts` 的 `analyzeCommand` 负责：

1. `ensureHeap()`：必要时以 `--max-old-space-size=16384` 与 `--stack-size=4096` 重启当前 Node 进程。
2. 安装 fatal handlers，避免进度条重定向吞掉未捕获异常。
3. 校验 `--embeddings [limit]`、worker timeout、embedding batch/device 等选项。
4. 解析 repoPath：显式 path、`--skip-git` cwd、或 `getGitRoot(process.cwd())`。
5. 检查 `.git` 与 optional grammars。
6. 创建 CLI progress bar，并临时重定向 console 输出。
7. 调用 `runFullAnalysis(repoPath, normalizedOptions, callbacks)`。
8. 返回后调用 `assertAnalysisFinalized(repoPath)`，确保 meta 与 registry 都完整。
9. 处理 `--skills` 的社区 skill 生成。
10. 输出 summary，并在最后强制 `process.exit(0)`，避免 native handles 阻止退出。

### 2. `runFullAnalysis` 初始化与 fast path

`runFullAnalysis` 先做外层状态检查：

1. `getStoragePaths(repoPath)` 得到 `.gitnexus/` storage path 与 `lbug` path。
2. `cleanupOldKuzuFiles(storagePath)` 清理迁移前 KuzuDB 文件。
3. `hasGitDir(repoPath)` 判断是否可用 commit tracking。
4. git repo 读取 `currentCommit`；非 git repo 使用空 commit。
5. `loadMeta(storagePath)` 读取旧 meta。
6. 如果旧 meta 有 `incrementalInProgress`，说明上次增量写入中断，本次强制完整重建。

已经最新时可以 early return：

- meta 存在；
- 未传 `--force`；
- `lastCommit === currentCommit`；
- 当前是 git repo；
- 工作区干净。

工作区干净检查会排除 GitNexus 自己写的路径：

```text
.gitnexus/
.claude/
.cursor/
AGENTS.md
CLAUDE.md
```

命中 fast path 时只确保 `.gitnexus/` 被忽略，然后返回 `alreadyUpToDate: true`。

### 3. Embedding cache 与 parse cache

在可能重写 DB 之前，`runFullAnalysis` 会根据选项决定是否读取旧 embeddings：

| 场景 | 行为 |
| --- | --- |
| `--embeddings` | 读取旧向量，重建后恢复，并为新/变更节点生成向量 |
| `--force` 且旧索引有 embeddings | 自动再生成 embeddings，避免强制重建后语义能力降级 |
| 默认 analyze 且旧索引有 embeddings | 读取并恢复旧向量，但不生成新向量 |
| `--drop-embeddings` | 不读取旧向量，重建后旧向量被清空 |

随后 `loadParseCache(storagePath)` 读取内容寻址的 parse cache。它可在 `--force` 下复用，因为 key 来自 chunk content hash。

### 4. Pipeline 构建内存图

调用：

```text
runPipelineFromRepo(repoPath, progressCallback, { parseCache })
```

该阶段将进度映射到总进度 0%-60%，返回：

- `graph`
- `repoPath`
- `totalFileCount`
- `communityResult`
- `processResult`
- `usedWorkerPool`

`parse` phase 是最大头：

1. 读取源码并按 byte budget 分 chunk。
2. worker pool 或 sequential fallback 提取 symbols、imports、calls、heritage、routes、tools、ORM、fetch、`ParsedFile`、type bindings。
3. worker path 聚合 call sites，等 import map 完整后统一 `processCallsFromExtracted()`。
4. sequential path 直接 `processCalls()`，并把 AST Tree 放进 `scopeTreeCache` 供 scope-resolution 复用。
5. `crossFile` 按 import graph 拓扑传播类型绑定并精炼 CALLS。
6. `scopeResolution` 对 registry-primary 语言发射新路径关系。
7. `mro`、`communities`、`processes` 生成全图派生节点和边。

### 5. LadybugDB 写入：增量或完整重建

pipeline 返回后，进入 DB 阶段：

1. 从 `File` 节点收集所有 `filePath`。
2. `computeFileHashes(repoPath, allFilePaths)` 得到当前文件 hash。
3. 判断是否可增量：
   - 未传 `--force`
   - 旧 meta 存在
   - `schemaVersion === INCREMENTAL_SCHEMA_VERSION`
   - 旧 meta 有 `fileHashes`
   - 当前是 git repo
   - pipeline 产生了 `File` 节点

#### 增量写入

满足条件时：

1. `diffFileHashes()` 得到 added / changed / deleted / toWrite。
2. 先写入 `incrementalInProgress` dirty flag。
3. 从 changed/deleted 出发构造 writable set。
4. 对 added 文件计算 `shadowCandidatesFor()`，处理新文件改变旧 import resolution 的情况。
5. 用 `queryImporters()` 从旧 DB 中 BFS 查询 importers，最多 4 层。
6. 用 `computeEffectiveWriteSet()` 在新图中继续扩展跨边界受影响文件。
7. 对 affected files 调用 `deleteNodesForFile()`。
8. 删除所有 Community / Process，因为它们是全图派生结果。
9. 用 `extractChangedSubgraph()` 从完整新图提取子图。
10. `loadGraphToLbug(subgraph, ...)` 只写变更子图。

#### 完整重建

不满足增量条件时：

1. 关闭 LadybugDB。
2. 删除 `lbug`、`lbug.wal`、`lbug.lock`。
3. `initLbug(lbugPath)`。
4. `loadGraphToLbug(pipelineResult.graph, ...)` 写入完整图。

### 6. FTS 与 embeddings

DB 写完后：

1. `createSearchFTSIndexes()` 创建全文索引。
2. 如果缓存了旧 embeddings，检查维度是否匹配当前 `EMBEDDING_DIMS`。
3. 维度匹配则分批 `batchInsertEmbeddings()` 恢复；维度不匹配则丢弃 cache。
4. 如果 `shouldGenerateEmbeddings` 为 true：
   - 根据节点数与 `embeddingsNodeLimit` 检查安全上限；
   - 加载本地模型或连接 HTTP embedding endpoint；
   - 调用 `runEmbeddingPipeline()` 插入 `CodeEmbedding`；
   - 优先使用 vector index，不支持时记录 exact-scan fallback。
5. 如果明确要求生成 embeddings，但最终节点数大于 0 且 embeddingCount 为 0，会抛错并拒绝注册索引。

### 7. Finalize

最后阶段：

1. 统计 embeddings 数量。
2. 写 `.gitnexus/meta.json`：
   - `repoPath`
   - `lastCommit`
   - `indexedAt`
   - `remoteUrl`
   - `stats.files/nodes/edges/communities/processes/embeddings`
   - `capabilities.graph/fts/vectorSearch`
   - `schemaVersion`
   - `fileHashes`
   - 清空 `incrementalInProgress`
3. prune 并保存 parse cache。
4. `registerRepo(repoPath, meta, { name, allowDuplicateName })` 写入 `~/.gitnexus/registry.json`。
5. `ensureGitNexusIgnored(repoPath)`。
6. best-effort `generateAIContextFiles()` 更新 `AGENTS.md` / `CLAUDE.md` 与标准 skills。
7. `closeLbug()`。
8. 返回 `{ repoName, repoPath, stats, pipelineResult }`。

### 8. Web / HTTP analyze

Web UI 使用异步 job，而不是在请求线程中直接跑 analyze。

| API | 作用 |
| --- | --- |
| `POST /api/analyze` | 创建 analyze job；支持 `url` 或本地绝对 `path` |
| `GET /api/analyze/:jobId` | 轮询 job 状态 |
| `GET /api/analyze/:jobId/progress` | SSE 进度流 |
| `DELETE /api/analyze/:jobId` | 取消 job |

`analyze-job.ts` 的 `JobManager`：

- 内存 Map 存储 job。
- 同 URL/path 活跃任务去重。
- 单槽并发：同一 server 进程只允许一个活跃 analyze job。
- 通过 EventEmitter 发送 SSE progress。
- 完成/失败 job 1 小时 TTL 清理。
- child process 30 分钟 timeout。

`api.ts` 的流程：

1. 校验 `url` / `path`，本地 path 必须是 absolute 且不含 traversal。
2. 如果传 `url`，先 `cloneOrPull()`。
3. 根据 `getStoragePath(targetPath)` 获取 repo lock，防止 analyze 与 embed 并发写同一 DB。
4. fork `analyze-worker.ts/js`：
   - dev mode 下加 `tsx/esm` hook；
   - child heap 为 `--max-old-space-size=8192`；
   - 通过 IPC 传递 progress / complete / error。
5. worker 调用同一个 `runFullAnalysis()`。
6. parent 收到 complete 后先释放 lock，再 `backend.init()` 重新加载 registry/DB，然后标记 complete。
7. worker crash 时最多 retry 2 次，退避 1s、2s。

### 9. Analyze 流程图

```mermaid
flowchart TD
  A["gitnexus analyze [path] / POST /api/analyze"] --> B["解析 path、options、env、progress"]
  B --> C["runFullAnalysis"]
  C --> D{"meta + HEAD + 工作区最新?"}
  D -- "是" --> E["ensureGitNexusIgnored + alreadyUpToDate"]
  D -- "否" --> F["读取 embedding cache 与 parse cache"]
  F --> G["runPipelineFromRepo"]
  G --> H["scan -> structure -> markdown/cobol -> parse -> routes/tools/orm -> crossFile -> scopeResolution -> mro -> communities -> processes"]
  H --> I["KnowledgeGraph"]
  I --> J{"可增量写入?"}
  J -- "是" --> K["hash diff + importer BFS + effectiveWriteSet + changed subgraph"]
  J -- "否" --> L["删除 lbug/wal/lock + full graph load"]
  K --> M["loadGraphToLbug"]
  L --> M
  M --> N["createSearchFTSIndexes"]
  N --> O["恢复旧 embeddings"]
  O --> P{"需要生成新 embeddings?"}
  P -- "是" --> Q["runEmbeddingPipeline"]
  P -- "否" --> R["跳过生成"]
  Q --> S["save meta + parse cache + registerRepo"]
  R --> S
  S --> T["ensure .gitnexus ignored + generateAIContextFiles"]
  T --> U["closeLbug + 返回 stats"]
```

## Storage

```text
<repo>/.gitnexus/
  ├── lbug           # LadybugDB database
  ├── lbug.wal       # Write-ahead log
  ├── lbug.lock      # Single-writer lock
  ├── parse-cache/   # 内容寻址 parse cache（具体形态由 storage/parse-cache.ts 管理）
  └── meta.json      # lastCommit、indexedAt、stats、capabilities、fileHashes

~/.gitnexus/
  └── registry.json  # 全局 repo registry，供 MCP / HTTP / CLI 发现
```

由 `repo-manager.ts` 管理。

## LadybugDB schema

Schema 定义在 `lbug/schema.ts`。节点按类型分表，关系使用统一关系表。

**Node tables**：File、Folder、Function、Class、Interface、Method、Constructor、CodeElement、Struct、Enum、Macro、Typedef、Union、Namespace、Trait、Impl、TypeAlias、Const、Static、Property、Record、Delegate、Annotation、Template、Module、Community、Process、Route、Tool、Section、Embedding / CodeEmbedding。

**Relation types**：CONTAINS、DEFINES、CALLS、IMPORTS、EXTENDS、IMPLEMENTS、HAS_METHOD、HAS_PROPERTY、ACCESSES、METHOD_OVERRIDES、METHOD_IMPLEMENTS、MEMBER_OF、STEP_IN_PROCESS、HANDLES_ROUTE、FETCHES / FETCHES_FROM、HANDLES_TOOL、ENTRY_POINT_OF、QUERIES 等。

`loadGraphToLbug()` 会把内存图节点按 label 写成 CSV 并 `COPY` 导入；关系按 from-label/to-label 分文件，因为 LadybugDB 关系 COPY 需要指定两端 label。缺 schema pair 的关系可 fallback 为单条插入。

## Embeddings 与搜索

**Embeddings**（`src/core/embeddings/`）：

- 默认模型为 Snowflake arctic-embed-xs，维度 384。
- 可嵌入 File、Function、Class、Method、Interface 等节点。
- 通过 content hash 做增量，避免重复生成未变内容的向量。
- plain `analyze` 默认保留已有 embeddings；`--drop-embeddings` 明确丢弃；`--embeddings` 生成新向量。

**Search**（`src/core/search/`）：

- BM25 keyword + semantic vector 混合搜索。
- 通过 Reciprocal Rank Fusion 合并结果，默认 K=60。

## 已知限制

### 重载方法解析

Node ID 使用 arity suffix：`Method:file:Class.method#1` 与 `#2` 区分不同参数数量。

- **同 arity disambiguation**：当存在同 arity collision 且有类型注解时，追加 type-hash suffix，如 `~int,string`。
- **动态语言**：Python、Ruby、JavaScript 等无可靠类型时主要使用 arity-only。
- **TypeScript/JavaScript overload signatures**：折叠到 implementation body。
- **C++ const-qualified**：当存在非 const collision 时，追加 `$const`。
- **Generic/template types**：type-hash 使用 `rawType`，保留泛型 AST 文本。
- **ID stability**：collision-only tags 意味着新增 overload 可能改变既有 ID。
- **Variadic matching**：variadic 与 fixed count 匹配时 confidence 为 0.7。

METHOD_IMPLEMENTS confidence tier：

| 匹配质量 | Confidence |
| --- | --- |
| 参数类型完全匹配 | 1.0 |
| arity 匹配但类型不可用 | 1.0 |
| variadic vs fixed | 0.7 |
| 信息不足 | 0.7 |

## 失败恢复与运行 gotchas

| 场景 | 处理 |
| --- | --- |
| MCP 提示 index stale | 在目标 repo 运行 `npx gitnexus analyze`；需要 embeddings 时加 `--embeddings` |
| 增量状态异常或 `incrementalInProgress` 残留 | 运行 `npx gitnexus analyze --force` 完整重建 |
| embeddings 消失 | 检查是否传了 `--drop-embeddings` 或 cache load warning；用 `--embeddings` 重新生成 |
| LadybugDB WAL corruption | 按 CLI 提示清理/重建；通常来自上次中断 |
| LadybugDB busy / lock | 停止重叠 analyze/embed/MCP 写操作，单写者重试 |
| HTTP analyze 卡住或 crash | JobManager 会 timeout/cancel/retry；最终失败后可查看 worker stderr |

## 相关文档

- [MIGRATION.md](MIGRATION.md)：破坏性变更与迁移指南
- [RUNBOOK.md](RUNBOOK.md)：运行命令与恢复手册
- [GUARDRAILS.md](GUARDRAILS.md)：人类与 agent 的安全边界
- [TESTING.md](TESTING.md)：测试运行方式
- `AGENTS.md` / `CLAUDE.md`：agent workflow 与工具使用规则
