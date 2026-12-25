# bl CLI 设计文档

`bl` CLI 相关的设计与评估文档。

| 文档 | 内容 |
| --- | --- |
| [AGENT.md](AGENT.md) | Agent 工作约束：本仓库只用于审查第三方仓库 PR 和书写计划；对第三方仓库只读，禁止提交代码、评论等任何操作；审查结论落地到一个文档 |
| [model-endpoint-proposal.md](model-endpoint-proposal.md) | 改造方案：现状、目标设计、迁移、风险、待讨论决策 |
| [model-endpoint-implementation.md](model-endpoint-implementation.md) | 落地实现方案：按 Step 的代码改动、多方案待取舍、测试与发布清单 |
| [agent-friendly-cli-evaluation.md](agent-friendly-cli-evaluation.md) | CLI 的 Agent 友好度评估标准（ACF Score）、bl 评估，以及分阶段的详细优化方案 |
| [cli-code-review.md](cli-code-review.md) | 代码审查：疑似 Bug（含复现步骤）、设计问题与优化点 |
| [freetier-autostop-guard-review.md](freetier-autostop-guard-review.md) | 分支审查：`feat/freetier-autostop-guard`（`30f32bbe`）的问题与解决方案 |
| [pr-313-freetier-recovery-review.md](pr-313-freetier-recovery-review.md) | PR 审查：第三方仓库 PR #313（`3b3cb92b`）的免费额度恢复 hint、确认门槛与 `--config` 钉定；含“停用失败仍显示成功”的归属排查与各问题的解决方案 |
| [pr-329-speech-voice-translate-review.md](pr-329-speech-voice-translate-review.md) | PR 审查：第三方仓库 PR #329（`bbe7edb9`）的 Qwen-MT 翻译命令、`speech generate` 与音色管理；含 dry-run 不一致、区域判断死代码、流式累计内容降级等问题的解决方案 |
| [pr-343-video-portrait-style-review.md](pr-343-video-portrait-style-review.md) | PR 审查：第三方仓库 PR #343（`4a61c5ae`）的 `video portrait`（VideoRetalk）与 `video style`（视频风格重绘）；与官方 API 文档逐项核对，建议移除万相 2.1 VACE 的 `video retouch`，含地域检查、非 ASCII URL、超时、边界情况、命令一致性与发布流程等问题的解决方案 |
| [pr-321-speech-timeout-review.md](pr-321-speech-timeout-review.md) | PR 审查：第三方仓库 PR #321（`3e5a7400`）让 `speech synthesize` 的 `--timeout` 覆盖音频下载（Issue #309）；含传输层默认 300s 超时仍生效、MCP 与 `--stream` 路径未覆盖、空 body 覆盖原文件、timeout 溢出等问题的实测与解决方案 |
| [embedding-rerank-implementation-plan.md](embedding-rerank-implementation-plan.md) | 实现计划：文本/多模态向量（`bl embedding text\|multimodal`）与重排序（`bl rerank`）；含接口速查、命令设计、模型能力表、文件改动清单、按步骤的实施顺序，以及 30+ 条坑位与待验证项 |
| [telemetry-device-id-persistence.md](telemetry-device-id-persistence.md) | 实施方案：遥测 `device_id` 改为本地持久化 UUID，含参考实现对比、完整代码与测试改动 |
| [pr-306-exit-after-run-review.md](pr-306-exit-after-run-review.md) | PR 审查：第三方仓库 PR #306（`38e4d91f`）成功路径主动退出（Issue #294 进程滞留约 50 秒）；含 Bun 下管道输出被截断的实测、更新检查延迟与 registry 配置问题、各问题的解决方案与分环境复现/测试方法 |
| [pr-348-flush-before-exit-review.md](pr-348-flush-before-exit-review.md) | PR 审查：第三方仓库 PR #348（`2db845f`）退出前刷新 stdout/stderr（`runToExit`）；含 Node/Bun 前后对比实测（确认修复了管道截断和 keep-alive 滞留）、读取方慢于 5 秒时输出被截断的新回归、`handleError` 公开 API 破坏性变更、超时警告污染 JSON 输出等问题的复现与解决方案 |
| [pr-349-telemetry-site-routing-review.md](pr-349-telemetry-site-routing-review.md) | PR 审查：第三方仓库 PR #349（`eeffcc5`）AEM 遥测按国内/国际站分流；含与当前 main（首装统计、`--biz-from`）的 5 个文件冲突的逐文件解决方案、`first_install` 站点决策，以及默认 baseUrl 被记成 `positive-domestic` 等问题的修复方案 |
| [issue-356-do-not-track-windows-crash-review.md](issue-356-do-not-track-windows-crash-review.md) | Issue 审查：第三方仓库 Issue #356，Windows 上设置 `DO_NOT_TRACK=1` 后 CLI 因 libuv 断言崩溃；定位到 PR #348 的 `runToExit` 强制退出（从代码看 2.13.0 起受影响，非报告者所说的 2.14.0），含引入提交与作者、修复方案与 Windows 测试补充；2026-12-02 补充：报告者确认上游根因为 Windows 上 Node < 24.20.0 的 bug，回归从 2.13.0 开始，维护者未复现 |
| [issue-361-freetier-all-review.md](issue-361-freetier-all-review.md) | Issue 审查：第三方仓库 Issue #361；确认为真实 bug 并本地复现：`usage freetier --all` 取全部模型目录（含无免费额度的模型），且 v2.9.0 起遇首个失败即停，只处理了 2 个模型；含修复方案与测试补充 |
| [issue-362-skill-intl-review.md](issue-362-skill-intl-review.md) | Issue 审查：第三方仓库 Issue #362；确认为真实 bug 并本地复现：`skill list` 默认云端目录在国际站 404 且无提示，`skill update` 默认空跑，`--all` 不处理未登记（`untracked`）的 Skill，`bl update` 仍报“已更新”；含修复方案与测试补充 |
| [pr-357-embedding-rerank-review.md](pr-357-embedding-rerank-review.md) | PR 审查：第三方仓库 PR #357（`ba1a0010`）新增 `bl embedding create` 与 `bl rerank`；含文本向量走兼容接口导致缺少 `text_type`/`instruct`/稀疏向量、`--out` 写失败丢失已计费结果、`--out` 时 stdout 仍输出完整向量、2026-03-06 快照版能力表有误等问题的 mock 实测与解决方案，并与本仓库实现计划逐项对照 |
| [telemetry-uid-lock-review.md](telemetry-uid-lock-review.md) | PR 审查：第三方仓库 PR #314 中 `telemetry-uid` 的 mkdir 锁问题，及无锁、带锁两种落地方案（含完整代码与压测结果） |
| [pr-411-doctor-review.md](pr-411-doctor-review.md) | PR #411（`9a3f5abd`）的 `bl doctor` 复审。逐项核对 31 条意见，附源码定位、片段实验、TypeScript 修复示例及回归测试方案 |
| [pr-442-artifact-delivery-review.md](pr-442-artifact-delivery-review.md) | PR #442（`395a6d0b`）产物交付与任务恢复复审。逐项核对 43 条意见，附固定源码链接、片段实验、修复建议与回归验证方案 |

代码基线：第三方仓库 main `cadc301d`（v2.8.4）。状态：讨论稿。

> 提交验证记录：用于确认本仓库的本地 Git 提交流程可用。
