# Уведомители (Notifiers)

Библиотека `tg-simple-api` содержит встроенные уведомители, которые автоматически реагируют на действия пользователя и отправляют сообщения в Telegram. Каждый из них реализует отдельный интерфейс, и их можно переопределить, создав свой бин.

> 💡 Все уведомители используют `@Autowired(required = false)`, поэтому замена дефолтной реализации не вызывает конфликтов.

---

## Уведомление об отказе в доступе

**Интерфейс:** `AccessDeniedNotifier`

```
❌ You do not have permission to use this command.
Your current roles: <ROLE_1, ROLE_2>
```

---

## Уведомление об инициализации модели

**Интерфейс:** `InitModelMessageNotifier`

```
🤖 Initializing the language model... Please wait a moment
```

---

## Уведомление об обработке запроса

**Интерфейс:** `ProcessingMessageNotifier`

```
⏳ Please wait... Your request is being processed.
```

---

## Ошибка при выборе модели

**Интерфейс:** `ExceptionFoundRelevantModelNotifier`

```
⚠️ An error occurred while trying to find a relevant model. Please try again later.
```

---

## Неожиданное действие пользователя

**Интерфейс:** `UnexpectedActionNotifier`

```
⚠️ I wasn't expecting that action.
Your current state: <STATE_1, STATE_2>
```

---

## Несовпадение с regex в голосовом сообщении

**Интерфейс:** `VoiceRegexFailedNotify`

```
⚠️ Sorry, I couldn't recognize your voice message as a valid command.

🔊 Your input: "<user's voice text>"
🧪 Expected to match: `<regex>`
```

---

## Универсальный отправщик сообщений

**Интерфейс:** `Notifier`

```java
void sendMessage(Long chatId, String text);
```