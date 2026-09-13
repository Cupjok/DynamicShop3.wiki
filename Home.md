# DynamicShop3 Wiki

DynamicShop3 is a GUI shop plugin with **dynamic prices**: prices move with supply and demand. It is a maintained fork of sat7's DynamicShop, with modern Minecraft support, Folia, more currencies and many fixes.

## Highlights

- 🖱️ **Build shops in the GUI.** Click an empty slot, then click any item in your own inventory, and it is in the shop. See [[Creating and Editing Shops]].
- 🧬 **Full item data (NBT).** Custom names, lore, enchantments, custom model data and plugin data are stored and matched exactly. See [[Items and Pricing]].
- 📈 **Dynamic pricing** based on stock and a median, with optional fluctuation and stock stabilization. See [[Dynamic Pricing]].
- 💰 **Many currencies.** Any Vault economy, Exp, PlayerPoints, Jobs Reborn points and MultiCurrency, chosen per shop. See [[Economy and Currencies]].
- ⌨️ **Command items** that run console commands when bought. See [[Command Items]].
- 🧺 **Quick sell and `/sell`.** Players only ever sell what a shop buys, and never for nothing. See [[Selling and Quick Sell]].
- 🌐 **One jar for Minecraft 1.21 – 26.2** on Paper, Purpur and Folia. See [[Folia and Platform Support]].
- 🔒 **Safe data.** Atomic saves, broken YAML is never overwritten, and updates never reset your settings. See [[Updating]].

## Quick start

1. Put the jar in `plugins/`, together with Vault and an economy plugin. See [[Installation]].
2. Start the server.
3. `/ds createshop Farming` creates a shop and opens it.
4. Click an empty slot, then click an item in your inventory. Set its prices and save.
5. `/ds shop Farming enable true`, and players can use `/ds shop Farming`.

## Links

- [Releases (downloads)](https://github.com/Cupjok/DynamicShop3/releases)
- [Source code](https://github.com/Cupjok/DynamicShop3)
- [MultiCurrency](https://github.com/Cupjok/MultiCurrency)
- [Discord](https://discord.gg/5HQjBqU)
