# AI 中转站实测手册

不测评任何具体平台，只给可复现的测试方法。网上的"实测横评"你只能当线索看——别人的网络、时段、任务都和你不一样，唯一可信的是你自己跑出来的数据。

## 文章列表

| # | 文章 | 解决什么问题 |
|---|------|-------------|
| 1 | [我是怎么实测一个中转站的：可复现的 TTFT / TPS / 模型一致性测试流程](https://mrshrawho.github.io/ai-relay-testing-playbook/how-to-test-a-relay/) | 延迟、速度、模型真实性的完整测试流程，附 Python 脚本 |
| 2 | [充值之前，我会对一个中转站做这 24 项检查](https://mrshrawho.github.io/ai-relay-testing-playbook/pre-purchase-checklist/) | 充值前尽调清单：定位、价格透明度、模型真实性、稳定性、隐私、跑路风险 |
| 3 | [选中转站的 6 个硬指标：为什么我把缓存价格放在第三位](https://mrshrawho.github.io/ai-relay-testing-playbook/cache-price-trap/) | 缓存价 10% vs 30% 的账单差 2.2 倍，多数人从不检查 |
| 4 | ["注册就送免费额度"：够不够用，算一笔账就知道](https://mrshrawho.github.io/ai-relay-testing-playbook/free-tier-reality/) | 免费额度的三种形态、用量估算公式、5 分钟接入教程 |

## 配套阅读

选型决策系列：[ai-relay-selection-2026](https://github.com/mrshrawho/ai-relay-selection-2026) —— 五维评分卡、企业采购、生产硬指标、低价陷阱、软文识别。

## 原则

- 文中所有价格标注核验日期，过期数据不用于决策
- 性能数据只信自己的实测，方法和脚本全部公开
- 任何平台单平台余额不超过一个月用量

*价格与功能信息以各平台实时公示为准。*
