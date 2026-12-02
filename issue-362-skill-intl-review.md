# Issue #362 审查：国际站 `skill list` 404，`skill update` 静默空跑

> 日期：2026-12-02 · 审查对象：第三方仓库 Issue #362（作者 `tigreton`，2026-12-01 提交，截至审查时无评论、无关联 PR）· 代码基线：main `8a309162`（2026-12-02，v2.16.0 之后），对比 v2.14.0（`5ef7a89a`）、v2.12.0 · 关联：同一报告者的 Issue #361，见 [issue-361-freetier-all-review.md](issue-361-freetier-all-review.md) · 状态：讨论稿

## 结论

**是真实 bug**，已在本地用真实代码复现（`skill list` 404、`skill update` 空跑的输出与 Issue 一致）。分三个问题：

1. `skill list` 在 2.14.0 起默认走云端目录 `GET {baseUrl}/api/v1/skills`。国际站返回 404，CLI 没有提示，只报 `HTTP 404`。国际站是否确实没有这个接口，**本环境访问不了 DashScope，无法验证**，但 CLI 对 404 没有任何降级或提示，这一点确定。
2. `skill update` 在 2.14.0 起不带参数时只更新云端安装的 Skill。报告者的 Skill 是公开 OSS 源，于是空跑，退出码 0，没有任何提示。这是 CHANGELOG 里写明的破坏性变更，但没有提示就是 bug。
3. 即使用 `skill update --all`（`bl update` 内部就是这么调用的），**不在 bl 安装记录里的 Skill（例如通过 `npx skills add` 安装的）也不会被更新**，同样空跑、退出码 0；`bl update` 却打印“✓ Agent skill updated”。`skill list --source oss` 能看到这些 Skill，状态为 `untracked`。

| # | 级别 | 问题 | 位置 | 建议 |
| --- | --- | --- | --- | --- |
| B1 | 中 | `skill list` 默认云端目录，国际站 404 时只报 `HTTP 404`，不提示改用 `--source oss` | `packages/commands/src/commands/skill/catalog.ts:29-37`、`targets.ts:74-78` | 404 时给出明确提示；国际站默认 OSS，或云端 404 时自动回退 |
| B2 | 中 | `skill update` 默认只处理云端安装，有 OSS 安装时空跑、退出码 0、不提示 | `skill/update.ts`、`targets.ts:167-177` | 空结果且存在其他来源的安装时，输出 warning 和正确的命令 |
| B3 | 高 | `skill update --all` 不处理未登记（`untracked`）的 Skill，空跑、退出码 0 | `skill/registry-lifecycle.ts:101-107` | 至少把同名 `untracked` Skill 列为 `skipped` 并提示接管方法；或在确认后接管更新 |
| B4 | 中 | `bl update` 只看子进程退出码，子命令什么都没更新也打印“✓ Agent skill updated” | `packages/commands/src/commands/update.ts:104-109` | 解析子命令结果，按 `summary` 输出“已更新 N 个 / 没有可更新的 Skill / 发现 N 个未登记的 Skill” |
| B5 | 待确认 | `bl update` 期间 Windows 输出“El sistema no puede encontrar la ruta especificada.” | `update.ts:30`（`spawnSync(..., { shell: true })`） | 需要 Windows 复现；见下文 |

## Issue 内容

报告者环境：`bl 2.14.0`（刚从 2.12.0 通过 `bl update` 升级），已安装的 Skill 为 2.12.0，Node v24.21.0，Windows 10（19045）x64 + Git Bash，国际站（控制台 ap-southeast-1），通过 Qoder Agent 调用，每次必现。

```
bl skill list --verbose --output json     # GET https://dashscope-intl.aliyuncs.com/api/v1/skills?... → 404，退出码 1
bl skill update --verbose --output json   # 退出码 0，results 为空，没有 HTTP 请求
```

- `~/.agents/skills`、`~/.qoder/skills` 下的 `SKILL.md` 仍为 `metadata.version: 2.12.0`。
- `bl update`（npm 渠道，Windows）在“Updating agent skill… ✓ Agent skill updated.”之前输出了一行“El sistema no puede encontrar la ruta especificada.”（“系统找不到指定的路径”）。

## B1：`skill list` 404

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

## B2：`skill update` 默认只看云端安装

`skill update` 不带参数时 `skillSource` 返回 `cloud`，`selectedEntries` 只保留 `sourceType === "openapi"` 的安装记录（`targets.ts:172`）。报告者的 Skill 是 OSS 源，于是没有任何记录被选中，也就不会发请求，结果为空，退出码 0。

这是 CHANGELOG 写明的行为变化，但对用户来说是“命令说成功了，其实什么都没做”。尤其是从 2.12.x 升级的用户，原来的 `bl skill update` 是更新 OSS Skill 的。

## B3：`skill update --all` 不处理未登记的 Skill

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

## B4：`bl update` 误报“✓ Agent skill updated”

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

## 复现

本地临时 HOME，在 `~/.agents/skills` 和 `~/.qoder/skills` 下各放 `bailian-cli`、`bailian-protocol` 两个 Skill（`metadata.version: 2.12.0`，没有安装记录，模拟 `npx skills add` 的结果）。用 `BAILIAN_SKILL_REGISTRY_URL` 指向本地 mock 的 OSS 索引（两个 Skill 都是 2.14.0），`DASHSCOPE_BASE_URL` 指向本地 mock（`/api/v1/skills` 返回 404）。

| 命令 | 结果 |
| --- | --- |
| `bl skill list --output json` | 404 错误，退出码 1，无提示 |
| `bl skill update --verbose --output json` | `summary` 全 0，`results: []`，**没有发任何请求**，退出码 0 |
| `bl skill update --all --output json` | 拉取了 OSS 索引，检测到 `universal`、`qoder` 两个 Agent，但 `results: []`，退出码 0 |
| `bl skill list --source oss --output json` | 列出 4 条，`install_state: "untracked"`，`latest_version: "2.14.0"` |
| 之后查看 `SKILL.md` | 仍为 `version: 2.12.0` |

前两行与 Issue 中的输出一致。

## B5：Windows 上“系统找不到指定的路径”

`bl update` 用 `spawnSync("bl skill update --all --output json", { shell: true })` 调用子命令（`update.ts:30`）。Windows 上 `shell: true` 会走 `cmd.exe`，这行西班牙语提示是 `cmd.exe` 的标准报错，被 `runUpdateCommand` 当作 info 转发出来。可能的来源：

- npm 全局升级刚替换了 `bl.cmd` 及其目录，`cmd.exe` 解析 `bl` 时命中了旧的或正在替换的路径；
- 用户的 `cmd.exe` AutoRun（注册表）里有指向不存在路径的命令，每次启动 `cmd.exe` 都会报这行。

子命令最终退出码为 0，所以不是 B3 的直接原因。**没有 Windows 环境，无法复现**。建议请报告者在 `cmd.exe` 里单独运行 `bl skill update --all --output json`，看是否仍有这行提示。修复上，可以考虑不经过 shell，直接用 `process.execPath` + 当前 CLI 入口启动子进程（npm 渠道），避免依赖 PATH 中的 `bl`，也避免刚升级时 PATH 指向旧版本。

## 修复建议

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

1. `bl skill list --source oss --output json` 中这些 Skill 的 `install_state`（`outdated` 还是 `untracked`），以及当初是用 `bl skill init` 还是 `npx skills add` 安装的。这决定 B3 是否就是报告者遇到的情况。
2. 在 `cmd.exe` 中单独运行 `bl skill update --all --output json`，是否仍出现“El sistema no puede encontrar la ruta especificada.”。

## 审查方法与局限

- 用 blobless 克隆（`--filter=blob:none`）把第三方仓库拉到本地临时目录，`pnpm install` 后运行，只读，不推送；用完已删除。
- 读了 `skill/list.ts`、`update.ts`、`targets.ts`、`registry-lifecycle.ts`、`catalog.ts`、`packages.ts`、`init.ts`、`commands/update.ts`、`runtime/utils/update-checker.ts`、CHANGELOG；用临时 HOME + 本地 mock（OSS 索引、`/api/v1/skills` 返回 404）跑真实 CLI（`node --import tsx packages/cli/src/main.ts`），复现了 `skill list` 404、`skill update` 和 `skill update --all` 空跑。
- 确认 v2.14.0 到当前 main 之间，上述文件都没有改动，问题在最新版（v2.16.0 之后）仍然存在。
- **没有做的**：
  - 没有真实账号，没有访问 DashScope 国际站，无法确认 `/api/v1/skills` 在国际站是否存在；
  - 没有 Windows 环境，B5 没有复现；
  - 没有验证 `bl skill add` 对 `untracked` 目录的冲突处理，B3 的“接管”方案需要进一步确认；
- 按 [AGENT.md](AGENT.md) 的约束，没有修改第三方仓库，没有在 Issue 上评论。
