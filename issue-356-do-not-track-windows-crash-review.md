# Issue #356 审查：Windows 上设置 `DO_NOT_TRACK=1` 后 CLI 崩溃

> 日期：2026-11-29 · 审查对象：第三方仓库 Issue #356（作者 `mamaruo`，2026-11-28 提交）· 代码基线：main `5ef7a89a`（v2.14.0），对比 v2.13.0（`a62ebcc5`）、v2.12.0 · 关联：PR #348（`2db845f7`、`e0cbe4d5`，见 [pr-348-flush-before-exit-review.md](pr-348-flush-before-exit-review.md)）· 状态：讨论稿（只读代码分析，**未在 Windows 上复现**）

## 结论

最可能的原因是 PR #348 引入的 `runToExit`：命令跑完、stdout/stderr 写完后**立即调用 `process.exit()`**。

- 开启遥测时，`flushTelemetry(1000)` 要等本地 JSONL 写入和远程上报完成，这段时间让后台的异步句柄有机会关闭。
- 设置 `DO_NOT_TRACK=1` 后，`flushTelemetry` 没有东西可等，直接返回，`process.exit()` 马上执行，可能正好赶上某个 libuv 句柄还在关闭中。Windows 上的 Node 这时会触发 `src\win\async.c:76` 的断言，进程以 `0xC0000409` 中止。

**受影响版本：从代码看是 2.13.0 和 2.14.0**，不是报告者说的"从 2.14.0 开始"。2.12.x 及更早版本没有 `runToExit`，不受影响。

| # | 级别 | 问题 | 位置 | 建议 |
| --- | --- | --- | --- | --- |
| R1 | 高 | 成功路径强制 `process.exit()`，没有给事件循环收尾的机会；关闭遥测后退出得更快，在 Windows + Node 上触发 libuv 断言 | `packages/runtime/src/create-cli.ts:475-481` | 退出前让出事件循环；或者 Node 下不强制退出（见"修复建议"） |
| R2 | 中 | 遥测开关改变了退出时序：`flushTelemetry` 在没有在途任务时立即返回，相当于"遥测在不在"决定了进程能不能稳定退出 | `packages/core/src/telemetry/sink.ts:128`、`packages/runtime/src/create-cli.ts:380` | 退出时序不要依赖遥测；修复 R1 后这条自然消失 |
| R3 | 中 | 测试缺口：`run-to-exit.e2e.test.ts` 没有覆盖 Windows，也没有覆盖 `DO_NOT_TRACK=1` + 命令内发过网络请求的组合 | `packages/runtime/tests/run-to-exit.e2e.test.ts` | 在 Windows CI 上补 e2e 用例 |
| R4 | 待确认 | 报告者说 2.13.0 正常，与代码不符 | — | 请报告者用 2.13.0 + `DO_NOT_TRACK=1` 复测 |

## Issue 内容

- 环境：Windows 10.0.26300 x64，Node v24.10.0，npm 全局安装的 CLI 2.14.0。
- 调用方式：`execFile(node.exe, [bailian.mjs, ...])`，`cwd: os.tmpdir()`，`windowsHide: true`，环境变量 `DO_NOT_TRACK=1`。
- 结果：

| 命令 | 设置 `DO_NOT_TRACK=1` | 不设置 |
| --- | --- | --- |
| `--version` | 正常 | 正常 |
| `usage token-plan` | 崩溃 | 正常 |
| `console call --api zeldaHttp.apikeyMgr./tokenplan/personal/api/v2/usage ...` | 6 次全部崩溃 | 6 次全部正常 |

- 报错：`Assertion failed: !(handle->flags & UV_HANDLE_CLOSING), file src\win\async.c, line 76`，退出码 3221226505（`0xC0000409`）。
- 报告者的判断：遥测提交路径里存在"关闭"和 `uv_async_send` 的竞争，不是网络失败；2.13.0 没有这个问题。
- 正文最后一行写着"本issue由Agent工具总结提交"。
- 截至审查时没有评论，没有关联的分支或 PR。页面是未登录状态读取的，可能有看不到的评论。

## 原因分析

### 退出流程

`packages/cli/src/main.ts` 从 PR #348 起改为通过 `runToExit` 启动：

```ts
// packages/runtime/src/create-cli.ts:475
export async function runToExit(cli: Cli, argv?: string[]): Promise<void> {
  trackStreamWrites(process.stdout);
  trackStreamWrites(process.stderr);
  await cli.run(argv);
  await flushOutput(null);
  process.exit(process.exitCode ?? 0);
}
```

在 `cli.run()` 里，命令执行完之后会调用：

```ts
// packages/runtime/src/create-cli.ts:379-380
await runMiddleware(ctx);
await flushTelemetry(1000);
```

`flushTelemetry` 没有在途任务时直接返回：

```ts
// packages/core/src/telemetry/sink.ts:128
if (localWrites.length === 0 && remotePromises.length === 0) return;
```

### 遥测开和关的区别

| 阶段 | 开启遥测 | `DO_NOT_TRACK=1` |
| --- | --- | --- |
| `telemetryStage` 记录命令执行 | 写本地 JSONL，发远程上报 | 跳过 |
| `flushTelemetry(1000)` | 等本地写入和远程请求结束，最多 1 秒 | 立即返回 |
| `flushOutput(null)` | 等 stdout/stderr 写完 | 等 stdout/stderr 写完（输出少时几乎不等） |
| `process.exit()` | 此时命令自己的网络请求、DNS、连接关闭等后台工作基本已经收尾 | 命令的网络请求刚结束，连接、定时器等句柄可能还在关闭中 |

`UV_HANDLE_CLOSING` 的意思是"这个句柄已经调用过 `uv_close`，正在关闭"。断言发生在对这样的句柄调用 `uv_async_send` 时。`process.exit()` 会在进程退出过程中关闭和清理句柄。如果此时 Node 的其他线程（例如线程池里做 DNS 或文件操作的工作线程）还在向主循环发 async 通知，就可能撞上这条断言。这类问题在 Windows 上更常见，因为 Windows 版 libuv 对这种情况直接断言中止。

`--version` 不进入命令执行和遥测流程，没有网络请求，也就没有正在关闭的句柄，所以不受影响。这与 Issue 中的表格一致。

### 为什么怀疑报告者的"2.13.0 正常"

- `git tag --contains 2db845f7` 和 `git tag --contains e0cbe4d5` 最早的正式版本都是 **v2.13.0**。
- v2.13.0 的 `packages/cli/src/main.ts` 已经是 `void runToExit(createCli(...))`。v2.12.0 的代码里没有 `runToExit`。
- v2.13.0 到 v2.14.0 之间，遥测（`packages/core/src/telemetry/`）、`create-cli.ts`、`output/flush.ts` 都**没有改动**。这两个版本之间的运行时改动只有：
  - `runtime/src/preparation.ts`：`prepareCommand` 重构为 `runPreparedCommand`，增加了 `dispose`；
  - `runtime/src/middleware.ts`：`requiresApiKey`、`defaultApiBaseUrl`；
  - `runtime/src/registry.ts`：帮助文本里的鉴权标签；
  - `runtime/src/utils/update-checker.ts`：`bl skill update` 改为 `bl skill update --all`；
  - `core/src/client/http.ts`、`client.ts`：错误字段解析、`withDefaultBaseUrl`、MCP 连接。

  这些改动都不涉及退出时序。
- 2.13.0 和 2.14.0 是同一天（2026-11-27）发布的，Issue 是 Agent 总结提交的。报告者很可能是从 2.12.x 直接升到 2.14.0，并没有实际跑过 2.13.0。

如果复测证明 2.13.0 确实正常，就说明 2.14.0 里有别的改动让某个句柄在退出时开着的时间更长，需要在 Windows 上逐个版本二分排查。

## 改动来源

| 提交 | 作者 | 日期 | 内容 |
| --- | --- | --- | --- |
| `2db845f7` | `clh02467605` | 2026-11-25 | `fix(runtime): flush tracked stdout/stderr before exit after run`：新增 `runToExit`，成功路径强制 `process.exit()`；`main.ts` 改为通过 `runToExit` 启动 |
| `e0cbe4d5` | `clh02467605` | 2026-11-26 | `fix(runtime): wait for flush without truncating slow pipe readers`：flush 改为不设超时，保留强制退出 |
| `756b0eca` | `clh02467605` | 2026-11-26 | `fix(telemetry): await in-flight local JSONL writes in flushTelemetry` |

三个提交都通过 PR #348（分支 `fix/exit-after-run`，合并提交 `463c7561`）合入。

这次改动的目的是合理的：防止 Bun/Node 直接退出时截断管道输出，防止 keep-alive 连接让 Windows 二进制挂住大约 50 秒（Issue #294、PR #306）。问题在于强制退出时没有考虑 Windows 上的 Node，也没有考虑关闭遥测后退出时序会变化。我们之前对 PR #348 的审查（[pr-348-flush-before-exit-review.md](pr-348-flush-before-exit-review.md)）同样只在 Linux 上测过，没有覆盖这个场景。

## 修复建议

### 方案 A（推荐）：退出前让出事件循环

改动最小，只要几行，Node 和 Bun 都适用：

```ts
export async function runToExit(cli: Cli, argv?: string[]): Promise<void> {
  trackStreamWrites(process.stdout);
  trackStreamWrites(process.stderr);
  await cli.run(argv);
  await flushOutput(null);
  // 让 libuv 先处理完正在关闭的句柄和线程池回调，再退出。
  await new Promise<void>((resolve) => setImmediate(resolve));
  process.exit(process.exitCode ?? 0);
}
```

只让出一轮不一定够。如果在 Windows 上仍能复现，可以改为等一个很短的定时器（例如 50ms），代价是每条命令多 50ms。

### 方案 B：Node 下自然退出，只在 Bun 下强制退出

keep-alive 让进程滞留的问题出在 Bun 编译的二进制上。Node 下可以只设置退出码，让进程自然退出，再加一个 `unref` 的定时器兜底：

```ts
export async function runToExit(cli: Cli, argv?: string[]): Promise<void> {
  trackStreamWrites(process.stdout);
  trackStreamWrites(process.stderr);
  await cli.run(argv);
  await flushOutput(null);
  process.exitCode ??= 0;
  if (typeof Bun !== "undefined") {
    process.exit(process.exitCode);
    return;
  }
  // Node：没有残留句柄时自然退出；有残留时最多再等 2 秒。
  setTimeout(() => process.exit(process.exitCode), 2000).unref();
}
```

~~需要注意：`unref` 的定时器不会让进程保持运行，所以有 keep-alive 连接残留时，进程会挂到连接关闭为止，而不是 2 秒后强制退出。~~（2026-12-02 更正：这段判断有误。`unref` 只表示定时器本身不让事件循环保持运行。有 keep-alive 连接残留时，事件循环仍在运行，定时器照样会到点触发并强制退出；没有残留句柄时，进程立即自然退出，不用等定时器。所以 `unref` 的兜底定时器正好同时满足“通常立即退出”和“最长不超过 N 秒”两个要求。）

### 方案 C：命令结束时主动关闭 HTTP 连接池

根本原因是退出时还有网络相关的句柄在活动。在 `cli.run()` 的结尾显式关闭 fetch 使用的连接池（例如 undici 的 `getGlobalDispatcher().close()`，或者 CLI 自己的 HTTP agent），再 `process.exit()`。改动面较大，要确认 Node 和 Bun 都支持，也要确认不影响遥测上报。

### 测试补充（无论选哪个方案都需要）

1. Windows CI（Node 24）上的 e2e 用例：设置 `DO_NOT_TRACK=1`，跑一个会发网络请求的命令（可以用本地 mock 服务），连续跑 20 次以上，断言退出码都是 0、stderr 没有 `Assertion failed`。
2. 同一用例在遥测开启时也跑一遍，作为对照。
3. 按 Issue 的方式调用：`execFile(node, [bailian.mjs, ...])`，`windowsHide: true`，`cwd` 设为临时目录。

### 临时规避（给受影响的用户）

修复发布之前，受影响的用户可以：

- 不设置 `DO_NOT_TRACK=1`，改用配置文件 `telemetry: false` 关闭遥测。这个开关和 `DO_NOT_TRACK` 走同一条判断（`config/loader.ts:340`），**很可能同样会崩**，需要验证后才能推荐；
- 回退到 2.12.x，代价是会重新遇到 Issue #294 的约 50 秒滞留和管道输出截断；
- 用 Bun 编译的发布二进制代替 npm 版 + Node 运行。理论上不走 Node 的 libuv，但也未验证。

## 审查方法与局限

- 用 blobless 克隆（`--filter=blob:none`）拉取第三方仓库完整历史到本地临时目录，只读，不推送。
- 读了 `create-cli.ts`、`output/flush.ts`、`telemetry/sink.ts`、`telemetry/tracker.ts`、`middleware.ts`，并对比了 `v2.13.0..v2.14.0` 的全部非测试改动。
- 用 `git tag --contains`、`git log -S runToExit`、`git log -L` 确认引入版本和作者。
- 通过网页读取 Issue 内容（未登录状态）。
- **没有做的**：
  - 本环境是 Linux 容器，没有 Windows 机器，**没有复现崩溃**；结论是代码分析推断出来的；
  - 没有在 2.13.0 上复测；
  - 没有确认 Node 24 在 Windows 上的具体句柄来源（DNS、fs、undici 连接还是定时器）；
  - 没有验证上面几个方案在 Windows 上的效果。
- 按 [AGENT.md](AGENT.md) 的约束，没有修改第三方仓库，没有在 Issue 或 PR 上评论。

## 建议的后续步骤

1. 请报告者用 2.13.0 + `DO_NOT_TRACK=1` 复测，确认受影响版本范围（R4）。
2. 在 Windows + Node 24 上按 Issue 的方式复现，再分别试方案 A 和方案 B。
3. 选定方案后补 Windows CI 用例（R3），然后发补丁版本，并在 changelog 中说明修复了 `DO_NOT_TRACK=1` 下 Windows 崩溃的问题。

## 补充（2026-12-02）：Issue 新评论

> 来源：未登录状态通过网页读取 Issue 页面（本会话无法用 GitHub API 读取该仓库）。评论内容为转述，未逐字引用。Issue 仍为打开状态，维护者 `hopelynd` 于 2026-12-01 加了 `question` 标签，没有关联分支或 PR。

### 评论 1：维护者 `hopelynd`（2026-12-01）

- 按相同方式复现了 6 次，全部退出码 0、输出合法 JSON，**没有复现崩溃**。
- 标记为待补充信息，要求提供：最小复现（完整的 `execFile` 参数和环境变量）、失败时完整的 stderr、`node -v`、`npm -v`、`npm list -g bailian-cli`，以及父进程的情况。
- 没有可靠复现前不发推测性修复；下游可以继续用"后台查额度时不强制设置 `DO_NOT_TRACK=1`"的规避方式。
- 引用了下游 `Javis603/token-monitor` 的 issue #1734 和 PR #1753。

### 评论 2：报告者 `mamaruo`（2026-12-01）

- 根因归到 Node.js 在 Windows 上的上游 bug（nodejs/node#56645、#58091），已在 nodejs/node#61999 修复并回移到 **Node v24.20.0**。这个 bug 加上 PR #348 在 2.13.0 引入的强制 `process.exit()`，才会崩溃。
- **更正了版本**：回归从 2.13.0 开始，不是 2.14.0。交互式 PowerShell 中设置 `DO_NOT_TRACK=1` 也会崩。
- 不设置 `DO_NOT_TRACK=1` 时，遥测 flush 大约 250–300ms 的延迟掩盖了这个竞争。
- 给了两个纯 Node 的复现脚本和前后对比：

| 环境 | 结果 |
| --- | --- |
| Node v24.10.0 + CLI 2.13.0 / 2.14.0 + `DO_NOT_TRACK=1` | 崩溃 |
| Node v24.22.3 + CLI 2.13.0 / 2.14.0 + `DO_NOT_TRACK=1` | 退出码 0（1/1、6/6） |
| 纯 Node 复现脚本，v24.10.0 | 5/5 崩溃 |
| 纯 Node 复现脚本，v24.22.3 | 5/5 正常 |

- 建议：`runToExit` 只在 Bun 下（`process.versions.bun`）强制 `process.exit()`，Node 下自然退出；或者在文档中写明 Windows 需要 Node >= 24.20.0，然后关闭 Issue。

### 与本文结论的对照

| 本文条目 | 新评论后的状态 |
| --- | --- |
| R1（`runToExit` 强制退出是触发条件） | **得到报告者证实**。补充了上游根因：Node < 24.20.0 在 Windows 上的 bug。强制退出是"放大器"，不是唯一原因 |
| R2（遥测开关改变退出时序） | **得到证实**：报告者测出遥测 flush 约 250–300ms 掩盖了竞争 |
| R3（缺 Windows 测试） | 仍成立。维护者复现失败的原因不明（见下方“复现环境”）；Windows CI 应固定一个受影响的 Node（如 24.10.0）才能覆盖 |
| R4（受影响版本应为 2.13.0 起） | **已由报告者确认**：2.13.0 起受影响 |

- 维护者没有复现的原因还不清楚，见下方“复现环境”。

### 复现环境（各方提到的版本）

| 来源 | Windows | Node | npm | CLI |
| --- | --- | --- | --- | --- |
| Issue 正文（`mamaruo`） | Windows 10.0.26300 x64 | v24.10.0 | 未写 | 2.14.0（npm 全局） |
| 维护者评论（`hopelynd`） | 只写了“Windows”，**没有版本号** | 列的是“Windows + Node v24.10.0” | 未写 | 2.14.0（npm 全局） |
| 报告者评论，升级前（`mamaruo`） | 10.0.26300 x64（16 CPUs），文中又称“Windows 11 Build 10.0.26300” | v24.10.0 | 11.6.1 | 全局装的是 2.12.0；2.13.0、2.14.0 在隔离目录中测试 |
| 报告者评论，升级后 | 同上 | v24.22.3 | 11.19.1 | 同上 |

- 报告者全程只给了一个 Windows build：`10.0.26300`。这个 build 号同时被写成“Windows 10”和“Windows 11”。26300 属于 Windows 11 的版本号段，前一个写法应是 `os.release()` 输出的 `10.0.x` 造成的误读。
- 报告者说受影响的 Node 是 Windows 上的 v23.x 和 v24.0–v24.19，并提到 Windows Server 2025 及其他 build 也可能受影响，但没有给出具体版本。
- 维护者的“Node v24.10.0、CLI 2.14.0”是照抄 Issue 的环境，**没有说明这是不是自己机器上实际的 `node -v`**。如果真的是在 v24.10.0 上跑的，就和报告者“v24.10.0 上 5/5 崩溃”的结果矛盾，这时差异可能出在 Windows build、CPU 核数（时序竞争）或调用方式上。回复时应请维护者贴出实际的 `node -v` 和 `winver`，并直接跑报告者给的纯 Node 复现脚本。
- 报告者建议的修复就是本文的**方案 B**。考虑到上游已修复，方案 B 和"文档写明 Node 最低版本"可以组合：代码上 Node 不强制退出，文档里注明 Windows 推荐 Node >= 24.20.0。
- `package.json` 的 `engines` 如果改成 `>=24.20.0` 会影响 Node 20/22 用户，不建议；只在 Windows 的安装说明里注明即可。
- **未核实**：nodejs/node#56645、#58091、#61999 的内容及回移版本，本次没有逐条打开核对；也没有在 Windows 上运行报告者的脚本。

## 修复意见（2026-12-02）

> 基于第三方仓库 main `8a30916`（2026-12-02）重新核对。`runToExit` 仍在 `packages/runtime/src/create-cli.ts:590-596`，没有变化。

### 结论

**采用方案 B：Node 下不再立即 `process.exit()`，改为设置退出码后自然退出，再加一个 `unref` 的兜底定时器；Bun 下保持立即强制退出。** 同时在文档里写明 Windows 推荐的 Node 版本。不建议只写文档、不改代码。理由：

- 包的 `engines` 是 `>=18.17.0`（`packages/cli/package.json:72`），npm 不会阻止用户在受影响的 Node 24.0–24.19 上安装。只写文档，用户仍会碰到崩溃。
- 根因虽然在 Node，但触发条件是我们的强制退出。Node 下自然退出本来就是正常做法；强制退出只是为了解决 Bun 二进制的 keep-alive 滞留（Issue #294）。
- 方案 A（`setImmediate` 让出一轮）只是缩小竞争窗口，不能保证消除，不推荐。不要靠遥测 flush 的 250–300ms 延迟来“掩盖”竞争。

### 建议的改动

```ts
// packages/runtime/src/create-cli.ts
const NODE_EXIT_GRACE_MS = 1000;

/** 输出已写完后结束进程。Bun 立即退出；Node 自然退出，最多再等 NODE_EXIT_GRACE_MS。 */
export function exitAfterFlush(code: number): void {
  process.exitCode = code;
  if (process.versions.bun) {
    process.exit(code);
    return;
  }
  // 没有残留句柄：进程马上自然退出，定时器不会触发。
  // 有残留句柄（例如 keep-alive 连接）：最多等 NODE_EXIT_GRACE_MS 后强制退出，
  // 这时线程池通知早已处理完，不会再撞上 libuv 断言。
  setTimeout(() => process.exit(code), NODE_EXIT_GRACE_MS).unref();
}

export async function runToExit(cli: Cli, argv?: string[]): Promise<void> {
  trackStreamWrites(process.stdout);
  trackStreamWrites(process.stderr);
  await cli.run(argv);
  await flushOutput(null);
  exitAfterFlush(process.exitCode ?? 0);
}
```

同样的问题还出现在其他退出点，建议一起改：

| 位置 | 现状 | 建议 |
| --- | --- | --- |
| `packages/runtime/src/error-handler.ts:22`（`handleError`） | flush 后立即 `process.exit(code)`。命令发过网络请求再失败（如 401、超时），同样可能在 Windows + 受影响 Node 上崩溃，退出码会从业务错误码变成 `0xC0000409` | 改用 `exitAfterFlush(code)`。返回类型 `Promise<never>` 需要相应调整（调用方在它之后不应再有逻辑） |
| `create-cli.ts:178`、`:200`（Ctrl-C） | 强制退出 | 保持不变。用户中断时要求立刻退出，偶发断言可以接受 |
| `create-cli.ts:206`、`:213`（EPIPE / stdout 错误） | 强制退出 | 保持不变。管道已断，自然退出可能挂住 |

注意事项：

- 兜底时间取 1 秒即可。Node 下自然退出时是否会被 undici 的空闲 keep-alive 连接拖住（undici 默认 keep-alive 4 秒），**本次未验证**；即使会，1 秒上限也比 Issue #294 的约 50 秒好得多。
- `process.exitCode` 在 `exitAfterFlush` 之后不能再被改写，否则自然退出和兜底退出的退出码可能不一致。兜底定时器里显式传 `code`，就是为了避免这个问题。
- 改动后要重跑 PR #348 的 e2e（`packages/runtime/tests/run-to-exit.e2e.test.ts`），确认 Node 和 Bun 下管道输出都不被截断、进程不滞留。

### 文档

- 在安装说明的 Windows 部分写明：推荐 Node `>= 24.20.0` 或 22.x LTS；Node 23.x、24.0–24.19 上存在上游 bug（nodejs/node#61999 修复）。
- 不建议把 `engines` 改成 `>=24.20.0`：会挡住 Node 18/20/22 用户，而这些版本是否受影响也不清楚。
- 顺带：根目录 `package.json` 的 `engines`（`^22.18.0 || >=24.11.0`，开发用）与发布包的 `>=18.17.0` 不一致，可以另行确认发布包实际支持的最低版本。

### 测试

1. Windows CI 增加 Node 版本矩阵：`24.10.0`（受影响，用来复现）、最新 24.x、22.x。Bun 二进制单独一项。
2. 用例：本地 mock HTTP 服务 + `DO_NOT_TRACK=1`，用 `execFile(node, [bailian.mjs, ...], { windowsHide: true, cwd: os.tmpdir() })` 跑一个发网络请求的命令，连续 20 次以上，断言退出码都是 0、stderr 没有 `Assertion failed`；再跑一个返回 401 的请求，断言退出码是业务错误码。
3. 在 Node 24.10.0 上先确认改动前能稳定复现崩溃，否则这个用例证明不了修复有效。报告者在 16 核机器上 5/5 复现，CI 机器核数少，可能需要更多轮次。
4. 增加一个 Node 下的滞留用例：命令里留一个 keep-alive 连接，断言进程在 1 秒兜底时间内退出。

### 给维护者的回复要点（如需回复，由用户自行发出）

- 请维护者确认实际的 `node -v` 和 Windows build，并直接跑报告者的纯 Node 复现脚本，先确认维护者环境里有没有这个上游 bug。
- 无论能不能复现，上面的代码改动风险都很低：Node 下仍然有 1 秒上限，Bun 行为不变。不必等到稳定复现才修。

## 补充（2026-12-02）：Node 下改为自然退出的回归评估

> 方法：在本地临时目录克隆第三方仓库 main `8a30916`，`pnpm install` 后用 `node --import tsx packages/cli/src/main.ts` 跑真实 CLI（Linux，Node 22.23.5）。临时在 `runToExit` 里加了开关，对比“强制退出”和“自然退出 + 1 秒 `unref` 兜底”。命令为 `text chat --message hi`，`DASHSCOPE_BASE_URL` 指向本地 mock（keep-alive 120 秒）。挂起的网络用一个只接受连接、从不响应的本地代理（`HTTPS_PROXY`）模拟。**没有 Windows 环境**，以下都是 Linux 结果。

### 实测结果

| 场景 | 强制退出（现状） | 自然退出 + 1 秒兜底 | 自然退出 + 兜底 + 关闭连接池 |
| --- | --- | --- | --- |
| 正常网络，`DO_NOT_TRACK=1` | 立即退出 | 立即退出（+1ms） | 立即退出 |
| 正常网络，遥测开启 | 立即退出 | 立即退出（+1ms） | 立即退出 |
| 遥测上报挂起 | 等 1 秒遥测超时后退出 | 同左，没有额外等待 | 同左 |
| **更新检查挂起** | 3 秒超时后退出（约 4.1 秒） | **兜底触发，多等 1 秒**（约 5.0 秒），残留句柄 `TCPSocketWrap` | 立即退出（约 4.0 秒） |
| 遥测和更新检查都挂起 | 约 5.1 秒 | 约 6.1 秒，兜底触发 | 约 5.1 秒 |
| 2 MB 输出，读取方延迟 3 秒才读 | 2,000,001 字节完整 | 2,000,001 字节完整 | — |

另外用纯脚本确认：Node 的全局 `fetch` 和 undici 7.30.3 的 `fetch`，在服务器保持 keep-alive 时，空闲连接**不会**撑住进程（自然退出用时 40–120ms）。也就是说，Issue #294 那种几十秒的滞留在 Node 下不会因为自然退出而重现，那个问题只出在 Bun。

### 发现的回归：更新检查超时后多等 1 秒

- 更新检查用 `AbortSignal.timeout(3000)` 中止请求（`update-checker.ts:172`），但经过代理时，中止后到代理的 TCP 连接没有被关掉，留在事件循环里。强制退出时这不是问题；自然退出时进程要等它，最终靠 1 秒兜底强制退出。
- 更新检查失败时不写 `lastChecked`（`update-checker.ts:333`，`if (!latest) return;`，即 PR #306 审查中的 P2，至今未修）。所以在访问不了 npm registry 的环境（内网、代理、沙箱），**每条命令**都会多等这 1 秒。
- 更要紧的是：兜底触发时，进程是带着活动句柄 `process.exit()` 的，这正是 Issue #356 的崩溃前提。在 Windows + 受影响的 Node 上，这条路径**仍可能崩溃**。

**补救**：Node 分支在设置退出码之后、注册兜底定时器之前，主动关闭 undici 的全局连接池：

```ts
import { getGlobalDispatcher } from "undici";

export function exitAfterFlush(code: number): void {
  process.exitCode = code;
  if (process.versions.bun) {
    process.exit(code);
    return;
  }
  // 关闭残留连接（包括被中止但没关掉的代理隧道），让进程能立即自然退出。
  void getGlobalDispatcher().destroy().catch(() => undefined);
  setTimeout(() => process.exit(code), 1000).unref();
}
```

实测加上这一行后，上表所有场景都立即自然退出，兜底没有再触发，退出码和输出都正常，stderr 没有多出未处理的 rejection。前提是 CLI 的所有请求都走 undici 全局 dispatcher（`core/src/client/transport.ts` 和 `http.ts` 都用 `getGlobalDispatcher()`）；如果某处自建了 `Agent` 或用了 `node:http`，需要一并关闭。另外建议顺手修 P2：更新检查失败也写 `lastChecked`，不要每次都等 3 秒。

### 之前解决的问题会不会重现

| 之前的问题 | 来源 | Node 自然退出后 | 依据 |
| --- | --- | --- | --- |
| Bun 二进制 keep-alive 滞留约 50 秒 | Issue #294、PR #306 | 不会。Bun 分支仍立即强制退出，行为不变 | 代码路径不变 |
| Bun 下管道输出被截断 | PR #306 P1 | 不会。`flushOutput(null)` 仍在退出前执行，Bun 分支不变 | 代码路径不变 |
| Node 下读取方慢时输出被截断 | PR #348 | 不会，而且更稳。Node 自然退出会等所有写入完成，兜底定时器在 `flushOutput` 之后才开始计时 | 实测 2 MB 输出、读取方延迟 3 秒，完整 |
| Node 下 keep-alive 滞留 | Issue #294 中 npm 版约 4 秒 | 不会。undici 空闲连接不撑住进程；异常残留由关闭连接池和 1 秒兜底处理 | 实测 |
| 进程无限挂起 | — | 不会。1 秒兜底是硬上限（定时器 `unref` 只是自身不保活，有其他句柄时照样会触发） | 实测兜底按时触发 |

### 最没有把握的地方

1. **自然退出在 Windows 上是不是真的避开了 Node 的 bug。** 这是整个方案的前提，但我没有读 nodejs/node#56645、#58091、#61999，也没有 Windows 机器。从机制上推断：自然退出发生在事件循环已经没有活动句柄、线程池里也没有在途任务的时候，不应该再有线程向主循环发 async 通知。但这是推断，不是验证。如果那个 bug 在“正常退出时的环境清理”里也能触发（比如与 V8 平台线程、inspector 线程或 Node 内部的 worker 有关，而不是线程池），自然退出就救不了。必须在 Windows + Node 24.10.0 上用报告者的复现方式跑足够多次才能下结论。
2. **兜底路径仍是强制退出。** 只要还有关不掉的句柄（线程池里卡住的 DNS 查询、文件操作，或不走 undici 的连接），1 秒后仍会 `process.exit()`，在受影响的 Node 上仍可能崩。关闭连接池能消除已知的网络残留，但 `getaddrinfo` 这类线程池任务无法取消。
3. **退出时序变化暴露原本被掩盖的行为。** 过去强制退出会把命令结束后的一切直接砍掉；现在 Node 会多活一小会儿（正常 0ms，异常最多 1 秒）。这期间如果有晚到的未处理 rejection，会让进程以退出码 1 退出并打印堆栈；如果有晚到的写输出，会污染 JSON 输出；`beforeExit` 事件也会开始触发。本次只测了 `text chat` 一个命令，没有覆盖 MCP、批量、轮询、`config ui` 这类会建立长连接或子进程的命令。
4. **错误路径（`handleError`）没有实测。** 建议同步改，但没有跑失败场景（401、超时、参数错误）对比退出码和输出。
5. **Linux 结果不能直接代表 Windows。** 句柄关闭时序、代理隧道行为在 Windows 上可能不同，上面“立即退出”的数据只说明 Linux 下没有回归。

### 建议补充的验证

- Windows + Node 24.10.0：改动前后各跑 50 次以上（`DO_NOT_TRACK=1`，带网络请求），改动前应能复现崩溃，改动后应为 0 次。
- 同一环境下模拟访问不了 npm registry（让更新检查超时），确认关闭连接池后兜底不触发、不崩溃。
- Windows 上的 Bun 二进制回归：确认 Issue #294 的滞留没有回来。
- 对每类命令（普通请求、流式、MCP、批量轮询、`config ui`、`auth login`）各跑一次，检查退出时间、退出码、stdout 是否被污染。

## 防御性修复方案（2026-12-02，推荐落地版本）

目标：在**还没有 Windows 实测**的前提下，把改动范围和回归风险压到最小。原则是：只改出问题的平台，先清掉已知残留，保留强制退出作为上限，并留一个不用发版就能回退的开关。

### 改动

新建 `packages/runtime/src/exit.ts`，统一成功路径和错误路径的退出：

```ts
import { getGlobalDispatcher } from "undici";

const NATURAL_EXIT_GRACE_MS = 1000;

/**
 * 是否让进程自然退出，而不是立即 process.exit()。
 * - Bun：始终强制退出（keep-alive 滞留，Issue #294）。
 * - Windows + Node：自然退出（Node < 24.20 的 libuv 断言，Issue #356）。
 * - 其他平台：保持现状（强制退出）。
 * BAILIAN_EXIT_MODE=force|natural 用于排障和紧急回退。
 */
function shouldExitNaturally(): boolean {
  if (process.versions.bun) return false;
  const mode = process.env.BAILIAN_EXIT_MODE;
  if (mode === "force") return false;
  if (mode === "natural") return true;
  return process.platform === "win32";
}

/** 输出已 flush 之后调用。 */
export function exitProcess(code: number): void {
  process.exitCode = code;
  if (!shouldExitNaturally()) {
    process.exit(code);
    return;
  }
  // 关闭残留连接（含被中止但未关闭的代理隧道），让事件循环能立即清空。
  try {
    void getGlobalDispatcher().destroy().catch(() => undefined);
  } catch {
    // 退出流程不能抛错
  }
  // 兜底上限：仍有关不掉的句柄时，最多再等 1 秒。
  setTimeout(() => process.exit(code), NATURAL_EXIT_GRACE_MS).unref();
}
```

调用点：

| 位置 | 改动 |
| --- | --- |
| `create-cli.ts` `runToExit` | `process.exit(process.exitCode ?? 0)` → `exitProcess(process.exitCode ?? 0)` |
| `error-handler.ts` `handleError` | `process.exit(code)` → `exitProcess(code)`；返回类型从 `Promise<never>` 改为 `Promise<void>`，并检查调用方在它之后没有继续执行的逻辑 |
| Ctrl-C、EPIPE、stdout 错误 | 不改，仍立即强制退出 |

### 为什么这样设计

| 设计点 | 防御的风险 |
| --- | --- |
| 只在 Windows + Node 改行为 | Linux/macOS 和所有 Bun 二进制的退出行为与现状完全一致，上一节列出的“暴露被掩盖行为”等风险只出现在原本就会崩的平台上 |
| 不按 Node 版本号判断 | 受影响版本范围（v23.x、v24.0–24.19）来自报告者，未核实；按平台判断，版本范围说错也不会漏 |
| 先 `destroy()` 连接池 | 消除实测到的残留连接（更新检查超时后多等 1 秒），也减少兜底强制退出的机会 |
| 保留 1 秒强制退出兜底 | 自然退出有句柄残留时不会挂住，最坏比现状多 1 秒 |
| `BAILIAN_EXIT_MODE` 开关 | Windows 上如果出现新问题，用户设 `force` 即可回到现状；排障时可在 Linux 上设 `natural` 复现 Windows 的退出路径 |
| 错误路径一起改 | 命令发过请求后失败，同样会撞上断言，退出码会从业务错误码变成 `0xC0000409` |

### 配套（低风险，建议同一版本发布）

1. 更新检查失败也写 `lastChecked`（可用较短的退避，如 1 小时），避免无法访问 npm 的环境每条命令都等 3 秒超时。这是 PR #306 审查中的 P2。
2. 安装文档的 Windows 部分写明推荐 Node `>= 24.20.0` 或 22.x。不改 `engines`。
3. changelog 写明：修复 Windows + Node 下设置 `DO_NOT_TRACK=1` 时偶发的 `0xC0000409` 崩溃；新增 `BAILIAN_EXIT_MODE` 环境变量。

### 测试

- 单测：mock `process.platform`、`process.versions.bun`、`BAILIAN_EXIT_MODE`，断言 `shouldExitNaturally` 的各个分支；mock `process.exit`，断言自然退出分支不立即调用、1 秒后调用。
- Linux CI：`BAILIAN_EXIT_MODE=natural` 跑一遍现有的 `run-to-exit.e2e.test.ts` 和 http e2e，用 Linux 先覆盖 Windows 的退出路径；加“更新检查挂起”用例，断言不触发兜底。
- Windows CI：Node 24.10.0 / 最新 24.x / 22.x 矩阵，`DO_NOT_TRACK=1` 带网络请求连续 50 次以上，断言退出码与 stderr；Bun 二进制单独一项，确认没有滞留。
- 发版前：请 Issue 报告者用 Node 24.10.0 + 预发布版本按原方式复测。

### 仍然存在的风险

- 自然退出能避开上游 bug 仍是推断（见上一节第 1 点）。这个方案保证的是：即使推断错了，行为也不会比现状差（最坏多 1 秒，且有开关回退）。
- 兜底触发时仍是强制退出，线程池中无法取消的任务（如卡住的 DNS 查询）仍可能在受影响的 Node 上触发崩溃。根治只能靠用户升级 Node。
