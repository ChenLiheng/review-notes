# Issue #361 审查：`usage freetier --all` 只处理 2 个模型

> 日期：2026-12-02 · 审查对象：第三方仓库 Issue #361（作者 `tigreton`，2026-12-01 提交，截至审查时无评论、无关联 PR）· 代码基线：main `8a309162`（2026-12-02，v2.16.0 之后），对比 v2.9.0、v2.14.0（`5ef7a89a`）· 关联：同一报告者的 Issue #362，见 [issue-362-skill-intl-review.md](issue-362-skill-intl-review.md) · 状态：讨论稿

## 结论

**是真实 bug**，已在本地用真实代码复现，输出与 Issue 逐字一致。

`bl usage freetier --all` 的目标列表取的是**全部模型目录**（`fetchAllModels`），不是“有免费额度的模型”；而命令自 v2.9.0 起遇到第一个失败就停止（fail-fast）。目录里第 2 个模型 `qwen3.8-max` 没有免费额度，服务端返回 `TRAIN_UNSUPPORT_B`，后面的模型都没有执行。报告者猜测的“`--all` 和 `usage free --all` 用的模型来源不同”是对的。

| # | 级别 | 问题 | 位置 | 建议 |
| --- | --- | --- | --- | --- |
| A1 | 高 | `freetier --all` 目标列表是全部模型目录，包含没有免费额度的模型 | `packages/commands/src/commands/usage/freetier.ts:132-134` | 与 `usage free` 一致：先查额度，只取 `quotaStatus === "VALID" && quotaInitTotal > 0` 的模型 |
| A2 | 高 | 遇到第一个失败就 `break`，`--all` 下一个不支持的模型就能挡住后面所有模型 | `freetier.ts:229`、`:248`、`:261` | `--all` 下改为逐个执行、汇总失败；`--model` 显式列表可保留 fail-fast |
| A3 | 中（疑似） | `--off --all` 用全部模型目录查自动停止状态，可能超过状态接口的批量上限 | `freetier.ts:143-148` | 同 A1，只查有额度的模型；或分批查询 |

## Issue 内容

报告者环境：`bl 2.14.0`（刚从 2.12.0 通过 `bl update` 升级），已安装的 Skill 为 2.12.0，Node v24.21.0，Windows 10（19045）x64 + Git Bash，国际站（控制台 ap-southeast-1），通过 Qoder Agent 调用，每次必现。

```
bl usage free --all --output json      # 20 个有免费额度的模型，全部 autoStop:false
bl usage freetier --all --yes --output json
```

- 期望：对 `usage free --all` 列出的 20 个模型都开启自动停止。
- 实际：只尝试了 `qwen4-max`（成功）和 `qwen3.8-max`（失败，`TRAIN_UNSUPPORT_B`，该模型没有免费额度），其余 19 个仍为 `autoStop:false`，退出码 1。
- 用 `--model` 逐个列出 18 个模型，18/18 成功，最终 20/20 为 `autoStop:true`。

## 原因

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

## 引入时间

| 提交 | 作者 | 日期 | 首个正式版本 | 内容 |
| --- | --- | --- | --- | --- |
| `00d9ab24` | `clh02467605` | 2026-11-12 | v2.9.0 | `fix(runtime): improve free-tier model operation confirmation and error handling`：把失败后继续改为 `break`（fail-fast），新增 `FREETIER_PARTIAL_PROGRESS` |

- 在此之前（`30f32bbe~1`），`--all` 同样遍历全部模型目录，但失败只输出 warning 后继续，所以能覆盖全部有额度的模型（代价是对几百个模型逐个轮询，很慢，而且会产生大量失败 warning）。
- fail-fast 对 `--model` 显式列表是合理的，仓库也有专门的测试（`usage-output.test.ts` 的 “auto-stop fail-fast stops after the first model failure”）；问题是它和“`--all` 取全部模型目录”组合在一起。
- 从 v2.9.0 到当前 main，`freetier.ts` 和 `shared.ts` 没有再改动，所以 **v2.9.0 起的所有版本都受影响**，包括 v2.16.0。
- 我们之前对 PR #313 的审查（[pr-313-freetier-recovery-review.md](pr-313-freetier-recovery-review.md)）和对 `feat/freetier-autostop-guard` 的审查（[freetier-autostop-guard-review.md](freetier-autostop-guard-review.md)）都没有指出这一点。

## 复现

在本地临时目录克隆第三方仓库 main，`pnpm install` 后写了一个临时测试，直接调用 `commands.usageFreetier.run`，用假的 console client 模拟：模型目录为 `qwen4-max, qwen3.8-max, qwen-plus, qwen-turbo, wan2.6-t2i`，其中只有 `qwen3.8-max` 没有免费额度，`batchActivateFreeTierOnly` 对它返回 `failureModels: [{ errorCode: "TRAIN_UNSUPPORT_B" }]`。

结果：

```
attempted: [ 'qwen4-max', 'qwen3.8-max' ] exit: 1
{"warning":{"message":"Failed to enable auto-stop for \"qwen3.8-max\" (TRAIN_UNSUPPORT_B).","code":"FREETIER_OPERATION_FAILED","details":{"model":"qwen3.8-max","error_code":"TRAIN_UNSUPPORT_B"}}}
{"error":{"code":1,"message":"Failed to enable auto-stop for 1 model(s): qwen3.8-max."}}
```

与 Issue 中的输出逐字一致。剩下 3 个有额度的模型没有被调用。

**A3（疑似）**：`--off --all` 会先用全部模型目录调用 `queryFreeTierOnlyStatus`（`freetier.ts:143-148`）。`usage free` 里有一段注释明确说“完整目录可能超过状态接口的批量上限，触发服务端错误”（`free.ts:154-155`），所以 `free` 只查过滤后的模型。`freetier --off --all` 没有这么做。我在测试里假设上限为 3 时，`--off --all` 在查询状态这一步就失败了。真实上限是多少、目录有多大，本环境无法验证，所以列为疑似。

## 修复建议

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

## 建议向报告者确认

不需要额外信息，代码和复现已经足够说明问题。

## 审查方法与局限

- 用 blobless 克隆（`--filter=blob:none`）把第三方仓库拉到本地临时目录，`pnpm install` 后运行，只读，不推送；用完已删除。
- 读了 `usage/free.ts`、`usage/freetier.ts`、`usage/shared.ts`；用 `git log`、`git show`、`git tag --contains` 确认 fail-fast 的引入提交和版本；用仓库自带的测试框架（`vp test`）写了临时测试，直接调用 `commands.usageFreetier.run`，复现了 Issue 中的输出。
- 确认 v2.9.0 到当前 main 之间 `usage/freetier.ts`、`usage/shared.ts` 没有再改动，问题在最新版（v2.16.0 之后）仍然存在。
- **没有做的**：
  - 没有真实账号，没有调用真实的控制台接口；
  - A3 的状态接口批量上限是根据 `usage free` 中的代码注释推断的，没有实测。
- 按 [AGENT.md](AGENT.md) 的约束，没有修改第三方仓库，没有在 Issue 上评论。
