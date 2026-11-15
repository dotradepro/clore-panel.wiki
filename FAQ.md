# FAQ

**🇷🇺 [Русский](#ru)** · **🇬🇧 [English](#en)**

<a name="ru"></a>
## 🇷🇺 Русский

**Бот ничего не арендует — почему?**
Чаще всего прибыльных вариантов сейчас нет (майнить дешевле аренды), либо упёрлись в `daily_budget_usd` / `max_orders`, либо спот занят бот-снайперами. Это нормально — деньги не тратятся зря.

**Доход в панели не совпадает с кабинетом Kryptex.**
Для аккаунтов `krx…` Kryptex не отдаёт баланс по API, поэтому доход считается по хешрейту (оценка). Реальные выплаты — в кабинете kryptex.com.

**Мой майнинг на своём сервере режется по частоте.**
Охлаждение (node_cooling) больше не лимитирует владельца — свой майнинг идёт на полном клоке (в пределах железа). Режется только майнинг **арендатора** (анти-майнер).

**Как не потратить лишнего?**
Задайте `daily_budget_usd`, `max_orders`, общий потолок в «Оповещениях», и пользуйтесь стоп-краном. Начинайте с малого.

**Безопасно ли вводить ключи?**
Секреты хранятся только локально в `~/clore/.env` (права 600) и наружу не отправляются. Панель открыта в сеть только с паролем. Код агента на серверах обновляется только с валидной подписью владельца (RSA, fail-closed) — подменить обновление по сети нельзя.

**Как обновиться?** Панель сама замечает новую версию на GitHub и показывает вверху плашку «Доступно обновление» с кнопкой: в приложении она открывает терминал с командой установки (введёте пароль root), в веб-версии — показывает команду для копипаста. Либо вручную — той же командой установки. Как удалить? `... | sudo bash -s uninstall`.

---

<a name="en"></a>
## 🇬🇧 English

**The bot isn't renting anything — why?**
Usually there are no profitable options right now (mining is cheaper than renting), or you've hit `daily_budget_usd` / `max_orders`, or the spot market is taken by sniper bots. This is normal — no money is wasted.

**Panel income doesn't match my Kryptex dashboard.**
For `krx…` accounts Kryptex doesn't expose the balance via API, so income is estimated from hashrate. Real payouts are on kryptex.com.

**My own-server mining is clock-limited.**
Cooling (node_cooling) no longer limits the owner — your own mining runs at full clock (within hardware limits). Only a **renter's** mining is throttled (anti-miner).

**How do I avoid overspending?**
Set `daily_budget_usd`, `max_orders`, a global cap under *Alerts*, and use the kill-switch. Start small.

**Is entering keys safe?**
Secrets are stored only locally in `~/clore/.env` (mode 600) and never sent out. The panel is exposed to the network only with a password. The agent code on your servers updates only with a valid owner signature (RSA, fail-closed) — a man-in-the-middle can't swap in a tampered update.

**How to update?** The panel notices a new version on GitHub and shows an "Update available" banner at the top with a button: in the app it opens a terminal with the install command (you enter the root password), on the web it shows the command to copy. Or manually — the same install command. How to remove? `... | sudo bash -s uninstall`.
