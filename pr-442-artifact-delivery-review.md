# PR #442 · 待修复问题与建议

- 日期 2026-12-25（上海时间）
- 对象 [modelstudioai/cli #442](https://github.com/modelstudioai/cli/pull/442)
- 审查版本 `chore/download@b811e0aea446cbec2c047a6f07ecc1075f82465c`
- 对照基线 `main@809fb0fd9d3e4849ec08363607eff80f5291fc45`
- 状态为待修复问题清单。此前多轮评审中已修复的条目已移除。

## 结论

上次整体复审**新发现 3 项**，对应下表的 1、2、4。第 3、5 项是此前发现、经过修复后仍未解决的 **2 项问题**，合计 **5 项待修复**。查阅此前复审记录、PR 描述、评论和 review 后，没有找到决定接受这两项问题或明确暂不修复的记录。第 6、7 项还需要确认服务协议或目录信任边界，暂不计入已确认问题。建议优先修复并发视频任务标识漏报，其次统一视频产物的格式和分类。结论以固定 head 为准。

| 编号 | 来源 | 级别 | 待修复问题 | 位置 | 建议 |
| --- | --- | --- | --- | --- | --- |
| [1](#issue-1) | 本轮新增 | P1 | 并发视频提交的畸形响应会吞掉有效任务 ID | [video/generate.ts:638](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/video/generate.ts#L638) | 提交时统一校验 ID，再汇报有效项 |
| [2](#issue-2) | 本轮新增 | P2 | 视频格式在等待、查询与补下载之间不一致 | [video/deliver-shared.ts:78](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/video/deliver-shared.ts#L78) | 共用格式和目录分类 |
| [3](#issue-3) | 此前发现，仍未解决 | P2 | 无后缀视频在混合任务中可能被漏报 | [task-artifacts.ts:79](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/task-artifacts.ts#L79) | 按地址和媒体类型判断 |
| [4](#issue-4) | 本轮新增 | P2 | 视频结果筛选重复扫描图片来源 | [task-artifacts.ts:94](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/task-artifacts.ts#L94) | 每个快照构建一次来源集合 |
| [5](#issue-5) | 此前发现，仍未解决 | P2 | 流式音频取消后可能残留 stdout 监听器 | [speech/synthesize.ts:1163](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/speech/synthesize.ts#L1163) | 为无回调写入设置清理终点 |

另有两项条件性事项。第 6 项需要真实服务响应或协议定义，第 7 项需要确认是否支持攻击者可修改的共享目录。确认条件成立后再按文中的方案修复。

<a id="issue-1"></a>

## 1. 并发视频提交可能漏报有效任务 ID

REST `video generate --async` 将 HTTP 请求兑现视作提交成功，汇总时才读取 `value.output.task_id`。一条有效响应和一条缺少 `output` 的响应混在一起时，读取会抛 `TypeError`，有效 ID 在输出前一并丢失。若 `output` 存在但 ID 缺失，数组中还可能包含 `undefined`。相同写法出现在 `video edit` 和 `video ref`。远端任务可能已经创建，重新提交有重复计费风险。[generate.ts:638](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/video/generate.ts#L638)、[edit.ts:363](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/video/edit.ts#L363)、[ref.ts:454](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/video/ref.ts#L454)

**修复方案**　在每次提交的 Promise 内验证 `output?.task_id` 是非空字符串，并将验证后的 ID 作为成功值传递。畸形响应成为该项失败。整批结束后先输出所有有效 ID，再按部分失败退出。对于缺 ID 的请求，不自动重提。

可直接复用 `shared/dashscope-task.ts` 已有的 `requireSubmittedTaskId`。三个 REST 视频命令都让提交函数返回已验证的字符串，异步与等待模式共用这个函数。下例以 `video generate` 为例，`edit` 和 `ref` 只需换请求参数及原有结果投影。

```ts
const submitTask = async (signal?: AbortSignal): Promise<string> => {
  const response = await client.requestJson<DashScopeAsyncResponse>({
    path: requestPath,
    method: "POST",
    body,
    async: true,
    signal,
  });
  return requireSubmittedTaskId(response, localize);
};

if (flags.async) {
  const submissions = await submitSettled(
    concurrent,
    ctx.output,
    () => submitTask(budget.signal),
    "tasks",
  );
  const taskIds = submissions.flatMap((entry) => entry.ok ? [entry.value] : []);
  if (taskIds.length > 0) {
    ctx.output.result(videoAsyncResult(taskIds, includesEndpoint ? client : undefined));
  }
  throwIfInterrupted(budget);
  throwIfNoneSubmitted(submissions);
  throwPartialSubmitFailure(submissions);
  return;
}

const pipeline = startPipelinedSubmits(
  concurrent,
  ctx.output,
  () => submitTask(budget.signal),
  async (taskId): Promise<VideoTaskOutcome> => {
    // 保留该命令原有的轮询、视频提取和错误处理。
    return pollAndExtractVideo(taskId);
  },
  (error): VideoTaskOutcome => ({ kind: "failed", stage: "generate", error }),
  "tasks",
);
```

其中 `pollAndExtractVideo` 表示现有轮询回调，并非要求新增同名函数。不要只在汇总数组时调用验证器，因为等待模式也需要在开始轮询前取得有效 ID。缺 ID 的响应仍可能代表服务端已创建任务，错误信息应提示不要盲目重提，并尽量保留响应中的 `request_id` 以便排查。

**回归验证**　三个命令分别覆盖一条有效、一条缺 `output`，以及全部缺失和空白 ID。检查有效 ID 出现在 stdout、退出非零、没有额外 POST。等待模式同样沿用验证后的 ID。

<a id="issue-2"></a>

## 2. 视频格式与目录分类不一致

视频提取允许 `mp4`、`mov`、`webm`、`m4v`、`avi` 和 `mkv`，等待交付的自动文件名与结构化 `format` 却固定为 `mp4`。如果返回的是 WebM，字节会存入 `.mp4` 文件。通用补下载把 `m4v`、`avi`、`mkv` 归到 `translations` 目录。片段执行已确认这三个目录结果。[task-artifacts.ts:19](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/task-artifacts.ts#L19)、[video/deliver-shared.ts:145](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/video/deliver-shared.ts#L145)、[specialized-shared.ts:555](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/video/specialized-shared.ts#L555)、[task/download.ts:80](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/task/download.ts#L80)

**修复方案**　让共享解析返回 URL、媒体类别、格式和原序号。等待交付、仅地址汇报、专项视频下载和通用补下载使用同一格式。自动命名按实际格式加扩展名，并将所有支持的视频格式归入 `videos`。用户显式指定 `--out` 时保留用户路径，结构化结果仍报告正确格式。

当前 `VideoTaskOutcome` 只保存 `urls: string[]`，可以先做较小改动，导出一个统一的格式函数，再逐步把 `urls` 升级成带格式的产物。格式函数只在 URL 路径有已知视频扩展名时采用它，专用视频字段的无后缀地址沿用现行 `mp4` 默认值。

```ts
export const VIDEO_FORMATS = new Set(["mp4", "mov", "webm", "m4v", "avi", "mkv"]);

export function videoFormatFromUrl(url: string): string {
  const format = artifactFormatFromUrl(url, "");
  return VIDEO_FORMATS.has(format) ? format : "mp4";
}

// video/deliver-shared.ts 的 planVideoItems 中
const planned = outcomes.flatMap((outcome) =>
  outcome.kind === "videos"
    ? outcome.urls.map((url, ordinal) => {
        const format = videoFormatFromUrl(url);
        return {
          taskId: outcome.taskId,
          url,
          format,
          index: videoItemIndex(outcome, ordinal, ordinal, useOriginalIndexes),
          name: outcome.urls.length > 1
            ? `${outcome.taskId}_${ordinal + 1}.${format}`
            : `${outcome.taskId}.${format}`,
        };
      })
    : [],
);
// 创建 urlArtifactSpec 时使用 plannedItem.format，--no-download 也使用同一函数。
```

还需更新 `video/specialized-shared.ts` 与 `video/download.ts` 的固定 `.mp4` 命名及报告，`task-artifacts.ts` 的顶层视频字段格式默认值，以及 `task/download.ts` 的目录判断。目录分支可写为 `if (format && VIDEO_FORMATS.has(format)) return "videos"`。若结果对象已有明确格式字段，应优先使用可信的该字段。未知格式仍按当前命令契约处理，避免把任意后缀当作视频。

**回归验证**　用 `clip.webm`、`clip.mkv` 分别经过等待、仅地址和补下载路径，比较文件扩展名、`artifacts[].format`、默认目录和内容。

<a id="issue-3"></a>

## 3. 混合任务漏掉无后缀视频

`taskVideoUrls` 为快照收集非视频来源。若 `image_url` 指向 `cover.jpg`，而 `results` 中另有 `https://x/video?id=1`，且没有顶层 `video_url`，该视频地址与封面地址不同，仍因快照中存在图片而被排除。片段执行得到空视频列表。真实服务是否会返回这种组合尚未验证。[task-artifacts.ts:54](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/task-artifacts.ts#L54)、[task-artifacts.ts:79](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/task-artifacts.ts#L79)

**修复方案**　按地址排除已明确属于封面或译文的来源。其余无后缀结果优先依据媒体类型、响应 `Content-Type` 或模型接口约定判断。避免让另一条图片地址决定当前地址的类型。

与第 4 项一起修改 `taskVideoUrls`，在整次解析中只建立一次集合。以下代码保持当前结果顺序及去重规则，同时修复“另一张图片导致无后缀视频被排除”的误判。

```ts
export function taskVideoUrls(output: DashScopeTaskResponse["output"]): string[] {
  const nonVideoUrls = knownNonVideoUrls(output);
  const urls = [
    ...orderedVideoFields(output),
    ...(output.results ?? []).map((result) => result.url).filter((url): url is string => {
      if (typeof url !== "string" || url.trim().length === 0) return false;
      if (nonVideoUrls.has(url)) return false;
      const format = formatFromUrl(url);
      return format === undefined || VIDEO_RESULT_FORMATS.has(format);
    }),
  ].filter((url): url is string => typeof url === "string" && url.trim().length > 0);
  return [...new Set(urls)];
}
```

这段示例只解决已知来源的误排与重复扫描。无后缀的未知结果仍无法仅凭 URL 可靠区分视频和其他文件。如果接口提供 `format`、`mime_type` 等字段，应先使用它们，必要时在下载响应阶段校验 `Content-Type`。不要为分类额外发起不可控的 HEAD 请求，签名 URL 可能只允许 GET。

**回归验证**　同一快照提供封面地址和不同的无后缀视频地址，确保仅视频进入视频列表，原始混合序号与 `task get`、`task download --index` 一致。

<a id="issue-4"></a>

## 4. 视频筛选反复扫描全部图片

对每个 `results` 项调用 `isVideoResultUrl`，而该函数每次重新遍历全部 `choices` 图片并建立集合。用 100 个视频结果和 100 条图片内容执行当前函数，记录到 20,000 次图片属性读取，结果数与图片数同时增长时开销呈平方级。[task-artifacts.ts:54](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/task-artifacts.ts#L54)、[task-artifacts.ts:94](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/task-artifacts.ts#L94)

**修复方案**　每个任务快照只构建一次非视频地址集合和专用视频地址集合，循环中按地址查表。与第 3 项共同调整来源判断。

第 3 项的 `taskVideoUrls` 示例已把 `knownNonVideoUrls(output)` 移到循环外。若其他调用方需要单独使用 `isVideoResultUrl`，可保留两参数公开函数作为薄包装，另设一个接收已构建集合的内部函数。批量解析必须直接调用内部函数，避免包装函数又对每一项重建集合。

```ts
function isVideoResultUrlWithSources(
  url: string,
  nonVideoUrls: ReadonlySet<string>,
): boolean {
  if (nonVideoUrls.has(url)) return false;
  const format = formatFromUrl(url);
  return format === undefined || VIDEO_RESULT_FORMATS.has(format);
}

export function isVideoResultUrl(
  url: string,
  output?: DashScopeTaskResponse["output"],
): boolean {
  return isVideoResultUrlWithSources(
    url,
    output ? knownNonVideoUrls(output) : new Set<string>(),
  );
}
```

若移除 `isVideoResultUrl` 的两参数形式，先检查已有测试及模块调用方并同步迁移。选择一种实现即可，不需要同时保留两套独立判断规则。

**回归验证**　用访问计数确认图片集合只遍历一次，并核对混合来源、重复 URL、有后缀和无后缀视频的顺序。

<a id="issue-5"></a>

## 5. 原始音频写入取消后可能残留监听器

`writeStdoutBytes` 在 `abort` 时拒绝 Promise，仅移除 `drain` 监听。`error`、`close` 和取消信号的监听要等写回调、错误或关闭事件才释放。可控 `Writable` 的写回调一直不返回时，取消后仍留有一个 `error` 和一个 `close` 监听。重复使用共享 stdout 可能累积监听器。真实终端出现这一条件的频率未测。[speech/synthesize.ts:1163](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/speech/synthesize.ts#L1163)

**修复方案**　取消时停止上游，并为写入监听设置明确、有界的清理终点。保留对“写回调先于 error 事件”的处理，避免重新引入未捕获的 `EPIPE`。

当前函数在回调失败时保留监听，是为了接住随后发出的 `error`。因此不能简单地在 `onAbort` 中调用现有 `cleanup()`。可将 stdout 的错误处理分成进程生命周期与单次写入两个层次。进程生命周期的监听由 CLI 输出层安装一次，负责处理写操作结算后才到达的 `EPIPE`。单次写入的 `drain`、`close` 和信号监听则在成功、失败、取消时全部清理。

```ts
// 示意接口。应放在现有 CLI 输出层，并只安装一次。
let activeWriteFailure: ((error: Error) => void) | undefined;
let abortedWriteMayEmitEpipe = false;
process.stdout.on("error", (error: NodeJS.ErrnoException) => {
  if (activeWriteFailure) {
    activeWriteFailure(error);
    return;
  }
  if (abortedWriteMayEmitEpipe && error.code === "EPIPE") {
    abortedWriteMayEmitEpipe = false;
    return;
  }
  // 交给现有命令级错误处理，不能静默吞掉其他 stdout 错误。
  handleUnexpectedStdoutError(error);
});

// writeStdoutBytes 内，所有完成路径共用一次性 settle。
const settle = (error?: unknown) => {
  if (settled) return;
  settled = true;
  process.stdout.off("drain", onDrain);
  process.stdout.off("close", onClose);
  signal?.removeEventListener("abort", onAbort);
  activeWriteFailure = undefined;
  if (error) reject(error);
  else resolve();
};
const onAbort = () => {
  abortedWriteMayEmitEpipe = true;
  settle(signal?.reason ?? new Error("Audio write aborted"));
};
```

上例的 `handleUnexpectedStdoutError` 表示项目现有的进程级输出错误处理入口，须按实际结构接入。实现时还应为 `abortedWriteMayEmitEpipe` 设置明确的重置条件，防止下一次无关的 EPIPE 被误认为上次取消的结果。若运行时能提供每次写入独立的可销毁输出流，可以用该流的生命周期代替进程级状态。不要仅靠永久保留每次调用的监听器。

**回归验证**　用永不调用写回调的 `Writable` 连续触发取消，检查每次结束后监听数回到基线。另保留真实 `EPIPE` 的子进程测试。

<a id="issue-6"></a>

## 6. 成功结束帧与普通 message 的关系需核实

共享解析认可 `200` 等成功码，TTS 层仍会把“有 `message` 且无音频数据或 URL”的帧判为失败。若服务发送 `{"code":200,"message":"OK","output":{"finish_reason":"stop"}}`，前面已收到有效音频，当前实现仍会抛消息为 `OK` 的失败。现有测试的成功帧包含音频，无法证明上述独立结束帧属于正式协议。[model-stream.ts:40](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/shared/model-stream.ts#L40)、[synthesize.ts:1112](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/commands/src/commands/speech/synthesize.ts#L1112)

**修复方案**　先以真实服务样本或协议定义确认成功结束帧的形状。若允许此类帧，显式错误事件、嵌套错误和失败码保持优先，成功码加正常 `stop` 进入音频完整性检查。纯消息帧按协议单独判定。

实施顺序应先固定一个真实的成功响应样本和一个业务失败样本。若成功样本包含独立结束帧，可在共享错误检测之后收紧 TTS 的“仅有 message 即报错”分支。

```ts
const shared = modelStreamEventFailure(event, payload);
if (shared) return shared;
if (!payload) return undefined;

const message = typeof payload.message === "string"
  ? payload.message.trim()
  : "";
const output = payload.output as { finish_reason?: unknown } | undefined;
const code = payload.code;
const successCode =
  code === 200 || code === 0 ||
  code === "200" || code === "0" ||
  code === "Success" || code === "SUCCESS";
if (successCode && output?.finish_reason === "stop") return undefined;

if (message && !streamPayloadHasAudio(payload)) {
  return {
    message,
    rawResponse: event.data,
    ...(typeof payload.request_id === "string"
      ? { requestId: payload.request_id }
      : {}),
  };
}
return undefined;
```

成功码集合最好从 `model-stream.ts` 导出并复用，避免上例的两份名单随时间分叉。若协议从不发送独立成功终帧，就不需要修改这段代码，只补说明和对照测试。

**回归验证**　覆盖末帧有无音频、带成功码与普通 `message`、失败码、纯文本错误、已收到及未收到音频。只有真实成功帧应发布音频。

<a id="issue-7"></a>

## 7. 不可信共享目录下的路径替换窗口

临时目录已增加类型和身份检查，既有与新建父目录也会复核身份。创建、打开、发布和清理仍以路径重新定位目录。在攻击者可写父目录且可并发替换目录项的条件下，检查与下一次路径操作之间还有替换窗口。此前静态审查没有证明实际越界写入或误删，也没有做对抗性文件系统实验。[download.ts:1332](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/runtime/src/utils/download.ts#L1332)、[download.ts:1363](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/runtime/src/utils/download.ts#L1363)、[download.ts:1565](https://github.com/modelstudioai/cli/blob/b811e0aea446cbec2c047a6f07ecc1075f82465c/packages/runtime/src/utils/download.ts#L1565)

**修复方案**　先明确交付目录的信任边界。若支持攻击者可改动的共享父目录，应使用具备相对句柄操作和原子发布能力的平台接口贯穿临时文件创建、发布及清理，或拒绝无法提供该保证的目标路径。只增加一次路径身份检查无法消除该窗口。

这里需要先由项目明确承诺支持的目录环境，不能仅凭一次 `lstat` 补丁宣称解决。若承诺支持共享可写父目录，建议在 runtime 抽象一组平台操作，使后续步骤始终相对于已固定的目录句柄执行。

```ts
interface PinnedPublishDirectory {
  createPrivateTemp(name: string): Promise<PinnedTempFile>;
  publishNoReplace(temp: PinnedTempFile, destinationName: string): Promise<void>;
  replaceIfExpected(
    temp: PinnedTempFile,
    destinationName: string,
    expectedIdentity: { dev: number; ino: number },
  ): Promise<void>;
  unlinkOwnedTemp(temp: PinnedTempFile): Promise<void>;
  close(): Promise<void>;
}
```

这只是边界接口。POSIX 实现需要评估 `openat`、`mkdirat`、`unlinkat` 及原子发布原语，Windows 需按其句柄 API 单独设计。尤其是 `--force` 的“仅覆盖预检时同一文件”语义，要验证检查和替换能否在目标平台上原子成立。若做不到，应拒绝该不可信目录场景，不能退回到检查后再按路径 `rename`。

**回归验证**　在可控文件系统替身或支持相应接口的平台上，循环替换父目录项，断言不会写入或删除替换后的目标。普通私有目录、目录类型变化及重试仍应通过既有用例。

## 审查方法

本清单汇总截至 `b811e0ae` 多轮静态审查和本机 Node.js 片段实验。没有运行第三方项目的完整测试套件或真实服务。第 3、6、7 项分别存在服务返回形状或目录攻击条件的限制，应按各项验收方法确认。对第三方仓库只读，未写入、评论或触发 CI。
