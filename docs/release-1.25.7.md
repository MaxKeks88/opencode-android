**Languages / Языки:** English 🇬🇧 · Русский 🇷🇺 · 中文（简体） 🇨🇳 · 中文（繁體） 🇹🇼 · Español 🇪🇸 · Português (Brasil) 🇧🇷 · Deutsch 🇩🇪 · Français 🇫🇷

# OpenCode Android 1.25.7

## Fixes

- **The splash screen could hang forever** (“Opening the chat…”) when the WebView got stuck — for example when its renderer was frozen while the app sat in the background. Now the page has a 15-second watchdog: it reloads itself up to two times, and if that does not help, it shows an honest error with the Settings button instead of an endless spinner.
- A crashed WebView renderer no longer leaves a blank app: it is caught, the screen is recreated once (with protection against a crash loop), and if it keeps crashing the error with Settings is shown.
- **The update button is always reachable.** The ⟳ arrow next to the gear is now always visible in the menu (dim when there is nothing new, glowing when a release is available), and the Settings sheet has a permanent “⟳ Update the app” row at the bottom. So the update sheet with “Check again” can always be opened, even when no update has been found yet.

## Notes

- Verified: the page loads, the arrow shows as active with an update available and opens the update sheet; the new Java code compiles and the public build is signed with the same key.
- Updates keep chats, settings and credentials. The APK is checked by SHA-256 and by the signing certificate before installation.

---

# OpenCode Android 1.25.7

## Исправления

- **Заставка могла висеть бесконечно** («Открываю чат…»), если WebView подвисал — например, когда его процесс замораживали, пока приложение было в фоне. Теперь у страницы есть сторож на 15 секунд: она перезагружается до двух раз, а если это не помогло — показывает честную ошибку и кнопку «Настройки» вместо бесконечного ожидания.
- Упавший процесс WebView больше не оставляет пустое приложение: падение перехватывается, экран один раз пересоздаётся (с защитой от цикла падений), а если падает снова — показывается ошибка с кнопкой «Настройки».
- **Кнопка обновления теперь всегда доступна.** Стрелка ⟳ рядом с шестерёнкой видна в меню всегда (тусклая, когда нового нет, и светится, когда релиз есть), а в листе настроек внизу появился постоянный пункт «⟳ Обновление приложения». То есть лист с «Проверить снова» можно открыть когда угодно, даже пока обновление ещё не найдено.

## Заметки

- Проверено: страница открывается, стрелка при наличии обновления становится активной и открывает лист обновления; новый Java-код собирается, публичная сборка подписана тем же ключом.
- Обновление сохраняет чаты, настройки и ключи. APK сверяется по SHA-256 и по сертификату подписи перед установкой.
