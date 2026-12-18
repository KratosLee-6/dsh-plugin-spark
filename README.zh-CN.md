<p align="center"><img src="studio/mark.svg" width="72" alt="Spark 标志"></p>
<h1 align="center">Spark · 让 Skill 碰撞生长</h1>
<p align="center">面向 DeepSeek Harness 的本地优先技能组合插件。<br>让技能相遇，让来源留下，让一个闪光成为下一次创造的起点。</p>
<p align="center"><a href="README.md">English</a> · <a href="#快速开始">快速开始</a> · <a href="docs/TESTING.md">测试证据</a> · <a href="docs/ARCHITECTURE.md">技术架构</a></p>

![实际运行的 Spark Studio 中文碰撞结果](docs/screenshots/collision-zh.png)

**两个 Skill 放在一起，价值不只在于多一个工具，而在于说清楚它们如何连接。** Spark 找出声明的交接点，列出尚缺的输入，保留双方约束，再将保存的组合生长为新 Skill 草案，参与下一次碰撞。

> Spark 是一个**确定性组合工作台**（自 v0.3.0 起），不是自主技能执行器，也不是 AI 发现力基准。标签匹配只是待核查的线索，不是兼容性证明。Studio 是独立配套界面，与 DSH 工具共用同一引擎；截图并非内嵌 DSH 面板。

> **仓库归属：** 本仓库仅维护 Spark DSH 插件及配套 Studio。完整产品内容、调研、UI/VI 规划、独立 App 与 Windows/Android/iOS 建设归 [flashpoint](https://github.com/KratosLee-6/flashpoint)（2026-12 起完整项目在该公开仓）。详见[仓库边界](REPOSITORY-SCOPE.md)。插件版本与测试仅代表插件交付。

## 闪光点在哪里？

- **碰撞之后，还能继续生长。** 用户研究 → 原型构建生成一份草案；草案再与无障碍审阅组合，形成下一代。
- **每个想法，都有来处。** 保存原始技能快照、父级 ID、内容指纹、引擎版本和约束，避免只剩一段无来源的“创意”。
- **缺口本身就是行动线索。** 缺失输入会明确显示为需要补充或转换的条件，不生成虚假的成功分数；自 0.4.0 起，作者可批准带理由的显式契约桥（A 输出 → B 输入），它只作为声明记录，绝不当作已验证的转换。
- **资料由你掌握。** 本机 SQLite，无遥测、远程字体或运行时 CDN；Spark 核心和 Studio 不需要模型密钥。
- **既能给 Agent 用，也能自己体验。** 七个 DSH 原生工具、双语工作室、SKILL.md 导出。碰撞动画可取消，尊重减少动态效果设置，导航没有音效。

## 快速开始

需要 **Node.js 22.19+**，且 `node:sqlite` 可用（推荐 Node 24），以及 npm、Git。首次安装依赖需要联网，安装完成后的 Spark 可本地运行。部分 Node 22 版本会显示 SQLite 实验性提示。

```sh
git clone https://github.com/KratosLee-6/dsh-plugin-spark.git
cd dsh-plugin-spark
npm ci
npm run build
npm run studio
```

打开 **http://127.0.0.1:4317**，右上角切换中文。选择 Research Synthesis 与 Prototype Builder，描述目标，然后：**让灵感碰撞 → 保存这个闪光 → 生长为新 Skill → 导出 SKILL.md**。再把新 Skill 设为 A，Accessibility Review 设为 B，继续探索。

内置四个原创合成示例。可参照[技能契约示例](examples/skill.json)导入自己的 JSON。已有 ID 不允许静默覆盖：相同内容可重复导入，修改内容请使用新 ID。SKILL.md 可选择 Markdown 格式，先预览，再补全契约并确认保存。未知内容明确展示，不会自动写入字段。详见[支持语法与导入指南](docs/IMPORT.md)。

### 接入 DeepSeek Harness

兼容范围：**`@deepseek-ai/dsh >=0.2.2-rc.1 <0.4.0`**，用 `engines.dsh` 声明；`@deepseek-ai/cordis >=4.1.0 <5.0.0`。DSH 会优先看 `engines.dsh`，有它时忽略 `peerDependencies`，且预发布版参与范围匹配，因此一个插件版本覆盖 0.2.2 与 0.3.0 的 rc 线。已在 0.2.2-rc.1、rc.3、rc.5 与 0.3.0-rc.3 上验证。DSH 仍处于开发者预览阶段：进入新的 0.4 线需要新的插件版本。本项目是独立社区插件，不代表 DeepSeek 官方产品。

在已克隆并构建的项目目录运行：

```sh
node dist/cli.js patch --output spark.patch.yml --data-dir .spark
npx --no-install dsh web --patch spark.patch.yml
```

辅助命令写入本机插件和数据库的绝对路径，不覆盖已有 patch。移动目录后请重新生成。**不要提交生成的 patch**，其中包含本机路径。开发依赖已锁定 DSH CLI，因此上述命令不会悄悄下载另一个版本。

如使用其他位置已安装的 DSH，请把生成的 patch 绝对路径交给其 `dsh web --patch` 命令，确保宿主版本在 `engines.dsh` 声明的范围内。

包内还声明了 bundle 清单，一条命令即可装进 profile：

```sh
dsh plugin --profile web add dsh-plugin-spark   # 或在「插件 → 发现」里一键安装
```

已发布到 npm：[`dsh-plugin-spark`](https://www.npmjs.com/package/dsh-plugin-spark)，带 GitHub Actions 的 SLSA provenance 证明。安装会写入依赖、把包加入 `dsh.profile.bundles`，再由包内的 [`cordis.patch.yml`](cordis.patch.yml) 挂载插件，首次启动在 `$DSH_HOME/spark/spark.db` 建库。若你的 npm 指向镜像（如 npmmirror）且尚未同步，追加 `--registry=https://registry.npmjs.org` 即可。也可以直接从 Git 安装：`dsh plugin --profile web add github:KratosLee-6/dsh-plugin-spark`——`prepare` 脚本会在安装时构建 `dist/`。pnpm 11 默认拦截构建脚本，安装器会打印需要加进 profile `pnpm-workspace.yaml` 的 `allowBuilds` 条目，批准后重跑即可。

在已配置模型的 DSH 会话中试试：

> 用 spark_search 找到研究和原型技能，分别查看详情，再用 spark_collide 为“可供测试的无障碍原型”生成中文草案。列出缺失输入和双方约束。先不要保存，等我确认。

**离线边界：** Spark 工具在本地工作，DSH 对话 Agent 仍需要模型。若宿主使用云模型，返回给 Agent 的技能内容可能发送到模型提供方。完全离线的 Agent 对话需要另外配置兼容的本地模型；本版没有验证这一推理路径。

## 让已有 Skill 加入碰撞

打开本地 Markdown 文件（最大 64 KB），检查映射结果，逐项编辑契约后再保存。修改原文会使先前确认失效；预览本身不写入资料库。Spark 导出的草案再导入时可保留标签与父级编号。

![中文 Markdown 契约审阅](docs/screenshots/import-review-zh.png)

在 DSH 中先用 `spark_preview_import` 的 `markdown` 参数预览，向用户展示草案及未映射内容；用户要求保存后，再将核对后的 `skill_json` 交给 `spark_import`。预览不代表安全认证，也不证明技能已能执行。

## 七个工具

| 工具                   | 能力                                           | 是否写入        |
| ---------------------- | ---------------------------------------------- | --------------- |
| `spark_preview_import` | 预览 SKILL.md、未映射内容和缺失契约            | 否              |
| `spark_search`         | 搜索名称、描述、标签和输入/输出声明            | 否              |
| `spark_inspect`        | 读取技能详情、约束与来源                       | 否              |
| `spark_import`         | 校验并导入一份结构化技能 JSON                  | 用户要求导入时  |
| `spark_collide`        | A → B 规则组合，给出交接点、缺口、步骤和检查项；可附作者批准的契约桥闭合名称未匹配的缺口 | 仅 `save: true` |
| `spark_grow`           | 将已保存碰撞生长为可复用草案，须显式选择来源关系——`derived_from_parents`（默认）、`novel_extension`（`extend: "a"\|"b"` 延伸一侧）或 `independent_new_skill`（作者自备草案）；返回 SKILL.md | 仅按请求写入        |
| `spark_history`        | 查看最近最多 100 次保存的碰撞与来源快照        | 否              |

结果语言支持 `en`（默认）和 `zh`。契约名称经过 Unicode NFKC、首尾空格和大小写规范化后匹配。引擎**不推断同义词、不检查实际输出格式、不裁决约束冲突，也不执行技能**。目标参与草案文字和结果标识，不代表调用了 AI 规划器。

## 看见连接

![Spark Studio 英文工作台，来自实际运行截图](docs/screenshots/studio-en.png)

![作者批准的契约桥闭合名称未匹配的缺口，来自实际运行的 Studio](docs/screenshots/bridge-en.png)

<details><summary>查看手机宽度的工作台</summary>

<img src="docs/screenshots/mobile-en.png" width="390" alt="390 像素布局，明确展示待补输入">

</details>

390px 浏览器布局已纳入测试。这**不是** iOS/Android 原生安装包，也不代表 DSH 已能在手机端独立运行。

## 数据与信任

`--data-dir` 或插件 `dataDir` 指定本地 SQLite 目录。profile 以 bundle 方式挂载且未配置 `dataDir` 时，默认在 `$DSH_HOME/spark`，未设置 `DSH_HOME` 则用 `~/.dsh/spark`；Studio 的 `--data-dir` 默认仍是启动目录下的 `.spark`。Studio 与 DSH 可指向同一目录；SQLite 负责串行提交，重复保存不会生成重复记录。请使用本地磁盘，不使用网络挂载数据库。备份前停止两者，再复制 `spark.db`；恢复时同样停止进程并使用空目录。数据库未加密。

Studio 仅监听 `127.0.0.1`，校验 Host/Origin，写操作使用进程级随机 token，静态文件使用白名单和限制性 CSP。这些措施防范浏览器来源攻击，不隔离同一用户下的其他本地进程。不要公开暴露端口。

导入的技能指令作为不可信资料处理：Spark 不执行、不安装、不上传，也不扫描本机目录。新 Skill 草案必须由人审阅后再安装或交给其他工具执行。公开示例与截图不含客户记录。

## 开发与验证

```sh
npm ci
npm run check
npx playwright install chromium
npm run test:ui
npm pack
```

Windows 已安装 Edge 时，可这样运行浏览器测试：

```powershell
$env:SPARK_BROWSER_CHANNEL = 'msedge'
npm run test:ui
```

实测覆盖率、环境和未测项见[测试报告](docs/TESTING.md)。覆盖率用于约束回归，不等于“完美无缺”。CI 配置覆盖 Windows/Linux 核心测试和 Linux 浏览器测试。npm 包通过文件白名单排除数据库、测试、截图和本机配置。

## 一起让下一次碰撞更有价值

最有帮助的反馈是：一对**合成 Skill 契约**、预期交接方式、实际输出、宿主/Node 版本与复现步骤。请勿附带密钥、个人资料或商业 Skill 内容。参见[贡献指南](CONTRIBUTING.md)和[安全说明](SECURITY.md)。

后续候选：桥接验证证据、工作区备份恢复、带来源依据的可选模型建议、DSH 原生结果卡片。这些是待评估方向，不是已交付功能。

[交付路线与验收节点](docs/ROADMAP.md)。

MIT 许可证。Spark 原创代码与图形 © 2026 KratosLee-6；第三方依赖保留各自许可证，见[第三方声明](THIRD_PARTY_NOTICES.md)。

## Audit hardening / 审计整改

Version 0.2.1 fixes Markdown contract round-tripping, discloses growth capacity before saving, handles escaped transport sizes, and distinguishes committed writes from refresh failures. Oversized compositions stay visible but cannot grow until their parent contracts are split or shortened; content is never silently truncated. See the [bilingual audit and regression evidence](docs/AUDIT-2026-09-20.md).

0.2.1 修复 Markdown 契约往返、提前披露生长容量、转义后的请求体限制及保存成功后的刷新提示。超限组合仍可查看，但需拆分或缩短父级才能生长，不会静默截断内容。审计依据、整改与回归证据见上述双语报告。
