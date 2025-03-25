
1. Как создать бота в Telegram
Для работы StarBank Telegram Bot сначала нужно создать бота в Telegram.

📌 Шаги:
Откройте Telegram и найдите бота [BotFather](https://t.me/BotFather)
Отправьте команду /newbot.
Введите имя бота (отображаемое название).
Введите юзернейм бота (должен заканчиваться на bot, например StarBankBot).
BotFather сгенерирует токен (например, 123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11).
Сохраните токен – он понадобится для настройки сервиса.
2. Настройка бота в проекте StarBank
После создания бота нужно подключить его к системе StarBank.

📌 Указание параметров бота
Параметры можно задать в VM options, переменных окружения или в application.properties.

🔹 Через VM options:
-Dtelegram-botname=StarBankBot 
-Dtelegram-token=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11 
-Dtelegram-default-command=help
🔹 Через переменные окружения:
export TELEGRAM_BOTNAME=StarBankBot
export TELEGRAM_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
export TELEGRAM_DEFAULT_COMMAND=help
🔹 В application.properties:
telegram.bot.username=StarBankBot
telegram.bot.token=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
telegram.bot.default-command=help
Запуск бота
После настройки запустите приложение:

mvn spring-boot:run
5. Проверка работы бота
Откройте Telegram и найдите своего бота по юзернейму.
Отправьте команду /start – бот должен ответить приветственным сообщением.
Попробуйте /help, чтобы проверить описание команд.
Введите /recommend Имя Фамилия – бот должен отправить список рекомендаций.
📌 Итог
Создайте бота в Telegram через BotFather.
Настройте параметры в VM options, переменных окружения или application.properties.
Запустите сервис, и бот начнёт работать автоматически.
Проверьте работу команд через Telegram.
















































