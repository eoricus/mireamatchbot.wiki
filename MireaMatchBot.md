# Документация разработчика для проекта на основе Telegram API

## Описание

Этот проект предназначен для работы с ботом Telegram, используя библиотеку `puregram`. Основные функции включают регистрацию пользователей, настройку режима парсинга сообщений и установку слушателей.

## Структура проекта

- **bot**: Модуль для взаимодействия с телеграммом
- **database**: Модуль для взаимодействия с базой данных
- **logger**: Модуль для журналирования программы в телеграмм администраторам
- **types**: Типы, используемые в остальном коде
- **utils**: Вспомогательные функции для основных модулей
- **env.ts**: Инициализация переменных окружения
- **index.ts**: Главный файл программы, импортирует все остальные модули

## Основной файл

### Инициализация бота

Эта функция выполняет настройку и запуск бота Telegram.

```typescript
export default async () => {
  const telegram: Telegram = Telegram.fromToken(env.bot.token);
  const progress = LoggerManager.createProgressBar("launch", 4);

  try {
    telegram.updates.stopPolling();
    const droppedUpdates = await telegram.updates.dropPendingUpdates();
    progress(`Total ${droppedUpdates} pending updates was dropped`);

    await telegram.updates.startPolling();
    progress(`Started`);

    regUsers(telegram);
    setMessageParseMode(telegram);

    (await setHints(telegram)) == true
      ? progress("Set hints")
      : progress.error("Hints are not set");

    await setListeners(telegram);
    progress(`Set listeners`);
  } catch (error) {
    progress.error(error);
  }
};
```

## Описание функций

- Создает экземпляр Telegram бота.
- Останавливает текущую поллинг-сессию.
- Удаляет все ожидающие обновления.
- Запускает новую поллинг-сессию.
- Устанавливает регистрацию пользователей и режим парсинга сообщений.
- Устанавливает подсказки и слушатели событий.

## Установка и запуск

1. Установите все зависимости:

```bash
git clone https://github.com/eoricus/mireamatchbot.git
```

2. Создайте файл `.env` и добавьте туда ваш токен бота:

```env
{
  "bot": {
    "token": "1234567890:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "messageMode": "edit",
    "hints": [
      {
        "command": "/start",
        "description": "Начать"
      }
    ]
  },
  "logger": {
    "token": "1234567890:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "adminId": "1234567890"
  }
}```

3. Запустите проект:

```bash
yarn start
```

Или

```bash
npm start
```