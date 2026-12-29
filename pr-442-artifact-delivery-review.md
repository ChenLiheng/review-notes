# PR #442 · 产物交付复审

- 日期：2026-12-29（上海时间）
- 对象：[modelstudioai/cli #442](https://github.com/modelstudioai/cli/pull/442)
- 审查版本：`chore/download@22a7b87bb833c9e117e5a418737b750ce9403194`
- 对照基线：`main@69184230016bc877f1d9f8cfd428adda5232a0e4`
- 上次审查版本：`b811e0aea446cbec2c047a6f07ecc1075f82465c`
- PR 状态：仍为 open；本次是 **main 合入 PR 分支**后的复审，PR 尚未合入 main。

## 结论

上次确认的 5 项中，任务 ID 漏报、视频显式格式、无后缀视频误排及平方级扫描已修复。stdout 取消后的监听器数量已收敛，但共享保护器还保留无界的待完成记录。另发现视频格式修复在无后缀 `results[]` 地址上没有贯穿通用补下载。当前建议修复下表 **2 项**。暂未发现这次合并 main 时丢失命令注册、依赖配置或上述修复的证据。两项需要协议或信任边界确认的事项不计入已确认问题。

| 编号 | 级别 | 待修复问题 | 位置 | 建议 |
| --- | --- | --- | --- | --- |
| [1](#issue-1) | P2 | 无后缀视频在专用与通用下载之间仍有格式和目录分歧 | [task-artifacts.ts:138](https://github.com/modelstudioai/cli/blob/22a7b87bb833c9e117e5a418737b750ce9403194/packages/commands/src/commands/shared/task-artifacts.ts#L138) | 在共享分组阶段复用视频分类结果 |
| [2](#issue-2) | P3 | stdout 取消保护器在无写回调时保留待完成记录，多个延迟错误也可能失去保护 | [flush.ts:168](https://github.com/modelstudioai/cli/blob/22a7b87bb833c9e117e5a418737b750ce9403194/packages/runtime/src/output/flush.ts#L168) | 改为常量空间的进程级错误保护与明确的关闭时机 |

<a id="issue-1"></a>

## 1. 无后缀视频的通用补下载仍被归入译文目录

**现象与证据。** 对同一个成功任务，`image_url` 为 `https://x/cover.jpg`，`results[]` 另有 `https://x/video?id=1`。修复后的 `taskVideoUrls` 正确把后一地址列为视频，`video download` 将它报告为 `mp4`。但 `collectTaskArtifactUrls` 对 `results[]` 只从 URL 扩展名取格式，无后缀时留下 `undefined`；`task download --task-id` 用 `bin` 命名，并由 `inferSubDir(undefined)` 放进 `translations`。本机直接调用当前解析器得到视频列表包含该地址，同时分组项 `format` 缺失、视频格式函数返回 `mp4`。[task-artifacts.ts:79-103](https://github.com/modelstudioai/cli/blob/22a7b87bb833c9e117e5a418737b750ce9403194/packages/commands/src/commands/shared/task-artifacts.ts#L79)、[task-artifacts.ts:138-140](https://github.com/modelstudioai/cli/blob/22a7b87bb833c9e117e5a418737b750ce9403194/packages/commands/src/commands/shared/task-artifacts.ts#L138)、[task/download.ts:261-295](https://github.com/modelstudioai/cli/blob/22a7b87bb833c9e117e5a418737b750ce9403194/packages/commands/src/commands/task/download.ts#L261)。

**影响边界。** 需要服务端将视频仅放在无后缀的 `results[]` 中，且没有同 URL 的顶层专用视频字段。上轮已覆盖过与独立封面共存的无后缀视频，因此这属于此前“格式一致性”问题的遗漏分支。真实服务是否返回这种形状仍需样本确认。`--out` 显式路径不受默认目录影响，但结构化格式仍不一致。

**修复建议。** 在共享任务解析的一次分组中确定每个 URL 的媒体类型及格式。对无后缀 `results[]`，若当前 `taskVideoUrls(output)` 已将该 URL 判断为视频，给该分组设 `mp4` 默认格式；明确来自图片或译文字段的同 URL 必须优先保留其来源格式。`task get`、`task download`、`video download` 共用该分组信息。不要只在 `task download` 改目录函数，否则文件名和 `artifacts[].format` 仍会分歧。

可在现有 `groupTaskArtifactUrls` 的代表项选择后做如下收敛，实际实现应让视频集合在整个快照只建立一次：

```ts
const videoUrls = new Set(taskVideoUrls(output));
// 在 groups.map(...) 内，选择现有 representative 后：
const artifact =
  representative.format === undefined && videoUrls.has(representative.url)
    ? { ...representative, format: "mp4" }
    : representative;
return { index, artifact, failedTranslationOnly };
```

若响应对象提供可信的媒体类型或格式字段，应优先使用该字段。当前代码把未知的无后缀 `results[]` 当作视频，本建议先保持这条现有规则的一致性，不扩大判定范围。

**回归验证。** 同一快照含独立封面和无后缀视频，分别执行 `task get`、`task download --task-id`、`task download --index` 与 `video download`；检查原序号、`format=mp4`、`.mp4` 文件名和默认 `videos` 目录一致。再覆盖纯无后缀译文、同 URL 图片及有后缀 WebM。

<a id="issue-2"></a>

## 2. stdout 取消保护器仍有未完成状态

**现象与证据。** 新版 `writeStdoutBytes` 会在取消时移除本次 `drain`、`close`、`error` 和 abort 监听，改由 `retainLateStdoutError` 共享一个 `error` 与一个 `close` 监听。这解决了上轮的逐次监听器累积。不过每次取消都会向 `pending: Set<object>` 增加 token；只有写回调随后调用 `complete()`，或 stdout 发出 `error`、`close`，才清除这些 token。若写回调永不返回，重复取消仍会积累状态。当前回归测试进行了三次取消，但只触发首个写回调的错误，随后只检查监听器数量。[synthesize.ts:1143-1184](https://github.com/modelstudioai/cli/blob/22a7b87bb833c9e117e5a418737b750ce9403194/packages/commands/src/commands/speech/synthesize.ts#L1143)、[flush.ts:164-204](https://github.com/modelstudioai/cli/blob/22a7b87bb833c9e117e5a418737b750ce9403194/packages/runtime/src/output/flush.ts#L164)、[测试:649-681](https://github.com/modelstudioai/cli/blob/22a7b87bb833c9e117e5a418737b750ce9403194/packages/commands/tests/output/speech-synthesize-output.test.ts#L649)。

此外，`onError` 在收到第一个 `EPIPE` 时直接 `dispose()`，即使集合里还有其他取消写入。用当前导出的保护器在本机 EventEmitter 中登记两次、依次发出两个 `EPIPE`，第一个后监听器数从 1 变 0，第二个抛出未处理错误。真实 stdout 是否会在一次命令结束前产生多个迟到错误尚未验证。

**影响边界。** 普通 CLI 一次只运行一条命令，并在中断后退出，因此这项风险低于上轮的监听器泄漏。长期复用命令库或同一进程反复执行流式写入时才可能增长；多个迟到错误需要额外的流行为条件。

**修复建议。** 不为每次取消保留对象 token 或原始错误对象。把迟到 `EPIPE` 处理放到输出层的单个进程级监听器，状态只保存固定大小的计数或模式，并在 stdout 关闭或 CLI 生命周期结束时拆除。处理第一个迟到错误时，如果仍有未完成写入，继续保留保护。普通非 `EPIPE` 错误仍应进入现有错误处理，不能静默吞掉。若只支持单个原始音频写入，也可明确强制串行并限制同时存在的取消写入数量，按这个不变量简化状态。

**回归验证。** 使用永不调用写回调的可控 Writable，重复取消并检查保护器内部状态保持常量空间；再模拟两个已取消写入先后发出 `EPIPE`，确保没有未捕获异常。保留现有回调先于 `error`、实际管道 `EPIPE` 和背压测试。

## 上次问题的逐项复核

| 上次编号 | 本次结果 | 依据 |
| --- | --- | --- |
| 1 并发视频任务 ID 漏报 | 已修复 | `generate`、`edit`、`ref` 的提交函数现在返回 `requireSubmittedVideoTaskId` 校验后的字符串；混合有效与畸形响应的定向测试通过。 |
| 2 视频格式与目录不一致 | 有一条分支未覆盖 | 已知扩展名通过共享 `VIDEO_FORMATS`、`videoFormatFromUrl` 和目录集合统一；无后缀 `results[]` 仍见本轮问题 1。 |
| 3 独立封面误排无后缀视频 | 已修复 | 非视频来源按 URL 精确排除；独立封面与无后缀视频的测试通过。 |
| 4 视频筛选平方级扫描 | 已修复 | `knownNonVideoUrls` 在每个快照只建立一次；访问计数测试通过。 |
| 5 stdout 取消后监听器累积 | 部分修复 | 监听器数已收敛为共享一组；保护器状态及多个迟到错误见本轮问题 2。 |

此前的两项**条件性**事项没有新证据，仍不计入已确认问题：一是 TTS 是否允许带成功码、普通 `message` 和独立 `stop` 的终帧；二是交付目录是否承诺抵御其他用户并发替换父目录项。前者需要正式协议或真实响应样本，后者需要项目明确目录信任边界。确认条件成立后再设计对应修复。

## main 合并检查与审查方法

- 合并提交 `8e257d28049c42b293769f8e55bb3b9226216c80` 的父提交是此前 PR 修复 `e4939cd4` 和 `main@69184230`；`main@69184230` 是当前 head 的祖先。
- 对照 main 检查了 `packages/cli/src/commands.ts`、`packages/commands/src/index.ts`、任务路由、视频和任务交付代码、模型激活提示、运行时输出以及包清单。`task get`、`task download` 的注册保留；工作区、锁文件和包清单与这次基线一致。相关代码的 `git diff --check` 通过。
- 本机 Node.js `22.22.3`，用锁定版本 pnpm `10.33.2` 安装到本地临时克隆。`vp check` 返回 0（0 error、34 warning）；4 个定向测试文件共 204 个测试通过，覆盖任务解析、音频输出、交付 E2E 和模型激活。head 对应的 GitHub CI 显示 success。没有跑完整测试套件，也没有调用真实模型服务。
- 仅读取第三方仓库及在本机临时克隆运行测试。没有修改、评论或推送第三方仓库。审查结论只写入 review-notes 的本文件。
