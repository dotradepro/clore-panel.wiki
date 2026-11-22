# Windows

**🇷🇺 [Русский](#ru)** · **🇬🇧 [English](#en)**

<a name="ru"></a>
## 🇷🇺 Русский

Clore Panel работает на Windows 10 и 11 как обычное приложение — со своим окном и значком в трее.

### Установка
1. Скачайте `ClorePanelSetup-<версия>.exe` из [последнего релиза](https://github.com/dotradepro/clore-panel/releases/latest).
2. Запустите. Права администратора не нужны, Python ставить не нужно — он внутри (официальный, подписан Python Software Foundation).
3. Установщик пока без цифровой подписи: если Windows покажет «Система Windows защитила ваш компьютер», нажмите «Подробнее» → «Выполнить в любом случае».
4. В мастере можно выбрать ярлык на рабочем столе и запуск при входе в Windows.

Есть и вариант без установщика — архив `clore-panel_<версия>_windows.zip`: распаковать и запустить `install.cmd`.

### Окно и трей
- **Окно** — сама панель; размер запоминается. Крестик не закрывает приложение, а прячет его в трей.
- **Значок в трее** меняет цвет: зелёный — всё в порядке, жёлтый — требует внимания, красный — сервер офлайн. Двойной щелчок открывает окно.
- **Меню значка** (правая кнопка): состояние, «Сдано», «Доход сегодня», «Обновить данные Clore», «Открыть в браузере», «Закрыть окно и значок» (панель продолжает работать в фоне) и «Остановить панель и выйти».
- **Уведомления Windows** о важных событиях (аренды, офлайн, ошибки); щелчок по уведомлению открывает панель.
- **Вход в Kryptex** открывается отдельным окном с кнопкой «Сохранить вход».

Окно работает на движке WebView2 (Edge), встроенном в Windows 10/11. Если его нет, панель откроется в браузере.

### Обновление и удаление
- Когда выходит новая версия, панель показывает плашку «Доступно обновление». Кнопка «Обновить» сама скачивает установщик с GitHub и ставит его поверх — настройки и данные сохраняются. Вручную — скачать новый установщик и запустить.
- Удаление — «Параметры → Приложения → Clore Panel». Ключи и база при этом остаются (на случай переустановки).

### Где что лежит
| Что | Где |
|---|---|
| Программа | `%LOCALAPPDATA%\Programs\Clore Panel` |
| Настройки, база, бэкапы | `%LOCALAPPDATA%\ClorePanel\data` |
| Журнал панели | `%LOCALAPPDATA%\ClorePanel\data\panel.log` |

Ключи в настройках зашифрованы; ключ шифрования — файл `secrets.key` в той же папке. При переносе на другой компьютер копируйте папку `data` целиком.

### Что на Windows нельзя
Сдавать сам Windows-компьютер в аренду на Clore нельзя — хосты Clore работают только на Linux. Всё остальное доступно: ваши серверы Clore, арбитраж, автоцена, Claude-помощник, свои видеокарты (через `nvidia-smi`).

> Две панели с одним ключом Clore (например, на сервере и на ноутбуке) будут действовать обе. Если нужна вторая панель «посмотреть», поставьте на ней арбитраж в режим «советовать» и не включайте автоцену.

---

<a name="en"></a>
## 🇬🇧 English

Clore Panel runs on Windows 10 and 11 as a regular app — with its own window and tray icon.

### Install
1. Download `ClorePanelSetup-<version>.exe` from the [latest release](https://github.com/dotradepro/clore-panel/releases/latest).
2. Run it. No admin rights and no Python needed — it's bundled (official, signed by the Python Software Foundation).
3. The installer isn't code-signed yet: if Windows shows “Windows protected your PC”, click “More info” → “Run anyway”.
4. The wizard lets you add a desktop shortcut and start at Windows sign-in.

There's also a no-installer option — `clore-panel_<version>_windows.zip`: unpack and run `install.cmd`.

### Window and tray
- **Window** — the panel itself; its size is remembered. The close button hides it to the tray instead of quitting.
- **Tray icon** changes colour: green — all fine, yellow — needs attention, red — a server is offline. Double-click opens the window.
- **Tray menu** (right-click): status, rented servers, today's income, “Refresh Clore data”, “Open in browser”, “Close window and icon” (the panel keeps running in the background) and “Stop panel and quit”.
- **Windows notifications** about important events (rentals, offline, errors); clicking one opens the panel.
- **Kryptex sign-in** opens in a separate window with a “Save sign-in” button.

The window uses the WebView2 (Edge) engine built into Windows 10/11. Without it, the panel opens in your browser.

### Update and uninstall
- When a new version is out, the panel shows an “Update available” banner. The “Update” button downloads the installer from GitHub and installs it over the current one — settings and data are kept. Manually — download the new installer and run it.
- Uninstall via *Settings → Apps → Clore Panel*. Keys and the database are kept (in case you reinstall).

### Where things are
| What | Where |
|---|---|
| Program | `%LOCALAPPDATA%\Programs\Clore Panel` |
| Settings, database, backups | `%LOCALAPPDATA%\ClorePanel\data` |
| Panel log | `%LOCALAPPDATA%\ClorePanel\data\panel.log` |

Keys are stored encrypted; the encryption key is `secrets.key` in the same folder. To move to another PC, copy the whole `data` folder.

### What Windows can't do
The Windows PC itself can't be rented out on Clore — Clore hosts run on Linux only. Everything else works: your Clore servers, arbitrage, auto-pricing, the Claude assistant, your own GPUs (via `nvidia-smi`).

> Two panels with the same Clore key (e.g. on a server and a laptop) will both act. For a second “view-only” panel, set arbitrage to “advise” there and keep auto-pricing off.
