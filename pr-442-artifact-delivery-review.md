# PR #442 · 产物交付复审

- 日期：2026-12-29（上海时间）
- 对象：[modelstudioai/cli #442](https://github.com/modelstudioai/cli/pull/442)
- 本轮 head：`1e2dd27184cc87afb9f56860f79024b01b2fbf0d`
- PR 基线：`main@69184230016bc877f1d9f8cfd428adda5232a0e4`
- 增量对照：上轮 `22a7b87bb833c9e117e5a418737b750ce9403194`，新增 1 个提交、23 个文件。
- 状态：open，未合并。本节为最新结论；此前审查保留在后文。

## 本轮结论

上轮 2 项尚未修复；新增音乐交付代码另有 1 项条件性缺陷：重复 URL 去重后丢失音乐来源和默认格式。没有发现新的 P0/P1。新增问题和原视频格式问题均已用当前源码构造响应复现，但尚无真实服务响应证明这些形状在生产中出现；stdout 项仍属于复用进程/异常流条件下的 P3 风险。

| 编号 | 级别 | 问题 | 位置 | 建议 |
| --- | --- | --- | --- | --- |
| R1 | P2 | 新增：音乐 URL 与 results 重复时丢失来源，默认目录及无后缀格式错误 | [task-artifacts.ts:145](https://github.com/modelstudioai/cli/blob/1e2dd27184cc87afb9f56860f79024b01b2fbf0d/packages/commands/src/commands/shared/task-artifacts.ts#L145) | 保持首次出现的 index，但合并同 URL 的专用字段元数据 |
| R2 | P2 | 遗留：无后缀 results 视频的通用补下载仍用 translations/*.bin | [task-artifacts.ts:142](https://github.com/modelstudioai/cli/blob/1e2dd27184cc87afb9f56860f79024b01b2fbf0d/packages/commands/src/commands/shared/task-artifacts.ts#L142) | 在共享分组中复用视频分类和默认 mp4 |
| R3 | P3 | 遗留：stdout 取消保护器保留无界 pending token，首个 EPIPE 后拆除保护 | [flush.ts:168](https://github.com/modelstudioai/cli/blob/1e2dd27184cc87afb9f56860f79024b01b2fbf0d/packages/runtime/src/output/flush.ts#L168) | 固定大小状态与明确生命周期；覆盖多个待完成写入 |

## R1：音乐 URL 去重丢失专用字段元数据

**触发条件。** 成功任务同时在 `results[].url` 和 `audio_url`（或 `raw_audio_url`）返回相同 URL。新代码把音乐字段追加在 results 后，而 `groupTaskArtifactUrls` 仍以首次出现项作为代表。于是分组的 source 保留为 `result`，后续音乐 source 和无后缀时的 mp3/wav 默认值被丢弃。原始序号保持正确，错误发生在元数据选择。[代表项选择:185–193](https://github.com/modelstudioai/cli/blob/1e2dd27184cc87afb9f56860f79024b01b2fbf0d/packages/commands/src/commands/shared/task-artifacts.ts#L185)

**直接复现。** 在临时克隆中用 `node --import tsx --input-type=module` 导入 `groupTaskArtifactUrls` 和 `taskArtifactSubDir`，分别运行：

```ts
const output = {
  task_id: "test",
  task_status: "SUCCEEDED",
  results: [{ url }],
  audio_url: url,
};
const [group] = groupTaskArtifactUrls(output, false);
console.log(group, taskArtifactSubDir(group.artifact));
```

| url | 实际代表项 | 实际目录 | 预期 |
| --- | --- | --- | --- |
| `https://example.invalid/song.mp3` | source=result，format=mp3 | speech | music，mp3 |
| `https://example.invalid/audio?id=1` | source=result，format 缺失 | translations | music，mp3 |

`task download` 直接使用该代表项，缺 format 时生成 `.bin` 文件名。因此第二种情况会成为 `translations/test.bin`；`task get` 和 `music --no-download` 的 artifacts 也缺少 format。单纯由 `audio_url` 返回、没有 results 重复的正常任务不受影响。真实 HappyShrimp 是否同时返回这两种字段尚未验证，不把构造 fixture 当作真实服务证据。

**修复。** 保留 URL 首次出现位置作为 index；选择元数据时让 `audio_url` / `raw_audio_url` 比泛化的 `result` 优先。不要通过调整收集顺序修复，否则会改变已有混合任务索引。对不同专用来源指向同一 URL 的冲突，应制定明确优先级，避免改变失败译文过滤语义。

**建议回归。** 分别覆盖有后缀/无后缀音频与 results 重复、raw_audio_url 重复、纯 results 音频、独立视频+音乐。检查去重后数量与 index 不变，task get、task download 全部/单 index、music URL-only 的 format 一致；默认下载目录分别遵循 music 与 speech 的约定。

## R2 / R3：上轮问题复核

- **R2**：当前源码仍将独立 `cover.jpg` 和无后缀 `results[].url` 分别分组为图片和未知格式；`taskVideoUrls` 同时正确识别后者为视频。直接调用得到视频列表含该 URL，而分组目录为 translations。修复建议及完整边界见下方上轮问题 1。新增音乐逻辑没有覆盖此分支。
- **R3**：`flush.ts` 本轮未修改，仍保存 `pending: Set<object>`。本机用 EventEmitter 注册两次保护后依次发出两个 EPIPE，第一个后 error 监听器数为 0，第二个抛出。该实验验证保护器行为，不证明原生 stdout 必然发出多次 error；普通单次 CLI 退出的实际影响仍较低。具体建议见下方上轮问题 2。

## 具体修复方案（基于 1e2dd271，待实施）

以下是实现建议，并非已经提交或完成集成验证的补丁。原审查的 235 项通过记录针对原 PR head，不能作为下述方案的验证结果。R1/R2 建议一起修复；R3 独立提交，便于隔离输出生命周期变化。此处方案比历史记录中的简短建议更具体，有差异时以本节为准。

### A. R1 + R2：统一去重后的产物元数据

#### A1. 改动范围与不变量

主要改 `packages/commands/src/commands/shared/task-artifacts.ts`。`task/download.ts` 已将 group 的 source 传给目录函数，原则上无需再添加下载侧分支。`task/get.ts`、音乐 URL-only 和视频原始索引映射均应继续消费共享解析结果。

必须保持以下约束：

1. **URL 去重与 index 不变。** 使用原始 URL 字符串作键，不删除 query、不规范化签名 URL；index 由第一次出现的位置确定。音乐字段仍追加在 results 后，不调整 `collectTaskArtifactUrls` 的来源顺序。
2. **先排除失败译文来源，再选元数据。** `translationFailed=true` 时，有其他来源的 URL 应保留其他来源；只有失败译文来源的 group 仍保留原 index，并标记 `failedTranslationOnly=true`。不能在分组阶段删除它，否则后续 `--index` 会漂移。
3. **专用来源优先于泛化 results。** 同一 URL 的候选项里，选择第一个专用来源；没有专用来源才用第一个 result。专用来源之间继续按现有收集顺序裁决，避免顺便修改已有冲突语义。
4. **默认 mp4 只补到已被视频解析器认可的无后缀 result。** 不把所有无后缀 URL 都改成视频；不要修改纯 `task download --url` 的推断规则，也不要把图片、音频或译文来源重分类为视频。
5. **不改公共 JSON 结构。** `source` 仍只在内部使用；`publicTaskArtifactUrls` 继续只输出 url/format。不要为修复目录问题向公共接口额外暴露 source。
6. **总扫描维持线性。** 每个任务快照只建立一次视频集合；不能在每个 group 内重复调用 `taskVideoUrls` 或 `collectTaskArtifactUrls`。

推荐元数据选择规则：

| 候选项 | 选择方式 | 说明 |
| --- | --- | --- |
| result + audio_url | audio_url 整项 | 同时保留 music 来源和 mp3 默认格式 |
| result + raw_audio_url | raw_audio_url 整项 | 同时保留 music 来源和 wav 默认格式 |
| result + 成功译文 | translated_file_url 整项 | 保留 FileType/bin 回退，不误判无后缀译文 |
| result + 失败译文 | result | 维持已有失败译文来源剔除规则；不借用失败译文的格式 |
| 只有失败译文 | 原译文项，failedTranslationOnly=true | 后续下载过滤或单 index 业务失败沿用原实现 |
| 两种以上专用来源 | 最早的有效专用来源 | 保持现有优先顺序；这不代表推断出服务端真实媒体类型 |
| 只有 result 且无后缀 | 视频集合包含 URL 时补 mp4 | 复用当前视频规则，不扩大规则范围 |

**为什么要选择整个 occurrence。** 不要只给代表项补 `format`：如果 source 仍是 result，有后缀 mp3 仍会进 speech。也不要拼出“来自图片的 format + 来自音频的 source”这种自相矛盾的项。选择同一个有效专用来源的整项即可同时修好格式与目录。

#### A2. 建议替换 groupTaskArtifactUrls 的实现

下面代码可作为该函数的替换草稿，依赖同文件已有类型、`collectTaskArtifactUrls` 和 `taskVideoUrls`：

```ts
function selectTaskArtifactMetadata(
  occurrences: readonly TaskArtifactUrl[],
  translationFailed: boolean,
): TaskArtifactUrl {
  const usable = translationFailed
    ? occurrences.filter((item) => item.source !== "translated_file_url")
    : occurrences;
  const candidates = usable.length > 0 ? usable : occurrences;
  return (
    candidates.find((item) => item.source !== undefined && item.source !== "result") ??
    candidates[0]!
  );
}

export function groupTaskArtifactUrls(
  output: DashScopeTaskResponse["output"],
  translationFailed: boolean,
): TaskArtifactGroup[] {
  const groups: TaskArtifactUrl[][] = [];
  const byUrl = new Map<string, TaskArtifactUrl[]>();

  for (const occurrence of collectTaskArtifactUrls(output)) {
    const existing = byUrl.get(occurrence.url);
    if (existing) {
      existing.push(occurrence);
    } else {
      const occurrences = [occurrence];
      byUrl.set(occurrence.url, occurrences);
      groups.push(occurrences);
    }
  }

  // One additional linear scan per snapshot, never once per group.
  const videoUrls = new Set(taskVideoUrls(output));

  return groups.map((occurrences, index) => {
    const representative = selectTaskArtifactMetadata(occurrences, translationFailed);
    const failedTranslationOnly =
      translationFailed &&
      occurrences.every((item) => item.source === "translated_file_url");
    const artifact =
      representative.source === "result" &&
      representative.format === undefined &&
      videoUrls.has(representative.url)
        ? { ...representative, format: "mp4" }
        : representative;

    return { index, artifact, failedTranslationOnly };
  });
}
```

这份草稿中两次来源扫描均为 O(N)，额外存储为 O(N)。`selectTaskArtifactMetadata` 的 filter/find 累计只遍历各自 group，不会形成 N×N；如需降低分配，可以用一次局部循环代替 filter，但不必为此改变选择规则。**不要反过来让 `taskVideoUrls` 调用 groupTaskArtifactUrls**，否则上述调用形成递归。

R2 使用 `representative.source === "result"` 这一额外限定，比历史记录中“只判断 format 缺失”的片段更稳妥。当前专用字段通常已提供默认格式，但不应依赖这个偶然条件来避免未来误分类。

#### A3. 各调用方如何接入

- `task/get.ts`：继续调用 `publicTaskArtifactUrls`。断言无后缀视频得到 mp4、无后缀音乐得到 mp3/wav，输出中没有 source。
- `task/download.ts`：继续通过 group 取得 url、format、source、index；`taskArtifactSubDir` 不修改。确保全量下载和 `--index` 两个分支都保留 source，不能只修其中一个。默认文件名仍由 `safePrefixedArtifactFileName` 生成。
- `music/shared.ts`：`musicUrlOnlyItems` 会自然获得修复后的格式。正常下载的格式选择仍由 `.wav` 显式目标路径决定，不能因为共享分组修复而改变 MP3/WAV 选择规则。
- 视频命令：保持 `taskVideoUrls` 的现有分类规则及 `videoFormatFromUrl` 的扩展名支持。通过测试证明 `video download` 与 `task download` 对同一无后缀 results 视频输出同一个 index 和 mp4。
- 直接 URL 下载：缺少任务 source 时，`.mp3/.wav/.pcm` 仍进 speech；无后缀直链仍按原有 bin/目录规则处理。本修复只使用任务响应中已经具备的来源信息，不对远端资源发额外 HEAD 请求。

#### A4. 纯函数回归矩阵

在 `packages/commands/tests/task-artifacts.test.ts` 增加参数化用例；每个用例同时断言 group、public artifacts、目录和视频集合，而不只断言某一个 format。

| 场景 | 必须断言 |
| --- | --- |
| results 与 audio_url 同为 `song.mp3` | 仅一个 group；index=0；source=audio_url；format=mp3；music |
| results 与 audio_url 同为无后缀 URL | 与上项一致，public format=mp3，视频集合不含该 URL |
| results 与 raw_audio_url 同为无后缀 URL | source=raw_audio_url；format=wav；music |
| 只有 results 的 song.mp3 | source=result；format=mp3；speech，不冒充音乐来源 |
| 独立 cover.jpg + 无后缀 results 视频 | cover index=0；视频 index=1、mp4、videos |
| results 与 image_url 同为无后缀 URL | image_url 的 jpg 优先；images；不能成为视频 |
| results 与 choice image 同为无后缀 URL | choice_image 的 png 优先；images |
| 成功译文 + 同 URL result，FileType=pdf | format=pdf；translations；不进入视频集合 |
| 失败译文 + 同 URL result | group 不被整体过滤；保持 result 的独立有效来源；不借用失败译文格式 |
| 只有失败译文 | failedTranslationOnly=true；其后其他 URL 的 index 不变 |
| output_video_url 与 video_url 同 URL | 仍去重，前者的优先级不变 |
| 同一无后缀 URL 出现在 audio_url/raw_audio_url | 按既有字段顺序选 audio_url/mp3；明确这是冲突时的稳定规则 |
| 音乐 URL 前还有视频、图片、不同 result | 完整 index 序列与修复前一致；只改变重复项的元数据 |
| 两条路径相同但 query 不同的签名 URL | 保留两个 group，不错误合并 |
| WebM/MOV/MKV 等已有视频扩展名 | 原格式不被一律改成 mp4 |
| 大量 results | 使用属性访问计数验证只做线性扫描；不要用机器相关毫秒阈值 |

其中失败译文+result 的无后缀情况，需要保留当前 `knownNonVideoUrls` 排除该 URL 的行为：不能因为过滤掉译文候选就自动把它当视频。此次目标是修正已确定来源的元数据，而不是重写模糊数据的分类政策。

#### A5. 下载与 CLI 契约验证

复用 `task.e2e.test.ts` 的本地 HTTP server 和隔离 runner，返回构造响应；媒体路由只返回固定 fixture 字节，无需真实生成或下载第三方内容。

1. 返回重复的无后缀 audio_url/results，先运行 task get，断言仅一项、format=mp3。
2. 使用隔离的 outputDir 运行 task download，断言文件位于 music、扩展名 mp3、文件内容等于 fixture、只对去重后的 URL 发一次媒体 GET。
3. 返回 cover + 无后缀 results 视频，分别测试全部下载和 `--index 1`；断言视频落在 videos，index 仍为 1。对全部下载检查封面仍在 images。
4. 再覆盖 `--out`、`--out-dir`：用户显式路径保持原样，artifacts.format 仍正确；不替用户修改显式文件名。
5. 覆盖 `--force` 与自动重名后缀：现有文件默认不覆盖，自动命名仍产生后缀。本修复不得绕开 ledger/preflight。
6. 对 music URL-only 路径直接调用命令/交付辅助函数并注入 mock 响应，断言没有落盘、没有媒体 GET、format 与 task get 一致。
7. 使用既有视频本地 fixture 对比 video download 与 task download 的 index/format；不要求两者默认 basename 完全相同，只要求约定的媒体类型、目录和索引一致。

### B. R3：去掉取消写入的强引用账本，明确错误归属

#### B1. 先区分两类内存

本问题定位在 `retainLateStdoutError` 的 pending/error 强引用集合。`trackStreamWrites` 也有一个名为 pending 的集合，但用途是退出前 flush，不应在这次修复中混为一谈或直接清空。

还要区分**保护器自己保留的 token**与**底层 Writable 排队保存的 chunk/callback**。即使移除保护器 token，若持续向永不完成的 Writable 写入，底层队列仍会增长。因此不能宣称“修复后整个进程在无限重复取消下恒定内存”。本次可保证的是不额外按取消次数保留保护器记录，监听器数量有界；底层队列需要另行限流或关闭策略。

#### B2. 推荐方案与取舍

推荐采用“每条流一组长生命周期监听器 + 已报告错误的弱身份集合”，取消 `pending: Set<object>`，不再等待每个写回调后才能释放保护器。

- 每条流最多一个 guard error 监听器、一个 close 监听器。
- 普通完成回调不撤掉 guard；第一个迟到 EPIPE 也不撤掉 guard。
- 在流 close 时删除 guard 并拆监听。原生 process.stdout 没有 close 时保留到进程退出，监听器不捕获某次命令的 reporter/ctx/AbortSignal。
- 对已通过写回调 reject 的非 EPIPE Error，用 `WeakSet<object>` 记住身份，避免同一个 Error 随后作为 error 事件被当作全新未处理错误。
- WeakSet 不强引用 Error。它并非数学意义上的严格 O(1) 条目数；其优势是 guard 不阻止 Error 及其关联对象回收。不要把 WeakSet 改成保存 error.message/code 的 Set，也不要用数组保存错误历史。
- 未经写回调报告过的非 EPIPE 错误仍交给运行时/宿主处理；没有真正的处理者时应保留抛错行为，不能用一个空监听器全部吞掉。

这是对上轮“常量空间”建议的细化：若既要求任意多个回调错误的精确身份去重，又要求任意延迟 error 事件，且底层不保证事件顺序，则不应承诺严格常量状态。弱引用方案能消除本问题中的强引用保留，同时兼容已存在的回调先于 error 事件行为。严格常量方案见 B7，但会涉及更大的生命周期语义变更。

#### B3. flush.ts 的实现草稿

保留现有 `retainLateStdoutError(stream, error?) -> { complete() }` 调用形状，减少 synthesize 改动。返回每条流共享的 handle，不再为每次调用分配 token/complete 闭包。

```ts
interface LateStdoutGuard {
  observedErrors: WeakSet<object>;
  onError: (error: unknown) => void;
  complete: (error?: unknown) => void;
  dispose: () => void;
}

const lateStdoutGuards = new WeakMap<NodeJS.WriteStream, LateStdoutGuard>();

function isObjectValue(value: unknown): value is object {
  return value !== null && (typeof value === "object" || typeof value === "function");
}

export function isRetainedStdoutError(
  stream: NodeJS.WriteStream,
  error: unknown,
): boolean {
  const guard = lateStdoutGuards.get(stream);
  if (!guard) return false;
  const code = isObjectValue(error) ? (error as { code?: unknown }).code : undefined;
  return code === "EPIPE" || (isObjectValue(error) && guard.observedErrors.has(error));
}

// Ignore the passive guard when deciding whether a real error consumer exists.
export function hasOtherStdoutErrorListener(
  stream: NodeJS.WriteStream,
  current: (error: NodeJS.ErrnoException) => void,
): boolean {
  const guard = lateStdoutGuards.get(stream);
  return stream.listeners("error").some(
    (listener) => listener !== current && listener !== guard?.onError,
  );
}

export function retainLateStdoutError(
  stream: NodeJS.WriteStream,
  error?: unknown,
): Pick<LateStdoutGuard, "complete"> {
  let guard = lateStdoutGuards.get(stream);
  if (!guard) {
    const observedErrors = new WeakSet<object>();
    const complete = (callbackError?: unknown) => {
      if (isObjectValue(callbackError)) observedErrors.add(callbackError);
    };
    const onError = (lateError: unknown) => {
      if (isRetainedStdoutError(stream, lateError)) return;
      if (!hasOtherStdoutErrorListener(stream, onError)) throw lateError;
    };
    const dispose = () => {
      stream.off("error", onError);
      stream.off("close", dispose);
      lateStdoutGuards.delete(stream);
    };
    guard = { observedErrors, onError, complete, dispose };
    lateStdoutGuards.set(stream, guard);
    stream.on("error", onError);
    stream.once("close", dispose);
  }
  guard.complete(error);
  return guard;
}
```

listener 参数兼容现有 `handleStdoutPipeError(NodeJS.ErrnoException)`；guard 自身仍按 unknown 接收事件值，不据此假设服务或宿主一定传入 Error。

这个实现把已取消写入后的 EPIPE 视为同一 stdout 的终止状态，不再逐个配对取消记录。对普通非 EPIPE 错误，仅精确匹配已观察的对象身份才抑制重复报告。字符串等原始值不进入弱集合，仍走未处理分支；Node 标准写错误是 Error 对象。若宿主承诺支持原始值错误，需要额外定义有限状态政策，不能退回无限强引用集合。

#### B4. 必须同步 create-cli.ts，避免两个监听器互相误判

当前 `handleStdoutPipeError` 已是进程级监听器，EPIPE 会直接 `process.exit(0)`；非 EPIPE 在无活跃调用时使用 `listenerCount === 1` 判断是否无人处理。增加被动 guard 后，简单的监听器计数会把 guard 当成真正处理者，从而吞掉未知错误。因此只替换 flush.ts 不完整。

在 `handleStdoutPipeError` 开头加：

```ts
if (isRetainedStdoutError(process.stdout, error)) return;
```

然后保留既有正常 EPIPE/活跃 reporter 错误分支；把末尾的无人处理判断换成：

```ts
if (!hasOtherStdoutErrorListener(process.stdout, handleStdoutPipeError)) {
  throw error;
}
```

这两个 helper 从 `./output/flush.ts` 导入即可。只有 commands 需要的 `retainLateStdoutError` 维持公共导出；无须把新 helper 都扩成包级公开 API。

这里的职责是：写回调已经 reject、或者取消后由 guard 接管的 EPIPE，不再由进程监听器抢先覆盖退出状态；其他未知错误沿用运行时 reporter/宿主监听器处理。需要以集成测试确认原有 Ctrl-C=130、超时、写失败退出状态不被改变。若项目刻意要求所有 EPIPE 都 exit 0，应明确保留那一政策并调整此分支；不能仅凭保护器单测决定产品退出码。

不能在每次 `cli.run()` 返回时拆 guard：Writable 的错误事件可以在命令 Promise 完成后才到达。也不应让 guard 保存该次调用的 reporter，否则重新引入已完成命令的对象保留。进程级处理器继续通过现有 `activeProcessOutputs` 获取当前 reporter。

#### B5. synthesize.ts 的配合与边界

现有 `fail` 在 cleanup 前安装 guard 的顺序应保留，以覆盖“写回调先返回错误、随后 Writable 发 error”的窗口。

- 回调报错且 Promise 未 settled：先登记该 Error，随后 reject；迟到同一 Error 被识别为已处理。
- abort 且写回调未完成：安装 guard 后移除本次 drain/error/close/abort 监听，再 reject 原取消原因；不为取消单独留下 token。
- settled 后收到错误回调：继续 `lateGuard?.complete(error)`，只登记错误身份，不再延长某个 pending 记录。
- settled 后收到成功回调：`complete()` 为无操作。不要因为一个成功回调就拆掉共享保护器。
- 初始 signal 已 aborted、尚未 write：不安装 guard，也不调用 write。
- 正常成功写入：继续等待 callback 与必要的 drain，不能因 guard 的存在提前 resolve。

额外检查同步回调分支：如果 `write()` 在返回前同步触发失败/取消，而返回值又为 false，后面的 `once("drain")` 不应在 cleanup 后重新挂上。可将当前注册改为 `else if (!settled) process.stdout.once("drain", onDrain)`。这是这段实现的防御性补充，未在本轮报告中列为已确认新问题；用同步 callback 的受控 fake 单独验证。

#### B6. R3 回归测试及现有断言修改

优先在 runtime 为 guard 添加直接 EventEmitter/Writable 单测；在 commands 保留 writeStdoutBytes 的调用契约测试；只有真实管道、退出码和 Node/Bun 时序需要子进程。

| 层级 | 场景 | 必须断言 |
| --- | --- | --- |
| runtime | 连续 retain 10,000 次，无 callback | 同一返回 handle；error/close 各一条；实现无逐调用 token 强引用集合 |
| runtime | 连续两个迟到 EPIPE | 两次均不抛；第一条后保护仍在；close 后监听器均拆除 |
| runtime | 两个不同非 EPIPE Error 先 complete，后各 emit | 精确身份识别，两次均不重复抛错 |
| runtime | 新的未登记非 EPIPE Error | 没有其他处理者时抛出原对象；有宿主监听器时传给宿主 |
| runtime | 相同 message/code、不同 Error 对象 | 不把未登记对象误当已处理对象 |
| runtime | 一个成功 complete + 其他迟到错误 | 成功 complete 不提前释放共享 guard |
| runtime | close + 新 stream | 旧流监听器被拆除，新流可独立安装；状态不串流 |
| commands | 多次 abort 且 callback 不返回 | 各 Promise 拒绝原 reason；每次 abort/drain 临时监听均清理 |
| commands | callback 先 error、事件后 error | Promise reject 一次，事件不造成未捕获异常 |
| commands | signal 在 write 前已 abort | write 调用次数=0；没有新 guard |
| commands | false 返回值 + callback/drain 顺序互换 | 两个条件满足后才成功；失败后不残留 drain |
| runtime 集成 | process handler 和 guard 同时存在 | 未知错误不能因 listenerCount=2 被吞；已处理错误不抢占退出码 |
| 子进程 | 读取端关闭真实管道 | 无 Unhandled error；确认产品约定退出码，不能只检查退出成功 |
| 子进程 | SIGINT/超时期间发生迟到错误 | 原中断/超时状态不被随后 EPIPE 改成成功 |
| 兼容 | Node 与项目支持的 Bun | 保留原真实 Writable callback→error 测试；不能只测手工 emit |

现有 `speech-synthesize-output.test.ts` 末尾期望首个迟到错误之后 listenerCount=0，需要改为：首个错误之后共享 guard 仍存在；显式完成流关闭后才期望为 0。测试清理必须在 mock 还生效时发出/等待 close，然后恢复 spies。否则 mock 把 process.stdout 的监听代理到另一个 Writable，先恢复 spies 会使 dispose 从错误对象上移除监听器，造成测试污染。

内存验证不要使用精确 RSS 阈值，也不要把不稳定的 WeakRef/GC 时机写成常规 CI 硬断言。通过结构检查、共享 handle、监听器数验证无强引用 token；如做堆分析，应把底层 Writable 队列占用和 guard 保留链分别统计。上述压力循环只调用 guard，不要向永不完成的真实 Writable 追加 10,000 个音频 buffer 后再声称是 guard 泄漏。

#### B7. 备选：严格固定状态，但需要更大改造

如果维护者不希望使用 WeakSet，可以统一 stdout 错误所有权：只有运行时的一个进程级 handler，命令写回调只报告结算状态，错误最终由同一个 handler 分发；每条输出会话最多一个活跃原始写入，取消且写回调未完成时，将该会话标记为不可继续写入，直到流关闭或宿主明确替换输出流。

该方案使用固定状态槽，但会改变嵌入式调用者取消后继续复用 stdout 的行为，也必须处理直接调用 `writeStdoutBytes`、没有 createCli 的场景。需要重新定义输出会话 API、所有权及错误去重规则，改动明显大于本 PR 的 P3 修复。建议本 PR 采用 B2–B6；不要仅把 Set 换成数字计数器后宣称问题消失，因为计数器既不能辨别 callback/error 双通知，也不能决定何时安全拆监听。

### C. 实施顺序、验收与撤回边界

文档补充时已从本节提取 A2/B3 的代码草稿，在临时脚本中执行基础断言：重复音乐来源选择、无后缀视频格式与索引、10,000 次 retain 共用 handle、两个迟到 EPIPE、已登记/未知非 EPIPE 错误和 close 清理均通过。该检查使用当前源码的收集器及 EventEmitter，不包含 create-cli 集成、真实 Writable、退出码或 Bun 验证，不替代下列步骤。临时脚本执行后已删除。

1. 先加 A4 中失败用例，确认原 head 因元数据/目录不符失败；再改共享分组，运行纯函数与 task/music/video 离线契约测试。
2. 单独加 R3 保护器与进程 handler 集成用例，再替换 pending 账本和错误归属判断；保留原 Node Writable 及真实管道测试。
3. 执行 `vp check`、`git diff --check`，并运行下列定向套件。新增的 runtime guard 单测文件也要加入命令。

```sh
pnpm exec vp test \
  packages/commands/tests/task-artifacts.test.ts \
  packages/commands/tests/e2e/task.e2e.test.ts \
  packages/commands/tests/e2e/music.e2e.test.ts \
  packages/commands/tests/e2e/delivery-review.e2e.test.ts \
  packages/commands/tests/output/speech-synthesize-output.test.ts \
  packages/runtime/tests/flush-output.test.ts \
  packages/cli/tests/e2e/music-task-get-deprecation.e2e.test.ts \
  --maxWorkers=2
```

4. 记录新增用例数量、通过/跳过数量、Node/Bun 版本、worker 数和总墙钟；不把缺凭证跳过当作真实服务通过。R1/R2 的真实响应形状确认仍是独立证据需求，纯函数和 fixture 测试只能证明代码对这种输入的行为。
5. R1/R2 的验收标准是“索引/URL/过滤语义不变，元数据统一，默认文件路径正确”；R3 的验收标准是“无逐取消强引用记录、监听器有界、迟到错误安全处理、未知错误不丢、退出状态不倒退”。
6. 若 R3 的 Node/Bun 或产品退出码测试暴露分歧，保留 R1/R2 的独立修复，暂缓 R3；不通过改测试为一律 exit 0 掩盖分歧。R3 风险与目录/格式修复互相独立。


## 本轮验证

- 阅读全部增量生产代码与新增测试，复核音乐提交/轮询/交付、兼容 `music task get --download`、弃用包装、通用任务解析与目录路由。
- Node.js `22.22.3`；`vp check` 返回 0，0 error、34 warning；增量 `git diff --check` 通过。
- 直接源码实验复现 R1、R2 和 R3 的双迟到 EPIPE 分支；未调用真实模型服务。
- 6 个定向测试文件通过：`task-artifacts.test.ts`、`music.e2e.test.ts`、`task.e2e.test.ts`、`music-task-get-deprecation.e2e.test.ts`、`speech-synthesize-output.test.ts`、`delivery-review.e2e.test.ts`。共 235 passed、1 skipped（真实服务测试），2 workers，runner 总耗时 14.69s。首次沙箱内运行无进展，终止该批进程后在允许本地 HTTP/子进程的环境重跑成功；未跑本地全量套件。
- CI 在检查时质量/构建及第 4 分片通过，其余分片仍运行，不能据此声称完整 CI 已通过。
- 第三方远端仅执行读取；没有评论、提交 review、修改或推送。结论集中保存在本文件。

---

## 上轮审查记录（22a7b87b）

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
