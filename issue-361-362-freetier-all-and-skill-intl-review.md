# Issue #361 / #362 审查：`usage freetier --all` 只处理 2 个模型；国际站 `skill list` 404、`skill update` 静默空跑

> 日期：2026-12-02 · 审查对象：第三方仓库 Issue #361、#362（作者均为 `tigreton`，2026-12-01 提交，截至审查时无评论、无关联 PR）· 代码基线：main `8a309162`（2026-12-02，v2.16.0 之后），对比 v2.14.0（`5ef7a89a`）、v2.12.0 · 状态：讨论稿

## 结论

两个 Issue **都是真实 bug**，都已在本地用真实代码复现。复现结果与 Issue 中的输出一致。

- **#361**：`bl usage freetier --all` 的目标列表取的是**全部模型目录**（`fetchAllModels`），不是“有免费额度的模型”；而命令自 v2.9.0 起遇到第一个失败就停止（fail-fast）。目录里第 2 个模型 `qwen3.8-max` 没有免费额度，服务端返回 `TRAIN_UNSUPPORT_B`，后面的模型都没有执行。报告者猜测的“`--all` 和 `usage free --all` 用的模型来源不同”是对的。
- **#362**：分三个问题。
  1. `skill list` 在 2.14.0 起默认走云端目录 `GET {baseUrl}/api/v1/skills`。国际站返回 404，CLI 没有提示，只报 `HTTP 404`。国际站是否确实没有这个接口，**本环境访问不了 DashScope，无法验证**，但 CLI 对 404 没有任何降级或提示，这一点确定。
  2. `skill update` 在 2.14.0 起不带参数时只更新云端安装的 Skill。报告者的 Skill 是公开 OSS 源，于是空跑，退出码 0，没有任何提示。这是 CHANGELOG 里写明的破坏性变更，但没有提示就是 bug。
  3. 即使用 `skill update --all`（`bl update` 内部就是这么调用的），**不在 bl 安装记录里的 Skill（例如通过 `npx skills add` 安装的）也不会被更新**，同样空跑、退出码 0；`bl update` 却打印“✓ Agent skill updated”。`skill list --source oss` 能看到这些 Skill，状态为 `untracked`。

| # | 级别 | 问题 | 位置 | 建议 |
| --- | --- | --- | --- | --- |
| A1 | 高 | `freetier --all` 目标列表是全部模型目录，包含没有免费额度的模型 | `packages/commands/src/commands/usage/freetier.ts:132-134` | 与 `usage free` 一致：先查额度，只取 `quotaStatus === "VALID" && quotaInitTotal > 0` 的模型 |
| A2 | 高 | 遇到第一个失败就 `break`，`--all` 下一个不支持的模型就能挡住后面所有模型 | `freetier.ts:229`、`:248`、`:261` | `--all` 下改为逐个执行、汇总失败；`--model` 显式列表可保留 fail-fast |
| A3 | 中（疑似） | `--off --all` 用全部模型目录查自动停止状态，可能超过状态接口的批量上限 | `freetier.ts:143-148` | 同 A1，只查有额度的模型；或分批查询 |
| B1 | 中 | `skill list` 默认云端目录，国际站 404 时只报 `HTTP 404`，不提示改用 `--source oss` | `packages/commands/src/commands/skill/catalog.ts:29-37`、`targets.ts:74-78` | 404 时给出明确提示；国际站默认 OSS，或云端 404 时自动回退 |
| B2 | 中 | `skill update` 默认只处理云端安装，有 OSS 安装时空跑、退出码 0、不提示 | `skill/update.ts`、`targets.ts:167-177` | 空结果且存在其他来源的安装时，输出 warning 和正确的命令 |
| B3 | 高 | `skill update --all` 不处理未登记（`untracked`）的 Skill，空跑、退出码 0 | `skill/registry-lifecycle.ts:101-107` | 至少把同名 `untracked` Skill 列为 `skipped` 并提示接管方法；或在确认后接管更新 |
| B4 | 中 | `bl update` 只看子进程退出码，子命令什么都没更新也打印“✓ Agent skill updated” | `packages/commands/src/commands/update.ts:104-109` | 解析子命令结果，按 `summary` 输出“已更新 N 个 / 没有可更新的 Skill / 发现 N 个未登记的 Skill” |
| B5 | 待确认 | `bl update` 期间 Windows 输出“El sistema no puede encontrar la ruta especificada.” | `update.ts:30`（`spawnSync(..., { shell: true })`） | 需要 Windows 复现；见下文 |

## Issue 内容

两个 Issue 的环境相同：`bl 2.14.0`（刚从 2.12.0 通过 `bl update` 升级），已安装的 Skill 为 2.12.0，Node v24.21.0，Windows 10（19045）x64 + Git Bash，国际站（控制台 ap-southeast-1），通过 Qoder Agent 调用，每次必现。

### #361

```
bl usage free --all --output json      # 20 个有免费额度的模型，全部 autoStop:false
bl usage freetier --all --yes --output json
```

- 期望：对 `usage free --all` 列出的 20 个模型都开启自动停止。
- 实际：只尝试了 `qwen4-max`（成功）和 `qwen3.8-max`（失败，`TRAIN_UNSUPPORT_B`，该模型没有免费额度），其余 19 个仍为 `autoStop:false`，退出码 1。
- 用 `--model` 逐个列出 18 个模型，18/18 成功，最终 20/20 为 `autoStop:true`。

### #362

```
bl skill list --verbose --output json     # GET https://dashscope-intl.aliyuncs.com/api/v1/skills?... → 404，退出码 1
bl skill update --verbose --output json   # 退出码 0，results 为空，没有 HTTP 请求
```

- `~/.agents/skills`、`~/.qoder/skills` 下的 `SKILL.md` 仍为 `metadata.version: 2.12.0`。
- `bl update`（npm 渠道，Windows）在“Updating agent skill… ✓ Agent skill updated.”之前输出了一行“El sistema no puede encontrar la ruta especificada.”（“系统找不到指定的路径”）。

## A. Issue #361：`usage freetier --all`

### 原因

`usage free --all` 和 `usage freetier --all` 取模型的方式不同：

```ts
// usage/free.ts:129-131 —— 只保留有效且有初始额度的模型
let quotas = modelFlag
  ? allQuotas
  : allQuotas.filter((quota) => quota.quotaStatus === "VALID" && quota.quotaInitTotal > 0);
```

```ts
// usage/freetier.ts:132-134 —— 直接取全部模型目录
if (!modelFlag) {
  models = (await fetchAllModels(ctx.client)).map((model) => model.name);
}
```

然后逐个调用 `batchActivateFreeTierOnly`，遇到失败就停：

```ts
// freetier.ts:233-248
if (failureModels.length > 0) {
  failed.push(name);
  ...
  break;
}
```

所以 `--all` 的实际行为是“按模型目录顺序，执行到第一个没有免费额度的模型为止”。报告者账号的目录里第 1 个是 `qwen4-max`（有额度），第 2 个是 `qwen3.8-max`（没有额度），于是只执行了 2 个。

### 引入时间

| 提交 | 作者 | 日期 | 首个正式版本 | 内容 |
| --- | --- | --- | --- | --- |
| `00d9ab24` | `clh02467605` | 2026-11-12 | v2.9.0 | `fix(runtime): improve free-tier model operation confirmation and error handling`：把失败后继续改为 `break`（fail-fast），新增 `FREETIER_PARTIAL_PROGRESS` |

- 在此之前（`30f32bbe~1`），`--all` 同样遍历全部模型目录，但失败只输出 warning 后继续，所以能覆盖全部有额度的模型（代价是对几百个模型逐个轮询，很慢，而且会产生大量失败 warning）。
- fail-fast 对 `--model` 显式列表是合理的，仓库也有专门的测试（`usage-output.test.ts` 的 “auto-stop fail-fast stops after the first model failure”）；问题是它和“`--all` 取全部模型目录”组合在一起。
- 从 v2.9.0 到当前 main，`freetier.ts` 和 `shared.ts` 没有再改动，所以 **v2.9.0 起的所有版本都受影响**，包括 v2.16.0。
- 我们之前对 PR #313 的审查（[pr-313-freetier-recovery-review.md](pr-313-freetier-recovery-review.md)）和对 `feat/freetier-autostop-guard` 的审查（[freetier-autostop-guard-review.md](freetier-autostop-guard-review.md)）都没有指出这一点。

### 复现

在本地临时目录克隆第三方仓库 main，`pnpm install` 后写了一个临时测试，直接调用 `commands.usageFreetier.run`，用假的 console client 模拟：模型目录为 `qwen4-max, qwen3.8-max, qwen-plus, qwen-turbo, wan2.6-t2i`，其中只有 `qwen3.8-max` 没有免费额度，`batchActivateFreeTierOnly` 对它返回 `failureModels: [{ errorCode: "TRAIN_UNSUPPORT_B" }]`。

结果：

```
attempted: [ 'qwen4-max', 'qwen3.8-max' ] exit: 1
{"warning":{"message":"Failed to enable auto-stop for \"qwen3.8-max\" (TRAIN_UNSUPPORT_B).","code":"FREETIER_OPERATION_FAILED","details":{"model":"qwen3.8-max","error_code":"TRAIN_UNSUPPORT_B"}}}
{"error":{"code":1,"message":"Failed to enable auto-stop for 1 model(s): qwen3.8-max."}}
```

与 Issue 中的输出逐字一致。剩下 3 个有额度的模型没有被调用。

**A3（疑似）**：`--off --all` 会先用全部模型目录调用 `queryFreeTierOnlyStatus`（`freetier.ts:143-148`）。`usage free` 里有一段注释明确说“完整目录可能超过状态接口的批量上限，触发服务端错误”（`free.ts:154-155`），所以 `free` 只查过滤后的模型。`freetier --off --all` 没有这么做。我在测试里假设上限为 3 时，`--off --all` 在查询状态这一步就失败了。真实上限是多少、目录有多大，本环境无法验证，所以列为疑似。

### 修复建议

**1. `--all` 只取有免费额度的模型（A1、A3）**

在 `shared.ts` 抽一个与 `usage free` 一致的函数，两个命令共用：

```ts
// usage/shared.ts
/** 与 `usage free` 相同的口径：有效且有初始额度的模型。 */
export async function fetchFreeTierModels(client: Client): Promise<string[]> {
  const catalog = (await fetchAllModels(client)).map((model) => model.name);
  if (catalog.length === 0) return [];
  const quotaResult = await client.console(FREE_TIER_API, {
    queryFreeTierQuotaRequest: { models: catalog },
  });
  return extractQuotas(quotaResult)
    .filter((quota) => quota.quotaStatus === "VALID" && quota.quotaInitTotal > 0)
    .map((quota) => quota.model);
}
```

```ts
// usage/freetier.ts
if (!modelFlag) {
  models = await fetchFreeTierModels(ctx.client);
}
```

`usage free` 的 `run` 也改为复用同一个过滤条件（或者至少把过滤条件提成一个共享的 `isActiveFreeTierQuota(quota)`），避免两边再次不一致。

需要确认的口径：

- 启用（`--all`）：额度已用完（`quotaTotal === 0`）但仍为 `VALID` 的模型要不要包含？用户开自动停止通常就是为了防止额度用完后计费，建议包含，与 `usage free --all` 一致。
- 停用（`--off --all`）：额度过期的模型可能仍处于“已开启自动停止”状态，用户可能想关掉它们。这一步建议改为先查状态、只处理 `freeTierOnly === true` 的模型；如果状态接口有批量上限，分批查询。

**2. `--all` 下不再 fail-fast（A2）**

只修 A1 还不够：服务端对某个“有额度”的模型仍可能拒绝（权限、地域、模型下线等），一个失败就会再次挡住后面所有模型。建议：

- `--model` 显式列表：保留 fail-fast（现有行为和测试不变）。
- `--all`：逐个执行，收集失败，全部跑完后再汇总报错（退出码仍为非 0）；超时（`FREETIER_OPERATION_TIMEOUT`）可以继续停止，因为超时说明服务端或网络有问题，继续跑意义不大。

```ts
const failFast = Boolean(modelFlag);
...
if (failureModels.length > 0) {
  failed.push(name);
  ctx.output.warning({ /* 同现在 */ });
  if (failFast) break;
  continue;
}
if (!resultData || !isModelOperationConfirmed(resultData, name)) {
  failed.push(name);
  ctx.output.warning({ /* 同现在 */ });
  if (failFast) break;
  continue;
}
```

`catch` 分支（网络异常）建议保持现状：直接抛出，并通过 `FREETIER_PARTIAL_PROGRESS` 报告已确认的进度。

**3. 测试**

- `--all` 只对有额度的模型调用 `batchActivate`（目录 5 个、有额度 4 个，断言调用 4 次）。
- `--all` 中间一个模型返回 `failureModels`，后续模型仍被执行，最终退出码 1，错误信息列出失败的模型。
- `--model a,b,c` 中 `a` 失败仍只调用 1 次（保持现有 fail-fast 测试）。
- `--off --all` 不再用完整目录查询状态。
- `usage free --all` 与 `usage freetier --all --dry-run` 的目标模型一致（dry-run 目前输出 `models_resolved: false`，可以考虑在 dry-run 下也解析出实际模型列表，便于用户预览）。

**4. 临时规避（给用户）**

```bash
bl usage free --all --output json
```

从结果中取出模型名，再用 `--model` 逗号分隔传给 `bl usage freetier --model <...> --yes`。报告者已经这样做成功。

## B. Issue #362：国际站 Skill 命令

### B1：`skill list` 404

2.14.0 起 `skill list` 和 `skill update` 默认走云端目录（CHANGELOG 2.14.0：“`bl skill list` and `bl skill update` now default to the cloud catalog … **(BREAKING)**”，相关提交 `3d1262b2`、`d0ff3476`，作者 `wangmingxiang`）：

```ts
// skill/targets.ts:74-78
export function skillSource(flags: Selection) {
  if (flags.all || flags.name !== undefined) return "oss";
  if (flags.code !== undefined) return "cloud";
  return flags.source ?? "cloud";
}
```

云端目录请求的是 `{baseUrl}/api/v1/skills`（`core/src/client/endpoints.ts:284-288`）。国际站的 baseUrl 是 `https://dashscope-intl.aliyuncs.com`（`core/src/config/schema.ts:10`）。Skill 相关代码里**没有任何地域判断**。

本地用 mock 服务对 `/api/v1/skills` 返回 404，`bl skill list` 输出 `{"error":{"code":1,"http_status":404,...}}`，退出码 1，没有任何提示。

**没有验证的部分**：本环境无法访问 DashScope，无法确认国际站是否真的没有部署这个接口，还是需要其他参数（如 workspace）。从“同一账号、API Key 有效、其他命令正常”看，接口没有在国际站部署的可能性最大。

### B2：`skill update` 默认只看云端安装

`skill update` 不带参数时 `skillSource` 返回 `cloud`，`selectedEntries` 只保留 `sourceType === "openapi"` 的安装记录（`targets.ts:172`）。报告者的 Skill 是 OSS 源，于是没有任何记录被选中，也就不会发请求，结果为空，退出码 0。

这是 CHANGELOG 写明的行为变化，但对用户来说是“命令说成功了，其实什么都没做”。尤其是从 2.12.x 升级的用户，原来的 `bl skill update` 是更新 OSS Skill 的。

### B3：`skill update --all` 不处理未登记的 Skill

`--all` 走 OSS，`runRegistryLifecycle` 的目标列表是安装记录（`skill-lock.json`）里的 OSS 条目：

```ts
// skill/registry-lifecycle.ts:101-107
const installed = new Map(selectedEntries(flags, lock));
const names =
  requested === "all"
    ? action === "add"
      ? Object.keys(index!.skills)
      : [...installed.keys()]
    : requested;
```

没有安装记录的 Skill（通过 `npx skills add modelstudioai/cli` 安装，或手工复制的）不会被处理。`skill list --source oss` 却能识别它们，状态为 `untracked`（“本地文件无安装记录”）。

报告者的 Skill 在 `~/.agents/skills` 和 `~/.qoder/skills`，没有提到 bl 的规范目录 `~/.bailian/skills`。这与 `npx skills add`（vercel-labs/skills）的安装布局一致：它以 `~/.agents/skills` 为规范目录，再链接或复制到各 Agent 目录。仓库的 CHANGELOG 也推荐过 `npx skills add modelstudioai/cli --all -g`。如果是用 `bl skill init` 安装的，会有安装记录，`--all` 应该能更新，所以**这一点需要请报告者确认**（见“建议向报告者确认”）。

### B4：`bl update` 误报“✓ Agent skill updated”

```ts
// commands/update.ts:104-109
output.progress({ "en-US": "Updating agent skill...", ... });
try {
  const childOutput = runUpdateCommand(`${SKILL_UPDATE_CMD} --output json`, output, true);
  output.info({ "en-US": "✓ Agent skill updated.", ... });
  return { status: "updated", result: skillUpdateResult(childOutput) };
}
```

只要子命令 `bl skill update --all` 退出码为 0 就打印成功，不看子命令的 `summary`。B3 的空跑结果（`succeeded: 0`）也会显示为“✓ Agent skill updated”。

### 复现

本地临时 HOME，在 `~/.agents/skills` 和 `~/.qoder/skills` 下各放 `bailian-cli`、`bailian-protocol` 两个 Skill（`metadata.version: 2.12.0`，没有安装记录，模拟 `npx skills add` 的结果）。用 `BAILIAN_SKILL_REGISTRY_URL` 指向本地 mock 的 OSS 索引（两个 Skill 都是 2.14.0），`DASHSCOPE_BASE_URL` 指向本地 mock（`/api/v1/skills` 返回 404）。

| 命令 | 结果 |
| --- | --- |
| `bl skill list --output json` | 404 错误，退出码 1，无提示 |
| `bl skill update --verbose --output json` | `summary` 全 0，`results: []`，**没有发任何请求**，退出码 0 |
| `bl skill update --all --output json` | 拉取了 OSS 索引，检测到 `universal`、`qoder` 两个 Agent，但 `results: []`，退出码 0 |
| `bl skill list --source oss --output json` | 列出 4 条，`install_state: "untracked"`，`latest_version: "2.14.0"` |
| 之后查看 `SKILL.md` | 仍为 `version: 2.12.0` |

前两行与 Issue 中的输出一致。

### B5：Windows 上“系统找不到指定的路径”

`bl update` 用 `spawnSync("bl skill update --all --output json", { shell: true })` 调用子命令（`update.ts:30`）。Windows 上 `shell: true` 会走 `cmd.exe`，这行西班牙语提示是 `cmd.exe` 的标准报错，被 `runUpdateCommand` 当作 info 转发出来。可能的来源：

- npm 全局升级刚替换了 `bl.cmd` 及其目录，`cmd.exe` 解析 `bl` 时命中了旧的或正在替换的路径；
- 用户的 `cmd.exe` AutoRun（注册表）里有指向不存在路径的命令，每次启动 `cmd.exe` 都会报这行。

子命令最终退出码为 0，所以不是 B3 的直接原因。**没有 Windows 环境，无法复现**。建议请报告者在 `cmd.exe` 里单独运行 `bl skill update --all --output json`，看是否仍有这行提示。修复上，可以考虑不经过 shell，直接用 `process.execPath` + 当前 CLI 入口启动子进程（npm 渠道），避免依赖 PATH 中的 `bl`，也避免刚升级时 PATH 指向旧版本。

### 修复建议

**1. 国际站的 Skill 目录（B1）**

先和服务端确认国际站是否会提供 `/api/v1/skills`：

- **不会提供，或短期内不会**：`skillSource` 在没有显式 `--source`/`--code` 时，按 baseUrl 判断，国际站和美国站默认用 `oss`。显式 `--source cloud` 或 `--code` 时，请求前直接报错并说明该站点不支持云端 Skill 目录。
- **会提供**：至少在 404 时给出提示。

无论哪种，都建议在 `requestCatalog` 里把 404 映射为明确的错误：

```ts
// skill/catalog.ts
export async function requestCatalog<Data>(ctx: CatalogContext, path: string) {
  let response;
  try {
    response = await ctx.client.requestJson<...>({ method: "GET", path });
  } catch (error) {
    if (error instanceof BailianError && error.api?.httpStatus === 404) {
      throw new BailianError(
        ctx.localize({
          "en-US": `The cloud Skill catalog is not available at ${ctx.client.baseUrl}.`,
          "zh-CN": `当前站点（${ctx.client.baseUrl}）不提供云端 Skill 目录。`,
        }),
        ExitCode.GENERAL,
        ctx.localize({
          "en-US": "Use the public OSS catalog: bl skill list --source oss, bl skill update --all",
          "zh-CN": "请改用公开 OSS 目录：bl skill list --source oss、bl skill update --all",
        }),
        { cause: error },
      );
    }
    throw error;
  }
  ...
}
```

（HTTP 状态码在 `BailianError.api.httpStatus`，见 `core/src/errors/base.ts:5`、`errors/api.ts:39`。）

**2. `skill update` 空结果时提示（B2）**

`skill update` 不带选择参数且没有云端安装记录时，检查是否存在 OSS 安装记录或同名 `untracked` Skill。有的话输出 warning：

```json
{"warning":{"code":"SKILL_UPDATE_NOTHING_SELECTED","message":"No cloud skills are installed. 2 public OSS skill(s) are installed; run `bl skill update --all` to update them."}}
```

退出码保持 0（没有做错事），但 Agent 和用户能从 stderr 看到下一步。

**3. `skill update --all` 处理未登记的 Skill（B3）**

两种做法，按风险从低到高：

- **最低限度**：`--all` 时把与 OSS 索引同名、状态为 `untracked` 的 Skill 加入结果，`status: "skipped"`、`reason: "UNTRACKED"`，并输出 warning，说明这些 Skill 不是由 bl 安装的，以及如何接管（例如 `bl skill add --name bailian-cli` 加上覆盖或接管选项；具体接管命令需要按现有 `add` 的冲突处理确认，本次没有验证 `add` 对 `untracked` 目录的行为）。这样 `summary` 不再是全 0，`bl update` 也能据此提示。
- **更进一步**：对官方 `bailian-*` Skill，`--all` 在确认后（`--yes`）直接接管：备份原目录，按 OSS 索引重新安装并写入安装记录。需要考虑用户本地修改过 Skill 内容的情况，所以必须有确认或备份。

**4. `bl update` 按实际结果汇报（B4）**

解析子命令的 JSON 结果，按 `summary` 输出：

- `succeeded > 0`：“✓ 已更新 N 个 Agent Skill”；
- 全 0 且有 `skipped`/`untracked`：warning，列出未登记的 Skill 和接管方法；
- 全 0 且没有任何安装：“未发现由 bl 安装的 Skill，跳过”。

`status` 字段（`updated`/`skipped`）也应按实际结果设置，而不是只看退出码。

**5. 测试**

- 国际站 baseUrl 下，`skill list` 默认来源的行为（OSS，或 404 时的提示文案和退出码）。
- 只有 OSS 安装时，`skill update` 输出 `SKILL_UPDATE_NOTHING_SELECTED` warning。
- 只有 `untracked` Skill 时，`skill update --all` 的结果包含 `skipped/UNTRACKED`，`summary` 非全 0。
- `bl update` 在子命令 `summary` 全 0 时不输出“✓ Agent skill updated”。

**6. 临时规避（给用户）**

```bash
bl skill list --source oss --output json
```

先确认 Skill 的 `install_state`。如果是 `outdated`，运行：

```bash
bl skill update --all
```

如果是 `untracked`（不是 bl 安装的），用原来的安装方式更新，例如重新运行 `npx skills add modelstudioai/cli --all -g`；或者删除旧目录后用 `bl skill init` 重新安装，之后就能用 `bl skill update --all` 更新。

## 建议向报告者确认

1. #362：`bl skill list --source oss --output json` 中这些 Skill 的 `install_state`（`outdated` 还是 `untracked`），以及当初是用 `bl skill init` 还是 `npx skills add` 安装的。这决定 B3 是否就是报告者遇到的情况。
2. #362：在 `cmd.exe` 中单独运行 `bl skill update --all --output json`，是否仍出现“El sistema no puede encontrar la ruta especificada.”。
3. #361：不需要额外信息，代码和复现已经足够说明问题。

## 审查方法与局限

- 用 blobless 克隆（`--filter=blob:none`）把第三方仓库拉到本地临时目录，`pnpm install` 后运行，只读，不推送；用完已删除。
- #361：读了 `usage/free.ts`、`usage/freetier.ts`、`usage/shared.ts`；用 `git log`、`git show`、`git tag --contains` 确认 fail-fast 的引入提交和版本；用仓库自带的测试框架（`vp test`）写了临时测试，直接调用 `commands.usageFreetier.run`，复现了 Issue 中的输出。
- #362：读了 `skill/list.ts`、`update.ts`、`targets.ts`、`registry-lifecycle.ts`、`catalog.ts`、`packages.ts`、`init.ts`、`commands/update.ts`、`runtime/utils/update-checker.ts`、CHANGELOG；用临时 HOME + 本地 mock（OSS 索引、`/api/v1/skills` 返回 404）跑真实 CLI（`node --import tsx packages/cli/src/main.ts`），复现了 `skill list` 404、`skill update` 和 `skill update --all` 空跑。
- 确认 v2.14.0 到当前 main 之间，上述文件都没有改动，两个问题在最新版（v2.16.0 之后）仍然存在。
- **没有做的**：
  - 没有真实账号，没有访问 DashScope 国际站，无法确认 `/api/v1/skills` 在国际站是否存在；
  - 没有 Windows 环境，B5 没有复现；
  - 没有验证 `bl skill add` 对 `untracked` 目录的冲突处理，B3 的“接管”方案需要进一步确认；
  - A3 的状态接口批量上限是根据 `usage free` 中的代码注释推断的，没有实测。
- 按 [AGENT.md](AGENT.md) 的约束，没有修改第三方仓库，没有在 Issue 上评论。
