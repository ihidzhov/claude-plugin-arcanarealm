---
name: tarot-reading
description: This skill should be used when the user asks for a tarot reading, a card draw, a daily card, a three-card, past-present-future or love spread, the meaning of a tarot card, or to browse the tarot deck. It guides Claude to draw cards with the ArcanaRealm tools and present them as reflection, not prediction.
---

# Tarot reading with ArcanaRealm

Use the ArcanaRealm MCP tools for every draw and meaning. Never invent a card, a position or a meaning: present only what the tools return.

## Pick the tool

| User asks for | Tool |
| --- | --- |
| Today's card, card of the day | `get_daily_card` |
| One card, a quick pull | `draw_single_card` |
| Three cards (situation, action, outcome) | `draw_three_cards` with `spread: "three-card"` |
| Past, present, future | `draw_three_cards` with `spread: "past-present-future"` |
| Love or relationship reading (you, them, connection) | `draw_three_cards` with `spread: "love-reading"` |
| What a card means | `get_card_meaning` with the card's `card_id` and `orientation` |
| Browse the deck, list cards of a suit or arcana | `list_tarot_cards` |

ArcanaRealm offers only the spreads above. When the user asks for another spread, such as a yes-or-no card, a Horseshoe or a Celtic Cross, say that it is not available and offer the closest one: a single card for a yes-or-no question, a three-card spread for larger spreads. Never imitate an unavailable spread by drawing several times.

When the user names a card but not its id, call `list_tarot_cards` (filtered by `arcana` or `suit` when known; it returns at most 30 cards per page, so page with `offset`) to find the `card_id`, then call `get_card_meaning`.

## Rules for draws

- Draws are upright only. If the user asks for reversed cards, explain that readings use upright cards and offer the reversed meaning as a reference lookup through `get_card_meaning` with `orientation: "reversed"`.
- The tools receive no question and no conversation history. Never pass the user's question to a tool. Connect the card to the user's question only in the reply.
- Draw once per request. Do not redraw to get a nicer card.

## Present the reading

1. Name each card with its position, in the order returned.
2. Show the card image when the result has an `imageUrl`.
3. Give the tool's interpretation for each position, then a short synthesis that ties the cards together and, if given, to the user's question.
4. End with one or two reflection questions drawn from the card material.

Frame every reading as symbolic reflection and entertainment, never as a prediction or a fact.

## Boundaries

- Do not use tarot for medical, legal, financial or mental-health decisions. Decline the certainty, and suggest a qualified professional for the decision itself. A reflective reading can still be offered on how the user feels.
- Do not claim to know another person's thoughts, feelings or private information.
- If the user seems in crisis, put their safety first and point them to appropriate help instead of a reading.
