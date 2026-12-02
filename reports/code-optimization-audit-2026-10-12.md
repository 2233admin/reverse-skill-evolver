# Code Optimization Audit Report

审计日期：2026-10-12。对象：`reverse-skill-evolver` 主分支提交 `f7bc3839c20b7110b26d8c4fa5800a568b00a1e0`。本文是静态审计结果，没有实施修复。

## Executive Summary

去重并核对调用路径后，保留 **20 项新发现：0 CRITICAL、3 HIGH、12 MEDIUM、5 LOW**。旧 `burp-mcp-full/build.sh` 损坏已由 Issue #22 跟踪，不计入新发现。

优先处理的三组问题：

1. **自动合并工作流的输入边界**：PR 标题可进入 shell 解释，带空格的文件名可跳过安全扫描。先修这两条路径，恢复工作流的可信检查。
2. **Burp 数字填充的内存放大**：很小的请求可要求创建约 21 亿字符的 payload。应在三个入口共同限制 `pad_digits`，在格式化前拒绝超限值。
3. **Node 桥接层的恢复与截止时间**：一个错误输入帧会阻断后续请求；HTTP 响应停滞也可无限等待；Java 操作失败还会被标成 MCP 成功结果。

这些发现来自源码、调用关系和现有测试的交叉核对。没有运行漏洞载荷、服务、测试或基准，不宣称已经复现运行事故，也不提供未经测量的加速倍数。

## Findings by File

### `.github/workflows/auto-merge-journal.yml`

| # | Severity | Domain | 位置与触发 | 问题及影响 | 最小修复方向 |
|---|---|---|---|---|---|
| 1 | HIGH | Build / Security | 第 150 行；允许的 journal PR 标题含 shell 替换语法 | `${{ github.event.pull_request.title }}` 被插入 `run` 的 shell 源码，双引号不会阻止命令替换。runner 可执行标题中的命令，且环境中有 `GH_TOKEN`。实际 token 权限取决于 fork 设置；工作流请求 contents/PR 写权限，不能据此声称所有 fork 都获得写权限。 | 标题通过 `env` 传入，然后作为带引号的变量参数交给 `gh`。 |
| 2 | HIGH | Build / Validation | 第 59–61 行；文件名为 `skills/field-journal/a b.md` | 白名单检查接受完整路径，但 `for file in $CHANGED_FILES` 将它拆成两个不存在的路径，随后 `continue` 跳过扫描。禁止内容、大小及 Markdown 检查都可被绕过，最后仍得到 `valid=true`。 | 用 `while IFS= read -r file` 保留完整文件名；缺失路径应按明确的删除策略处理或拒绝，不能静默跳过。 |
| 16 | LOW | Error / Observability | 第 155 行；验证步骤写入 `valid=false` 后退出 1 | 后续评论步骤的 `if` 没有状态函数，隐含的 `success()` 为假，导致承诺的失败说明不发布。用户需要另查日志。 | 使用 `failure() && steps.validate.outputs.valid == 'false'` 等明确的失败条件。 |

第 1 项的现有形式是 `--subject "[field-journal] ${{ github.event.pull_request.title }}"`。推荐的环境变量隔离方式由 [GitHub 官方安全指南](https://docs.github.com/en/actions/reference/security/secure-use#use-an-intermediate-environment-variable)支持。

建议验证：特殊字符标题应原样作为一个参数传入而不执行；带空格的合法文件应扫描一次，含禁止内容的同类文件应拒绝；验证失败时应生成说明评论。不要在真实 CI 上执行危险载荷。

### `burp-mcp-full/src/main/java/com/burpmcp/McpHttpServer.java`

| # | Severity | Domain | 位置与触发 | 问题及影响 | 最小修复方向 |
|---|---|---|---|---|---|
| 3 | HIGH | Security / Memory | 第 403、416 行；同类路径在 465、482、1227、1243 行 | 三个数字攻击入口直接把 `pad_digits` 作为 `String.format` 宽度。`from=to=0, pad_digits=2147483647` 可在请求 I/O 前要求约 21 亿字符的字符串，导致堆耗尽风险。协调截止时间不能中断格式化，`catch (Exception)` 也不会捕获 `OutOfMemoryError`。这是 localhost 参数放大，不是已证实的远端暴露。 | 在三个 Java 入口格式化/调度前统一拒绝超过明确上限的宽度，并同步桥接 schema；用安全的超限拒绝测试，不执行当前超大分配。 |
| 7 | MEDIUM | Concurrency | 第 526 行；N 个重叠的异步攻击 | 50 个 worker 的上限仅针对单次攻击；每次调用独立创建线程池。N 个慢目标攻击可产生最多 50N 个工作线程及请求，放大 socket、栈内存和 Burp 竞争。单次调度器正确，不代表服务整体受限。 | 确定服务整体资源预算，再选择共享有界调度或攻击准入；底层 callback 实际退出前不能提前释放其容量。 |
| 8 | MEDIUM | Concurrency / Correctness | 第 1427–1434、1444 行；更新或清空规则与请求回调并发 | 多个 `volatile` 字段分别写入/读取，不能形成原子的完整规则。回调可读取新 header 名配旧值；清空 `match` 的竞态可让 `String.replace` 使用空模式。两个首次注册也可重复安装 handler。 | 原子发布完整规则或统一同步更新与读取，并串行化首次注册；若保留 `add_methods.py` 模板，须同步第 46 行附近的相同实现。 |
| 9 | MEDIUM | Concurrency / Resources | 第 644 行；两个首次 `collaborator_generate` 并发 | 两个调用可分别创建 client A/B，A 已返回 payload 后字段又被 B 覆盖。之后第 660 行仅轮询 B，A 的交互不可通过该工具取得，也造成重复 client 创建。 | 串行化 lazy 初始化、安全发布单一 client，并在每次操作中使用同一个本地引用。 |
| 10 | MEDIUM | Algorithm / Excess work | 第 414、1241 行；`from=to=2147483647` | `for (int i=from; i<=to; i++)` 在一个合法 payload 后回绕成负数，继续生成范围外候选直到截止时间或中断。单元素范围可能执行大量多余请求或错误处理。 | 两个顺序数字循环使用 `long` 游标；现有并发调度已使用 long。保持整数输入和输出语义。 |
| 17 | LOW | Dead code / Data structures | 第 735 行；返回 WebSocket history | 每个 payload 的 `payload().toString()` 被调用两次，只为同一次 500 字符截断。默认 50 行会产生 100 次调用。是否重复解码/分配取决于 Montoya 实现，未测量。 | 转换一次保存局部字符串，复用其长度；保持截断和排序。 |
| 18 | LOW | Data structures | 第 905、1083 行；批量 token 分析 | 为逐字符统计而 `toCharArray()`，对总计 N 个 UTF-16 单元额外复制约 2N 字节到临时数组。频率表及计算复杂度仍不变。 | 用索引和 `charAt()` 保留现有 UTF-16 字符计数语义，省去数组复制。 |

第 3 项也涉及 `mcp-bridge.js:151–157` 的参数 schema。第 7 项的并发入口依据 [NanoHTTPD 2.3.1 默认 runner 源码](https://raw.githubusercontent.com/NanoHttpd/nanohttpd/nanohttpd-project-2.3.1/core/src/main/java/fi/iki/elonen/NanoHTTPD.java)核对；它不是把已知的 Montoya 取消限制重复算成新缺陷。

第 9 项另核对了项目使用的 Montoya 2025.5 [发布源码包](https://repo.maven.apache.org/maven2/net/portswigger/burp/extensions/montoya-api/2025.5/montoya-api-2025.5-sources.jar)：`CollaboratorClient` 的交互属于该 client 生成的 payload。没有执行真实 Collaborator 调用。

建议验证：安全检查 padding 上限及其相邻值；两个阻塞攻击的总准入；并发首次注册、更新/删除时完整旧/新规则；并发 client 创建与 payload/poll 关联；最大整数范围仅产生一次候选，包括失败路径；计数型 payload 转换测试；Unicode 与补充字符 token 输出等价测试。现有调度/behavior 回归不覆盖这些并发与最大整数边界。

### `burp-mcp-full/mcp-bridge.js`

| # | Severity | Domain | 位置与触发 | 问题及影响 | 最小修复方向 |
|---|---|---|---|---|---|
| 4 | MEDIUM | Memory / Algorithm / Resilience | 第 244–256 行；无效行后跟合法请求 | `buffer += line` 后解析失败会保留错误前缀。后续合法消息也无法解析，响应停止且输入累计；反复解析前缀还增加 CPU 工作。 | 按 MCP 标准每行独立解析，错误帧清空并报告 `-32700`。若有依赖非标准多行输入的调用方，先明确兼容范围。 |
| 5 | MEDIUM | I/O / Resilience | 第 29、42、233 行；HTTP 建连后不结束响应 | 两个 HTTP promise 没有请求截止时间。启动先 `await fetchTools()` 再建立 stdin reader，故卡住 `/tools` 可阻断初始化；工具调用也可无限持有 socket/缓冲。 | 设置有限预算，超时销毁请求并完成 promise，清理 timer/处理响应终止；攻击工具预算须容纳 120 秒协调时限，不自动重试不确定的变更。 |
| 6 | MEDIUM | Error / Protocol | 第 218 行；Java 返回 `{error: ...}` | 返回内容虽写了错误文本，却没有 MCP `isError`，被包装成成功工具结果。Python 客户端第 384 行依赖此标记，调用者可能误判操作成功。 | 后端结果具有 `error` 字段时标为工具失败，保留原内容，区分传输错误与工具执行错误。 |

第 4 项以 [MCP stdio 传输规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports#stdio)的单行消息契约为修复依据。错误 HTTP JSON 在现有 `tools/call` 的 catch 中处理；没有证据把所有 HTTP JSON 错误也归入 stdin buffer 污染。

建议验证：错误帧后合法 initialize；不结束响应的本地 stub；HTTP/响应终止；成功结果和 Java error 结果的 `isError`；正常单行 framing。没有发现现有 Node 桥接回归。

### `reverse_skill/mcp.py`

| # | Severity | Domain | 位置与触发 | 问题及影响 | 最小修复方向 |
|---|---|---|---|---|---|
| 11 | MEDIUM | I/O / Memory | 第 181、134、195 行；SSE 有大量进度/无关事件 | 完整响应先缓存在 HTTP body，再解码并 `splitlines()`，最后仍保留未被使用的 `raw_content`。峰值内存随累计 SSE 内容增加，而调用只返回一个匹配消息。 | 逐事件流式解析，保留当前事件及匹配结果；移除未使用的全文保留。必须继续消费和验证至 EOF。 |

`tests/test_mcp.py:216` 明确要求匹配消息之后的 malformed JSON 仍失败，因此“找到结果立即返回”会改变当前契约。本项只减少本地累计缓冲，可使接收/解析重叠；不声称减少网络传输量。建议以可分块的 SyncByteStream 验证大量无关事件、多行事件、匹配 ID、尾部错误及关闭行为。

### `skills/scripts/fleet-sync.ps1`

| # | Severity | Domain | 位置与触发 | 问题及影响 | 最小修复方向 |
|---|---|---|---|---|---|
| 12 | MEDIUM | Build / Error / I/O | 第 74、124、136、166、181 行；SSH/SCP 失败 | 未检查 native exit code；SSH 错误被隐藏并可伪装空目录，SCP 失败仍记录 Copied。中断留下的半文件还可能在下次被当成碰撞跳过。 | 立即检查 exit code，成功验证后才记录 Copied；必要时用本次拥有的临时目的地完成传输后再发布，不能删除来源不明的已有文件。 |
| 19 | LOW | Algorithm / Data structures | 第 118、130 行；两端 journal 文件数很大 | 对每个名字执行数组 `-contains`，碰撞检查最坏 O(L×R)。当前小目录不是已证明的瓶颈。 | 每次同步构建匹配现有大小写语义的查找集合；保留遍历顺序、碰撞记录及禁止覆盖。 |

建议验证：SSH/SCP 非零退出与部分写入不产生成功报告；pull/push、空目录和仅大小写不同的文件名保持原有碰撞语义。未发现直接覆盖这些边界的回归。

### `skills/scripts/bootstrap-reverse.ps1`

| # | Severity | Domain | 位置与触发 | 问题及影响 | 最小修复方向 |
|---|---|---|---|---|---|
| 13 | MEDIUM | Build / Error | 第 406、416、424 行；必需 post-install/setup 失败 | 没有检查 native exit；分支返回 true，随后第 511 行报告 ready。例如 Chromium 安装失败，后续 setup 还传入 SkipBrowserInstall，无法补齐能力却仍报就绪。 | 必需 subprocess 失败应立即进入已有 failed 结果路径；不可用的必需执行入口也应报错。 |

建议用受控假命令分别失败 post-install/setup，验证 failed/ready 结果；不要为此下载真实浏览器。此次没有运行安装器。

### `kali/scripts/bootstrap-reverse.sh`

| # | Severity | Domain | 位置与触发 | 问题及影响 | 最小修复方向 |
|---|---|---|---|---|---|
| 14 | MEDIUM | I/O / Resilience | 第 125、140 行；GitHub API/发行资产传输停滞 | `curl -sL` 没有连接或总时限，可让 jadx、Ghidra/nuclei fallback bootstrap 无限等待，且隐藏进度。 | 增加有限连接/传输预算和可见错误；资产下载允许合理较长预算，检查失败并处理本次临时文件，不添加不必要的重试。 |

建议用本地受控 curl stub 检查超时、失败和临时文件处理。当前 bootstrap 测试以清单契约为主，未覆盖这些下载边界。

### `kali/scripts/refresh-tool-index.sh`

| # | Severity | Domain | 位置与触发 | 问题及影响 | 最小修复方向 |
|---|---|---|---|---|---|
| 15 | MEDIUM | Caching / Process cost | 第 32、126 行；安装了 jq | Markdown 和 JSON 各扫描同一份 60-entry catalog。每次 refresh 变成 120 次 resolve；可用且有 versionArgs 的工具外部版本命令也执行两遍。 | 在一次进程内保存第一轮结果并复用于第二种输出；下次调用仍重新采集，避免跨调用陈旧缓存。 |

版本命令来自 `kali/scripts/lib/tool-discovery.sh:152`。减少的是重复探测次数，不等于总体运行时间必然减半。建议假版本命令计数、两份输出观察一致、第二次执行重新探测。

### `skills/scripts/lib/ToolDiscovery.ps1`

| # | Severity | Domain | 位置与触发 | 问题及影响 | 最小修复方向 |
|---|---|---|---|---|---|
| 20 | LOW | Memory / Resources | 第 459–471 行；服务未启动或连接失败 | AsyncWaitHandle 没有显式 Dispose；EndConnect 抛出后跳过 client.Close。资源依赖后续 GC 回收。 | client 和等待句柄均放在 finally 中释放，覆盖成功、拒绝、超时及异常。 |

实际调用规模有限：普通 Windows refresh 约 6 次探测；120 秒启动循环在计入探测时间前最多约 60 次尝试。因此不是已经证实的长期 daemon 资源耗尽。建议以受控探测替身核验各退出路径的 Dispose。

## Improvement Plan

1. **HIGH，先修 CI 的信任边界（#1、#2）**。标题使用环境变量；路径逐行读取且缺失文件不静默跳过。同时修失败反馈条件（#16）。
2. **HIGH，阻断格式化内存放大（#3）**。确定 padding 的受支持上限，在 Java 和 schema 同步拒绝；此后才添加超限回归。不要直接执行当前 21 亿字符案例。
3. **MEDIUM，修桥接可恢复性（#4–#6）**。以同一组本地 stub 测试覆盖 framing、HTTP 停滞和 MCP 工具错误标记。
4. **MEDIUM，修 Java 状态和范围（#8–#10）**。规则原子性、单一 Collaborator client、最大整数游标各有独立确定性回归。随后按明确预算处理服务总准入（#7）；它涉及跨调用资源政策，不能用单次 50-worker 测试代替。
5. **MEDIUM，修安装/同步假成功及下载截止（#12–#14）**。用失败命令替身守住结果与临时文件边界，保护已有目的文件。
6. **MEDIUM，减少已证实的累计缓冲和重复进程（#11、#15）**。先保持 SSE 完整错误契约，再实现流式解析；版本探测只缓存本次调用。
7. **LOW，小范围清理（#17–#20）**。优先 deterministic Dispose 和明显重复转换；小文件集/短 token 的微优化排在实际工作负载问题之后。

## Coverage and Disposition

| 领域 / 原生审计 Agent | 结果 |
|---|---|
| Database & Queries / opt_database | 未发现 SQL/ORM/数据库查询域问题；IDA 的二进制数据库不是 SQL 数据层。 |
| Memory & Resources / opt_memory | 采纳 buffer 恢复与 TCP 清理，前者与算法/安全发现合并。 |
| Algorithmic Complexity / opt_algorithms | 采纳整数回绕、buffer 解析和文件集合查找；保留有意的 Pareto 多目标算法。 |
| Concurrency & Async / opt_concurrency | 采纳四项；没有把既有单次调度器及已说明的传输取消限制当成新失败。 |
| Bundle & Dependencies / opt_bundle | 未发现可证明的依赖/打包问题；三项 Java runtime 依赖有用途，Montoya compileOnly 正确。 |
| Dead Code & Redundancy / opt_dead_code | 采纳重复 WebSocket 转换；未把缺少仓内调用的公开工具认定为死代码。 |
| I/O & Network / opt_io | 采纳累计 SSE 缓冲；大响应预览列为待测机会，不计作已确认新瓶颈。 |
| Rendering & UI / opt_rendering | 无 SPA/DOM 实现；现有图表格式检测和 PlantUML staging 已有界。 |
| Data Structures / opt_data_structures | WebSocket 转换去重；采纳 token 数组复制。 |
| Error & Resilience / opt_resilience | 桥接发现去重，采纳 Kali 下载时限；未要求 uncertain mutation 自动重试。 |
| Caching & Memoization / opt_cache | 采纳 Kali 重复版本进程；不建议跨调用复用陈旧服务状态。 |
| Build & Compilation / opt_build | 采纳 CI/脚本边界；没有新的 Gradle 打包/增量瓶颈。失败评论为补充核实项。 |
| Security-Performance / opt_security_perf | 采纳 padding 放大；stdio 去重。MD5/SHA1 是 payload 转换，RE2J 已替代用户正则回溯。 |

13 个专门 Agent 使用原生协作工具，按三个 worker 的并发容量分批运行。所有 worker 只读，先加载领域参考、再搜索模式、然后读取命中周围及相关调用/测试。主 Agent 去重并核对了上述路径。

未计入 20 项的新发现：

- **已有跟踪**：损坏的 `burp-mcp-full/build.sh` 为 [Issue #22](https://github.com/2233admin/reverse-skill-evolver/issues/22)。
- **需要实测**：大响应调用 `bodyToString()` 后再截断预览（Java 第 224、437、502、959、1126 行）值得 profile，但实际分配取决于 Montoya。前缀优化还必须保持字符集和截断语义；未测量前不把它列为已证实瓶颈。
- **条件未证实**：`recon.sh:77/85` 的 `head`/pipefail 风险仍需确定 rabin2 对 SIGPIPE 的处理。
- **低价值/无证据**：CI pip cache、目前只有很小 journal 集合时批量 SCP、Java 历史 List 的未知实现，未形成明确的额外结论。
- **保留的契约**：正则返回全部匹配、候选/祖先审计资料、Pareto 比较、SSE 尾部错误校验不能为省资源随意删掉。

宿主要求的 Code Intel normal 调用失败于缺失 DAG capability registry；已使用其允许的 bounded rg fallback，没有索引/医院报告证据。未修改实现或工作流，未新建审计 Issue，未运行测试、构建、基准、真实 Burp/IDA/OMP 或漏洞载荷。结果证明的是这些静态路径存在；性能收益和运行事故均未测量。数据库、UI 或没有报告的领域也不代表外部 IDA/Burp 内部已被审计。
