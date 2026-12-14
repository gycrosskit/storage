# storage 工作规则

先阅读 README 和 docs/功能与平台差异.md。保持公共 Kotlin API、MMKV StoreID、UTF-8 bytes 与宿主注入的目录，组件不引入业务 Key、Shared 或第二套 KMP runtime。保留读取失败与缺失、取消、同实例写锁以及 removeAllExcept 不清空保留值的合同。

SDK 编译、测试、打包与消费统一由 GY CrossKit 的 `ci.py component-run` 入口执行，相关规则见 [组件开发](https://github.com/gycrosskit/.github/blob/main/docs/组件开发.md)及[统一远程验证](https://github.com/gycrosskit/.github/blob/main/docs/统一远程验证.md)。轻量原生桥/契约检查不等于真实 SDK、远程消费或设备验收。未经明确授权不提交、推送、发布或修改宿主。

<!-- aoci:begin -->
## AOCI 仓库认知

- 按任务范围取证。单纯核对分支、路径或某条规则时直接查询对应事实，不推断全库行为。局部修改只追相关契约、实现和调用方，跨模块改动扩展到受影响的边界，全库审查和架构变更核对系统全貌。
- AOCI 的运行要求以当前 Worktree 的 `aoci_rules`、Guide 和工具返回为准。上述范围只约束业务调查，不豁免运行合同。正常启动按合同读取规则和完整 `aoci_overview`，可靠收据可以复用。小步骤不触发重复全量读取。
- 已知上下文压缩后按合同声明 `context_compaction` 和新的 `refresh_event_id`，完整重载。不得用摘要、旧收据、局部查询、`check_only` 或 probe 代替。阶段变化和语义阈值按合同评估，不默认重传。
- 收到 `continuation_required` 时原样续接 `next_cursor` 至完整交付。中断或身份不一致按合同停止。只根据本次实际读取确认交付并如实提交一次 Attestation。区分交付、认知验证和治理对齐，未通过时仅依据可核实证据给出限定结论。
- 只读任务不维护索引或改动版本化文件。工具可能写本地审计记录。用户要求零写入时，先核对工具副作用，有冲突则说明并暂停相关操作。
- 受管内容稳定后调用一次 `aoci_maintain`。模型按当前 Header、候选与绑定证据逐项撰写标签和 F/R/A/S，使用 `aoci_update_entry` 提交机器签发的完整批次。保留批次与候选身份，按 Guide 处理修复、恢复和审批，不猜测、不伪造凭据或绕过停点。
- 已对齐不重复维护。受管内容再次变化后重新核对，随改动提交对应索引和治理基线，在最终提交运行 `verify`、`check` 并检查 Guide。用户禁止额外写入时遵守限制并说明剩余差异。首次建立、人工裁决和恢复只按实时 Guide 执行。
<!-- aoci:end -->
