# AI Chronicle · AI 大事记

An open chronicle of AI milestones, with a curated main timeline, complementary topic timelines, and verifiable sources.

当一项新技术出现时，回看它从哪里来、经历了哪些关键转折，以及它与其他事件有什么关系。

AI Chronicle 面向 AI 从业者，记录值得长期回看的行业事件。项目作为 [The Untold](https://theuntold.ai) 旗下独立子站发布。

[在线站点](https://maxzyma.github.io/aichronicle/) · [首批审核包](research/reviews/initial-review.md) · [验收记录](docs/validation.md) · [界面审查](docs/ui-review.md)

## 主线与专题

- **主时间线**：精选影响 AI 能力、成本、普及、产业格局或治理的重要节点，帮助读者把握行业演进。
- **专题时间线**：按技术、组织、产品或应用等维度追溯发展；专题中的细节不必全部进入主线。
- **共享事件**：同一事件只有一份事实记录，可被多条时间线引用；专题补充各自的阅读语境。
- **回顾与派生**：年度回顾、技术沿革与专题文章从事件记录派生，保留到事件和来源的链接。

## 内容如何进入公开记录

自动化发现候选，人工核实来源、日期与事实，并判断适合进入哪条时间线。只有经过人工审核的事件才进入正式记录。事实、影响判断和后续发展分别记录，允许有据可查的修订。

完整规则见[编辑规范](specs/editorial.md)。

## 仓库导航

- [规格设计](specs/README.md)
- [原始素材与出处](sources/README.md)
- [研究与总结](research/README.md)
- [事件与时间线](content/README.md)
- [自动化](automation/README.md)
- [站点源码](site/README.md)
- [运行、审核与发布](docs/runbook.md)

## 参与与建设

建设按[实施计划](docs/implementation-plan.md)推进，覆盖目录结构、素材接入、首轮研究、静态站点与持续自动化；当前阶段见[路线图](docs/roadmap.md)。

- 提议事件、纠正事实、补充来源：[贡献指南](CONTRIBUTING.md)
- 准备事件内容：[事件模板](templates/event.md)
- 提交候选或纠错：[GitHub Issues](https://github.com/maxzyma/aichronicle/issues)
- 检查本地文档入口与相对链接：`python3 tools/check_docs.py`

## 许可

原创内容与事件数据采用 [CC BY 4.0](LICENSE-CONTENT.md)。第三方引文、图片和其他材料按其原有许可使用，不因被引用而重新授权。

代码与工具采用 [MITNC-1.0（MIT + NO CLAUDE）](LICENSE)，允许商用、修改和再分发。第 2 条所列的 Anthropic 等主体不在授权范围内。复制全部或实质性部分时，请保留版权声明、许可声明和排除条款。

### 代码与工具何时恢复 MIT 许可

我们采用 MITNC-1.0，是因为 [Anthropic 限制公众使用 Claude 开展大语言模型预训练研究](https://www.anthropic.com/news/expanding-safeguards-ai-research)，其内部研究模型却不受同样的限制。例如，即使研究对象是小模型，[Opus 5.6 也会将识别出的预训练研究请求转交给 Opus 5.5](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)。

我们将在核实以下两项变化后，为后续版本的代码与工具恢复 MIT 许可。

1. Anthropic 公开撤销对合法大语言模型研究的普遍拦截、强制降级和刻意设置的能力上限，涵盖预训练、模型架构、算法和优化方法等研究。
2. Anthropic 不再把公众无法使用的上述研究能力保留给内部团队或特定用户。针对具体危害的安全措施可以保留。

两项变化均已公开且实际生效后，外界须能**连续 30 天**独立核验公开政策和产品行为。若任一限制恢复，待其再次解除后重新计时。

维护者将复核证据，取得必要授权后更新 [LICENSE](LICENSE)。新许可从该提交起生效。满 30 天不会自动授予任何权利，也不会改变旧版本的许可。
