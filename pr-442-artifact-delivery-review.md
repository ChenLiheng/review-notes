# PR #442 · 产物交付与任务恢复复审

> **[最新复审 · b811e0ae](#followup-b811e0)**　R1–R4 已修复，仍有无后缀视频漏报、取消后监听残留，以及待确认的语音成功终帧边界。

> **[最新复审 · c4a4caf5](#followup)**　原 43 项中 34 项通过，9 项部分解决。另有 4 个可复现回归与 1 个协议兼容风险，建议暂缓合入。以下先保留原版记录。

- 日期 2026-12-25（上海时间）。对象 [modelstudioai/cli #442](https://github.com/modelstudioai/cli/pull/442)，读取时为 Open，未合并。
- 审查版本 `chore/download@395a6d0ba74c27b1778d09bada077d98f2aa8b84`，目标分支基线 `main@809fb0fd9d3e4849ec08363607eff80f5291fc45`。原评审未给 SHA，按问题语义对齐该 head，表中行号指向实际判断点。除明确对照基线的条目外，不推断缺陷引入时间。
- 状态为建议修复后再合入。本文只记录核验与建议，未修改第三方仓库、发表评论或触发 CI。

## 结论与合入建议

**43 条中 37 条成立，6 条部分成立。** 其中前 35 条涉及运行行为，36–37 涉及结构和提示，38–43 是测试有效性问题。成立指在文中给定条件下，代码或实验支持所述现象。部分成立指主张中的影响范围、触发前提或契约需要收窄。表中保留原级别，以下是独立的优先级判断。

1. **先保住已计费结果与交付内容。** 4、5、8 会漏报成功、选错文件或接受错误流，建议阻塞合入。6、7 一起修，保证失败及时断流并移除诊断中的完整地址。19、25 虽列 P2，也直接影响“逐项交付”和“成功必有地址”的承诺，建议同步验收。
2. **目录身份单独验收。** 1、2 的防御缺口有依据，实际损害还需要并发修改权限与特定时序，未证实普遍可触发。3 跨越整次重试。即使接受最终复核到发布之间的有限竞态，也不能据此忽略首次使用、错误清理和重试期间的身份约束。建议合入前明确支持的目录信任边界，并至少落实身份不明时停止写入或清理的策略。
3. **保留已有改进。** [shared/save-artifacts.ts:226](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/save-artifacts.ts#L226) 已逐项收集普通失败，[shared/dashscope-task.ts:43](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/dashscope-task.ts#L43) 已识别 FAILED、CANCELED、UNKNOWN，[image/edit.ts:289](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/image/edit.ts#L289) 已区分预览预算。第 19 项发生在进入保存器之前，第 15 项是 SUCCEEDED 内的业务失败，第 35 项是纯参数校验。三者各有独立触发条件。
4. **测试可拆分提交。** 优先让 38、39、40、42 能准确检出其对应回归，再修平台相关的 41、43。34、36 可并入视频解析重构，单独看不建议阻塞。

| 编号 | 原级别 | 判定 | 问题 | head 位置 | 建议 |
|---|---|---|---|---|---|
| [1](#r1) | P1 | 部分成立 | 临时目录的首次身份确认 | [utils/download.ts:1209](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/src/utils/download.ts#L1209) | 在创建点验证并约束后续操作 |
| [2](#r2) | P1 | 部分成立 | 清理依据来自路径快照 | [utils/download.ts:1255](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/src/utils/download.ts#L1255) | 身份不明时保留临时项 |
| [3](#r3) | P1 | 成立 | 新建目录在重试中缺少身份记录 | [utils/download.ts:1443](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/src/utils/download.ts#L1443) | 创建后补全目录快照 |
| [4](#r4) | P1 | 成立 | 并发提交汇报丢失有效 ID | [image/generate.ts:557](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/image/generate.ts#L557) | 提交时只返回已验证的 ID |
| [5](#r5) | P1 | 成立 | 视频结果混入其他格式 | [video/model-defaults.ts:254](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/video/model-defaults.ts#L254) | 按来源选取并保留原序号 |
| [6](#r6) | P1 | 成立 | 写盘失败未必能中止读流 | [speech/synthesize.ts:1245](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/speech/synthesize.ts#L1245) | 请求独立取消并保留写入错误 |
| [7](#r7) | P1 | 成立 | 完整音频地址进入过程输出 | [speech/synthesize.ts:1188](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/speech/synthesize.ts#L1188) | 从 info 删除地址 |
| [8](#r8) | P1 | 成立 | SSE 错误被当作普通帧 | [speech/synthesize.ts:1087](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/speech/synthesize.ts#L1087) | 先判业务错误再接收音频 |
| [9](#r9) | P2 | 成立 | DONE 未结束读取 | [speech/synthesize.ts:1088](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/speech/synthesize.ts#L1088) | 结束迭代并检查 stop |
| [10](#r10) | P2 | 成立 | 原始 stdout 未处理背压 | [speech/synthesize.ts:1199](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/speech/synthesize.ts#L1199) | 串行写入并监听错误 |
| [11](#r11) | P2 | 部分成立 | MCP 握手不能跟随外层取消 | [shared/aigc-mcp.ts:371](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/aigc-mcp.ts#L371) | 传递信号并关闭进行中的连接 |
| [12](#r12) | P2 | 成立 | 轮询误判独立鉴权或配额失败 | [shared/dashscope-task.ts:73](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/dashscope-task.ts#L73) | 用异常原因判断取消 |
| [13](#r13) | P2 | 成立 | Omni 正文中断分类偏差 | [omni/chat.ts:185](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/omni/chat.ts#L185) | 共享传输异常分类 |
| [14](#r14) | P2 | 成立 | 保存错误被预算中断覆盖 | [omni/chat.ts:215](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/omni/chat.ts#L215) | 隔离单项根因和最终退出 |
| [15](#r15) | P2 | 成立 | 翻译业务失败恢复建议冲突 | [omni/translate.ts:454](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/omni/translate.ts#L454) | 共享不可恢复的业务失败 |
| [16](#r16) | P2 | 成立 | 译文诊断字段取值不全 | [task/download.ts:491](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/task/download.ts#L491) | 共享消息、错误码和 ID 提取 |
| [17](#r17) | P2 | 成立 | 文件类型查表可返回非字符串 | [shared/translation.ts:47](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/translation.ts#L47) | 限定自有键和返回类型 |
| [18](#r18) | P2 | 成立 | 同一地址被选为不同格式 | [shared/task-artifacts.ts:119](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/task-artifacts.ts#L119) | 查询与下载共享业务判定 |
| [19](#r19) | P2 | 成立 | 单个目录失败阻断混合交付 | [task/download.ts:238](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/task/download.ts#L238) | 默认目录分别规划 |
| [20](#r20) | P2 | 成立 | 分目录逐项分配会重名 | [task/download.ts:251](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/task/download.ts#L251) | 整批共享 taken 并保留序号 |
| [21](#r21) | P2 | 成立 | 筛选单项后文件名丢序号 | [task/download.ts:255](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/task/download.ts#L255) | 携带分组总数和原 index |
| [22](#r22) | P2 | 部分成立 | 自动视频超时提示渠道错误 | [video/generate.ts:370](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/video/generate.ts#L370) | MCP 使用专属超时文案 |
| [23](#r23) | P2 | 部分成立 | 生成请求 ID 未进入单项错误 | [speech/generate.ts:593](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/speech/generate.ts#L593) | 在汇报前补充业务请求标识 |
| [24](#r24) | P2 | 成立 | 强制覆盖与自动命名不一致 | [shared/delivery.ts:248](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/delivery.ts#L248) | 统一确定基础文件名 |
| [25](#r25) | P2 | 成立 | 仅地址模式可报空成功 | [shared/delivery.ts:789](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/delivery.ts#L789) | 汇报前验证每个 URL |
| [26](#r26) | P2 | 成立 | 固定探测名引入额外限制 | [shared/delivery.ts:368](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/delivery.ts#L368) | 直接调用目录预检 |
| [27](#r27) | P2 | 成立 | 目录解析改变输入语义 | [utils/download.ts:603](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/src/utils/download.ts#L603) | 直接遍历原始目录段 |
| [28](#r28) | P2 | 成立 | 外层取消监听残留 | [utils/download.ts:1073](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/src/utils/download.ts#L1073) | 每次尝试统一释放 |
| [29](#r29) | P2 | 成立 | 目标变化被当成用法错误 | [utils/download.ts:1391](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/src/utils/download.ts#L1391) | 按预检和发布阶段区分 |
| [30](#r30) | P2 | 成立 | 写入超时可能触发远端重试 | [utils/download.ts:1354](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/src/utils/download.ts#L1354) | 记录第一个独立错误的来源 |
| [31](#r31) | P2 | 成立 | 内部取消的阶段与退出码矛盾 | [shared/save-artifacts.ts:220](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/save-artifacts.ts#L220) | 统一生成错误码和阶段 |
| [32](#r32) | P2 | 成立 | 翻译成功文本格式变化 | [image/translate.ts:471](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/image/translate.ts#L471) | 恢复两种成功文本投影 |
| [33](#r33) | P2 | 成立 | 音色预览失败文本缺原因 | [voice/preview.ts:175](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/speech/voice/preview.ts#L175) | 渲染失败项与恢复方式 |
| [34](#r34) | P2 | 成立 | 视频序号查找重复全量分组 | [shared/task-artifacts.ts:131](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/task-artifacts.ts#L131) | 每个快照建立一次索引 |
| [35](#r35) | P2 | 部分成立 | 预览跳过前缀检查 | [image/edit.ts:270](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/image/edit.ts#L270) | 分离参数检查和文件预检 |
| [36](#r36) | P3 | 成立 | 共享解析依赖视频配置 | [shared/task-artifacts.ts:2](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/task-artifacts.ts#L2) | 将纯解析规则下移 |
| [37](#r37) | P3 | 成立 | 用法摘要误报路径冲突 | [shared/save-artifacts.ts:364](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/src/commands/shared/save-artifacts.ts#L364) | 按原因生成摘要 |
| [38](#r38) | P3 | 成立 | 覆盖竞态测试可能假通过 | [e2e/delivery-review.e2e.test.ts:345](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/tests/e2e/delivery-review.e2e.test.ts#L345) | 让通用任务只返回一个产物 |
| [39](#r39) | P3 | 成立 | 上传取消断言证据不足 | [e2e/delivery-review.e2e.test.ts:548](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/tests/e2e/delivery-review.e2e.test.ts#L548) | 观察未完成响应提前关闭 |
| [40](#r40) | P3 | 成立 | 退避取消用例未同步到退避 | [tests/download-publish.test.ts:958](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/tests/download-publish.test.ts#L958) | 用现有 sleepMock 建立同步点 |
| [41](#r41) | P3 | 成立 | 权限模拟写失败不可移植 | [output/speech-recognize-output.test.ts:600](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/tests/output/speech-recognize-output.test.ts#L600) | 在保存阶段注入故障 |
| [42](#r42) | P3 | 成立 | 描述符测试容许一次泄漏 | [tests/download-publish.test.ts:1754](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/tests/download-publish.test.ts#L1754) | 跟踪本次临时描述符 |
| [43](#r43) | P3 | 成立 | 路径断言固定使用正斜杠 | [output/speech-synthesize-output.test.ts:804](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/tests/output/speech-synthesize-output.test.ts#L804) | 按平台拆分路径 |

## 优先核验的八项风险

<a id="r1"></a>

### 1. 临时目录的首次身份确认（部分成立）

mkdir(0700) 后保存 lstat 结果，打开 payload 前没有目录类型校验。1241–1248 比对的是文件，857、960 附近已有后置目录校验。缺口在首次使用之前。只有父目录可被其他写入方改动等条件具备时，才涉及越界写入风险，未验证实际越界。

**修复建议**　先拒绝非目录和链接，记录目录身份，使用前后复核。需要抵御不可信共享父目录时，用平台支持的句柄相对操作贯穿创建、发布和清理，或拒绝无法保证的目标。单用 Node 的 opendir 加路径拼接不能提供这种保证。

**回归验证**　模拟目录类型不符或身份不一致，断言不打开载荷、不发布、关闭句柄。保留普通私有目录成功用例。

<a id="r2"></a>

### 2. 清理依据来自路径快照（部分成立）

首次 fstat 失败且 descriptorOpen 时，用当前路径的普通文件状态填 fileStat。清理时虽会再次比对，但两次证据均来自路径，无法证明与已打开文件相同。误删还依赖目录内容能被并发改动，普通 EIO 本身不足以证明误删。

**修复建议**　描述符尚开时可有限重读其状态。仍失败就关闭描述符，跳过无法确认归属的文件，只尝试移除已确认的空目录，保留首个错误。同步修改第 42 项的残留断言。

**回归验证**　注入首次失败后成功、持续失败两种结果。前者正常清理，后者不得按路径认领，二者均无未关闭描述符。

<a id="r3"></a>

### 3. 新建目录在重试中缺少身份记录（成立）

359–405 对既有祖先核对 real/dev/ino，对 missing 段只查类型。materializeAncestor 返回路径，1444–1460 仍携带旧 ancestor。同一路径的不同普通目录可以通过类型检查，已有祖先和新出现的链接已有检查。

**修复建议**　保留原祖先约束，按段记录创建或确认后的目录身份，交给每次尝试和 1390 的发布复核。共享目录的并行项使用同一份首次确认记录，不在重试时重置。

**回归验证**　用模拟文件系统让第二次检查中的目录标识变化，应在下一次传输前报目标变化。身份稳定时仍可重试成功。

<a id="r4"></a>

### 4. 并发提交汇报丢失有效 ID（成立）

shared/delivery.ts:594–607 将兑现的请求标为 ok，后续轮询异常只改变 outcome。缺 output 在 542 抛一次，561 汇报前又抛一次，阻断 image/deliver-shared.ts:474 之后的汇报。异步模式 501–503 也会直接取字段。片段实验中一好一坏触发 TypeError，taskIds 仍为空。

**修复建议**　两个入口共用 submitImageTask，校验 output?.task_id 为非空字符串，保存 ID 和可用请求标识。无效响应在 submit 内失败，轮询及汇报均消费校验结果。不要自动重提可能计费的请求。

**回归验证**　一条有效、一条缺 output，分别测等待、仅地址和异步。有效 ID 必须可见，等待模式仅汇报一次且含失败项，整体非零。全失败沿用 throwIfNoneSubmitted。

<a id="r5"></a>

### 5. 视频结果混入其他格式（成立）

taskVideoUrls 将所有 results[].url 拼入 Set。片段实验得到 mp4、jpg、pdf 和无后缀项。video/download.ts:162 与 video/generate.ts:662 均使用它。现有 e2e:1454 把图片放在 image_url，未覆盖 results 内的图片。

**修复建议**　先建混合索引，再按来源筛选。专用视频字段保留合法无后缀地址，通用结果优先看可靠媒体类型，再看 URL pathname。排除已知非视频，未知类型按接口约定处理，必要时校验响应类型，不能一律补 mp4。

**回归验证**　同一 results 放视频、海报和文档，单文件模式只请求视频。另测签名参数、无后缀专用字段、重复 URL、两个真视频及原始 index。

<a id="r6"></a>

### 6. 写盘失败未必能中止读流（成立）

core/client/stream.ts:76–89 持有 reader，133–136 在迭代退出时才取消。runtime:1133–1165 销毁 Node 流并不能保证已挂起的 reader.read 立即返回。片段实验中锁定时 body.cancel 拒绝 TypeError，1247 会吞掉它。已有 finally，不能断言每次都会挂起。

**修复建议**　给本次请求独立 AbortController，与 budget.signal 合并后传给 client.request；在写端失败通知或提前退出时立即 abort，避免等迭代器退出后才触发。保留 reader 的 finally，二次取消不能覆盖原 I/O 错误。

**回归验证**　首块后让响应保持打开，写端注入 ENOSPC。限时断言请求收到取消、服务端未完成响应关闭、原错误仍属 publish，且没有成品。

<a id="r7"></a>

### 7. 完整音频地址进入过程输出（成立）

stop 回调已有 artifact.url 和 lastAudioUrl，又调用 commandOutput.info 输出全文。runtime/output/reporter.ts:65–67 只在非 quiet 的 text 下写 stderr。若返回签名地址，该诊断含完整查询串。没有证据表明 JSON 模式或遥测也记录了它。

**修复建议**　去掉双语 info 中的地址。文件模式保留业务结果 audio_url 和必要的恢复字段，原始音频 stdout 只放字节。单独审查 1214 的失败提示是否确有恢复需要。

**回归验证**　用虚构标记检查 text 的 stderr 不含地址或参数，JSON 成功结果仍有 URL，原始输出与输入音频逐字节相等。

<a id="r8"></a>

### 8. SSE 错误被当作普通帧（成立）

只做 JSON.parse 和可选字段读取。片段实验送入一字节音频、event=error 的 JSON、stop，completeAudioStream 仍产出该字节并正常结束。若错误后直接 EOF，已有完整性检查会阻止落盘，但只报未完成。未证明真实服务必然在错误后发 stop。

**修复建议**　复用 shared/model-stream.ts:4–45 的错误提取，保留 TTS 对损坏 JSON 的严格拒绝，不能直接把该助手返回的 undefined 当正常帧。先处理 error 事件、嵌套 error 和非成功 code，再处理 stop，跨 PublishFileError 保留消息、API 码与请求 ID。

**回归验证**　错误后分别接 stop 或 EOF，均应保留服务端失败且不发布。补纯文本 error、无效 JSON、成功码和正常末帧带音频的对照。

## 流、连接和取消

<a id="r9"></a>

### 9. DONE 未结束读取（成立）

[DONE] 与空数据共用 continue。片段实验在 DONE 后保持流打开，40 ms 后 next 仍挂起，关闭后才返回。正常 stop 在 1107 已提前返回。

**修复建议**　将 DONE 单独处理为 return，让 1125 和 1207 的 stop 与非空检查立即失败。错误事件应优先判断，不能把 DONE 视作合成成功。

**回归验证**　文件和裸流均测试 DONE 后不发 EOF，短时内返回未完成并释放 reader。正常 stop 后无须等待 DONE。

<a id="r10"></a>

### 10. 原始 stdout 未处理背压（成立）

1201 忽略 write 返回值，也未等待写完成。慢管道可能积压，外层 try 不能捕获稍后发出的 error。仅影响不指定文件的流输出，进程最终如何处理 EPIPE 取决于全局监听。

**修复建议**　封装可取消的写操作，写前注册 error/close，跟踪回调，返回 false 时还须等 drain。处理提前关闭、预算和监听清理，停止上游。不要 end 共享 stdout，不把输出错误转成远端下载错误。

**回归验证**　用低水位慢 Writable 验证暂停拉取、末块写完才成功。再注入异步 EPIPE 和等待 drain 时取消，断言有界退出且无未处理事件。

<a id="r11"></a>

### 11. MCP 握手不能跟随外层取消（部分成立）

abortable 只让等待方先返回，374 未传 signal，376–378 已处理迟到成功。core/client/mcp-sdk.ts:402–440 有独立握手超时和 transport.close。因此存在两个截止时间之间的资源占用，不能说没有超时释放。

**修复建议**　把 signal 贯穿 Client.connectBailianMcp、fallback 与 SDK 适配器。监听取消并关闭当前 transport，取消后禁止再切换协议，统一清理定时器与监听，迟到成功只关闭一次。

**回归验证**　外层预算短于 SDK 超时，握手保持未完成，验证底层在外层取消时关闭。另测迟到成功、正常退出、SDK 自身超时。

<a id="r12"></a>

### 12. 轮询误判独立鉴权或配额失败（成立）

isExternalInterrupt 对非超时的已取消信号直接返回 true。片段中独立 AUTH 加中断得到 true，165–173 会重建错误并丢失 API 元数据。runtime/utils/polling.ts:73 还有竞争等待，若取消先胜出，后到错误本来就不会进入 catch。

**修复建议**　仅转换显式 INTERRUPTED、同一 reason 或可追溯到取消的异常。先保护有独立业务码的错误，沿用 192–206 的元数据。区分单项错误与批次最终退出 130。

**回归验证**　让已拒绝的 AUTH、QUOTA 在 catch 前遇到中断，保留单项错误和 request_id。取消先胜、独立超时各测一次。

<a id="r13"></a>

### 13. Omni 正文中断分类偏差（成立）

686–689 将非纯文本异常交给 omniAudioFailure。片段中 TypeError(terminated) 且 cause.code=ECONNRESET 得 GENERAL。runtime:701–720 已能识别该原因。已有 BailianError 会保留消息和 API 信息。

**修复建议**　抽取不依赖发布的传输分类器，先尊重业务错误，再识别有证据的网络原因。保留原 message、cause 和已生成文本，别将任意 terminated 都判为可重试网络故障。

**回归验证**　带 ECONNRESET 的正文终止应为 NETWORK，无已知原因仍 GENERAL。服务错误保留请求 ID，部分文本只输出一次，不写音频。

<a id="r14"></a>

### 14. 保存错误被预算中断覆盖（成立）

判定函数在 signal.aborted 时无条件返回 true，片段用独立磁盘错误验证了此点。747、765–771 还会优先抛中断或 reason。仅修改第 216 行仍可能丢失诊断。

**修复建议**　与第 12 项共用因果判定。独立写盘失败保留 toAudioSaveError，超时不得替换它。若命令约定 Ctrl-C 优先退出 130，仍在错误详情保留保存原因，避免覆盖已返回文本。

**回归验证**　分别组合 ENOSPC 与超时、Ctrl-C，核对原因、退出策略和无 audio_saved。真实取消不得提示强制覆盖。

## 恢复、分组和路径规划

<a id="r15"></a>

### 15. 翻译业务失败恢复建议冲突（成立）

SUCCEEDED 但 Success 不为 true 时 extraCheck 抛普通错误，未进入 shared/dashscope-task.ts:28 的终态集合。delivery.ts:519 没有指定 none，save-artifacts.ts:131 按 task_id 回退 task_get。task/download.ts:509 已给 none。

**修复建议**　统一构造翻译业务失败，显式指定 recovery.kind=none，并避免轮询层追加重新查询提示。只作用于失败译文，保留混合任务其他来源和可重试的传输错误。

**回归验证**　同一快照分别走等待和补取，Success=false、缺失且含译文地址均给 none，消息一致。普通轮询超时仍可查询。

<a id="r16"></a>

### 16. 译文诊断字段取值不全（成立）

506 只读 Code，507 只读顶层 request_id。shared/dashscope-task.ts:13–25 已有更完整的私有函数。omni/translate.ts:457–461 识别 RequestId，但也只读大写消息和码。

**修复建议**　导出统一的纯函数，业务 RequestId 优先，回退顶层 request_id。Code 非 undefined 时转字符串，否则取 code，消息按 Message、message、本地化默认值。让两个入口都使用。

**回归验证**　只给小写 code/message 与业务 RequestId，再测两层 ID 不同、数字码和全部缺失。断言 artifacts[].error 的三个字段。

<a id="r17"></a>

### 17. 文件类型查表可返回非字符串（成立）

普通对象按 key 直接取值，Record 的静态声明不保证运行时结果。继承成员可能为真值且非字符串。61、67–69 的输入扩展名和格式提示也有同类读取。这是类型约束问题，未发现修改映射表的操作。

**修复建议**　三个映射统一使用 Map.get 或 Object.hasOwn 加字符串检查，类型不符视为未命中。保留输入、提示、FileType、bin 的优先顺序。

**回归验证**　遍历合法映射、未知类型和继承成员名，断言只得到白名单内字符串或 undefined，最终回退 bin。

<a id="r18"></a>

### 18. 同一地址被选为不同格式（成立）

task/get.ts:48 走固定 false，task/download.ts:411–418 按业务状态选代表。片段中失败译文和 result 共用无后缀地址，FileType=document，查询得 docx，下载代表没有 format，命名回退 bin。索引仍相同。

**修复建议**　移出 task/download.ts:514 的判定，构造一次分组快照。保留首次出现的 index，优先有效来源。仅失败译文组保留位置和不可恢复状态，不通过提前过滤改变后续序号。

**回归验证**　比对两个入口对重复地址的格式、原序号和可下载性。另测翻译成功、仅失败来源、成功来源先出现。

<a id="r19"></a>

### 19. 单个目录失败阻断混合交付（成立）

241–247 在一个 try 内预检全部目录，278 起用全部 artifacts 构造 planFailureSpecs。一个不可用的 images 会使原本可写的 videos 也没有下载机会。显式单文件多结果已有单独规则。

**修复建议**　按 subDir 缓存成功的目录身份或失败，给失败组生成 priorFailure，剩余项正常分配。按原 index 合并后一次交付。不要放宽用户指定 --out 的整体限制。

**回归验证**　仅让 images 预检失败，视频写入、图片无请求，报告 saved 和 failed 各一条，整体非零且按原序排列。

<a id="r20"></a>

### 20. 分目录逐项分配会重名（成立）

默认分支每次 count=1，delivery.ts:322 默认新建 Set。片段用 180 个 ASCII 字符接 _0.png 和 _1.png，两者裁剪后同为 180 字节且相等。规划时二者都还未写盘。无需假定常见任务 ID 有这么长。

**修复建议**　循环外创建 Set<string> 并作为 taken 传入，以完整路径区分目录。先预留原序号及扩展名的字节数，再裁剪前缀。共享集合兜底，不依赖发布冲突来去重。

**回归验证**　两个同格式长 ID 产物落到相同默认目录，断言两个路径不同且内容正确。再测多字节前缀和已有同名文件。

<a id="r21"></a>

### 21. 筛选单项后文件名丢序号（成立）

256、272 都按筛选后的 artifacts.length 判断。任务帮助第 99 行承诺保留原序号。选两组中的第 1 组，结构化 index 仍为 1，文件却命名为 ID.ext。

**修复建议**　taskDownloadSpecs 返回 groups.length 或每项 needsIndex。默认目录和 --out-dir 共用生成函数，多组时保留 _0 或 _1 等原序号。显式 --out 完全照用。

**回归验证**　分别选择 index 0、1，过滤失败译文后仅剩一项，以及原本单组。比较全量和单项下载的文件名。

<a id="r22"></a>

### 22. 自动视频超时提示渠道错误（部分成立）

未传 timeoutHint，delivery.ts:448–452 默认提示凭 ID 获取。命令帮助 276、410 的 recoveryFor 已区分 MCP，有 URL 用 url，否则 none。错误在默认文案，只有传播 budget hint 的分支才可见。

**修复建议**　在 auto 分支注入专用双语提示。取址前说明可能已计费且无法用通用任务命令补查，取址后用该项 URL 提示 task download --url。REST 仍保留凭 ID 补取。

**回归验证**　分别让握手、轮询、下载超时，检查实际 stderr、error.hint 与 recovery 一致。再验证 REST 提示。

<a id="r23"></a>

### 23. 生成请求 ID 未进入单项错误（部分成立）

601 没有 request_id，620 和 713 只给摘要补值。617、705–710 中断跳过包装。保存路径 691 在 text 中仍可显示 ID，不能说所有输出都丢失。delivery.ts:727 的失败结果不含 legacy 字段。

**修复建议**　缺地址时直接填入 priorFailure.error。对保存失败和中断，在最终记录生成或重映射后补齐 error.request_id。若已有下载请求 ID，分别保留来源，避免覆盖。

**回归验证**　返回生成 ID 后分别缺地址、下载失败、Ctrl-C。检查 JSON stdout 的单项错误，不依赖 stderr，再检查文本和退出码。

## 命名、预检与发布分类

<a id="r24"></a>

### 24. 强制覆盖与自动命名不一致（成立）

普通路径经 safeArtifactFileName 限制 180 字节。image/deliver-shared.ts:128–135、speech/generate.ts:547–561 的显式前缀强制分支直接 join。超过内部长度但文件系统仍接受时，第二次可能另写一份。

**修复建议**　先用同一纯函数确定含序号和扩展名的文件名，再决定是否避让已有路径。预检与发布用同一结果。强制模式若不同输入规范化后同名，应拒绝歧义或保留区分后缀。

**回归验证**　长中文及 ASCII 前缀先普通保存再强制保存，基础路径相同。多图各有独立路径，普通重复执行仍自动避让。

<a id="r25"></a>

### 25. 仅地址模式可报空成功（成立）

priorFailure 和 priorInterrupted 之后直接 saved。片段传空白和缺失值都得到 saved。image/translate.ts:398、435 的真值判断可放过纯空白。并非每个入口都缺校验，例如 speech/generate 已 trim。

**修复建议**　提取非空字符串规范化函数，解析响应时先用，reportUrlOnlyResult 再兜底。无效项使用对应生成或轮询失败，保留可用任务 ID，别给无效 URL 恢复建议。

**回归验证**　合法 URL 与空白、非字符串、缺失混合，合法项仍返回，整体非零且没有虚假 legacy 成功字段。

<a id="r26"></a>

### 26. 固定探测名引入额外限制（成立）

先给 .bailian-write-check 做文件预检，再在 373 做真正的目录预检。前者与要写的文件无关，同名目录或失效链接会造成额外失败。没有创建实际探测文件。

**修复建议**　删除第一次文件预检，保留 preflightPublishDirectory、ledger 登记、双语错误及真实文件的冲突检查。与第 27 项同步验证。

**回归验证**　预置同名目录或失效链接，其他合法名称通过，探测项不变。不可写目录仍应在提交前失败。

<a id="r27"></a>

### 27. 目录解析改变输入语义（成立）

片段实测 POSIX 根目录返回空串，/example/missing/../out 在进入逐段检查前已变成 /example/out。前者再传 captureAncestor，空串不再代表根目录。上游若已规范化路径，单改本函数不能恢复原始信息。

**修复建议**　给 walkParts 和目录遍历逻辑增加目录模式，保留根、尾分隔符和合法的点段，处理 .. 前验证当前目录。检查 resolveOutputDir 到预检之间有无提前折叠。

**回归验证**　单测根、相对目录、缺失段和普通文件后接 ..、合法目录后接 ..。Windows 增加盘符根和 UNC 根。根解析与写权限分开断言。

<a id="r28"></a>

### 28. 外层取消监听残留（成立）

1076 在分支前注册，1100、1174 依赖生成器 finally。bytes 路径没有移除，URL 打开失败还没创建生成器。片段共用一个未中止信号，监听计数从 0 到 1 再到 2。影响随同一信号的生命周期累积。

**修复建议**　bytes 尽量不注册。打开失败时在 catch 解绑，成功后返回幂等 dispose，在 publishFileOnce 的 finally 调用，覆盖输出初始化失败及迭代未启动。保留必要的 reader 取消。

**回归验证**　以同一 signal 循环正常字节、打开失败、重试成功和输出初始化失败，每轮 getEventListeners 数回到基线。

<a id="r29"></a>

### 29. 目标变化被当成用法错误（成立）

reverifyPublishTarget:620 先重新解析，473–478 遇目录直接抛 USAGE，未走 621 的 GENERAL。save-artifacts.ts:345 将 USAGE 排在鉴权等失败前。1424 的首次发布解析也要考虑已有 expectedDest。

**修复建议**　保留初次参数检查的 USAGE。对已确认目标重新解析时出现的类型变化转为目标已变、GENERAL、publish，保留 cause。权限或设备错误不能全部伪装成身份变化。

**回归验证**　预检时目标就是目录应退出 2。传输中变成目录应退出 1 且目录不变。叠加 AUTH 检查摘要优先级。

<a id="r30"></a>

### 30. 写入超时可能触发远端重试（成立）

1312–1325 能捕获写回调错误，却只记异常值。787–802 先查本地 errno，再按 URL 来源归类。ETIMEDOUT 属网络码，若由写端产生也可进入 1463 的重试。未在网络文件系统实测。

**修复建议**　保存首个独立错误及 read 或 write 来源，写回调失败就包装为 publish 并保留 code、cause。不要把管道转发给输出流的读错误也标为写失败。只对可重试的 URL 读取错误退避。

**回归验证**　给读端和写端分别注入相同 ETIMEDOUT。前者按策略重试，后者一次请求、无退避，且后续 AbortError 不抢占。

<a id="r31"></a>

### 31. 内部取消的阶段与退出码矛盾（成立）

runtime:757 让 AbortError 上抛。片段中裸 AbortError 经 207–208 得 TIMEOUT，failureStage 只识别 TimeoutError，返回 publish。外层取消已在 293 单独处理。

**修复建议**　保留显式 PublishFileError.stage 和已确认外部中断，来自传输的内部 AbortError 映射 download/TIMEOUT。与第 30 项共享来源信息，避免误分写端取消。

**回归验证**　构造内部请求取消、预算到期、用户中断和写入失败，分别断言 status、stage、code 与 recovery。

## 输出契约与共享解析

<a id="r32"></a>

### 32. 翻译成功文本格式变化（成立）

基线 image/translate.ts:349–361 输出 image_url、saved、可选 message 和 request_id；omni/translate.ts:503–516 对应 translated_file_url、saved、file_type 和 request_id。现版两处直接传 ctx.output，reporter.ts:84 回退通用 YAML。字段可能仍出现，但层级、顺序和可选行不再相同。

**修复建议**　对原有等待且保存成功分支传入 result 适配器，按旧顺序生成 text，JSON 仍传完整对象和 artifacts。失败及仅地址模式不可输出虚假的 saved 行。

**回归验证**　用基线的有无可选字段样例逐行比对 text，JSON 独立断言。是否已有外部脚本受损无法从源码证实。

<a id="r33"></a>

### 33. 音色预览失败文本缺原因（成立）

182–184 失败只输出 voice_id，save-artifacts.ts:355 起摘要只给类别。JSON 中有单项错误，文本使用者看不到具体原因。

**修复建议**　保留 voice_id，追加失败阶段、可展示的错误和恢复指引。需要地址时从明确的业务结果取，诊断中不重复签名串。中断不宣称已保存。

**回归验证**　分别模拟 HTTP 失败和本地写入失败，text 能区分两者，包含下一步且无 saved。JSON 仍是单结果。

<a id="r34"></a>

### 34. 视频序号查找重复全量分组（成立）

taskArtifactIndexForUrl 每次 group 再 find。video/generate.ts:667 对每个 URL 调用，video/download.ts:185 多项分支同样如此。n 条记录、v 个视频耗时 O(n×v)，仅当 v 与 n 同阶才为平方级。

**修复建议**　按第 18 项的分组构造 Map<url,index>，或直接返回带 index 的视频列表。保持原混合序号，避免按过滤后的位置重新编号。

**回归验证**　用多视频带重复项的快照统计收集函数调用次数，每快照一次。与原顺序对照，避免依赖机器耗时。

<a id="r35"></a>

### 35. 预览跳过前缀检查（部分成立）

非 auto 路径 dryRun 跳过 planDelivery，而 safeOutPrefix 在 image/deliver-shared.ts:88。236 的通用选项校验仍存在。差异可确认，帮助只承诺不上传和保留路径，未明确预览覆盖全部命名检查。

**修复建议**　建议等待模式预览与执行共用纯前缀校验，真正执行才访问文件系统。保留异步忽略保存标志的约定。auto 走 254 的另一入口，单独核对适用性。

**回归验证**　含路径分隔符的前缀两种模式同报用法错误。合法预览无上传、无创建目录，异步按原契约运行。

<a id="r36"></a>

### 36. 共享解析依赖视频配置（成立）

shared/task-artifacts 从 video/model-defaults 导入 orderedVideoFields，后者还独立 Set 去重。依赖方向与重复实现属实，没有证据说明已造成循环加载。

**修复建议**　将有序来源、分组、格式和视频视图放到无模型配置依赖的共享模块。模型层只处理模型选择和限制。与第 5、18、34 项一次重构。

**回归验证**　共享解析测试覆盖 output_video_url 优先、两字段同址、混合来源和失败译文。专项与通用入口对同一 URL 使用相同序号。

<a id="r37"></a>

### 37. 用法摘要误报路径冲突（成立）

task/download.ts:442–456 的越界项为 USAGE，摘要对全部 USAGE 固定返回目标路径冲突。单项错误本身已有正确原因。

**修复建议**　错误带上稳定的原因标识，仅明确冲突时使用冲突文案。其余使用通用参数错误或安全的单项消息，退出码保持 2。

**回归验证**　越界提示索引范围，不出现路径冲突。真实目标冲突仍有对应提示，混合失败保持退出优先级。

## 测试有效性和平台差异

<a id="r38"></a>

### 38. 覆盖竞态测试可能假通过（成立）

223–226 的 task download 传 --out 和 --force，345–357 返回去重后仍有视频、图片、译文三组。task/download.ts:214 可提前失败，398–402 只检查替换、内容和非零退出，未证明走到身份复核。

**修复建议**　给该行单独的单产物快照，在预检后改变测试目标，断言单项 stage=publish、目标变化原因和退出 1。把多产物拒绝另立用例。

**回归验证**　不改变目标时相同输入应成功。改变后保留替换内容，且明确排除 USAGE 退出 2，防止无关失败也通过。

<a id="r39"></a>

### 39. 上传取消断言证据不足（成立）

request 与 response 的 close 均设同一布尔值。请求正文读取结束不能证明仍在等待的响应已被取消。首请求固定等 50 ms 也不能保证第二请求已经就绪。

**修复建议**　第二请求进入后才释放第一个失败响应，给等待加硬期限。仅在第二个 response.close 且未 writableFinished 时记录提前关闭，另在传输替身断言 signal，区分正常结束和进程退出。

**回归验证**　正常读完请求但不结束响应时不能通过。真实取消应在期限内结束，保留 upload denied，测试清理所有计时器和连接。

<a id="r40"></a>

### 40. 退避取消用例未同步到退避（成立）

959 禁用 mock，975 用微任务取消，982 只要求请求数小于 3。首次失败还没进入 1467 的 sleep 就可能结束，两次请求也能通过。

**修复建议**　启用 29–41 的 sleepMock，进入时通知测试并等待 signal。确认首次退避开始后取消，推进计时器或等待完成再核对次数。

**回归验证**　一次 fetch、一次 sleep、返回 INTERRUPTED、无第二次请求。保留不取消时重试成功的对照。

<a id="r41"></a>

### 41. 权限模拟写失败不可移植（成立）

makeOutputDirReadOnly 配合 chmod 依赖实际执行账户与平台权限语义。高权限或部分文件系统仍可写。这里是测试稳定性风险，未在这些平台运行。

**修复建议**　在识别请求成功后让发布替身抛带 publish 阶段的 EIO 或 ENOSPC，保留真实预检。底层写盘细节交由 runtime 故障注入测试。

**回归验证**　只请求一次，退出 1，无成功提示、无目标文件，保留具体错误。恢复 mock，避免影响后续样例。

<a id="r42"></a>

### 42. 描述符测试容许一次泄漏（成立）

1756 依赖 /dev/fd，1772 允许 before+1，恰可放过唯一的泄漏。125–139 已有 tempDescriptors，但当前在实际 close 成功前就删除记录。

**修复建议**　在真实同步关闭成功或异步回调成功后移除跟踪项。确认确实打开过、关闭完成且集合为空。与第 2 项协调，持续无法确认身份时不要强制断言删除一切残留。

**回归验证**　分别在第一次和第二次 fstat 失败，核验各自打开数与关闭集合。去掉一次关闭应使对应测试失败。

<a id="r43"></a>

### 43. 路径断言固定使用正斜杠（成立）

语音测试匹配 stream-dir/tts_…，另一个位置在 e2e/task.e2e.test.ts:993–994，直接 includes /videos/ 和 /images/。Windows 原生分隔符不满足这些表达式。

**修复建议**　语音分别比较 dirname(saved) 与 outDir、basename(saved) 与文件名正则。混合任务将 basename(dirname(path)) 与预期目录比较，并核实格式对应，勿匹配任意上层目录。

**回归验证**　在 Windows 和 POSIX 运行；纯函数可用 path.win32 与 path.posix 两组样本。错误父目录和错误扩展名都应失败。

## 审查方法与证据边界

通过 GitHub 只读取得 PR 元数据、差异和固定版本的源码与测试。第 32 项另对照基线的 [image/translate.ts:349](https://github.com/modelstudioai/cli/blob/809fb0fd9d3e4849ec08363607eff80f5291fc45/packages/commands/src/commands/image/translate.ts#L349) 和 [omni/translate.ts:503](https://github.com/modelstudioai/cli/blob/809fb0fd9d3e4849ec08363607eff80f5291fc45/packages/commands/src/commands/omni/translate.ts#L503)。文本渲染见 [output/reporter.ts:84](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/runtime/src/output/reporter.ts#L84) 和 [output/text.ts:3](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/core/src/output/text.ts#L3)。第 43 项的另一处断言见 [e2e/task.e2e.test.ts:993](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/commands/tests/e2e/task.e2e.test.ts#L993)。

在本机 Node.js v22.22.3 使用 `--experimental-strip-types --input-type=module-typescript` 从标准输入执行所选函数片段。沿用原函数分支，替代项目外部依赖、错误类、网络和汇报器。以下是实际观测，其余逐项的“回归验证”均为建议测试。

| 涉及条目 | 片段与观测 | 结论边界 |
|---|---|---|
| 4 | 抽取 560–562，成功响应和缺 output 的兑现响应一起传入，抛 TypeError，数组仍为空 | 未模拟真实计费与调度 |
| 5、18、20、24 | 调用视频提取、公开列表、失败分组和文件名裁剪；混合列表含非视频，同一地址代表格式不同，长前缀的两个文件名相等 | 未发出下载请求或覆盖文件 |
| 6、8、9 | 使用 [client/stream.ts:75](https://github.com/modelstudioai/cli/blob/395a6d0ba74c27b1778d09bada077d98f2aa8b84/packages/core/src/client/stream.ts#L75) 与 TTS 两个生成器，解码替身用 Buffer。观测到错误帧后仍正常结束、DONE 后等待、锁定时取消被拒；手动关闭流后解锁 | 未跑真实写盘失败或测量连接占用时长 |
| 12–14、31 | 用替身错误类和已中断信号调用分类函数，独立 AUTH 与磁盘错误均被判为中断，正文重置为 GENERAL，内部 AbortError 为 TIMEOUT 加 publish | 未复现系统级信号调度 |
| 25、27、28 | 截取地址汇报结果，执行 POSIX 路径解析，按字节成功、URL 打开失败的顺序统计同一信号监听数 | 使用内存输入，无真实文件系统变动 |

没有运行 CLI 全量、单测或 e2e 套件，没有调用真实模型、MCP 服务、Windows 或网络文件系统。没有进行对抗性文件系统实验。不能据此断言发生过实际误删、越界写入、凭据外泄或生产事故。

<a id="followup"></a>

## 修复后复审 · c4a4caf5

- 2026-12-25，PR 仍为 Open。对比 [395a6d0b → c4a4caf5](https://github.com/modelstudioai/cli/compare/395a6d0ba74c27b1778d09bada077d98f2aa8b84...c4a4caf59059d2922fd812d57623adbab058f4fb)，新增 1 个提交，37 个文件。最新 head 为 `c4a4caf59059d2922fd812d57623adbab058f4fb`，目标 main 仍为 `809fb0fd9d3e4849ec08363607eff80f5291fc45`。
- **建议暂缓合入。** 原 43 项中 34 项的原触发条件已处理，9 项部分解决。另找到 4 个可在代码片段中复现的回归和 1 个取决于服务帧格式的新风险。回归与原项有交集，不累加计数。“通过”只评价旧问题，不能据此推断整个功能通过测试。
- 建议先修 **R1、R3、S1**，再修目录兼容性 R2、R4。第 1 项需结合目录信任边界验收。若要求抵御不可信共享目录中的并发替换，当前仍不能关闭该项。R5 先用真实协议样本核对。

| 编号 | 建议级别 | 现象 | 关联旧项 | 核验 |
|---|---|---|---|---|
| R1 | P1 | 正文读错被算作写错，失去重试和正确退出码 | 30、31 | 新旧管道对照及模拟 Response |
| R2 | P2 | 缺失路径包含两个同名目录时，正常创建被判为目标变化 | 3 | 模拟目录身份 |
| R3 | P1 | 长前缀强制多图可能预留同一路径 | 20、21、24 | 实际路径分配函数 |
| R4 | P2 | 常用的 --out-dir . 预检失败 | 27 | 新旧目录解析对照 |
| R5 | P2 待核实 | 成功码附说明文字的无音频终帧被当成错误 | 8 | 合成 SSE 帧，未证明服务会发送 |
| S1 | P1 | stdout 回调先报错时缺少后续 error 监听 | 10 | Node Writable 子进程异常退出 |
| S2–S4 | P2 / P3 | 无后缀视频判定、预览恢复提示、上传测试等待边界 | 5、33、39 | 解析片段及静态检查 |

### R1 · 网络读取错误经 pipeline 转发，覆盖了原始来源

[utils/download.ts:1425](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L1425) 的 stopSource 无条件设置 writeFailed。它既处理 _write 和 _writev 回调，也在 1447 监听输出流的 error。Node pipeline 会在来源抛错时销毁输出流并把同一错误转发给它。1462 虽已记下原始错误，1473 仍把后来的布尔值交给 [utils/download.ts:849](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L849)。因此即使首先失败的是 reader.read，最后也可能生成 GENERAL/publish。[utils/download.ts:1127](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L1127) 只允许 NETWORK 重试。

| 条件 | 上一版 | 当前版 |
|---|---|---|
| fetch 直接拒绝，ECONNRESET | 旧逻辑走网络分类 | NETWORK/download，可重试 |
| 已写出首块，来源再抛 ECONNRESET 或带 ETIMEDOUT 的 terminated | NETWORK/download | GENERAL/publish，不可重试 |
| 已写出首块，来源再抛裸 AbortError | 上抛给保存层 | GENERAL/publish，保存层新增的 AbortError 判断收不到原异常 |

**修复与验收**　将第一个独立异常和来源一起记录。读取异常在来源迭代器 catch 标记，写入错误在写回调标记，输出流 error 负责停止上游且不覆盖已有来源。保留显式 PublishFileError 及外部取消优先级。[tests/download-publish.test.ts:2005](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/tests/download-publish.test.ts#L2005) 的读取用例直接拒绝 fetch，根本没进入正文管道。新增 200 响应先入队一块再让 controller.error，第二次成功，断言恰好两次请求、文件仅含第二次内容。再测正文内部 AbortError 为 TIMEOUT/download，写端 ETIMEDOUT 只请求一次。

### R2 · 用目录段名称查找身份导致重复段误判

[utils/download.ts:390](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L390) 和 413 都按 segment 第一次匹配。若既有目录下 a/a 两层原先都缺失，创建后两个条目名字相同、ino 不同，421 的首次自检就用外层身份比较内层。模拟中 a/a 抛 changed，b/c 通过。上一版未按段名比对。[utils/output-dir.ts:26](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/core/src/utils/output-dir.ts#L26) 会先创建部分调用方的目录，因此不能推断每条 CLI 命令都触发。直接调用 publishFile 或预检后才创建多级父目录时可达。

**修复与验收**　按从既有祖先起算的完整相对路径记录身份，或者在固定链上按深度对应。共享 ledger 更新时保留此前记录。测试两层同名均缺失、仅最后一层缺失、首次成功和第二次尝试，另检查真实身份变化仍失败。

### R3 · 强制多图裁剪掉序号后没有避让

[image/deliver-shared.ts:147](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/image/deliver-shared.ts#L147) 先拼 _001.png、_002.png，强制路径改为逐个调用 [shared/delivery.ts:190](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/delivery.ts#L190)。用 180 个 ASCII 字符作前缀时，两个文件均变成同一段 176 字符加 .png。相同输入的普通模式第二个文件有 _1 后缀。旧强制模式保留两个不同的原名。[shared/delivery.ts:336](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/delivery.ts#L336) 逐个预检，没有检查这一批路径是否唯一。确认的是重复预留，实际可能导致交付冲突或两个结果竞争同一目标，未实测覆盖用户文件。

**修复与验收**　为序号、扩展名和必要的冲突后缀预留字节，只裁剪前缀。普通与强制共用同一确定名生成器，强制预检前验证批内唯一性，存在歧义就在计费前失败。[task/download.ts:248](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/task/download.ts#L248) 的长任务 ID 同样要给原 index 留空间。分别测 180 字节英文、多字节中文、两张图、已存在文件和空目录。单独补取 index 1 与全量的基础文件名应相同。

### R4 · 目录参数错误沿用了文件名规则

[utils/download.ts:639](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L639) 对末尾点段抛 USAGE。显式 flagDir 经 [utils/output-dir.ts:23](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/core/src/utils/output-dir.ts#L23) 原样返回，再由 [shared/delivery.ts:364](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/delivery.ts#L364) 交给预检。实测旧版将 `.`、`./` 解析为工作目录，`out/.` 解析为 out；新版三者全部拒绝。根目录已由空串修正为 /。

**修复与验收**　目录遍历允许末尾点段，保留文件目标不能以点段结束的规则。继续检查真实目录类型及父目录段，避免改回提前规范化整个路径。补一个 --out-dir . 的命令级成功测试，并验证普通文件后接 /. 仍拒绝。

### R5 · 成功码和普通 message 的优先级需要明确

[shared/model-stream.ts:40](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/model-stream.ts#L40) 识别 200 等成功码，但 [speech/synthesize.ts:1112](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/synthesize.ts#L1112) 对没有音频数据或地址且 message 非空的帧再次判错。首帧给有效音频，末帧给 `{"code":200,"message":"OK","output":{"finish_reason":"stop"}}`，当前抛出消息为 OK 的异常，去掉 message 则正常结束。旧版只看 stop，已有测试 [output/speech-synthesize-output.test.ts:222](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/tests/output/speech-synthesize-output.test.ts#L222) 在成功帧内附带音频，未覆盖这种组合。

**修复与验收**　先确认协议是否允许独立的成功终帧。显式 error、嵌套失败和失败码继续优先。合法成功码加正常 stop 应进入完整性检查。缺少明确状态的纯消息帧单独按协议处理。保留已收到音频和空音频两组对照。

### S1 · 异步 EPIPE 仍可能导致未处理事件

[speech/synthesize.ts:1165](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/synthesize.ts#L1165) 的写回调收到错误后调用 fail，1144 立即移除 error 监听。Node Writable 可以先执行回调再发 error。[output/speech-synthesize-output.test.ts:309](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/tests/output/speech-synthesize-output.test.ts#L309) 的替身反过来先 emit 再调用回调，因此该测试通过也不能证明真实管道安全。

**复现与修复**　将 writeStdoutBytes 的输出目标换为 Node Writable，_write 用 setImmediate 调用带 EPIPE 的回调，不手工 emit。隔离进程出现 Unhandled 'error' event，退出 1。此实验未装上层全局监听。建议按整段写入管理 error、close 和未完成回调，在回调失败或中断后保留监听直到对应错误或关闭结算，统一处理一次并停止上游。不要关闭共享 stdout。补真实 Writable 子进程测试，断言无未捕获堆栈且能返回受控错误。

### S2–S4 · 仍需补齐的分支

- **S2（P2）**　[shared/task-artifacts.ts:55](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/task-artifacts.ts#L55) 对无法解析后缀的 results 地址返回 true。片段中 image_url 和 results 第一项同为无后缀 cover，另一项为 a.mp4，视频列表仍包含两项。优先使用明确来源排除已知封面和译文，保留专用视频字段的无后缀支持。对未知通用地址按媒体元数据或响应类型确认，避免一律接收或全部丢弃。
- **S3（P2）**　[voice/preview.ts:193](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/voice/preview.ts#L193) 只输出已有 hint。[shared/save-artifacts.ts:134](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/save-artifacts.ts#L134) 的默认 URL 恢复仅有 kind，HTTP 失败也可没有 hint。建议用 recovery.kind 生成不含签名地址的下一步，例如提示从 JSON 结果取地址后执行 task download --url。测试应断言原因、恢复动作及没有 saved，现有 [e2e/delivery-review.e2e.test.ts:1643](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/tests/e2e/delivery-review.e2e.test.ts#L1643) 只验证了部分字段。
- **S4（P3）**　[e2e/delivery-review.e2e.test.ts:661](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/tests/e2e/delivery-review.e2e.test.ts#L661) 等待第二个上传进入后才释放第一个失败，697 的两秒期限在 run 完成后才生效。若第二请求未发出，前面的等待不受这两秒保护。应对 secondReady 和命令完成分别设限，超时清理未完成响应，保留 response.close 且未 writableFinished 的判断。

### 43 项逐条复核

编号链接回上次复审，对应源码链接固定在新提交。部分解决项为 1、5、10、21、24、30、31、33、39。

| 原编号 | 判定 | 当前源码 | 证据与保留条件 |
|---|---|---|---|
| [1](#r1) | 部分 | [utils/download.ts:917](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L917) | 临时目录首次检查已拒绝非目录和链接，1363 打开前复核。仍按路径操作，未提供句柄级保证。若仅支持可信父目录，需明确边界。 |
| [2](#r2) | 通过 | [utils/download.ts:1379](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L1379) | 两次 fstat 都失败时关闭描述符，不再按路径认领。测试明确允许留下无法确认归属的临时项。 |
| [3](#r3) | 通过 | [utils/download.ts:390](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L390) | 对常规新目录记录并复核 dev/ino，重试复用 ancestor。重复段名引起的新误拒见 R2。 |
| [4](#r4) | 通过 | [shared/dashscope-task.ts:49](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/dashscope-task.ts#L49) | 提交兑现前已检查 ID。仍返回整个响应并重复取值，但缺 output 不再进入成功集合。图片生成和编辑的三种模式见 image-output.test.ts:853。 |
| [5](#r5) | 部分 | [shared/task-artifacts.ts:55](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/task-artifacts.ts#L55) | 已剔除 jpg、pdf 等有明确后缀的非视频。无后缀的通用结果仍无条件通过，含明确与 image_url 同址的封面，见 S2。 |
| [6](#r6) | 通过 | [speech/synthesize.ts:1395](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/synthesize.ts#L1395) | 独立请求控制器跟随预算，交付失败时主动中止。锁定读取加写失败的片段验证见下文。 |
| [7](#r7) | 通过 | [speech/synthesize.ts:1336](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/synthesize.ts#L1336) | stop 回调只填业务结果和恢复信息，原过程 info 已删除。必要的失败恢复提示仍可能带 URL。 |
| [8](#r8) | 通过 | [speech/synthesize.ts:1227](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/synthesize.ts#L1227) | error 事件、嵌套错误和失败码先于音频及 stop 处理，保留服务端元数据。新增消息判断过宽见 R5。 |
| [9](#r9) | 通过 | [speech/synthesize.ts:1237](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/synthesize.ts#L1237) | 无 stop 的 DONE 立即报未完成，不再等待连接关闭。正常 stop 仍直接返回。 |
| [10](#r10) | 部分 | [speech/synthesize.ts:1165](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/synthesize.ts#L1165) | 已等待回调和 drain，但回调失败会过早拆除错误监听，真实 Writable 仍可能异常退出，见 S1。 |
| [11](#r11) | 通过 | [client/mcp-sdk.ts:450](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/core/src/client/mcp-sdk.ts#L450) | 信号经 aigc-mcp、Client、fallback 到达 fetch 和握手竞争，取消后关闭 transport 并清理计时器。未实测远端连接。 |
| [12](#r12) | 通过 | [shared/dashscope-task.ts:120](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/dashscope-task.ts#L120) | 独立 AUTH、QUOTA 不再仅因信号已中断而被重写。仍将同一时刻的裸 TimeoutError 当中断，建议单测并区分来源。 |
| [13](#r13) | 通过 | [omni/chat.ts:188](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/omni/chat.ts#L188) | 复用传输分类并回填原 API 信息。带 ECONNRESET 的 terminated 可归 NETWORK。此处直接调用分类器，不经过 R1 的文件管道。 |
| [14](#r14) | 通过 | [omni/chat.ts:225](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/omni/chat.ts#L225) | 独立磁盘错误不再因 signal.aborted 自动归为取消。Ctrl-C 仍优先退出，保存错误放入 cause，未保证终端会展示 cause。 |
| [15](#r15) | 通过 | [omni/translate.ts:479](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/omni/translate.ts#L479) | 业务失败标记可经 cause 链识别，恢复为 none。终态仍可提示查看任务，不再以补下载作为恢复动作。 |
| [16](#r16) | 通过 | [task/download.ts:532](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/task/download.ts#L532) | 等待和补取共用 taskApiCode、taskRequestId、taskOutputMessage，支持业务 ID 和小写码。 |
| [17](#r17) | 通过 | [shared/translation.ts:50](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/translation.ts#L50) | 三张映射表均使用自有属性判断并检查字符串类型。 |
| [18](#r18) | 通过 | [shared/task-artifacts.ts:151](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/task-artifacts.ts#L151) | 查询与下载共用业务失败判定及代表项规则，首现序号不变。失败译文独占组仍占用原序号。 |
| [19](#r19) | 通过 | [task/download.ts:265](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/task/download.ts#L265) | 独立缓存默认目录错误并生成单项失败。建议补一个图片目录失败、视频成功的双目录用例，现有 e2e:1218 仅一个视频。 |
| [20](#r20) | 通过 | [task/download.ts:259](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/task/download.ts#L259) | 默认分目录分配共享 taken，可避让批内同名。唯一性与原序号可读性是两件事，后者见第 21 项。 |
| [21](#r21) | 部分 | [task/download.ts:251](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/task/download.ts#L251) | originalCount 已修复常规 --index 和筛选后的命名。极长 ID 仍会挤掉序号，单独补取时没有批内避让，见 R3。 |
| [22](#r22) | 通过 | [video/generate.ts:373](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/video/generate.ts#L373) | auto 模式使用专属提示，明确不能通用查询，已有地址时走 --url。REST 保留原提示。 |
| [23](#r23) | 通过 | [speech/generate.ts:615](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/generate.ts#L615) | 缺地址、保存失败和中断项补入生成请求 ID，delivery.ts:398 重映射时保留已有标识。 |
| [24](#r24) | 部分 | [image/deliver-shared.ts:156](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/image/deliver-shared.ts#L156) | 单图及语音基础名已统一，长前缀多图的强制路径没有批内去重，见 R3。 |
| [25](#r25) | 通过 | [shared/delivery.ts:779](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/delivery.ts#L779) | 仅地址与落盘入口均检查非空字符串。该检查不验证 URL 可达性或响应媒体类型。 |
| [26](#r26) | 通过 | [shared/delivery.ts:368](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/delivery.ts#L368) | 已删除固定探测文件，直接登记目录预检结果。 |
| [27](#r27) | 通过 | [utils/download.ts:628](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L628) | 根目录和原始父目录段的解析已修正。目录模式新增了末尾点段误拒，见 R4。核心目录工具可能在预检前创建目录。 |
| [28](#r28) | 通过 | [utils/download.ts:1174](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L1174) | bytes 不再绑定，打开失败主动释放，已返回的来源由外层 finally 兜底。测试覆盖监听数回到基线。 |
| [29](#r29) | 通过 | [utils/download.ts:667](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L667) | 已有目标身份时首次解析和传输末次复核均转换目标类型变化。首次无预检时仍会报用法错误。 |
| [30](#r30) | 部分 | [utils/download.ts:1425](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/src/utils/download.ts#L1425) | 写回调 ETIMEDOUT 已按发布失败处理，但输出流收到的转发错误也被认作写入失败，见 R1。 |
| [31](#r31) | 部分 | [shared/save-artifacts.ts:222](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/save-artifacts.ts#L222) | 裸 AbortError 到达保存层时会归 download。正文阶段可能更早被包装成 GENERAL/publish，见 R1。 |
| [32](#r32) | 通过 | [image/translate.ts:501](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/image/translate.ts#L501) | 图片与多模态翻译分别恢复原成功文本字段顺序。另一处见 omni/translate.ts:599，失败不输出 saved。 |
| [33](#r33) | 部分 | [voice/preview.ts:189](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/speech/voice/preview.ts#L189) | 失败文本已有阶段和原因。仅拼接可选 hint，默认 URL 恢复对象没有 hint，普通 HTTP 失败仍缺下一步，见 S3。 |
| [34](#r34) | 通过 | [shared/task-artifacts.ts:163](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/task-artifacts.ts#L163) | 视频生成、下载、编辑、参考和专项入口改用每快照一张索引表。单 URL 兼容函数仍会建表，不应放回循环。 |
| [35](#r35) | 通过 | [image/edit.ts:271](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/image/edit.ts#L271) | 图片编辑和生成的普通预览及 auto 预览均调用纯校验。异步忽略保存标志的约定保持不变。 |
| [36](#r36) | 通过 | [video/specialized-shared.ts:284](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/video/specialized-shared.ts#L284) | 视频提取与字段顺序移入共享模块，专项入口复用，消除反向依赖和重复去重。 |
| [37](#r37) | 通过 | [shared/save-artifacts.ts:367](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/src/commands/shared/save-artifacts.ts#L367) | USAGE 摘要优先使用单项实际消息，越界不再固定显示路径冲突。 |
| [38](#r38) | 通过 | [e2e/delivery-review.e2e.test.ts:351](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/tests/e2e/delivery-review.e2e.test.ts#L351) | 通用任务返回单视频，检查退出 1、目标变化消息和原内容，并增加未替换时的成功对照。 |
| [39](#r39) | 部分 | [e2e/delivery-review.e2e.test.ts:661](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/tests/e2e/delivery-review.e2e.test.ts#L661) | 改为检查未完成响应关闭，但两秒期限从 run 返回后才开始，第二请求未出现时仍依赖外层超时，见 S4。 |
| [40](#r40) | 通过 | [tests/download-publish.test.ts:1008](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/tests/download-publish.test.ts#L1008) | 等待 mock 退避开始后才中断，断言一次 fetch。 |
| [41](#r41) | 通过 | [output/speech-recognize-output.test.ts:14](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/tests/output/speech-recognize-output.test.ts#L14) | 用受控的发布层 ENOSPC 替代 chmod，不再依赖执行账户。 |
| [42](#r42) | 通过 | [tests/download-publish.test.ts:1856](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/runtime/tests/download-publish.test.ts#L1856) | 不再枚举 /dev/fd，要求确实打开过且跟踪集合清零。另测首次 fstat 失败后恢复。 |
| [43](#r43) | 通过 | [output/speech-synthesize-output.test.ts:998](https://github.com/modelstudioai/cli/blob/c4a4caf59059d2922fd812d57623adbab058f4fb/packages/commands/tests/output/speech-synthesize-output.test.ts#L998) | 语音按 dirname、basename 验证，混合目录同样修改，见 task.e2e.test.ts:997–1005。未在 Windows 真机执行。 |

### 本轮验证边界

- 通过 GitHub 读取增量提交、37 份文件差异和新版本文件，另读基线片段与核心目录工具。收尾再次读取 PR，head 未变化。第三方仓库没有写入、评论或 CI 操作。
- 以 Node.js v22.22.3 的 TypeScript 标准输入模式执行提取的函数。管道实验用真实 pipeline、写往 /dev/null 的 WriteStream 和内存 Response，替代 HTTP、错误基类及外层资源管理。另用旧版与新版的捕获和分类分支对照。没有实际向服务发请求或写入业务文件。
- SSE 片段验证嵌套失败保留 API 码和请求 ID、DONE 不等 EOF、成功码正常结束以及 R5。另用悬挂的读取和异步 ENOSPC 模拟文件交付，观察到错误仍为 publish，按命令失败路径中止独立控制器后 reader 解锁。未测真实连接释放时延。
- 未运行完整 CLI 构建、类型检查、项目测试套件、真实 MCP、Windows 或 Bun。表中未列实测的判断来自源码和测试差异。历史章节保留原样，当前合入判断以本节为准。

<a id="followup-b811e0"></a>

## 再次复审 · b811e0ae

- 日期 2026-12-25。PR #442 仍为 Open，head 为 `b811e0aea446cbec2c047a6f07ecc1075f82465c`，基线为 `809fb0fd9d3e4849ec08363607eff80f5291fc45`。相对上次 `c4a4caf5` 新增 1 个提交，涉及 13 个文件。
- **建议再修两个明确问题后合入。** 混合任务可能漏掉无后缀视频。原始音频写入被取消、写回调不返回时，stdout 监听器会残留。上轮 R5 仍需服务协议确认。
- 本节更新上一轮 R1–R5、S1–S4。此前 43 项的逐条判断保留。

| 上轮编号 | 判定 | 依据 |
|---|---|---|
| R1 正文读错归类 | 已修复 | [utils/download.ts:1431](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/runtime/src/utils/download.ts#L1431) 分开记录写回调错误和转发的输出流错误，新增正文重置与 AbortError 测试。 |
| R2 同名目录误判 | 已修复 | [utils/download.ts:408](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/runtime/src/utils/download.ts#L408) 按深度比对目录，新增两层同名及身份替换测试。 |
| R3 长前缀重复路径 | 已修复 | [shared/delivery.ts:225](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/delivery.ts#L225) 保留序号和扩展名，[shared/delivery.ts:363](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/delivery.ts#L363) 拒绝批内重复。新增强制覆盖两张图的测试。 |
| R4 `--out-dir .` | 已修复 | [utils/download.ts:641](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/runtime/src/utils/download.ts#L641) 允许目录末尾点段，新增命令级测试。 |
| R5 成功终帧含 message | 未解决，待确认协议 | [speech/synthesize.ts:1112](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/speech/synthesize.ts#L1112) 未变化。成功码、OK 消息、stop 且无音频字段的帧仍会被判失败。 |
| S1 回调先于 error | 主要路径已修复 | [speech/synthesize.ts:1175](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/speech/synthesize.ts#L1175) 保留 error/close 监听，新增真实 Writable 子进程测试。取消分支另有 N2。 |
| S2 无后缀结果筛选 | 部分解决 | 已排除与已知封面同址的结果，但不同地址的无后缀视频也可能被排除，见 N1。 |
| S3 预览恢复文本 | 已修复 | [voice/preview.ts:28](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/speech/voice/preview.ts#L28) 按恢复类型补行动提示，测试检查失败原因和签名地址。 |
| S4 上传测试等待 | 已修复 | 第二请求出现和命令完成分别设置等待上限，失败时销毁未完成响应。 |

### N1 · 混合任务漏掉无后缀视频（P2）

[shared/task-artifacts.ts:54](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/task-artifacts.ts#L54) 收集所有已知非视频地址。对于 results 中另一个无后缀地址，[shared/task-artifacts.ts:85](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/task-artifacts.ts#L85) 只有在这个集合为空时才将它算作视频。例如 `image_url=https://x/cover.jpg`，`results=[{url:"https://x/video?id=1"}]`，没有顶层 video_url 时，视频列表为空。这条视频地址与封面不同，仍被排除。代码片段已复现，实际服务是否返回这种组合尚未验证。

**修复建议**　按地址排除已知非视频来源。对其余无后缀地址，利用结果的媒体类型、响应 Content-Type 或具体模型的接口约定判断。新增封面与无后缀视频并存的测试，断言视频得到交付且保留原始序号。

### N2 · 写入取消后监听器残留（P2）

[speech/synthesize.ts:1163](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/speech/synthesize.ts#L1163) 在 abort 时拒绝 Promise，只移除 drain 监听。error、close 和 signal 的监听要等写回调、error 或 close 才释放。可控 Writable 的写回调一直不返回时，取消后仍有一个 error 和一个 close 监听。共享 stdout 上重复执行可能累积监听。真实终端出现该条件的频率未测。

**修复建议**　让取消路径有明确的监听释放时点，同时处理回调后到达的 error，保留现有 EPIPE 用例。新增无回调 Writable 的重复取消测试，每次结束后监听数应回到基线。

### 其他核对与验证范围

长任务 ID 的后缀由 [task/download.ts:250](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/task/download.ts#L250) 保留。[shared/delivery.ts:272](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/delivery.ts#L272) 给自动命名冲突后缀预留字节。目录安全仍依赖路径复核，原第 1 项关于不可信共享父目录的边界未改变。

本次通过 GitHub 只读检查 13 个变更文件的差异、关键源码和测试，并用 Node.js 片段验证 N1 与 N2。没有运行第三方项目的完整测试、真实模型或 MCP 请求。工作区另有 `pr-411-doctor-review.md` 的未提交修改，本次未改动该文件。
