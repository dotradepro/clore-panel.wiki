# Telegram, Claude-помощник и Pro / Telegram, Claude assistant & Pro

**🇷🇺 [Русский](#ru)** · **🇬🇧 [English](#en)**

<a name="ru"></a>
## 🇷🇺 Русский

### Telegram
Панель присылает в ваш Telegram уведомления (аренда началась/закончилась, сервер упал, перегрев) и коды входа и подтверждения опасных действий.
Подключение: «Настройки → Аккаунты и ключи → Telegram» (токен от @BotFather, Chat ID от @userinfobot), затем «Отправить тест».

### Claude-помощник в Telegram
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
Pro-функции (арбитраж, обучение, авто-автоцена, мультивалютный майнинг, аналитика) оформляются через **[GitHub Sponsors](https://github.com/sponsors/dotradepro)**.

1. Оформите подписку (или разовую покупку) у @dotradepro на GitHub Sponsors.
2. В панели: **Настройки → Аккаунты и ключи → Лицензия → «Войти через GitHub»**.
3. Pro включится автоматически, пока активна подписка. Отписались — панель вернётся на Free (данные и настройки сохраняются).

Запасной способ — вставить ключ лицензии вручную в той же карточке.

### Стоп-кран
В панели есть мгновенный стоп автономии: панель перестаёт тратить деньги. Включайте перед экспериментами.

---

<a name="en"></a>
## 🇬🇧 English

### Telegram
The panel sends notifications to your Telegram (rental started/ended, server down, overheating) plus sign-in codes and confirmation codes for dangerous actions.
Setup: *Settings → Accounts & keys → Telegram* (token from @BotFather, Chat ID from @userinfobot), then “Send test”.

### Claude assistant in Telegram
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
Pro features (arbitrage, learning, automatic pricing, multi-coin mining, analytics) are handled via **[GitHub Sponsors](https://github.com/sponsors/dotradepro)**.

1. Sponsor @dotradepro on GitHub Sponsors (subscription or one-time).
2. In the panel: **Settings → Accounts & keys → License → “Sign in with GitHub”**.
3. Pro unlocks automatically while the sponsorship is active. Cancel → back to Free (data and settings are kept).

A fallback is to paste a license key manually in the same card.

### Kill-switch
The panel has an instant autonomy stop: the panel stops spending money. Turn it on before experiments.
