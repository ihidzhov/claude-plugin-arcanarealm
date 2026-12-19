# claude-plugin-arcanarealm

ArcanaRealm tarot for Claude: draw cards, explore their traditional meanings and get reflective readings: a daily card, a single card or a three-card spread. Readings are for reflection and entertainment, not predictions or professional advice.

## What it contains

- **MCP server**: connects to the public ArcanaRealm service at `https://mcp.arcanarealm.com/mcp` (streamable HTTP, no sign-in).
- **Skill `tarot-reading`**: tells Claude which tool to use for each kind of reading and how to present it.

## Tools

| Tool | What it does |
| --- | --- |
| `get_daily_card` | One upright card for the day |
| `draw_single_card` | One random upright card |
| `draw_three_cards` | Three cards: `three-card`, `past-present-future` or `love-reading` |
| `get_card_meaning` | Upright or reversed reference meaning of a card |
| `list_tarot_cards` | Browse the deck by arcana or suit |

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
