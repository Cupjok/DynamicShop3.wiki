# Creating and Editing Shops

## Create a shop

```text
/ds create <shopname> [permission]
```

Example:

```text
/ds create Farming
```

Open it with `/ds shop Farming`.

## Add items

The shop editor supports adding an item from a material name or from the item in your hand.

```text
/ds shop Farming add DIAMOND 100 64 500
/ds shop Farming addhand 100 64 500
```

The values represent the item's configured value/base price, recommended median, and stock. The extended form also accepts minimum and maximum values.

## Edit items

```text
/ds shop Farming edit DIAMOND 100 64 500
```

Use `editall` when the same change should be applied to many items.

## Shop structure

A shop can contain multiple pages. Page layout, background, item positions, maximum page count, and start-page behavior can be customized through the GUI/editor commands.

## Copy, rename, merge

```text
/ds copyshop Farming Farming2
/ds renameshop Farming FarmingOld
/ds mergeshop Farming Farming2
```

Back up shop data before large structural changes.

## Enable/disable

```text
/ds shop Farming enable false
/ds shop Farming enable true
```

A disabled shop remains configured but cannot be used normally until re-enabled.
