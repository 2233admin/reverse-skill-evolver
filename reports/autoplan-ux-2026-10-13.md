<!-- /autoplan restore point: "F:\\projects\\reverse-skill-evolver\\.gstack\\tmp\\autoplan\\ux-autoplan-restore-20261013.md" -->
## Implementation plan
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

<!-- autoplan-accepted:ceo -->
- 保留来源计划全部 8 个 Issue、顺序、依赖、验收和真实验证边界；实施从最新 main 独立分支逐项交付，不混入 #21/#26/#31。
- #34 doctor 保留失败 v1 envelope、data:null 和退出码；人工输出已完成诊断阶段与恢复动作，JSON error.message 含简明阶段和恢复摘要；隔离检查成功、离线、超时、协议错误、未安装和未注册。
- #40 启动和探测按 monotonic 总截止点有界；本次 Popen poll 识别提前退出并报告 PID、退出码、日志位置；日志/归属读取失败必须明确报错且不扩大清理范围。多端口、归属不明、健康复用、提前退出和总超时均有隔离检查。
- #36 模型调用前冻结已验证输入和候选上下文，每个已完成响应及时保留；超时、提供方错误和 KeyboardInterrupt 保留失败位置与 incomplete，输出目录既有时继续拒绝覆盖。归档二次失败保留原始错误与归档诊断。部分集合不算完整评估，不入比较或晋级；用模拟 OMP 检查，stdout 单 envelope，stderr 进度。
- #35 仅在工具发现阶段按现有 bridge 请求路径恢复连接；实际 tools/call 的连接失败/超时不自动重放。明确操作 error 使用工具 isError 并保留请求 ID/详情，正常业务对象不误判；覆盖恢复、持续失败、操作失败和无效响应。
- #39 以现有小样本 IDA 流程作为默认代表性任务：明确已获授权的小样本/必要 IDA 与 MCP 前提，用 tools 发现实际只读工具，open 后以返回的真实 session/database 和实际地址调用工具，保存结果/输入身份/命令/退出码并 close；成功是有输入对应的有效分析产物，不能仅以工具数量或 session 存在判断。Burp、evolve 和维护机制放按需链接，仍保留 #39 原六个前置。样本具体身份与地址由实施时实际输入决定，不编造。
- 本批八项“修复交付”与代表性“真实任务验证”分开登记。#39 实施者负责验证清单与证据位置；真实执行由获授权实施者在独立环境完成，前提是用户提供/批准样本与环境，任何 OMP 消费仍需单独预算授权。#21 只承载原真实 OMP 路由验收，不替代 IDA/Burp 端到端证据；不阻塞可独立验证的修复、不由本轮自动运行。
<!-- /autoplan-accepted:ceo -->

<!-- autoplan-accepted:dx -->
- #39 提供按shell和cwd编号的完整现有CLI独立任务路径，包括必要前提、安装/一次性配置、启动/诊断、tools、open、真实session/地址的只读call、输入身份/命令/退出码/有效产物保存和close；注明每步成功信号及恢复。一次性与日常步骤分记，完整TTHW从首次阅读到理解有效分析产物，包含依赖准备；当前时间unknown，2–5分钟仅拟定愿景，不作为新增发布门。
- #39 明确现有CLI独立运行不要求全局RULES注入或Codex注册；可选Agent接入写明作用域、实际改动、已授权配置复用及恢复。没有实现的项目级自动路由安装器不许宣称存在；中英文入口和RULES说明一致，稳定路由/晋级逻辑不变。
- #34/#35/#36/#40 已列失败消息包含问题、已观察原因或明确unknown、具体恢复动作和稳定文档锚点；复用既有message/stdio，不新增JSON envelope字段或改变退出码。依据真实检测值生成提示，不要求自动外传样本或响应。
- #36 捕获并归档KeyboardInterrupt，沿用当前evolve非零退出码1；--json最终单envelope为ok=false/data:null/error.code=interrupted，message包含incomplete、原阶段与已保留归档位置。人工模式明确中断；进度在stderr且不报完成。原中断与二次写盘错误并存，使用模拟OMP/CliRunner覆盖中断、提供方失败和归档失败。
<!-- /autoplan-accepted:dx -->

<!-- autoplan-accepted:eng -->
- #40整体readiness包含modern/legacy协商、tools/list、legacy DELETE及slow-drip；采用调用者拥有的一次性探测进程和父端剩余总deadline，超时仅清理本次探测进程，不动IDA。正常McpClient命令timeout语义不改；ida.py/mcp.py的必要适配和现有调用方/协议回归同项交付，记录Windows启动/清理延迟，不声称精确实时保证。
- #40归属记录绑定PID、创建时间、exe/已验证启动链和目标端口；只有本工具已记录且当前可证明的实例允许清理。Windows结束前核对并持有同一实例句柄、再检查健康；未知/权限不足/身份变化/手动未记录/其他端口均保留并诊断。并发启动准确区分当前启动与被复用实例，清理无用启动仅通过自己的Popen对象。覆盖PID复用、核验后健康、同端口竞争、wrapper子链和日志/记录失败。
- #35首次fetch与list恢复共享总时限发现函数；总timer超时destroy请求，成功/失败均释放timer。固定启动等待后stdio可处理initialize；HTTP状态和工具字符串数组结构有效才缓存，空列表不假称ready。并发list共享一个in-flight Promise、每个ID独立响应、失败清in-flight、旧失败不清成功；用真实Node+loopback覆盖无响应、slow-drip、断流、HTTP错误、JSON错误对象和并发完成顺序；不重放tools/call。
- #34保留最新main status/register/doctor的Codex查询超时exit3与快失败合同；doctor保留已完成本地诊断，查询启动/解码错误保留原分类/退出码，MCP标unknown未执行，invalid/无对象不冒充确定未注册。未发现本机IDA在可用远端MCP场景可作为诊断警告，不能无依据把既有成功变退出3。实际多失败按现有调用顺序保留原异常优先级；分别回归doctor/status/register和恢复摘要。
- #36有效输入通过现有验证后、首次模型调用前独占创建输出并冻结输入/候选，初态incomplete；每条返回原始响应在解析/验证前追加并flush，reflection/candidate身份在proposal评估前保存。固定序号/单JSONL存响应，fixture ID仅作数据不拼路径；所有必要归档成功后同文件系统原子提交完整results，完整既有字段/预算/frontier/血缘/覆盖/not_promoted保留。首次/逐条/最终写失败立即停后续模型调用，保留此前持久化前缀与原异常/二次归档诊断，不伪完整。
- #36测试覆盖baseline/curated/reflection/proposal所有中断/提供方失败位置、invalid/empty/超大reflection、首次和最终写盘失败、路径型fixture ID、既有输出拒绝覆盖与正常完整结果。经cli_module.main验证Ctrl+C exit1、唯一v1 failed envelope、interrupted/incomplete/阶段/归档路径、stderr进度不报完成。保留现有full-suite/任务原文/祖先/预算测试，invalid-reflection改为保存已调用证据但仍不调用proposal。
- 同步reverse-skill.opencli.json的doctor描述、replace-stale限定归属、evolve轮次/预算单位和exit1中断说明，并在各原Issue同步CLI help、相关中英文文档和回归，不新建重叠票或把整体排序伪作依赖。
<!-- /autoplan-accepted:eng -->
## Review record

### Intake and authority

本文件是 #32 的 autoplan 审查副本，不是新的任务真源。原整合清单和既有工作树不改；后续实施仍按仓库 OpenSpec 和逐项 Issue 合同推进。本轮只规划，不修代码、关票、发布或消费真实 IDA/Burp/OMP 预算。

远端 2026-10-13 回读：15 个开放 Issue；本轮采用今天的 UX 总览 #32 和 #33–#40。范围问题已在聊天提出，尚无新范围答复，按最近整合清单的 UX 批次继续。main 为 53010b3d5591f78333062fe8056782ed769f4a7d；当前工作树 HEAD c4d8856 落后 main，不能把 main 已存在的构建/bridge 测试遗漏判断为产品缺陷。实施必须从当时最新 main 的干净独立分支开始。

先前 office-hours 的“先把路由做好”仍是项目方向：这批解决已确认的运行和恢复缺陷，不改变稳定路由、评估胜负标准或候选晋级。自动发现的 2026-10-10 routing 设计文档只提供该边界，不是本批 UX 需求来源。当前 Draft PR #26/#31 属 OMP 能力线，不并入 UX 交付。

Code Intel 执行失败：read DAG capability registry: 系统找不到指定的路径。使用定向 rg、固定 main 源码和 Issue 正文作为证据。gh CLI 成功读取 GitHub，连接器 USER_NOT_LOGGED_IN 不影响本轮。UI scope=no；DX scope=yes（37 处术语命中，且产品为开发者/Agent 工具）。gstack 原生审查使用当前 Codex harness；Claude 安装的外部 Codex 步骤因 under_codex 不执行，不能声称双模型一致。

### CEO Step 0: premise, reuse, alternatives and scope

真实问题是用户按文档操作后无法可靠等待、定位失败或保存已完成结果，且旧清理路径可能打断另一项 IDA 任务。什么也不做会保留这些已核实风险；没有真实流失率、耗时或费用数据，不以这些数字论证扩项。计划直接修复公开入口及恢复路径，代表性任务完成仍需真实环境验证。

复用：ida.start_server/find_latest_ida、cli._status_data/emit/_envelope、现有 McpClient、bridge 的 fetchTools/callTool、evolution._evaluate/_reflect/evolve 和现有 pytest/Node/Gradle 检查。参考良好模式是 _envelope 的统一失败出口、evolve 的冻结输入及拒绝覆盖；避免 _terminate_stale_servers 的按名字全杀和 bridge 将错误当成功文本返回。新日志、进度和不完整归档留在对应模块，不新增管理层、依赖或进化框架。

三层判断：成熟方案是有限等待、可识别进程归属、明确工具执行错误和本地诊断；官方 MCP/Windows/Python 资料可支撑这些机制；按第一原则，更多自动重试并不能补回已经丢失的评估响应，应该先保存证据。更大 GUI/安装器/服务编排不能替代这些具体修复，拒绝作为本批扩项。

候选对比：A 修现有代码路径（采用，完整保留 8 项）；B 只改文档（拒绝，不能消除运行缺陷）；C 新建统一服务与评估管理框架（拒绝，增加维护和迁移）。A 的实施文件分批约 3–6 个，整批约 12–15 个（估计，文档多处复用）；按一项一 PR 控制影响面，不把文件数当削减验收的理由。

12 个月理想：开发者能从一个入口完成一项可验证任务，失败有恢复动作和证据，已有配置可复用。当前有 CLI/bridge/归档但恢复断裂；本批补齐公开参数和恢复一致性；真实 OMP 路由验证 #21、能力线 #27–#30 继续独立，不能由本批替代。

SELECTIVE EXPANSION 的 5 个邻近改善检查：失败提示下一步（#34 已含）、日志/PID 可查（#40 已含）、可复制非默认端口例子（#37 已含）、进度与调用单位（#36 已含）、恢复工具失败标记（#35 已含）。全是既有范围，不重复扩项。没有新的 TODO 写入；不建立平行路线图。

时间推演（估计，非实测）：第 1 小时/CC 10–20 分钟确认最新 main、公开合同和可替代进程归属证据；第 2–3 小时/CC 15–30 分钟完成单项最小实现及关键隔离回归；第 4–5 小时/CC 15–30 分钟核验调用方、失败消息与说明；第 6 小时以后/CC 10–20 分钟形成 PR 证据，真实环境验收时间未知。#40 不确定归属默认保留进程；#34 不改失败 data:null；#36 不完整结果禁止进入比较/晋级。

### Decision Audit Trail

| # | Phase | Decision | Classification | Principle | Rationale | Rejected |
|---|---|---|---|---|---|---|
| C1 | CEO | 保留 8 项与 #40→#33→#34→#35→#36→#37→#38→#39 串行顺序 | Mechanical | P3/P4 | 已有 #32 合同，不重拆票 | 新一套 Issues/路线图 |
| C2 | CEO | doctor 人工模式显示分阶段诊断，失败 JSON 保留 v1 envelope/data:null/退出码 | Taste | P5/P1 | 数据合同和本地诊断均要满足，失败摘要可放 error.message；需要具体 JSON 阶段对象另行版本决策 | 直接把失败改成 ok:true 或非空 data |
| C3 | CEO | #40 使用真实时间截止点限制启动与探测总等待，并保留 PID/日志/退出信息 | Mechanical | P1 | wait_seconds 轮数不能保证墙钟时间，属于现有有界等待验收 | 只改“15秒”提示、继续误报时限 |
| C4 | CEO | #36 在模型调用前冻结输入，每条完成响应及时归档，失败保留 incomplete | Mechanical | P1/P4 | 已完成响应不能等整个轮次成功才落盘，保持无自动续跑 | 自动重跑、部分比较或晋级 |
| C5 | CEO | 工具操作失败使用 isError；不盲重试已发出的 tools/call | Mechanical | P1/P5 | 扫描/攻击/配置修改可能有副作用；工具发现重连不等于重放操作 | 通用 retry 包装所有请求 |
| C6 | CEO | #39 主路径采用小样本 IDA open→sessions→一个已发现只读工具→close | Taste | P5/P3 | README 已支持，单任务不要求 Burp/evolve 全部配置 | 全工具链安装作为首个任务前提 |
| C7 | CEO | 真实代表性任务单独记录待验证、执行责任与环境授权 | Mechanical | P1 | 原验收已要求区分真实证据；已交付不是已实测 | 按关票数推断完整任务成功 |

### CEO decision ledger

| ID and owner | Contract and evidence | Current | Proposed | Status | Exact approval and scope |
|---|---|---|---|---|---|
| C1 / coordinator | #32 顺序与边界 | 8 项串行 | 保留 | approved | 用户调用 autoplan；原 #32 明确合同 |
| C2 / #34 owner | schema allOf: failed data=null | 失败不留诊断 | 人工分阶段+JSON error.message 摘要 | approved-provisional-taste | autoplan P5/P1 自动建议；最终 gate 可覆盖 |
| C3 / #40 owner | start_server 循环每次 probe 3 秒 | 等待次数 | monotonic 总截止点 | approved | autoplan P1；#40 有界失败条件 |
| C4 / #36 owner | mkdir 位于所有评估之后 | 响应只留内存 | incremental evidence+incomplete | approved | autoplan P1；#36 原中断归档验收 |
| C5 / #35 owner | MCP 工具失败合同+有副作用操作 | 部分失败成功包装 | 标记失败，不重放 call | approved | autoplan P1/P5；#35 原 bridge 语义边界 |
| C6 / #39 owner | 原生策略两个medium发现，#39已有代表性任务验收 | 任务未选定 | 小样本IDA主路径 | approved-provisional-taste | autoplan P5/P3；保留原六前置，最终gate可覆盖 |
| C7 / #39 owner | 真实覆盖不能由关票数证明 | 接续责任未写明 | 验证清单+环境授权后独立真实记录 | approved | autoplan P1；#39原真实观察边界，不新增本轮运行授权 |

<!-- autoplan-accepted:ceo -->
- 保留来源计划全部 8 个 Issue、顺序、依赖、验收和真实验证边界；实施从最新 main 独立分支逐项交付，不混入 #21/#26/#31。
- #34 doctor 保留失败 v1 envelope、data:null 和退出码；人工输出已完成诊断阶段与恢复动作，JSON error.message 含简明阶段和恢复摘要；隔离检查成功、离线、超时、协议错误、未安装和未注册。
- #40 启动和探测按 monotonic 总截止点有界；本次 Popen poll 识别提前退出并报告 PID、退出码、日志位置；日志/归属读取失败必须明确报错且不扩大清理范围。多端口、归属不明、健康复用、提前退出和总超时均有隔离检查。
- #36 模型调用前冻结已验证输入和候选上下文，每个已完成响应及时保留；超时、提供方错误和 KeyboardInterrupt 保留失败位置与 incomplete，输出目录既有时继续拒绝覆盖。归档二次失败保留原始错误与归档诊断。部分集合不算完整评估，不入比较或晋级；用模拟 OMP 检查，stdout 单 envelope，stderr 进度。
- #35 仅在工具发现阶段按现有 bridge 请求路径恢复连接；实际 tools/call 的连接失败/超时不自动重放。明确操作 error 使用工具 isError 并保留请求 ID/详情，正常业务对象不误判；覆盖恢复、持续失败、操作失败和无效响应。
- #39 以现有小样本 IDA 流程作为默认代表性任务：明确已获授权的小样本/必要 IDA 与 MCP 前提，用 tools 发现实际只读工具，open 后以返回的真实 session/database 和实际地址调用工具，保存结果/输入身份/命令/退出码并 close；成功是有输入对应的有效分析产物，不能仅以工具数量或 session 存在判断。Burp、evolve 和维护机制放按需链接，仍保留 #39 原六个前置。样本具体身份与地址由实施时实际输入决定，不编造。
- 本批八项“修复交付”与代表性“真实任务验证”分开登记。#39 实施者负责验证清单与证据位置；真实执行由获授权实施者在独立环境完成，前提是用户提供/批准样本与环境，任何 OMP 消费仍需单独预算授权。#21 只承载原真实 OMP 路由验收，不替代 IDA/Burp 端到端证据；不阻塞可独立验证的修复、不由本轮自动运行。
<!-- /autoplan-accepted:ceo -->

### CEO spec review loop result

独立原生审查 ceo_spec_review 已在一轮内终态 PASS：完整性 9、一致性 9、清晰度 9、范围 10、可行性 9；0 个发现、0 个修复、0 个未解决。该审查仅核对完整实施输入与 CEO 范围摘要，不提供源码/真实环境证据。未返回单一总分，因此 spec metrics 的 quality_score 为 null，保留五维分数，不造综合评分。

0H 文档接受按 autoplan P6 自动采用：两份文档保持八项既有验收，没有新 User Challenge；只允许继续审查，不表示代码实施或最终计划已获用户批准。0I 的逐项时间和可行性记录见 Step 0。确认从同一 checkpoint 导出当前实施输入后再启动 CEO 独立策略审查。

### Primary references for mechanisms

工具操作失败和协议错误区别依官方 [MCP tools specification](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx)。进程退出观察依 [Python subprocess](https://docs.python.org/3/library/subprocess.html)，端口所属 PID 可用 Windows 原生 [Get-NetTCPConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-nettcpconnection)；PID 或进程名本身不证明本工具拥有该进程，具体归属机制须在 #40 工程设计及隔离回归中验证。

### CEO native result and dispositions

ceo_voice 的终态 INPUT 与 ceo-implementation 8a06552a6f53390b28f1d9a4cc195d1486221ff9467ea185300300ae6dfc1fde 一致。0 critical、0 high、2 medium：代表性任务未定，以及真实任务验收接续责任未明确。分别按 C6/C7 纳入 #39 原范围，保持六个前置和顺序，不新增真实运行授权。外部 unavailable；六维共识均 N/A，不能将原生审查称为 Claude 或双模型确认。

| CEO consensus dimension | Native Codex harness | Outside Codex from Claude install | Consensus |
|---|---|---|---|
| Premises valid | 缺陷有隔离证据，任务选择待细化 | unavailable | N/A |
| Right problem | 防误杀、可恢复的任务执行 | unavailable | N/A |
| Scope calibration | 维持 8 项 | unavailable | N/A |
| Alternatives | 复用入口，拒绝新框架 | unavailable | N/A |
| Competitive/market risks | 无竞争者数据，不编造 | unavailable | N/A |
| 6-month trajectory | 防止用关票数替代真实任务证据 | unavailable | N/A |

### CEO full review, sections 1–11

1. Architecture：CLI→HTTP MCP→IDA、stdio bridge→Burp、CLI→evaluator→OMP 三条已有边界保留；诊断和归档修改在对应拥有模块完成。发现必须避免把共用 CLI 文件变成统一服务管理层；采用逐项最小变更，调用方/tests/docs 同项核验。
2. Error & Rescue：错误必须保留阶段、原异常与恢复动作，具体映射见下表。发现 deadline、JSON partial 和归档二次失败的原计划细节不足；C2–C5 保留失败合同而补齐救援，不用全局 catch-all 假成功。
3. Security：最高风险是按进程名全杀、PID 复用/归属混淆，以及重放已发送的有副作用操作。采用核实当前目标才终止、归属不明保留、不重放 call；日志/eval 响应可能含用户样本数据，留在既有本地证据范围，文档不能要求自动外传。
4. Data/interaction：nil/错误 fixture 在消费前拒绝；空工具集不可标健康；超时保留原失败，不伪造会话；重复输出路径拒绝覆盖。异步工具列表恢复与有效工具缓存并行完成时须避免失败覆盖新成功，晚到请求保留自己的 ID；#35 工程回归控制完成顺序。
5. Quality：复用 _envelope、emit、McpClient、_evaluate/evolve 与 Node http 路径；不因文字相似新增抽象。最大关注点是诊断/归档改动不能重复维护两套结果结构；保持冻结输入和成功 report 不丢字段。
6. Tests：原计划已要求关键隔离回归，具体分层和反例见图与任务。发现现有 test_ida 仅发现/版本检查，缺生命周期保护；#40 必须增加多端口及未知归属反例，#35 使用真实 Node bridge+loopback 后端，其余用现有 CliRunner/模拟 OMP。纯文稿不新增形式化测试。
7. Performance：最慢路径为 IDA 分析（按用户 timeout）、evolve（按 fixture/预算和每次 model timeout）、启动探测（按总 deadline）。不编造 p99；响应及时落盘避免长轮次全丢，stderr 进度只列计数/阶段，不能打印完整响应。调用上限用 fixture 数 F 与可达 proposal 数 k=min(R,E−2) 计算 F×(2+k)+k，且提前结束可更少。
8. Observability：用户需要 PID/日志/exit 信息、明确失败阶段、进度和不完整结果路径；这些已由原 Issue 要求。日志/归档不能失败后静默消失，二次诊断不能覆盖原评估错误。CLI 本地工具无需新遥测平台或 dashboard，用已有证据文件和可复制恢复步骤。
9. Deploy：无 DB 迁移/云部署；一项一最小 PR，代码+回归+相关说明一起验证后交付，#39 最后整合真实最终行为。当前 checkout 落后 main，不从脏工作树提交整批差异；从最新 main 独立分支，回退该项提交/PR并保留用户现有结果与配置。
10. Future：接口、JSON 和归档兼容是后续 Agent 自动化的约束。修复可逆（5/5，代码/文档回退），终止真实进程和删除数据不可逆，不由回退代码恢复；所以必须在发生前校验归属。真实工具覆盖仍待独立验收，不建立自动晋级、自动续跑或新管理框架。
11. Design：SKIPPED（无网页、屏幕、组件或视觉设计变更）。CLI 人工输出与文档路径在 DX 审查处理，不把技术名称中的 UI 字样当视觉界面。

### CEO Error & Rescue Registry

| Method/codepath | Failure / exception | Rescue and user sees | Planned proof |
|---|---|---|---|
| ida.start_server / discovery | IDA/server 缺失，EnvironmentUnavailable | 不启动；给出安装/路径下一步，exit=3 | 假安装、缺 server |
| stale target lookup | 归属不明、权限/OSError、PID 变化 | 保留进程；指出目标、原因和检查动作 | 多端口/未知/PID 变化 |
| subprocess.Popen / log creation | OSError、PermissionError | 不丢弃原因；指出启动或日志失败 | 启动异常/日志拒绝 |
| startup polling | 提前退出 / McpTransportError | PID/exit/log；立即失败 | poll 返回退出码 |
| startup deadline | 不就绪 / McpTransportError | 总 deadline 有界，说明当前进程状态 | 假时钟+慢 probe |
| cli.open | MCP 超时或工具拒绝 | 原错误/exit；不重开、不伪造 session | 600/短/默认+失败 |
| cli.doctor/status | transport/protocol failure | 已完成阶段可见；失败 envelope 不变 | 离线/超时/协议/success |
| bridge.fetchTools | connection/timeout/malformed/empty | 有界返回，后续 list 可重新发现 | loopback 失败后恢复 |
| bridge.callTool | 操作 error / malformed response | isError 与 ID/详情，协议错误分开 | 正常业务数据不误判 |
| evolution._evaluate/_reflect | ToolOperationError/timeout/Interrupt | 已完成证据+失败位置 incomplete；原错误 | 第四调用失败/中断 |
| evidence writes | OSError / secondary archive failure | 保留原异常+写盘诊断，不覆盖输出 | 故障注入+既有目录 |
| index recovery | 无可靠历史/encoding | 未知内容如实标明，保留层级/链接 | Git 来源、UTF-8 对照 |

### CEO Failure Modes Registry

下表为要求实现后的救援/测试，不表示当前代码已修复。当前误杀、丢结果与失败包装均为待修复缺陷；规划中无残留的静默关键缺口。

| Codepath | Failure mode | Rescue | Test | User sees | Logged |
|---|---|---|---|---|---|
| #40 replace | 其他端口/未知归属 | 不终止 | 隔离命令记录 | 诊断/下一步 | target+理由 |
| #40 startup | 退出/不就绪/日志失败 | 明确失败+总时限 | fake process/clock | PID/exit/log | 本次日志 |
| #33 open | 参数无效/超时 | 原失败，合法参数全量传递 | CliRunner+client stub | error/exit | 单 envelope |
| #34 doctor | 本地成功/MCP失败 | 人工分阶段；JSON不假成功 | schema+CliRunner | 恢复动作 | error message |
| #35 list/call | 晚启动/持续失败/操作error | 有界恢复/准确失败 | loopback Node | ID/error | stderr |
| #36 evaluator | 提供方错误/中断 | incremental+incomplete | fake OMP | completed count+位置 | 本地证据 |
| #36 persistence | 写盘失败 | 保留原异常及二次错误 | write failure injection | 明确错误 | 能写部分保留 |
| #37–#39 docs | 端点错/乱码/样例假地址 | 来源/同端点/真实输入 | 文件对照/链接 | 可复制路径 | 文档/验收记录 |

### CEO diagrams

```text
Architecture: CLI -> _envelope / human summary -> McpClient -> HTTP MCP -> IDA
                   -> evolve -> existing _omp -> local immutable input/evidence
              AI -> stdio bridge -> HTTP Burp (unchanged Java runtime)

Flow: input -> existing validation -> frozen input -> operation -> evidence -> result
       nil/empty/wrong type -> reject before paid call
       upstream failure -> prior evidence + incomplete -> original error
       write failure -> original error + archive diagnostic (no overwrite)

IDA state: probe healthy -> reuse
           unavailable -> target ownership known? no -> preserve+diagnose
                     yes -> recheck exact target -> start -> ready | exited | deadline
Bridge: unloaded -> one bounded fetch per list -> loaded | explicit error; no call replay
Eval: validated -> evidence open -> running -> complete OR incomplete (never promoted)

Error flow: exception -> capture original -> persist completed work -> show failed stage
                       persistence fails -> report original AND persistence error
Rollout: latest main -> #40 -> #33 -> #34 -> #35 -> #36 -> #37 -> #38 -> #39
Rollback: failing PR -> revert only that PR -> retain logs/results/config -> recheck contract
Tests: start ownership/poll/deadline -> pytest test_ida
       timeout/doctor/envelope -> pytest test_cli + test_contract
       delayed backend/isError/ordering -> real Node bridge + loopback
       incremental evidence/budget -> existing fake-OMP pytest
       docs/encoding/links -> source and link inspection (no mirrored tests)
```

没有改代码图；ARCHITECTURE 现有总体路由图不因本批运行修复失效。README 中旧“服务不可达就清理”说明须在 #40 同步限定归属，不把图/文字留成旧行为。

### CEO NOT in scope / existing / delta / tasks

拒绝：GUI/安装器/新服务框架/新配置层/自动重放工具/自动续跑/稳定路由晋级，均已有合同边界。独立已有事项 #21、#26/#31 与 #27–#30 保留；没有从本批延期或删掉任一验收，也没有新 TODO 文件。复用模块见 Step 0 和 registry；梦想差距在真实任务证据，不在更多功能。

- [ ] CEO-T1（P2，human ~30min / CC ~10min）#39 明确小样本 IDA 主路径、按需其他工具和真实验证接续。Files: README.md、README_zh.md、RULES.md、RULES_zh.md、skills/ida-reverse/references/cli-contract.md。Verify: 样本身份/真实 session/只读工具/产物/成功信号/close 与恢复齐全，链接与源行为一致。来源：原生两个 medium 发现。估计按文档核验而非模板生成调整。
- [ ] CEO-T2（P1，human ~2h / CC ~20min）#40 明确目标归属、总 deadline、exit/log 与多端口隔离回归。Files: reverse_skill/ida.py、tests/test_ida.py、IDA 接入说明。Verify: 未知/别的端口不终止；健康复用；提前退出和假时钟总时限。来源：Sections 2/3/6/7 与 C3。

### CEO Completion Summary

| Item | Result |
|---|---|
| Mode / Step 0 | SELECTIVE EXPANSION；保留 8 项，0 新独立能力；规格 loop 1 次 PASS |
| System audit | 当前 HEAD 落后 main，Code Intel 不可用；PR #26/#31 独立 |
| 1 Architecture | 1 边界风险，按现有模块处理 |
| 2 Errors | 12 路径，0 尚无计划的救援缺口 |
| 3 Security | 3 风险类别：归属/PID、重放、本地敏感证据 |
| 4 Data/UX | 5 类边界，列表并行顺序留给 #35 回归 |
| 5 Quality | 2 模式风险，不新增管理层或重复结果合同 |
| 6 Tests | 图已写；生命周期/恢复/中断均有指定隔离证明 |
| 7 Performance | 3 慢路径，p99 未测；不编造 |
| 8 Observability | 3 既有证据缺口，均纳入相应原 Issue |
| 9 Deployment | 2 风险：旧分支、文档先于实际行为 |
| 10 Future | 代码回退 5/5；真实进程终止不可逆，先保护 |
| 11 Design | skipped，无视觉 UI |
| NOT in scope / reuse / dream delta | 已写；无新 TODO；真实证据仍待验收 |
| Registries | Error 12、failure 8，0 规划残留 silent critical gaps |
| Scope proposals / CEO archive | 0 新独立能力；CEO 摘要已保存 |
| Native / outside | 2 medium 已纳入 / unavailable，consensus N/A |
| Lake score | N/A，未进行分覆盖数值问题 |
| Diagrams / stale | 7 类覆盖（架构、流、状态、错、发布、回退、测试）；1 README 旧描述需同步 |
| Unresolved | C2/C6 provisional taste 待最终 gate，0 user challenges |

Approval readiness: PASS for autoplan intermediate review，C1–C7 依据原 Issue 或 P1/P3/P4/P5/P6 自动细化；C2/C6 最终用户可覆盖。最终计划仍 awaiting gate，不伪造批准。

### Phase 2 skip

Design skipped：此批无 screen/component/form/layout/visual UI 修改，不加载视觉审查。CLI、协议和接入说明在 DX 处理。skip 不算 completed。

### DX Step 0 investigation (0A–0G)

Product=CLI Tool + MCP/Agent integration + documentation；Mode=DX POLISH。按 autoplan P6 从 README 和 pyproject 的逆向工具用途推断 persona：会 Python/终端的安全或逆向工程师，首次接入这个包，可能已有 IDA 授权但其当前安装/配置状态未知；期望可复制命令、明确副作用和可核查产物。未得到真实用户确认，不把推断当用户亲述。persona 不改现有支持系统或产品边界。

Developer perspective（角色模拟，非用户观察）：我拿到一个已获授权的小样本，想先看看这个包能否让我从命令行得到有用分析。我可以理解 Python 环境和会话句柄，但不想先学习整个路由、日志层级和进化系统。README 同时摆出 Skill 配置、MCP 注册、工具启动和 evolve 命令，我得自己判断哪些是这次任务必需。说明要求设置全局规则时，我还想知道改了哪里、日常任务是否还要再做、怎么恢复。若机器缺少 IDA，应该在实际调用前告诉我必要条件，不能让我把连接失败误认成样本问题。如果已有 IDA 和注册信息，我希望 doctor 把这些检查结果保留下来，再解释服务为什么不可用。样本分析可能比较慢，我需要根 timeout 真正生效；看到会话句柄之后，还要知道怎样选实际地址和只读工具，并把结果保存在哪里。我不会把工具列表或一句“成功”当作完成分析。若后续要试 evolve，我想先看预算单位和预计调用上限；中断后要能找到已完成响应。当前文字和源码支持这些断点，至于我实际会花多久或是否放弃，尚无观察证据。

Competitive benchmark：比较接入选择，未计时，不能用别的边界给本项目加速背书。

| Tool | Start→useful result | Time/evidence | DX choice | Source |
|---|---|---|---|---|
| reverse-skill | 首次阅读→本机前提/CLI/MCP接入→小样本的有效只读分析结果 | unknown；文档+代码检查，非人类实测 | 一个主路径，其他工具按需 | README/CLI/#39 |
| ida-pro-mcp | 既有 IDA 条件→安装/配置→MCP 分析 | unknown；官方 README，未操作 | 明确 server/IDA 前提与安装配置 | [upstream README](https://github.com/mrexodia/ida-pro-mcp/blob/main/README.md) |
| radare2 | 工具安装→打开二进制→代码分析 | unknown；官方教程，无 MCP配置同等比较 | 显示实际命令逐步分析 | [official analysis book](https://book.rada.re/analysis/code_analysis.html) |

TTHW clock：从 persona 首次看项目入口，到理解并保存一个与小样本对应的有用只读分析结果；包含阅读、必要安装/配置和首次调用，不只计已热启动的 CLI 一行。当前 unknown，目标 Competitive 2–5 分钟是未验证的设计愿景；IDA/许可/Python 前提或大样本使该目标不可保证。单独报告依赖准备、接入和分析各阶段，不能从总耗时剔除它们并宣称达标。按 autoplan P1/P5 暂选愿景，不改变发布门、真实任务预算或引入遥测。

Lowest-effort delivery vehicle：保留 C6 小样本 IDA 主路径，使用现有 CLI + 动态 tools；不造安装器/playground/新 API。成功瞬间是获得可核查的分析输出；open/session 成功只是中间步骤。当前角色模拟/benchmark/target 均作为推断和拟定计划，不是实测分数。

| Stage | Developer does | Evidenced friction | Disposition |
|---|---|---|---|
| Discover | 从 README 找最小任务 | 内部控制与多个工具同时出现 | #39 单主路径 |
| Install | Python依赖/IDA前提/一次性配置 | 改动清单与恢复不集中 | #39 分开首次与日常，复用已有安装 |
| Hello world | start/doctor/open/只读 call | #40启动、#33timeout、#37端点差异 | 依原序修复、真实输入替代假地址 |
| Real usage | sessions/产物/close，按需Burp/evolve | 连接恢复、调用预算、partial证据 | #35/#36，各自保持能力边界 |
| Debug | doctor/日志/incomplete证据 | 阶段丢失/日志丢弃 | #34/#40/#36 问题+原因+修法 |
| Upgrade | 同步实现与文档/保留配置 | 老文档暗示自动清理 | #40/#39 同步，保留JSON/schema及已有结果 |

First-time confusion log（按文档内容构造；时间为角色扮演标签，非计时）：T+0 阅读入口遇到全局配置；T+0:30 分不清当次依赖与维护；T+1 看到 start 和根 URL 不同语义；T+2 分析出问题只见“未就绪”或连接错误；T+3 需要回文档寻找状态、恢复和证据。对应 #39/#37/#40/#34，已有合同足以修复，不把预测情绪或标签时间记成真实流失/用时。

| DX decision | Evidence/current | Proposed | Authority | Other values |
|---|---|---|---|---|
| DX1 | README多个入口 / 学习负担 | 采用C6单小样本主路径 | autoplan P5，原#39 | 六个前置、稳定路由不变 |
| DX2 | 无人类TTHW实测 | 2–5分钟设计愿景，完整计时边界 | autoplan P1/P5 provisional taste | 不造观测/保证/发布门 |
| DX3 | 旧错误只显连接/未就绪 | 问题+原因+操作/日志路径 | 原#34/#40/#36 | v1失败JSON保持 |

初始评分将在 Step 0 后逐 pass 给出；截至此处未把计划改写当体验已改善。

### DX native review and Pass 1: Getting started (3→7)

dx_voice 完整 INPUT 0467ae7f71ae29a3412fc357101e3d507cefba5ef6857b22120c9c16843cb9c4 与 snapshot 一致，提出 4 个 medium：连续上手步骤/时间、统一恢复信息、全局配置退出路径、Ctrl+C 对外合同。全部逐项核对现有合同，以下各 pass 记录处理；0 critical/high。外部 unavailable，不输出伪造“Codex says”或双模型确认。

Pass 1 对照一个主路径的 Hall of Fame 原则，检查安装、前提、首次可理解输出和真实任务终点。CLI contract 已有 pip install -e . 与动态 call，无需新安装器；但首次入口未提供连续的样本流程，存在必要前提和全局接入混读。10/10 需要实测新用户任务成功与时间，本轮不能证明，计划评分只到7。

DX-P1 采用原 #39 的必要交付细化：编号说明 shell、cwd、依赖、CLI安装、服务启动/诊断、tools、open、只读call、产物保存和close，每步给真实成功信号；一次性准备与日常操作分别计步骤，但 TTHW 总钟包含两者。示例 session、地址均来自实际输入，不能假造“可复制”占位成功。对缺 IDA/许可明确指出前提，不承诺不存在的一命令完整安装。

### DX Pass 2: CLI/API (6→8)

检查 root options、动态 call/schema、默认地址、120秒超时、失败 JSON 和幂等边界；参考渐进式参数与明确失败，而非改名。#33 修根 timeout，#37 解释监听和调用地址，#35 将操作失败与协议失败分开；保留当前命令语法、默认值和完整 MCP 输入回传。10/10 还需不同真实客户端与服务版本的观察，不能由静态计划证明。

DX-P2 接受 native finding 3 的现有能力说明：CLI 独立调用使用 State.url/McpClient，不需 Codex 注册或全局 RULES 注入；#39 把必要本地CLI/IDA依赖与可选 Agent 接入分开。不暗示已经实现项目级自动路由安装器；若用户选择全局路由接入，列出具体改动、复用条件和恢复办法，阅读/审计不是安装动作。该选择在最终 gate 可覆盖，不改稳定路由逻辑。

### DX Pass 3: errors/debugging (3→8)

三条源码可追路径：MCP离线使 _status_data 传播连接错误（现为 Error/failed envelope）；Popen 早退仍等到“did not become ready”（无退出上下文）；evolve 提供方异常发生在 mkdir 前（无已完成归档）。按现有 envelope.message 或 stdio错误字段增加问题、已观察原因/未知、恢复操作与实际日志/归档位置；稳定排障链接放 cli-contract 对应锚点或 Burp 说明，不新增 schema 字段。10/10 要真实服务和新用户确认能完成恢复，当前只有计划与隔离验收设计。

DX-P3 接受 native finding 2 的范围内统一要求，覆盖离线、timeout、protocol、早退、未知归属、provider和archive二次失败，保留码3/4/5与stdout/stderr规则。原因未观察到就写未知，不凭日志猜原因。DX-P4 接受 native finding 4：evolve 的 Ctrl+C 保存 incomplete/原阶段/路径，保留现有 main 的非零 exit=1（当前 click.Abort 落入 Exception 返回1），JSON给一个 ok=false/data:null/code=interrupted 的最终 envelope，人工明确“已中断”；不改其他命令中断合同、不改全部错误的退出码。归档失败仍说明原中断与二次错误，不伪报完成；模拟 OMP/CliRunner验证。

### DX Pass 4: docs/learning (3→8)

README 有现有命令、CLI contract 有 schema/退出码，贡献和工具详细资料已有链接，但上手与维护混在主路径、field-journal索引乱码。#38 依可靠来源恢复文字与层级，#39 为实际任务准备连续入口并同步中英文；上下文按需链接，保留专家参考。不加文档站/搜索服务来提高评分；10/10需真实查找时间与示例任务执行证据，本轮未测。Ghidra 指南抓取失败/404且目录查询未取得对应文件，已从benchmark移除，不当作技术依据；IDA/radare2原始资料可读。外部文档不作为项目运行保证。

### DX Pass 5: upgrade (6→8)

schemaVersion=1、固定退出码、OpenCLI文档和CHANGELOG已有；计划不改公开命令/根URL/端口默认值，不用新版本号掩盖失败partial改合同。采用C2兼容方案，并在#36说明成功 results.json 保持既有字段，不完整归档显式不同状态；已有输出继续拒绝覆盖。没有 breaking API，所以不加codemod或迁移框架；10/10尚缺在真实现有调用方上的升级观察。需要同步的文档属于原Issue交付，不新开升级任务。

### DX Pass 6: development environment/tooling (6→7)

Python≥3.10、Click/httpx、pytest及jsonschema已有；Node bridge用标准库；现有Actions执行Python/Java门，Windows进程行为须在Windows隔离证明。MCP动态工具不应硬编码TS SDK或另一套wrapper，测试沿用客户端stub/loopback/假时钟。10/10需要真实跨平台安装与服务观察，目前没有这类证据；不追加Docker、编辑器插件或新环境管理。main含当前checkout没有的行为/构建测试，实施重读最新main，不能把旧分支差异当删测试理由。

### DX Pass 7: community/ecosystem (5→5)

实际有MIT许可、GitHub Issues、skills/CONTRIBUTING和已存在可扩展tool/skill结构；没有实查社区响应或支持承诺，不能宣称无社区，也不能称成熟。#36公开模型调用上限缓解意外消费，IDA许可/OMP配置仍是外部前提。5/10是未证实支持成熟度的评审风险，可能影响首次遇错时能否及时求助；10/10需要真实支持/反馈证据。此次UX合同没有社区运营任务，保持该限制，不凭评分扩到收费页、论坛、支持团队或新生态能力；没有新增implementation task。

### DX Pass 8: measurement/feedback (3→6)

已有Issue/证据文件和固定输入的隔离验证可以记录故障，但无人类上手计时或流失观察；评分不可当转化结果。采用#39既有真实观察验收，在获得环境授权后记录完整TTHW总时钟、一次性/日常步骤、在哪一步失败和分析产物身份；本轮只形成清单，不开展观察。10/10需要真实反馈闭环，当前不引入遥测、定期运营或新的release gate；保留unknown结果，目标2–5分钟未证。

Skill integration appendix：产品包含Agent skill入口，因此检查但不另计分。现有路由、能力发现、TraceCard与人工晋级合同保留；入口/公开CLI说明应与实际工具一致，读取资料不得自动当安装授权。未对本包所有skill逐个质量审计；这个附录不授权全仓技能重写、help包装器、browser或扩展安装。

### DX Scorecard and checklist

以下是评审判断，不是体验实测：初始为源码/文档的现状，计划后为采用本次建议后的设计评分；代码尚未修复。无 prior DX 历史。社区和度量的低分是实际证据缺口，报告关注点，不虚构已通过。

| Dimension | Initial | Planned | Prior / what remains |
|---|---:|---:|---|
| Getting Started | 3 | 7 | 无实际TTHW，依赖准备可能超过目标 |
| API/CLI | 6 | 8 | 真实服务/客户端版本未覆盖 |
| Error Messages | 3 | 8 | 用户真实恢复效果未观察 |
| Documentation | 3 | 8 | 真正查找/使用时间未测 |
| Upgrade Path | 6 | 8 | 真实调用方升级未测 |
| Dev Environment | 6 | 7 | 跨平台真实安装未验 |
| Community | 5 | 5 | 支持成熟度未知，当前合同外 |
| DX Measurement | 3 | 6 | 形成清单，尚无用户观测 |
| Overall mean | 4.375 | 7.125 | 8维平均，非产品验收 |

TTHW=unknown→目标2–5分钟（愿景、未测）；Competitive rank=未可判定；magical moment=设计采用现有CLI的小样本有效分析产物；persona/Mode/clock见Step0。原则覆盖：渐进上手、按任务学习、失败恢复、默认可覆盖、实际上下文均在计划中；真实完成与速度证据仍缺。

- [ ] #39 编号连续命令包含shell/cwd/依赖/输入身份/真实session与地址/有效产物/close；记录一次性与日常步骤。
- [ ] CLI独立路径不要求全局规则注入；Agent接入单独说明具体作用域、改动/复用/恢复，纯审计无安装副作用。
- [ ] #34/#35/#36/#40 每种已列失败有问题、已知原因或未知、可执行恢复与稳定排障锚点；JSON/schema/stdio不变。
- [ ] #36 Ctrl+C exit=1，单failed envelope注明interrupted/incomplete/阶段/路径；进度不报完成，二次写盘失败不盖原中断。
- [ ] 动态预算、端点、默认值与中英文例子一致；文档基于每个修复的最终行为。
- [ ] CHANGELOG更新真实变化；没有破坏性迁移就不加codemod。
- [ ] 真实环境授权后记录完整TTHW和失败步骤，此前标unknown。

一命令安装所有外部工具、免费IDA、TS SDK、playground、文档搜索、遥测与社区运营不属于当前#32合同；不将通用清单条目自动扩为任务。复用emit/_envelope、CliRunner、现有README/cli-contract/Burp说明。

### DX decision audit and accepted requirements

| ID | Decision | Classification | Principle / reason | Rejected |
|---|---|---|---|---|
| DX-P1 | #39完整编号任务路径+准确前提/步骤 | Mechanical | P1/P5，既有首次上手验收 | 只放分散命令 |
| DX-P2 | CLI独立执行作为主入口，Agent全局接入可选 | Taste | P5，当前CLI已不依赖全局路由 | 全局注入成为所有用法前提 |
| DX-P3 | 在现有消息合同内统一恢复信息 | Mechanical | P1，原诊断与故障恢复 | 新error schema或堆原协议字段 |
| DX-P4 | evolve中断保留exit1，加interrupted envelope与证据路径 | Mechanical | P1/P4，保持既有非零结果 | 全仓中断策略重写/退出130变更 |
| DX2 | 完整TTHW目标2–5分钟，仅愿景 | Taste | P1/P5，未测不作发布保证 | 热执行片段冒充首次上手 |

<!-- autoplan-accepted:dx -->
- #39 提供按shell和cwd编号的完整现有CLI独立任务路径，包括必要前提、安装/一次性配置、启动/诊断、tools、open、真实session/地址的只读call、输入身份/命令/退出码/有效产物保存和close；注明每步成功信号及恢复。一次性与日常步骤分记，完整TTHW从首次阅读到理解有效分析产物，包含依赖准备；当前时间unknown，2–5分钟仅拟定愿景，不作为新增发布门。
- #39 明确现有CLI独立运行不要求全局RULES注入或Codex注册；可选Agent接入写明作用域、实际改动、已授权配置复用及恢复。没有实现的项目级自动路由安装器不许宣称存在；中英文入口和RULES说明一致，稳定路由/晋级逻辑不变。
- #34/#35/#36/#40 已列失败消息包含问题、已观察原因或明确unknown、具体恢复动作和稳定文档锚点；复用既有message/stdio，不新增JSON envelope字段或改变退出码。依据真实检测值生成提示，不要求自动外传样本或响应。
- #36 捕获并归档KeyboardInterrupt，沿用当前evolve非零退出码1；--json最终单envelope为ok=false/data:null/error.code=interrupted，message包含incomplete、原阶段与已保留归档位置。人工模式明确中断；进度在stderr且不报完成。原中断与二次写盘错误并存，使用模拟OMP/CliRunner覆盖中断、提供方失败和归档失败。
<!-- /autoplan-accepted:dx -->

### DX consensus and implementation tasks

| Dimension | Native | Outside | Consensus |
|---|---|---|---|
| Getting started <5min | 需要连续步骤+实测 | unavailable | N/A |
| Naming guessable | 现有CLI基本一致 | unavailable | N/A |
| Errors actionable | 需要恢复格式+中断合同 | unavailable | N/A |
| Docs complete/findable | 需要任务路径与配置退出 | unavailable | N/A |
| Upgrade safe | 保留schema和退出码 | unavailable | N/A |
| Dev environment | 真实环境未覆盖 | unavailable | N/A |

- [ ] DX-T1（P2，human ~1h / CC ~20min）#39 连续CLI路径与配置作用域退出。Files: README.md、README_zh.md、RULES.md、RULES_zh.md、cli-contract。Verify: 从新入口逐步核对命令、真实输入、产物/恢复和具体改动清单；与CEO-T1合并交付。
- [ ] DX-T2（P1，human ~1h / CC ~15min）#34/#35/#36/#40 原失败路径给具体恢复信息。Files: reverse_skill/cli.py、ida.py、evolution.py、mcp-bridge.js、相关测试和接入说明。Verify: 隔离每类已列失败，在原schema/stdio内验证不误报成功；按每个原Issue交付，不另建交叉大PR。
- [ ] DX-T3（P2，human ~1h / CC ~15min）#36 中断exit/envelope/位置。Files: reverse_skill/evolution.py、cli.py、tests/test_cli.py、tests/test_evolution_optimizer.py。Verify: 模拟Ctrl+C后exit1、单失败envelope、incomplete归档和原错误保留。

没有新增TODO或社区/遥测任务。历史外部覆盖未补足；本阶段完成的是计划审查，产品执行仍待实施与验证。

### Eng Step 0: scope challenge

固定目标为本UX审查副本及其完整实施投影，非当前分支diff。复核实际 main 的 start_server/_terminate_stale_servers、CLI的_status_data/open/main、bridge fetchTools/callTool/handleRequest和evolve冻结/归档位置；调用方已用rg定位，现有公共界面可复用，无需新服务管理器、通用retry库或结果类型层。

复杂度门：整批估计12–15个既有文件，0个新类/服务，8项分别最小PR；跨语言运行边界不能按类似错误格式统一成一个helper。Original arrangement 与“统一管理层”的比较保留同一验收；按autoplan P5/P3自动选原模块安排，后者无更小可信维护成本。feature list不削减，scope accepted as-is，FULL_REVIEW；实施仍按用户串行要求，不派并行实现。

已有辅助为ctypes/标准subprocess/Node http/Click与jsonschema，新方法优先原模块与系统机制。#40只杀经证明的当前目标，归属/PID变化/权限不明保留；#36在付费调用前冻结输入并逐条落盘；#35发现重连不重放operation。具体身份绑定、并行缓存和归档成功判定待本阶段审查决定，不能把这些待验证机制预写成已实现。

本批是运行缺陷修复，没有新的模型prompt质量目标；模拟OMP证明预算/证据/中断合同，真实响应质量继续#21。现有CI与安装路径复用，主仓当前尚有未提交报告/运行产物，不重置或移动；修复分支从实际最新main建立。没有新增TODO、没有找到关联revert证据；历史迭代说明JSON/调用方合同值得保留。

### Eng native findings and decisions

eng_voice INPUT=01c0344fed7ba6e94e0a1d45b270554a3f12ec8c2b478cb073276e6d9a35aae2 与快照一致；终态7项（3 P1、4 P2）。原生核对fixed main后已撤回“Codex subprocess无超时”的旧分支误判；有效发现如下。以下是计划细化，不是已验证的运行修复。

| ID | Finding/evidence | Decision / rejected | Class/principle |
|---|---|---|---|
| E1 | P1，confidence9：mcp.py Client/request/close 各请求有独立timeout，probe还协商和DELETE；外层deadline不保证总等待 | #40采用由本调用拥有的一次性探测子进程执行既有probe，父端按剩余总时限等待并只结束该探测子进程；覆盖slow-drip/协商/list/DELETE。不把进程结束作用到IDA服务。允许ida.py/mcp.py原边界内适配，不扩到普通McpClient命令的timeout语义 | Taste，P1/P5；拒绝仅外层计时或全仓HTTP客户端重写 |
| E2 | P1，confidence8：原#40只有“归属核实”而无身份竞争条件；IDA健康可能在核验后变化 | 本工具启动记录绑定进程实例（PID+创建时间+实际exe/启动链+目标端口），Windows结束前持有/核对该实例句柄并再探测健康；身份变化/未知/非本工具记录保留。两个启动竞争必须区分本次与他实例健康，不伪报本次拥有；本次无用进程只通过自身Popen对象清理 | Mechanical，P1；拒绝仅PID、仅名字、仅端口足以授权 |
| E3 | P1，confidence9：bridge main在readline前 await fetchTools，http.get无wall-clock时限 | 首次与list恢复共用一个总时限发现函数；超时destroy请求并清timer。stdio能在固定启动等待后处理initialize，HTTP状态/字符串数组结构正确才缓存 | Mechanical，P1/P4；拒绝只修list而保留启动hang |
| E4 | P2，confidence9：readline async回调可并发，多个list会各自发现 | 一份in-flight Promise并共用一次发现；每个响应保留ID，失败清in-flight，旧失败不覆新成功 | Mechanical，P5；拒绝守护轮询或通用重试框架 |
| E5 | P2，confidence9：main的registration查询有限时但在MCP之前，现有测试约定EnvironmentUnavailable/exit3/fail-fast | doctor先保留本地阶段，再遇registration超时/启动/解码失败按原失败出口，不冒充未注册；MCP标unknown未执行。保留status/register既有快失败合同，多失败按本地环境/registration先、MCP后顺序决定原错误码 | Mechanical，P1/P4；拒绝共享helper无意改变旧调用方 |
| E6 | P2，confidence9：_reflect在返回前验证，proposal全通过后才记reflection；mkdir最终才执行 | 每个返回响应在解析/验证前落证据；reflection/候选在proposal前冻结。首次调用前独占输出目录，incomplete初态；所有必要归档成功后才原子提交完整results。固定序号文件名，不从fixture ID拼路径 | Mechanical，P1；拒绝provider错误单一cutpoint或先写complete后补归档 |
| E7 | P2，confidence9：CliRunner(cli)不走cli.main；Click会将Interrupt变Abort | 中断验证同时经实际main包装层断言exit1、单failed envelope/interrupted/位置/stderr；同步OpenCLI doctor/start/evolve说明 | Mechanical，P1/P4；拒绝只测evaluator即称CLI合同通过 |

E1采用标准subprocess的受控一次性执行，代价是每次readiness probe多一个短生命周期Python进程；它是P1总时限保证的最小隔离边界，不是服务管理框架。进程创建/OS调度延迟须在Windows回归记录，不能声称实时系统式精确15秒保证。正常MCP调用保持原语义。另一个可行方案是在同步HTTP协议每个I/O/流片段中传播deadline，但影响面更大；作为最终gate的taste备选，不把未知HTTPX总时限当现成能力。

E2只对本工具已记录且可证明的实例处理陈旧服务；手动启动的未记录实例默认归属未知，给人工检查动作。持有OS实例句柄可避免重新按被复用PID发终止命令；具体API/权限及exe wrapper→Python子链需Windows隔离证明。不能因取得端口PID就称拥有服务。日志/身份记录创建失败时停止本次新启动并明确诊断，保留已有实例。

### Eng Section 1: architecture

采用上述E1–E6保留原模块边界。新增状态是本次启动的日志/进程身份、一份bridge发现Promise、evolve本次incomplete证据目录；不新增常驻服务、业务类或CLI选项。其失败必须在拥有模块抛出并让原envelope/stdio出口呈现。普通MCP命令不经过readiness子进程，不改动态工具schema和dual-era语义。

```text
CLI start -> ida.start_server -> healthy? -> reuse
                         -> own bounded probe process -> existing McpClient -> MCP/IDA
                         -> instance proof + handle -> stale target | preserve unknown
                         -> owned Popen + local log/identity -> ready/exited/deadline
CLI doctor -> local IDA -> Codex registration -> MCP (or unknown/not-run) -> original error code
stdio -> handleRequest -> cached tools OR shared discovery Promise -> bounded HTTP /tools
                      -> tools/call -> one operation -> backend result/isError (no replay)
CLI evolve -> validated frozen inputs -> exclusive incomplete directory
           -> _omp response -> raw evidence -> parse/validate -> round status
           -> reflection identity -> proposal evidence -> atomic complete report
           -> error/interrupt -> retain incomplete -> existing envelope/error exit
```

架构发现3项：总等待边界E1、进程实例安全E2、启动阻塞E3。每项均纳入原#40/#35，未减scope。规模首先受本机IDA和模型预算限制，10x并发list共享一次发现；100x不存在已承诺吞吐，拒绝据此添加新设施。回滚按单PR且不删除用户归档/配置；外部节点无新认证或监听口。

### Eng Section 2: code quality

代码质量发现2项：E4在bridge已有JS模块内只共享一个进行中的Promise；E5保留_status_data/register的原失败合同，doctor的分阶段输出不强迫三个调用方共用新“总是成功”返回类型。Python、Node、Java错误来源不同，不跨语言抽一个error/retry层。新的日志/manifest/incomplete记录使用原数据形式和标准库，不另造配置类；调用方、fixture和public描述同原Issue修。

追溯证据：ida.py的 `_terminate_stale_servers` 原调用 `taskkill /F /T /IM`；mcp.py的单请求 `timeout` 不等于整次probe；bridge `TOOLS = await fetchTools()` 在stdio创建之前；evolve `output_dir.mkdir` 在所有模型阶段之后。必要清理、timer finally、原始异常链和输入校验随移动代码保留，不以短diff删掉。共享只限fetchTools的首次与恢复两个真实调用方；不为相似格式抽wrapper。没有计划退休原有协议、预算或输入回归测试。

### Eng Section 3: test review

先独立读取实际main代码/测试，再作图：McpClient构造/关闭/probe、Codex有界lookup、最新main timeout矩阵、test_ida全部、legacy握手测试、现有冻结suite/early-stop/invalid-reflection和exact-task证据测试。框架为pytest+CliRunner/main wrapper+jsonschema，Node仅需标准运行时；不添加测试框架或为测试添加产品export/flag。

```text
Changed code paths / user flows                        Existing coverage / required proof
#40 start -> IDA/server absent                          discovery tested; retain
          -> healthy reuse / unknown ownership         GAP: both no-kill branches
          -> recorded PID/ctime/path -> held instance   GAP: reused PID/permission/other port
          -> health changed / concurrent startup       GAP: actual owner + only own cleanup
          -> probe discover/legacy/list/DELETE          protocol tested; GAP total-deadline stalls [→E2E]
          -> Popen ready/exit/timeout/log failure       GAP: PID/exit/log and clock checks
#33 open -> root timeout -> idb_open -> envelope         existing transport failure; GAP forwarding/no replay
#34 doctor -> IDA -> registration -> MCP -> output       main timeout tested; GAP partial/unknown/matrix
           status/register keep prior fail-fast         extend actual main test, preserve old contract
#35 startup/list -> shared HTTP discovery -> cache       GAP: stalled startup/status/type/slow chunks [→E2E]
          parallel list IDs -> one in-flight result     GAP: both completion orders/one discovery
          call -> success/backend error/malformed       GAP: isError + IDs + no duplicate operation
#36 validate -> exclusive output -> freeze inputs        invalid budgets tested; GAP first-write zero-call
          _omp -> raw evidence -> parse/validate         successful raw/task tested; GAP phase cutpoints
          reflect -> snapshot candidate -> proposal     lineage tested; GAP invalid reflection raw archive
          error/interrupt -> incomplete -> main          GAP: actual main exit1/interrupted/schema [→E2E]
          complete -> atomic results report             success tested; GAP final write failure
#37 port/help -> same endpoint                          source/help/manual comparison; no mirrored test
#38 index -> reliable source/UTF-8/links/tiers           Git/source/link comparison
#39 docs -> actual small-sample analysis artifact        future authorized real task [→E2E], not claimed run
```

缺口按9类合并成必要回归：实例保护、整体时限、启动诊断、timeout转发、分阶段doctor、bridge启动/缓存、bridge错误语义、跨阶段归档、main中断/最终提交。每个planned test的observable invariant、可信反例、现有覆盖为何不足和seam=none均在已保存test plan value card中，复用parametrize/现有fixture优先。没有用“文件存在/不抛异常”烟测顶替身份、码、ID、字节和次数断言。

Test artifact：gstack项目目录的 administrator-fix-issue-4-verification-gates-eng-review-test-plan-20261013-ux.md，已写入并将完整回读。原成功冻结suite、祖先/frontier、未晋级、覆盖保护和预算全保留；invalid-reflection的“无输出目录”断言需有意改成“已调用响应保留incomplete”，同时保留不评估proposal和调用次数断言。没有删除测试。此批不改routing prompt质量策略，故只跑相应模拟OMP/合同检查；#21真实质量评估独立。

E6/E7 的回归是原中断证据/JSON合同的必要证明，按autoplan P1纳入；不是可选验证深度或新产品能力。真实OS句柄/子链和真正服务覆盖仍在实施记录单独区分，假时钟不能证明网络墙钟截止、mock helper不能证明真实CLI包装层。

### Eng Section 4: performance and operational details

性能发现2项，均在原受影响路径内：readiness一次性子进程有启动/清理成本，使用剩余总预算并计入观察，不能每轮重置15秒；逐响应证据不能每次重写整个结果集合成O(F²)，采用固定单个响应JSONL追加/flush与一次最终原子results提交，引用已有冻结输入/候选文件。#35共享in-flight压制10请求的发现放大，总timer限制slow-drip，不仅是idle timeout。已有TOOLS缓存继续复用，失败不覆成功。

没有DB/N+1/index改动；top slow paths为IDA分析、模型调用和readiness（延时/数据规模需实际观察，不造p99）。正常模型最大调用为F×(2+k)+k、k=min(R,E−2)，early stop仍有效；归档失败立即停后续模型调用。原输出字节和完整报告字段保留，既有输出目录不覆盖。若写盘失败只能保留此前成功持久化的前缀，本条未成功保存必须如实报告，不声称硬盘失败也能无条件保住全部数据。

实例机制依据Windows标准API [OpenProcess](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-openprocess)、[GetProcessTimes](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocesstimes)、[TerminateProcess](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-terminateprocess)；一次性受控调用依据[Python subprocess](https://docs.python.org/3/library/subprocess.html)。这些来源证明平台机制存在，不证明拟实施的wrapper/身份链已正确。

### Eng accepted obligations and failure registry

<!-- autoplan-accepted:eng -->
- #40整体readiness包含modern/legacy协商、tools/list、legacy DELETE及slow-drip；采用调用者拥有的一次性探测进程和父端剩余总deadline，超时仅清理本次探测进程，不动IDA。正常McpClient命令timeout语义不改；ida.py/mcp.py的必要适配和现有调用方/协议回归同项交付，记录Windows启动/清理延迟，不声称精确实时保证。
- #40归属记录绑定PID、创建时间、exe/已验证启动链和目标端口；只有本工具已记录且当前可证明的实例允许清理。Windows结束前核对并持有同一实例句柄、再检查健康；未知/权限不足/身份变化/手动未记录/其他端口均保留并诊断。并发启动准确区分当前启动与被复用实例，清理无用启动仅通过自己的Popen对象。覆盖PID复用、核验后健康、同端口竞争、wrapper子链和日志/记录失败。
- #35首次fetch与list恢复共享总时限发现函数；总timer超时destroy请求，成功/失败均释放timer。固定启动等待后stdio可处理initialize；HTTP状态和工具字符串数组结构有效才缓存，空列表不假称ready。并发list共享一个in-flight Promise、每个ID独立响应、失败清in-flight、旧失败不清成功；用真实Node+loopback覆盖无响应、slow-drip、断流、HTTP错误、JSON错误对象和并发完成顺序；不重放tools/call。
- #34保留最新main status/register/doctor的Codex查询超时exit3与快失败合同；doctor保留已完成本地诊断，查询启动/解码错误保留原分类/退出码，MCP标unknown未执行，invalid/无对象不冒充确定未注册。未发现本机IDA在可用远端MCP场景可作为诊断警告，不能无依据把既有成功变退出3。实际多失败按现有调用顺序保留原异常优先级；分别回归doctor/status/register和恢复摘要。
- #36有效输入通过现有验证后、首次模型调用前独占创建输出并冻结输入/候选，初态incomplete；每条返回原始响应在解析/验证前追加并flush，reflection/candidate身份在proposal评估前保存。固定序号/单JSONL存响应，fixture ID仅作数据不拼路径；所有必要归档成功后同文件系统原子提交完整results，完整既有字段/预算/frontier/血缘/覆盖/not_promoted保留。首次/逐条/最终写失败立即停后续模型调用，保留此前持久化前缀与原异常/二次归档诊断，不伪完整。
- #36测试覆盖baseline/curated/reflection/proposal所有中断/提供方失败位置、invalid/empty/超大reflection、首次和最终写盘失败、路径型fixture ID、既有输出拒绝覆盖与正常完整结果。经cli_module.main验证Ctrl+C exit1、唯一v1 failed envelope、interrupted/incomplete/阶段/归档路径、stderr进度不报完成。保留现有full-suite/任务原文/祖先/预算测试，invalid-reflection改为保存已调用证据但仍不调用proposal。
- 同步reverse-skill.opencli.json的doctor描述、replace-stale限定归属、evolve轮次/预算单位和exit1中断说明，并在各原Issue同步CLI help、相关中英文文档和回归，不新建重叠票或把整体排序伪作依赖。
<!-- /autoplan-accepted:eng -->

| Path | Realistic failure | Rescue/proof required | User signal | Critical residual in plan |
|---|---|---|---|---|
| ownership | PID重用/其他端口/未知链 | 同实例句柄核验，保留；隔离OS/记录 | unknown+人工动作 | 0，待实施验证 |
| readiness | 协商/list/DELETE/slow chunks | owned probe process总deadline，loopback stalls | timeout+本次PID/log | 0，待实施验证 |
| startup | 子进程早退/日志失败/并发赢家 | poll/本次Popen/身份truthful | exit/log/reused | 0，待实施验证 |
| open | clamp或重复重开 | 原timeout+单调用断言 | 原失败/真实session | 0 |
| doctor | 查询失败被当未注册 | partial/unknown/fail-fast分类矩阵 | 已做/未做阶段与原退出码 | 0 |
| bridge | 初次hang/多请求fanout | total timer+single Promise+ID tests | bounded protocol reply | 0 |
| bridge call | 操作失败成功包装 | 原后端error结构映射isError | ID+详情/恢复 | 0 |
| eval persistence | 验证前丢响应/写盘失败 | raw-first/incomplete/原子complete/停调用 | 实际保存位置+二次错误 | 0 |
| eval interrupt | Click Abort→internal | main wrapper回归 | exit1/interrupted/路径 | 0 |
| docs/index | 错地址/虚假产物/乱码猜写 | 源码/来源/链接和真实任务检查 | 可复制步骤/未知来源 | 0 |

表中0指没有尚未列救援与必要证明的规划缺口，不表示实现安全或测试已通过。最主要真实风险仍是进程误杀和I/O/时限覆盖不足；在实施验收前不关票。

### Eng final task order / scope / summary

保持串行：#40→#33→#34→#35→#36→#37→#38→#39。reverse_skill/CLI文件在多项共享，Node独立也不自动并行，因为用户指定逐项处理；0并行实现lane、1串行lane。#39原六前置保留，其他项无硬依赖。每项最新main独立最小PR或自足证据，OpenSpec承载实际变更设计，本报告为Issue合同的审查证据。

| Step | Modules | Depends on |
|---|---|---|
| #40 | reverse_skill/IDA/MCP、tests、IDA docs | — |
| #33 | reverse_skill/CLI、tests、IDA docs | —（按顺序串行） |
| #34 | reverse_skill/CLI、tests、contract docs | —（共用CLI串行） |
| #35 | burp-mcp-full/bridge、tests、Burp docs | — |
| #36 | reverse_skill/evolution/CLI、tests、evolution docs | — |
| #37 | CLI help、IDA docs | — |
| #38 | skills/field-journal | — |
| #39 | README/RULES/接入说明 | #40/#33/#34/#35/#36/#37 |

拒绝/范围外：GUI、新安装器、常驻编排、自动续跑、工具操作重放、遥测/社区运营、稳定路由晋级、未授权真实服务/模型消费。既有#21、OMP能力/Draft PR保留。全阶段没有延期原8项验收，也没有新增TODO；故不创建空TODOS。可复用模块、测试与现有标准库详见各section，不重建。

- [ ] ENG-T1（P1，human ~4h / CC ~40min）#40实例安全+整体时限+诊断。Files: reverse_skill/ida.py、mcp.py、tests/test_ida.py、test_mcp.py、IDA CLI/help/docs/OpenCLI。Verify: test plan #40关键/边界，Windows disposable instance + loopback stalls；对应E1/E2，合并CEO-T2。
- [ ] ENG-T2（P1，human ~2h / CC ~20min）#35有界首次发现与single-flight，准确操作失败。Files: burp-mcp-full/mcp-bridge.js、新边界集成测试、Burp README。Verify: Node loopback stall/slow-drip/status/type/并发ID/isError/no replay；对应E3/E4。
- [ ] ENG-T3（P1，human ~3h / CC ~30min）#36原始证据先于验证、原子完整提交与main中断合同。Files: reverse_skill/evolution.py、cli.py、现有optimizer/evidence/CLI测试、相关说明/OpenCLI。Verify: 所有phase和I/O cutpoints、现有全套成功语义/调用计数；对应E6/E7，合并DX-T3。
- [ ] ENG-T4（P1，human ~1h / CC ~15min）#34查询阶段矩阵与原合同。Files: cli.py、tests/test_cli.py、cli-contract/OpenCLI。Verify: 保留main timeout矩阵status/register快失败和doctor已完成/未检查/未知提示；对应E5，按原#34交付。

| Completion item | Result |
|---|---|
| Scope challenge | scope accepted as-is / FULL_REVIEW；0新常驻服务，更新文件估计约15–18（含必要描述/测试），不因估计减少验收 |
| Architecture | 3类计划缺口E1/E2/E3均决定机制 |
| Code quality | 2类E4/E5，保留原合同和模块边界 |
| Tests | 实际source/test已读；图和9类必要gap已写；test plan持久化 |
| Performance | 2项：probe进程成本、追加归档避免重复全量写 |
| NOT in scope / reuse | 已写；0新增TODO |
| Failure modes | 10行，0未指定救援/证明的silent critical residual |
| Native / outside | 7项已纳入（3P1/4P2）/unavailable；共识6格N/A |
| Parallelization | 0并行、1串行lane，用户顺序优先 |
| Lake score | N/A（未设分覆盖选项） |
| Unresolved | 0新增User Challenge；E1机制仍为final gate可覆盖taste，非代码批准 |

Approval readiness: PASS for intermediate review。E1–E7各自依据原验收和autoplan P1/P3/P4/P5细化，当前方案保留原source与CEO/DX义务；未把外部缺覆盖算通过，最终审批仍待用户。
### Final synthesis / 19 decisions / approved

Status: APPROVED。用户在 D1 最终确认回复“A”，按原案批准全部19项决定，包括5项默认取舍（C2/C6/DX-P2/DX2/E1），没有覆盖或范围变更。批准绑定已审阅文件 SHA-256 584b0301f2a6711280de377fb7dab735ee0c1ea0f718b8520ce7ce24a16a53d8；记录时间为2026-10-13T05:56:35Z。前面的pending/provisional表述保留为各阶段历史，当前最终状态以此条为准。

此批的CEO、DX、Eng原生审查及规格loop已结束；设计skip。没有外部模型完成，不能写双模型一致；spec PASS只评文档，产品行为未修复。下一项仍是#40，其余串行顺序与#39六个前置不变。实现、真实工具/模型消费、合并和发布仍按既有授权边界推进。

原生独立发现：CEO 2 medium、DX 4 medium、Eng 3 P1+4 P2，共13条。均保留并映射到原Issue中的具体修法/证明，部分主题跨阶段重复，不把13条当13个新任务或成品Bug计数。跨阶段主题是：完整时限、错误可恢复、响应/输入证据、协议/退出码兼容、单一真实任务而非工具或关票数量。不存在新的范围质疑，不重拆8项。

| Final taste | Default and why | Viable alternative and consequence |
|---|---|---|
| C2 doctor JSON | 保留v1 failed data:null，message给阶段摘要；人工分阶段可读 | 另行设计v2结构化失败数据，增加迁移/调用方范围，未经本轮批准不实施 |
| C6 representative task | 一个小样本IDA只读分析，现有CLI即可表达 | 选Burp代表性任务，需要对应环境/示例验证；六前置保持，受影响DX/Eng重核 |
| DX-P2 onboarding entry | CLI独立主路径，可选Agent配置另述，复用已有授权 | Agent接入作主入口，增加首个任务配置负担；仍不能混淆阅读和写全局配置 |
| DX2 TTHW goal | 2–5分钟为完整时钟的设计愿景，当前unknown | 不设数值，先取得实际新用户基线；同样不造遥测/发布门 |
| E1 readiness isolation | 本调用拥有的一次性probe子进程约束协议总等待，普通MCP语义不变 | 在同步HTTP协商/全部I/O/close内传播deadline，改动面更广；不能用per-request timeout假代total |

没有新TODOS，#21真实OMP和OMP能力/Draft PR线仍独立。批准本计划不等于真实工具/模型运行预算、代码合并或发布授权；后续按用户逐项指示实施，从#40的最小OpenSpec变更与隔离回归开始。已批准的配置权限不重新询问。

### Implementation Tasks (aggregated across phases)

以下为安装的aggregator实际输出（当前分支+最近5个commit、最新phase run、exact-match dedupe）。9条均有来源/文件/估计；非精确重叠保留，并标记合并交付：CEO-T2+ENG-T1同#40；CEO-T1+DX-T1同#39；DX-T3+ENG-T3同#36；DX-T2跨原#34/#35/#36/#40随各项交付，不能另开重复跨仓任务。聚合排序不是Issue实施顺序，实施仍 #40→#33→#34→#35→#36→#37→#38→#39。原#33/#37/#38的既有任务全部保留，不因没有新的审查task而略过。

- [ ] **CEO-T2 (P1, human: 2h / CC: 20min) — ida-start** — #40 核实归属，限制总等待并保留退出日志
  - Surfaced by: ceo-review — CEO sections 2/3/6/7 and C3
  - Files: reverse_skill/ida.py, tests/test_ida.py, skills/ida-reverse/references/cli-contract.md
- [ ] **ENG-T2 (P1, human: 2h / CC: 20min) — burp-bridge** — #35 有界首次发现、共享in-flight和工具错误
  - Surfaced by: eng-review — E3/E4 stalled startup and concurrent discovery amplification
  - Files: burp-mcp-full/mcp-bridge.js, tests/test_burp_bridge.py, burp-mcp-full/README.md
- [ ] **ENG-T4 (P1, human: 1h / CC: 15min) — doctor-diagnostics** — #34 查询阶段诊断和原失败合同
  - Surfaced by: eng-review — E5 registration unknown/error matrix and retained status/register fail-fast
  - Files: reverse_skill/cli.py, tests/test_cli.py, skills/ida-reverse/references/cli-contract.md, reverse-skill.opencli.json
- [ ] **ENG-T3 (P1, human: 3h / CC: 30min) — evolve-interrupt** — #36 响应先归档、原子完整结果和main中断合同
  - Surfaced by: eng-review — E6/E7 phase/validation/I/O cutpoints and main-wrapper interruption
  - Files: reverse_skill/evolution.py, reverse_skill/cli.py, tests/test_evolution_optimizer.py, tests/test_evolution_evidence.py, tests/test_cli.py, reverse-skill.opencli.json
- [ ] **ENG-T1 (P1, human: 4h / CC: 40min) — ida-start** — #40 实例安全、完整readiness时限和诊断
  - Surfaced by: eng-review — E1/E2 total protocol deadline and process identity races
  - Files: reverse_skill/ida.py, reverse_skill/mcp.py, tests/test_ida.py, tests/test_mcp.py, reverse-skill.opencli.json
- [ ] **DX-T2 (P1, human: 1h / CC: 15min) — recovery-messages** — 按原Issue统一具体恢复信息
  - Surfaced by: devex-review — DX medium finding 2: problem/cause/recovery/docs in existing error contract
  - Files: reverse_skill/cli.py, reverse_skill/ida.py, reverse_skill/evolution.py, burp-mcp-full/mcp-bridge.js
- [ ] **CEO-T1 (P2, human: 30min / CC: 10min) — onboarding** — #39 明确小样本 IDA 主路径和真实验证接续
  - Surfaced by: ceo-review — CEO native two medium findings: representative task and real task verification handoff
  - Files: README.md, README_zh.md, RULES.md, RULES_zh.md, skills/ida-reverse/references/cli-contract.md
- [ ] **DX-T3 (P2, human: 1h / CC: 15min) — evolve-interrupt** — #36 中断保持exit1并报告incomplete位置
  - Surfaced by: devex-review — DX medium finding 4: Ctrl+C final envelope and evidence discovery
  - Files: reverse_skill/cli.py, reverse_skill/evolution.py, tests/test_cli.py, tests/test_evolution_optimizer.py
- [ ] **DX-T1 (P2, human: 1h / CC: 20min) — onboarding** — #39 编号CLI独立主路径和配置作用域
  - Surfaced by: devex-review — DX medium findings 1/3: continuous onboarding and optional global setup
  - Files: README.md, README_zh.md, RULES.md, RULES_zh.md, skills/ida-reverse/references/cli-contract.md

### Final verification receipt

- 已实际运行：gh开放Issue/UX正文读取、main SHA/PR/分支/源代码和已有测试检查；本机CLI --help；gstack restore/init、methodology、snapshot/amend/close packet与完整读回；规格审查1轮、CEO/DX/Eng原生独立终态；逐phase JSONL与安装的aggregator（9条）。
- 已写：本审查副本、不可变恢复/voice/close输入、CEO范围摘要、QA test plan、三份tasks JSONL。原整合清单和源代码未改，既有工作树保留；本轮不创建或关闭GitHub Issue、不提交/推送。
- 不可用/未运行：Code Intel缺能力注册；GitHub连接器未登录（CLI可读）；外部审查因Claude安装处于Codex harness而不可用；真实IDA/Burp/OMP、跨平台真实安装、新用户TTHW、实现回归、代码合并/发布未做。
- gstack升级、路由配置注入、brain校准及外部同步不在此次UX规划内，没有执行。最终批准前不写“approved/clean shipping”审查日志或成功完成telemetry。
- 校验限制：输入hash/保留检查证明字节身份，不替代语义审查；源/测试读取证明已有接口和缺口，不证明拟实施代码已运行。所有产品测试命令在test plan中明确为未来验证。

### Final approval receipt

D1 user choice=A（Approve as-is），source=本次用户消息“A”，approved_at=2026-10-13T05:56:35Z，approved_input_sha256=584b0301f2a6711280de377fb7dab735ee0c1ea0f718b8520ce7ce24a16a53d8。19项决定及5项默认取舍已确认，无覆盖、无新范围、无未消费等待。下一责任动作是#40的既定变更与隔离回归；排序和真实运行授权边界保留。

审查历史在本次批准后落盘，按实际证据标注：CEO clean表示规划决定已解决；Eng issues_open表示已有修复/测试工作待实现，不能当发布通过；DX issues_open保留7.125设计评分和未测TTHW。原生覆盖与外部缺覆盖分开记录，设计skip。

gstack implementation-model resolver已只读执行：自定义Claude端点未配置smart模型映射，未取得实现模型推荐。来源为用户Claude配置中的ANTHROPIC_BASE_URL；若日后选择该端点，修复方式为gstack-config set model_smart_claude <该端点实际提供的模型ID>或明确指定模型。本轮不改配置或当前Codex会话，不能从该结果推断账户资格。

## GSTACK REVIEW REPORT

| Review | Trigger | Why | Runs | Status | Findings |
|---|---|---|---|---|---|
| CEO Review | /autoplan → plan-ceo-review | Scope & strategy | 1 | CLEAR: approved plan | 2 medium mapped; 8 Issues retained |
| Outside Review | Claude-install Codex phase voices | Independent external opinion | 0 completed | UNAVAILABLE | under_codex harness mismatch; no completed external result |
| Eng Review | /autoplan → plan-eng-review | Architecture & tests | 1 | ISSUES OPEN: implementation pending | 7 native findings; 16 primary review/gap categories across sections; code/tests pending |
| Design Review | plan-design-review | Visual UI | 0 | SKIPPED | no visual UI scope |
| DX Review | /autoplan → plan-devex-review | Developer experience | 1 | ISSUES OPEN: evidence limits | 4 medium mapped; judgment 4.375→7.125 planned; TTHW unknown |

OUTSIDE COVERAGE: CEO/DX/Eng native completed on Codex harness; external Codex from Claude install unavailable in each phase; design skipped. No cross-model agreement or completed external coverage.

VERDICT: APPROVED by user choice A; all applicable plan phases reviewed. Code and verification remain pending; implementation/diff eng review required before shipping.

NO UNRESOLVED DECISIONS

