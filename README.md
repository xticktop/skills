# XTick Skill - 股票实时数据API技能

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/)
[![APIs](https://img.shields.io/badge/apis-90-green.svg)](https://github.com/xticktop/skills/blob/main/xtick/references/apidoc.md)

## 📖 项目简介

XTick Skill是一个专业的股票实时数据API技能包，为AI助手（如Lingma、Claude Code、OpenCLAW等）提供自然语言交互获取金融数据的能力。

**核心特性**:
- ✅ **全面的数据覆盖**: 沪深京A股、ETF基金、主流指数、港股、可转债
- ✅ **丰富的数据类型**: 行情数据、财务数据、技术指标、热点数据、量化因子
- ✅ **90个API接口**: 涵盖股票分析的各个维度
- ✅ **易于集成**: 提供Python SDK，开箱即用
- ✅ **AI友好**: 专为智能体设计的Skill规范文档

## 🎯 适用场景

- 📊 **量化交易**: 获取实时行情和技术指标进行策略回测
- 💼 **投资分析**: 查看财务报表、股东变化等基本面数据
- 🔥 **短线交易**: 追踪资金流向、连板天梯、概念板块等热点
- 📰 **资讯监控**: 聚合主流财经媒体新闻
- 🤖 **AI应用**: 为智能投顾、聊天机器人提供数据支持

## 🚀 快速开始

### 前置要求

- Python 3.7+
- Node.js (可选，用于skills管理工具)
- XTick账号和Token ([免费注册](http://www.xtick.top/user/account))

### 安装方法

#### 方法1: 直接复制（推荐）

```bash
# 克隆或下载本项目
git clone https://github.com/xticktop/skills.git
# 将 xtick 目录复制到你的 skills 目录
cp -r skills/xtick /your/skills/directory/
```

#### 方法2: 使用 npx skills 命令

```bash
# 从GitHub安装
npx skills add https://github.com/xticktop/skills.git --skill xtick
```

#### 方法3: 从 PyPI 安装 Python SDK

适用于在 Python 项目中调用 XTick API（Python 3.8+）：

```bash
python -m pip install --upgrade xtick-skill
```

安装后可直接导入 API 模块，并通过 `token` 参数传入在 XTick 官网获取的 Token：

```python
from xtick.scripts.api import XTickMarketApi

result = XTickMarketApi.getKlineMarket(
    type=1, code="000001", fq="1", period="1d",
    startDate="2025-01-01", endDate="2025-01-31",
    token="your_token_here",
)
print(result)
```

包及版本信息见 [PyPI: xtick-skill](https://pypi.org/project/xtick-skill/)。


### 配置Token

编辑 `xtick/scripts/Config.py` 文件：

```python
class Config:
    SERVER_URL = "http://api.xtick.top"
    TOKEN = "your_token_here"  # 替换为你的Token
```

### 运行示例

```bash
# 进入项目目录
cd DemoXtickPythonSkill

# 安装依赖
pip install requests pandas

# 运行HTTP API完整示例
python xtick/scripts/XTickStockApiClient.py
```

## 📚 功能概览

XTick提供6大类共90个HTTP API接口：

### 1️⃣ 行情数据接口 (9个接口)
- 股票列表、交易日历
- K线数据（分钟/日线/周线/月线等）
- 财务数据（股东数、财务指标、十大股东等）

### 2️⃣ 盯盘数据接口 (7个接口)
- 实时日K线、分钟K线
- 深度行情（实时/历史）
- 成交统计、日K线复权

### 3️⃣ 核心数据接口 (9个接口)
- 竞价数据（实时/历史）
- 核心指标（涨速、换手率、市盈率等）
- 除权变更、停牌数据、ST数据
- 涨跌停价格、分笔数据、分价数据

### 4️⃣ 短线热点接口 (12个接口)
- 连板天梯（涨停/跌停/炸板）
- 市场情绪指标
- 资金流向分析（实时/历史）
- 新闻资讯聚合
- 日内分时数据
- 概念板块数据
- 增量更新接口

### 5️⃣ 量化因子接口 (2个接口)
- 实时量化因子（全市场推送）
- 历史量化因子数据

### 6️⃣ 金融指标接口 (51个接口)
- 趋势指标: MACD、ADX、AROON等
- 震荡指标: KDJ、RSI、CCI、WR等
- 成交量指标: OBV、AD、ADOSC等
- 波动率指标: ATR、BOLL等
- 移动平均线: SMA、EMA、WMA等

## ⚡ 实时竞价、分钟行情与短线热点

XTick 提供开盘集合竞价、盘中实时分钟 K 线和连板天梯等实时数据接口。Python 调用统一返回 JSON 字符串；请求需传入 XTick Token，且部分数据受账号权限等级限制。完整参数、返回字段及权限说明见[接口文档](xtick/references/apidoc.md)。

| 查询需求 | Python 接口 | 数据范围与要点 | 权限 |
|---|---|---|---|
| 实时集合竞价 | `XTickCoreApi.getCoreBidTime` | 交易日 9:15–9:25，调用时返回最新竞价数据；支持单只、最多 50 只或全市场沪深京 A 股 | 黄金版、至尊版 |
| 实时分钟数据 | `XTickWatchApi.getMinuteKlineRealtime` | 盘中分钟 K 线；支持单只、最多 50 只或全市场数据 | 白银版、黄金版、至尊版 |
| 连板天梯与涨跌停热点 | `XTickHotApi.getLianbanTianti` | 盘中查询沪深京 A 股涨停、跌停或炸板股票，可查看连续涨停天数、炸板次数及封单相关字段 | 至尊版 |

### 实时集合竞价：查看竞价涨幅、竞价额和未匹配金额

`getCoreBidTime` 对应 `/doc/core/bidtime`，用于交易日 9:15–9:25 集合竞价期间查询最新竞价数据。返回字段包括竞价涨幅 `jjzf`、竞价量 `jjl`、竞价金额 `jje`、未匹配量 `nol`、未匹配金额 `noe` 和交易方向 `trend`。全市场筛选、排序和条数限制可通过 `option` 参数设置，详情见接口文档。

```python
from xtick.scripts.api import XTickCoreApi

result = XTickCoreApi.getCoreBidTime(
    type=1, code="all", token="your_token_here"
)
print(result)
```

### 实时分钟数据：获取盘中 K 线和成交量

`getMinuteKlineRealtime` 对应 `/doc/order/minute`，适合盘中查看个股或全市场分钟行情。返回字段包括时间、开高低收、成交量、成交额和前收盘价；批量查询最多支持 50 个股票代码，`code="all"` 表示全市场数据。

```python
from xtick.scripts.api import XTickWatchApi

result = XTickWatchApi.getMinuteKlineRealtime(
    type=1, code="000001", token="your_token_here"
)
print(result)
```

### 连板天梯：筛选涨停、跌停和炸板股票

`getLianbanTianti` 对应 `/doc/hot/board`。`flag=1` 查询涨停板，`flag=2` 查询跌停板，`flag=3` 查询炸板；实时查询时 `tradeDate` 使用当天交易日。返回数据包含连续涨停天数 `days`、炸板次数 `count`、首次触板时间 `ftime`、成交量和成交额，以及涨停买一或跌停卖一封单信息。

```python
from datetime import date
from xtick.scripts.api import XTickHotApi

result = XTickHotApi.getLianbanTianti(
    type=1, flag=1, tradeDate=date.today().isoformat(),
    token="your_token_here",
)
print(result)
```

**如何选择接口？** 查询集合竞价阶段的最新撮合变化用实时竞价接口；查询盘中分钟级价格和成交数据用实时分钟接口；筛选盘中涨停梯队、跌停和炸板名单用连板天梯接口。请按账号权限调用，并以接口返回的数据和更新时间为准。

## 💡 使用示例

### 示例1: 获取股票K线数据

```python
from xtick.scripts.api import XTickMarketApi

token = "your_token"
# 获取平安银行最近30天的日K线
result = XTickMarketApi.getKlineMarket(
    type=1,              # 沪深京A股
    code="000001",       # 股票代码
    fq="1",              # 不复权
    period="1d",         # 日线
    startDate="2025-12-01",
    endDate="2025-12-31",
    token=token
)
print(result)
```

### 示例2: 计算技术指标

```python
from xtick.scripts.api import XTickIndicatorApi

# 计算MACD指标
result = XTickIndicatorApi.macd(
    type=1, code="000001", period="1d", fq="front",
    startDate="2025-01-01", endDate="2025-12-31",
    inReal=2,  # 使用收盘价
    optInFastPeriod="12",
    optInSlowPeriod="26",
    optInSignalPeriod="9",
    token=token
)
```

### 示例3: 获取市场热点

### 示例5: AI助手自然语言交互

当在支持Skills的AI助手中加载本技能后，可以直接用自然语言询问：

```

👤 用户: 帮我看看贵州茅台最近的股价走势

🤖 AI: [自动调用API获取数据并分析]

   贵州茅台(600519)近30日股价表现:

   - 最高价: XXX元

   - 最低价: XXX元

   - 涨跌幅: X.XX%

   - 技术分析: MACD金叉...

```

## 🔑 权限等级

XTick采用分级权限制度：

| 等级 | 名称 | 可访问接口 | 适用人群 |
|------|------|-----------|---------|
| 1 | 青铜版 | 基础行情、财务数据、技术指标 | 个人投资者 |
| 2 | 白银版 | + 盯盘数据（深度行情） | 活跃交易者 |
| 3 | 黄金版 | + 核心数据（竞价、除权） | 专业投资者 |
| 4 | 至尊版 | + 热点数据（新闻、概念板块） | 短线高手 |
| 5 | 量化版 | + 量化因子（全市场推送） | 量化团队 |

> 💡 提示: 在官网注册后可免费试用，升级请[联系官方](http://www.xtick.top/)

## 📁 项目结构

```
DemoXtickPythonSkill/
├── xtick/
│   ├── SKILL.md                    # Skill技能文档（AI助手使用）
│   ├── references/
│   │   └── apidoc.md               # 详细API接口文档
│   └── scripts/
│       ├── Config.py               # 配置文件（Token设置）
│       ├── XTickStockApiClient.py  # HTTP API完整调用示例
│       ├── api/
│       │   ├── XTickMarketApi.py   # 行情数据API
│       │   ├── XTickWatchApi.py    # 盯盘数据API
│       │   ├── XTickCoreApi.py     # 核心数据API
│       │   ├── XTickHotApi.py      # 热点数据API
│       │   ├── XTickQuantApi.py    # 量化因子API
│       │   └── XTickIndicatorApi.py # 金融指标API
│       └── util/
│           ├── XTickUtil.py        # 工具函数
│           └── DataConvert.py      # 数据转换
├── README.md                       # 项目说明文档
└── requirements.txt                # Python依赖
```

## 📖 文档说明

- **[SKILL.md](https://github.com/xticktop/skills/blob/main/xtick/SKILL.md)**: Skill技能文档，教AI助手如何使用XTick API
- **[apidoc.md](https://github.com/xticktop/skills/blob/main/xtick/references/apidoc.md)**: 详细的HTTP API接口文档，包含所有参数说明
- **[XTickStockApiClient.py](https://github.com/xticktop/skills/blob/main/xtick/scripts/XTickStockApiClient.py)**: HTTP API完整代码示例

## ⚠️ 注意事项

1. **Token安全**: 不要将Token提交到版本控制系统，建议使用环境变量
2. **频率限制**: 遵守API调用频率限制，避免被封禁
3. **数据时效性**: 实时数据仅在交易时段（9:30-15:00）更新
4. **批量查询**: 部分接口支持批量查询，最多100个股票代码
5. **时间跨度**: 分钟数据单次请求不超过31天
6. **错误处理**: 建议添加异常处理机制

## ❓ 常见问题

**Q: 如何获取Token？**

A: 访问 [XTick官网](http://www.xtick.top/user/account) 注册账号，登录后在个人中心获取。

**Q: 支持哪些编程语言？**

A: 目前提供Python SDK，其他语言可直接调用HTTP API。

**Q: 数据更新频率是多少？**

A: 
- HTTP实时数据: 约2-3秒更新一次
- 财务数据: 盘后更新

**Q: 有调用次数限制吗？**

A: 不同权限等级有不同的调用限额，详见官网说明。

**Q: 可以用于商业用途吗？**

A: 请联系官方获取商业授权。

## 🛠️ 技术支持

- **官方网站**: http://www.xtick.top/
- **在线文档**: http://www.xtick.top/apidoc
- **问题反馈**: [GitHub Issues](https://github.com/xticktop/skills/issues)
- **邮箱联系**: support@xtick.top

## 🔗 相关资源

- [Python SDK源码](https://github.com/xticktop/xtick)
- [API在线文档](http://www.xtick.top/apidoc)
- [Skills管理工具](https://github.com/skills/skills)

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

> ⚠️ **免责声明**: 本项目仅供学习和研究使用，不构成投资建议。股市有风险，投资需谨慎。

## 🙏 致谢

感谢所有为XTick项目做出贡献的开发者和用户！

---

**Made with ❤️ by XTick Team**
