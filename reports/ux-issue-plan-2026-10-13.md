# UX issue 整合清单（2026-10-13）

当前权威为 GitHub [总览 #32](https://github.com/2233admin/reverse-skill-evolver/issues/32) 及其原生子 issue；本文件是本次远端回读快照。

初次审计与补充检查共 14 个发现，UX-03 已在 main 修复；其余 13 个发现整合为 8 个修复项。本轮完成用户批准的建单、合并范围和排序，代码尚未修复。

固定源码证据：main `53010b3d5591f78333062fe8056782ed769f4a7d`。用户明确批准使用当前 GitHub 仓库。现有真实 OMP 验证 #21 独立保留，不将模拟验证替代真实运行。

## 当前修复顺序

| 顺序 | 优先级 | 工作项 | 原发现 |
|---|---|---|---|
| 1 | P1 | [#40 [UX/P1] 限定 IDA 服务清理范围并保留启动失败诊断](https://github.com/2233admin/reverse-skill-evolver/issues/40) | UX-11、UX-14 |
| 2 | P1 | [#33 [UX/P1] 保留 open 命令的显式超时设置](https://github.com/2233admin/reverse-skill-evolver/issues/33) | UX-01 |
| 3 | P1 | [#34 [UX/P1] 让 doctor 在离线时保留诊断并给出恢复动作](https://github.com/2233admin/reverse-skill-evolver/issues/34) | UX-02、UX-08 |
| 4 | P1 | [#35 [UX/P1] 恢复 Burp bridge 连接并正确标记工具失败](https://github.com/2233admin/reverse-skill-evolver/issues/35) | UX-04、UX-13 |
| 5 | P2 | [#36 [UX/P2] 明示 evolve 预算与进度并保留中断结果](https://github.com/2233admin/reverse-skill-evolver/issues/36) | UX-09、UX-12 |
| 6 | P2 | [#37 [UX/P2] 说明 start 端口与根 URL 的使用关系](https://github.com/2233admin/reverse-skill-evolver/issues/37) | UX-07 |
| 7 | P2 | [#38 [UX/P2] 恢复乱码的经验索引并核对引用](https://github.com/2233admin/reverse-skill-evolver/issues/38) | UX-10 |
| 8 | P2 | [#39 [UX/P2] 整合首次上手流程并明确接入配置边界](https://github.com/2233admin/reverse-skill-evolver/issues/39) | UX-05、UX-06 |

原生子项顺序已核对为 #40、#33、#34、#35、#36、#37、#38、#39。#39 的原生前置为 #33、#34、#35、#36、#37、#40；其他子项无硬依赖。串行处理是用户的推进方式，没有将排序偏好伪造成依赖。

## 验证记录

| 结论 | 验证方式 | 结果与局限 |
|---|---|---|
| 已建 1 个总览与 8 个修复项 | GitHub GraphQL 重新读取全部对象 | 9 个 issue 均存在、8 个原生子关系可核查；当前都未修复 |
| 补充范围已整合 | 对照 #35/#36/#40 的实际标题与正文、临时正文文件 | 正文一致，保留原有范围与新验收条件；CRLF/LF 仅作换行归一化 |
| 当前排序和依赖一致 | 读取 subIssues 顺序与 blockedBy | #40 排第一，#39 有 6 条真实前置；其他子项无依赖 |

详见 [远端核验回执](ux-issue-receipt-2026-10-13.json)。未运行代码修复测试、真实 IDA/Burp 或模型评估。

## 总览正文快照

本轮把 2026-10-13 UX 审计及补充检查整理成可逐项修复的清单：共 14 个发现，其中 UX-03 在 main 已修复；其余 13 个发现合为 8 个独立工作项。

## 来源与授权

用户要求：“先把这些做成 issue，我们一个一个修，先整合一下”。随后明确确认使用 GitHub，并同意将 UX-11/UX-14 合成服务生命周期项、UX-13 整合进 #35、UX-12 整合进 #36。补充检查基于同一固定 main 快照，使用隔离验证；没有操作真实 IDA/Burp 或消耗真实模型预算。

审计实测对象为本地 c4d8856；建单前核对了当前 main [53010b3](https://github.com/2233admin/reverse-skill-evolver/commit/53010b3d5591f78333062fe8056782ed769f4a7d)。子项正文各自附有固定 commit 的源码链接和验收条件，可从 GitHub 独立恢复，不依赖仅存在于本地的审计文档。

本轮授权是整合、去重、建单、排序；本轮不开始代码修复，不自动派发 Agent，不消费真实模型预算。逐项修复时重读各工作项与最新代码，按用户指示每次完成一项。

## 范围与顺序

建议串行顺序；只有上手说明需要前面行为修复作为正式示例依据，其他项之间没有人为硬依赖。

| 顺序 | 优先级 | 修复项 | 原发现 |
|---|---|---|---|
| 1 | P1 | [#40 限定 IDA 服务清理范围并保留启动失败诊断](https://github.com/2233admin/reverse-skill-evolver/issues/40) | UX-11、UX-14 |
| 2 | P1 | [#33 保留 open 命令的显式超时设置](https://github.com/2233admin/reverse-skill-evolver/issues/33) | UX-01 |
| 3 | P1 | [#34 让 doctor 在离线时保留诊断并给出恢复动作](https://github.com/2233admin/reverse-skill-evolver/issues/34) | UX-02、UX-08 |
| 4 | P1 | [#35 恢复 Burp bridge 连接并正确标记工具失败](https://github.com/2233admin/reverse-skill-evolver/issues/35) | UX-04、UX-13 |
| 5 | P2 | [#36 明示 evolve 预算与进度并保留中断结果](https://github.com/2233admin/reverse-skill-evolver/issues/36) | UX-09、UX-12 |
| 6 | P2 | [#37 说明 start 端口与根 URL 的使用关系](https://github.com/2233admin/reverse-skill-evolver/issues/37) | UX-07 |
| 7 | P2 | [#38 恢复乱码的经验索引并核对引用](https://github.com/2233admin/reverse-skill-evolver/issues/38) | UX-10 |
| 8 | P2 | [#39 整合首次上手流程并明确接入配置边界](https://github.com/2233admin/reverse-skill-evolver/issues/39) | UX-05、UX-06 |

## 已建子项

- [ ] [#40 限定 IDA 服务清理范围并保留启动失败诊断](https://github.com/2233admin/reverse-skill-evolver/issues/40)（P1，UX-11、UX-14）
- [ ] [#33 保留 open 命令的显式超时设置](https://github.com/2233admin/reverse-skill-evolver/issues/33)（P1，UX-01）
- [ ] [#34 让 doctor 在离线时保留诊断并给出恢复动作](https://github.com/2233admin/reverse-skill-evolver/issues/34)（P1，UX-02、UX-08）
- [ ] [#35 恢复 Burp bridge 连接并正确标记工具失败](https://github.com/2233admin/reverse-skill-evolver/issues/35)（P1，UX-04、UX-13）
- [ ] [#36 明示 evolve 预算与进度并保留中断结果](https://github.com/2233admin/reverse-skill-evolver/issues/36)（P2，UX-09、UX-12）
- [ ] [#37 说明 start 端口与根 URL 的使用关系](https://github.com/2233admin/reverse-skill-evolver/issues/37)（P2，UX-07）
- [ ] [#38 恢复乱码的经验索引并核对引用](https://github.com/2233admin/reverse-skill-evolver/issues/38)（P2，UX-10）
- [ ] [#39 整合首次上手流程并明确接入配置边界](https://github.com/2233admin/reverse-skill-evolver/issues/39)（P2，UX-05、UX-06）

8 个子项已建立原生父子关系，#40 已排在原生子项列表第一位。正式上手整合项 #39 的前置为 #33、#34、#35、#36、#37、#40，已登记原生 blocked-by 关系。其他项之间没有硬依赖；表中顺序为用户要求的串行优先级，并替代此前各子项正文中的旧建议排名。

## 去重与边界

- UX-03（Burp 构建入口）在当前 main 已有修复：[关联 #5（Gradle Wrapper）](https://github.com/2233admin/reverse-skill-evolver/issues/5)、[关联 #16（Windows 快速构建）](https://github.com/2233admin/reverse-skill-evolver/issues/16)、[关联 #22（POSIX 构建入口）](https://github.com/2233admin/reverse-skill-evolver/issues/22)。当前 build.bat 委托 Wrapper，gradlew.bat 存在；本轮未重跑构建，不重复建该修复项。
- UX-02 和 UX-08 合并为诊断/人工提示修复；UX-05 和 UX-06 合并为首次上手/配置边界整理。补充 UX-11 和 UX-14 合成 #40；UX-13 追加到 #35，UX-12 追加到 #36。
- [关联 #21（真实 OMP 验证）](https://github.com/2233admin/reverse-skill-evolver/issues/21) 继续独立保留，evolve 进度项不替代真实模型运行验收。
- 延续此前“先把路由做好”的方向；路由选择通过不等于下游任务完成。稳定路由和候选晋级策略不在本批修复范围。
- 不新增 GUI、安装器、自动编排或依赖；复用现有 CLI、MCP bridge、说明和验证方式。

## 验收条件

- [ ] 8 个子项均有独立范围、当前源码证据和可核查的验收信号。
- [ ] 子项各自关联实际交付、执行过的验证和未验证边界。
- [ ] 逐项修复后的公开参数、人工提示、JSON 合同和文档一致。
- [ ] 首次上手文档能带用户完成一个代表性任务并识别失败恢复动作。
- [ ] 已修复的构建问题未被重复开单，现有 OMP 验证项没有被混作本批结果。

## 接续

当前优先从 #40“限定 IDA 服务清理范围并保留启动失败诊断”开始，再按表中顺序逐项处理；这次顺序调整替代此前先修 open 超时的建议。各代码修复交付最小 PR 或自足证据；文档修复以可读内容、来源对照和链接核验验收。真实用户观察、真实 IDA/Burp/OMP 覆盖分别记录，不由模拟检查代替。

## 修复项 #40：[UX/P1] 限定 IDA 服务清理范围并保留启动失败诊断

在 Windows 上，对当前不可用端口使用 `start --replace-stale` 会按进程名终止所有同名 IDA MCP 服务；其他端口正在运行的任务也可能被打断。服务启动失败时 stdout/stderr 被丢弃，也没有观察子进程提前退出，用户只能看到“未就绪”。

## 来源、总览与授权

关联 [总览 #32（逐项修复 UX）](https://github.com/2233admin/reverse-skill-evolver/issues/32)。来源为 2026-10-13 UX 补充检查，固定 main commit [53010b3](https://github.com/2233admin/reverse-skill-evolver/commit/53010b3d5591f78333062fe8056782ed769f4a7d)。

用户确认将 UX-11/UX-14 合成一个服务生命周期修复项，并将其他两项补充分别整合进现有 #35/#36。本轮授权是工作项整合和排序，不在本轮开始代码修复、自动派发或真实服务操作。

## 证据与用户影响

- [清理函数](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/ida.py#L215) 执行 `taskkill /F /T /IM idalib-mcp.exe` 和 `ida-pro-mcp.exe`；[调用处](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/ida.py#L251) 没有传入当前端口或 PID。当前端口健康时会复用，但该保护不能覆盖其他端口。
- [启动逻辑](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/ida.py#L259) 丢弃 stdout/stderr，未保存进程句柄用于判断提前退出，最终只返回未就绪错误。
- 隔离检查已拦截到两个按进程名终止的命令，没有实际杀进程。模拟服务始终不可用时，观察到 stdout/stderr 为 DEVNULL、poll 调用数为 0，只返回未就绪错误。未操作真实 IDA 服务。
- 实际风险是打断其他任务、丢失未保存进度，以及无法定位本次启动失败原因；没有声称已经发生真实数据损失。

## 修复范围

在现有 IDA 启动和清理流程中，只处理当前目标且能核实归属的进程；归属不明时给出诊断，不扩大为清理所有同名进程。保存本次启动的可查日志、PID 和退出信息，失败时报告原因摘要与日志位置。复用现有实现，不新增服务管理框架或无关配置。

涉及 `reverse_skill/ida.py`、相关 CLI/IDA 使用说明及隔离测试；保持公开 JSON/退出码合同和健康服务复用行为。

## 验收条件

- [ ] 两个端口存在同名服务时，清理当前目标不会停止另一端口的健康服务或其任务。
- [ ] 清理前可核实目标进程归属；归属不明时保留进程并提供可执行诊断。
- [ ] 当前端口的健康服务仍被复用，不因显式“替换陈旧”误杀健康实例。
- [ ] 本次子进程提前退出时能报告实际退出信息和可查日志，而非只等待后返回通用未就绪错误。
- [ ] 服务长时间不就绪时有界返回，日志/PID 能说明本次启动状态；不隐瞒失败或清理其他服务。
- [ ] 以隔离进程/命令记录覆盖多端口保护、归属不明、健康复用、提前退出和超时；说明尚未完成的真实 IDA 验证。

## 接续

无其他修复项的硬依赖。因涉及其他任务和未保存进度，列为总览第一项。首次上手文档项 #39 需要本项最终启动/失败恢复行为作为准确示例。各项最新串行顺序以总览 #32 为准；修复时重读最新代码，交付最小 PR 和验证记录。

## 修复项 #33：[UX/P1] 保留 open 命令的显式超时设置

用户按文档执行 `reverse-skill --timeout 600 open sample.exe`，客户端实际只等待最多 30 秒。复杂样本仍可能超时，用户无法通过公开参数解决。

## 来源与证据

来源：2026-10-13 UX 审计及用户要求“先把这些做成 issue，我们一个一个修，先整合一下”。审计实测针对本地 HEAD c4d8856；建单前已核对远端 main 53010b3，下列问题仍有源码依据。当前授权为整理、建单和排序，本轮不启动修复或自动派发。

[当前 open 实现](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/cli.py#L403) 传入 `min(state.timeout, 30.0)`；[使用示例](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/README_zh.md#L322) 推荐 600 秒。本地隔离检查已记录请求 600、实际转发 30；未执行真实大样本分析。

## 修复范围

让 open 使用用户指定的根超时，保持默认值、失败处理、会话句柄和 JSON/退出码合同。同步必要说明。涉及 `reverse_skill/cli.py`、`tests/test_cli.py` 及 IDA 使用说明。

## 验收条件

- [ ] 指定 600 秒时实际 MCP 客户端接收 600 秒；较短合法值和默认值均按公开参数生效。
- [ ] 超时仍明确报错，没有吞错、自动重复打开或伪造成功会话。
- [ ] 隔离回归测试通过，并给出受影响 CLI 检查结果。
- [ ] PR 或证据记录区分本地参数验证与真实 IDA 分析覆盖。

## 接续

无硬依赖，建议第一项修复。本轮只建单；逐项修复时重读最新 main，在独立分支交付最小 PR。

## 修复项 #34：[UX/P1] 让 doctor 在离线时保留诊断并给出恢复动作

MCP 不可用时，doctor 只返回连接错误，已发现的本机 IDA 和注册信息也不返回。人工模式主要输出 JSON，用户不知道卡在哪一步、下一步该做什么。

## 来源与证据

来源：2026-10-13 UX 审计及用户要求“先把这些做成 issue，我们一个一个修，先整合一下”。审计实测针对本地 HEAD c4d8856；建单前已核对远端 main 53010b3，下列问题仍有源码依据。当前授权为整理、建单和排序，本轮不启动修复或自动派发。

[当前 _status_data](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/cli.py#L214) 直接传播连接错误；[doctor](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/cli.py#L254) 仍是 status 别名；[人工输出](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/cli.py#L61) 对对象直接输出 JSON。本地 CLI 使用离线测试地址时返回退出码 4、`data:null`，不代表默认服务健康。

## 修复范围

复用本地发现和连接检查，使 doctor 展示 IDA、Codex 注册、MCP 三个诊断阶段及对应恢复动作。收敛 doctor/status/integrations 的人工摘要，复用已采集数据。先确定兼容方案：现有 JSON envelope 和失败退出码必须保留，不能因显示部分诊断而将连接失败写成成功；如确需破坏公开合同，先提出具体方案。涉及 CLI、合同说明及相关测试。

## 验收条件

- [ ] MCP 离线时，doctor 仍能展示已经成功取得的本地诊断，明确指出失败阶段。
- [ ] 未安装 IDA、未注册、连接超时、协议错误、健康服务分别有可执行下一步；保持有限等待。
- [ ] 人工输出包含状态与恢复动作；不要求用户理解原始协议字段。
- [ ] `--json` stdout 仍是一个符合现有 schema 的 envelope；失败不伪装为成功。
- [ ] 现有调用方和退出码保持兼容；相关失败/成功路径有隔离回归检查。

## 接续

无硬依赖，建议第二项修复；与参数说明项共享 CLI 文件，按用户要求串行处理。只建立工作项，不自动启动运行或模型调用。

## 修复项 #35：[UX/P1] 恢复 Burp bridge 连接并正确标记工具失败

先启动 AI 客户端、再启动 Burp 时，bridge 首次获取工具失败后会一直保留 TOOLS=null。后端恢复后 tools/list 仍返回工具未加载，现有提示只让用户启动 Burp，没有完整恢复动作。

## 来源与证据

来源：2026-10-13 UX 审计及用户要求“先把这些做成 issue，我们一个一个修，先整合一下”。审计实测针对本地 HEAD c4d8856；建单前已核对远端 main 53010b3，下列问题仍有源码依据。当前授权为整理、建单和排序，本轮不启动修复或自动派发。

[tools/list](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/burp-mcp-full/mcp-bridge.js#L210) 不重新获取工具；[启动逻辑](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/burp-mcp-full/mcp-bridge.js#L230) 只 fetch 一次。本地使用真实 Node bridge 和 loopback 测试后端复现：首次响应失败、后续可成功，tools/list 时后端请求数仍为 1。未运行 Burp GUI。


补充 UX-13：当前 [tools/call 包装](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/burp-mcp-full/mcp-bridge.js#L214) 将后端 `{error: ...}` 包成正常 result.content，没有 `isError:true`。使用真实 Node bridge 与 loopback 测试后端返回 `{"error":"fixture request rejected"}`，收到的响应保留错误文本但无工具失败标记。该检查未运行 Burp GUI，也不证明实际 AI 一定误报成功。用户已经确认把这项补充整合到本 issue。

## 修复范围

工具尚未加载时，在现有 tools/list 路径进行有限时、有限次数的重新获取，保留 JSON-RPC request ID 和 stdio 输出规则。明确后端持续不可用时的恢复提示。复用 Node 标准库；不新增守护进程、轮询服务或依赖。


同时根据后端既有错误结构准确标记工具失败，保留错误详情和原请求 ID；成功结果和普通业务数据不应被误判。

## 验收条件

- [ ] 后端启动晚于 bridge 时，后续 tools/list 能恢复工具列表。
- [ ] 持续不可用、启动中返回无效内容时，在有限时间内返回明确错误；无无限重试。
- [ ] 已加载工具时保留现有行为；stdout 只有协议响应，日志留在 stderr。
- [ ] 使用隔离后端覆盖首次失败后恢复、持续失败和正常启动。
- [ ] 文档说明需要重试或重启的具体动作，并说明未做的真实 Burp 验证。

- [ ] 后端返回明确操作 error 时，响应设置工具失败标记并保留原错误详情与请求 ID。
- [ ] 成功结果、持续连接失败、无效后端响应分别按正确语义返回，不把正常业务数据误判为失败。
- [ ] 隔离测试同时覆盖重连恢复和后端操作失败标记。

## 接续

无硬依赖。最新逐项顺序以总览 #32 为准。涉及 bridge、测试与 Burp 接入说明；不修改攻击、扫描或 Java 调度语义。

## 修复项 #36：[UX/P2] 明示 evolve 预算与进度并保留中断结果

默认 max-evaluations=3 表示评估三轮用例集，用户容易当成三次模型调用。当前 12 个用例最多需要 37 次调用；CLI 到完成后才输出结果，用户无法判断是否还在推进。

## 来源与证据

来源：2026-10-13 UX 审计及用户要求“先把这些做成 issue，我们一个一个修，先整合一下”。审计实测针对本地 HEAD c4d8856；建单前已核对远端 main 53010b3，下列问题仍有源码依据。当前授权为整理、建单和排序，本轮不启动修复或自动派发。

[用例逐项评估](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/evolution.py#L311)、[完整轮次与反思](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/evolution.py#L419)、[最终输出目录与报告](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/evolution.py#L464)。当前 12 个用例，baseline+curated=24 次，最多再加 1 次 reflection 和 12 次 proposal，共 37 次；全通过时会提前停。调用上限来自源码和输入计数，没有测量真实消费。


补充 UX-12：[_evaluate](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/evolution.py#L311) 将响应留在内存，[输出目录](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/evolution.py#L464) 在完整评估结束后才创建。隔离检查使用两个用例，前三次模拟调用返回正常路线，第四次抛提供方错误：输出目录不存在，已完成响应没有归档。没有调用真实模型或测量实际费用。用户已经确认把中断结果保留整合到本 issue。

## 修复范围

在现有 CLI 和 evaluator 明确区分评估轮次、反思次数、用例数和最大模型调用数；通过 stderr 输出阶段和完成进度。保留当前预算、提前终止、结果归档与 not_promoted 规则。关联 [现有 live OMP 验证项](https://github.com/2233admin/reverse-skill-evolver/issues/21)，本项不重复创建或代替那项真实运行验收。


模型调用中途失败时保留已完成响应、冻结输入、候选上下文及失败位置，明确标记 incomplete；不把部分用例作为完整可比较评估或晋级依据。不增加自动复跑、自动续跑或新的进化框架。

## 验收条件

- [ ] help/文档明确预算单位，并按实际 fixture 数解释调用上限，不写死 37。
- [ ] baseline、curated、reflection/proposal 的进行阶段和完成数量可见。
- [ ] `--json` stdout 保持一个最终 envelope；进度只写 stderr。
- [ ] 提前全通过、预算用尽和失败时的进度不误报完成；归档和晋级边界保持。
- [ ] 用现有模拟 OMP 测试核验；未经明确预算授权不额外调用真实模型。

- [ ] 中途超时/提供方失败时，已完成响应与失败位置可从归档核查，失败不会抹掉已有结果。
- [ ] 中断归档明确标记 incomplete，不生成虚假的全套通过或可晋级结论；既有覆盖保护与 not_promoted 规则保持。
- [ ] 归档自身失败时保留原始评估错误并给出具体诊断；用模拟 OMP 覆盖中断和成功归档路径。

## 接续

无硬依赖。最新逐项顺序以总览 #32 为准。修改 evolution、CLI、相关测试和说明，不改变路由质量判据或扩大真实模型预算。

## 修复项 #37：[UX/P2] 说明 start 端口与根 URL 的使用关系

根 --url 指定 24444 后，start 仍默认启动本地 13337，而随后的 status/register 可以指向 24444。两个参数的用途未解释，用户可能启动了服务却检查另一个地址。

## 来源与证据

来源：2026-10-13 UX 审计及用户要求“先把这些做成 issue，我们一个一个修，先整合一下”。审计实测针对本地 HEAD c4d8856；建单前已核对远端 main 53010b3，下列问题仍有源码依据。当前授权为整理、建单和排序，本轮不启动修复或自动派发。

[start 的独立 port 参数](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/cli.py#L198) 和 [start_server 调用](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/cli.py#L202)。本地隔离检查记录到根 URL 为 24444 时，start 转发端口仍为 13337。这是参数说明缺口，不表示应该通过本地 start 启动任意远端服务。

## 修复范围

在 help 与现有 CLI/IDA 接入说明明确：start 控制本地监听端口，根 URL 控制调用/注册地址。给出一组非默认端口的完整启动、检查、注册例子；保持现有参数语义，避免新增配置层。

## 验收条件

- [ ] help 能直接解释两者关系，根选项需置于子命令之前。
- [ ] 非默认端口例子中 start、status、register 指向同一明确端点。
- [ ] 默认端口流程仍正确；不将远端 URL 自动转换成启动远端进程的行为。
- [ ] 核对 README、IDA skill 和 CLI contract 相关例子，无失效命令。

## 接续

无硬依赖，建议第五项修复。涉及 help 与说明；和 doctor 共用 CLI 文件，串行处理。

## 修复项 #38：[UX/P2] 恢复乱码的经验索引并核对引用

field-journal/_index.md 是规则要求优先读取的经验入口，但当前正文已经乱码。人员和 Agent 都难以识别项目经验、场景和引用。

## 来源与证据

来源：2026-10-13 UX 审计及用户要求“先把这些做成 issue，我们一个一个修，先整合一下”。审计实测针对本地 HEAD c4d8856；建单前已核对远端 main 53010b3，下列问题仍有源码依据。当前授权为整理、建单和排序，本轮不启动修复或自动派发。

[当前索引](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/skills/field-journal/_index.md#L1) 标题为“椤圭洰缁忛獙绱㈠紩”。Python 和 PowerShell 显式按 UTF-8 读取结果一致，问题仍存在于远端 main；仅修改解码选项无法恢复正文。

## 修复范围

查找可靠的 Git 历史或原始材料恢复文字，保留已有条目身份、关键词、链接和经验层级。没有可靠来源的内容标明未知，不根据乱码猜写新经验；不将 candidate/种子经验晋级为 validated。

## 验收条件

- [ ] 索引标题和正文为可读文字，恢复来源可追溯。
- [ ] 已有经验条目和链接没有因恢复而丢失；目标文件与关键引用可核查。
- [ ] 恢复时没有改变条目的事实、授权和验证层级。
- [ ] 按显式 UTF-8 重新读取并核对结果，报告无法恢复的内容。
- [ ] 简单文稿修复不新增无关依赖或形式化测试；以文件对照和链接核验验收。

## 接续

无硬依赖，建议第六项修复；无需真实安全任务或模型调用。交付索引恢复和来源说明。

## 修复项 #39：[UX/P2] 整合首次上手流程并明确接入配置边界

中文 README 有 1240 行，快速上手先要求阅读多个内部控制文件；README 要求读完立即配置，RULES 要求首次写入全局规则。新用户需要自行区分安装、日常任务、工具服务和内部进化机制。

## 来源与证据

来源：2026-10-13 UX 审计及用户要求“先把这些做成 issue，我们一个一个修，先整合一下”。审计实测针对本地 HEAD c4d8856；建单前已核对远端 main 53010b3，下列问题仍有源码依据。当前授权为整理、建单和排序，本轮不启动修复或自动派发。

[快速上手](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/README_zh.md#L143)、[Python CLI 工作流](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/README_zh.md#L284)、[读完立即配置](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/README_zh.md#L13)、[全局注入规则](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/RULES.md#L44)。信息顺序导致认知负担是审计判断；尚未获得真实用户流失率或完成时间。

## 修复范围

首页提供一条完整、可复制的代表性任务：必要前提、输入、预期路线、产物/证据路径、成功信号和失败恢复。说明首次接入修改哪些配置、如何还原，以及日常任务怎样复用已有配置。同步中英文入口和 RULES 对应说明；详细工具/维护/进化资料改为按需链接，保留现有路由与晋级合同。例子选择现有支持流程，不新造 GUI、安装器或路由系统。

## 验收条件

- [ ] 一次性接入、日常执行和维护/进化流程明确，已授权配置不在每次任务重复询问。
- [ ] 修改清单与恢复方法具体；纯阅读/审计用途不与安装副作用混淆。
- [ ] 示例使用前面修复项交付后的实际行为；中英文命令与路径一致、链接可达。
- [ ] 区分已验证的示例操作与尚未完成的真实用户测试，不声称文档改写证明流失率改善。
- [ ] 用户从首页可找到一条完整任务路径，操作前能知道必要依赖与成功结果。

## 接续

正式整合示例依赖前面 timeout、doctor、bridge、evolve 预算和 URL 说明项的最终行为；这是文档准确性的依赖，其他修复项之间没有人为硬依赖。建议第七项处理。涉及 README、RULES、相关接入说明；任何改变稳定路由或晋级策略的方案另行决定。
