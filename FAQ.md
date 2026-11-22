# FAQ

**🇷🇺 [Русский](#ru)** · **🇬🇧 [English](#en)**

<a name="ru"></a>
## 🇷🇺 Русский

**Бот ничего не арендует — почему?**
Чаще всего прибыльных вариантов сейчас нет (майнить дешевле аренды), либо упёрлись в `daily_budget_usd` / `max_orders`, либо спот занят бот-снайперами. Это нормально — деньги не тратятся зря.

**Доход в панели не совпадает с кабинетом Kryptex.**
Для аккаунтов `krx…` Kryptex не отдаёт баланс по публичному API, поэтому по умолчанию доход считается по хешрейту (оценка). Чтобы видеть **реальный баланс** и менять настройки майнера из панели — нажмите «Войти в Kryptex» на вкладке Майнинг (в приложении): вы логинитесь на kryptex.com сами, панель заберёт cookie сессии из своего окна (пароль она не видит, cookie хранится локально и уходит только на kryptex.com). Сессия со временем протухает — тогда войдите заново.

**Мой майнинг на своём сервере режется по частоте.**
Охлаждение (node_cooling) больше не лимитирует владельца — свой майнинг идёт на полном клоке (в пределах железа). Режется только майнинг **арендатора** (анти-майнер).

**Как не потратить лишнего?**
Задайте `daily_budget_usd`, `max_orders`, общий потолок в «Оповещениях», и пользуйтесь стоп-краном. Начинайте с малого.

**Безопасно ли вводить ключи?**
Секреты хранятся только локально, в зашифрованном виде (ключ шифрования — отдельный файл `secrets.key`, в бэкапы не входит), и наружу не отправляются. Панель открыта в сеть только с паролем; опасные действия из браузера подтверждаются кодом из Telegram. Код агента на серверах обновляется только с подписью владельца, а команды и настройки агентам подписаны ключом вашей панели — подменить их по сети нельзя.

**Как обновиться?** Панель сама замечает новую версию на GitHub и показывает плашку «Доступно обновление»: на **Windows** кнопка «Обновить» скачивает и ставит новую версию в один клик; на **Linux** в приложении открывается терминал с командой установки (введёте пароль root), в веб-версии — показывается команда. Удалить на Linux — `... | sudo bash -s uninstall`, на Windows — «Параметры → Приложения».

**Есть ли версия для Windows?** Да — установщик `ClorePanelSetup-<версия>.exe` в [релизах](https://github.com/dotradepro/clore-panel/releases/latest), со своим окном и значком в трее. Сдавать сам Windows-ПК в аренду на Clore нельзя (хосты Clore — только Linux), остальное работает. Подробно — **[Windows](Windows)**.

**Можно ли держать две панели — на сервере и на ноутбуке?** Да, но с одним ключом Clore обе будут действовать (аренды, ставки, цены). Вторую делайте «для просмотра»: арбитраж — режим «советовать», автоцена — выключена.

---

<a name="en"></a>
## 🇬🇧 English

**The bot isn't renting anything — why?**
Usually there are no profitable options right now (mining is cheaper than renting), or you've hit `daily_budget_usd` / `max_orders`, or the spot market is taken by sniper bots. This is normal — no money is wasted.

**Panel income doesn't match my Kryptex dashboard.**
For `krx…` accounts Kryptex doesn't expose the balance via the public API, so by default income is estimated from hashrate. To see the **real balance** and edit miner settings from the panel, click "Sign in to Kryptex" on the Mining tab (in the app): you log into kryptex.com yourself, and the panel grabs the session cookie from its own window (it never sees your password; the cookie stays local and only goes to kryptex.com). The session expires over time — just sign in again.

**My own-server mining is clock-limited.**
Cooling (node_cooling) no longer limits the owner — your own mining runs at full clock (within hardware limits). Only a **renter's** mining is throttled (anti-miner).

**How do I avoid overspending?**
Set `daily_budget_usd`, `max_orders`, a global cap under *Alerts*, and use the kill-switch. Start small.

**Is entering keys safe?**
Secrets are stored locally only, encrypted (the encryption key is a separate `secrets.key`, not included in backups), and never sent out. The panel is exposed to the network only with a password; dangerous actions from the browser are confirmed with a Telegram code. Agent code updates only with the owner's signature, and commands/settings sent to agents are signed by your panel's key — they can't be forged over the network.

**How to update?** The panel notices a new version on GitHub and shows an "Update available" banner: on **Windows** the “Update” button downloads and installs it in one click; on **Linux** the app opens a terminal with the install command (you enter the root password), the web version shows the command. Uninstall on Linux — `... | sudo bash -s uninstall`, on Windows — *Settings → Apps*.

**Is there a Windows version?** Yes — the `ClorePanelSetup-<version>.exe` installer in [releases](https://github.com/dotradepro/clore-panel/releases/latest), with its own window and tray icon. The Windows PC itself can't be rented out on Clore (Clore hosts are Linux-only); everything else works. See **[Windows](Windows)**.

**Can I run two panels — on a server and on a laptop?** Yes, but with the same Clore key both will act (rentals, bids, prices). Make the second one view-only: arbitrage in “advise” mode, auto-pricing off.
