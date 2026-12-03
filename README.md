# cshop

A chest-shop plugin for Spigot/Purpur 26.3. It provides player-owned shops,
unlimited administrator shops, Japanese/English menus and signs, configurable
shop displays, and Vault economy integration.

## Requirements

- Java 25
- Spigot or Purpur 26.3
- [Vault](https://github.com/MilkBowl/Vault)
- A Vault-compatible economy provider

## Install

1. Install Vault and an economy provider on the server.
2. Copy the built JAR into the server's `plugins/` directory.
3. Start or restart the server.

## Configuration

### 設定の反映 / Applying changes

Edit `plugins/cshop/config.yml`, save it, and restart the server.

```yaml
currency-symbol: '$'
max-shops-per-player: 30 # -1 makes the player-shop limit unlimited
disabled-worlds: []
hologram-display-distance: 24 # 0 disables the display
```

Shop displays and their item preview are created only when a player is within
the configured distance. The item preview is protected from pickup, merging,
hopper collection, damage, despawning, portals, and fishing.

## Commands

| Command | Permission | Description |
| --- | --- | --- |
| `/chestshop <buy-price> <sell-price>` | `chestshop.create` | Create a player shop while holding the product and looking at a chest, barrel, or shulker box. |
| `/admincshop <buy-price> <sell-price>` | `chestshop.admin` | Create an unlimited administrator shop. |

`chestshop.use` is granted to all players by default. `chestshop.admin` is OP-only by default.

## Build

```powershell
.\gradlew.bat build
```

The plugin JAR is written to `build/libs/`.

## License

This project is licensed under the [GNU General Public License v3.0 or later](LICENSE).

## 共通ルール

[リテ鯖プラグイン共通ルール](../../README.md)
