# PR #357 审查：新增 `bl embedding create` 与 `bl rerank`

> 日期：2026-11-30 · 审查对象：第三方仓库 PR #357「Add embedding create and rerank commands」（分支 `feat/embedding-create-and-rerank`，head `ba1a0010`，1 个提交）· 基线：main `5ef7a89a`（merge-base 即 main 最新提交，无冲突）· 对照：本仓库 [embedding-rerank-implementation-plan.md](embedding-rerank-implementation-plan.md) · 状态：讨论稿（mock 实测，**未用真实 API Key 验证**）

## 结论

**可以合入，建议先修 P1–P3 三条中级问题。** 整体实现干净，测试和生成产物都齐全：

- PR 自带的 32 个单测和 e2e 全部通过；`vp check` 在新增文件上没有错误或警告；运行 `pnpm sync:skill-assets` 后没有额外 diff，说明 reference 文件是生成的，不是手改的。
- 遥测白名单 `PARAM_ALLOWLIST` 没有改动，`text`、`query`、`document`、`instruct` 这些用户原文不会被上报。
- Data URI 在 dry-run 里做了脱敏；`--documents-file` 里的相对路径按文件所在目录解析；视频只接受 URL。这些和本仓库计划一致。

主要问题有三类：

1. **文本向量走 OpenAI 兼容接口**，因此用不了 `text_type`、`instruct` 和稀疏向量（P1）。
2. **`--out` 的处理**：请求完成后才检查文件能不能写，写失败时已计费的结果会丢失（P2）；传了 `--out` 后，stdout 照样输出完整向量（P3）。
3. **多模态能力表有误**：两个 2026-03-06 快照版的上限写成了"无限"，图片大小写成 3MB（P4）。

| # | 级别 | 问题 | 位置 | 建议 |
| --- | --- | --- | --- | --- |
| P1 | 中 | 文本向量走 `/compatible-mode/v1/embeddings`，不支持 `text_type`、`instruct`、`dense&sparse`；`qwen3.7-text-embedding(-flash)` 在兼容接口上是否可用也没有验证 | `core/src/client/embedding-routes.ts`（`kind: "compatible-text"`）、`core/src/client/endpoints.ts` `embeddingPath()` | 改走 DashScope 原生 `text-embedding` 接口；或者至少用真实 Key 验证 qwen3.7 在兼容接口上可用，并在 notes 里写明不支持的能力 |
| P2 | 中 | `--out` 在请求完成之后才写文件；路径写不了时报错退出，**已计费的响应直接丢失** | `commands/src/commands/embedding/create.ts:188-207, 334-337, 392-395` | 发请求前先检查路径；写失败时把结果照常输出到 stdout，只给一条 warning |
| P3 | 中 | 传了 `--out` 后，JSON stdout 仍然输出完整向量（1 条 1024 维就有 14.5KB；20 条 2560 维约 1MB），Agent 的上下文会被撑满 | `create.ts:339, 397` | 有 `--out` 时，stdout 只输出 `count`、`dimensions`、`usage`、`request_id`、`saved` |
| P4 | 中 | 能力表有误：`tongyi-embedding-vision-plus/flash-2026-03-06` 的元素数、图片数、视频数都写成 `Infinity`，实际文档上限分别是 20、64、8；图片大小写成 3MB，文档是建议 ≤5MB、最大 10MB | `embedding-routes.ts` 中两个快照版条目 | 按 §P4 修正，并补单测 |
| P5 | 低 | `qwen2.5-vl-embedding` 传 `--fuse true` 时，CLI 会发出 `enable_fusion: true`，但文档只说 qwen3-vl 支持这个参数 | `create.ts:356-359`，`fusion: "always"` 分支 | `always` 模式下不发 `enable_fusion` |
| P6 | 低 | `--text` 会被静默 `trim()`，向量化的内容和用户输入不一致 | `create.ts:98-114` | 只用 trim 后的值判断是否为空，发送时保留原文 |
| P7 | 低 | dry-run 不检查本地图片是否存在、大小是否超限（两个命令都是），预览通过但真正执行会失败 | `create.ts:130-134`、`rerank.ts:208` | dry-run 也调用 `existsSync` 和 `statSync` 做检查，只跳过编码 |
| P8 | 低 | 未知模型 ID 在本地直接报错（两个命令都是），新模型上线后必须发版才能用 | `embedding-routes.ts` `resolveEmbeddingRoute`、`rerank.ts` `lookupModel` | 未知模型给 warning 后透传；路由用 `--api compatible|native` 或按名称前缀猜测 |
| P9 | 低 | `rerank` 的 text 输出只有 `#index score`，没有文档预览；只有加 `--return-documents true` 才有预览，而 `qwen3.7-text-rerank` 不支持这个参数，CLI 也没拦 | `rerank.ts:416-425, 604` | 按 `index` 从本地输入回填文档预览；qwen3.7 传 `--return-documents` 时给出提示 |
| P10 | 低 | 有图片或视频时默认用 `qwen3-vl-embedding`，它只在北京地域可用，国际站用户不指定 `--model` 会直接失败 | `embedding-routes.ts` `DEFAULT_MULTIMODAL_EMBEDDING_MODEL` | 产品决定；至少在报错或 notes 里提示国际站用 `tongyi-embedding-vision-plus` |
| P11 | 待验证 | `qwen3-vl-rerank` 按文本、图片、视频分别检查上限，混合时（100 文本 + 40 图）本地放行，服务端怎么算未知 | `rerank.ts:348-365` | 用真实 Key 测一次 |
| P12 | 建议 | 两个命令重复实现了 `usageError`、`isHttpUrl`、`isDataUri`、本地图片校验；embedding 的能力表放在 core，rerank 的能力表却放在 commands；`!Number.isFinite` 和 `Number.isInteger` 的判断重复 | `create.ts`、`rerank.ts` | 抽到 core 的公共模块里（比如 `media-input.ts`），rerank 的能力表也移到 core |

## 审查方法

- 在本地临时目录克隆第三方仓库，`git fetch origin pull/357/head`，逐个文件阅读 diff（20 个文件，+2938/−49）。
- 运行 `pnpm vp test packages/core/tests/embedding-routes.test.ts packages/commands/tests/e2e/embedding-create.e2e.test.ts packages/commands/tests/e2e/rerank.e2e.test.ts`：3 个文件、32 个用例全部通过。
- `pnpm vp check`：全仓 0 个错误、9 个警告，都不在本 PR 改动的文件里。
- `pnpm sync:skill-assets`：没有产生 diff。
- 起了一个本地 mock server（`DASHSCOPE_BASE_URL=http://127.0.0.1:18765`），用 `tsx src/main.ts` 跑真实 CLI，记录每次收到的请求体，复现了 P2、P3、P4、P5、P6、P7、P9、P11。
- **没有做**：没有用真实 API Key 调用，所以 P1（兼容接口能否用 qwen3.7）、P5（服务端怎么处理多余参数）、P10、P11 的服务端行为都没有验证。没有看 CI（PR 页面未显示检查结果）。
- PR 目前没有 review 和评论。临时目录和 mock 脚本用完已删除。

## 逐条说明

### P1 文本向量走兼容接口，功能受限

`resolveEmbeddingRoute` 把所有文本模型（v1–v4、qwen3.7 系列）都标成 `compatible-text`，请求发到 `/compatible-mode/v1/embeddings`，请求体是 `{model, input: string[], dimensions, encoding_format: "float"}`。

问题：

- OpenAI 兼容接口不支持 `text_type`（query / document）和 `instruct`，而这两个参数是检索场景的关键：非对称检索时 query 侧要用 `text_type=query`。
- 稀疏向量（`output_type=dense&sparse`）只有原生接口支持。
- 本仓库计划 D1 已经分析过，建议三个接口都走原生接口。PR 的文本向量偏离了这个方案，但 PR 描述没有说明原因。
- `qwen3.7-text-embedding` 和 `qwen3.7-text-embedding-flash` 能不能走兼容接口，PR 里没有实测证据。live e2e 默认跳过，也只测默认的 v4。

建议（二选一）：

1. 改走原生接口 `POST /api/v1/services/embeddings/text-embedding/text-embedding`，请求体 `{model, input: {texts}, parameters: {dimension, text_type, instruct, output_type}}`，再加 `--text-type`、`--instruct`、`--output-type dense|sparse|both` 三个参数，校验规则见计划 §4.1、P-T2、P-T5。
2. 如果这期先不改，至少在 notes 里写清楚"不支持 text_type、instruct、稀疏向量"，并用真实 Key 跑一次 qwen3.7。

### P2 `--out` 写失败时，已计费的结果丢失

复现（mock server，`afile` 是一个普通文件）：

```bash
touch afile
bl embedding create --text hi --out ./afile/x.json --output json
```

结果：mock server 收到了 1 次请求（已计费），CLI 输出：

```text
{"error":{"code":1,"message":"Failed to write --out file \"…/afile/x.json\": EEXIST: file already exists, mkdir '…/afile'"}}
```

响应没有输出到 stdout，向量全部丢失。

解决方案：

```ts
// 在 run() 开头、发请求之前
const outPath = flags.out as string | undefined;
if (outPath) assertWritableOutPath(outPath, localize); // 目录不存在时创建；路径已存在且是目录、父路径是文件、不可写都报 USAGE

// 写文件时失败不再 throw：
try {
  saved = writeResponseFile(outPath, response);
} catch (error) {
  ctx.output.warn(`Failed to write --out (${reason}); printing the response to stdout instead.`);
  // 继续按没传 --out 的方式输出完整响应
}
```

### P3 传了 `--out`，stdout 仍然输出完整向量

复现：

```bash
bl embedding create --text hi --out ./out/v.json --output json | wc -c
```

结果是 14593 字节（mock 返回 1 条 1024 维向量）。`create.ts:339` 的 `{ ...response, saved }` 把完整响应和 `saved` 一起输出。按文档的最大规模（20 条 × 2560 维）估算，stdout 大约 1MB。Agent 用 `--out` 本来就是为了避免这个。

解决方案：

```ts
const result = saved
  ? {
      model: route.model,
      count: embeddingCount(response),
      dimensions: dimensions ?? embeddingDimensions(response),
      usage: response.usage,
      request_id: response.request_id,
      saved,
    }
  : response;
```

同时在 notes 里写一句："传 `--out` 时 stdout 只输出摘要"。e2e 补一条：传 `--out` 时，stdout 里没有 `embedding` 字段。

### P4 多模态能力表与文档不符

| 模型 | PR 的值 | 文档（本仓库计划 §5.2，2026-11-24 抓取） |
| --- | --- | --- |
| `tongyi-embedding-vision-plus-2026-03-06` / `-flash-2026-03-06` | `maxTexts`、`maxImages`、`maxVideos` 都是 `Infinity`，没有 `maxTotal`；`maxImageBytes` 是 3MB | 共 20 个元素，图片 ≤64，视频 ≤8；图片建议 ≤5MB，最大 10MB |
| `tongyi-embedding-vision-plus` / `-flash` | 都是 `Infinity` | 不限元素数，只受 token 上限约束（PR 写对了） |

复现：`--model tongyi-embedding-vision-plus-2026-03-06` 加 30 个 `--text`，本地没有拦截，mock 收到了请求。

解决方案：

```ts
{
  model: "tongyi-embedding-vision-plus-2026-03-06",
  ...,
  maxTexts: 20, maxImages: 64, maxVideos: 8, maxTotal: 20,
  maxImageBytes: 10 * MB,
}
```

flash 快照版同样修改。另外，快照版的融合是"把多种模态放进同一个 content 对象"。PR 把它们标成了 `fusion: "none"`，`--fuse` 会被拒绝，这样做没有错，但 notes 里应该写明"快照版暂不支持融合"，免得用户以为这些模型本身没有融合能力。

### P5 `qwen2.5-vl-embedding` 传 `--fuse true` 时会发出 `enable_fusion`

复现结果（mock 收到的请求体）：

```json
{"model":"qwen2.5-vl-embedding","input":{"contents":[{"text":"a"}]},"parameters":{"enable_fusion":true}}
```

这个模型本来就总是返回融合向量，文档没说它接受 `enable_fusion`。服务端可能忽略这个参数，也可能返回 400（未验证）。

解决方案：

```ts
const parameters = stripUndefined({
  dimension: dimensions,
  enable_fusion: route.spec.fusion === "optional" ? fuse : undefined,
});
```

### P6 `--text` 被静默 trim

`nonEmptyStrings` 返回的是 trim 后的值，`--text "  hello  "` 实际发出去的是 `"hello"`（mock 请求体已确认）。前后空白也会影响向量，CLI 不应该替用户改输入。`--image`、`--video` 可以继续 trim，因为它们是路径或 URL。

解决方案：`--text` 只用 `value.trim()` 判断是否为空，返回原值 `value`。

`rerank` 也有类似的不一致：`--query` 会被 trim（`rerank.ts:599`），`--document` 却不会，建议统一成都不 trim。

### P7 dry-run 不校验本地图片

复现：

```bash
bl embedding create --image ./nope.png --dry-run --output json
bl rerank --model qwen3-vl-rerank --query q --documents-file docs.json --dry-run   # docs.json 里有 {"image":"missing.png"}
```

两条命令都返回 0，请求体里是 `<local-image:pending-encode>`。去掉 `--dry-run` 后，同样的输入会报 `Image file not found`。Agent 通常先用 dry-run 预检，这样的结果会误导它。

解决方案：dry-run 分支也跑 `existsSync`、`statSync` 和大小检查，只跳过 `imageFileToDataUri`。这些检查只读文件，没有副作用。

### P8 未知模型直接报错

PR 描述说这是有意的设计（"no prefix guessing"），但代价是：百炼上线新的向量或重排序模型后，用户必须等 CLI 发版才能用，其他命令（例如 `text chat`）都没有这个限制。

建议：

- rerank：只有一个端点，未知模型直接透传，给一条 warning："未知模型，未做本地校验"。
- embedding：有两个端点，可以加 `--api text|multimodal` 显式指定，没指定时按有没有媒体输入来选；同样给 warning，不报错。

如果维护者坚持现在的做法，至少在报错信息里给出可用模型列表（rerank 已经给了，embedding 还没有）。

### P9 rerank 的 text 输出没有文档内容

复现：

```bash
bl rerank --query q --document "白天的田野" --document "霓虹街道与夜空" --output text
```

```text
#1  score=0.9
#0  score=0.1
```

用户只能看到下标，不知道对应的是哪条文档。PR 的思路是让用户加 `--return-documents true`，但：

- `qwen3.7-text-rerank` 不支持 `return_documents`（计划 §2.3），CLI 却照样发出这个参数（已在 mock 确认）。
- 本地已经有全部文档，没必要让服务端再传一遍。

解决方案：text 模式按 `item.index` 从本地 `documents` 取预览（图片显示路径或 URL，Data URI 脱敏）。JSON 模式可以保持原样，不改服务端返回的结构。`--model qwen3.7-text-rerank` 加 `--return-documents true` 时输出一条 warning。

### P10 默认多模态模型只在北京可用

`qwen3-vl-embedding` 只在北京地域上线。国际站用户（base URL 是 `dashscope-intl`）传了图片又没指定 `--model` 时，请求会失败。计划 D8 和 Q2 讨论过这个取舍。

建议：保留默认值也可以，但服务端报"模型不存在"时，补一句提示："国际站请用 `--model tongyi-embedding-vision-plus`"。

### P11 qwen3-vl-rerank 混合模态的上限

文档写的是"文本 100 / 图片 40 / 视频 4，因类型而异"。PR 按类型分别检查。实测 100 条文本加 40 张图片能在本地通过。服务端对混合输入的上限怎么算，需要用真实 Key 验证。如果服务端更严格，在本地给出明确报错会更友好。

### P12 代码组织

- `create.ts` 和 `rerank.ts` 各自实现了一遍 `usageError`、`isHttpUrl`、`isDataUri`、`isLocalPathCandidate`，以及"本地图片 → 检查大小 → 转 Data URI"。建议抽到 core（比如 `files/media-input.ts`），两个命令共用。
- embedding 的模型能力表在 `core/src/client/embedding-routes.ts`，rerank 的却写在 `commands/src/commands/rerank.ts`，位置不一致。
- `!Number.isInteger(n) || n <= 0 || !Number.isFinite(n)`：`Number.isInteger` 已经排除了 `Infinity` 和 `NaN`，后面的 `isFinite` 多余。
- 文件位置：`rerank.ts` 放在 `commands/` 根目录，而本仓库计划和 `decision` 命令都用子目录。这条不影响功能。

## 和本仓库计划的差异（供讨论）

| 项目 | 计划 | PR | 评价 |
| --- | --- | --- | --- |
| 命令结构 | `embedding text` + `embedding multimodal` + `rerank` | `embedding create`（按有没有媒体自动路由）+ `rerank` | 可以接受，参数更少；代价是文本专属参数（P1）不好加 |
| 文本向量协议 | 原生接口 | 兼容接口 | 见 P1 |
| 自动分批 | 文本向量自动分批 | 不分批，超过上限在本地报错 | 可以接受，notes 里已写"不会自动分批" |
| 默认模型 | `qwen3.7-text-embedding` / `tongyi-embedding-vision-plus` / `qwen3.7-text-rerank` | `text-embedding-v4` / `qwen3-vl-embedding` / `qwen3-rerank` | 产品决定，见 P10 |
| 文档回填 | 本地回填，不发 `return_documents` | 透传 `--return-documents` | 见 P9 |
| 未知模型 | warning 后透传 | 报错 | 见 P8 |
| `--documents-file` | 支持 txt、jsonl、json | 只支持 JSON 数组 | 可以接受，help 里已经写明 |
| CHANGELOG | 在"新增"下写 3 条 | 没有改 | 这个仓库的 CHANGELOG 在发版时统一写，PR 里不用改 |
