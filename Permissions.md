# Permissions

## Built-in permissions

| Permission | Default | Purpose |
|---|---:|---|
| `dshop.use` | true | Use `/ds` |
| `dshop.sell` | true | Use `/sell` |
| `dshop.use.qsell` | true | Use `/ds qsell` |

## Shop-specific permissions

A shop can be configured to require a permission. Use the shop editor's permission setting or:

```text
/ds shop <shop> permission true
/ds shop <shop> permission false
/ds shop <shop> permission custom
```

When custom permission mode is used, configure the shop's required permission in its shop data.

## Administrative access

Shop administration is controlled by the plugin's command implementation and the server's permission system. Give players only the permissions needed for their role.

## Recommended setup

For a normal player role, keep `dshop.use`, `dshop.sell`, and optionally `dshop.use.qsell` enabled.

For shop managers, grant the administrative permissions required by your server's command/permission setup rather than giving broad operator access.

After changing permissions, test both GUI access and command access with a non-operator account.
