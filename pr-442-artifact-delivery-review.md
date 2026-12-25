# PR #442 · 产物交付与任务恢复复审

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
