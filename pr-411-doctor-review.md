# PR #411 · bl doctor 复审与修复方案

> **最新复核** 2026-12-25 · [第七轮 298db9d3](#review-298db9d3) · 上轮 8 项基本已修复，新增恢复目标串域、预发站点判定和数据异常处理问题。历史记录见[第六轮](#review-70f23194)及下方记录。

- 日期 2026-12-25（上海时间）。对象 [modelstudioai/cli #411](https://github.com/modelstudioai/cli/pull/411)，状态 Open，未合并。
- 审查版本 `feat/doctor@9a3f5abd6e8b9b8346978f151232f9827fca579a`，GitHub 返回的目标分支基线 `main@0a2a6dff8f17afd00106ff60ab626567e85f3091`。按 head 核验现象，不把所有问题都归因于此次新增。原评审未给 SHA，行号以表中固定链接为准。
- 范围为用户列出的 31 项。只读查看 GitHub 文件，在内存中做局部实验。未修改 CLI、提交评审、触发 CI 或调用真实业务服务。

## 结论

**27 项成立，3 项部分成立，1 项在当前版本不成立。** “成立”表示对应输入能由现有逻辑推出问题，含平台、权限或返回形状等触发条件。表中等级沿用原评审。建议先解决 1–3 的报告可靠性与脱敏问题，以及 4–5 的可移植性，再合入。4–5 是测试风险，未证明发布的程序在这些机器上无法运行。6 不应阻塞合并。3 的缺口集中在临时 ID、附加字段和截断路径，普通消息已有部分保护。

第二批建议一起改 7–13、23–26，防止脚本误读查询范围，再统一 14–17 的状态逻辑。18–22 要保留离线、隔离和无写入约束，其中 19 涉及打包和进程管理，宜独立验收。保留只读鉴权、按宿主过滤及问诊导出测试。本文未独立验收整条问诊链。

| 编号 | 原级别 | 判定 | 问题 | head 位置 | 建议 |
|---|---|---|---|---|---|
| [1](#r1) | P1 | 成立 | 数字错误码二次异常 | [probe:159](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/probe.ts#L159) | 先收窄类型，再隔离单项 |
| [2](#r2) | P1 | 成立 | 终端外部文本跨行 | [render:185](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/render.ts#L185) | 在布局前转义 |
| [3](#r3) | P1 | 部分成立 | 缓存签名字段遮盖不全 | [account:1115](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account.ts#L1115) | 按本次签名值处理所有错误字段 |
| [4](#r4) | P1 | 成立 | 架构反例可能命中 | [doctor-probe.test:753](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/tests/doctor-probe.test.ts#L753) | 对实际架构集合取补集 |
| [5](#r5) | P1 | 成立 | 模拟 Windows 遇大小写敏感卷 | [doctor-probe.test:946](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/tests/doctor-probe.test.ts#L946) | 分离扩展名顺序与原生行为 |
| [6](#r6) | P1 | 不成立 | 凭证夹具不一致 | [doctor-report-hygiene.test:101](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/tests/doctor-report-hygiene.test.ts#L101) | 保留现有断言 |
| [7](#r7) | P2 | 成立 | OAuth 空缓存挡住模型 Key | [account-model:67](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account-model.ts#L67) | 只读确认后选路 |
| [8](#r8) | P2 | 成立 | 短页丢失总数 | [account:393](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account.ts#L393) | 保留有效总数，注明单位 |
| [9](#r9) | P2 | 成立 | 目录外记录进入统计 | [account:399](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account.ts#L399) | 空集早退，限制成员 |
| [10](#r10) | P2 | 成立 | 样本外缺有效期仍通过 | [account:411](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account.ts#L411) | 全量核验，样本只用于展示与开关 |
| [11](#r11) | P2 | 成立 | 指定模型时间窗及范围失真 | [account:1260](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account.ts#L1260) | 共享五分钟窗口 |
| [12](#r12) | P2 | 成立 | 签名查询归因错误 | [account:125](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account.ts#L125) | 按实际读取通道标注 |
| [13](#r13) | P2 | 成立 | 账号限额残留空间 | [account-model:118](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account-model.ts#L118) | 先归一化再去重 |
| [14](#r14) | P2 | 成立 | 未知审计前置写成否 | [account:968](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account.ts#L968) | 用同一三态派生 |
| [15](#r15) | P2 | 成立 | 开通状态未知仍提示开启 | [account-display:247](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account-display.ts#L247) | 先确认开通状态 |
| [16](#r16) | P2 | 成立 | 监控授权丢失未知态 | [delivery-status:30](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/monitor/delivery-status.ts#L30) | 从读取层保留 null |
| [17](#r17) | P2 | 成立 | 日志推理建议越过前置 | [status:131](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/log/status.ts#L131) | 按依赖顺序给唯一建议 |
| [18](#r18) | P2 | 成立 | 生产文件错配提前退出 | [create-cli:598](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/runtime/src/create-cli.ts#L598) | 限定体检双向恢复 |
| [19](#r19) | P2 | 成立 | PATH 时限不覆盖整个扫描 | [checks:146](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/checks.ts#L146) | 隔离文件操作并设置总时限 |
| [20](#r20) | P2 | 成立 | 任一执行位被当作可执行 | [checks:168](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/checks.ts#L168) | 按身份检查 X_OK |
| [21](#r21) | P2 | 成立 | 不可读目录显示未安装 | [hosts:268](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/hosts.ts#L268) | 优先显示访问失败 |
| [22](#r22) | P2 | 成立 | 复查命令参数错误 | [emit:23](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/emit.ts#L23) | 按入口筛选并保留预演 |
| [23](#r23) | P2 | 成立 | 预发工作空间目录误路由 | [model-endpoints:130](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/core/src/config/model-endpoints.ts#L130) | 复用工作空间匹配 |
| [24](#r24) | P2 | 成立 | 国内预发严格解析遗漏 | [utils:90](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/token-plan/utils.ts#L90) | 显式匹配常量 |
| [25](#r25) | P2 | 部分成立 | 离线会话状态含义混淆 | [local-context:61](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/local-context.ts#L61) | 区分持有和可获取 |
| [26](#r26) | P3 | 成立 | 双语标题混排 | [account:433](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/account.ts#L433) | 逐语言拼接 |
| [27](#r27) | P3 | 成立 | 技能建议丢译文 | [checks:1133](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/checks.ts#L1133) | 保留双语对象 |
| [28](#r28) | P3 | 成立 | 联网无结论仍报本机无问题 | [render:429](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/render.ts#L429) | 结合模式与完成度 |
| [29](#r29) | P3 | 成立 | 注册清单重复读取 | [agent-config:833](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/mcp/agent-config.ts#L833) | 复用已过滤记录 |
| [30](#r30) | P3 | 部分成立 | 联网测试环境隔离遗漏 | [doctor.e2e.test:667](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/tests/e2e/doctor.e2e.test.ts#L667) | 统一环境和传输替身 |
| [31](#r31) | P3 | 成立 | 二进制夹具目录未清理 | [doctor-probe.test:555](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/tests/doctor-probe.test.ts#L555) | 登记后逐例清理 |

## 核验方法与证据边界

按入口、数据读取、判断、报告转换、终端渲染追踪。下文未标包名时，文件相对 `packages/commands/src/commands/doctor/`，其他命令相对其父目录，测试相对 `packages/commands/tests/`，core 和 runtime 相对各自的 src。编号与原文一一对应。

本机 Node 22.22.3、arm64。把固定 SHA 的下列函数或表达式经标准输入交给 `node --experimental-strip-types --input-type=module-typescript`，替换外部依赖或注入固定对象。以下为**原逻辑片段实测**，不代表命令端到端运行。没有执行仓库测试、类型检查、真实挂载阻塞、Windows 或 Intel 原生测试。其余为源码推演。各节“验收”是待加入的测试。代码为局部替换或标明需接线的设计示例，未在 CLI 中应用或编译。

| 项 | 实验输入 | 实际结果 |
|---|---|---|
| 1、2 | `apiCode=123`；清洗 `A\rB\nC` | TypeError；输出 `A\nB\nC`，仍为三行 |
| 4 | `binaryArchVerdict(["x64"],"x64")`，双架构传 arm64 | 两次均 matched，与用例所需 mismatch 相反 |
| 8–10 | 首页 a、b，总数 80；给过滤与统计片段注入 a、b、c、d、outside 五条 VALID 记录，余量递增，d 缺到期值 | catalog=2、sampled=false、保留 5 条、active=5、样本 a/b/c。这里直接注入解包后的数组，未执行开关请求 |
| 13 | 相同账号限额分别按 a/b、b/a 返回 | 唯一行的 workspace 分别为 a、b |
| 15、25 | 已授权、Ready、开通未知、开关关；离线只有 openapi | 提示打开投递；console=resolved |
| 23、24 | 普通 Key 的 `ws.cn-beijing.pre-maas.aliyuncs.com`；国内预发 ModelStudio 主机 | 选公共目录；严格解析返回 undefined（另用源码 REGIONS 复测，国内预发仍为 undefined，国际预发映射到新加坡） |

**示例自检。** 对文中的 31 个 TypeScript 代码块补齐函数体或对象上下文后进行了语法解析。另在内存中对第 1、2、5、7、8、15、17 项的局部计算执行 8 条断言，均通过，覆盖数字码、换行、候选顺序、两种凭证选择、短页总数、未知开通和拒绝授权。依赖用简化对象代替，不覆盖仓库类型、请求和文件系统集成。

## 逐项修复与验收

<a id="r1"></a>
### 1. 数字错误码二次异常 · 成立

`core/client/client.ts:614–626` 把解包的 Code/code 直接写进 BailianError.api。JSON 类型断言不校验运行时值。模拟 HTTP 400、`{success:false,code:123}`，`fieldResult` 捕获后在 `queryVerdict → classifyProbeError` 内又对数字调用 trim。`account.ts:1270–1288` 的 Promise.all 会拒绝，其他请求即使完成也到不了组装报告。`probeOnce` 的 catch 同样调用它。`core/errors/openapi.ts` 的时间戳判断已做类型检查。

```ts
// probe.ts，替换 apiCode 初始化，保留后面的时间戳、401、403 判定顺序
const rawCode: unknown = error.api?.apiCode;
const apiCode = typeof rawCode === "string" ? rawCode.trim().toLowerCase() : "";
```

客户端入库时按第 3 项把有限数字转为文本，保留 0。再给 account 的每个 runner 加最后一道保护，替换非 dry-run 分支的 `await run()` 为 `await guarded(id, run)`。正常鉴权、超时和拒绝仍由已有 fieldResult 分类。这层只处理漏出的异常，避免写入未经清洗的对象。

```ts
async function guarded(id: string, run: () => Promise<DoctorCheckResult>)
  : Promise<DoctorCheckResult> {
  try {
    return await run();
  } catch {
    return {
      id, section: DoctorSection.Account, scope: localize(fieldOf(id).scope),
      status: DoctorStatus.Unknown, reason: DoctorReason.Inconclusive,
      ...localizedHeadline(localize, {
        "en-US": "Could not interpret this check",
        "zh-CN": "无法解析此项检查结果",
      }),
    };
  }
}
```

验收在 doctor-probe.test.ts 注入数字、空值、对象、带空格字符串及时间戳错误，再在 doctor-account-evidence.test.ts 让一个签名请求失败且另一个成功。断言十个 ID 顺序不变、成功项保留、异常项 unknown、无顶层 fail 时退出 0。单独测 401 仍按鉴权规则处理。

<a id="r2"></a>
### 2. 终端外部文本跨行 · 成立

`probe.ts:225–240` 把远端消息和上下文拼入 evidence。`render.ts:228–244` 的 splitAtoms 只按普通空格与宽字符拆分，短文本里的 LF 可以留在 atom 内。`detailRows:356` 只对 wrapText 返回的元素缩进，元素内部换行没有前缀。headline 的 fitLine 也会原样返回短文本。例：一条消息含 `first\rsecond`，清洗后实际占两行。影响是终端显示可信度，未发现因此改变 JSON 状态或退出码。

```ts
// 替换 sanitizeTerminalText，并同步更新“保留 LF”的旧注释
export function sanitizeTerminalText(text: string): string {
  return text
    .replace(/\r\n|[\r\n\u2028\u2029]/gu, "\\n")
    .replace(/\t/gu, "\\t")
    .replace(CONTROL_CHARS, "?");
}
```

仅清洗传给 displayText 的外部字段，布局生成的换行及着色在其后处理。不要对最终整份输出替换。对 headline、evidence、suggestion、子项 detail、复查 hint 分别注入 LF、CR、CRLF、制表符及行分隔符，在宽屏和窄屏断言没有额外未缩进的正文行，CRLF 仅产生一个可见转义，JSON 仍保留已脱敏的原始语义。

<a id="r3"></a>
### 3. 缓存签名字段遮盖不全 · 部分成立，实际缺口在客户端错误边界

`account.ts:1115–1122` 只看到本地解析结果。`core/auth/openapi-provider.ts:506–534` 可另取缓存 STS。`core/client/client.ts:598–626` 已遮盖普通 message 中的 secret 和 securityToken，但遗漏 accessKeyId，且 apiCode、requestId 原样附加，非 JSON 先截 500 再遮盖也会留下跨界片段。`probe.ts:233–240` 又把元数据写回证据。仅当响应回显相关值才触发，未观察到真实凭证泄露。保留现有 doctor 外层清洗，勿把 STS 传给命令层或存进报告。

```ts
// 放在 openApiJson 已取得 cred 的分支中，替换原 redact
const values = [cred.accessKeyId, cred.accessKeySecret, cred.securityToken]
  .filter((v): v is string => typeof v === "string" && v.length > 0)
  .sort((a, b) => b.length - a.length);
const redact = (text: string) =>
  values.reduce((s, v) => s.replaceAll(v, "[REDACTED]"), text);
const cleanField = (v: unknown): string | undefined => {
  if (typeof v === "string") return redact(v);
  return typeof v === "number" && Number.isFinite(v) ? String(v) : undefined;
};
// JSON 失败分支中
const code = cleanField(data.Code ?? data.code);
const requestId = cleanField(data.RequestId ?? data.requestId);
const message = cleanField(data.Message ?? data.errorMessage) ?? redact(res.statusText);
throw new BailianError((code || res.status) + " - " + message,
  ExitCode.GENERAL, undefined, { api: {
    source: "openapi", httpStatus: res.status, apiCode: code, requestId,
    retryAfterMs: authRetryAfter(res.headers),
  } });
```

解析失败分支可直接省略响应正文，仅保留状态、已遮盖的 statusText 和重试信息。若保留正文，改为 `redact(rawText).slice(0, 500)`。传输抛错也需检查是否带请求上下文，保留错误分类所需名称与状态，避免透传原始 headers。精确替换仅覆盖原值，不保证匹配被服务端编码或截断的内容。

验收用三段互异虚构标记模拟缓存签名，分别放入消息、Code、RequestId、跨第 500 字符的非 JSON 响应。检查客户端异常字段、序列化 report、文本及交接内容均无标记，普通 request ID 与时间戳恢复提示仍在。缓存读取次数不因脱敏增加。

<a id="r4"></a>
### 4. 架构反例可能命中 · 成立，测试问题

生产 `checks.ts:436–455` 已把 x86_64、amd64 映射为 x64。用例却只比较 `machine() === "x64"`。当系统返回 x86_64、可执行文件含 x64，模拟值仍是 x64。通用二进制还可能同时含 x64、arm64。`runIf` 只保证能读头。替换用例开头的选值逻辑，保留 finally 恢复。

```ts
const arches = executableArchitectures(process.execPath);
const other = (["x86_64", "aarch64", "i386"] as const)
  .find(name => binaryArchVerdict(arches, name) === "mismatch");
test.runIf(other !== undefined)("架构不匹配时双语标题独立", () => {
  const actualHost = machine();
  const mismatchedHost = other! as ReturnType<typeof machine>;
  vi.mocked(machine).mockReturnValue(mismatchedHost);
  try {
    const report = checkCompat(BLANK_IDENTITY,
      { ...BLANK_CONTEXT, installMethod: "binary" }, localizeZh);
    expect(report.status).toBe(DoctorStatus.Fail);
    expect(report.headlineI18n?.["en-US"]).toContain("executable carries");
    expect(report.headlineI18n?.["en-US"]).not.toContain("可执行文件");
    // 保留原来的宿主名、中文标题和 subcheck 断言
  } finally {
    vi.mocked(machine).mockReturnValue(actualHost);
  }
});
```

补无条件表测 `(["x64"],"x86_64") → matched`、`(["arm64"],"amd64") → mismatch`、双架构 + i386 → mismatch。若三种都包含或头不可读，集成用例可跳过，纯判断用例仍执行。不要把未知的 riscv64 当反例，它走 unreadable。

<a id="r5"></a>
### 5. 模拟 Windows 遇大小写敏感卷 · 成立，取决于卷的大小写语义

`checks.ts:250–276` 先忽略大小写确认列表存在，再拼原始 bin 与扩展名做 stat。因此 `BL.CMD` 在敏感卷通过预筛，访问 `bl.CMD` 却得到 ENOENT。改 process.platform 不会改变磁盘。最小改动让顺序测试使用 `join(root,"bl.CMD")` 和 `join(root,"bl.EXE")`，两者都存在，分别设置 `.CMD;.EXE` 和反序并断言每次只命中第一项。

更稳妥的方案是提取纯函数，在平台无关单测中直接检查候选顺序。保留一个 `test.runIf(process.platform === "win32")` 集成用例覆盖原来的混合大小写，去掉全局 platform 改写。若 Windows 测试目录启用了大小写敏感，单独探测卷能力或使用模拟文件操作。

```ts
function windowsCandidates(bin: string, entries: string[], extensions: string[]) {
  const byName = new Map(entries.map(name => [name.toLowerCase(), name]));
  return [...extensions, ""].flatMap(ext => {
    const actual = byName.get((bin + ext).toLowerCase());
    return actual === undefined ? [] : [actual];
  });
}
```

若接入扫描，stat 和结果路径都用实际文件名，失败继续尝试下一候选，命中才 break。POSIX 仍按原规则。只为修测试可采用最小改动，无需改变生产行为。

<a id="r6"></a>
### 6. 凭证夹具不一致 · 当前 head 不成立

逐对核对 doctor-report-hygiene.test.ts。80→101、125→146 都是 `sk-model`，105→107 是 `prod-token`，153→158 是 `pre-token`。231–241 的遮盖断言也引用输入变量。没有发现所述字面量不一致，无法仅凭转述推断旧补丁为何不同。保留 97–99 和 140–143 的跨域缺失断言。

可选强化：在同一用例分别建立 `modelKey = "fixture-model-a"`、`prodSession = "fixture-prod-b"`、`preSession = "fixture-pre-c"`，断言模型取 a、控制面取 c 且不等于 b。再删除预发 session，断言 console 缺失。不要改成只断言 truthy，也不要为迎合评审批量替换夹具。

<a id="r7"></a>
### 7. OAuth 空缓存挡住模型 Key · 成立，限于指定模型且有替代 Key

`core/client/client.ts:171–182` 调用 assertAvailable。`core/auth/openapi-provider.ts:453–456` 只判断选中的身份类型，真正的 OAuth 复用还要等 506–534 校验引用、指纹、refreshPending 和超过 30 秒的剩余寿命。`account.ts:1187` 进入 readModelLimits 后再次只看声明。构造有效模型 Key、启用 OAuth、无 STS 的配置，当前会选签名分支，在发送前失败，未尝试 models/limits。

建议在 `core/auth/aliyun-types.ts` 的 provider 上新增只返回状态的 `probeSigningState?()`，在 Client 增加同名只读代理。把 provider 现有的静态解析和缓存校验抽成共用内部读取器，复用于 cachedOnly 的 getCredential 和状态探测，保持 `bindOpenApiConsoleCredentials` 包装后的身份绑定。不要让普通 provider 的 getCredential 参与预检，它可能刷新。只让同一次命令复用检查结果，签名前仍核实身份和时效。

```ts
type SigningState = "ready" | "absent" | "indeterminate";
type LimitRoute = "openapi" | "apiKey" | "not_run" | "inconclusive";
function limitRoute(state: SigningState, key: boolean): LimitRoute {
  if (state === "ready") return "openapi";
  if (state === "indeterminate") return "inconclusive";
  return key ? "apiKey" : "not_run";
}
```

- 无 provider 时按 openApiCred 判断。已确认无凭证、无缓存或缓存过期返回 absent。有效静态凭证或合法可复用 STS 返回 ready。读取失败、身份冲突或指纹异常返回 indeterminate。现有 `readStoredSession:382–387` 把异常吞为 undefined，需要在共用读取器中区分缺失和损坏，不能仅捕获所有 missing-aliyun-session。
- 在 account.model_limits 的 fieldResult 回调内只做一次选择，dry-run 跳过。把选好的 route 传给 readModelLimits，替换第 67 行的重复判断。not_run 与 inconclusive 分别返回 unknown 的对应原因，未指定模型继续走原有 checkModelLimits。签名域返回 403、超时、站点不明或身份变更时，保留该域结果，禁止自动跨域重试。
- 验收静态、暖缓存、冷启动磁盘命中、过期、空缓存有/无 Key、损坏、拒绝和预演。断言对应请求方法及次数，刷新、换取、写盘均为 0。现有测试假客户端同步补新接口。

<a id="r8"></a>
### 8. 短页丢失总数 · 成立，目录计数还需区分单位

`account.ts:383–394` 在短页强制使用 models.length。2/80 被报告为 2/2。`core/console/models.ts:78–91` 把缺失 total 转为 0，并把 group.items 展平。不能由短页推出全量，也不能保证 group 数与展开模型数等价。建议在 fetchModelList 增加可选元数据 `reportedTotal?: number`、`grouped?: boolean`，从原字段读取并记录是否展开，不动其他调用者依赖的 total 默认值。若接口确认总数以模型为单位，可直接保留；单位不明时分开存原始总数和已查询模型数。

```ts
// account.ts，无 target 的分支。countValue 已在本文件定义
const names = page.models.map(row =>
  typeof row.model === "string" ? row.model.trim() : "");
models = [...new Set(names.filter(Boolean))].slice(0, FREE_TIER_CATALOG_QUERY_LIMIT);
const total = countValue(page.reportedTotal);
const comparable = page.grouped === false;
catalogTotal = comparable && total !== undefined && total >= models.length
  ? total : null;
sampled = catalogTotal === null || catalogTotal > models.length ||
  names.length !== models.length;
```

以上依赖上游 ModelListResult 新增的两个字段。在 fetchModelList 的返回处可这样构造，保留旧调用者的 total 和 models。

```ts
const rawTotal = responseData.total;
const numeric = typeof rawTotal === "string" && /^\d+$/.test(rawTotal)
  ? Number(rawTotal) : rawTotal;
return {
  total, models,
  grouped: groups.some(group => Array.isArray(group.items) && group.items.length > 0),
  ...(typeof numeric === "number" && Number.isSafeInteger(numeric) && numeric >= 0
    ? { reportedTotal: numeric } : {}),
};
```

把 total 的原始值保存到分支外的变量 reportedTotal（初始值 null），在 doctor 的 structured 中单独保存 `catalog_reported_total: reportedTotal`。明确 0 且空页保留 0，未披露空页为 null。分组单位未知时勿显示模型分母。若只做热修，先删掉 392–393 的短页覆盖，统一用 statedTotal，并补整数校验。

验收短页 2/80、2/2、未披露、20/80、总数小于实读、重复/空名称、分组展平。分别核对 catalog、catalog_queried、sampled 及中英文标题。指定模型的 1 代表请求目标数，避免表述为全站目录总数。

<a id="r9"></a>
### 9. 目录外记录进入统计 · 成立

`!target || quota.model === target` 在无 target 时恒真。若请求 a、b，返回 a 正常及 z 已耗尽，z 会推高 unhealthy 并可能进入开关查询。目录为空时服务端对空数组的语义也不应靠猜测。替换 396–401，放在第 8 项规范化之后。

```ts
const requested = new Set(models);
if (requested.size === 0) {
  return {
    status: DoctorStatus.Unknown, reason: DoctorReason.NoData,
    ...localizedHeadline(localize, {
      "en-US": "No models available for the quota query",
      "zh-CN": "没有可查询免费额度的模型",
    }),
    structured: { catalog: catalogTotal, catalog_queried: 0, sampled, sample: [] },
  };
}
const result = await ctx.client.console<Record<string, unknown>>(FREE_TIER_API, {
  queryFreeTierQuotaRequest: { models: [...requested] },
});
const quotas = extractQuotas(result).filter(row => requested.has(row.model));
```

只对返回名称做精确匹配，避免扩大到别名或大小写相近的其他模型。无匹配沿用现有 NoData 分支，建议同时保留查询计数。验收空目录不发两种额度请求；仅目录外记录时不查开关；混入已过期外部模型时统计和开关请求均不变。不要因为同模型有多笔额度就按名称合并额度行。

<a id="r10"></a>
### 10. 样本外缺有效期仍通过 · 成立，不能只改 active

`usage/shared.ts:184–206` 的同步提取路径只验证模型名，允许未发放记录缺余额。`account.ts:403–414` 将不存在的有效期视为未过期，`461–468、522–530` 又只检前三条。四个有余额的 VALID 行，前三个剩余比例较低且开关均可读，第四个缺有效期，就会出现 active=4 且 pass。将到期和余额检查前移，样本只限制输出及开关读取。

```ts
// 替换原 expired、active 等判断。保留 measured 的余额过滤
const expiryKnown = (v: unknown): v is number =>
  typeof v === "number" && v > 0 && Number.isFinite(new Date(v).getTime());
const expired = (v: unknown) => expiryKnown(v) && v <= now;
const active = measured.filter(q => q.quotaStatus === "VALID" &&
  expiryKnown(q.quotaValidityPeriod) && q.quotaValidityPeriod > now);
const exhausted = active.filter(q => q.quotaTotal === 0);
const incompleteRows = quotas.filter(q =>
  !Number.isFinite(q.quotaTotal) || q.quotaTotal < 0 ||
  !Number.isFinite(q.quotaInitTotal) || q.quotaInitTotal <= 0 ||
  !expiryKnown(q.quotaValidityPeriod) ||
  (q.quotaStatus !== "VALID" && !expired(q.quotaValidityPeriod)));
// 生成 details 后
const partial = Boolean(failure) || incompleteRows.length > 0 ||
  details.some(row => row.auto_stop === null);
```

保留已证实耗尽/过期优先 warn，再判 partial 或无 active 为 unknown。提议增加 `incomplete_rows` 与 `auto_stop_checked`，开关仅代表已查样本，不扩大为全量开关结论。同步接口确实可能包含未发放项。若协议能明确区分未发放或永久有效，先独立分桶，再对参与统计的记录执行以上保守规则；未确认前不要将 0 当永久有效。无可计量记录仍走 NoData。

验收第四行缺日期、无效日期、恰好到期、异常状态、缺总额、余量 0 且未过期、已过期且余量 0、开关查询失败。固定 now，缺日期不计 active，已确认异常不可被其他未知行覆盖。验证排序打乱后全量指标不变。

<a id="r11"></a>
### 11. 指定模型时间窗及范围失真 · 成立

`core/doctor/window.ts:30、48` 默认 7 天，`account.ts:1125、1307` 把它交给报告，`account-model.ts:165` 只从 end 回退五分钟。`account.ts:132` 仍写跨模型。`core/doctor/check-report.ts:315–322` 同时填 window 与 declarations.window，因此从输入处统一，避免只改一层。

```ts
// account.ts，model 已 trim
const baseWindow = resolveDiagnosticWindow({}, Date.now());
const queryWindow: ResolvedWindow = model
  ? { ...baseWindow, start: baseWindow.end - 5 * 60_000 }
  : baseWindow;
// telemetry 分发处
// (surface, _localize, _identity, window) => readModelSamples(surface, model, window)
```

将 readModelSamples 第三参数换为 `window: ResolvedWindow`，内部 `const { start, end } = window`。给直接调用的测试显式传固定窗口，超时分支 structured 也补 window_start/end。`core/doctor/types.ts:75–82` 约定左闭右开，现有 212 行用 <=，建议同步改为 `point.timestamp >= start && point.timestamp < end`，并更新边界用例。无模型仍调用七天汇总，保留原 window_days。

范围通过第 12 项的公共入口生成。验收冻结时间，比较请求 startTime/endTime、报告两处窗口以及样本字段，差值恰为 300000 或 604800000。单模型用例断言 labelFilters.resourceId，超时、未运行及预演都不再声称跨模型覆盖。

<a id="r12"></a>
### 12. 签名查询归因错误 · 成立，区分预期范围与真实来源

`account-model.ts:88–102、150` 已区分 ListModelLimits 和 models/limits。错误来自 `ACCOUNT_FIELDS` 的固定“当前 Key”文案。签名身份可以独立于模型 Key。保留原 source，补机器可读鉴权域。可以在 `account.ts:1290` 将原 checks 映射替换为下列代码，统一覆盖跳过、失败和预演。第 1 项兜底也会经过此处。

```ts
const checks = ACCOUNT_FIELDS.map(({ id }) => {
  const row = byId.get(id)!;
  if (!model) return row;
  if (id === "account.recent_usage") return { ...row, scope: localize({
    "en-US": "Selected model, last five minutes",
    "zh-CN": "指定模型最近五分钟采样",
  }) };
  if (id !== "account.model_limits") return row;
  const source = row.structured?.source;
  const domain = source === "ListModelLimits" ? "openapi"
    : source === "models/limits" ? "apiKey" : null;
  const scope = domain === "openapi"
    ? { "en-US": "Selected model limits for the signing identity",
        "zh-CN": "签名身份下的指定模型限额" }
    : domain === "apiKey"
    ? { "en-US": "Selected model limits visible to this API key",
        "zh-CN": "当前模型 Key 可见的指定模型限额" }
    : { "en-US": "Selected model limits", "zh-CN": "指定模型限额" };
  return { ...row, scope: localize(scope),
    structured: { ...row.structured, auth_domain: domain } };
});
```

注意 `account-model.ts:85` 未确定站点时没有发送请求却填了 source。该分支改成 `{ model, planned_source: "ListModelLimits", limits: [] }` 或明确标记未发送并在映射中排除。失败若需展示尝试路径，用 attempted_source 并与实际取得的证据分开。验收仅签名、仅 Key、两者同在、无凭证、站点未知及预演；未取到数据不能虚构来源。

<a id="r13"></a>
### 13. 账号限额残留空间 · 成立

`account-model.ts:118–133` 在去重键忽略账号行的 workspace，值里却保留第一条。建议直接在 flatMap 创建值时改为下式。

```ts
return [{ scope, workspace: scope === "account" ? null : workspaceId, ...spec }];
```

若需要来源追溯，在归一化前收集 `Map<string, Set<string>>`，以现有 JSON 去重键为键，只收集账号行的非空来源，输出为排序后的 source_workspaces。来源不参与限额归属或去重。默认只输出 null 可减少无关空间信息。原有空间过滤、单位、周期和数值维度必须保留。验收交换 a/b 顺序得到相同账号行及文本；不同周期不合并，空间行只保留目标空间。

<a id="r14"></a>
### 14. 未知审计前置写成否 · 成立，已有测试固化了矛盾

`account.ts:905–932` 中，授权 true、审计开通 true、实例字段缺失、开关 true 时，auditReady=false、auditStateKnown=false，标题为未核验。968 行只检查授权是否为空。`doctor-account-evidence.test.ts:83–100` 恰好断言了 false/false。最小改动如下，保持既有未知分类。

```ts
audit_prerequisite_met: auditStateKnown ? auditReady : null,
audit_prerequisite_verified: auditStateKnown,
```

将该测试改为 `{ audit_prerequisite_met: null, audit_prerequisite_verified: false }`，保留 unknown/inconclusive 和标题断言。扩展验收已授权且审计关闭 → false/true；已开通、Ready、开关 true → true/true；授权未知 → null/false。现有开关 null 表示从未配置，不能与授权 null 混为一谈。若规定“已明确拒绝即前置不满足”，同时将 `status.slrAuthorized === false` 作为 auditStateKnown 的充分条件，再从同一结果派生标题、结构和建议。

<a id="r15"></a>
### 15. 开通状态未知仍提示开启 · 成立

`account-display.ts:237–250` 在 openStatus 未给、实例 Ready、开关 false 时进入启用建议。`monitor/delivery-enable.ts:115` 会拒绝无法确认的开通状态。`describeDelivery:304–319` 还可能先因开关关闭而告警。建议先保留可观测的开关事实，按以下函数决定下一步；此函数可供 16、17 共用，放进 shared 层，避免 monitor 反向依赖 doctor。

```ts
function deliveryStep(auth: boolean | null, service: TelemetryServiceStatus,
                      enabled: boolean | null) {
  if (auth === null) return "verify_role";
  if (!auth) return "authorize";
  if (service.openStatus === undefined) return "verify_service";
  if (!service.openStatus) return "activate";
  if (service.instanceStatus === "NotExist") return "provision";
  if (service.instanceStatus !== "Ready") return "verify_instance";
  return enabled === true ? "ready" : "enable_switch";
}
```

最小修复是在授权分支后、NotExist 判断前插入 `service.openStatus === undefined`，返回双语“请先核实服务是否已开通”。对 verify 分支只给 status 命令，避免附加“开通只对新请求生效”等暗示。若以整条链路就绪为检查目标，未知前置对应 unknown/inconclusive，另在 structured 保留已知关闭的开关。验收未知开通分别搭配 Ready、NotExist、缺实例和开关三态；均不提示直接打开投递。

<a id="r16"></a>
### 16. 监控授权丢失未知态 · 成立，需同时修改读取与展示

`monitor/delivery-status.ts:100–116` 使用 `shared/telemetry.ts:332–340` 的布尔读取器，`=== true` 已把缺字段、非布尔值折为 false。相反 `account.ts:997–998` 对同类响应保留 null。仅将 renderStatus 参数改 nullable 无法恢复丢掉的信息。传输直接拒绝时当前 Promise.all 也会拒绝，和成功响应缺字段是两条不同路径。

```ts
// shared/telemetry.ts。保留原布尔 API 给写操作，另增三态读取
export async function readSlrState(client: Client, slrType: TelemetrySlrType,
                                   workspaceId?: string): Promise<boolean | null> {
  const raw = await client.console(SLR_STATUS_API, {
    reqDTO: { ...(workspaceId ? { workspaceId } : {}), slrType },
  });
  const value = unwrapConsolePrimitive<unknown>(raw);
  return typeof value === "boolean" ? value : null;
}
// getTelemetrySlrAuthorized 原函数体
// return (await readSlrState(client, slrType, workspaceId)) === true;
```

monitor status 改调 readSlrState，参数和 JSON 字段为 boolean | null，显示 `null → Unknown`、`false → Not authorized`、`true → Authorized`。将 56 行替换为根据 deliveryStep 决策，仅 activate、provision、enable_switch 可给监控启用命令，因为该命令包含开通和建实例。未知和明确未授权均不能直接建议启用。写命令仍要求明确 true。同步检查 JSON 消费方的 nullable 类型和快照。验证 true、false、缺字段、字符串 "false" 以及网络错误；网络错误保留失败原因，不归为拒绝。

<a id="r17"></a>
### 17. 日志推理建议越过前置 · 成立，建议与实际执行保护要分开看

`log/status.ts:131–145` 把 false 视为已知，审计开关 true、推理开关 false 且两服务开通字段存在时，即使授权 false 或审计 openStatus=false 也会给 inference enable。`log/inference-enable.ts:38` 调用 `log/shared.ts:267–277` 实际只轮询审计开关，不能据此断言执行器已经检查了全部条件。`account.ts:973` 也只把推理状态传给建议函数，需一起修。

```ts
function logNext(s: LogServiceStatus) {
  const audit = deliveryStep(s.slrAuthorized, s.audit, s.auditSwitch);
  if (audit !== "ready") return { target: "audit", step: audit } as const;
  return { target: "inference",
    step: deliveryStep(s.slrAuthorized, s.inference, s.inferenceSwitch) } as const;
}
```

| 首个未满足条件 | 唯一建议 | 禁止出现 |
|---|---|---|
| 授权未知或 false | 分别提示核实、手动授权 | 所有 enable |
| 审计开通未知、实例未知或 NotReady | 查询审计状态或等待 | 推理 enable |
| 审计关闭或无实例 | 先确认开通或创建审计实例 | 推理 enable |
| 审计已开、Ready，开关 false/null | log audit enable | 推理 enable |
| 审计就绪，推理服务或实例未确认 | 核实推理服务 | 直接开推理开关 |
| 两者已开、Ready，只有推理开关 false/null | log inference enable | 重复开审计 |
| 全部就绪 | 无操作 | 任意 enable |

分别在 telemetry.test.ts、doctor-account-display.test.ts 和 doctor-account-evidence.test.ts 表测。对同一输入比对两个命令的建议、授权值和第 14 项字段；推理服务明确关闭时先提示核实开通流程，不把“已知关闭”说成未知。status 不执行任何开通。

<a id="r18"></a>
### 18. 生产文件错配提前退出 · 成立，建议先修裸 doctor

`core/config/loader.ts:73–81、107、370–376` 规定生产文件不得带 control_environment，预发文件必须带 pre。两种错配均抛 ConfigEnvironmentMismatchError。`runtime/create-cli.ts:139–142` 的 isConfigReadFailure 仅接受三类 I/O 错误，因此生产模式没有 preControlPlane 时不会恢复。`checks.ts:906–928` 的 config fail 诊断没有机会运行。

```ts
// create-cli.ts 的 catch 中。保留前面的 help/version 特例
const doctorRun = resolution.kind === "run" && resolution.path[0] === "doctor";
const bareDoctor = resolution.kind === "run" && resolution.path.join(" ") === "doctor";
recoverable = doctorRun && (isConfigReadFailure(error) ||
  (error instanceof ConfigEnvironmentMismatchError &&
    (bareDoctor || preControlPlane !== undefined)));
if (recoverable) sources.configPath = getConfigPath(sourcePlane);
```

这里特意只为裸 doctor 扩大恢复范围，保留已有预发恢复能力。核心验收为 `bl doctor --output json` 对两个方向均生成 config fail、退出 1，绝不读取错配文件内的凭证。agent 没有 config 行，若也恢复，须显式增加配置异常提示，避免无声忽略。其余 doctor 子命令保留原来的 I/O 降级范围。若要四入口全部对称，建议按下面的完整方案实施：

1. 在 runtime 捕获错配时仅对四个体检入口恢复，记录 `configEnvironmentMismatch: true` 与真实 configPath，使用空 file，保留 output、language 等展示设置。预发沿用 buildSources 的环境过滤，不可把原始 process.env 直接作为预发控制面来源。
2. 在鉴权中间件读取该标记，跳过错配域的注入和会话构造。`create-cli.ts:434–459` 的独立控制面加载也传递失败状态。禁止回落至另一个配置、刷新或重写文件。
3. 联网入口在任何 peek 或请求前生成带明确原因的未执行项，保留 account 十个固定 ID；独立输出配置诊断。不要仅删除 preControlPlane 条件后继续使用环境凭证。普通业务命令仍抛错。验收错配双向、合法生产、合法预发、非体检命令、坏 JSON、非法 BAILIAN_PRE，断言错配零请求、配置内容不变。

<a id="r19"></a>
### 19. PATH 时限不覆盖整个扫描 · 成立，有两类独立阻塞

`checks.ts:143–190` 用 Promise.race 限制等待时间，未取消 readdir/stat/realpath。即使 race 返回，底层操作也可能占用工作线程并延迟进程退出。`609–624、659` 又同步 realpath 和重复调用 versionOwnedByPathHit，后者 `115–136` 向上最多六层同步读包清单。当前默认每目录 250 ms、总计 2000 ms 只约束部分步骤，不能推断所有机器都会卡死。

建议先移除主进程重复 I/O，再为硬时限引入独立受控子进程。不要执行 PATH 搜到的任何 bl。以下为父进程监督逻辑示意，start、decode 由打包入口和消息校验器实现。

```ts
import type { ChildProcess } from "node:child_process";

function supervise<T>(start: () => ChildProcess, decode: (v: unknown) => T,
                      ms: number, fallback: () => T): Promise<T> {
  return new Promise(resolve => {
    const deadline = performance.now() + ms;
    let child: ChildProcess;
    try { child = start(); } catch { resolve(fallback()); return; }
    let done = false;
    const finish = (value: T) => {
      if (done) return;
      done = true;
      clearTimeout(timer);
      try { if (child.connected) child.disconnect(); } catch { /* IPC 已关闭 */ }
      try {
        if (child.exitCode === null && child.signalCode === null) child.kill("SIGKILL");
      } catch { /* 不阻塞父进程返回 */ }
      child.unref();
      resolve(value);
    };
    const timer = setTimeout(() => finish(fallback()),
      Math.max(0, deadline - performance.now()));
    child.on("error", () => { if (!done) finish(fallback()); });
    child.once("exit", () => { if (!done) finish(fallback()); });
    child.once("message", value => {
      if (done) return;
      try { finish(performance.now() < deadline ? decode(value) : fallback()); }
      catch { finish(fallback()); }
    });
  });
}
```

- Node 包使用固定随包 helper 入口、绝对路径运行时、stdio 为 ignore/ignore/ignore/ipc。单文件发布需在同一受信二进制中提供专用内部入口并校验 IPC，禁止递归进入普通 CLI。若某发布形态不支持，显式报告扫描未完成。使用最小环境，禁止继承凭证、加载钩子或执行 package scripts。父进程启动本身应避免同步访问待测挂载。
- 子进程接收目录、bin 列表、当前入口、包名和预算，完成枚举、访问判断、真实路径、去重、版本检查，按真实目录缓存包信息。限制清单大小，只读普通文件。结果含 `{path,target,version?}[]`、runningTarget、skipped、unexamined，父进程只比较数据。超时保守地把尚无确认结果的目录列为 unexamined，不能输出“未安装”。若需要保留部分命中，按目录发进度消息，最终帧才调用 finish。
- 清理异常可另记不含路径的诊断码，保持 error 监听直到 close。父进程不能无限等待退出确认。即使发出终止信号，内核不可中断 I/O 也可能推迟回收，承诺的是父进程有界等待。单纯换异步 API 或 worker 内 Promise.race 不能证明这一点。
- 验收用受控 helper 分别停在枚举、stat、realpath、读取清单，另测异常退出、错误帧、正常结果及迟到消息。外层测试进程测报告到达和 CLI 退出两段时间，给调度留余量，检查无重复输出、无挂起 IPC。分别跑 Node 和实际单文件发行物。不要用真实故障挂载做日常 CI。

<a id="r20"></a>
### 20. 任一执行位被当作可执行 · 成立，POSIX 文件权限

`(stat.mode & 0o111) !== 0` 仅说明某类身份有执行位。例如普通文件归当前非特权用户所有，模式 0o001，只有其他用户有执行位，当前所有者并不能执行。保留 isFile，替换权限位判断，放在 19 的同一时限内。

```ts
import { constants } from "node:fs";
import { access } from "node:fs/promises";

if (process.platform !== "win32") {
  try {
    await access(path, constants.X_OK);
  } catch (error) {
    const code = (error as NodeJS.ErrnoException).code;
    if (code === "EACCES" || code === "ENOENT" || code === "ENOTDIR")
      return { missing: true };
    return { stalled: true };
  }
}
```

目录本身不可读仍按 skipped，单个文件无执行权限不算安装，继续扫描。X_OK 是当前访问能力的近似检查，不能据此保证随后一定能启动。Windows 使用 PATHEXT。验收 mock access 拒绝、普通用户 0o001/0o100、目录、断链、正常链接，root 下不依赖 chmod 制造拒绝。

<a id="r21"></a>
### 21. 不可读目录显示未安装 · 成立，已有状态正确，摘要与建议错

`hosts.ts:156、190` 不可读时返回空数组和 warn；`hostSubcheck:294` 已正确优先处理。`summarizeStatesText:268` 对空数组返回未安装，`agent.ts:230–260` 又按是否有断链选择重装。应在 summarizeStatesText 开头和建议分流处同时处理。

```ts
// hosts.ts
if (scan.dirState === "unreadable") return {
  "en-US": "Cannot read the skills directory",
  "zh-CN": "无法读取技能目录",
};
// agent.ts，作为 localizedSuggestion 的第二参数
const fix = scan.dirState === "unreadable"
  ? { "en-US": "Check directory read and traversal permissions, then retry.",
      "zh-CN": "请检查技能目录的读取权限及父目录的访问权限，再复查。" }
  : scan.entries.some(e => e.state === "broken_link")
    ? LABELS.fixBroken : LABELS.fixAll;
```

聚合路径 `agent.ts:320–328` 和 `checks.ts:1065、1139` 同样区分 unreadable 与缺少 SKILL.md。混合故障按宿主给建议。验收 mock readdir 抛 EACCES 时标题和 evidence 含不可读、建议无 skill init；ENOENT、可读空目录、断链分别保留原判定。指定宿主不能带入其他宿主的 MCP 信息。

<a id="r22"></a>
### 22. 复查命令参数错误 · 成立，存在设置值时才会拼入

`emit.ts:23–34` 对四个入口统一处理非空值。`core/types/command.ts:269–293` 与 `runtime/resolve.ts:62–71` 决定参数可见性。doctor 与 agent 的 auth 为 none，auth 和 account 有 optionalConsole。配置继承 workspace 时离线提示可能无法解析；在线 dry-run 重放可能真的发查询。替换 structuredOutputCommand 的参数构造部分，后续沿用 quoteHintValue 与 formatCommand。

```ts
const args = [commandPath, "--output", "json"];
const filters: Array<[string, unknown]> = [];
if (commandPath === "doctor agent") filters.push(["--host", ctx.flags.host]);
if (commandPath === "doctor auth") filters.push(["--type", ctx.flags.type]);
if (commandPath === "doctor account") filters.push(["--model", ctx.flags.model]);
if (commandPath === "doctor auth" || commandPath === "doctor account") {
  filters.push(["--workspace-id", ctx.settings.workspaceId],
    ["--console-region", ctx.settings.consoleRegion],
    ["--console-site", ctx.settings.consoleSite]);
}
if (ctx.settings.dryRun) args.push("--dry-run");
```

dryRun 属于全局参数。复查如需保留显式 --config，应从已解析的非敏感配置名取值并按同一规则引用。禁止直接拼原 argv、Key、令牌或可能带凭证的 URL。验收对四入口做“生成参数 → 同一解析器重新解析”测试，覆盖带空格与单引号的值、离线继承 workspace、在线预演零请求。现有引号规则面向 POSIX，Windows 命令行需单独验证。

<a id="r23"></a>
### 23. 预发工作空间目录误路由 · 成立

`core/config/control-plane.ts:258–281` 将线上工作空间重写为 pre-maas，`core/client/client.ts:229–231` 的 baseUrl getter 已执行重写。`probe.ts:313` 把该值交给 modelCatalogPath。`.pre-maas.aliyuncs.com` 不满足 `.maas.aliyuncs.com` 后缀，普通 Key 因此命中公共路径。`core/config/model-endpoints.ts:77` 已有两种域名的锚定匹配。

```ts
// modelCatalogPath 内保留原有线上后缀兼容行为
const hostname = hostnameOf(baseUrl);
const compatible = kind === "token-plan" ||
  (hostname !== undefined &&
    (workspaceHost.test(hostname) || hostname.endsWith(".maas.aliyuncs.com")));
```

如果全量盘点证明线上没有正则以外的合法形式，可另行收紧旧后缀。不要用 includes("maas")。验收北京/新加坡线上和预发工作空间均为 `/compatible-mode/v1/models`，普通公共域名仍为 `/api/v1/models?page_no=1&page_size=1`，Token Plan 保持兼容，附加其他域名后缀不匹配。同步测登录验证和 doctor auth 的请求路径及响应形状。

<a id="r24"></a>
### 24. 国内预发严格解析遗漏 · 成立，区分站点识别和最终主机

`core/config/schema.ts:17–21` 的 REGIONS 只有三个公共 DashScope 入口。`token-plan/utils.ts:75–96` 已识别国际预发、两地预发工作空间，遗漏 `PRE_MODEL_STUDIO_HOST = modelstudio-pre.aliyuncs.com`。旧 modelStudioHost 会回退 cn，`tryModelStudioHost:110` 没有兜底，`account-model.ts:70–87` 因而可能未发请求即返回 unknown。

```ts
// 从 bailian-cli-core 同时导入 PRE_MODEL_STUDIO_HOST
if (
  hostname === PRE_MODEL_STUDIO_HOST ||
  hostname === "modelstudio.cn-beijing.aliyuncs.com" ||
  /^[a-z0-9_-]+\.cn-beijing\.(?:pre-)?maas\.aliyuncs\.com$/i.test(hostname ?? "") ||
  hostname === "dashscope.aliyuncs.com"
) return "cn";
```

这只确定站点。`tryModelStudioHost` 仍返回标准 cn 签名主机，`core/client/client.ts:539–548` 在预发配置下通过 `resolvePreOpenApiHost` 决定最终主机，保留签名前后校验。不要在工具函数硬编码直连预发。额外检查普通公共预发 `PRE_DASHSCOPE_HOST`，其在 control-plane.ts:268–277 可能由多个站点重写而来，不能仅凭共享主机猜 cn。

验收直接测 resolveModelStudioRegion 和 tryModelStudioHost，覆盖国内预发 → cn、国际预发 → intl、陌生域名 → undefined、后缀仿冒不匹配。另用模拟传输检查预发签名最终走正确站点。只测旧 modelStudioHost 会因默认值而漏报。

<a id="r25"></a>
### 25. 离线会话状态含义混淆 · 部分成立，差异真实，语义需明确

`doctor.ts:62` 和 `agent.ts:225、268、336` 无参数调用 doctorCredentialState；`auth.ts:708` 与 `account.ts:1301–1306` 传入实际会话结果。`local-context.ts:54–61` 的注释明确离线采用本地能力口径，`core/doctor/types.ts:59–65` 却只有 resolved/missing，无法让脚本从同名字段区分“可换取”和“已有会话”。仅 AK/SK 即可复现两种输出。这是契约歧义，没有证据表明离线真的换取了会话。

```ts
// 最小兼容改法，仅声明本次实际持有或读到的会话
const { apiKey, console: consoleCred } = context.auth;
const consoleReady = options.consoleSession ?? Boolean(consoleCred?.token?.trim());
return {
  apiKey: apiKey ? "resolved" : "missing",
  console: consoleReady ? "resolved" : "missing",
};
```

离线没读 OAuth 缓存时 missing 只能表示本次未取得，可在 identity.structured 标记 `console_cache_checked: false`、`signing_configured` 和 `console_oauth_configured`。若要求两入口对缓存也一致，另接入不刷新、不写盘的只读 peek，不能为离线新增网络。测试静态令牌、仅签名、仅 OAuth 声明、缓存命中、显式传 false 覆盖静态值以及独立预发源不可读。保留 `mergeAuthState` 的控制面隔离。

<a id="r26"></a>
### 26. 双语标题混排 · 成立

`account.ts:431–441` 先 localize，537–538 再把一个后缀拼入中英文。786 行的 total 同理，数字正常，缺 total 才会混排。`counting.ts:13–19` 已有 serverCountLabelText，可直接复用。只供当前语言显示的 evidence 可以继续 localize。

```ts
const sampleHeadline = !sampled
  ? { "en-US": "", "zh-CN": "" }
  : catalogTotal === null
  ? { "en-US": " (sampled " + models.length + ", catalog size unknown)",
      "zh-CN": "（抽样 " + models.length + " 个，目录总数未知）" }
  : { "en-US": " (sample " + models.length + "/" + catalogTotal + ")",
      "zh-CN": "（抽样 " + models.length + "/" + catalogTotal + "）" };
// 537、538 行末分别拼 sampleHeadline["en-US"] 和 sampleHeadline["zh-CN"]

// checkModelLimits 内，从 counting.ts 导入 serverCountLabelText
const label = serverCountLabelText(countValue(response.output?.total), quotas.length);
const total = localize(label); // 只供当前语言 evidence 使用
const en = typeof label === "string" ? label : label["en-US"];
const zh = typeof label === "string" ? label : label["zh-CN"];
// 794–795 的 localizedHeadline 使用以下对象
const titles = {
  "en-US": en + " limit row(s) visible to this key",
  "zh-CN": "当前 Key 可见限流记录 " + zh + " 条",
};
```

用中英文分别生成一次报告，断言同一输入的两份 conclusion 对象完全相同；再分别检查抽样已知、未知、未抽样和缺 total 时的固定词组。模型名本身可含多种语言，不要用“整行不能出现汉字”误杀合法数据。

<a id="r27"></a>
### 27. 技能建议丢译文 · 成立

`checks.ts:1132–1148` 的 checkAgent 只保存 suggestion。`core/doctor/check-report.ts:242–244` 在 suggestionI18n 缺失时调用 bilingual，把当前译文填入两栏。`agent.ts:251–260` 已采用推荐模式。最小替换保留三元表达式中的全部双语文案。

```diff
-    check.suggestion = localize(
+    Object.assign(check, localizedSuggestion(localize,
       broken.length > 0
         ... 原有的双语分支，按第 21 项分开不可读目录 ...
-    );
+    ));
```

以上为定位示意，省略行不能作为补丁直接执行。也可将原三元式赋给 `const fix: BilingualText`，再执行 `Object.assign(check, localizedSuggestion(localize, fix))`。分别跑断链、缺文件、未安装、不可读、正常，核对 `finding.nextSteps[0].action` 和 suggestionI18n 两种语言，正常时 nextSteps 为空。

<a id="r28"></a>
### 28. 联网无结论仍报本机无问题 · 成立，属于终端文案

`render.ts:427–433` 只看问题数。无凭证的在线 account 十项 unknown，completion=none、退出 0，仍可能出现“本机未发现需要处理的问题”。同屏已有计数与缺口数，不能据此说 JSON 将未知标为了 pass。保持退出码和结构化结果不变。

```ts
// footerSummaryLine 中替换 health，其余 openGaps 拼接保留
const health = problems.length > 0
  ? problems.length + " " + localize(LABELS.issuesFound)
  : report.mode === "offline"
  ? localize(LABELS.allClear)
  : report.completion === "none" || report.summary.counts.pass === 0
  ? localize({ "en-US": "No online verdict", "zh-CN": "联网检查未得出结论" })
  : report.completion === "partial" || open > 0
  ? localize({ "en-US": "No issues in verified checks", "zh-CN": "已核验项未发现异常" })
  : localize({ "en-US": "Online checks passed", "zh-CN": "联网检查通过" });
```

验收离线无问题、联网全部未运行、全部无结论、部分通过、顶层完整但子项有缺口、全部通过和存在 warn/fail。`core/doctor/check-report.ts:161–167` 的 completion 只计算顶层，不能用它代替 unverified。预演时若另传明确 dryRun 标记，可优先展示“预演，未发送查询”。

<a id="r29"></a>
### 29. 注册清单重复读取 · 成立，低概率并发一致性问题

`mcp/agent-config.ts:800、814` 第一次读取后统计 records，第 833 行调用 connectedMcpPaths，该函数 694 行再次 readManifest。若同一 serverCode 在两次间新增另一个登记，matchedRegistrationCount 可能大于 managedCount。`719` 还用对象引用比较 `target.managed !== record`，只传复制的 records 或只缓存计数都不够。

```ts
// 最小改动，connectedMcpPaths 末尾新增可选参数
// agentFilter?: NativeMcpAgent, snapshot?: RegistrationManifest,
// 原 try 块内替换为
manifest = snapshot ?? readManifest(configDir);
// inventory 调用末尾传 agentFilter, parsed
```

更彻底的重构是抽出接收 manifest 与 records 的内部匹配函数，将 705 行起的逻辑原样移入。独立调用 connectedMcpPaths 仍自行读一次并过滤；inventory 直接传 parsed 和 814 行 records，保留 serverCode 集合、宿主筛选、指纹匹配和不可读回调。两者都不得重新解析清单。此举只保证登记清单一致，宿主原生配置仍可能同时变化。

验收对清单路径单独计数，第一次读给快照 A，若二读则给不同 B。断言仅一次、使用 A、matchedRegistrationCount ≤ managedCount。另测损坏、空清单、过滤其他宿主、一个登记匹配多个路径只计一次。

<a id="r30"></a>
### 30. 联网测试环境隔离遗漏 · 部分成立，原定位已变化

`e2e/doctor.e2e.test.ts:596–605` 已展开 NO_CREDENTIAL_ENV，188–196 清理两组签名变量及临时令牌。该常量仍缺 BAILIAN_PRE 等设置。52–59、662–672、779–790、826–836 仍手写部分变量并依赖本地代理端口不可达。是否受污染取决于父环境及测试运行器已有清理。尤其 696–697 明确要求 team_plan 未运行，继承签名配置会改变分支。

```ts
// 定义在 NO_CREDENTIAL_ENV 之后，避免顶部常量初始化顺序问题
function doctorEnv(dir: string) {
  return {
    ...NO_CREDENTIAL_ENV,
    HOME: dir, USERPROFILE: dir, BAILIAN_CONFIG_DIR: dir,
    BAILIAN_PRE: undefined, BAILIAN_PRE_CONSOLE_ORIGIN: undefined,
    BAILIAN_PRE_CONSOLE_GATEWAY: undefined, BAILIAN_WORKSPACE_ID: undefined,
    HTTP_PROXY: undefined, HTTPS_PROXY: undefined, ALL_PROXY: undefined,
    http_proxy: undefined, https_proxy: undefined, all_proxy: undefined,
    NO_PROXY: undefined, no_proxy: undefined,
  };
}
// 在需要模拟传输失败的 test 内使用，configDir 为该用例的独立目录
const fetch = vi.spyOn(httpTransport, "fetch")
  .mockRejectedValue(new TypeError("fetch failed"));
const result = await runCommandInProcess(DOCTOR_ROUTES,
  ["doctor", "auth", "--type", "api-key", "--output", "json"],
  { ...doctorEnv(configDir), DASHSCOPE_API_KEY: "sk-fixture-unreachable" });
expect(fetch).toHaveBeenCalled();
expect(result.exitCode).toBe(0);
```

先铺基础环境，再覆盖该用例专用变量，尤其 307–314 和另一个预发用例必须在最后设置 BAILIAN_PRE=1。保留 141 行 restoreAllMocks 和目录 finally。无缓存场景断言 fetch 零次，缓存命中断言发生读取、未尝试换取或刷新，传输失败为 unknown 且无拒绝文案。用虚构的两套父进程变量和预发开关重复跑，结果应一致。测试不得依赖某代理端口无人监听。

<a id="r31"></a>
### 31. 二进制夹具目录未清理 · 成立

`doctor-probe.test.ts:554–560` 每次 binaryOf 都新建目录，只返回 payload 路径，调用方没有登记根目录。紧邻的 Windows 测试有自己的 finally，不能覆盖此处。建议只在 executable header parsing 的 describe 中维护目录集合，创建后立刻登记，确保 build 或断言抛错也能回收。将 afterEach 加到 vite-plus/test 导入。

```ts
const roots = new Set<string>();
afterEach(() => {
  for (const root of roots) {
    rmSync(root, { recursive: true, force: true });
    roots.delete(root);
  }
});
function binaryOf(build: (head: Buffer) => void, size = 512): string {
  const root = mkdtempSync(join(tmpdir(), "bl-doctor-bin-"));
  roots.add(root);
  const path = join(realpathSync(root), "payload");
  const head = Buffer.alloc(size);
  build(head);
  writeFileSync(path, head);
  return path;
}
```

现有顺序用例可用该集合。若改为 concurrent，改用测试上下文的逐例清理或每例 try/finally，避免交叉删除。验收同一用例多次创建、构建中抛错、重复运行，检查本次登记路径均已消失，禁止全局按前缀清理其他运行的目录。

## 建议交付顺序和合并验收

| 批次 | 编号 | 合并前可以观察到的结果 |
|---|---|---|
| A 异常及输出 | 1–3 | 十个账号项可完整输出，三种错误字段无虚构签名标记，终端无法被输入插入新行 |
| B 测试稳定性 | 4–6、30、31 | Linux x64 敏感卷、macOS arm64、Windows 原生均能区分平台行为，环境与目录可恢复 |
| C 数据与鉴权范围 | 7–13、23–26 | 无隐式换取，目标、时间窗、限额归属和抽样分母可由请求记录复核 |
| D 投递 | 14–17 | 同一输入在 doctor、monitor、log 的授权事实和建议一致 |
| E 本地诊断 | 18–22、29 | 错配文件不被使用，扫描有界退出，访问失败不建议重装，提示可重放 |
| F 文案 | 27–28 | 中英文转换不丢字段，联网无结论有明确提示 |

以下命令**尚未运行**，供后续获准实现时在独立 CLI 测试工作区使用。根 package.json 指定 pnpm 10.33.2、test 脚本为 vp test。先按项目要求准备依赖，测试环境仅用虚构配置与模拟传输。

```sh
pnpm exec vp test run packages/commands/tests/doctor-probe.test.ts \
  packages/commands/tests/doctor-report-hygiene.test.ts \
  packages/commands/tests/doctor-render.test.ts \
  packages/core/tests/client-openapi-success.test.ts \
  packages/core/tests/client-console-readonly.test.ts \
  packages/core/tests/openapi-provider.test.ts

pnpm exec vp test run packages/commands/tests/doctor-account-evidence.test.ts \
  packages/commands/tests/doctor-account-display.test.ts \
  packages/commands/tests/doctor-model-samples.test.ts \
  packages/commands/tests/doctor-mcp-registration.test.ts \
  packages/commands/tests/telemetry.test.ts \
  packages/core/tests/doctor-report.test.ts

pnpm exec vp test run packages/commands/tests/e2e/doctor.e2e.test.ts \
  packages/commands/tests/e2e/doctor-ask.e2e.test.ts
```

最后补跑新增的 runtime 配置、站点解析、PATH 子进程与平台测试，按仓库 CI 做类型检查和全量回归。逐项比较输出文本、JSON、调用记录、退出码与文件变更。只要未能取得证据，就应能从 reasonCode、completion 或明确的范围说明中看出限制。账号十项顺序以 head 的 ACCOUNT_FIELDS 和 E2E 断言为准，PR 描述中提到的余额、欠款不在该版本的十项内。

<a id="review-26dd10cd"></a>

## 2026-12-25 第二轮复核 · 26dd10cd

[PR #411](https://github.com/modelstudioai/cli/pull/411) 仍为 Open。目标基线 `main@0a2a6dff8f17afd00106ff60ab626567e85f3091` 未变。[本轮增量](https://github.com/modelstudioai/cli/compare/9a3f5abd6e8b9b8346978f151232f9827fca579a...26dd10cde31f2aac92f379e435679d392ba4cdf2) 从 `9a3f5abd` 到 `26dd10cde31f2aac92f379e435679d392ba4cdf2`，前进 1 个提交，共 40 个文件。上文保留首轮历史结论，当前判断以本节为准。

**建议修正后再合并。** 原 31 项中，28 项的原触发条件已处理，19、26 两项部分修复，6 仍不成立。原 P1 的数字码、终端换行、签名错误脱敏、架构与大小写测试已处理。新增问题集中在签名兼容分支、PATH 扫描的异常收尾及平台差异。下表中的“已修”针对原问题，不代表所有相邻分支均验收通过。

### 原问题逐条复核

| 原编号 | 判定 | 新版定位与验证依据 |
|---|---|---|
| 01 | 已修 | [probe.ts:160](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/probe.ts#L160) 只对字符串 trim。[account.ts:347](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L347) 的 guarded 在 1357 行包住单个 runner。数字 123 在片段中归一化为空码，无二次异常。保护范围不包括并发前的初始化。 |
| 02 | 已修 | [render.ts:186](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/render.ts#L186) 对 CR、LF、CRLF 和 Unicode 行分隔符作可见转义。[doctor-render.test.ts:448](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-render.test.ts#L448) 新增整份文本行数和原始 JSON 检查。 |
| 03 | 已修 | [client.ts:630](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/client/client.ts#L630) 对真实签名三字段按长度降序处理，清洗 Code、RequestId、消息及截断前正文。[account.ts:1163](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L1163) 还取签名快照。[client-openapi-success.test.ts:66](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/tests/client-openapi-success.test.ts#L66) 覆盖错误上下文。只确认原值回显场景。 |
| 04 | 已修 | [doctor-probe.test.ts:777](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-probe.test.ts#L777) 基于可执行文件的架构集合选 mismatch，未知架构不会混入反例。 |
| 05 | 已修 | [path-scan.ts:118](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan.ts#L118) 用目录列举的实际拼写访问文件。[doctor-path-scan.test.ts:294](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-path-scan.test.ts#L294) 在显式 Windows 模式下覆盖混合大小写。另有新平台问题见 R3、R4。 |
| 06 | 仍不成立 | [doctor-report-hygiene.test.ts:80](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-report-hygiene.test.ts#L80) 的输入与 101、107、163、175 行断言相符。无需按最初意见更换夹具。 |
| 07 | 已修 | [openapi-provider.ts:442](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/auth/openapi-provider.ts#L442) 对缺缓存、不可复用 STS 和读取错误分流。[account-model.ts:64](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account-model.ts#L64) 的 absent + Key 走 apiKey，indeterminate 不发请求。另见 R1、R5。 |
| 08 | 已修 | [models.ts:80](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/console/models.ts#L80) 保留原始有效总数与分组标志。[account.ts:411](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L411) 不再用短页覆盖总数。模拟 4/80 得到 sampled=true。分组页面的展示另见 R7。 |
| 09 | 已修 | [account.ts:418](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L418) 空集合直接 NoData，440 行按请求集合过滤。混入目录外耗尽行不改变健康结果，空目录的两个额度接口调用均为 0。 |
| 10 | 已修 | [account.ts:443](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L443) 校验日期，460 行检查全部返回的范围内行，589 行纳入 partial。第四行缺日期时 active 从 4 到 3，pass 变 unknown。未返回的模型不等同于已返回的坏记录。 |
| 11 | 已修 | [account.ts:1189](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L1189) 统一五分钟窗口，1364 行同步 scope。[account-model.ts:254](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account-model.ts#L254) 使用左闭右开，[doctor-account-evidence.test.ts:178](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-account-evidence.test.ts#L178) 比对报告与采样请求。 |
| 12 | 已修 | [account.ts:1374](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L1374) 按实际 source 写 auth_domain，未请求用中性范围。[account-model.ts:117](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account-model.ts#L117) 无可识别站点时仅标 planned_source。 |
| 13 | 已修 | [account-model.ts:150](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account-model.ts#L150) 账号行先置 workspace=null，再去重。[doctor-account-evidence.test.ts:431](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-account-evidence.test.ts#L431) 断言账号行和空间行分离。 |
| 14 | 已修 | [account.ts:1038](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L1038) 未核验时 met=null、verified=false，[doctor-account-evidence.test.ts:98](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-account-evidence.test.ts#L98) 修正旧断言。 |
| 15 | 已修 | [delivery-step.ts:21](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/shared/delivery-step.ts#L21) 在判断实例和开关前处理未知开通状态。[account-display.ts:266](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account-display.ts#L266) 对 verify_service 返回 unknown。 |
| 16 | 已修 | [delivery-status.ts:110](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/monitor/delivery-status.ts#L110) 改读三态，34 行保留 Unknown，61 行按前置决定是否展示启用命令。写命令的提示遗漏见 R6。 |
| 17 | 已修 | [status.ts:55](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/log/status.ts#L55) 审计未满足时不会进入推理分支。[account.ts:1016](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L1016) 复用同一建议。对目标服务自身关闭的处理见 R8。 |
| 18 | 已修 | [create-cli.ts:594](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/runtime/src/create-cli.ts#L594) 放行裸 doctor 的双向错配诊断。[doctor.e2e.test.ts:535](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/e2e/doctor.e2e.test.ts#L535) 同时检查普通命令仍拒绝、无凭证借用。生产模式未向所有在线子命令放宽，符合首轮最小方案。 |
| 19 | 部分修复 | [path-scan-child.ts:53](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan-child.ts#L53) 超时终止子进程，[path-scan.ts:156](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan.ts#L156) 把 realpath 和包版本读取移出父进程。但每目录预算仍不能中断等候，且末段超时丢失结果，见 R2。 |
| 20 | 已修 | [path-scan.ts:76](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan.ts#L76) 使用当前身份 X_OK。[doctor-path-scan.test.ts:241](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-path-scan.test.ts#L241) 新增非 root 的执行位、断链及符号链接覆盖。访问错误分流另见 R3。 |
| 21 | 已修 | [hosts.ts:259](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/hosts.ts#L259) 和 324 行在空列表前处理目录不可读，[agent.ts:246](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/agent.ts#L246) 使用权限建议，聚合也分宿主处理。 |
| 22 | 已修 | [emit.ts:26](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/emit.ts#L26) 按四个入口过滤参数，38 行附加 dry-run。[doctor-render.test.ts:131](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-render.test.ts#L131) 新增回归用例。 |
| 23 | 已修 | [model-endpoints.ts:130](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/config/model-endpoints.ts#L130) 复用 workspaceHost，[doctor-probe.test.ts:272](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-probe.test.ts#L272) 验证预发工作空间走兼容目录。 |
| 24 | 已修 | [utils.ts:92](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/token-plan/utils.ts#L92) 明确匹配 PRE_MODEL_STUDIO_HOST。此次增量未见对该国内主机的严格解析直接断言，建议补测。 |
| 25 | 已修 | [local-context.ts:55](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/local-context.ts#L55) 离线只计实际静态令牌，显式在线结果仍优先。离线未检查 OAuth 缓存时，missing 代表本次没有取得会话。 |
| 26 | 部分修复 | [account.ts:485](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L485) 抽样后缀已拆分，但 855–864 行仍把当前语言的缺总数标签拼进双语标题，见 R9。 |
| 27 | 已修 | [checks.ts:974](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/checks.ts#L974) 使用 localizedSuggestion 和双语 agentRepairSummary。 |
| 28 | 已修 | [render.ts:438](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/render.ts#L438) 区分离线、无结论、部分核验与完成。[doctor-render.test.ts:352](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-render.test.ts#L352) 新增完成度测试。 |
| 29 | 已修 | [agent-config.ts:694](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/mcp/agent-config.ts#L694) 优先使用传入的 manifestSnapshot，847 行传入 parsed，保留宿主过滤和对象引用。 |
| 30 | 已修 | [doctor.e2e.test.ts:179](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/e2e/doctor.e2e.test.ts#L179) 清理两组签名、预发开关，190 行补目录、代理、空间隔离。843、890、960、997 行用传输替身。 |
| 31 | 已修 | [doctor-probe.test.ts:575](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-probe.test.ts#L575) 逐例清理 binaryOf 登记的目录。 |

### 需要继续处理的问题

下列各项单独标注来源。R2 关联原 19，R9 关联原 26，不重复计为两次原问题。优先级按影响及可达范围评定。

| 编号 | 级别 | 来源 | 现象与建议 |
|---|---|---|---|
| R1 | P1 | 新增兼容分支 | 缺快照接口时客户端互递归，出现 RangeError。让状态读取单向委托。 |
| R2 | P2 | 原 19 的修复引入 | 全部目录报告进度后超时会建议安装。先判断扫描是否完整，再解释空结果。 |
| R3 | P2 | 扫描重构回归 | 坏候选挡住后续扩展名，I/O 故障被吞，macOS 丢失大小写兼容。恢复原有候选和错误语义。 |
| R4 | P2 | 新增测试 | Windows 下 PATH 测试用冒号拼路径，期望与实际拆分不同。用目标平台分隔符。 |
| R5 | P2 | 新增状态分类 | 静态签名配置不完整也按缺失处理，有 Key 时会切域。区分未配置与配置错误。 |
| R6 | P2 | 相邻旧行为未修透 | 启用命令的未知授权分支不可达。直接调用三态读取器。 |
| R7 | P3 | 新增展示不一致 | 有分组总数时英文证据仍声称服务未提供总数。区分单位不明与未返回。 |
| R8 | P2 | 新的建议路径 | 审计服务关闭、开关已开时仍给启用命令。按日志命令的实际能力给建议。 |
| R9 | P3 | 原 26 遗留 | 限额总数缺失时报告另一语言仍混排。复用双语计数函数。 |

#### R1 · 签名探测的兼容路径递归

[client.ts:228](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/client/client.ts#L228) 在 provider 缺少 probeSigningSnapshot 时调用 this.probeSigningState，后者在 242 行又调用 this.probeSigningSnapshot。[aliyun-types.ts:80](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/auth/aliyun-types.ts#L80) 两个方法都可选。用只实现 `probeSigningState: async () => "ready"` 的替身直接注入 Client，运行这两个原方法，Node 输出 `RangeError: Maximum call stack size exceeded`，之后 catch 将结果降成 indeterminate。**观察到栈溢出诊断和错误状态，未观察到整个 CLI 必然崩溃。** 当前内置 doctor 路径经 runtime/middleware.ts:520–524 包装，正常具备 snapshot，因此影响集中在扩展、旧实现与测试替身。

另一个表现是 [openapi-provider.ts:303](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/auth/openapi-provider.ts#L303) 包装器会对旧 provider 直接返回 absent，忽略其已实现的状态读取器。建议提取一个共享函数给 Client 和包装器，确保任何路径最多调用一次底层方法，完全不支持探测时保守返回 indeterminate。无 provider 与无本地静态凭证仍可判断为 absent。

```ts
async function readSigningProbe(p: OpenApiCredentialProvider): Promise<SigningProbe> {
  try {
    if (p.probeSigningSnapshot) return await p.probeSigningSnapshot();
    if (p.probeSigningState) return { state: await p.probeSigningState() };
    if (p.peekCachedOpenApiCredential) {
      const credential = await p.peekCachedOpenApiCredential();
      return credential ? { state: "ready", credential } : { state: "absent" };
    }
  } catch {
    return { state: "indeterminate" };
  }
  return { state: "indeterminate" };
}
```

Client 内有 provider 时调用上面的函数，无 provider 时走 openApiCred 或 absent，与 requireOpenApi 的优先级一致。包装器的两个方法都对**原始** provider 调用此函数，禁止把包装器本身传回。验收直接注入和经 bindOpenApiConsoleCredentials 各跑一轮，覆盖只有 state、只有 snapshot、只有 peek、三者皆无、读取抛错，检查返回值、调用次数和 stderr。不得调用可能刷新的 getCredential。

#### R2 · 版本读取超时导致误报未安装

[path-scan.ts:144](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan.ts#L144) 的 directory 消息只传目录名。全部目录遍历后才在 156–163 行读取当前真实路径和版本。此时任一操作卡住，[path-scan-child.ts:13](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan-child.ts#L13) 清空 hits、skipped 和 targets，又排除所有 completed，留下 `versionsComplete=false`、三个空数组。[checks.ts:374](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/checks.ts#L374) 的 blind 只看 skipped/unexamined，416 行先返回未找到，直到 444 行才处理版本缺口。

**已复现。** 用 EventEmitter 模拟子进程，依次给 /one 和 /two 发送 directory 消息，之后不发 result。原 supervisePathScan 等待 10 ms 后，把结果交给原 checkPath，输出“PATH 上未找到 bl”，建议“请安装发布包”。现有 [doctor-path-scan.test.ts:97](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-path-scan.test.ts#L97) 只模拟完成一个目录，[doctor.e2e.test.ts:298](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/e2e/doctor.e2e.test.ts#L298) 模拟完全无进度，均未覆盖最后阶段。

最小修复是在 checkPath 的两个空命中分支之前加以下判断，不要把未完整传回的状态描述为未安装。

```ts
if (uniqueHits.length === 0 && !scan.versionsComplete) {
  return {
    ...base, status: DoctorStatus.Warn, reason: null, headline,
    evidence: [...(blind ?? []), localize({
      "en-US": "The PATH scan did not return a complete result.",
      "zh-CN": "PATH 扫描未返回完整结果，无法确认安装情况。",
    })],
    ...localizedSuggestion(localize, {
      "en-US": "Check slow PATH entries and retry.",
      "zh-CN": "请检查响应缓慢的 PATH 目录后重试。",
    }),
  };
}
```

长期方案是在版本读取前发送一次包含已验证 hits、targets、skipped、unexamined 的完整枚举快照。父进程校验并保存，超时优先恢复该快照，runningTarget 未知时不判重复安装。[path-scan.ts:116](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan.ts#L116) 的 readdir 和 132 行的候选读取仍直接 await，250 ms 只是事后检查，父进程的实际定时器为 2000 + 1000 ms。若每目录需要硬上限，超时后终止该 worker 并用剩余总预算从下一目录继续，或明确只承诺总时限。另将 119 行的循环标签移至外层目录循环，避免 123 行和 144 行重复报告同一目录。验收最后一个目录后阻塞、首目录阻塞、半途退出、正常无安装四种输入，只有最后一种可建议安装。

#### R3 · PATH 候选选择和读取失败的三处回归

对照 [旧 checks.ts:254–277](https://github.com/modelstudioai/cli/blob/9a3f5abd6e8b9b8346978f151232f9827fca579a/packages/commands/src/commands/doctor/checks.ts#L254-L277) 和 [path-scan.ts:72](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan.ts#L72)、[path-scan.ts:126](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan.ts#L126)。本轮用真实扫描循环搭配内存文件系统替身验证了以下三条路径，未在原生 Windows 或不同格式的 macOS 卷上运行。

| 模拟输入 | 旧逻辑 | 新逻辑输出 |
|---|---|---|
| PATHEXT=.CMD;.EXE，bl.CMD 是目录，bl.EXE 为普通文件 | 第一项 missing，继续找 EXE | target=null 后仍 break，hits=[] |
| darwin，列举为 BL，按 bl 访问可成功 | 允许向文件系统确认 | exact.has("bl") 失败，未尝试 stat |
| 候选 stat 抛 EIO | stalled 计入 skipped | catch 返回 null，hits 和 skipped 均为空，versionsComplete=true |

修复时只把确定的缺失、断链、非普通文件及无执行权限归为不可用。其他 I/O 错误交给外层 catch，将目录列为未完整检查。macOS 应交由文件系统解析原始名称，避免在大小写敏感卷上反向误报。

```ts
// executableTarget 的最外层 catch。建议另将 access 的 EACCES
// 放在 access 自己的 catch 里处理，以区分 stat 阶段的目录访问失败。
const code = (error as NodeJS.ErrnoException).code;
if (code === "ENOENT" || code === "ENOTDIR" || code === "ELOOP") return null;
throw error;
```

```ts
// 调用处，沿用现有的 Windows byName 和扩展名次序
if (candidate === undefined) continue;
if (!windows && request.platform !== "darwin" && !exact.has(candidate)) continue;
const hit = join(directory, candidate);
const target = await executableTarget(hit, request.platform);
if (target === null) continue;
if (!seen.has(target)) {
  seen.add(target);
  result.hits.push(hit);
  result.targets[hit] = target;
}
break;
```

以上两段分别替换不同位置。保留 [path-scan.ts:76](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan.ts#L76) 的 X_OK，若访问被拒绝应在 access 局部返回 null。命中已见过的真实目标也要 break，因为已经找到该目录的优先候选。给 [doctor-path-scan.test.ts:294](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-path-scan.test.ts#L294) 增加首项是目录或断链的反例，并测 EIO 时其他目录仍有命中但报告不能为完全通过。

#### R4 · 新增超时测试仍有 Windows 固定失败条件

[doctor-path-scan.test.ts:34](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-path-scan.test.ts#L34) 的 request 默认读取 process.platform，第 99 行固定传 `"/one:/two:/three"`，期望完成 /one 后仅余 /two、/three。[path-scan-child.ts:18](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/path-scan-child.ts#L18) 在 Windows 用分号拆分。实际对 fallbackResult 传入 win32 得到 `["/one:/two:/three"]`。本例独立于磁盘和大小写，Ubuntu CI 通过也不能证明 Windows 断言成立。

```ts
// 在原测试中替换 request 的构造，或显式参数化两个平台
const dirs = ["/one", "/two", "/three"];
const requestPath = dirs.join(process.platform === "win32" ? ";" : ":");
const pending = supervisePathScan(startChild(child), request(requestPath), 10);
```

建议再把 platform 显式设为 linux、win32 各跑一次，输入和分隔符从同一参数派生。第 5 项涉及的旧测试已解决大小写问题，但 [doctor-probe.test.ts:1010](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-probe.test.ts#L1010) 还全局修改 process.platform，已有 in-process 扫描入口可直接传平台，建议去掉全局改写。

#### R5 · 静态凭证的缺失和配置错误未区分

[openapi-provider.ts:417](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/auth/openapi-provider.ts#L417) 捕获任意 CredentialError 就返回 absent，而 [resolver.ts:176–202](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/auth/resolver.ts#L176-L202) 区分 missing-openapi-pair 和 incomplete-openapi-flag/env/config。仅设置虚构的 BAILIAN_ACCESS_KEY_ID 后，原解析器抛出 incomplete-openapi-env，实测 readCachedSigner 与 limitRoute 在有模型 Key 时选择 apiKey。结果可能仍是有效的模型域证据，[account.ts:1374](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L1374) 会标注来源；问题是配置错误失去诊断机会。旧版 hasCredential 也会吞掉凭证异常，因此这里按**新状态接口的缺口**处理，不声称这种回退必然是首次出现。

```ts
// readCachedSigner 的静态分支
return {
  state: error instanceof CredentialError && error.reason === "missing-openapi-pair"
    ? "absent" : "indeterminate",
};
```

[account.ts:1165](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L1165) 还把签名状态收窄到 canOpenApi，1326 行对损坏缓存和无凭证给同一个 skippedOpenApi。建议保留三态至 team_plan，indeterminate 返回 unknown/inconclusive 和“无法核实签名配置”，absent 才显示缺凭证。若产品明确允许静态半配置时改用模型 Key，也应保留配置异常提示。验收完全缺失、只给 ID、只给 secret、缓存过期、损坏和有效组合，分别断言 route、请求次数与原因码。

#### R6 · 启用命令里授权未知的提示不可达

[telemetry.ts:340](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/shared/telemetry.ts#L340) 的 readSlrState 正确保留 null，但 349 行的 getTelemetrySlrAuthorized 通过 `=== true` 将其变成 false。364 行 requireTelemetrySlrAuthorized 使用了后者，因此 369、373、380、384 行的 null 分支都无法进入。用返回 null 的替身运行得到“遥测投递所需的服务关联角色（SLR）尚未授权”。旧版也会误报，这轮新增了未知文案但未接通。状态查询的原第 16 项已修，写命令依然会停止执行，未发现绕过授权。

```diff
- const authorized = await getTelemetrySlrAuthorized(client, slrType, workspaceId);
+ const authorized = await readSlrState(client, slrType, workspaceId);
  if (authorized === true) return;
```

保留其他调用方的布尔 API。增加 require 函数和 monitor/log enable 层测试。null 或非布尔值提示核实，false 提示授权，两者都不得创建角色、开通服务或修改开关。[doctor-delivery-step.test.ts:63](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/tests/doctor-delivery-step.test.ts#L63) 现有测试只验证读取器。

#### R7 · 分组目录的总数已经取得，证据仍说未披露

[models.ts:94](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/core/src/console/models.ts#L94) 展开 items 时设置 grouped=true，[account.ts:412](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L412) 随后谨慎地把模型分母置 null。这一处理合理。但 [account.ts:475](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L475) 据此一律写“总数未披露”。将 total=80 和一组含 4 个模型的 items 传入原 fetchModelList 与 checkFreeTier，实测 catalog_reported_total=80，证据却是“查询模型数 4（目录抽样，总数未披露）”。给定总数可能属于分组，也可能因小于实读量而不可用，不能直接当模型数，也不能说完全没有返回。

```ts
// sampleEvidence 中 catalogTotal === null 的分支
const unknownSize = reportedTotal === null
  ? { "en-US": " (catalog sample; total not reported)",
      "zh-CN": "（目录抽样，总数未披露）" }
  : { "en-US": " (catalog sample; model count not confirmed)",
      "zh-CN": "（目录抽样，模型总数未确认）" };
// 用 localize(unknownSize) 替换当前固定的未披露文案
```

建议对无 total、分组 total、total 小于实读、可比较短页四种情况同时检查 evidence、headline、catalog_reported_total 和 sampled。不要为修文本把 80 强填为模型总数。

#### R8 · 日志建议把开通服务等同于启用投递

[status.ts:69](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/log/status.ts#L69) 将 activate、provision、enable_switch 一律映射到日志 enable。模拟授权 true，审计 openStatus=false、instanceStatus=Ready、auditSwitch=true，推理也已开，实际建议仍含 `bl log audit enable`。旧版两个开关为 true 时没有这条建议。更常见的情形是服务未开且实例状态缺失，此时也生成同一命令。

对照 [log/shared.ts:325–356](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/log/shared.ts#L325-L356)，该命令只在实例 NotExist 时初始化存储，随后提交开关，未见与 [monitor/delivery-enable.ts:126](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/monitor/delivery-enable.ts#L126) 等价的明确开通步骤。可以确定建议和本地命令动作不完全对应，未用真实服务验证后台是否隐式开通。

建议对日志单独处理 activate，给出核实或开通目标服务、再执行 log status 的指引。只在确认服务已开且缺实例或开关未开时给对应 enable。不要改动 monitor 的启用能力。

```ts
const actionable = next.step === "provision" || next.step === "enable_switch";
const command = formatCommand(identity,
  actionable ? "log " + next.target + " enable" : "log status");
```

验收审计关闭与推理关闭分别搭配开关 true/false，断言无直接 enable；审计就绪且推理开关关闭时仍给 inference enable。若平台确认 init store 可开通服务，应按可调用该接口的确切实例状态放宽。

#### R9 · 限额缺总数的双语问题仍可复现

[account.ts:855](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/account.ts#L855) 在无 --model 的 checkModelLimits 中提前调用 serverCountLabel。模拟中文环境和 `{output:{quotas:[{model:"m"}]}}`，原函数产生英文标题 `至少 1 limit row(s) visible to this key`。免费额度的两个抽样后缀已拆开，不需要重改。用 [counting.ts:13](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/packages/commands/src/commands/doctor/counting.ts#L13) 的现成函数替换该处，保留 team_plan 当前语言证据所需的旧 import。

```ts
const count = serverCountLabelText(countValue(response.output?.total), quotas.length);
const total = localize(count); // 仅供当前语言的 evidence
const en = typeof count === "string" ? count : count["en-US"];
const zh = typeof count === "string" ? count : count["zh-CN"];
const titles = {
  "en-US": en + " limit row(s) visible to this key",
  "zh-CN": "当前 Key 可见限流记录 " + zh + " 条",
};
// 原 862–865 行改为 ...localizedHeadline(localize, titles),
```

验收无总数、0 和正整数三组，各用两种语言构建报告，断言 conclusion 两栏在切换当前语言前后保持一致。

### 验证边界与复测建议

本轮读取了增量文件、相关调用方、旧实现和测试。用 Node 22.22.3 的 TypeScript 类型擦除能力，经标准输入运行固定 SHA 中的局部方法。实验覆盖 R1 的直接注入、R2 的模拟 IPC 超时与原 checkPath、R3 的扫描循环、R4 的分隔符、R5 的异常分类、R6 的授权提示、R7 的分组元数据、R8 的建议生成、R9 的中英文标题，以及数字码、转义、虚构签名值、目录外记录、空目录和第四行缺日期。模拟部分包括文件系统、网络响应、凭证提供器、IPC、翻译及命令格式化。没有执行外部 CLI 仓库中的构建或全套测试，未验证原生 Windows、真实故障挂载、实际发布二进制和线上服务。文中建议代码未应用到 CLI。

建议先补 R1–R4 的失败用例，再做 R5–R9。除首轮测试清单外，新增的 `doctor-path-scan.test.ts` 和 `doctor-delivery-step.test.ts` 应一并运行。对 PATH 最少覆盖无进度、部分进度、全部进度无终帧、正常空结果四个阶段。对签名兼容至少覆盖直接 Client、包装 provider 两种接入。

**远端验证。** 只读查看 [GitHub Actions #51708194096](https://github.com/modelstudioai/cli/actions/runs/51708194096) 已有记录，没有触发或重跑。lint、类型检查、构建、4 个测试分片及[最终汇总检查](https://github.com/modelstudioai/cli/actions/runs/51708194096/job/159848567777)均通过。按分片日志核对了以下相关测试文件，括号为该文件报告的用例数。

- [分片 1](https://github.com/modelstudioai/cli/actions/runs/51708194096/job/159845692248) 包含 doctor-probe（55）、doctor-account-evidence（24）、doctor-delivery-step（22）、doctor-model-samples（6）、doctor-mcp-registration（5）。
- [分片 2](https://github.com/modelstudioai/cli/actions/runs/51708194096/job/159845692220) 包含 doctor-path-scan（16）。
- [分片 3](https://github.com/modelstudioai/cli/actions/runs/51708194096/job/159845692278) 包含 doctor.e2e（29）、doctor-ask.e2e（24）、doctor-render（21）、doctor-account-display（14）。
- [分片 4](https://github.com/modelstudioai/cli/actions/runs/51708194096/job/159845692339) 包含 doctor-report-hygiene（19）。

[工作流配置](https://github.com/modelstudioai/cli/blob/26dd10cde31f2aac92f379e435679d392ba4cdf2/.github/workflows/ci.yml#L61-L94) 的四个分片都运行在 Ubuntu，未覆盖 R4 的原生 Windows 条件。分片通过与本文局部反例并不矛盾。另从本节提取 R1、R2 建议代码独立执行，验证了无接口、只有 state、只有 snapshot、读取抛错四种状态和空结果超时时的 warn 与不建议安装。

<a id="review-51eaa7de"></a>

## 2026-12-25 第三轮复核 · 51eaa7de

[PR #411](https://github.com/modelstudioai/cli/pull/411) 仍为 Open，目标基线 `main@0a2a6dff8f17afd00106ff60ab626567e85f3091`。本轮核对 [26dd10cd → 51eaa7de 的全部 16 个文件](https://github.com/modelstudioai/cli/compare/26dd10cde31f2aac92f379e435679d392ba4cdf2...51eaa7de0d74d2d230e52abec55ce8f34548a77a)，共 1 个新提交。以下只重新判定第二轮 R1–R9 和相关变化，未重新审计整个仓库。

**原来 9 个具体反例均已修复，未复现上轮 P1。** 但跨平台测试仍有同类问题。建议合并前先修 T1 的 Windows 测试和 T2 的入口判断，再补 T3 的超时计数及 T4 的限额总数校验。T2–T4 在旧版已存在，本轮的新保护或测试没有完全覆盖这些边界。不要把下面的每条观察都当成这次提交引入的回归。

### R1–R9 逐项结果

| 编号 | 判定 | 当前代码、复测结果与覆盖范围 |
|---|---|---|
| R1 | 已修 | [client.ts:229](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/core/src/client/client.ts#L229)、[openapi-provider.ts:245](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/core/src/auth/openapi-provider.ts#L245)、[openapi-provider.ts:315](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/core/src/auth/openapi-provider.ts#L315) 改为单向调用 readSigningProbe。对原始和包装后的 provider 各测仅 state、仅 snapshot、仅 peek、均无、读取抛错五种形态，每种检查两个入口，20 条断言通过，未出现递归。另见 T5 中的双来源约束。 |
| R2 | 已修 | [path-scan.ts:176](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan.ts#L176)、[path-scan-worker-runtime.ts:44](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan-worker-runtime.ts#L44) 在真实路径和版本读取前发送枚举快照。[path-scan-child.ts:80](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan-child.ts#L80) 保存快照，[checks.ts:394](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/checks.ts#L394) 先判断不完整状态。无进度、目录均完成但无终帧、收到快照后超时或异常退出均不建议安装；正常扫描且没有命中才给安装提示。原有的每目录时限仍是软检查。 |
| R3 | 已修 | [path-scan.ts:73](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan.ts#L73) 区分不可用和意外 I/O 错误，[path-scan.ts:152](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan.ts#L152) 允许 macOS 文件系统处理大小写，155 行继续检查后续候选。首个 CMD 是目录时命中 EXE；stat 抛 EIO 时坏目录进入 skipped，后续正常目录仍有命中。 |
| R4 | 原用例已修 | [doctor-path-scan.test.ts:98](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/tests/doctor-path-scan.test.ts#L98) 为 Linux 和 Windows 分别传入分隔符，完成 /one 后都剩 /two 和 /three。[doctor-probe.test.ts:1006](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/tests/doctor-probe.test.ts#L1006) 不再修改进程平台。**新加的 EIO 测试又使用了冒号，见 T1。** |
| R5 | 已修 | [openapi-provider.ts:436](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/core/src/auth/openapi-provider.ts#L436) 只将 missing-openapi-pair 归为 absent。分别给 flag、环境变量、配置文件注入半对凭证，均为 indeterminate，即使有模型 Key 仍走 inconclusive。完全缺失时仍可选 apiKey，完整静态凭证选 openapi。[account.ts:1340](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/account.ts#L1340) 同步修正团队套餐的原因。 |
| R6 | 已修 | [telemetry.ts:364](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/shared/telemetry.ts#L364) 直接读取三态。布尔 true 放行，false 提示尚未授权，null 和字符串 "true" 都提示无法核验。每次仅调用一次状态接口。[telemetry.test.ts:388](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/tests/telemetry.test.ts#L388) 补了三条启用命令不得写入的用例。 |
| R7 | 已修 | [account.ts:488](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/account.ts#L488) 分开缺总数和总数不可比。实读 4 个模型，分组 total=80 或非分组 total=3 均保留原值并提示“模型总数未确认”。非分组 80 显示 4/80，缺失才显示“总数未披露”。 |
| R8 | 已修 | [status.ts:69](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/log/status.ts#L69) 将 activate 单独处理。审计和推理服务关闭各配开关 true/false，四种情况均提示控制台开通并用 log status 复查，无直接 enable。审计就绪、推理已开且开关关闭时仍给 inference enable。 |
| R9 | 已修 | [account.ts:880](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/account.ts#L880) 先生成双语数量再分别拼接。缺 total 时英文标题为 `at least 1 limit row(s) visible to this key`，中文标题不混入英文数量词。用两种语言构建时，两份 headlineI18n 一致。总数自身的可信度另见 T4。 |

### 本轮仍值得修改的地方

| 编号 | 优先级 | 来源 | 影响 |
|---|---|---|---|
| T1 | P2 | 本轮新增测试 | Windows 下新增的三组 EIO 测试会拼错路径，且 access 分支不可达。macOS 新测试假定卷忽略大小写。 |
| T2 | P2 | 旧逻辑与新增保护未衔接 | 当前入口 realpath 失败时，仍可能无依据地断言运行副本与 PATH 副本不同。 |
| T3 | P3 | 旧问题未完全清除 | 单个超时目录可计两次，用户会看到比实际目录更多的缺口。 |
| T4 | P2 | 旧逻辑，本轮测试固化 | 限额列表实读 1 条、total=0 或负值时，仍显示 0 或负数并判 pass。 |
| T5 | P3 | 有条件的兼容风险 | Client 同时收到 provider 和静态凭证时，探测和实际签名优先级不一致。未发现默认 doctor 入口同时注入二者。 |

#### T1 · 新增测试再次依赖操作系统和卷行为

[doctor-path-scan.test.ts:388](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/tests/doctor-path-scan.test.ts#L388) 把 badDirectory 与 goodDirectory 用冒号拼接后传给 request，默认平台来自第 38 行 process.platform。[path-scan.ts:112](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan.ts#L112) 的 Windows 路径按分号拆分。用 node:path.win32 和内存文件系统重放，实际只列举一次 `C:\fixture\bad:C:\fixture\good`，没有独立访问 good。改成分号后 stat 和 realpath 两例正确，但 [path-scan.ts:82](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan.ts#L82) 明确在 Windows 跳过 access，因而 access 的替身不会触发，两个文件都命中。

**建议同时修改分隔符和用例集合。** 在测试文件中导入 delimiter，替换 356 行和 388 行附近的构造。保留 Linux/macOS 的三个分支。

```ts
import { delimiter, join } from "node:path";

const ioOperations = process.platform === "win32"
  ? (["stat", "realpath"] as const)
  : (["stat", "access", "realpath"] as const);
// 将 test.each 的参数改成 ioOperations。
// 在原异步用例里使用下面的调用。
const result = await scanWithError(
  request([badDirectory, goodDirectory].join(delimiter)),
  () => {},
);
```

另一种写法是始终测三个分支，显式指定 access 用例的逻辑平台为 linux、按冒号拆分，并完整模拟 POSIX 文件操作。不要为了使测试通过，在 Windows 生产扫描中强制执行 X_OK。

[doctor-path-scan.test.ts:399](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/tests/doctor-path-scan.test.ts#L399) 只判断 darwin，却写入 BL 后无条件断言 bl 命中。本机对实际 /bin 只读运行扫描，LS 和 ls 均指向 /bin/ls；模拟大小写敏感卷时，只有 BL 的目录查 bl 正确返回空数组。可用真实卷能力计算预期并为两种语义各补一个独立的模拟用例。

```ts
// 从 node:fs 导入 existsSync。文件 BL 已由原用例创建并设为可执行。
const lower = join(root, "bl");
expect(result.hits).toEqual(existsSync(lower) ? [lower] : []);
```

另注意 [doctor-path-scan.test.ts:344](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/tests/doctor-path-scan.test.ts#L344) 用真实 symlink 创建断链。在缺少创建符号链接权限的 Windows 环境，夹具本身可能先失败。可用模拟 stat 抛 ENOENT 覆盖断链，保留无需特殊权限的真实目录反例。此项仅为环境风险，未在 Windows 原生复现。

#### T2 · 当前运行入口无法解析时仍会误判副本

本轮 [checks.ts:414](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/checks.ts#L414) 已对 runningTarget 未知时返回保守提示，能覆盖丢失终帧的路径。但 [path-scan.ts:184](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan.ts#L184) 在入口 realpath 抛错时把原始字符串当成真实目标，正常返回的终帧因此绕过这层判断。用 PATH 命中 /one/bl → /real/bl、入口 /link/bl 的 realpath 抛 EIO 重放，返回 runningTarget=/link/bl，[checks.ts:480](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/checks.ts#L480) 直接比较两个字符串，第 555 行显示“本次执行的副本不在 PATH 上”。两个路径可能是同一个目标，当前证据无法判定。

```ts
try {
  result.runningTarget = await realpath(request.entry);
} catch {
  // 入口可能是另一个软链接。保留未定义，让 checkPath 停止比较。
}
```

保留已有 hits、targets 和版本证据。把 [checks.ts:425](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/checks.ts#L425) 的“扫描中止”改成“未能解析当前运行文件，无法确认是否存在重复安装”，让超时和普通解析失败均适用。验收入口 EIO、断链、两个别名指向同一目标、两个已确认不同的目标。前两种不得提示删除副本，后两种分别按单一和不同安装处理。

#### T3 · 超时目录数随二进制名称数量增加

[path-scan.ts:140](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan.ts#L140) 的 directoryLoop 标签实际标在 bin 循环上。第 144 行 push 后，第 163 行 continue 会进入下一个 bin。[checks.ts:362](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/checks.ts#L362) 正常传入 bl 和 bailian。用固定时钟让唯一目录 /one 的 readdir 完成时耗时 300 ms，单目录预算 250 ms，总预算 2000 ms。结果 `unexamined=["/one","/one"]`，报告显示“2 个 PATH 目录因超时预算未及检查”。本轮已减少重复进度消息，未修正数组本身。

```ts
// 将标签放在 bin 循环上，但用 break 结束整组候选。
// 去掉 timedOut 变量和原来的 if (timedOut) continue directoryLoop。
bins: for (const bin of request.binNames) {
  for (const extension of extensions) {
    if (Date.now() >= dirDeadline) {
      result.unexamined.push(directory);
      break bins;
    }
    // 保留原有候选匹配、权限检查、去重及命中后的 break。
  }
}
progress(directory);
```

验收同一目录有 1、2、3 个候选名称时均只记一次，外层继续处理下一目录。上面的修改只纠正计数。[path-scan.ts:137](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan.ts#L137) 和 154 行仍直接 await，单目录 250 ms 不会抢占正在阻塞的调用。最终停止等待依赖 [path-scan-child.ts:164](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/path-scan-child.ts#L164) 的总预算加 1000 ms。若产品只要求整份扫描有界，建议把单目录预算描述为候选间的检查点。

#### T4 · 双语标题修好了，零总数与实读记录仍冲突

[doctor-account-evidence.test.ts:1001](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/tests/doctor-account-evidence.test.ts#L1001) 新增的三个输入都固定返回一条 quotas，total 分别为 undefined、0、5。第二个输入还会在第 1017 行要求标题写 0 条。[account.ts:880](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/commands/src/commands/doctor/account.ts#L880) 未验证 total 与本页条数的关系，888 行固定 pass。运行原 checkModelLimits 得到以下输出。

| 服务端 total | 本页条数 | 中文标题中的数量 | status |
|---|---:|---|---|
| 缺失 | 1 | 至少 1 条 | pass |
| 0 | 1 | 0 条 | pass |
| 5 | 1 | 5 条 | pass |
| -1 | 1 | -1 条 | pass |

这是原有的计数校验问题，双语修复本身有效。建议先核对接口是否把 0 作为“未统计”的哨兵值。不论约定如何，有记录时都不应把 0 或负数展示为精确总数。若协议明确 0 表示未知，将它按缺失处理；否则可以把明显冲突单独标成 inconclusive。

```ts
// checkModelLimits 在 quotas 已确认是数组之后
const rawTotal: unknown = response.output?.total;
const parsed = countValue(rawTotal); // 复用 account.ts 已有函数
const inconsistent = rawTotal != null &&
  (parsed === undefined || parsed < quotas.length);
const safeTotal = inconsistent ? undefined : parsed;
const count = serverCountLabelText(safeTotal, quotas.length);
// 保留新版 countEn、countZh 和 evidence 本地化逻辑。
// 将返回对象中对应字段替换为：
const verdict = {
  status: inconsistent ? DoctorStatus.Unknown : DoctorStatus.Pass,
  reason: inconsistent ? DoctorReason.Inconclusive : null,
  structured: { total: safeTotal ?? null, rows_read: quotas.length, workspaces },
};
```

若选择上述保守方案，在返回对象展开 verdict 并删除旧的 status、reason、structured，避免后写字段覆盖。对冲突输入增加解释，例“服务端总数小于已返回条数，仅展示本页下限”。测试把合法零总数配空数组，另测 0/1、负数、缺失、普通正数。保持两种语言对同一事实的表述一致，禁止只改标题却仍在结构字段里宣称 0 条。

#### T5 · 同时传入两种 OpenAPI 来源时，探测与签名选择不同

[client.ts:79](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/core/src/client/client.ts#L79) 和 84 行允许同时传入 openApiProvider 和 openApiCred。[client.ts:230](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/core/src/client/client.ts#L230) 优先选择静态值，而 [client.ts:240](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/core/src/client/client.ts#L240) 的 requireOpenApi 优先走 provider。以静态值存在、provider 返回 indeterminate 且 getCredential 拒绝的替身运行，探测输出 ready，随后获取签名失败。该条件与 R1 的互递归不同，旧实现已存在。[默认中间件](https://github.com/modelstudioai/cli/blob/51eaa7de0d74d2d230e52abec55ce8f34548a77a/packages/runtime/src/middleware.ts#L520-L544) 的 doctor account 路径使用 provider，未发现默认命令同时传两种来源。按扩展接入的兼容性问题跟踪即可。

```ts
async probeSigningSnapshot(): Promise<SigningProbe> {
  const { openApiProvider, openApiCred } = this.deps;
  if (openApiProvider) return readSigningProbe(openApiProvider);
  return openApiCred ? { state: "ready", credential: openApiCred } : { state: "absent" };
}
```

同步检查 peekCachedOpenApiCredential 的优先级。保留只读探测，不能通过调用 getCredential 验证状态。另一种做法是在构造参数类型上互斥两种来源，需先排查外部调用者。验收只给静态、只给 provider、两者都有但状态冲突、两者都没有。

### 复测范围与交付建议

此轮在 macOS arm64、Node 22.22.3 下按固定 SHA 读取源码，将相关 TypeScript 函数经标准输入交给 Node 执行。真实文件系统只读检查了 /bin 的大小写解析。其他输入根据需要替换了网络、文件系统、IPC、时钟、配置、翻译函数或身份提供器，不访问实际业务账户。Windows 使用显式 platform 及 node:path.win32 模拟，未在原生 Windows、大小写敏感 APFS、真实故障挂载上运行。局部实验不能替代 CLI 全量集成测试。未在 cli 仓库写文件、评论、提交、推送或触发 CI。

**建议代码自检。** 仅在内存中对扫描函数套用 T2 和 T3 的局部修改，同样的入口 EIO 转为“无法确认是否存在重复安装”，单个慢目录只计 1 次。单独验证 T4 片段，缺失/1、0/0、5/1 保持可解释，0/1 和 -1/1 返回 unknown 并显示至少 1 条。T5 片段在双来源冲突时保留 provider 的 indeterminate。没有将这些片段应用到 CLI。

**远端测试。** 只读核对 [本提交的 GitHub Actions](https://github.com/modelstudioai/cli/actions/runs/51712083994) 日志。质量检查及四个测试分片均成功。按四个分片日志合计 13,512 条通过、310 条跳过。此次有改动的 7 个测试文件共 382 条，其中 381 条通过、1 条跳过。

| 远端记录 | 本轮改动涉及的测试文件及日志计数 |
|---|---|
| [分片 1](https://github.com/modelstudioai/cli/actions/runs/51712083994/job/159858385458) | doctor-probe 55、doctor-account-evidence 30、doctor-delivery-step 30 |
| [分片 2](https://github.com/modelstudioai/cli/actions/runs/51712083994/job/159858385630) | openapi-provider 146、telemetry 92、doctor-path-scan 25（含 1 条跳过） |
| [分片 3](https://github.com/modelstudioai/cli/actions/runs/51712083994/job/159858385615) | 该分片通过，未分配上述 7 个文件 |
| [分片 4](https://github.com/modelstudioai/cli/actions/runs/51712083994/job/159858385383) | doctor-path-report 4 |

[最终汇总检查](https://github.com/modelstudioai/cli/actions/runs/51712083994/job/159860394824)也已通过。工作流使用 Ubuntu，不能据此排除 T1。建议在 Windows 上运行 doctor-path-scan.test.ts，分别验证 stat、realpath 两组错误注入，在 POSIX 上再覆盖 access。

<a id="review-5b4603da"></a>

## 第四轮复核 · 2026-12-25 · 5b4603da

[modelstudioai/cli #411](https://github.com/modelstudioai/cli/pull/411) 仍为 Open。审查版本 `feat/doctor@5b4603dacff1347a39c0f9d6719fc2902ae2edc9`，目标基线 `main@0a2a6dff8f17afd00106ff60ab626567e85f3091`。相对[第三轮的增量](https://github.com/modelstudioai/cli/compare/51eaa7de0d74d2d230e52abec55ce8f34548a77a...5b4603dacff1347a39c0f9d6719fc2902ae2edc9)共 1 个提交、8 个文件。

**T1–T5 均可关闭。** 本次增量未发现新的产品行为回归。建议补强一处 Windows 测试，避免将来删除错误处理时测试仍通过。

| 编号 | 级别 | 问题 | 位置 | 建议 |
| --- | --- | --- | --- | --- |
| U1 | P3 | `missing candidate` 未触发预设的 `stat` 错误 | [doctor-path-scan.test.ts:368](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/tests/doctor-path-scan.test.ts#L368)、[path-scan.ts:137](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/src/commands/doctor/path-scan.ts#L137) | 让首个候选出现在目录中，并断言错误分支命中一次 |

### 第三轮逐项验证

| 编号 | 结论与代码依据 | 验证结果 |
| --- | --- | --- |
| T1 | 已修复。[doctor-path-scan.test.ts:407](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/tests/doctor-path-scan.test.ts#L407)、[doctor-path-scan.test.ts:445](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/tests/doctor-path-scan.test.ts#L445) 使用平台分隔符和适用的操作集合，[doctor-path-scan.test.ts:458](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/tests/doctor-path-scan.test.ts#L458) 按实际卷判断大小写，Windows 用例也不再依赖创建符号链接。 | 模拟 Linux 的 stat、access、realpath 和 Windows 的 stat、realpath 分别抛 EIO，五组均仅跳过坏目录，命中好目录。原生 macOS 上只读扫描 `/bin/LS` 与 `/bin/ls`，两者均与实际文件系统一致。 |
| T2 | 已修复。[path-scan.ts:182](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/src/commands/doctor/path-scan.ts#L182) 解析失败时保留未知值，[checks.ts:414](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/src/commands/doctor/checks.ts#L414) 在有命中但运行目标未知时返回警告。 | 模拟入口 realpath 抛 EIO、PATH 命中一个有效文件，得到“无法确认是否存在重复安装”。另见 [doctor-path-report.test.ts:67](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/tests/doctor-path-report.test.ts#L67)、[doctor-path-report.test.ts:80](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/tests/doctor-path-report.test.ts#L80) 的同目标别名与不同目标对照。 |
| T3 | 已修复。[path-scan.ts:140](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/src/commands/doctor/path-scan.ts#L140) 预算耗尽时通过 `break bins` 退出两层循环。 | 目录读取模拟耗时 260 ms，单目录预算 250 ms。分别传入 1、2、3 个名称，均只记 1 个未检查目录、回调 1 次。对应 [doctor-path-scan.test.ts:353](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/tests/doctor-path-scan.test.ts#L353)。 |
| T4 | 已修复。[account.ts:880](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/src/commands/doctor/account.ts#L880) 校验总数，[account.ts:918](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/src/commands/doctor/account.ts#L918) 保留实读条数。 | 按“总数/实读”测试，缺失/1、0/0、5/1 保持通过。0/1、-1/1、非法字符串/1、1/2 均为 `unknown/inconclusive`，`total=null`，标题显示下限。中英文环境生成的双语标题相同。对应 [doctor-account-evidence.test.ts:1001](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/tests/doctor-account-evidence.test.ts#L1001)。 |
| T5 | 已修复。[client.ts:219](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/core/src/client/client.ts#L219)、[client.ts:231](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/core/src/client/client.ts#L231)、[client.ts:241](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/core/src/client/client.ts#L241) 均优先使用 provider。 | 仅静态凭证时可用，无来源时缺失。双来源下分别模拟 provider 有缓存、空缓存、读取报错、缺少只读接口，得到 ready、absent、indeterminate、indeterminate。没有回退到静态凭证，主动取凭证的调用次数为 0。对应 [openapi-provider.test.ts:676](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/core/tests/openapi-provider.test.ts#L676)。 |

### U1 · 让 Windows 用例真正覆盖列举后文件消失

[doctor-path-scan.test.ts:373](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/tests/doctor-path-scan.test.ts#L373) 仅在 `directory` 分支创建 `BL.CMD`。另一分支为该路径模拟了 `ENOENT`，但实际只写入 `bl.EXE`。[path-scan.ts:146](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/src/commands/doctor/path-scan.ts#L146) 先从目录映射查找候选名，未找到就直接继续。因此当前用例覆盖了首选扩展名不存在，遗漏了目录列举成功后文件消失的情况。[path-scan.ts:79](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/src/commands/doctor/path-scan.ts#L79) 目前能正确处理后一种情况。

**复现与反证。** 固定 `PATHEXT=.CMD;.EXE`，记录扫描器调用 `stat` 的顺序。仅在内存副本中移除 [path-scan.ts:79](https://github.com/modelstudioai/cli/blob/5b4603dacff1347a39c0f9d6719fc2902ae2edc9/packages/commands/src/commands/doctor/path-scan.ts#L79) 对 `ENOENT` 的处理，保持目录级异常处理不变，再跑同一组输入。

| 目录列举结果 | 当前实现的 stat 顺序 | 当前命中 | 移除该处理后 |
| --- | --- | --- | --- |
| 仅 `bl.EXE` | `bl.EXE` | `bl.EXE` | 仍命中，原断言无法捕获回归 |
| `BL.CMD`、`bl.EXE`，第一个 stat 抛 ENOENT | `BL.CMD` → `bl.EXE` | `bl.EXE` | 无命中，补强后的断言失败 |

**建议补丁。** 在现有参数化测试内做以下改动，沿用原来的清理逻辑。普通文件即可，不需要符号链接权限或真实删除竞态。

```diff
 const first = join(root, "BL.CMD");
+const missingStat = vi.fn();
 if (kind === "directory") mkdirSync(first);
 else {
+  writeFileSync(first, "fixture\n");
   vi.doMock("node:fs/promises", async (importOriginal) => {
@@
       if (String(path) === first) {
+        missingStat();
         throw Object.assign(new Error("missing candidate"), { code: "ENOENT" });
@@
 expect(result.hits).toEqual([second]);
 expect(result.skipped).toEqual([]);
+if (kind === "missing candidate") expect(missingStat).toHaveBeenCalledTimes(1);
```

验收时保留目录用例。文件消失用例须同时满足首个候选触发一次模拟错误、命中第二个候选、未跳过整个目录。若还想覆盖首个文件从未出现，可另保留一组仅创建 `bl.EXE` 的输入。

### 验证范围

逐文件核对本轮差异，使用 Node.js 从固定版本源码提取扫描、报告、限额及鉴权函数运行，替换外部依赖。额外复测 PATH 的四个对照场景，同一目标通过，不同目标报告两份安装，完整空扫描给出安装提示，存在未检查目录的空扫描不提示安装。

Windows 和 Linux 分支使用内存文件系统模拟，未在原生 Windows 或区分大小写的 macOS 卷上执行。本地未运行完整 CLI 测试套件，未连接业务服务。仅只读查看已有 CI，未触发工作流或向 PR 发表意见。

[GitHub Actions #1214](https://github.com/modelstudioai/cli/actions/runs/51714075622) 的 lint、类型检查、构建和四个测试分片均成功。按分片日志合计 13,526 项通过、310 项跳过。本轮改动的四个测试文件中，doctor-account-evidence 通过 34 项，doctor-path-report 通过 7 项，doctor-path-scan 通过 28 项、跳过 1 项，openapi-provider 通过 149 项。U1 需要上面的反证实验才能区分两种输入，绿色结果本身无法证明模拟错误已触发。

<a id="review-483dc478"></a>

## 第五轮复核 · 2026-12-25 · 483dc478

对象为 [modelstudioai/cli #411](https://github.com/modelstudioai/cli/pull/411)，审查版本 `483dc478055f8b57b8317f7d73127a3e008c2f8b`，基线 `0a2a6dff8f17afd00106ff60ab626567e85f3091`，PR 状态 Open。本轮把同事前一轮的 29 项与新一轮 30 项并列核对。下表的“成立”表示当前源码仍可进入该分支。条件成立的条目需要相应配置、异常或平台组合。静态评审未证明线上出现频率。

### 上一轮 29 项复核

| 编号 | 结论 | 核心证据 | 位置 |
| --- | --- | --- | --- |
| O1–O2 | 部分 | 日志目标参数只修了空间/配置；URL 已清理 query，但路径仍泄漏 | [status.ts:77](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/log/status.ts#L77) |
| O3–O9 | 基本修复 | 只读注入、权限码、空间页结构、到期整天数、无额度空值、团队总数下界、空间标识缺失均有对应代码；团队非法总数和空白空间标识仍漏 | [account.ts:773](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account.ts#L773) |
| O10–O11 | 已修复 | 先判断不支持地域，空间解析失败标为未发送遥测 | [account.ts:1316](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account.ts#L1316) |
| O12–O13 | 未修复 | 目录读取仍无单目录可终止时限，部分结果到枚举结束才上报 | [path-scan.ts:168](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/path-scan.ts#L168) |
| O14–O15 | 部分 | Unix 空项已保留；Windows 常见启动脚本可解析，失败时仍回退启动器路径 | [path-scan.ts:129](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/path-scan.ts#L129) |
| O16–O19 | 基本修复 | 跨宿主建议、配置根校验、技能行标识及报告风险透传已落地；风险标记未覆盖所有建议 | [check-report.ts:244](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/core/src/doctor/check-report.ts#L244) |
| O20–O25 | 已修复 | 测试默认拒绝非预期请求、凭证来源文案、权限建议、双语名称、指定宿主文案、软链数量均已有处理 | [agent.ts:268](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/agent.ts#L268) |
| O26–O27 | 部分 | 身份选择参数及提示行完整性已补；doctor/agent 仍漏配置，正文建议仍可拆命令 | [emit.ts:40](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/emit.ts#L40) |
| O28–O29 | 已修复 | 账号环境隔离补齐；候选文件先创建并断言 stat 异常次数 | [doctor-path-scan.test.ts:486](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/tests/doctor-path-scan.test.ts#L486) |

上一轮并未全部修复。重点遗留为目标参数保留不完整、URL 路径脱敏不足、目录级超时和部分进度丢失。其余问题中有多处已经修复，但新一轮提出了同一实现的边界输入。前一轮 U1 候选文件消失测试已修复，见 [doctor-path-scan.test.ts:486](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/tests/doctor-path-scan.test.ts#L486)。

### 新一轮 30 项逐项结论

| 编号 | 级别 | 判断与现象 | 建议 | 位置 |
| --- | --- | --- | --- | --- |
| N1 | P1 | 成立。Windows 参数引号不能阻止 PowerShell ;、$()、反引号等展开 | 命令按 shell 类型格式化。无法确定终端时不要输出可复制的危险值 | [command.ts:42](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/core/src/output/command.ts#L42) |
| N2 | P1 | 成立。monitor 状态建议只拼固定命令，丢失空间和配置 | 传入 settings，复用安全的目标参数生成器 | [delivery-status.ts:62](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/monitor/delivery-status.ts#L62) |
| N3 | P1 | 成立。log 建议仅保留空间和配置，遗漏站点、地域、委托身份 | 保存全部显式目标选择并做参数转义 | [status.ts:77](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/log/status.ts#L77) |
| N4 | P1 | 成立。URL 净化保留 pathname，秘密可通过路径泄漏 | 错误上下文只保留 origin 或统一占位符 | [probe.ts:221](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/probe.ts#L221) |
| N5 | P1 | 成立。建议整段 wrapText 可拆开命令参数，影响复制 | 正文可折行，命令独立完整成行 | [render.ts:347](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/render.ts#L347) |
| N6 | P2 | 成立，有边界。目录 read/候选读取无独立期限，外层 2 秒会终止整个扫描并漏后续目录 | 每目录独立可终止任务或按剩余预算抢占，超时继续后续目录 | [path-scan.ts:168](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/path-scan.ts#L168) |
| N7 | P2 | 成立。仅枚举结束发送一次 snapshot，后续目录阻塞时此前命中丢失 | 逐目录上报完整快照，父进程保存最近有效快照 | [path-scan.ts:204](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/path-scan.ts#L204) |
| N8 | P2 | 成立。已有其他命中且 blind 时仍宣称当前入口不在 PATH | 不完整扫描时改为未核验，保留已确认命中事实 | [checks.ts:541](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/checks.ts#L541) |
| N9 | P2 | 成立。Windows 启动器解析失败回退自身路径，可能伪造双安装结论 | 目标未知单独建模，阻止据此判冲突 | [path-scan.ts:129](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/path-scan.ts#L129) |
| N10 | P2 | 成立。Windows 脚本 readFile 无大小限制 | stat 后限长读取，并给过大文件未知目标状态 | [path-scan.ts:75](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/path-scan.ts#L75) |
| N11 | P2 | 成立。写操作风险标记仅覆盖部分 checks 分支 | 逐个建议分支标注并测 nextSteps.risk | [checks.ts:478](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/checks.ts#L478) |
| N12 | P2 | 成立。权限拒绝建议真实模型调用，却标 read | 改成权限核查；若建议调用须标潜在费用及确认 | [auth.ts:269](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/auth.ts#L269) |
| N13 | P2 | 条件成立。静态凭证优先来自本地上下文，若注入客户端与其不同会探测另一会话 | 诊断统一以客户端注入为准，来源信息单独记录 | [auth.ts:327](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/auth.ts#L327) |
| N14 | P2 | 成立。缓存读取异常吞掉并返回 undefined，等同缓存缺失 | 返回 absent/indeterminate/ready 三态 | [client.ts:213](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/core/src/client/client.ts#L213) |
| N15 | P2 | 成立。目录只校验数组，空值和缺模型标识项可作为成功响应 | 两类目录分别校验行结构，空页按接口总量验证 | [probe.ts:306](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/probe.ts#L306) |
| N16 | P2 | 成立。workspaceId 空白字符串被保留，可能错误去重 | trim 后判空并用归一化值作键 | [account-model.ts:41](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account-model.ts#L41) |
| N17 | P2 | 成立。团队明细非法 total 与缺失 total 混为 undefined | raw 存在但解析失败须 unknown，保留原始证据 | [account.ts:773](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account.ts#L773) |
| N18 | P2 | 成立。权益余量与到期时间仅判非空，非法类型可通过 | 检查有限非负数和有效时间 | [account.ts:843](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account.ts#L843) |
| N19 | P2 | 成立。限额空页/正总数及无模型标识行仍可通过 | 统一页面结构和总量一致性校验 | [account.ts:925](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account.ts#L925) |
| N20 | P2 | 成立。空间首页空而总数正不标 malformed | 空首页且总数正标异常，鉴权与账号复用 | [account-workspace.ts:44](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account-workspace.ts#L44) |
| N21 | P2 | 成立。零余量有效期未知进入 unhealthy，却未计入 exhausted | 统一告警及统计口径，未知有效期单列 | [account.ts:552](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account.ts#L552) |
| N22 | P2 | 成立。模型限额失败后的 scope 丢失预选鉴权域 | 请求前记录 planned_source，异常时仍输出 attempted_domain | [account.ts:1515](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account.ts#L1515) |
| N23 | P2 | 成立。词法软链目标先做存在性判断，父目录软链会使判断失真 | 以原软链路径检验并 realpath 后分类 | [hosts.ts:118](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/hosts.ts#L118) |
| N24 | P2 | 成立。技能条目 unreadable 落入重装建议 | 优先提示权限排查，避免误改安装 | [hosts.ts:265](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/hosts.ts#L265) |
| N25 | P3 | 成立。指定单模型未查目录却设置 catalog=1 | catalog=null，catalog_queried=0，target_models=1 | [account.ts:436](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/account.ts#L436) |
| N26 | P3 | 成立。doctor 与 doctor agent 的结构化提示不保留 config | 各入口均保留显式 config | [emit.ts:40](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/src/commands/doctor/emit.ts#L40) |
| N27 | P3 | 条件成立。hasCredential console 判断可换票能力，未检测缓存；语义易被误用 | 拆分可换票和已持会话能力，调用点选合适语义 | [client.ts:178](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/core/src/client/client.ts#L178) |
| N28 | P3 | 成立。测试固定 POSIX 单引号，未指定平台 | 注入 win32/posix 测试参数分别断言 | [doctor-render.test.ts:152](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/tests/doctor-render.test.ts#L152) |
| N29 | P3 | 成立。空 PATH 测试使用宿主 delimiter，Windows 解释不同 | 限定 POSIX 或显式传 platform:'linux' 与冒号 | [doctor-path-scan.test.ts:354](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/tests/doctor-path-scan.test.ts#L354) |
| N30 | P3 | 成立。日志集成测试固定单引号，Windows 下输出双引号 | 传平台或按平台生成期望命令 | [doctor-delivery-step.test.ts:259](https://github.com/modelstudioai/cli/blob/483dc478055f8b57b8317f7d73127a3e008c2f8b/packages/commands/tests/doctor-delivery-step.test.ts#L259) |

### 优先修复方案

**一、先修可复制命令与目标选择。** N1–N5、N26 共用一个命令生成入口，接收完整的目标选择信息和 shell 类型。数组先保留原始 argv，再按已知终端逐参数转义。Windows 无法判断用户使用 PowerShell 还是 cmd 时，显示参数化说明，不生成可直接复制执行的危险命令。文本渲染把命令放在单独一行，保留完整字符；宽度不足时允许水平滚动或超宽行。为 monitor、log、doctor 各路由分别验证空间、配置、站点、地域、委托身份和预演参数。特别要防止状态查看在空间 A，建议命令却操作默认空间。

**二、修错误证据泄漏。** N4 中 `redactUrlSecrets` 保留了 `pathname`。错误文本中用户配置的 URL 可能含有路径令牌。把地址归约为 `protocol + // + host`，对无法解析的地址使用固定占位符。不要把原始错误另写入 evidence、日志或结构化字段。用虚构令牌分别覆盖 userinfo、路径、query、hash、percent 编码以及异常 cause 链。

**三、让 PATH 扫描逐目录有界且保留进度。** N6–N10 是一组互相关联的修复。当前父进程总体超时能终止子进程，因此风险是后续目录被跳过以及已发现命中丢失，并非无限挂起主进程。单个目录读取、stat、realpath、脚本头读取需在可终止的工作单元里受目录期限约束。每完成一个目录发送包含 hits、skipped、unexamined、targets 的快照。父进程超时后采用最近快照并把未完成目录列为未知。Windows 启动器解析失败时目标应为未知，不应退回启动器自身路径参与判重。读取脚本只读取有限字节。报告只陈述已确认副本，扫描盲区下不判断当前运行副本不在 PATH。

**四、统一报告证据口径。** N13–N22、N25、N27 涉及凭证、页面和统计。为每个页面先校验根结构、行必需字段与总数关系，再计算状态。严格区分字段缺失与字段非法，未知值不参与已证实的零计数。指定模型时记录拟查询来源，即便请求失败也保留 `attempted_domain`。缓存会话使用三态探针，不能把读取异常折叠成未配置。所有写入或可能计费的建议在生成时声明风险，报告转换只负责透传。

**五、补跨平台测试。** N28–N30 的固定引号和 PATH 分隔符依赖测试运行平台。用显式平台输入分别核对类 Unix 与 Windows 的预期，并默认拒绝未匹配网络请求。主流程修复后还需跑 Windows runner，单靠 macOS/Linux 绿色结果不足以关闭这三项。

### 验证边界

本轮只读核对 GitHub 固定提交的源码与测试，未运行 CLI 仓库测试或真实服务请求。对安全与超时项给出可达代码路径和反例输入，实际影响取决于用户终端、配置、异常响应与文件系统。此文档只在 review-notes 仓库修改，未向 CLI PR 评论或提交。

<a id="review-70f23194"></a>

## 第六轮复核：当前剩余问题与详细修复方案

审查版本为 `70f23194054822cc4623e2c3e2f25acb340df046`。本节只保留本轮仍能从代码路径推出的问题。上一轮已经修复的配置恢复标识、业务响应解包、站点判断、空字符串筛选、限额矛盾总数、近期用量计数、套餐比例、PATH 未解析计数和平台测试问题不再重复。

### R1 · 只读模式仍注入控制台账号归属来源（P1）

位置：`packages/runtime/src/middleware.ts` 的 `consoleDependencies()`。

`readOnlyCredentials` 已阻止换票和 OpenAPI 账号来源注入，但返回对象仍无条件包含 `consoleAccountSources: control`。控制台请求链如果使用这个来源查询账号并缓存 UID，doctor 在线命令仍可能产生额外请求或配置写入。

修复时让只读模式完全不传入账号归属来源。普通业务命令继续保留该字段。验收要用没有缓存账号归属的配置运行两个 doctor 在线命令，断言不调用身份回填接口、不调用配置写入函数，配置文件保持不变。

### R2 · 成功 HTTP 状态下的未登录业务码覆盖不完整（P2）

位置：`packages/commands/src/commands/doctor/probe.ts` 的 `AUTH_API_CODES`。

当前已识别常见的 `tokenexpired` 和 `expiredtoken`，但服务端使用其他会话失效业务码时仍会落入普通 `server` 分支。

修复时集中维护实际服务端错误码，让业务码判断早于普通 HTTP 状态判断。不要根据自由文本模糊匹配。为每个未登录业务码增加 HTTP 200 测试，确认结果进入 `auth`。权限拒绝码仍进入 `permission`。

### R3 · 临时凭证复查缺少重新提供提示（P2）

位置：`packages/commands/src/commands/doctor/emit.ts` 和 `doctor/auth.ts`。

复查命令已经保留 `--base-url`，但临时 AccessKey、Secret 和 Security Token 不能写入命令。凭证没有保存到配置文件时，直接复制命令会改用另一套凭证。

修复时在结构化字段记录非敏感状态，例如 `credential_source: "temporary"` 和 `requires_reentry: true`，同时在文本提示中明确要求重新提供本次临时凭证。凭证内容、用户信息和查询参数不能进入报告。

### R4 · 控制台缓存异常消息仍可能原样进入报告（P2）

位置：`packages/commands/src/commands/doctor/auth.ts` 的 `cacheUnreadable` 分支。

`peekConsoleCredential()` 返回的异常消息直接拼入 `evidence`，底层错误可能包含配置路径、URL 或临时凭证片段。

修复时统一使用 `errorText(error, secrets)` 或 `redactSecrets(message, secrets)`，并限制错误文本长度。测试覆盖路径令牌、查询参数、AccessKey 和 Security Token 出现在异常消息中的情况。

### R5 · PATH 超时提前返回，但没有取消底层文件操作（P2）

位置：`packages/commands/src/commands/doctor/path-scan.ts` 的 `withinDeadline()`。

当前实现让扫描逻辑按时返回，但底层 `readdir`、`stat`、`readFile` 和 `realpath` 仍可能继续运行。在网络挂载或异常文件系统上，子进程会继续消耗资源。

修复时让每个目录任务接收 `AbortSignal`，超时或父进程取消时触发 abort。底层 API 不支持信号时，把单目录扫描放在独立 worker 中，超时后终止 worker。验收覆盖永不返回的 `readdir`、启动器读取和父进程提前取消。

### R6 · Windows 启动器大小检查存在竞态（P2）

位置：`packages/commands/src/commands/doctor/path-scan.ts` 的 `windowsLauncherTarget()`。

当前流程先 `stat` 判断大小，再调用 `readFile`。文件可能在两步之间增长，导致读取超过 `LAUNCHER_SCRIPT_LIMIT` 的内容。

修复时通过文件句柄限制最大读取字节数，而不是依赖前一次 `stat`。读取超限、失败或解析失败都返回未知目标，不能回退到启动器自身路径。

### R7 · 零额度且有效期未知时统计口径不一致（P2）

位置：`packages/commands/src/commands/doctor/account.ts` 的 `active`、`exhausted` 和 `unhealthy` 计算。

余量为零会触发告警，但 `exhausted` 只从有效期已知且未过期的 `active` 记录计算，报告可能同时显示告警和 `exhausted: 0`。

修复时先为每条记录生成统一状态 `active`、`exhausted`、`expired` 或 `unknown`，再从状态数组派生告警和所有结构化计数。有效期未知的零额度可以计入 `exhausted`，但同时保留 `expiry_unknown: true`。

### R8 · `hasCredential("console")` 混淆可换票能力和已有会话（P3）

位置：`packages/core/src/client/client.ts` 的 `hasCredential()`。

当前实现会因为存在 `resolveConsoleOpenApiCredential` 回调而返回 `true`。回调表示可以换票，不表示当前持有缓存控制台会话。

修复时拆分 `hasCachedConsoleSession()` 和 `canExchangeConsoleCredential()`。doctor 使用前者，普通业务命令按实际需求使用后者。增加静态凭证、缓存 OAuth 会话、只有换票回调和两者都没有的测试。

## 修复顺序与验收

先处理 R1 和 R4，确保诊断不写配置且不泄露异常信息。随后处理 R5 和 R6，验证扫描超时真正释放资源。再处理 R7，固定零额度、未知有效期和过期额度的统计口径。最后补齐 R2、R3 和 R8 的错误码、临时凭证和凭证能力契约测试。

验收至少包括 doctor 相关单测、OpenAPI 客户端单测、路径扫描单测和隔离 HOME 的 E2E。Windows 命令格式和 PATH 扫描测试需要在 Windows runner 上单独执行。

## 可直接参考的代码骨架

以下代码按当前 head 的函数和字段组织。接入时保留项目现有类型和本地化实现。

### R1 只读模式禁用账号归属来源

在 middleware 的 consoleDependencies 返回对象中使用条件字段：

    const accountSources = options.readOnly
      ? {}
      : { consoleAccountSources: control };

    return {
      settings: consoleSettings,
      consoleRecoveryHint: controlRecoveryHint(control),
      consoleCred,
      openApiProvider: provider,
      ...accountSources,
      ...(options.readOnly
        ? { consoleReadOnly: true }
        : {
            resolveConsoleOpenApiCredential: () =>
              provider.getCredential("console"),
          }),
    };

OpenAPI 账号来源也应沿用同一规则：

    ...(signingProvider
      ? {
          openApiProvider: signingProvider,
          ...(readOnlySigning
            ? {}
            : { openApiAccountSources: controlSources }),
        }
      : {}),

### R2 扩展会话失效错误码

在 probe.ts 集中维护业务错误码，先判断业务码再判断 HTTP 状态：

    const AUTH_API_CODES = new Set([
      "invalidapikey",
      "invalid_api_key",
      "nosuchkey",
      "invalidauthentication",
      "signaturedoesnotmatch",
      "authenticationfail",
      "tokenexpired",
      "expiredtoken",
      "sessionexpired",
      "invalidsession",
      "notloggedin",
      "loginrequired",
    ]);

    const apiCode =
      typeof error.api?.apiCode === "string"
        ? error.api.apiCode.trim().toLowerCase()
        : "";

    if (AUTH_API_CODES.has(apiCode)) return "auth";
    if (PERMISSION_API_CODES.has(apiCode)) return "permission";
    if (error.api?.httpStatus === 401) return "auth";
    if (error.api?.httpStatus === 403) return "permission";

### R3 标记临时凭证需要重新提供

只保存来源状态，不保存凭证值：

    const temporary =
      Boolean(flags.accessKeyId || flags.accessKeySecret ||
        flags.securityToken) &&
      !Boolean(
        sources.file.access_key_id ||
        sources.file.access_key_secret,
      );

    const replay = {
      credential_source: temporary ? "temporary" : "profile",
      requires_reentry: temporary,
    };

    const suggestion = temporary
      ? localize({
          "en-US":
            "Re-enter the same temporary credentials before rerunning.",
          "zh-CN":
            "重新运行前，请再次提供本次使用的临时凭证。",
        })
      : existingSuggestion;

### R4 统一清洗缓存异常

缓存探针应保留原始错误对象，在报告层统一清洗：

    if (peek.state === "indeterminate") {
      const message = errorText(peek.error, secrets).slice(0, 500);
      return {
        ...base,
        status: DoctorStatus.Unknown,
        reason: DoctorReason.Inconclusive,
        evidence: [message],
        suggestionRisk: "read",
      };
    }

如果只能得到字符串：

    const message = redactSecrets(
      String(cacheMessage),
      secrets,
    ).slice(0, 500);

### R5 让目录扫描真正可取消

用 AbortSignal 包住每个目录的操作：

    async function withDirectoryDeadline<T>(
      deadline: number,
      operation: (signal: AbortSignal) => Promise<T>,
    ): Promise<T> {
      const remaining = deadline - Date.now();
      if (remaining <= 0) throw new ScanDeadlineExceeded();
      const controller = new AbortController();
      const timer = setTimeout(
        () => controller.abort(),
        remaining,
      );
      try {
        return await operation(controller.signal);
      } catch (error) {
        if (controller.signal.aborted) {
          throw new ScanDeadlineExceeded();
        }
        throw error;
      } finally {
        clearTimeout(timer);
      }
    }

调用时把 signal 传给 readdir、读取和解析函数。底层 API 不支持取消时，把单目录扫描放到独立 worker，超时后终止 worker。仅使用 Promise.race 不能停止底层 I/O。

### R6 限制启动器读取长度

使用文件句柄最多读取上限加一个字节：

    import { open } from "node:fs/promises";

    async function readLauncherPrefix(path: string) {
      const handle = await open(path, "r");
      try {
        const buffer = Buffer.alloc(
          LAUNCHER_SCRIPT_LIMIT + 1,
        );
        const result = await handle.read(
          buffer,
          0,
          buffer.length,
          0,
        );
        if (result.bytesRead > LAUNCHER_SCRIPT_LIMIT) {
          return undefined;
        }
        return buffer
          .subarray(0, result.bytesRead)
          .toString("utf8");
      } finally {
        await handle.close();
      }
    }

超限、无法读取或无法解析时返回未知目标，不回退到启动器自身路径。

### R7 统一额度状态

先生成状态，再计算所有计数：

    type QuotaState =
      | "active"
      | "exhausted"
      | "expired"
      | "unknown";

    function quotaState(quota: Quota, now: number) {
      const amountValid =
        Number.isFinite(quota.quotaTotal) &&
        quota.quotaTotal >= 0 &&
        Number.isFinite(quota.quotaInitTotal) &&
        quota.quotaInitTotal > 0;
      if (!amountValid) {
        return { state: "unknown", expiryUnknown: true };
      }
      const expiryKnown =
        typeof quota.quotaValidityPeriod === "number" &&
        Number.isFinite(quota.quotaValidityPeriod) &&
        quota.quotaValidityPeriod > 0;
      if (!expiryKnown) {
        return {
          state: quota.quotaTotal === 0
            ? "exhausted"
            : "unknown",
          expiryUnknown: true,
        };
      }
      if (quota.quotaValidityPeriod <= now) {
        return { state: "expired", expiryUnknown: false };
      }
      return {
        state: quota.quotaTotal === 0
          ? "exhausted"
          : "active",
        expiryUnknown: false,
      };
    }

结构化结果同时保留 unknown 数量和 expiry_unknown 标记。

### R8 拆分控制台会话和换票能力

在 Client 中拆分两个语义：

    // 仅新增这两个语义明确的方法；hasCredential 的 apiKey/openapi
    // 分支继续复用现有实现，不要用一个“可换票”回调替代缓存会话判断。
    hasCachedConsoleSession(): boolean {
      return Boolean(this.deps.consoleCred?.token?.trim());
    }

    canExchangeConsoleCredential(): boolean {
      return Boolean(this.deps.resolveConsoleOpenApiCredential);
    }

    // doctor 需要的是“现在是否有会话”：
    const hasConsoleSession = client.hasCachedConsoleSession();
    // 需要发起换票的业务命令才使用这个判断：
    const canExchange = client.canExchangeConsoleCredential();

doctor 报告使用 hasCachedConsoleSession，普通业务命令判断换票能力时使用 canExchangeConsoleCredential。现有 hasCredential 的其他鉴权域分支保持不变；如果调用方需要同时表达两种状态，结构化字段应分别命名为 `has_cached_console_session` 和 `can_exchange_console_credential`。

<a id="review-298db9d3"></a>

## 第七轮复核：自动评审结论核验

- 日期：2026-12-25。
- 复核 head：`298db9d3c80854675d360d7cbe631f3fdd9a0f00`。
- 本轮为静态复核，未运行 CLI 仓库测试、真实服务请求或原生 Windows 测试；没有修改 CLI 仓库。
- 上一轮 R1–R8 在当前代码中均能看到对应修复。自动评审新增 5 项中，2 项 P1 和 2 项 P2 属实，另 1 项需要补充调用链测试后再定性。

### A1 · 模型回退不应改变控制面凭证（P1，条件性）

自动评审指出：命名配置缺少模型 Key 时回退到 default，可能同时借用 default 的 Console 会话。当前 `local-context.ts` 使用 `modelSources` 描述模型域，`sources` / `controlSources` 描述控制面；按当前调用链，模型回退并不会自动替换原始 `ctx.sources`，因此该问题尚未被静态代码直接证明。

但这是必须固定的边界，建议增加回归测试：命名配置 `team` 无模型 Key、`default` 有模型 Key 和 Console Token 时，模型查询可以走 default，而 Console / OpenAPI 查询、报告凭证来源和账号归属必须仍为 `team`。若测试能证明 `options.sources` 在某条路径上已被替换为回退配置，则该项升级为 P1 并按 A2 的域隔离方案修复。

### A2 · 模型回退覆盖共享恢复配置（P1，确认属实）

位置：[create-cli.ts:496-501](https://github.com/modelstudioai/cli/blob/298db9d3c80854675d360d7cbe631f3fdd9a0f00/packages/runtime/src/create-cli.ts#L496-L501)。当前 `setRecoveryConfigName("default")` 同时修改 `settings.recoveryConfigName` 和 reporter 的恢复配置。模型域回退后，Console 重新登录、日志开通、监控开通等控制面建议可能都指向 default，进而修改错误账号。

建议把恢复目标拆为鉴权域字段，不再用一个共享可变字段：

    interface RecoveryTargets {
      model?: string;
      control?: string;
    }

    ctx.setRecoveryTarget?.("model", "default");

    function recoveryConfigFor(
      domain: "model" | "control",
      settings: Settings,
    ): string | undefined {
      return domain === "model"
        ? settings.modelRecoveryConfigName
        : settings.controlRecoveryConfigName;
    }

模型 Key、API Key 失败提示只读取 `modelRecoveryConfigName`；Console、日志、监控和授权建议只读取 `controlRecoveryConfigName`。报告 target 中应同时保存两个非敏感配置名，避免转换层再次丢失域信息。

### A3 · 显式 default 的监控开通命令丢失配置（P1，确认属实）

位置：[delivery-status.ts:138-145](https://github.com/modelstudioai/cli/blob/298db9d3c80854675d360d7cbe631f3fdd9a0f00/packages/commands/src/commands/monitor/delivery-status.ts#L138-L145)。`commandTargetArgs()` 已支持 `recoveryConfigName`，但 `renderStatus()` 的 target 只传了 `configName`，没有传 `settings.recoveryConfigName`。当前激活 `team`、显式查看 `default` 时，复制建议可能不带 `--config default`。

建议直接补齐 target：

    renderStatus(
      cmsSlrAuthorized,
      status,
      deliverySwitch,
      identity,
      {
        workspaceId: settings.workspaceId,
        consoleRegion: settings.consoleRegion,
        consoleSite: settings.consoleSite,
        consoleSwitchAgent: settings.consoleSwitchAgent,
        configName: settings.configName,
        recoveryConfigName: settings.recoveryConfigName,
      },
      localize,
    );

并新增断言：`configName: "team"`、`recoveryConfigName: "default"` 时命令必须包含 `--config default`；没有显式 default 时仍应保留原有 profile 选择。

### A4 · 预发公共模型地址导致团队套餐查询跳过（P2，确认属实）

位置：[account.ts:854-887](https://github.com/modelstudioai/cli/blob/298db9d3c80854675d360d7cbe631f3fdd9a0f00/packages/commands/src/commands/doctor/account.ts#L854-L887)。当前先用 `tryModelStudioHost(ctx.client.baseUrl)` 判站点，再进入 `client.openApiQueryJson()`；但后者还会通过 provider 的 `resolveOpenApiHost()` 按缓存 OAuth / 签名凭证的站点重写主机。若 base URL 是公共或无法归因的地址、缓存凭证却明确绑定预发站点，当前会在安全解析之前提前返回 unknown。

修复应优先读取已经验证的控制面路由，再决定是否发请求；读取过程必须 cached-only，不得刷新 STS、换票或写配置。推荐新增只读方法，例如 `client.peekResolvedOpenApiHost(defaultHost)`，内部复用 provider 的 `resolveHost`，然后由 doctor 对最终 host 做严格 cn/intl/pre 校验。无法确定时仍应停止查询，不能回退到北京。

### A5 · MCP 损坏记录统计应先按宿主过滤（P2，确认属实）

位置：[agent-config.ts:828-848](https://github.com/modelstudioai/cli/blob/298db9d3c80854675d360d7cbe631f3fdd9a0f00/packages/commands/src/commands/mcp/agent-config.ts#L828-L848)。当前先对整个注册表计算 `malformedCount`，再应用 `agentFilter`。当指定宿主没有记录、其他宿主存在损坏记录时，会把其他宿主的问题带入本宿主的结果。

建议先构造目标宿主范围，再统计形状：

    const scopedEntries = Object.entries(parsed.registrations).filter(
      ([, record]) => !agentFilter || record?.agent === agentFilter,
    );
    const shaped = scopedEntries
      .map(([, record]) => record)
      .filter(
        (record): record is ManagedRegistration =>
          Boolean(record?.serverCode && record.agent),
      );
    const malformedCount = scopedEntries.length - shaped.length;

全局 `doctor` 仍统计全部宿主；指定宿主的 `doctor agent --host` 只统计该宿主，并分别覆盖“真正空清单”和“目标宿主内全为损坏记录”。

## 同一 head 仍需保留的其他问题

以下问题不是本轮自动评审列出的内容，但在当前 head 中仍未完全消除：

1. Windows 复制建议把危险参数替换为 `<value>`；该字符串本身含有 cmd 重定向符号，建议改为 `VALUE_REQUIRES_REENTRY` 等纯字母数字占位符。
2. Console 工作空间响应为 `list: []` 且缺少 `total` 时，`inspectConsoleWorkspacePage()` 仍可能被探针当作有效会话页面；应标记为 inconclusive，除非服务端明确返回 `total: 0`。
3. 模型限额记录包含 `null` 等非法行时，前面虽检测了缺少模型标识，后续 `quotas.map((quota) => quota.workspace_id)` 仍可能二次抛异常；应使用对象类型守卫后再取字段。
4. 遥测 overview 的 `usages` 若不是数组，`slice().map()` 可能抛异常；应先验证数组及每个条目的 key/value 结构。

## 本轮建议验收

- 命名配置模型回退、控制面凭证不回退：至少覆盖 `team → default` 和 `default → team` 两个方向。
- 显式 `--config default` 的日志/监控开通与重新登录命令必须携带正确配置。
- 预发 cn、预发 intl、公共地址 + 预发缓存凭证、无法归因地址四种站点组合均应有测试。
- MCP 指定宿主分别覆盖：无记录、目标宿主损坏、其他宿主损坏、混合正常记录。
- 对 `null` 限额行、空 workspace 页、非法 `usages` 载荷运行异常隔离测试，确保单字段 unknown 而不是抛出整个报告。
