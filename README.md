# market-turning-point-predictions
Monthly ex-ante turning point predictions for 15+ markets. 29 months of continuous, verifiable data. / 15+个市场月度事前拐点预测，连续29个月可验证数据。
# Market Turning Point Predictions / 金融市场拐点预测

## English

### Overview

Monthly **ex-ante** (pre-published) turning point predictions for 15+ financial markets, covering:
- China A-shares (CSI 300, individual stocks)
- US stocks & indices (Dow Jones, Tesla, NVIDIA)
- Hong Kong stocks & index (Hang Seng, Tencent)
- Forex (Dollar Index, GBP/USD, Offshore CNY)
- Commodities (WTI Crude Oil, Gold, Rebar)
- Cryptocurrency (Bitcoin)

### Data Scope

| Item | Details |
|------|---------|
| **Time range** | November 2023 — April 2026 (29 months, continuously updated) |
| **Number of instruments** | 15 |
| **Total turning points** | ~3,000 |
| **Update frequency** | Monthly (new predictions published on the 1st of each month) |
| **Data format** | CSV (UTF-8, ISO dates: YYYY-MM-DD) |

### File Structure
data/
├── 2023/ (2023-11.csv, 2023-12.csv)
├── 2024/ (12 monthly files)
├── 2025/ (12 monthly files)
└── 2026/ (January — April, updated monthly)

### How to Verify

1. Download any CSV file
2. Open TradingView, Yahoo Finance, or Wenhua Trading Platform
3. Check if price reaches a local high/low or trend reversal within ±2 days of the predicted date

**Verification criteria:**
- ±2 trading days tolerance
- Holidays: turning point shifts to nearest trading day
- Both sustained (multi-day) and single-day turning points are valid

### Verification Criteria

#### I. Definition of a Daily Turning Point

A turning point is the date when the previous trend reverses:
- If the market was falling, the turning point day should rise
- If the market was rising, the turning point day should fall

> Note: No method guarantees 100% accuracy. This method aims for statistically significant results.

#### II. Auxiliary Indicator

Use with Daily KD indicator (parameters: 9, 3, 3).

#### III. Classification of Daily Turning Points

**(1) Sustained Turning Point**

- **Characteristic**: The trend lasts for more than 7 days between two dates
- **Essence**: Usually coincides with both a daily and weekly turning point
- **Signal**: The date of a KD golden cross or death cross (note: sometimes the next day)

**(2) Single-Day Turning Point**

- **Characteristic**: A minor fluctuation between a KD golden cross and death cross
- **Duration**: Usually the same day or the next day
- **Direction**:
  - If the trend was up, the turning point day falls
  - If the trend was down, the turning point day rises

**(3) How to Distinguish Between the Two Types**

| Type | Criteria |
|------|----------|
| Sustained | Often coincides with a weekly turning point; KD's K value is above 80 or below 20 (or more extreme) |
| Single-Day | Occurs between a golden cross and death cross; K value is typically between 20-80 |

#### IV. Handling Special Cases

- **Holidays**: If a turning point falls on a non-trading day, shift it 1 day forward or backward
- **Extreme Volatility**: The turning point may be delayed by 1 day if the price breaks through Bollinger Bands or hits an extreme value on the predicted day

#### V. How to Use

1. First, determine the trend direction using **Weekly KD**

2. **Aggressive Strategy (Bottom fishing / Top catching)**:
   - If the turning point aligns with the Weekly KD direction (golden/death cross or turning point), go long or short
   - Higher profit, but higher risk

3. **Conservative Strategy**:
   - Enter on a turning point that aligns with the weekly trend direction
   - Or enter on the second day of a single-day turning point in the opposite direction
   - Hold until a sustained turning point
   - Smaller profit, but lower risk

*Disclaimer: Past performance does not guarantee future results.*

### Verified Cases (April 2026)

*Note: Includes both sustained and single-day turning points. Both types count as valid predictions.*

| Market | Predicted | Actual | Result |
|--------|-----------|--------|--------|
| Dow Jones | March 30 (low) | Rose for several days | ✅ |
| Dow Jones | April 9 (high) | Rose then fell within the same day | ✅ |
| Bitcoin | April 2 (high) | Fell afterwards | ✅ |
| Bitcoin | April 6 (low) | Rose afterwards | ✅ |
| Hang Seng | April 13 (high) | Fell on April 13 | ✅ |
| A-Share | April 2 (high) | Fell afterwards | ✅ |
| A-Share | April 7 (low) | Rose afterwards | ✅ |

### License

This dataset is shared for research and verification purposes.

### Citation

If you use this dataset in your research, please cite:

> ruan zhe, "Market Turning Point Predictions (2023-2026)", GitHub, 2026

### Contact

**Email**: jerryruan518 [at] gmail.com

All predictions are published on Toutiao (Chinese platform) on the 1st of each month. Original publication timestamps can be verified there.
---

## 中文说明

### 概述

本数据集为**事前发布**的金融市场价格拐点预测，覆盖15+个市场，每月1日发布下月全部拐点日期。

覆盖品种：
- A股（大盘、贵州茅台等）
- 美股及指数（道琼斯、特斯拉、英伟达）
- 港股及指数（恒生指数、腾讯控股）
- 外汇（美元指数、英镑美元、离岸人民币）
- 商品（WTI原油、伦敦金、螺纹）
- 加密货币（比特币）

### 数据范围

| 项目 | 说明 |
|------|------|
| **时间跨度** | 2023年11月 — 2026年4月（连续29个月，持续更新中） |
| **品种数量** | 15个 |
| **总预测数** | 约3000个拐点 |
| **更新频率** | 每月（每月1日发布新预测，24小时内上传CSV） |
| **数据格式** | CSV（UTF-8编码，ISO日期格式 YYYY-MM-DD） |

### 文件结构
data/
├── 2023/（2023-11.csv，2023-12.csv）
├── 2024/（12个月文件）
├── 2025/（12个月文件）
└── 2026/（1月—4月，持续更新）

### 验证标准

#### 一、日线拐点的定义

拐点日是前一段走势反转的日期：
- 前段日期下跌，拐点日则上涨
- 前段日期上涨，拐点日则下跌

> 注：金融市场没有100%准确的方法，本方法追求统计显著性的预测结果。

#### 二、配合指标

与日线KD指标配合使用，KD参数为9、3、3。

#### 三、日线拐点的分类

**（1）持续型拐点**

- **特征**：两个日期之间行情走势持续超过7天
- **本质**：通常是日线拐点和周线拐点的重合日
- **信号**：KD金叉或KD死叉的日期（注：有时候为第2天）

**（2）当天型拐点**

- **特征**：KD金叉和死叉之间一段行情的小幅波动
- **时长**：通常为当天和第2天
- **方向**：
  - 如果前面涨，则当天拐点日跌
  - 如果前面跌，则当天拐点日涨

**（3）如何区分两种拐点**

| 类型 | 判断依据 |
|------|----------|
| 持续型拐点 | 通常与周线拐点日重合，KD指标的K值在80以上或20以下（或更极端） |
| 当天型拐点 | 发生在金叉日和死叉日之间，K值通常在20-80之间 |

#### 四、特殊情况处理

- **节假日**：拐点日如果在节假日，则向前或向后推1天
- **极端行情**：拐点日有时候会推迟1天，主要原因是当天价格走势相对极端，突破布林带上下轨或出现极端值

#### 五、使用方法

1. 首先用**周KD**判断多空方向

2. **激进策略（抄底逃顶）**：
   - 如果拐点日与周KD（周KD金叉死叉或向上向下拐头）同向，则做多或做空
   - 利润大，但风险也大

3. **稳健策略**：
   - 选择周线多空方向相同方向的拐点日入场
   - 选择方向相反的当天型拐点日的第2天入场
   - 持有到持续性拐点日
   - 利润小一些，但风险小

*免责声明：过去的表现不代表未来的结果。*

### 实时验证案例（2026年4月）

*注：包含持续型拐点和当天型拐点，均为有效预测。*

| 市场 | 预测拐点 | 实际表现 | 结果 |
|------|----------|----------|------|
| 道琼斯 | 3月30日（低点） | 之后连续上涨 | ✅ |
| 道琼斯 | 4月9日（高点） | 当天完成涨跌转换 | ✅ |
| 比特币 | 4月2日（高点） | 之后下跌 | ✅ |
| 比特币 | 4月6日（低点） | 之后上涨 | ✅ |
| 恒生指数 | 4月13日（高点） | 4月13日下跌 | ✅ |
| A股大盘 | 4月2日（高点） | 之后下跌 | ✅ |
| A股大盘 | 4月7日（低点） | 之后上涨 | ✅ |

### 许可证

本数据集供研究和验证用途免费使用。

### 引用

如在研究中使用本数据集，请引用：

> 阮哲, "Market Turning Point Predictions (2023-2026)", GitHub, 2026

### 联系方式

**Email**: jerryruan518 [at] gmail.com

所有预测均于每月1日在今日头条公开发布，原始发布时间戳可在平台验证。

*免责声明：过去的表现不代表未来的结果。*
