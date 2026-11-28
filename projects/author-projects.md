# 作者项目：从简历条目到可追问的证据

核查日期：2026-11-29。对应书中第 5、6、8、9 章，以及[项目卡](../templates/project-card.md)和 [JD 拆解表](../templates/jd-breakdown.md)。

这些项目来自作者提供的简历。本轮读取了内部用印服务的相关模块，并取得三个公开仓库的代码快照。责任、上线和团队经过来自作者陈述；代码审阅只能核对实现。本轮未执行真实用印、调用付费模型、重新训练策略或重建桌面安装包。

企业、人员和业务配置脱敏。公开项目保留项目名及版本链接以便查阅，内部代码和运行数据不随书公开。本页没有以测试计划代替测试结果。

## 单方用印 Agent：为什么超时后不能直接再来一次

**问题与用户。** 企业经办人从聊天或审批发起用印，服务串联人事取数、文件生成或解析、电子签章与台账回传。作者承担服务设计、编排和部署；接口平台、审批授权与人工核对各有提供者和责任人。

**系统边界。** 聊天开证明、已有文件用印、审批用印有不同入口；证照水印不调用签章平台。主体不明或缺少该主体的对应印章时，需要阻止提交或请求补充。不能让模型自行决定一项尚未授权的操作。

**已核实现。** 核查日期的内部本地工作树包含未提交改动与未跟踪文件，因此不以 Git HEAD 代替实际读取版本。重点为 `src/core/orchestrate.js`、`src/core/idempotency.js`、`src/core/recovery.js`、`src/fadada/client.js`、`src/entities.js` 以及轻量查询工具的入口；源文件摘要保留在本地内部核查记录，不发布代码或业务材料。

- 文件指纹、工单关联和锁分别处理不同的重复来源；源码中的文件指纹锁在进程内，不能据此推出跨实例互斥。
- 签章创建请求超时或后续下载失败时，远端可能已有任务。需要保留结果不确定的状态，查询或人工核对原任务，不能直接新建一遍。
- 请求客户端默认只重试被识别为可安全重试的接口，但代码保留了配置和调用参数覆盖入口。因此正文写「默认不自动重试」，不据此声称所有部署与调用路径都永远不会重试写操作。
- 原始文件与结果文件的哈希服务于追溯；保存哈希本身不证明完整链路不重复。
- 历史工作记录描述过一次轻查询触发全量花名册加载的问题；当前工具入口可见独立的主体和文件类型查询，避免为此加载员工数据。这是调用边界的调整，不能把所有收益归因于缓存。

**不引用的数字。** 简历中的首响、花名册耗时与回归通过数没有直接搬进正文。工作记录涉及特定提问、冷启动、缓存命中和部分跳过的测试；既不是同一阶段的统一指标，也不是本轮重测结果。原始材料不公开，未据此给出性能或可靠性保证。

**下一轮验证。** 用合成文件、替代外部接口验证同一文件并发到达、创建超时、远端已完成但下载失败、重启恢复、回传失败和人工核对。若要讨论多实例，先明确持久状态与锁的范围。这是建议验证方案，本轮未运行。

**可以对外讲什么。** 画脱敏数据流和状态图，说明本人承担的模块、为什么把不确定结果单列，以及哪些材料不能展示。不可把内部仓库、员工记录、印章配置或真实合同作为简历附件。

## 论文检索 MCP：为什么相关性分数不是质量证明

**代码来源。** [arxiv_MCP 固定版本 f28b008](https://github.com/returnSGD/arxiv_MCP/tree/f28b008476b8321407b5f087563d1e3ed458ce84)。

**问题与边界。** 将中文研究问题转为英文查询并抽取关键词，从 arXiv 获取候选，翻译摘要、按摘要打分重排后返回论文标识、链接和中英文摘要。这个版本没有用户画像或基于用户历史的个性化模型；项目名中的 personalized 不能自动解释成已实现个性化推荐。代码处理摘要，不代替全文阅读。

**作者责任与外部能力。** 作者实现链路编排、接口和适配；翻译依赖外部模型服务，候选数据来自 arXiv，重排使用开源模型。

**已核实现。**

- [`arxiv_server.py`](https://github.com/returnSGD/arxiv_MCP/blob/f28b008476b8321407b5f087563d1e3ed458ce84/arxiv_server.py)：数据模型、关键词解析、候选检索、摘要重排与接口。
- [`big_model.py`](https://github.com/returnSGD/arxiv_MCP/blob/f28b008476b8321407b5f087563d1e3ed458ce84/big_model.py)：翻译及关键词调用。
- [`mcp_wrapper.py`](https://github.com/returnSGD/arxiv_MCP/blob/f28b008476b8321407b5f087563d1e3ed458ce84/mcp_wrapper.py)：复用业务应用与路由的适配层。
- [`quick_test.py`](https://github.com/returnSGD/arxiv_MCP/blob/f28b008476b8321407b5f087563d1e3ed458ce84/quick_test.py)：部分功能的检查入口，不是完整重排与 MCP 验证。

**关键限制。** 当前候选数量由检索参数控制，重排只能调整已召回候选。返回分数按当前批次最小值、最大值缩放；候选等分时均返回 1。这个值不能直接解释成相关概率、跨查询置信度或论文质量。没有独立标注集与对照结果，不能写「提升检索准确率」。

**失败与下一步。** 代码存在关键词解析失败回退、无结果返回错误的分支；这不等于整个服务已有完备错误处理。可从输入范围、模型返回格式、外部失败、冷启动与调用成本逐项补验证。质量评测固定查询、候选集合和标注规则，分别比较原顺序与重排顺序；扩大候选集合另做实验。

**运行入口。** 按固定版本 README 配置依赖与自己的模型凭证，启动 `arxiv_server.py` 或 `mcp_wrapper.py`。重排还涉及模型下载与计算资源。本轮只核代码，未确认当前依赖组合和客户端接入兼容性。

## Markdown 桌面编辑器：依赖列表之外要讲清哪些边界

**代码来源。** [claude-md 固定版本 806019e](https://github.com/returnSGD/claude-md/tree/806019e866f34337e5cd3325ce22c544457a80f4)。本次使用简历链接指向的仓库，不把后续其他仓库或产品版本的能力并入这个快照。

**问题与责任。** 作者做的是把 Markdown 编辑、预览与 Claude Code 终端放在同一窗口的桌面工具。CodeMirror、markdown-it、KaTeX、Mermaid、xterm.js 与 node-pty 提供基础能力，作者负责应用集成；不能把第三方库本身写成自研。

**已核实现。** 编辑和预览组件、[`electron/ipc/terminal.ts`](https://github.com/returnSGD/claude-md/blob/806019e866f34337e5cd3325ce22c544457a80f4/electron/ipc/terminal.ts)、[`electron/ipc/export.ts`](https://github.com/returnSGD/claude-md/blob/806019e866f34337e5cd3325ce22c544457a80f4/electron/ipc/export.ts) 与打包配置。可以追问渲染进程怎样经 IPC 请求文件、终端和导出，终端退出后如何清理，预览与导出渲染是否一致。

**验证边界。** 配置存在不等于三平台安装、权限与升级都已通过验收。本轮未构建安装包，未测试用户数据保护或导出一致性，也没有使用人数或效率提升数据。

**下一轮验证。** 准备含公式、图、长表与本地图片的固定文档，核对预览和导出；另记录终端启动、关闭及异常退出的行为。测试计划要与已执行的记录分开。

## 《猫语心声》：模块成立，为什么作品仍未交付

**代码来源。** [TGA2026 的 cat_control 固定版本 691c911](https://github.com/returnSGD/TGA2026/tree/691c9119a982d3b1a4533b380cdeaa94687504da/cat_control)。作者承担猫咪决策控制与语言生成，团队其他成员负责的工作不并入个人成绩。

**已核实现。**

- [`rl_clone/model.py`](https://github.com/returnSGD/TGA2026/blob/691c9119a982d3b1a4533b380cdeaa94687504da/cat_control/rl_clone/model.py)：Transformer Encoder、FiLM 性格调制与策略输出；默认状态维度 422、意图数 15 是接口配置，不是效果指标。
- [`rl_environment/bt_core.py`](https://github.com/returnSGD/TGA2026/blob/691c9119a982d3b1a4533b380cdeaa94687504da/cat_control/rl_environment/bt_core.py)：行为树节点与执行机制。
- [`tl_train/ppo.py`](https://github.com/returnSGD/TGA2026/blob/691c9119a982d3b1a4533b380cdeaa94687504da/cat_control/tl_train/ppo.py)：PPO 训练实现。训练代码存在不证明策略已收敛或优于基线。
- [`llm_integration/cache_fallback.py`](https://github.com/returnSGD/TGA2026/blob/691c9119a982d3b1a4533b380cdeaa94687504da/cat_control/llm_integration/cache_fallback.py)：缓存、生成失败时的模板降级与统计入口。
- [`memory_personality/memory_manager.py`](https://github.com/returnSGD/TGA2026/blob/691c9119a982d3b1a4533b380cdeaa94687504da/cat_control/memory_personality/memory_manager.py)：工作记忆、长期记忆与检索管理。

**结果与限制。** 代码可以说明模块结构；完整作品未交付及成员退出的经过来自作者复盘。本轮未复训、做长期行为评价或验证完整游戏，不能写成「稳定运行数百小时」或「保证性格一致」。

**如果重做。** 缩小为一轮共同演示：固定场景和性格输入，观察意图、动作与文本输出；关闭语言服务，检查替代输出及演示能否继续。预先约定接口、负责人、验收记录和退出交接。这是复盘后的计划，不是已有验收。
