**Languages / Языки:** English 🇬🇧 · Русский 🇷🇺 · 中文（简体） 🇨🇳 · 中文（繁體） 🇹🇼 · Español 🇪🇸 · Português (Brasil) 🇧🇷 · Deutsch 🇩🇪 · Français 🇫🇷

# OpenCode Android 1.25.5

## Fixes

- The chat header and the chat list show only the **name of the working folder** now, not the whole path: `/storage/emulated/0/OpenCode/Телефон` becomes `Телефон`. The storage root shows as “Storage”.
- The full path is not lost: in the chat list it is kept in the element `title`, and the folder picker still shows full paths while you choose a directory.

## Notes

- Verified: path→name conversion for Android and Windows paths, trailing slashes, empty values and the storage root; the page scripts parse cleanly.
- Updates keep chats, settings and credentials. The APK is checked by SHA-256 and by the signing certificate before installation.

---

# OpenCode Android 1.25.5

## Исправления

- В шапке чата и в списке чатов теперь видно только **имя рабочей папки**, а не весь путь: `/storage/emulated/0/OpenCode/Телефон` → `Телефон`. Для корня памяти показывается «Память».
- Полный путь никуда не пропал: в списке чатов он остаётся в атрибуте `title`, а проводник выбора папки по-прежнему показывает полные пути.

## Заметки

- Проверено: преобразование путей Android и Windows, пути со слешем на конце, пустые значения и корень памяти; скрипты страницы проходят проверку синтаксиса.
- Обновление сохраняет чаты, настройки и ключи. APK сверяется по SHA-256 и по сертификату подписи перед установкой.
