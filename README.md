# BattleTech CCG API

Public static JSON catalogue for the Wizards of the Coast BattleTech CCG: 1,434
cards across 9 sets (including Promo). No inventory counts.

Base URL: <https://raw.githubusercontent.com/thadlozen/battletech-ccg-api/main/>

## Endpoints

- [`data/cards.json`](https://raw.githubusercontent.com/thadlozen/battletech-ccg-api/main/data/cards.json) — every card
- [`data/sets.json`](https://raw.githubusercontent.com/thadlozen/battletech-ccg-api/main/data/sets.json) — set list with counts
- `data/{set-slug}.json` — one set: `limited`, `unlimited`, `counterstrike`,
  `mercenaries`, `mechwarrior`, `arsenal`, `crusade`, `commanders-edition`, or `promo`

For example, fetch the complete catalogue with:

```sh
curl https://raw.githubusercontent.com/thadlozen/battletech-ccg-api/main/data/cards.json
```

Card fields: `name`, `set`, `rarity`, `type`, `speed`, `unique`, `cost`,
`asset`, `base`, `house_clan`, `armor`, `structure`, `attack`,
`valuation_usd`, and `slug`.
