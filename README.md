# BattleTech CCG API

Public static JSON catalogue for the Wizards of the Coast BattleTech CCG: 1,434
cards across 9 sets (including Promo). No inventory counts.

Base URL: <https://thadlozen.github.io/battletech-ccg-api/>

## Endpoints

- [`data/cards.json`](https://thadlozen.github.io/battletech-ccg-api/data/cards.json) — every card
- [`data/sets.json`](https://thadlozen.github.io/battletech-ccg-api/data/sets.json) — set list with counts
- `data/{set-slug}.json` — one set: `limited`, `unlimited`, `counterstrike`,
  `mercenaries`, `mechwarrior`, `arsenal`, `crusade`, `commanders-edition`, or `promo`

For example, fetch the complete catalogue with:

```sh
curl https://thadlozen.github.io/battletech-ccg-api/data/cards.json
```

Card fields: `name`, `set`, `rarity`, `type`, `speed`, `unique`, `cost`,
`asset`, `base`, `house_clan`, `armor`, `structure`, `attack`,
`valuation_usd`, and `slug`.
