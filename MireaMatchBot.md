# Документация разработчика для проекта на основе Telegram API

## Описание

Этот проект предназначен для работы с ботом Telegram, используя библиотеку `puregram`. Основные функции включают регистрацию пользователей, настройку режима парсинга сообщений и установку слушателей.

## Структура проекта

- **listeners.ts**: файл, содержащий функции для установки слушателей событий Telegram.
- **env.ts**: файл, содержащий переменные окружения.
- **logger.ts**: файл, содержащий утилиты для логирования.
- **setHints.ts**: файл, содержащий функцию для установки подсказок.
- **database.ts**: файл, содержащий настройки и модели базы данных.

## Основной файл

### Импортируемые модули

```javascript
import { setListeners } from "./listeners";
import { Telegram } from "puregram";
import env from "../env";
import LoggerManager, { logToTg } from "@/logger";
import { setHints } from "@/utils/setHints";
import db from "@/database";
import { Sequelize } from "sequelize";
```

### Функция `regUsers`

Функция `regUsers` регистрирует новых пользователей или обновляет данные существующих.

```javascript
const regUsers = (telegram: Telegram) => {
  telegram.updates.use(async (context, next) => {
    if (context.is("message") || context.is("callback_query")) {
      if (context.from?.id) {
        const [user, isNew] = await db.user.upsert({
          id: context.from.id,
          lastActivity: Sequelize.literal("CURRENT_TIMESTAMP"),
        });
        console.log(isNew);
        if (isNew) {
          logToTg(`New user ${context.from.username || context.from.id}`);
        }
        console.log(user?.dataValues);
      }
      next();
    }
  });
};
```

### Функция `setMessageParseMode`

Функция `setMessageParseMode` устанавливает режим парсинга сообщений в HTML для всех сообщений, отправляемых ботом.

```javascript
const setMessageParseMode = (telegram: Telegram) => {
  telegram.onBeforeRequest((context) => {
    if (context.path === "sendMessage") {
      context.params.parse_mode = "html";
    }
    return context;
  });
};
```

### Основная асинхронная функция

Эта функция выполняет настройку и запуск бота Telegram.

```javascript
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

### `regUsers(telegram: Telegram)`

- Регистрирует новых пользователей или обновляет данные существующих пользователей.
- Логирует новых пользователей в канал Telegram.

### `setMessageParseMode(telegram: Telegram)`

- Устанавливает режим парсинга сообщений в HTML для всех отправляемых сообщений.

### Основная функция

- Создает экземпляр Telegram бота.
- Останавливает текущую поллинг-сессию.
- Удаляет все ожидающие обновления.
- Запускает новую поллинг-сессию.
- Устанавливает регистрацию пользователей и режим парсинга сообщений.
- Устанавливает подсказки и слушатели событий.

## Установка и запуск

1. Установите все зависимости:

```bash
npm install
```

2. Создайте файл `.env` и добавьте туда ваш токен бота:

```env
BOT_TOKEN=your-telegram-bot-token
```

3. Запустите проект:

```bash
npm start
```

## Заключение

Этот проект предоставляет основную структуру для создания бота Telegram с использованием `puregram`. Настройте свои слушатели и дополнительные функции в файлах `listeners.ts`, `setHints.ts` и других, чтобы добавить необходимую функциональность вашему боту.