# Channel Sales Insight | 渠道销售洞察分析

> **3C Retail Channel Revenue Analysis & Partner Grading**
> 3C 零售渠道营收分析与渠道商分级 — 基于 Apple 大中华区 RTM (Route-to-Market) 渠道场景

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![pandas](https://img.shields.io/badge/pandas-2.x-150458.svg)](https://pandas.pydata.org/)
[![matplotlib](https://img.shields.io/badge/matplotlib-3.x-11557c.svg)](https://matplotlib.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📌 项目简介 / Overview

本项目以 **Apple 大中华区渠道零售业务** 为业务背景，使用 `pandas` + `matplotlib` 对 5 家渠道合作伙伴的 12 笔订单数据进行系统性分析，输出 **渠道营收排行 / SKU TOP / 渠道-SKU 交叉 / ABC 分级 / RTM Finance 业务建议** 5 个维度的洞察。

A pandas + matplotlib analytics notebook on Apple Greater China **RTM (Route-to-Market) channel sales**, delivering revenue ranking, top-SKU analysis, channel × SKU cross-tabulation, ABC partner grading, and **actionable RTM Finance recommendations**.

> 💡 **配套项目 / Companion**: [channel-erp-dashboard](https://github.com/ayj516/channel-erp-dashboard) — Flask + SQLAlchemy 渠道 ERP 系统（提供本项目的数据来源）

---

## 🎯 业务问题 / Business Questions

1. 哪些渠道贡献了最多营收？头部集中度如何？
2. 哪些 SKU 是核心引流品？哪些是利润品？
3. 不同渠道的产品偏好是否有差异？是否存在错配？
4. 如何对渠道商进行 ABC 分级？分级后的合作策略应如何差异化？

---

## 📊 分析维度 & 关键发现 / Analysis & Key Findings

### 1. 渠道营收排行 / Channel Revenue Ranking

![Channel Revenue](charts/01_channel_revenue.png)

| 渠道 / Channel | 营收 / Revenue | 占比 / Share |
|---|---:|---:|
| 天猫 Apple 官方旗舰店 | ¥252,950 | **32.6%** |
| 京东自营 Apple 旗舰店 | ¥243,960 | **31.4%** |
| Apple Store 三里屯 | ¥143,981 | 18.6% |
| 教育行业代理商-华师大 | ¥80,989 | 10.4% |
| 苏宁易购 苹果授权专营 | ¥53,990 | 7.0% |

> 🔑 **头部 2 家电商渠道贡献 64% 营收**，集中度高，符合 3C 数码品类电商主导特征。

### 2. SKU 营收 TOP / Top-Selling SKUs

![SKU Revenue](charts/02_sku_revenue.png)

> 🔑 **iPhone 15 Pro 256G** 单 SKU 营收 ¥27 万，占总营收 35%，是绝对核心引流品。

### 3. 渠道 × SKU 交叉分析 / Channel × SKU Heatmap

![Channel x SKU Heatmap](charts/03_channel_sku_heatmap.png)

> 🔑 **Apple Store 偏 iPhone 高端 / 电商品类全 / 教育代理偏 Mac+iPad** — 渠道定位差异显著。

### 4. 渠道商 ABC 分级 / Channel Partner Grading

![ABC Grading](charts/04_abc_grading.png)

| 等级 / Grade | 标准 | 渠道 |
|---|---|---|
| **A (Strategic)** | ≥ 25% | 天猫、京东 |
| **B (Important)** | 10%~25% | Apple Store 三里屯、教育代理 |
| **C (Long-tail)** | < 10% | 苏宁 |

### 5. RTM Finance 策略建议 / Recommendations

| 等级 | 策略 / Strategy |
|---|---|
| **A 级** | 提高返点 + 联合营销预算 + 新品首发权益 |
| **B 级** | 维持常规返点 + 体验店流量倾斜 + 教育批量价 |
| **C 级** | 阶梯激励政策 + 品类拓展引导 |

---

## 🚀 快速开始 / Quick Start

```bash
git clone https://github.com/ayj516/channel-sales-insight.git
cd channel-sales-insight
pip install -r requirements.txt
jupyter notebook channel_analysis.ipynb
```

或直接在 GitHub 上查看 [`channel_analysis.ipynb`](channel_analysis.ipynb) — GitHub 自动渲染 notebook 的代码、表格和图表。

Or simply view [`channel_analysis.ipynb`](channel_analysis.ipynb) directly on GitHub — outputs are pre-rendered.

---

## 📂 项目结构 / Project Structure

```
channel-sales-insight/
├── channel_analysis.ipynb    # 主分析 notebook（含完整代码 + 表格 + 4 张图表输出）
├── data/
│   └── orders.csv             # 订单原始数据（12 行 × 9 列）
├── charts/                    # 导出的图表 PNG
│   ├── 01_channel_revenue.png
│   ├── 02_sku_revenue.png
│   ├── 03_channel_sku_heatmap.png
│   └── 04_abc_grading.png
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 🛠 技术栈 / Tech Stack

- **数据处理 / Data**: `pandas` (groupby / pivot_table / agg)
- **可视化 / Viz**: `matplotlib` (柱状图 + 饼图 + 热力图)
- **业务建模 / Modeling**: 营收占比 → ABC 分级 → 差异化策略

---

## 📖 数据说明 / Data Description

- **样本量**: 12 笔订单 / 5 家渠道合作伙伴 / 6 个 SKU
- **时间范围**: 2025-12-01 ~ 2025-12-25
- **总营收**: ¥775,870
- **数据来源**: 配套项目 `channel-erp-dashboard` 系统的演示数据库

> ⚠️ **演示数据声明 / Disclaimer**: 本项目使用的渠道商名称、SKU 与价格基于公开市场信息构造，仅用于技术演示，不代表 Apple 官方真实业务数据。

---

## 👤 作者 / Author

**ayj** — 软件工程, 新疆师范大学 (Xinjiang Normal University)
*面向数据分析与零售金融方向 / Aspiring data & retail finance analyst*

GitHub: [@ayj516](https://github.com/ayj516)
配套项目 / Companion repo: [channel-erp-dashboard](https://github.com/ayj516/channel-erp-dashboard)

---

## 📄 License

MIT License — see [LICENSE](LICENSE)
