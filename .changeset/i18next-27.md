---
"@wolfstar/plugin-i18next": minor
---

Update `i18next` to v27. The handler already sets `fallbackLng`, turns `escapeValue` off and registers its backend on the default instance, so its own code needs no change, but the defaults of i18next 27 apply to every application that does not override them through the `i18next` option: an empty translation falls back to the fallback language, the default or the key (`returnEmptyString: false`), a language code without a region such as `EN` is lower-cased to `en`, and `t()` types require the interpolation options of a string with `{{variables}}` (`strictInterpolationChecks`). Set `returnEmptyString: true` or `cleanCode: false` in the `i18next` option, or `strictInterpolationChecks: false` in `CustomTypeOptions`, to keep the old behavior. See the [i18next migration guide](https://www.i18next.com/misc/migration-guide#v26.x.x-to-v27.0.0).
