# Installation

## Requirements

- Paper, Purpur, or Folia
- Minecraft 1.16.5–26.2
- Java 21+ for runtime
- An economy provider for money-based shops

For source builds targeting the current 26.2 API, use Java 25+ and Maven.

## Install

1. Download the latest DynamicShop3 `.jar` from the repository releases.
2. Put the jar in the server's `plugins` directory.
3. Install Vault and a Vault-compatible economy provider if you want money shops.
4. Install optional integrations such as PlayerPoints, Jobs Reborn, or MultiCurrency as required.
5. Start the server.
6. Review `plugins/DynamicShop/config.yml` and restart or reload after changes.

## First shop

Use:

```text
/ds create SampleShop
/ds shop SampleShop
```

Then add an item from the shop editor or with `/ds shop SampleShop add ...`.

## Existing DynamicShop servers

Back up the entire `plugins/DynamicShop/` directory before upgrading. Keep your existing shop files and configuration until the new version has been verified in a test server.

## Folia

The plugin declares Folia support. Use a current supported Folia-family build and test your complete integration stack, especially economy plugins, before production deployment.
