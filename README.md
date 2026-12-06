# print-tgbot

Telegram-Бот отправки заданий на печать бесплатного принтера профкома студентов физического факультета МГУ


* [Продовый tg-бот](https://t.me/profcomff_print_bot)
* [Тестовый tg-бот](https://t.me/profcomff_print_test_bot)


Другое:
* [Печать через сайт](https://www.profcomff.com/work/obshkom/print)
* [ВК-бот](https://vk.me/profcomff_print_bot)

## Доступ к API печати

Задайте секрет окружения `PRINT_API_TOKEN` с полным значением заголовка `Authorization` отдельного сервисного аккаунта этого бота. Сессии нужен scope `print.bot.submit`. В GitHub Actions секрет читается в окружениях Testing и Production. `PRINT_URL` указывает на доверенный HTTPS-адрес print-api, а `PRINT_URL_QR` — на страницу сканера с окончанием `/qr#`.
