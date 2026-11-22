# Telegram, Claude-помощник и Pro / Telegram, Claude assistant & Pro

**🇷🇺 [Русский](#ru)** · **🇬🇧 [English](#en)**

<a name="ru"></a>
## 🇷🇺 Русский

### Telegram
Панель присылает в ваш Telegram уведомления (аренда началась/закончилась, сервер упал, перегрев) и коды входа и подтверждения опасных действий.
Подключение: «Настройки → Аккаунты и ключи → Telegram» (токен от @BotFather, Chat ID от @userinfobot), затем «Отправить тест».

### Claude-помощник в Telegram 🅿️
Пишите боту обычным языком — помощник ответит по данным панели: серверы, аренды (в том числе факт за последний час), арбитраж, деньги (своё железо, арбитраж и баланс Clore — раздельно), события.
- **Действия — только с вашего согласия.** Если помощник считает, что аренду стоит отменить или сменить режим арбитража, он присылает предложение с кнопками «✅ Выполнить / ❌ Отклонить». Без вашей кнопки ничего не меняется.
- **Команды:** `/new` — начать новый диалог, `/usage` — расход токенов.
- **Утренний бриф** — сводка за сутки в заданный час.

**Включение:** «Настройки → Аккаунты и ключи → Claude-помощник»:
1. «Способ доступа»: `api` — ключ API Anthropic (оплата по токенам, console.anthropic.com → API Keys) или `claude_code` — ваша подписка Claude.
2. Для `claude_code`: нажмите «Установить Claude Code» (поставится сам), затем на любом ПК с Claude Code выполните `claude setup-token` и вставьте токен в поле «Токен подписки Claude Code».
3. «Включить помощника» = 1, по желанию — «Час утреннего брифа».

Состояние и расход видны там же. У Telegram-бота может быть только один читатель: если панель пишет «бота читает другая программа (409)», выключите другую программу с тем же токеном.

### Pro и оплата
Pro-функции: арбитраж, обучение на результатах, Claude-помощник в Telegram, авто-режим автоцены, мультивалютный майнинг, рыночная аналитика.

**Покупка прямо в панели (PayPal):** «Настройки → Аккаунты и ключи → Лицензия → Купить Pro».
- **$49 — навсегда** (разовый платёж) или **$5 в месяц** (подписка).
- Можно банковской картой без аккаунта PayPal.
- После оплаты Pro включается сам, ключ вводить не нужно. Подписка продлевается, пока активна в PayPal; отменить — в кабинете PayPal, тогда панель вернётся на Free (данные и настройки сохраняются). При возврате платежа Pro отключается.

**Через GitHub Sponsors:** спонсорство **[github.com/sponsors/dotradepro](https://github.com/sponsors/dotradepro)** от **$5 в месяц** или от **$49 разово** тоже даёт Pro — в карточке «Лицензия» нажмите «Войти через GitHub». Меньшие суммы — поддержка всех проектов автора без Pro.

Запасной способ — вставить ключ лицензии вручную в той же карточке.

### Стоп-кран
В панели есть мгновенный стоп автономии: панель перестаёт тратить деньги. Включайте перед экспериментами.

---

<a name="en"></a>
## 🇬🇧 English

### Telegram
The panel sends notifications to your Telegram (rental started/ended, server down, overheating) plus sign-in codes and confirmation codes for dangerous actions.
Setup: *Settings → Accounts & keys → Telegram* (token from @BotFather, Chat ID from @userinfobot), then “Send test”.

### Claude assistant in Telegram 🅿️
Message the bot in plain language — the assistant answers from the panel's data: servers, rentals (including the last hour's actuals), arbitrage, money (own hardware, arbitrage and the Clore balance — separately), events.
- **Actions only with your consent.** If the assistant thinks a rental should be cancelled or the arbitrage mode changed, it sends a proposal with “✅ Run / ❌ Decline” buttons. Nothing changes without your press.
- **Commands:** `/new` — start a new conversation, `/usage` — token usage.
- **Morning brief** — a daily summary at the hour you choose.

**Enable:** *Settings → Accounts & keys → Claude assistant*:
1. “Access method”: `api` — an Anthropic API key (pay per token, console.anthropic.com → API Keys) or `claude_code` — your Claude subscription.
2. For `claude_code`: click “Install Claude Code” (installs itself), then on any PC with Claude Code run `claude setup-token` and paste the token into “Claude Code subscription token”.
3. “Enable assistant” = 1, optionally the “Morning brief hour”.

Status and usage are shown there too. A Telegram bot can have only one reader: if the panel says “another program is reading the bot (409)”, turn off the other program using the same token.

### Pro and payment
Pro features: arbitrage, learning from results, the Claude assistant in Telegram, automatic pricing, multi-coin mining, market analytics.

**Buy right in the panel (PayPal):** *Settings → Accounts & keys → License → Buy Pro*.
- **$49 — lifetime** (one-time) or **$5 a month** (subscription).
- A bank card works without a PayPal account.
- Pro turns on by itself after payment — no key to enter. The subscription renews while active in PayPal; cancel it in your PayPal account and the panel returns to Free (data and settings are kept). A refunded payment disables Pro.

**Via GitHub Sponsors:** sponsoring **[github.com/sponsors/dotradepro](https://github.com/sponsors/dotradepro)** at **$5+/month** or **$49+ one-time** also unlocks Pro — click “Sign in with GitHub” in the License card. Smaller amounts support all of the author's projects, without Pro.

A fallback is to paste a license key manually in the same card.

### Kill-switch
The panel has an instant autonomy stop: the panel stops spending money. Turn it on before experiments.
