# 📎 Дополнительно

- Все методы с аннотациями `@BotCallBack, @BotVoice, @BotDocument, @BotMedia, @BotPhoto, @BotText` должны принимать `Update` в качестве аргумента.
    
- Поддерживаются Webhook и LongPolling.
    

## 🛡 Безопасность и уведомления

Новые пользователи автоматически получают роль `user`. Для изменения роли используется:

```java
manager.addUserRole(userId, "admin");
```
---

