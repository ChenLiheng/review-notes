# PR #442 · 产物交付复审

> 最新补充：文末记录 `2541fcaae3` 三个保存风险的实测评估，以及限定三个生产文件的最小修复 diff、完整回归代码与验证结果；此前复审保留各自版本基线。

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

## 追加评估：2541fcaae3 的三个保存风险（2026-12-29）

- 对象：`modelstudioai/cli#442`，head `2541fcaae388d43e05726d080b792643857bd858`，base `69184230016bc877f1d9f8cfd428adda5232a0e4`。
- 范围：只核实用户转述的路径、前缀和流完整性三个场景，不代表重新完成整份 PR 的全量审查；前文 `1e2dd271` 的结论是历史快照。
- 结论：三个场景均在当前 head 经本地 CLI fixture 复现，均有修复价值。建议图片路径、音频完整性列为 P1，语音前缀碰撞列为 P2。P1 是按静默误覆盖/数据损坏后果与合并优先级判断，不表示触发频率高，也不是已证明的远程安全漏洞。建议三项都在合并前修复，至少前两项 P1 不留到发布后。

| 项目 | 级别 | 是否必要 | 触发条件 | 已观察结果 |
| --- | --- | --- | --- | --- |
| E1 图片路径解释不一致 | P1，低频但跨目录误覆盖 | `--out-dir` 中有目录符号链接后接 `..`，且 `--force --out-prefix` | 命令退出 0，错误目录下已有同名文件被替换，预期目录文件未变 |
| E2 语音前缀碰撞 | P2，应修复 | 不同 `--out-prefix` 以单点结尾，同一目录/格式，并使用 `--force` | alpha. 与 beta. 都写 artifact.wav，后一次覆盖前一次，均退出 0 |
| E3 坏数据帧后仍发布部分音频 | P1，数据完整性 | 已收有效音频，随后普通 SSE data 含坏 JSON，最后出现 `[DONE]` | 命令退出 0 并报告 audio_saved，已有音频被只有已接收片段的新 WAV 替换 |

### E1：图片路径风险不是依赖并发攻击的 TOCTOU 猜测

**位置：** [image/deliver-shared.ts:154–162](https://github.com/modelstudioai/cli/blob/2541fcaae388d43e05726d080b792643857bd858/packages/commands/src/commands/image/deliver-shared.ts#L154)。

目录预检通过 runtime 的路径遍历逻辑处理符号链接与 `..`，符合“先跟随目录符号链接，再取其父目录”的文件系统语义；生成文件路径时却使用 `path.join(directory, filename)`，会先做词法归一化，把 `link/..` 折叠掉。两者可能对应两个完全不同的目录。

最小目录布局如下，所有文件和链接均位于本地测试临时目录，无外部目录写入：

```text
root/
  link -> root/other/deep
  other/deep/
  other/out/fixed.png    内容 intended-old
  out/fixed.png          内容 unintended-old
```

通过模拟图片服务执行 `image generate --out-dir root/link/../out --out-prefix fixed --force`：按文件系统解析，用户路径指向 `root/other/out`；实际交付却写入 `root/out/fixed.png`。复现后 intended-old 保持不变，unintended-old 变为 replacement，退出码为 0。

**为什么 ledger 没挡住。** 强制命名分支在目录预检之后，还对 `imageDestPaths` 生成的文件路径做显式预检。这时路径已被 join 改写，显式文件身份记录的是错误目录中的文件，发布时匹配的也是这个文件。因此不是“发布模块完全没有检查”，而是路径计划已经偏离用户指定目标，后续身份验证无法发现这一语义偏差。原子替换只能保证单个已选目标的发布过程，不能证明目标选对了。

**严重程度与边界。** 单独使用符号链接、普通 `a/../b` 不足以触发；需要符号链接目标的父目录与词法父目录不同。已复现的误覆盖还要求 force、明确前缀、错误目录已有同名文件。没有使用任何并发目录替换，也不需要其他用户篡改目录，所以不能归入此前“目录是否需抵御恶意并发替换”的待定信任边界。发生后是用户未指定目录中的数据丢失，建议作为合并阻塞项处理。

**建议修复。** 让目录预检返回可供后续分配使用的解析路径，把它固定在 ImageDeliveryPlan；文件名拼接必须基于这一已解析目录，不再从原始 flags/settings 重新 resolve/join。保留原始祖先身份检查，不能仅新增一次 realpath 后丢掉 ledger。审查 `speech generate` 的相同 force 路径构造和其他自动分配调用方，统一解决路径解释；本轮只实测图片入口，未声称其他入口均已复现。回归需同时验证预期目录写入、其他目录旧文件不变，以及既有 symlink retarget/目标身份变化保护仍然有效。

### E2：语音前缀碰撞是可复现的命名缺陷，范围较窄

**位置：** [speech/generate.ts:537](https://github.com/modelstudioai/cli/blob/2541fcaae388d43e05726d080b792643857bd858/packages/commands/src/commands/speech/generate.ts#L537)。

`safeOutPrefix` 允许 `alpha.`；拼接格式后成为 `alpha..wav`。`safeArtifactFileName` 将包含 `..` 的名字视为危险值，回退为 `artifact.wav`。`beta.` 也走相同回退；显式前缀+force 分支不做唯一名称分配，因此两个不同的有效输入前缀静默指向同一个输出文件。

**复现。** 在同一临时输出目录，以 `alpha.` 和 `beta.` 各执行一次 speech generate，均带 force，模拟服务先后返回 first/second 字节。两次均成功，目标都为 artifact.wav，最后内容为 second。

**严重程度与边界。** 需要单点结尾前缀、同一格式和目录，以及 force；没有 force 时唯一名称分配会避免直接覆盖，但仍存在前缀失真。不是任意两个正常前缀都冲突，也没有跨目录写入，所以评为 P2。用户用 force 授权替换“自己指定名字的文件”，并不意味着授权把不同名字偷偷统一成 artifact 再相互覆盖。

**建议修复。** 最小且清晰的补丁是在 speech generate 的前缀校验阶段拒绝尾点，并在 POST 前返回 USAGE，中英文提示给出有效前缀；这是兼容性变化，应说明。若选择保留原名，需统一前缀+扩展名的构建和最终唯一命名规则，不能仅替换一处 helper：下游 `uniquePath` 还会再次调用 `safeArtifactFileName`，仍可能把双点名字折回 artifact。不要简单去掉末尾点，否则 `alpha` 与 `alpha.` 又会成为未说明的别名。回归覆盖两种不同尾点前缀、force/no-force、wav/mp3/pcm，错误输入确认零 POST、零覆盖。

### E3：音频完整性保护存在坏 JSON 的遗漏分支

**位置：** [omni/chat.ts:664–665](https://github.com/modelstudioai/cli/blob/2541fcaae388d43e05726d080b792643857bd858/packages/commands/src/commands/omni/chat.ts#L664)，以及 [shared/model-stream.ts:53](https://github.com/modelstudioai/cli/blob/2541fcaae388d43e05726d080b792643857bd858/packages/commands/src/commands/shared/model-stream.ts#L53)。

并非所有解析失败都会触发：显式 `event: error`、业务错误、非法 Base64 已有失败处理。遗漏的是**普通 data 事件的 JSON 无法解析**：共享解析器返回 undefined，omni 无条件 continue，未设置 audioFailure。后来 `[DONE]` 将流视为完整，先前积累的音频即被封装为 WAV 并发布。结束标记只能表示服务器结束发送，不能证明客户端没有丢弃中间帧。

**复现输入：** 一个含文本 kept text 和音频 AQID 的合法 data 帧、一个 `data: {broken-json` 帧、最后 `[DONE]`。目标文件预先写 previous-audio，并使用 `--audio-out ... --force`。结果退出 0、返回 kept text 与 audio_saved，目标文件被 WAV 替换，WAV payload 只有三个字节 `[1,2,3]`。测试字节只是协议 fixture，不是生成或下载的音乐内容。

**严重程度与边界。** 需要异常数据帧与随后有效结束标记同时出现；正常服务响应不受影响。没有 force 时通常不会覆盖预检已存在的文件，但仍会把部分输出标记成功；有 force 时会破坏原先完整文件。此分支与 PR 已承诺的“不完整音频不发布、保留文本”直接矛盾，建议 P1、合并前修复。原子发布能避免半写入，但不能阻止把逻辑上残缺的内容完整地替换到旧文件上。

**建议修复。** 给解析器提供显式的解析结果或仅音频路径使用的严格模式，区分“可忽略的协议事件”和“坏 data 帧”。omni 音频模式对坏数据帧调用 rememberAudioFailure，失败状态不可被后续 stop/DONE 清除；继续尽可能保留后续可解析文本，最终输出文本但不发布音频、不返回 audio_saved，并非零退出。不要未经调用方回归就把共享解析器对所有文本流改成遇到任何非 JSON 都抛错；协议允许的注释/心跳与坏媒体数据必须区分。回归使用“好音频 → 坏 JSON → 好文本/好音频 → DONE”，确认旧文件逐字节不变、文本保留、没有成功路径或临时产物泄漏。

### 附带建议：目录搜索权限

`runtime/utils/download.ts` 的 isWritableDirectory 当前只检查 W_OK。对 POSIX 目录，创建/访问子项通常还需要搜索权限 X_OK，增加 W_OK | X_OK 检查有价值，尤其应在付费请求前尽早发现静态权限错误。但本轮未复现 ACL/权限场景，也未验证 Windows 语义；这不属于以上三个已证实的误覆盖问题。建议按 P2 的预检完善项排期，可不阻塞这三项修复。即便加上 X_OK，也不能保证请求期间权限不变或磁盘不满，发布阶段错误处理仍须保留。

### 本轮验证证据

- 在临时克隆现有 `delivery-review.e2e.test.ts` 中临时追加三个复现用例，复用隔离 runner 和本地 HTTP server；没有访问真实模型服务，也没有外部付费请求。
- 命令：`vp test packages/commands/tests/e2e/delivery-review.e2e.test.ts -t 'review assessment reproduction' --maxWorkers=1`。
- 结果：3 passed、90 因名称过滤未执行，runner 总耗时 2.59s。这里 passed 表示**三个坏行为按复现断言发生**，不是修复后通过。没有重跑原有 90 项或整个项目套件。
- 临时测试改动已还原，临时脚本已删除，第三方克隆工作区干净。没有修改第三方生产代码、评论、提交 review 或推送。
- 本次只做评估并追加到此文档；未将文档提交或推送。

## E1–E3 最小修复方案与代码（按用户要求收敛）

**适用基线：`2541fcaae388d43e05726d080b792643857bd858`。** 本节针对最近确认的三个保存问题，作为前一节修复建议的具体实现。此前关于其他版本的重构建议不纳入本次补丁。

生产代码仅修改 `image/deliver-shared.ts`、`speech/generate.ts`、`omni/chat.ts` 三个文件；不修改共享 SSE 解析器、通用文件名清理函数、ledger 类型、publishFile 或 CLI 公共接口。目录搜索权限 X_OK、其他命令的路径统一、全面流 schema 校验均不搭车处理。

补丁已在**本地临时克隆**中应用并做离线验证，验证后还原；没有修改第三方远端。测试降低了引入回归的风险，但不等于可以保证所有平台、服务响应和竞争时序均无问题。

### M1. E1 图片路径：复用已经遍历过的目录，保留祖先身份

最小修改点放在 `prepareImageDelivery` 内部，紧接 `preflightDeliveryDirectory` 之后，而不是改运行时路径算法或重写 `imageDestPaths`。

该函数刚创建一个空 ledger，随后恰好调用一次目录预检。此时 `ledger.directories[0]` 就是这次预检的目录记录，尚未登记任何文件。利用其中已有的 `ancestor.lexical` 和 `ancestor.missing` 重建经过路径遍历的目录，存入 `plan.outDir`；同时更新这条目录记录的匹配路径。后续预检确定文件名、正常分配、额外图片分配都已经使用 `plan.outDir`，无需在多个路径分支重复修复。

需要同时保留的细节：

- **使用 ancestor.lexical + missing，而不是原始 flags.outDir。** runtime 已在处理 `..` 时依据真实目录遍历，不会再次出现 `link/..` 被 join 词法折叠的问题。
- **这里不是直接把整个目录替换成 ancestor.real。** 普通、不带 `..` 的目录符号链接仍可能留在 lexical 中。保留它及原始 ancestor 对象，可以继续发现链接在请求期间被改指向；直接丢弃它可能削弱已有的变更检测。
- **同步修改 directory 匹配键。** 只改 plan.outDir、不改 ledger 中用于匹配的目录路径，非 force 分支可能找不到原目录记录，从而丢失预检保护。
- **不重建 ancestor、不重新预检目录。** dev/ino/real/missing/created 等身份保持原对象；不是在请求后接受一个新的目标身份。
- **无下载路径不变。** `--no-download` 不执行目录预检，继续保留原 flags 值，也不因此创建输出目录。
- **局部不变量必须保留。** 这段代码依赖“fresh ledger、一次目录登记、还没有文件登记”。以后若函数调整为先登记多个目录或文件，需要一起修改该位置；不要把直接取第 0 项复制到任意 ledger 调用方。

为什么这是较小的补丁：不改变 `preflightDeliveryDirectory` 的返回类型，也不影响其他调用方依赖其返回原 ledger 的行为。`imageDestPaths` 的 force、无覆盖分配、额外图片命名逻辑保持原样，只消费一个与预检一致的目录。

### M2. E2 语音前缀：在已有命名校验后拒绝尾点

在 `safeOutPrefix` 返回后、dry-run 分支与输出预检/POST 之前，加 `prefix.endsWith(".")` 校验并抛 `ExitCode.USAGE`。该值已经 trim，因此 `alpha.   ` 也会被拒绝。

不改 `safeArtifactFileName`，也不改 `safeOutPrefix` 的全局规则，避免影响其他命令。正常前缀、包含内部点的 `alpha.beta`、默认随机前缀、force 的既有行为继续使用原实现。

这是明确、受限的兼容性变化：speech generate 以前接受的尾点前缀现在返回用法错误；dry-run 同样报错，不假装这是一个可以执行的计划。它既不静默去掉点，也不回退到 artifact，从而避免引入新的名称别名。校验位置早于本命令的生成 POST；本地引用文件可能已被读取/编码，这是既有流程，本补丁不为此重排输入处理或鉴权流程。

### M3. E3 Omni 音频：仅识别被忽略的坏 JSON，复用现有失败状态

保留 `parseModelStreamEvent` 及其其他调用方不动。只替换 Omni 循环中的 `if (!parsed) continue`：当音频模式遇到非空数据、共享解析器又未返回 payload 时，用局部 JSON.parse 判断是不是 JSON 语法错误；若是，调用现有 `rememberAudioFailure`，然后继续收集后续可解析文本。

这样不需要给共享解析器增加模式或重构结果类型。正常 JSON 帧仍只解析一次；仅原先被忽略的 undefined 分支做第二次语法检查。语法正确但原本不作为对象 payload 处理的 JSON 值，不在本次补丁中改成新错误，避免把语法缺陷修复扩成 schema 政策变更。

现有后续控制流已经满足其余要求：

1. `rememberAudioFailure` 只记录首个失败，不被后续 stop/DONE 清除。
2. 发布条件已有 `!audioFailure`，因此旧文件和不存在的目标都不会被这份不完整音频替换/创建。
3. 文本结果先输出，随后抛 audioFailure，所以既保留文本，又以非零状态结束，且不返回 audio_saved。
4. `--text-only` 完全跳过新增判断，沿用宽松解析行为。
5. SSE 注释心跳由底层解析器忽略；合法 usage JSON 帧继续接受；显式 `event: error` 与非法 Base64 走原错误分支。

不增加未知心跳白名单。若真实服务另有合法的非 JSON data 事件，需要先提供协议/样本再明确处理；不能因为某段数据无法解析就把它当心跳跳过。此补丁的验证覆盖标准 SSE 注释心跳，未证明支持任意自定义非 JSON data 协议。

### M4. 可直接应用的生产代码 diff

以下 diff 从临时验证过的源码改动导出，只有上述三个文件。建议先以 `git apply --check` 检查目标版本，再应用；若 head 已变化，应逐处核对上下文，不强行套用。

```diff
diff --git a/packages/commands/src/commands/image/deliver-shared.ts b/packages/commands/src/commands/image/deliver-shared.ts
index 917a13f1..61dd2a8f 100644
--- a/packages/commands/src/commands/image/deliver-shared.ts
+++ b/packages/commands/src/commands/image/deliver-shared.ts
@@ -112,6 +112,7 @@ export function prepareImageDelivery(options: {
     localize,
   });
   const ledger = createDestinationLedger();
+  let deliveryOutDir = flags.outDir;
   if (!flags.noDownload) {
     preflightDeliveryDirectory(settings, {
       outDir: flags.outDir,
@@ -119,11 +120,16 @@ export function prepareImageDelivery(options: {
       localize,
       ledger,
     });
+    // This fresh ledger has exactly one directory entry and no file entries yet.
+    // Reuse the walked path, preserving the captured ancestor identity.
+    const checkedDirectory = ledger.directories[0]!;
+    deliveryOutDir = join(checkedDirectory.ancestor.lexical, ...checkedDirectory.ancestor.missing);
+    checkedDirectory.directory = deliveryOutDir;
   }
   const plan: ImageDeliveryPlan = {
     prefix,
     explicitPrefix: (flags.outPrefix?.trim().length ?? 0) > 0,
-    outDir: flags.outDir,
+    outDir: deliveryOutDir,
     force: flags.force === true,
     noDownload: flags.noDownload === true,
     slotCount: options.knownItemCount,
diff --git a/packages/commands/src/commands/omni/chat.ts b/packages/commands/src/commands/omni/chat.ts
index ed900846..c4cc7062 100644
--- a/packages/commands/src/commands/omni/chat.ts
+++ b/packages/commands/src/commands/omni/chat.ts
@@ -662,7 +662,26 @@ export default defineCommand({
             break;
           }
           const parsed = parseModelStreamEvent(event) as unknown as StreamChunk | undefined;
-          if (!parsed) continue;
+          if (!parsed) {
+            // Keep the shared text-stream parser permissive. Only a malformed,
+            // non-empty JSON data frame invalidates this audio result.
+            if (!textOnly && event.data.trim().length > 0) {
+              try {
+                JSON.parse(event.data);
+              } catch {
+                rememberAudioFailure(
+                  new BailianError(
+                    ctx.localize({
+                      "en-US": "The audio stream contained malformed JSON data.",
+                      "zh-CN": "音频流包含无法解析的 JSON 数据。",
+                    }),
+                    ExitCode.GENERAL,
+                  ),
+                );
+              }
+            }
+            continue;
+          }

           for (const choice of parsed.choices ?? []) {
             const delta = choice.delta;
diff --git a/packages/commands/src/commands/speech/generate.ts b/packages/commands/src/commands/speech/generate.ts
index 4ba767d6..f2553a43 100644
--- a/packages/commands/src/commands/speech/generate.ts
+++ b/packages/commands/src/commands/speech/generate.ts
@@ -518,6 +518,15 @@ export default defineCommand({
       fallback: () => `audio-gen-${randomBytes(6).toString("hex")}`,
       localize: ctx.localize,
     });
+    if (prefix.endsWith(".")) {
+      throw new BailianError(
+        ctx.localize({
+          "en-US": "--out-prefix must not end with a dot.",
+          "zh-CN": "--out-prefix 不能以点结尾。",
+        }),
+        ExitCode.USAGE,
+      );
+    }

     if (dryRun) {
       const dryInput =
```

### M5. 最小回归代码及兼容性覆盖

下面的测试块追加到现有 `packages/commands/tests/e2e/delivery-review.e2e.test.ts`，复用该文件的 `directory`、`handler`、`run`、`json`、`bytes`、清理钩子及隔离环境；另在现有 node:fs import 中增加 `symlinkSync`。不要作为缺少 fixture 的独立文件直接运行。

测试使用本地 HTTP fixture 和固定字节，不生成真实音频或图片，也不请求外部模型。它们不只检查“命令没报错”，还逐字节检查不应被覆盖的文件、失败状态和请求次数。

```ts
describe("minimal save-risk fixes", () => {
  test.each([
    { force: true, relative: false },
    { force: false, relative: false },
    { force: true, relative: true },
    { force: false, relative: true },
  ])(
    "image symlink plus dotdot follows preflight (force=$force relative=$relative)",
    async ({ force, relative }) => {
      mkdirSync(join(directory, "other", "deep"), { recursive: true });
      mkdirSync(join(directory, "other", "out"));
      mkdirSync(join(directory, "out"));
      symlinkSync(join(directory, "other", "deep"), join(directory, "link"));
      const intended = join(directory, "other", "out", "fixed.png");
      const unintended = join(directory, "out", "fixed.png");
      if (force) writeFileSync(intended, "intended-old");
      writeFileSync(unintended, "unintended-old");
      handler = (request, response) => {
        if (request.url?.startsWith("/files/")) return bytes(response, "replacement");
        json(response, {
          output: { choices: [{ message: { content: [{ image: `${origin}/files/image.png` }] } }] },
        });
      };
      const result = await run([
        "image",
        "generate",
        "--model",
        "qwen-image-3.0",
        "--prompt",
        "fixture",
        "--out-dir",
        relative ? "link/../out" : `${directory}/link/../out`,
        "--out-prefix",
        "fixed",
        ...(force ? ["--force"] : []),
      ]);
      expect(result.exitCode, result.stderr).toBe(0);
      expect(readFileSync(intended, "utf8")).toBe("replacement");
      expect(readFileSync(unintended, "utf8")).toBe("unintended-old");
    },
  );

  test("image plain symlink retarget still fails closed", async () => {
    const original = join(directory, "original");
    const other = join(directory, "other");
    const alias = join(directory, "alias");
    mkdirSync(original);
    mkdirSync(other);
    symlinkSync(original, alias);
    writeFileSync(join(other, "fixed.png"), "other-old");
    handler = (request, response) => {
      if (request.url?.startsWith("/files/")) return bytes(response, "replacement");
      rmSync(alias);
      symlinkSync(other, alias);
      json(response, {
        output: { choices: [{ message: { content: [{ image: `${origin}/files/image.png` }] } }] },
      });
    };
    const result = await run([
      "image",
      "generate",
      "--model",
      "qwen-image-3.0",
      "--prompt",
      "fixture",
      "--out-dir",
      alias,
      "--out-prefix",
      "fixed",
    ]);
    expect(result.exitCode).not.toBe(0);
    expect(readFileSync(join(other, "fixed.png"), "utf8")).toBe("other-old");
    expect(existsSync(join(original, "fixed.png"))).toBe(false);
  });

  test.each(["wav", "mp3", "pcm"])(
    "speech rejects trailing-dot prefixes before POST (%s)",
    async (format) => {
      const fallback = join(directory, `artifact.${format}`);
      writeFileSync(fallback, "previous-audio");
      for (const prefix of ["alpha.", "beta.", "alpha.   "]) {
        for (const extra of [[], ["--force"], ["--dry-run"]]) {
          const result = await run([
            "speech",
            "generate",
            "--text-prompt",
            "fixture",
            "--out-dir",
            directory,
            "--out-prefix",
            prefix,
            "--format",
            format,
            ...extra,
          ]);
          expect(result.exitCode, result.stderr).toBe(2);
          expect(result.stderr).toMatch(/--out-prefix/);
          expect(readFileSync(fallback, "utf8")).toBe("previous-audio");
        }
      }
      expect(requests).toEqual([]);
    },
  );

  test("speech keeps valid inner dots and explicit force naming", async () => {
    const target = join(directory, "alpha.beta.wav");
    writeFileSync(target, "old");
    handler = (request, response) => {
      if (request.url?.startsWith("/files/")) return bytes(response, "replacement");
      json(response, { output: { audio: { url: `${origin}/files/audio.wav` } } });
    };
    const result = await run([
      "speech",
      "generate",
      "--text-prompt",
      "fixture",
      "--out-dir",
      directory,
      "--out-prefix",
      "alpha.beta",
      "--force",
    ]);
    expect(result.exitCode, result.stderr).toBe(0);
    expect(readFileSync(target, "utf8")).toBe("replacement");
  });

  test.each(["done", "stop"])("omni malformed JSON is sticky through %s", async (ending) => {
    const target = join(directory, "old.wav");
    writeFileSync(target, "previous-audio");
    const before = readdirSync(directory).sort();
    handler = (_request, response) => {
      response.writeHead(200, { "content-type": "text/event-stream" });
      const first = { choices: [{ delta: { content: "before", audio: { data: "AQID" } } }] };
      const last = {
        choices: [{ delta: { content: "after", audio: { data: "BAUG" } }, finish_reason: "stop" }],
      };
      response.end(
        `data: ${JSON.stringify(first)}\n\ndata: {broken-json\n\n` +
          `data: ${JSON.stringify(last)}\n\n` +
          (ending === "done" ? "data: [DONE]\n\n" : ""),
      );
    };
    const result = await run(["omni", "--message", "fixture", "--audio-out", target, "--force"]);
    expect(result.exitCode, result.stderr).toBe(1);
    const body = parseStdoutJson<{ content: string; audio_saved?: string }>(result.stdout);
    expect(body.content).toBe("beforeafter");
    expect(body.audio_saved).toBeUndefined();
    expect(readFileSync(target, "utf8")).toBe("previous-audio");
    expect(readdirSync(directory).sort()).toEqual(before);
  });

  test("omni text-only keeps its permissive parser", async () => {
    handler = (_request, response) => {
      response.writeHead(200, { "content-type": "text/event-stream" });
      response.end(
        'data: {"choices":[{"delta":{"content":"before"}}]}\n\n' +
          "data: {broken-json\n\n" +
          'data: {"choices":[{"delta":{"content":"after"}}]}\n\n' +
          "data: [DONE]\n\n",
      );
    };
    const result = await run(["omni", "--message", "fixture", "--text-only"]);
    expect(result.exitCode, result.stderr).toBe(0);
    expect(parseStdoutJson<{ content: string }>(result.stdout).content).toBe("beforeafter");
  });

  test("omni comments and JSON usage frames remain valid", async () => {
    const target = join(directory, "valid.wav");
    handler = (_request, response) => {
      response.writeHead(200, { "content-type": "text/event-stream" });
      response.end(
        ": keepalive\n\n" +
          'data: {"choices":[{"delta":{"content":"hello","audio":{"data":"AQID"}}}]}\n\n' +
          'data: {"choices":[],"usage":{"total_tokens":1}}\n\n' +
          "data: [DONE]\n\n",
      );
    };
    const result = await run(["omni", "--message", "fixture", "--audio-out", target]);
    expect(result.exitCode, result.stderr).toBe(0);
    expect(readFileSync(target).subarray(44)).toEqual(Buffer.from([1, 2, 3]));
  });
});
```

### M6. 验证结果与执行顺序

1. 先把上述回归断言加入原 head，确认对应坏行为能使测试失败；不要把上一轮“断言坏行为发生”的复现测试原样当作修复验收。
2. 应用 M4 三个局部改动，运行新增测试与原交付套件，并同时回归 destination-ledger、download-publish。不要为了通过测试放宽身份变更检查或 force 保护。
3. 运行格式、类型和 lint 检查。格式调整仅作用于改动文件，不进行仓库级顺带格式化。
4. 若必须拆分，可按 E1、E2、E3 分别提交；各项依赖原有基础设施，没有新公共 API 或数据库迁移。

```sh
pnpm exec vp test \
  packages/commands/tests/e2e/delivery-review.e2e.test.ts \
  packages/commands/tests/destination-ledger.test.ts \
  packages/runtime/tests/download-publish.test.ts \
  --maxWorkers=1
pnpm exec vp check
git diff --check
```

本地验证记录（macOS，Node `22.22.3`，1 worker）：

| 验证 | 结果 | 说明 |
| --- | --- | --- |
| 原 head 的既有 delivery-review 套件 | 90 passed，7.24s | 确认原基线没有已有失败 |
| 补丁 + 最终新增回归 + ledger/publish 套件 | 189 passed，8.21s | 共 3 个测试文件，包含 13 个新增用例，无跳过 |
| 原源码 + 相同 13 个新增回归 | 9 failed、4 passed，2.40s | 故障覆盖断言在原版确实失败；90 个既有用例因名称过滤未执行 |
| `vp check` | 返回 0，0 error、34 warning | 对临时补丁及首版回归执行；后续仅增加两项相对路径参数用例，重新格式化并通过上述最终测试 |
| 文档 diff 应用检查 | `git apply --check` 通过 | 从文档提取 M4，对还原后的原 head 检查，无实际应用 |
| 文档与补丁空白检查 | 通过 | `git diff --check` |

189 项与 90 项的文件范围不同，耗时不作性能前后对比。新增用例均使用既有进程内 runner，没有为参数矩阵增加 CLI 子进程；原套件中的必要子进程覆盖保持原样。临时生产源码和测试均已还原，第三方克隆工作区干净；本仓库只留下此 Markdown 文档改动，尚未提交或推送。

范围限制：这里只修复已实测的三个入口，不宣称其他命令的类似路径处理已经全部排除风险；没有顺带修复目录 X_OK 或重构全局路径策略。符号链接测试在本机 macOS 运行，未验证 Windows 链接权限/路径差异，也未运行 Bun 或真实模型服务。正式合并仍应等待项目 CI。

## 2026-12-30：d1e436805e 最新两项意见的优先级结论

核对 head `d1e436805e` 的源码；本次先判断修改必要性，未执行完整 CLI/E2E 测试。

1. **长前缀碰撞：P2 边界问题，建议修复，但不单独阻塞合并。** 直接调用当前命名函数，以 176 个 ASCII a 加 one/two 构成两个前缀，单图 `.png` 和语音 `.wav` 均得到相同文件名。force+显式前缀路径允许覆盖该文件，因此风险成立；不带 force 的自动重名逻辑通常避免覆盖。此前按数据丢失后果建议 P1 偏保守；结合超长显式前缀、截断重名、同一目录和 force 的组合条件，调整为 P2。普通短前缀不受影响，仍建议以小范围请求前校验降低误覆盖风险。它与上轮尾点问题同属不同输入映射到同一路径，本次只是发现了另一分支。最小修复优先考虑在显式前缀+force 且需要截断时，在请求前返回 USAGE，保留无 force 的自动命名；若产品必须支持长前缀，再设计稳定摘要，覆盖图片和语音两种函数。只改 delivery.ts:245 不足以覆盖语音的 safeArtifactFileName 路径。摘要可降低碰撞风险，不应宣称绝对不碰撞。
2. **图片旧 saved 字段绝对化：真实兼容性变化，建议 P2，非阻塞。** 当前 plan.outDir 保存预检后的绝对目录，legacy saved 直接返回 rows[].destPath；原来显式相对 out-dir 可在该字段保留相对形式。绝对路径本身仍可打开同一文件，并非所有脚本都被破坏；真正受影响的是依赖相对形式进行字符串拼接、快照对比或序列化的消费者。若项目要求旧字段严格兼容，可分别保存展示目录和实际交付目录，只在 legacy saved 层恢复表达，不改变 publish/ledger 的安全路径。对 symlink+.. 场景，展示路径必须仍指向实际保存文件，不能盲目拼回旧词法路径。

长前缀强制保存可用小范围校验顺手修复，无须单独因此阻塞整个 PR；路径回显按兼容性承诺决定是否同批补齐。已修复的三项没有理由回退，也不需要为这两点扩大原子发布或全局路径架构。以上是必要性评估，不是新的代码补丁。命名碰撞有函数实测证据，路径回显为调用链静态核对；未验证真实用户脚本。本次结论集中记录在原文档，不涉及第三方仓库代码修改。

## 长前缀强制保存：最小修复方案（2026-12-30）

适用基线：`d1e436805e`。本节只解决“两个不同的显式长前缀截断后，在 force 模式下互相覆盖”，不包含旧 saved 字段回显、目录权限或其他命名重构。以下代码为待实施方案，未作为生产补丁应用或跑完整回归。

### 1. 选择：拒绝有损截断，不引入摘要命名

只在同时满足以下条件时，生成请求前返回 USAGE：

- 用户明确指定了非空 out-prefix；
- 开启 force，且本次需要下载保存；
- **完整前缀与实际后缀合计超过当前 180 字节的文件名上限**。

无 force 继续使用现有截断和唯一名称分配；短前缀的覆盖行为不变；缺省生成的前缀不受新限制；图片 async 忽略保存参数的既有规则不变。不要将全局 safeOutPrefix 改为拒绝所有长输入，也不要修改 safeArtifactFileName / safePrefixedArtifactFileName 的已有输出。

明确告诉用户缩短前缀或去掉 force，不能自动截短、去掉字符或悄悄加随机后缀。此方案不会引入新的文件名映射、摘要算法或兼容迁移，适合本 PR 的最小修复目标。

### 2. 文件名预算必须按实际后缀计算

| 场景 | 实际后缀示例 | 前缀最大 UTF-8 字节数 |
| --- | --- | --- |
| 单图 | .png | 176 |
| 两张至 999 张中的最长序号 | _002.png / _999.png | 172 |
| 1000 张 | _1000.png | 171 |
| 语音 WAV / MP3 / PCM | .wav / .mp3 / .pcm | 176 |

用 Buffer.byteLength(value, "utf8")，不要用字符串 length；汉字和 emoji 会占多个字节。正好等于上限的名字应允许，不要误用 >=。图片不能固定使用 176，因为批次序号也占预算。

### 3. shared/delivery.ts：增加一个纯校验 helper

复用同文件已有的 SAFE_ARTIFACT_NAME_MAX、BailianError、ExitCode、Localize，不导出上限常量，不改现有命名函数。

```ts
export function assertForcedPrefixFits(
  prefix: string,
  suffix: string,
  options: {
    force?: boolean;
    explicitPrefix: boolean;
    noDownload?: boolean;
    localize: Localize;
  },
): void {
  if (!options.force || !options.explicitPrefix || options.noDownload) return;
  if (Buffer.byteLength(prefix + suffix, "utf8") <= SAFE_ARTIFACT_NAME_MAX) return;

  const prefixLimit = Math.max(
    0,
    SAFE_ARTIFACT_NAME_MAX - Buffer.byteLength(suffix, "utf8"),
  );
  throw new BailianError(
    options.localize({
      "en-US":
        `--out-prefix is too long for --force (maximum ${prefixLimit} UTF-8 bytes ` +
        `with suffix ${suffix}). Shorten the prefix or omit --force to use a unique filename.`,
      "zh-CN":
        `--force 模式下 --out-prefix 过长（后缀 ${suffix} 下最多 ${prefixLimit} 个 UTF-8 字节）。` +
        "请缩短前缀，或去掉 --force 以使用不覆盖已有文件的自动命名。",
    }),
    ExitCode.USAGE,
  );
}
```

传入 safeOutPrefix 校验后的完整 prefix，必须发生在任何截断之前；传入截断后的 fileName 再检查长度永远不会失败。helper 的 noDownload 分支仅用于隔离职责，原有 force/no-download 参数互斥校验不能因此删除。

### 4. 图片：在纯校验入口和正式预检入口复用同一规则

文件：`image/deliver-shared.ts`。导入 assertForcedPrefixFits。

先把原 imageFileName 使用的后缀提取为一个小函数，避免“校验按一种序号宽度、实际保存按另一种宽度”：

```ts
function imageFileSuffix(index: number, count: number): string {
  return count > 1 ? `_${String(index + 1).padStart(3, "0")}.png` : ".png";
}

function imageFileName(prefix: string, index: number, count: number): string {
  return safePrefixedArtifactFileName(prefix, imageFileSuffix(index, count));
}

function assertImageForcedPrefixFits(
  prefix: string,
  flags: {
    outPrefix?: string;
    force?: boolean;
    noDownload?: boolean;
  },
  knownItemCount: number,
  localize: Localize,
): void {
  // Counts come from the command's already validated n/concurrency values.
  const count = Math.max(1, knownItemCount);
  assertForcedPrefixFits(prefix, imageFileSuffix(count - 1, count), {
    force: flags.force,
    explicitPrefix: (flags.outPrefix?.trim().length ?? 0) > 0,
    noDownload: flags.noDownload,
    localize,
  });
}
```

在 `prepareImageDelivery` 的 `safeOutPrefix(...)` 之后、`createDestinationLedger()` 之前加入：

```ts
assertImageForcedPrefixFits(prefix, flags, options.knownItemCount ?? 1, localize);
```

这会在目录预检、上传、生成之前拒绝不安全命名，不改变已修复的预检目录逻辑。当前生产调用方都提供 knownItemCount；不要在调用方遗漏计数后依赖默认 1 来验证多图输出。

`validateImageDeliveryPrefix` 也需要相同检查，否则 dry-run 仍可能接受正式执行会失败的计划。给它的 options 增加 `knownItemCount?: number`，把末尾直接 return safeOutPrefix 改为：

```ts
const prefix = safeOutPrefix(options.flags.outPrefix, {
  fallback: options.defaultPrefix,
  localize: options.localize,
});
assertImageForcedPrefixFits(
  prefix,
  options.flags,
  options.knownItemCount ?? 1,
  options.localize,
);
return prefix;
```

**四处 dry-run 调用必须同步传入正式执行使用的计数：**

| 入口 | knownItemCount |
| --- | --- |
| image generate，普通路由 | 与其 prepareImageDelivery 调用一致，即图片数乘并发数 |
| image generate，MCP 路由 | `(flags.n ?? 1) * concurrent` |
| image edit，普通路由 | `(flags.n ?? 1) * getConcurrency(flags)` |
| image edit，MCP 路由 | `concurrent`，与该路由现有正式预检保持一致 |

这里的“count”是现有预留文件槽数量，不是临时从返回结果重新猜测的数量。服务返回超出预留槽的额外图片，当前代码走额外唯一名称分配，且只有 reservedPath 才允许 force；保留该规则，不允许额外图片借 force 覆盖旧文件。

若将来新增调用方无法预知数量，至少应在真正分配可覆盖路径前再做实际后缀预算检查，不能将未知数量永远当成 1。本次只覆盖当前已知计数的正式入口，不新增未知数量协议或改变已有 slot 规则。

### 5. 语音：必须单独接入，不能只修图片命名函数

文件：`speech/generate.ts`。从 shared/delivery.ts 导入 assertForcedPrefixFits。

在已有的 `prefix.endsWith(".")` 拒绝分支之后、`if (dryRun)` 之前加入以下代码。此时 format 已经由原参数逻辑确定为 wav/mp3/pcm，prefix 仍未截断。

```ts
assertForcedPrefixFits(prefix, `.${format}`, {
  force: flags.force,
  explicitPrefix: (flags.outPrefix?.trim().length ?? 0) > 0,
  noDownload: flags.noDownload,
  localize: ctx.localize,
});
```

后面的 `safeArtifactFileName(`${prefix}.${format}`)`、预检 ledger、POST、publish 均不修改。已有尾点拒绝继续生效；内部点如 alpha.beta 仍合法。不要把本次改动扩大为“所有含点的前缀都禁止”。

### 6. 回归测试：证明旧文件不变，而且没有付费请求

在 `delivery.test.ts` 为 helper 增加边界单测，在 `delivery-review.e2e.test.ts` 复用本地 HTTP fixture 和隔离 runner 验证实际入口。此前测试基建可直接复用，不引入真实服务调用。

helper 单测示例（增加相应 import；localize 使用该文件已有变量）：

```ts
test("force refuses a lossy explicit prefix but accepts the byte boundary", () => {
  const options = { force: true, explicitPrefix: true, localize };
  expect(() => assertForcedPrefixFits("a".repeat(176), ".png", options)).not.toThrow();
  expect(() => assertForcedPrefixFits("a".repeat(177), ".png", options)).toThrow(
    expect.objectContaining({ exitCode: ExitCode.USAGE }),
  );
  expect(() => assertForcedPrefixFits("a".repeat(172), "_002.png", options)).not.toThrow();
  expect(() => assertForcedPrefixFits("a".repeat(173), "_002.png", options)).toThrow();
  expect(() => assertForcedPrefixFits("a".repeat(171), "_1000.png", options)).not.toThrow();
  expect(() => assertForcedPrefixFits("a".repeat(172), "_1000.png", options)).toThrow();

  expect(() => assertForcedPrefixFits("图".repeat(58) + "ab", ".wav", options)).not.toThrow();
  expect(() => assertForcedPrefixFits("图".repeat(59), ".wav", options)).toThrow();
  expect(() => assertForcedPrefixFits("😀".repeat(44), ".wav", options)).not.toThrow();
  expect(() => assertForcedPrefixFits("😀".repeat(44) + "a", ".wav", options)).toThrow();

  const longPrefix = "a".repeat(200);
  expect(() => assertForcedPrefixFits(longPrefix, ".png", { ...options, force: false })).not.toThrow();
  expect(() => assertForcedPrefixFits(longPrefix, ".png", { ...options, explicitPrefix: false })).not.toThrow();
  expect(() => assertForcedPrefixFits(longPrefix, ".png", { ...options, noDownload: true })).not.toThrow();
});
```

必需的 CLI 覆盖：

| 场景 | 必须断言 |
| --- | --- |
| 单图：176 个 a 加 one/two，分别 force | 两次 USAGE；POST=0；预先放在截断目标名的旧文件内容不变 |
| 语音：同样两个前缀，分别 wav/mp3/pcm + force | 三种格式均拒绝；不能只有图片修好；POST=0 |
| 图片多槽边界 | 172 字节 + _001.png 允许；173 字节拒绝，旧预留目标不被覆盖 |
| 中文/emoji 前缀 | 按 UTF-8 字节断言，不按 JS 字符串长度 |
| 同一个长前缀，无 force，连续执行两次 | 均可保存，路径不同，先前文件字节不变 |
| 合法短前缀 + force | 仍允许替换预检时存在的同名文件；目标身份变更后仍拒绝 |
| 正常内部点与已禁止尾点 | alpha.beta 保持正常，alpha. 继续请求前拒绝 |
| 普通/MCP 的 generate/edit dry-run | 计数与正式执行一致，超限返回 USAGE，零请求、零目录创建 |
| 图片 async 路径 | 既有忽略保存参数语义不变，不把保存预算校验放进异步提交路径 |
| 超额图片返回 | 额外项仍无覆盖分配，不能因为 force 成为可覆盖项 |

已有长前缀+force 的成功测试需要调整，而不是直接删除：本方案刻意将这类请求改成 USAGE。可将原成功案例的 prefix 缩短到合法字节边界，继续检验批内序号不碰撞；另外增加超限拒绝与零请求断言。无 force 的长名称截断测试继续保留。

### 7. 实施范围与验收

生产代码预计涉及 `shared/delivery.ts`、`image/deliver-shared.ts`、`speech/generate.ts`，以及 generate/edit 文件中 dry-run 调用的计数参数。增加一个校验函数和一个图片后缀小函数，不修改任何已有目标文件名的算法、摘要或发布语义。

建议先跑 helper 单测，再跑 image/speech 及交付契约套件；最后执行 `vp check` 和 `git diff --check`。回归成功的标准是“有损强制命名请求提前失败、未发生成请求、旧文件不变”，不能只是看到错误提示。不要改成先请求后报错，也不要把保护器静默降级为非 force 保存。

本节仅为文档方案，未应用这些新代码或执行所列回归。上一节 189 项通过属于此前三个保存问题的补丁验证，不适用于本节长前缀方案。若后续要求支持长前缀+force，应另行设计包含稳定摘要的命名规则；不要在这次最小修复中同时落地两套策略。
