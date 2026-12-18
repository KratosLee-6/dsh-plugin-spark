# Plugin delivery roadmap / 插件交付路线

This roadmap covers Spark only. The complete product, standalone app and native-platform plan are maintained in [flashpoint](https://github.com/KratosLee-6/flashpoint). See [repository scope](../REPOSITORY-SCOPE.md). Each plugin milestone needs committed acceptance evidence.

此路线仅覆盖 Spark 插件。完整产品、独立 App 与跨端计划归主产品仓库；每个插件节点以提交的验收证据为准。

| Milestone / 节点 | Deliverable / 交付 | Exit criterion / 验收 |
| --- | --- | --- |
| v0.1 Foundation / 基础 | Six DSH tools, companion Studio, deterministic growth / 六工具、配套工作室与规则生长 | Core, browser, host smoke and archive checks / 核心、浏览器、宿主与包检查 |
| v0.2 Import / 导入 | Reviewable SKILL.md import and seventh preview tool / 可审阅导入与第七个预览工具 | Unmapped content visible, no execution, reviewed round-trip / 未映射内容可见、不执行、审阅往返 |
| v0.2.1 Audit / 审计 | Contract preservation, capacity disclosure, truthful persistence feedback / 契约保留、容量披露与准确保存反馈 | Targeted regressions and independent follow-up review / 针对性回归与独立复审 |
| v0.3.0 Growth relationships / 来源关系 | Three-way lineage on grow (derived / extend / independent with author draft), persisted and export-reimportable / 生长三分法并支持导出往返 | Core, store, tool, browser regressions green / 核心、存储、工具与浏览器回归全绿 |
| v0.4.0 Contract adapters / 契约适配 | Author-approved bridges on collide: an explicit A-output → B-input mapping with a required note / 碰撞时作者批准的桥：A 输出 → B 输入显式映射，必附理由 | Delivered in v0.4.0: mismatched or note-free bridges fail with INVALID_BRIDGE; bridges change the fingerprint, persist with the collision, and core/store/server/plugin/browser fixtures cover them / 0.4.0 已交付：端点不符或缺理由即 INVALID_BRIDGE；桥改变指纹、随碰撞持久化，核心/存储/服务/插件/浏览器合成样例覆盖 |
| Plugin workspace portability / 插件数据迁移 | Versioned backup/restore for plugin Skills and collisions / 插件技能与碰撞的版本化备份恢复 | Validated restore, ID conflicts, failure safety and lineage preservation / 恢复、冲突、失败保护与来源保留 |
| Host experience / 宿主体验 | DSH renderer if supported and actual agent integration / 接口支持时的结果卡与 Agent 集成 | Pinned-host tool flow, cancellation and failure paths / 锁定宿主流程、取消与失败验证 |

## Plugin technology and boundaries / 插件技术与边界

Keep TypeScript for the plugin engine and DSH adapter. Companion Studio presentation, storage and lifecycle tests are maintained here. Native Windows/Android/iOS application packaging belongs to the product repository and is not a plugin milestone. No Docker runtime is required by the plugin.

插件引擎与 DSH 适配继续使用 TypeScript；配套 Studio、存储与生命周期验证归本仓库。Windows/Android/iOS 独立 App 打包属于主产品，不计入插件节点；插件不要求 Docker 运行时。

Optional model suggestions must be opt-in, disclose provider/data boundaries and retain the deterministic offline path. Suggestions must not be presented as verified compatibility. Host/model validation does not imply full-product integration.

模型建议必须显式开启、说明数据边界并保留规则离线路径，不能当作已验证兼容性。宿主/模型验证不等于主产品已完成集成。

## Current checkpoint / 当前节点

v0.4.4 is the current plugin checkpoint: the host requirement is declared as `engines.dsh: ">=0.2.2-rc.1 <0.4.0"` and was re-verified on DSH 0.3.0-rc.3; 95/95 core/integration tests and 13/13 browser tests pass locally, together with typecheck, release verification and a pinned-host smoke (`dsh.bundle` install); the plugin is published to npm through trusted publishing. Contract adapters shipped in v0.4.0 as author-approved bridges. These results cover the plugin only, not the standalone application. The next feature milestone is plugin workspace portability (backup/restore); host experience remains undelivered.

当前插件节点为 v0.4.4：宿主要求声明为 `engines.dsh: ">=0.2.2-rc.1 <0.4.0"`，并已在 DSH 0.3.0-rc.3 上复验；95/95 项核心/集成测试与 13/13 项浏览器测试本地通过，另有类型检查、发布校验与锁定宿主冒烟（`dsh.bundle` 一键安装）；插件已通过 trusted publishing 发布到 npm。契约适配以「作者批准的桥」形态于 0.4.0 交付。该结果只覆盖插件，不代表主 App 验收。下一功能节点是插件数据迁移（备份恢复）；宿主体验尚未交付。
