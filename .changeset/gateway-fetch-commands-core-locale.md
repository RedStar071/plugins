---
"@wolfstar/plugin-gateway": patch
---

`ApplicationCommandManager#fetch` asks `@discordjs/core` for a localized list of commands through its `locale` option (new in `@discordjs/core` 2.7) instead of sending the `X-Discord-Locale` header through `rest.get` itself.
