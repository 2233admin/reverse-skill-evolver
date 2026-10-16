# UX 补充检查：失败恢复与结果保留

日期：2026-10-13。对象：远端 main `53010b3d5591f78333062fe8056782ed769f4a7d`。从 GitHub 取得该固定 commit 的文件，在临时目录做隔离检查，没有修改运行代码、真实配置或远端 issue。

后续整合：用户确认后，UX-11/UX-14 已合成 [#40（IDA 服务清理和启动诊断）](https://github.com/2233admin/reverse-skill-evolver/issues/40)，UX-13 已补入 [#35（bridge 连接与工具失败标记）](https://github.com/2233admin/reverse-skill-evolver/issues/35)，UX-12 已补入 [#36（进化预算、进度与中断结果）](https://github.com/2233admin/reverse-skill-evolver/issues/36)。[总览 #32](https://github.com/2233admin/reverse-skill-evolver/issues/32) 当前有 8 个修复项，#40 排第一；代码仍未修改。下文保留审计时的观察和建议。

范围延续本轮 UX 审计，重点检查 IDA 服务生命周期、Burp bridge 的错误呈现和进化失败后的结果保留。假设使用场景是个人工作站；误杀问题的具体条件是同一台 Windows 上存在多个 IDA MCP 进程，并对不可用端口使用 `--replace-stale`。未进行全仓安全或性能扫描。

## 补充发现

### UX-11 / P1：清理陈旧服务会越过当前任务范围

- **场景**：另一端口的 IDA MCP 正在处理任务，用户在当前不可用端口执行 `start --replace-stale`。
- **行为**：[ida.py:215](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/ida.py#L215) 的清理函数对 `idalib-mcp.exe` 和 `ida-pro-mcp.exe` 使用 `taskkill /F /T /IM`；[调用处:251](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/ida.py#L251) 未传端口或 PID。按进程名执行会终止其他端口的同名服务及其进程树。
- **影响**：其他任务可能被打断，未保存进度存在丢失风险。健康服务在当前端口会被复用，这个保护不能覆盖其他端口。
- **最小修复**：只清理当前目标且能核实归属的进程；不能确认归属时给出具体诊断，不扩大到所有同名进程。用隔离检查覆盖两个端口与健康任务保留，避免实际误杀测试。

### UX-12 / P2：进化中断后，已完成的响应没有归档

- **场景**：模型已完成部分用例，后续调用遇到超时或提供方错误。
- **行为**：[逐项评估:311](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/evolution.py#L311) 将结果留在内存；[主流程:419](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/evolution.py#L419) 的错误直接传播；[输出目录:464](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/evolution.py#L464) 在全部评估结束后才创建。
- **影响**：这次已完成调用的响应无法从结果目录复查；真实调用时也会浪费已有调用投入。没有测量实际费用或复跑频率。
- **最小修复**：失败时保留已完成响应和失败位置，明确标记 incomplete，不把部分用例当成完整评估或晋级依据。保留既有覆盖保护，不增加自动复跑或新的进化框架。可与 [#36（预算和进度）](https://github.com/2233admin/reverse-skill-evolver/issues/36) 一起处理；真实 OMP 验证仍属独立的 #21。

### UX-13 / P2：Burp 的操作错误没有传成工具失败标记

- **场景**：HTTP 后端返回包含 `error` 的业务操作结果，例如某次请求被拒绝。
- **行为**：[bridge:214](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/burp-mcp-full/mcp-bridge.js#L214) 将其放入正常 `result.content` 文本，没有 `isError:true`；只有 HTTP 传输等 Promise rejection 进入外层错误分支。[仓内 MCP 客户端:382](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/mcp.py#L382) 则以明确的 `isError` 判断工具失败。
- **影响**：调用方不能通过失败标记识别这类错误，必须自行读文本；不能据此断言实际 AI 必然会误报任务成功。
- **最小修复**：根据后端既有错误结构设置工具失败标记，保留原错误详情和请求 ID。成功结果与普通业务数据不能被误判。可并入 [#35（bridge 恢复）](https://github.com/2233admin/reverse-skill-evolver/issues/35)。

### UX-14 / P2：服务启动失败缺少可查原因

- **场景**：服务子进程因环境、许可或启动参数问题退出。
- **行为**：[ida.py:259](https://github.com/2233admin/reverse-skill-evolver/blob/53010b3d5591f78333062fe8056782ed769f4a7d/reverse_skill/ida.py#L259) 丢弃 stdout 和 stderr，也没有保存进程句柄用于观察提前退出；最终只返回未就绪错误。
- **影响**：用户无法从 CLI 区分服务启动失败的具体原因；改连接参数或重复启动未必能解决。
- **最小修复**：保存本次启动的可查日志和进程退出信息，失败时给出日志位置与原因摘要。只管理自己启动的进程，不顺带停止其他服务。可以与 UX-11 合成一个 IDA 服务生命周期修复项。

## 隔离验证

| 结论 | 验证方式 | 结果与局限 |
|---|---|---|
| 清理函数未按端口或 PID 限定 | 导入固定 main 快照，将 subprocess.run 替换为命令记录器，再调用清理函数 | 退出 0；捕获两个 `/IM` 命令，无 PID/端口选择；没有实际杀进程 |
| 启动失败无子进程日志和退出信息 | 对真实 start_server 替换 IDA 发现、Popen、探测和 sleep，令服务始终不可用 | 退出 0；stdout/stderr 为 DEVNULL、poll 调用为 0，只得到未就绪错误；没有启动真实 IDA |
| 已完成模型响应未在中断时保存 | 两个测试用例，前三次模拟 OMP 调用返回正常路线，第四次抛提供方错误 | 退出 0；已完成响应 3 个，输出目录不存在，归档响应 0 个；没有调用真实模型 |
| 后端 error 被包装为正常工具结果 | 启动真实 Node bridge 和 loopback 测试 HTTP 后端，后端返回 `{"error":"fixture request rejected"}` | 退出 0；响应 content 保留错误，外层无 error、isError 未设置；未运行 Burp GUI 或评价真实 AI 行为 |

原始输出保留在本轮工具记录中，本文件保存输入条件和关键观察值。

## 排除与整合

- 没有把上一轮已列出的超时、离线 doctor、重连、预算进度、上手、参数说明或乱码重复计为新发现。
- main 的 Codex 注册代码已经取消先删除旧注册的行为，本轮未将旧工作副本的删除逻辑当成新问题。
- stdio 换行异常的假设被真实 Node 输出否定；实际收到两条有正常换行的合法响应，未列为发现。
- 审计时建议新增一个 IDA 服务生命周期修复项覆盖 UX-11/UX-14，UX-12/UX-13 分别整合到现有 #36/#35；用户后续确认后已完成上述远端整合，实际关系与正文见 [issue 整合快照](ux-issue-plan-2026-10-13.md) 和 [核验回执](ux-issue-receipt-2026-10-13.json)。

本轮未修改代码，未重跑完整测试套件，也未对真实 IDA/Burp 服务、真实模型消费和真实用户体验作验收。
