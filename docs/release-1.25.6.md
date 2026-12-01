**Languages / Языки:** English 🇬🇧 · Русский 🇷🇺 · 中文（简体） 🇨🇳 · 中文（繁體） 🇹🇼 · Español 🇪🇸 · Português (Brasil) 🇧🇷 · Deutsch 🇩🇪 · Français 🇫🇷

# OpenCode Android 1.25.6

## New

- **Update check on every launch.** The app asks GitHub for the latest release each time it starts (and when you come back to it), ignoring the old six-hour cache. If a new version exists, the **⟳** arrow next to the gear appears right away — no need to open the update sheet and press “Check again”.
- To stay polite with the API, the check runs at most once every 5 minutes; with the auto-check switch in Settings turned off nothing is requested at all.

## Notes

- The manual button “Check again” still works and always hits the network.
- Updates keep chats, settings and credentials. The APK is checked by SHA-256 and by the signing certificate before installation.

---

# OpenCode Android 1.25.6

## Новое

- **Проверка обновления при каждом запуске.** Приложение спрашивает у GitHub последний релиз при каждом старте (и при возврате в приложение), игнорируя старый шестичасовой кэш. Если вышла новая версия, стрелка **⟳** рядом с шестерёнкой появляется сразу — заходить в лист обновления и жать «Проверить снова» больше не нужно.
- Чтобы не долбить API, проверка идёт не чаще раза в 5 минут; при выключенном тумблере автопроверки запросов нет вообще.

## Заметки

- Кнопка «Проверить снова» по-прежнему работает и всегда ходит в сеть.
- Обновление сохраняет чаты, настройки и ключи. APK сверяется по SHA-256 и по сертификату подписи перед установкой.
