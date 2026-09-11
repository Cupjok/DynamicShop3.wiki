# Commands

The main command is `/DynamicShop`, with `/ds` as its primary alias.

## Player commands

| Command | Purpose |
|---|---|
| `/ds shop [shop]` | Open a shop |
| `/shop` | Open the shop menu |
| `/sell [hand\|handall\|all]` | Sell items |
| `/ds qsell` | Quick-sell interface |
| `/ds iteminfo` | Inspect the item in hand |
| `/ds reload` | Reload DynamicShop data |

## Shop administration

```text
/ds create <shopname> [permission]
/ds deleteshop <shopname>
/ds renameshop <old> <new>
/ds copyshop <name> <newname>
/ds mergeshop <shop1> <shop2>
/ds openshop [shopname] <playername>
/ds setdefaultshop <shopname>
/ds settax <value>
```

## Item editing

```text
/ds shop <shop> add <item> <value> <median> <stock>
/ds shop <shop> addhand <value> <median> <stock>
/ds shop <shop> edit <item> <value> <median> <stock>
/ds shop <shop> editall <field> <operator> <amount>
/ds shop <shop> sellbuy <sellonly|buyonly|clear>
```

## Shop settings

```text
/ds shop <shop> currency <currency>
/ds shop <shop> enable <true|false>
/ds shop <shop> permission [true|false|custom]
/ds shop <shop> flag <flag> <set|unset>
/ds shop <shop> fluctuation <interval> <strength>
/ds shop <shop> fluctuation off
/ds shop <shop> stockStabilizing <interval> <strength>
/ds shop <shop> shophours <open> <close>
```

Use `/ds cmdHelp on` if you want the plugin to show command-help details while working with administration commands.
