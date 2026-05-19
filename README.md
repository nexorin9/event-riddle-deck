# EventRiddle-Deck — 不良事件矛盾线索牌排查台

CLI/TUI 工具，输入不良事件ID，系统从病程记录、护理记录、计费记录中提取矛盾点，输出「线索牌式」分步排查卡片，用户按线索逐步核实，最终生成「事件矛盾排查说明书」供科主任/医务科会签。

## 项目概述

**核心功能**：将不良事件的多源数据（病程记录、护理记录、计费记录）进行矛盾检测，以"线索牌"的方式引导使用者逐步排查，最终输出可会签的排查说明书。

**目标用户**：医务科、质控科、信息科、临床科室主任及护士长

## 核心模块

1. **DataLoader** — 四源数据加载与查询
2. **ContradictionDetector** — 矛盾检测规则引擎（存在性/时间线/内容）
3. **SeverityClassifier** — 严重度分类与线索生成
4. **ClueDeckGenerator** — 线索牌序列生成器
5. **ContradictionExplainer** — LLM 辅助说明文案（Mock）
6. **CLI** — 命令行入口（analyze/list/clue/report）
7. **TUIViewer** — 终端线索牌交互界面
8. **SignableReportGenerator** — 可打印会签报告生成器

## 技术栈

- **语言**：TypeScript / Node.js
- **CLI 框架**：原生Commander或Yargs
- **TUI**：chalk（终端着色）
- **规则引擎**：纯TypeScript实现

## 命令行接口

```bash
# 分析不良事件
event-riddle-deck analyze <eventId>

# 列出所有事件
event-riddle-deck list

# 查看线索牌详情
event-riddle-deck clue <clueId>

# 生成会签报告
event-riddle-deck report <eventId>
```

## 数据说明

data/ 目录下包含4套脱敏模拟数据：
- `events.json` — 不良事件表
- `progress.json` — 病程记录表
- `nursing.json` — 护理记录表
- `billing.json` — 计费记录表

## 使用示例

```bash
# 初始化项目
npm install

# 构建
npm run build

# 分析事件
npm run analyze -- EVT001

# 列出所有事件
npm run list

# 生成会签报告
npm run report -- EVT001
```

## 严重度等级

| 等级 | 颜色 | 说明 |
|------|------|------|
| critical | 红色 | 严重矛盾，需优先排查 |
| high | 黄色 | 高风险矛盾 |
| medium | 蓝色 | 中等风险 |
| low | 绿色 | 低风险提示 |

## 项目结构

```
event-riddle-deck/
├── data/                  # 模拟数据
├── src/
│   ├── types/            # 类型定义
│   ├── data/             # 数据加载
│   ├── engine/           # 规则引擎
│   ├── llm/              # LLM辅助模块
│   ├── cli/              # 命令行入口
│   ├── tui/              # 终端UI
│   └── report/           # 报告生成
├── bin/                   # CLI入口脚本
├── README.md
├── package.json
└── tsconfig.json
```

## License

MIT

---

## 支持作者

如果您觉得这个项目对您有帮助，欢迎打赏支持！
Wechat:gdgdmp
![Buy Me a Coffee](buymeacoffee.png)

**Buy me a coffee (crypto)**

| 币种 | 地址 |
|------|------|
| BTC | `bc1qc0f5tv577z7yt59tw8sqaq3tey98xehy32frzd` |
| ETH / USDT | `0x3b7b6c47491e4778157f0756102f134d05070704` |
| SOL | `6Xuk373zc6x6XWcAAuqvbWW92zabJdCmN3CSwpsVM6sd` |