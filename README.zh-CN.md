# Al Brooks Price Action Skill

[English README](./README.md)

这是一个面向 Codex 类 agent 的 Brooks 风格价格行为分析 skill，核心目标是帮助模型围绕图表右侧最新区域做出更稳定的判断：先看市场背景，再识别当前 setup，最后给出 `actionable`、`watch` 或 `none` 的 tradeability 结论。

这个项目受 Al Brooks 的价格行为分析框架启发，但它是一个独立的社区 skill，与 Al Brooks 或 Brooks Trading Course 没有隶属、授权或官方合作关系。

## 源码仓库

- GitHub: [ovels/al-brooks-price-action](https://github.com/ovels/al-brooks-price-action)

## 适用场景

- Brooks 风格图表分析
- 趋势、区间、broad channel 判断
- Always In 偏置和 magnet 分析
- setup 识别：High 1-4、Low 1-4、breakout pullback、tight channel breakout pullback、IOI、wedge、final flag、double top/bottom pullback
- signal bar 质量评估
- 可交易性判断，或者明确给出 no-trade
- entry、stop、target，以及 scalp / swing 的规划

## 仓库结构

```text
.
├── README.md
├── README.zh-CN.md
└── skills/
    └── al-brooks-price-action/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── core_concepts.md
            ├── entries_and_exits.md
            ├── market_context_checklist.md
            └── setup_taxonomy.md
```

真正可分发的 skill 目录是 [`skills/al-brooks-price-action`](./skills/al-brooks-price-action)。

## 包含内容

- `SKILL.md`：主说明文件，定义分析流程、输出结构和操作规则
- `agents/openai.yaml`：skill 列表展示用元数据
- `references/core_concepts.md`：术语、核心视角和常用标签
- `references/market_context_checklist.md`：市场环境分类与 tradeability 检查
- `references/setup_taxonomy.md`：常见 setup 类型和失败模式
- `references/entries_and_exits.md`：进场、止损、目标位和 no-trade 条件

## 示例 Prompt

```text
Use $al-brooks-price-action to classify the chart context, identify the active setup near the hard right edge, and decide whether it is actionable, watch, or no trade.
```

它适合接收的输入包括：

- 图表截图
- OHLC 表格或文本
- 多时间框架摘要
- 其他分析师或 agent 的分析笔记

## 输出方式

默认输出结构是：

1. Market Context
2. Active Setup
3. Tradeability
4. Bottom Line

如果需要机器可读结果，也可以追加一个 JSON block。

## 安装说明

这个仓库已经按可安装路径整理好了，目标目录是：

```text
skills/al-brooks-price-action
```

可以直接克隆仓库：

```bash
git clone https://github.com/ovels/al-brooks-price-action.git
```

如果你手动安装，复制这个目录到本地 skills 目录即可，内部结构不要改动。

## 边界说明

- 它用于主观价格行为分析，不负责自动下单或交易执行
- 它优先关注价格行为和上下文，而不是指标堆砌
- 最适合用于能清楚看到右侧最新 bars 的图表
- 遇到截图不清晰时，应只描述可见信息，不虚构价格或 bar 细节

## 许可证

这个仓库现在已经包含了一个 MIT `LICENSE` 文件，方便 GitHub 和 ClawHub 用户理解使用和分发边界。
