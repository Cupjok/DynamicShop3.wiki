# Folia and Platform Support

DynamicShop3 declares Folia support and is intended for Paper-family servers.

## Supported platforms

- Paper
- Purpur
- Folia

The project currently targets Minecraft 1.16.5–26.2. Runtime Java support is Java 21+, while current source builds require Java 25+.

## Folia deployment

Use a recent supported Folia build and test the complete plugin stack. Economy and integration plugins also need to be compatible with your server platform.

Avoid assuming that every Vault, PlayerPoints, Jobs Reborn, or other dependency is Folia-safe simply because DynamicShop3 itself is Folia-supported.

## Scheduling

The codebase uses scheduler utilities to abstract server scheduling. This is important for Folia's region/thread model.

## Migration checklist

1. Back up `plugins/DynamicShop/`.
2. Test on a staging Folia server.
3. Verify shop GUI interaction.
4. Test buy and sell transactions.
5. Test each enabled currency integration.
6. Verify logs, backups, rotations, and commands.
7. Only then migrate production traffic.
