**Languages / Языки:** English 🇬🇧 · Русский 🇷🇺 · 中文（简体） 🇨🇳 · 中文（繁體） 🇹🇼 · Español 🇪🇸 · Português (Brasil) 🇧🇷 · Deutsch 🇩🇪 · Français 🇫🇷

# OpenCode Android 1.25.4

## New

- **Camera shortcut.** The file picker now has four chips: `Download`, `Camera`, `Pictures`, `Screenshots`. `Camera` opens the folder with everything shot on the phone camera (`DCIM/Camera`, with a fallback to `Pictures/Camera`, `DCIM/100ANDRO` and any `*camera*` folder), so photos are one tap away.
- **Pick many files at once.** A new `📎 несколько` chip in the picker turns on multi-select: tap a file or a photo tile to tick it, keep the selection while you walk through folders, then press **Attach (N)**. All files are attached to the message in one go.
- **Screenshots in the chat.** Images that the assistant mentions in its answer now show up in the message: a plain path (`/sdcard/Download/shot.png`), a markdown image with a normal path or a `file://` link. Tap a picture to open it full screen and zoom. If the file is not on the phone, the bubble shows the file name instead of a broken image.
- The device guide that ships with the app now tells the agent how to show a proof screenshot: take it with `screencap` (or `ocsh screencap` with full access) and put `![Screenshot](file:///sdcard/...)` into the answer.

## Notes

- Verified on a phone: the Camera chip opens 212 photos, 3 photos from Camera plus 1 file from Download attach at once, an image referenced by path appears in the bubble and opens in the full-screen viewer.
- The working folder is still chosen from the side menu. Folder attachment stays as the “Attach this folder” row inside the picker.
- Updates keep chats, settings and credentials. The APK is checked by SHA-256 and by the signing certificate before installation.

---

# OpenCode Android 1.25.4

## Новое

- **Ссылка «Camera».** В проводнике теперь четыре чипа: `Download`, `Camera`, `Pictures`, `Screenshots`. `Camera` открывает папку со всеми снимками камеры (`DCIM/Camera`, а если её нет — `Pictures/Camera`, `DCIM/100ANDRO` или любая папка `*camera*`), так что фото под рукой.
- **Выбор нескольких файлов сразу.** Чип `📎 несколько` включает режим выбора: тап по файлу или плитке ставит галочку, выбор сохраняется при переходе между папками, дальше кнопка **Прикрепить (N)** — все файлы уходят в сообщение одним действием.
- **Скриншоты в чате.** Картинки, на которые агент ссылается в ответе, теперь видны прямо в сообщении: обычный путь (`/sdcard/Download/shot.png`), markdown-картинка с локальным путём или ссылка `file://`. Тап открывает снимок на весь экран с зумом. Если файла на телефоне нет — вместо «битой» иконки показывается имя файла.
- В глобальный `AGENTS.md` устройства добавлена подсказка агенту: снимать экран через `screencap` (или `ocsh screencap` с полным доступом) и вставлять в ответ `![Скриншот](file:///sdcard/...)`.

## Заметки

- Проверено на телефоне: чип `Camera` открывает 212 фото, 3 фото из камеры + 1 файл из `Download` прикрепляются разом, картинка по пути появляется в сообщении и открывается в полноэкранном просмотре.
- Рабочая папка по-прежнему в боковом меню. Вложение папки осталось строкой «Прикрепить эту папку» в проводнике.
- Обновление сохраняет чаты, настройки и ключи. APK сверяется по SHA-256 и по сертификату подписи перед установкой.
