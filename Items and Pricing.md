# Items and Pricing

Each shop item has trading and stock data used by the pricing system.

## Important values

- **Value** — base value used by the pricing calculation.
- **Median** — target/reference stock level for the item.
- **Stock** — current tracked stock.
- **Minimum value** — optional lower price bound.
- **Maximum value** — optional upper price bound.
- **Maximum stock** — optional stock ceiling.
- **Discount** — item-specific pricing adjustment.

## Buy and sell behavior

Items can be configured as normal buy/sell items, sell-only, or buy-only.

```text
/ds shop <shop> sellbuy sellonly
/ds shop <shop> sellbuy buyonly
/ds shop <shop> sellbuy clear
```

## Recommended pricing

The editor can calculate recommended values using the configured player-count setting and item worth data. Review recommendations before applying them to a live economy.

## Bulk editing

`editall` can modify fields using arithmetic operators such as `<=`, `+`, `-`, `*`, and `/`.

Example:

```text
/ds shop Farming editall value * 1.10
```

Always test bulk changes on a backup or staging server first.

## Item metadata

DynamicShop3 can preserve configurable item names, lore, and tooltip-related metadata for decorative or customized shop items. Use the item editor rather than relying only on material names when custom item data matters.
