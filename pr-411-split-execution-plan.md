# PR #411 拆分执行方案

## 1. 最终决定

不要继续在当前 feat/doctor 分支上追加修改，也不要把当前 PR 继续扩展成 doctor、认证基础设施、日志监控行为、Token Plan 和全局命令输出的综合 PR。

当前 PR 作为历史参考保留。新的实现必须从 main 重新创建分支，并按本文件拆成多个 PR。

目标固定为：

1. 第一个 PR 只交付 bl doctor 核心功能，不改变普通命令的用户可见行为。
2. 第二个 PR 单独交付只读鉴权基础设施，并证明普通命令行为不变。
3. 任何日志、监控、Token Plan、用量、全局命令格式化或恢复命令改动，都必须另开 PR。

## 2. 为什么不能继续当前分支

当前 PR head 为 298db9d3c80854675d360d7cbe631f3fdd9a0f00，相对 main 已有：

- 16 个提交；
- 101 个变更文件；
- 约 19,151 行新增、656 行删除；
- 多次 merge commit；
- 同时修改 commands、core、runtime、CLI 路由、认证、日志、监控、Token Plan、usage、MCP 和测试。

提交标题虽然大多包含 doctor，但实际 diff 已经把 doctor 修复和普通命令行为改造混在一起。继续在该分支开发会导致：

- 无法用一个清晰 diff 证明“只增加 doctor”；
- 每次修复 doctor 都可能改变普通命令；
- 评审者无法区分功能代码、基础设施代码和回归修复代码。

结论：从干净 main 重新开始。不要把当前 16 个提交整体 cherry-pick 到新分支。

## 3. PR 拆分结构

### PR A：Doctor 核心功能

建议分支：feat/doctor-core

建议标题：feat: add bl doctor core diagnostics

只负责：

- 离线 doctor 检查；
- doctor report 结构；
- doctor 文本和 JSON 输出；
- doctor agent / MCP 离线检查；
- doctor 命令注册；
- doctor 专用测试。

PR A 不联网，不刷新凭证，不修改普通命令，不修改全局认证和命令生成逻辑。

### PR B：只读鉴权基础设施

建议分支：feat/doctor-readonly-auth

建议标题：feat: add cached-only credential probes for doctor

只负责：

- cached-only OpenAPI provider；
- Console 缓存会话探测；
- signing credential 状态探测；
- consoleReadOnly；
- doctor 在线 auth/account 探针所需的 runtime 注入。

PR B 不修改 log、monitor、token-plan、usage 的业务行为。

### PR C：恢复目标和命令生成

只有产品明确需要时才创建。

建议分支：feat/command-recovery-targets

只处理：

- configName 和 recoveryConfigName；
- model / control 鉴权域的恢复目标分离；
- workspace、site、region、委托身份透传；
- log / monitor / auth 的建议命令；
- Windows shell 参数渲染。

PR C 不是 doctor 核心 PR。

### PR D：共享业务数据和地域解析

如果需要修改 Token Plan、telemetry、MCP 或 quota 的既有行为，另开 PR。每个 PR 只解决一个共享模块的问题，并运行该模块原有测试。

## 4. PR A 必须保留的文件

### 4.1 Doctor 专属实现

完整保留：

    packages/commands/src/commands/doctor/**
    packages/core/src/doctor/**

这些目录中的代码只能被 doctor 使用。不得把 doctor 的状态、渲染或证据逻辑反向塞进普通命令。

### 4.2 最小命令注册

允许保留：

    packages/commands/src/index.ts
    packages/cli/src/commands.ts

只保留 doctor、doctor auth、doctor agent、doctor account 的注册。

packages/cli/src/main.ts 只有在包含 doctor 路由初始化时才保留对应最小 hunk。与 doctor 无关的 unknown-command、help、全局错误文本变化必须移除。

### 4.3 Doctor 专用测试

允许保留：

    packages/commands/tests/doctor-*.test.ts
    packages/commands/tests/e2e/doctor*.e2e.test.ts
    packages/core/tests/doctor-report.test.ts

packages/core/tests/client-console-readonly.test.ts 只有在 PR A 同时包含只读客户端基础能力时才保留，否则移动到 PR B。

### 4.4 Doctor 文档

允许保留：

    docs/agents/doctor-change.md
    skills/bailian-cli/references/commands/doctor.md

文档只能描述 doctor 入口、报告契约、只读边界和测试要求。不要在该 PR 中顺带修改通用 auth 或 error-handler 规范。

## 5. PR B 必须保留的文件

PR B 允许修改以下文件，但每个修改必须是新增只读能力，不能改变默认行为：

    packages/core/src/auth/aliyun-types.ts
    packages/core/src/auth/index.ts
    packages/core/src/auth/openapi-provider.ts
    packages/core/src/auth/types.ts
    packages/core/src/client/client.ts
    packages/core/src/client/console-session.ts
    packages/runtime/src/middleware.ts

允许新增的语义包括：

    readOnlyCredentials: true
    cachedOnly: true
    client.peekConsoleCredential()
    client.probeSigningSnapshot()
    consoleReadOnly: true

PR B 必须满足：

- 普通命令不传 readOnlyCredentials 时，认证路径与 main 完全一致；
- doctor 不调用 refresh、exchange、save；
- cache 不可读和 cache 不存在必须是两个状态；
- Console 缓存会话和“可以换票”必须是两个状态；
- model credential 和 control-plane credential 必须分别来源于各自配置；
- 只读路径不能写入配置、遥测账号或恢复配置。

## 6. 必须从 PR #411 移除的文件

以下文件的普通命令行为不属于 doctor 核心功能，应从 PR A 移除：

    packages/commands/src/commands/auth/login-api-key.ts
    packages/commands/src/commands/log/**
    packages/commands/src/commands/monitor/**
    packages/commands/src/commands/token-plan/**
    packages/commands/src/commands/usage/**
    packages/commands/src/commands/shared/delivery-step.ts
    packages/commands/src/commands/shared/telemetry.ts
    packages/commands/src/commands/shared/workspace.ts
    packages/commands/src/commands/alert/shared.ts

这些文件如果确实需要修改，必须新建独立 PR，并明确写出普通命令的行为变化。

以下全局文件也不能因为 doctor 需求直接进入 PR A：

    packages/core/src/output/command.ts
    packages/runtime/src/create-cli.ts
    packages/runtime/src/error-handler.ts
    packages/runtime/src/registry.ts
    packages/core/src/config/loader.ts
    packages/core/src/config/model-endpoints.ts
    packages/core/src/console/models.ts

如果只是 doctor 需要安全命令输出，应在 doctor 内新增专用函数，而不是修改全局 formatCommand。

## 7. 当前 PR 中各类改动的处理决定

| 改动类别 | PR A | PR B | 是否默认保留 |
| --- | --- | --- | --- |
| doctor 专属源码 | 保留 | 不放 | 保留 |
| doctor 报告契约 | 保留 | 不放 | 保留 |
| doctor 离线测试 | 保留 | 不放 | 保留 |
| cached-only provider | 不放 | 保留 | 保留 |
| Console 缓存探测 | 不放 | 保留 | 保留 |
| 普通 auth login 行为 | 不放 | 不放 | 移出 |
| log / monitor 用户提示 | 不放 | 不放 | 移出 |
| Token Plan / usage 行为 | 不放 | 不放 | 移出 |
| 全局 shell quoting | 不放 | 不放 | 移出 |
| recoveryConfigName 全局变更 | 不放 | 不放 | 移出 |
| telemetry / workspace 共享行为 | 不放 | 不放 | 移出 |
| MCP 现有清单统计行为 | 不放 | 不放 | 移出 |

表中的“移出”不是删除实现，而是从 PR #411 拿掉，等有独立需求时重新设计和提交。

## 8. 新分支的具体操作

以下命令必须在 CLI 仓库执行，不要在 review-notes 仓库执行。

### 8.1 备份当前分支

    git fetch origin
    git switch feat/doctor
    git tag pr-411-scope-backup-298db9d3 298db9d3c80854675d360d7cbe631f3fdd9a0f00
    git push origin pr-411-scope-backup-298db9d3

如果远端已经存在同名 tag，不要覆盖，换一个新的备份 tag 名称。

### 8.2 创建 Doctor 核心分支

    git switch -c feat/doctor-core origin/main
    git status --short

此时工作区必须为空。如果有输出，停止操作，先处理未提交修改。

### 8.3 迁移 Doctor 专属文件

在新分支上只迁移以下路径：

    git restore --source=pr-411-scope-backup-298db9d3 -- \
      packages/commands/src/commands/doctor \
      packages/core/src/doctor \
      packages/commands/tests/doctor-account-display.test.ts \
      packages/commands/tests/doctor-account-evidence.test.ts \
      packages/commands/tests/doctor-delivery-step.test.ts \
      packages/commands/tests/doctor-mcp-registration.test.ts \
      packages/commands/tests/doctor-model-samples.test.ts \
      packages/commands/tests/doctor-path-report.test.ts \
      packages/commands/tests/doctor-path-scan.test.ts \
      packages/commands/tests/doctor-probe.test.ts \
      packages/commands/tests/doctor-render.test.ts \
      packages/commands/tests/doctor-report-hygiene.test.ts \
      packages/commands/tests/e2e/doctor-ask.e2e.test.ts \
      packages/commands/tests/e2e/doctor.e2e.test.ts \
      packages/core/tests/doctor-report.test.ts \
      docs/agents/doctor-change.md \
      skills/bailian-cli/references/commands/doctor.md

不要直接恢复 packages/cli/src/main.ts、packages/core/src/output/command.ts 或 packages/runtime/src/create-cli.ts 整个文件。它们必须逐 hunk 检查，只保留 doctor 注册所需的最小代码。

### 8.4 迁移最小注册改动

手工把当前 PR 中与 doctor 相关的最小注册内容加入：

    packages/commands/src/index.ts
    packages/cli/src/commands.ts

不要把其他命令的 import、help、错误文本或全局选项一起迁移。

### 8.5 检查 PR A 的范围

执行：

    git diff --stat origin/main...HEAD
    git diff --name-only origin/main...HEAD

PR A 出现以下路径时必须停止并重新拆分：

    packages/commands/src/commands/log/
    packages/commands/src/commands/monitor/
    packages/commands/src/commands/token-plan/
    packages/commands/src/commands/usage/
    packages/commands/src/commands/auth/login-api-key.ts
    packages/core/src/output/command.ts

### 8.6 提交 PR A 前的检查

    git diff --check
    pnpm --filter bailian-cli-commands exec vp test \
      tests/doctor-account-display.test.ts \
      tests/doctor-account-evidence.test.ts \
      tests/doctor-mcp-registration.test.ts \
      tests/doctor-model-samples.test.ts \
      tests/doctor-path-report.test.ts \
      tests/doctor-path-scan.test.ts \
      tests/doctor-probe.test.ts \
      tests/doctor-render.test.ts \
      tests/doctor-report-hygiene.test.ts \
      tests/e2e/doctor-ask.e2e.test.ts \
      tests/e2e/doctor.e2e.test.ts
    pnpm --filter bailian-cli-core exec vp test tests/doctor-report.test.ts

PR A 的描述必须明确写出：

    本 PR 不改变普通命令的认证、输出、日志、监控、Token Plan 和 usage 行为。
    在线 credential probe 不在本 PR 中交付，或者只依赖已合入的只读基础设施。

### 8.7 创建 PR B

PR B 必须从 origin/main 或 PR A 合并后的最新 main 创建：

    git switch -c feat/doctor-readonly-auth origin/main

只迁移以下基础设施文件的必要 hunk：

    packages/core/src/auth/aliyun-types.ts
    packages/core/src/auth/index.ts
    packages/core/src/auth/openapi-provider.ts
    packages/core/src/auth/types.ts
    packages/core/src/client/client.ts
    packages/core/src/client/console-session.ts
    packages/runtime/src/middleware.ts

不要迁移：

    packages/commands/src/commands/log/**
    packages/commands/src/commands/monitor/**
    packages/commands/src/commands/token-plan/**
    packages/commands/src/commands/usage/**
    packages/core/src/output/command.ts

PR B 必须增加以下测试：

1. static AK/SK：cached-only 可以读取，不能 refresh；
2. OAuth cache 命中：可以读取缓存，不能 exchange；
3. OAuth cache miss：返回 absent 或 not_run，不能联网换票；
4. cache 读取失败：返回 indeterminate，不能伪装成 absent；
5. Console token 已存在：hasCredential(\"console\") 为 true；
6. 只有换票回调没有缓存 token：hasCredential(\"console\") 为 false；
7. 普通命令不带 read-only 标记时，旧行为测试全部通过。

## 9. PR C 的硬性边界

如果创建 PR C，必须把恢复目标设计成鉴权域隔离，而不是继续共享一个字段：

    type RecoveryDomain = \"model\" | \"control\";

    interface RecoveryTargets {
      model?: string;
      control?: string;
    }

规则固定如下：

- API Key、模型目录、模型限额建议使用 model；
- Console 登录、log、monitor 开通建议使用 control；
- 模型 profile 回退不得修改 control target；
- 显式 --config default 必须在建议命令中保留；
- workspace、site、region、委托身份属于非敏感目标参数，可以透传；
- 临时凭证值绝对不能进入复查命令或报告。

Windows 参数生成必须使用不含 shell 元字符的占位符，例如：

    const UNSAFE_VALUE_PLACEHOLDER = \"VALUE_REQUIRES_REENTRY\";

不要使用 <value>，因为它可能被 cmd.exe 解释为重定向符号。

## 10. 旧 PR 的处理顺序

不要立即删除旧分支或旧 PR。正确顺序是：

1. 创建并推送 feat/doctor-core；
2. 让新 PR 完成一次范围审核；
3. 确认新 PR 的 diff 只包含允许路径；
4. 新 PR 获得评审认可后，在旧 PR 留言说明 superseded by PR A；
5. 关闭旧 PR；
6. 保留 pr-411-scope-backup-298db9d3 tag，直到新 PR 合并完成。

不要在旧 PR 和新 PR 同时继续修改同一功能，否则评审结果会再次分叉。

## 11. 验收和停止条件

另一个 agent 在以下条件全部满足前，不得声称拆分完成：

- [ ] PR A 从 origin/main 创建，而不是从旧 feat/doctor 继续；
- [ ] PR A 不修改 log、monitor、token-plan、usage 的实现；
- [ ] PR A 不修改全局 formatCommand；
- [ ] PR A 不改变普通命令认证路径；
- [ ] PR B 的只读能力是显式 opt-in；
- [ ] model 和 control recovery target 已分离，或明确留在 PR C；
- [ ] Windows、Linux、macOS 的 doctor 测试范围已区分；
- [ ] git diff --check 通过；
- [ ] doctor 专用测试通过；
- [ ] 普通命令的原有定向测试通过；
- [ ] PR 描述明确列出“不在本 PR 中”的功能。

出现以下任一情况，必须停止并重新拆分：

- 为了 doctor 修改普通命令的用户可见文案；
- 为了 doctor 修改全局认证默认路径；
- 为了 doctor 修改共享 recovery config；
- 为了 doctor 修改 Token Plan 或 telemetry 的默认站点选择；
- 为了 doctor 修改所有命令共用的 shell quoting；
- 新增文件无法明确归入 Doctor、只读鉴权或独立共享模块之一。

## 12. 给执行 agent 的最终指令

从 origin/main 创建 feat/doctor-core。只迁移 packages/commands/src/commands/doctor/**、packages/core/src/doctor/**、doctor 专用测试、doctor 注册和 doctor 文档。所有 log、monitor、token-plan、usage、全局命令格式化、恢复目标和普通认证行为改动都不要放入 PR A。完成后先提交范围报告和测试结果，再决定是否创建 PR B；不要直接继续修改旧的 feat/doctor 分支。

