# Troubleshooting

## Shop does not open

Check that the plugin loaded without errors, the shop exists, the shop is enabled, and the player has the required permission.

## Currency is unavailable

Confirm the dependency is installed and loaded, then check that the intended currency exists. For Vault, verify that an economy provider is actually registered through Vault.

## Prices look unexpected

Review the item's value, median, stock, minimum/maximum values, discount, fluctuation, and stock-stabilization settings. Check whether recent trading volume changed the price.

## Items are missing

Check page/rotation state, item enablement, shop flags, permissions, and shop hours. Reload after external YAML changes.

## `/sell` does not work

Check `dshop.sell`, the sell/buy mode of the item, inventory contents, and the selected currency/economy provider.

## MultiCurrency transaction recovery

If a server stops during a MultiCurrency transaction, do not manually edit transaction data. Restart normally and allow the plugin's recovery path to process unfinished orders.

## After upgrading

Test a representative buy, sell, quick-sell, currency selection, GUI navigation, and reload. Compare logs with the previous version if behavior changed.

When reporting a bug, include the DynamicShop3 version, Minecraft/server version, Java version, relevant integration versions, exact command/action, and the relevant console error.
