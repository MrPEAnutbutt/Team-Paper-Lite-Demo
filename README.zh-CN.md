# Team Paper Lite — 示例论文

[English](./README.md) | 中文

本仓库展示由 [Team Paper Lite](https://github.com/MrPEAnutbutt) **端到端自动
生成**的实证经济学示例论文。Team Paper Lite 是一个本地 TUI/CLI 应用，能把一个
研究想法加上原始数据，转化为一篇完整论文：英文 PDF、对应的中文版本，以及一个
可复现实验包。

仓库中的每一篇 PDF 都由自动化流水线生成（intake → 文献扫描 → 数据构建 →
发现 → 拓展 → 写作 → 评审 → 交付），正文、表格与估计结果均未经人工改写。它们
作为**产品输出质量的演示**发布，而非经过同行评审的研究成果。

## 示例论文

所有文件位于 [`papers/`](./papers) 目录，均以 `demo-` 开头。

| 论文 | 主题 | 方法 | 版本 |
| --- | --- | --- | --- |
| [demo-publicbrand-foodsafety-full.pdf](./papers/demo-publicbrand-foodsafety-full.pdf) | 区域公用品牌与农产品质量安全 | 城市-品类-年份 DiD，高维固定效应 | 完整版 |
| [demo-publicbrand-org-upgrading-lite.pdf](./papers/demo-publicbrand-org-upgrading-lite.pdf) | 农产品公用品牌与食品价值链的组织升级 | 交错处理的城市-品类事件研究 | 精简版 |
| [demo-supplychain-patents-full.pdf](./papers/demo-supplychain-patents-full.pdf) | 2018 年供应链创新试点与城市专利活动 | 城市-年份 DiD，结合政策文本强度 | 完整版 |

**版本说明。** *完整版（Full）*运行完整的拓展与稳健性轮次；*精简版（Lite）*
只运行单一冠军设定。两者均由同一条流水线产出。

## “端到端生成”指什么

Team Paper Lite 驱动一条 25 阶段的锚定模型流水线，包含五个人工干预闸门。对于
这些示例，流水线在无人工改写的情况下完成了：

- 文献框架与实证设计；
- 数据构建与描述性分析；
- 双重差分 / 事件研究估计与稳健性检验；
- 表格排版、摘要回写与正文写作；
- 中文翻译与可复现实验包。

## 免责声明

这些论文为**演示用示例**。其中的数据集、识别策略与结果仅用于展示产品输出，
不应作为已确立的实证结论被引用。

## 链接

- 产品：**Team Paper Lite**（把想法 + 数据转化为完整论文）
- 英文说明：[README.md](./README.md)
