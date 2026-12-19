# claude-plugin-arcanarealm

ArcanaRealm tarot for Claude: draw cards, explore their traditional meanings and get reflective spreads, from a daily card to the Celtic Cross. Readings are for reflection and entertainment, not predictions or professional advice.

## What it contains

- **MCP server**: connects to the public ArcanaRealm service at `https://mcp.arcanarealm.com/mcp` (streamable HTTP, no sign-in).
- **Skill `tarot-reading`**: tells Claude which tool to use for each kind of reading and how to present it.

## Tools

| Tool | What it does |
| --- | --- |
| `get_daily_card` | One upright card for the day |
| `draw_single_card` | One random upright card |
| `draw_three_cards` | Three cards: `three-card`, `past-present-future` or `love-reading` |
| `draw_yes_no` | One card with a yes, no, maybe or not-yet reflection |
| `draw_horseshoe` | Seven-card Horseshoe spread |
| `draw_celtic_cross` | Ten-card Celtic Cross spread |
| `get_card_meaning` | Upright or reversed reference meaning of a card |
| `list_tarot_cards` | Browse the deck by arcana or suit |

`draw_yes_no`, `draw_horseshoe` and `draw_celtic_cross` arrive with ArcanaRealm MCP 1.1. Until that release is live, the skill offers the closest available spread.

## Install

In Claude Code:

```
/plugin marketplace add ihidzhov/claude-plugin-arcanarealm
/plugin install arcanarealm@arcanarealm
```

## Privacy

The tools receive no personal question and no conversation history. The service does not identify or track users.

- Privacy policy: <https://arcanarealm.com/chatgpt-plugin/privacy/>
- Terms of service: <https://arcanarealm.com/chatgpt-plugin/terms/>
- Support: <https://arcanarealm.com/contact/>

## License

Copyright 2026 Ivan Hidzhov. Licensed under the [Apache License 2.0](LICENSE).

The license covers this plugin repository only. The ArcanaRealm name, the MCP service and its card content are not part of it.
