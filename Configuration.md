# Configuration

Main file: `plugins/DynamicShop/config.yml`

## General

| Key | Purpose |
|---|---|
| `Language` | Language used by messages and UI text |
| `Prefix` | Chat prefix |
| `Command.UseShopCommand` | Enables the `/shop` command behavior |
| `Command.DefaultShopName` | Default shop used by command shortcuts |
| `Command.OpenStartPageInsteadOfDefaultShop` | Opens the start page instead of the default shop |

## Economy and shop behavior

| Key | Purpose |
|---|---|
| `Shop.SalesTax` | Global sales tax percentage |
| `Shop.DeliveryChargeScale` | Delivery-charge scaling factor |
| `Shop.DeliveryChargeMin` | Minimum delivery charge |
| `Shop.DeliveryChargeMax` | Maximum delivery charge |
| `Shop.NumberOfPlayer` | Player-count value used by recommended pricing calculations |
| `Shop.UseLegacyStockStabilization` | Selects the legacy stock-stabilization algorithm |

## UI

Important options include `UI.IntFormat`, `UI.DoubleFormat`, `UI.LocalizedItemName`, `UI.UsePlaceholderAPI`, `UI.UseHexColorCode`, and inventory-click search settings.

## Logs and backups

`Log.SaveLogs` enables transaction logs. `Log.CullLogs` and its age/time settings control cleanup.

`ShopYmlBackup.Enable` enables periodic shop YAML backups. `ShopYmlBackup.IntervalMinutes` controls the interval and `ShopYmlBackup.CullAgeMinutes` controls retention.

Always back up before changing configuration or upgrading the plugin.
