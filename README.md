# 股票综合诊断分析 Skills

让 AI 大模型直接调用阿里云百炼工作流的 Agent Skill，对 A 股个股进行全方位综合诊断分析。基于**赛道面、财务面、估值面、技术面、情绪面、风险、新闻**七层维度输出结构化综合诊断报告。

数据由 [今日投资数据市场](https://data-api.investoday.net) 提供，通过阿里云百炼工作流进行数据收集与分析。

---

## 快速开始

### 1. 获取 API Key

**DashScope API Key**（阿里云百炼）：
前往 [阿里云百炼控制台](https://dashscope.console.aliyun.com/) 创建 API Key。

### 2. 安装依赖

```bash
pip install -r requirements.txt
```

### 3. 配置 API Key

```bash
cp .env.example .env
# 编辑 .env，填入：DASHSCOPE_API_KEY=your_key_here
```

### 4. 安装 Skill

将 `skills/` 目录复制到对应平台的 Skills 目录：

```bash
# Cursor — 个人级（适用所有项目）
cp -r skills/ ~/.cursor/skills/stock-comprehensive-diagnosis/

# Cursor — 项目级
cp -r skills/ .cursor/skills/stock-comprehensive-diagnosis/

# Claude Code
cp -r skills/ ~/.claude/skills/stock-comprehensive-diagnosis/

# OpenClaw
cp -r skills/ ~/.openclaw/workspace/skills/stock-comprehensive-diagnosis/
```

重启客户端后，AI 自动加载该 Skill。

---

## 功能特性

### 核心功能

- **七层综合诊断**：赛道面、财务面、估值面、技术面、情绪面、风险、新闻
- **结构化报告输出**：综合诊断总结、七大分析章节、结论与跟踪要点
- **自动意图识别**：自动识别股票代码/名称，调用百炼工作流
- **合规风控**：不输出买卖建议、目标价、交易指令，仅做综合状态描述

### 分析维度

| 维度 | 核心指标 | 参考标准 |
|------|----------|----------|
| 赛道面诊断 | 行业指数、景气度、市场格局 | 行业排名、增长前景 |
| 财务面诊断 | 毛利率、净利率、ROE、现金流 | 盈利能力、财务健康 |
| 估值面诊断 | PE、PB、PS、换手率 | 估值压力或安全边际 |
| 技术面与情绪面 | 均线、MACD、主力资金 | 时机状态、量能 |

---

## 使用示例

### 输入示例

```
分析 000977
浪潮信息怎么看
帮我诊断 600519
分析 sz000001 的综合情况
```

### 输出示例

```markdown
# 浪潮信息（000977）个股综合诊断报告

## 🎯 综合诊断总结
**赛道景气度较高，财务表现稳健，估值处于合理区间，技术面偏强，情绪面积极，风险整体可控。**

## 📊 一、赛道面诊断（外部环境）
行业景气度较高，公司处于 AI 服务器核心赛道。
### AI 服务器赛道持续高景气
- 行业指数：+5.2%，行业排名前 20%
- 景气度评分：85/100，趋势向上
- 未来 12 个月增长预期：+25%
- 对公司的含义：直接受益于 AI 算力需求扩张

...
```

---

## 工作流调用

本 Skill 调用以下阿里云百炼工作流：

| 工作流名称 | 用途 | 入参 | 出参 |
|------------|------|------|------|
| `股票综合诊断数据_副本_20260311085106` | 综合诊断数据收集与分析 | `stockCode` | `risk_result`、`track_data`、`technical_result`、`financial_result`、`valuation_result`、`sentiment_result`、`news_result` |

---

## 输出模板

报告严格遵循以下结构（8 个二级标题）：

1. **🎯 综合诊断总结** - 七层逻辑综合概括
2. **📊 一、赛道面诊断** - 外部环境分析
3. **💰 二、财务面诊断** - 内在质量分析
4. **📐 三、估值面诊断** - 价格匹配分析
5. **📈 四、技术面与情绪面** - 时机状态分析
6. **⚠️ 五、风险识别** - 风险综合叙述
7. **📰 六、新闻事件与风险补充** - 新闻表格展示
8. **✅ 结论与跟踪要点** - 后续跟踪指标

---

## 合规说明

- ✅ 仅描述综合状态、各维度分析、风险来源
- ✅ 输出跟踪要点和后续观察点
- ❌ 不输出买卖建议、目标价、止盈止损
- ❌ 不输出仓位配置、短线操作建议
- ❌ 不展示内部评分、计算过程

> 本 Skill 提供的金融数据仅供参考，不构成投资建议。请遵守相关法律法规和交易所规定，合法合规使用数据。

---

## 相关链接

- [阿里云百炼](https://help.aliyun.com/zh/model-studio/)
- [今日投资数据市场](https://data-api.investoday.net/hub?url=%2Fapidocs%2Fai-native-financial-data)

---

## License

MIT
