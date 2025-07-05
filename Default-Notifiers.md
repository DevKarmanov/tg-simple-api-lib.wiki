В библиотеке предусмотрен набор стандартных уведомителей (`Notifier`), которые автоматически отправляют сообщения пользователю в различных ситуациях. Все они реализуют отдельные интерфейсы и по умолчанию используют бин `Notifier`, через который происходит отправка сообщений.

Каждый уведомитель можно переопределить, создав собственный бин соответствующего интерфейса.

---

### 🔐 `DefaultAccessDeniedNotifier`

**Назначение:** уведомляет пользователя об отсутствии прав на выполнение команды.
**Формат сообщения:**

```
❌ You do not have permission to use this command.
Your current roles: <ROLE_1, ROLE_2>
```

**Интерфейс:** `AccessDeniedNotifier`

---

### 🤖 `DefaultInitModelMessageNotifier`

**Назначение:** сообщение об инициализации языковой модели.
**Формат сообщения:**

```
🤖 Initializing the language model... Please wait a moment
```

**Интерфейс:** `InitModelMessageNotifier`

---

### ⏳ `DefaultProcessingMessageNotifier`

**Назначение:** уведомление о том, что запрос обрабатывается (в данный момент используется только во время перевода голоса в текст).
**Формат сообщения:**

```
⏳ Please wait... Your request is being processed.
```

**Интерфейс:** `ProcessingMessageNotifier`

---

### ⚠️ `DefaultExceptionFoundRelevantModelNotifier`

**Назначение:** сообщает о том, что не удалось найти подходящую языковую модель.
**Формат сообщения:**

```
⚠️ An error occurred while trying to find a relevant model. Please try again later.
```

**Интерфейс:** `ExceptionFoundRelevantModelNotifier`

---

### ❗ `DefaultUnexpectedActionNotifier`

**Назначение:** уведомляет пользователя о неожиданном действии (не соответствует текущему состоянию).
**Формат сообщения:**

```
⚠️ I wasn't expecting that action.
Your current state: <STATE_1, STATE_2>
```

**Интерфейс:** `UnexpectedActionNotifier`

---

### 🧪 `DefaultVoiceRegexFailedNotify`

**Назначение:** уведомляет пользователя, если распознанный голосовой текст не соответствует ожидаемому шаблону (`regex`).
**Формат сообщения:**

```
⚠️ Sorry, I couldn't recognize your voice message as a valid command.

🔊 Your input: "<user's voice text>"
🧪 Expected to match: `<regex>`
```

**Интерфейс:** `VoiceRegexFailedNotify`

---

### 🧩 `DefaultNotifier`

**Назначение:** универсальный отправщик сообщений в Telegram, используется всеми `Notifier`-классами.
**Интерфейс:** `Notifier`
**Метод:**

```java
void sendMessage(Long chatId, String text);
```

---

> 💡 Все уведомители используют `@Autowired(required = false)`, поэтому вы можете легко переопределить поведение, создав свой бин нужного интерфейса.

---