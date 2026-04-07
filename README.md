# Al Brooks Price Action Skill

[中文说明](./README.zh-CN.md)

Brooks-style price action analysis skill for Codex-style agents and compatible skill runtimes. It focuses on chart context, the active setup near the hard right edge, and a practical tradeability decision: `actionable`, `watch`, or `none`.

This project is inspired by the trading framework popularized by Al Brooks. It is an independent community skill and is not affiliated with, endorsed by, or published by Al Brooks or Brooks Trading Course.

## Source Repository

- GitHub: [ovels/al-brooks-price-action](https://github.com/ovels/al-brooks-price-action)

## What This Skill Does

- Analyzes OHLC bars, candlestick sequences, and recent chart structure
- Classifies market context such as `trending`, `trading_range`, `broad_channel`, and `always_in`
- Identifies Brooks-style setups near the current edge of the chart
- Evaluates signal quality, context fit, and whether confirmation is still needed
- Produces practical trade planning details such as entry, stop, target, and `scalp` vs `swing`
- Supports structured output, including a compact JSON block when needed

## Good Fit

Use this skill when you want an agent to help with:

- Brooks-style discretionary chart analysis
- Trend vs trading range judgment
- Always In bias and magnet analysis
- Setup identification such as High 1-4, Low 1-4, breakout pullback, tight channel breakout pullback, IOI, wedge, final flag, and double top/bottom pullback
- Signal bar quality review
- Tradeability and no-trade decisions
- Entry, stop, target, and trade management framing

## Repository Layout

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

The publishable skill lives at [`skills/al-brooks-price-action`](./skills/al-brooks-price-action).

## Included Materials

- `SKILL.md`: the main agent instructions, workflow, output shape, and operating rules
- `agents/openai.yaml`: UI metadata for skill discovery
- `references/core_concepts.md`: Brooks-style terminology and core mental models
- `references/market_context_checklist.md`: environment classification and tradeability checks
- `references/setup_taxonomy.md`: setup families and failure patterns
- `references/entries_and_exits.md`: entry logic, stop placement, targets, and no-trade filters

## Example Prompt

```text
Use $al-brooks-price-action to classify the chart context, identify the active setup near the hard right edge, and decide whether it is actionable, watch, or no trade.
```

You can also give it:

- chart screenshots
- OHLC tables
- multi-timeframe summaries
- another analyst's notes for review

## Output Style

The default response shape is:

1. Market Context
2. Active Setup
3. Tradeability
4. Bottom Line

When structured output is helpful, the skill can also append a machine-readable JSON block.

## Installation Notes

This repository is structured so the skill can be installed from the repo path:

```text
skills/al-brooks-price-action
```

Clone the repository:

```bash
git clone https://github.com/ovels/al-brooks-price-action.git
```

For manual installation, copy that folder into your local skills directory and keep the internal structure unchanged.

## Scope And Boundaries

- This is for discretionary price action analysis, not automated trade execution
- It prioritizes price action and chart context over indicator-heavy analysis
- It works best when the latest bars are visible and readable
- It should describe only what is visible on screenshots and avoid inventing missing prices or bars

## License

This repository includes an MIT `LICENSE` file for straightforward open-source reuse.
