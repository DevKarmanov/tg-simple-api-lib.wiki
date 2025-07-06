# 🧠 Менеджер состояний `StateManager`

Компонент `StateManager` управляет текущим состоянием пользователя и позволяет реализовать многошаговые сценарии взаимодействия.

### Методы:

- `setNextStep(Long userId, UserContext context)` — задает состояние пользователю. `UserContext` содержит:
    
    - `UserState` — тип ожидаемых взаимодействий (например, текст, фото, callback)
        
    - список допустимых `actionName` — какие действия разрешены в этом состоянии
        
- `addUserRole(Long userId, String role)` — добавляет роль для пользователя (например, "admin")

- `removeUserRole(Long userId, String role)` — забирает роль у пользователя

- `setDefaultStartActionName(String actionName)` — задает стартовое действие по умолчанию, которое вызывается при первом сообщении пользователя или сбросе состояния

### Слушатели:

Менеджер состояний также поддерживает добавление и удаление слушателей для изменений ролей и состояний.

- `addRoleChangeListener(RoleChangeListener roleChangeListener)` — добавляет слушателя для изменений роли пользователя.
    
- `removeRoleChangeListener(RoleChangeListener roleChangeListener)` — удаляет слушателя для изменений роли пользователя.
    
- `addStateChangeListener(StateChangeListener stateChangeListener)` — добавляет слушателя для изменений состояния пользователя.
    
- `removeStateChangeListener(StateChangeListener stateChangeListener)` — удаляет слушателя для изменений состояния пользователя.
    

### Интерфейсы слушателей:

- **`RoleChangeListener`**: интерфейс для прослушивания изменений ролей пользователя.
    
    ```java
    public interface RoleChangeListener {
        void onRoleChange(Long userId, String oldRole, String newRole);
    }
    ```
    
    - `onRoleChange(Long userId, String oldRole, String newRole)` — вызывается при изменении роли пользователя. Параметры:
        
        - `userId` — идентификатор пользователя
            
        - `oldRole` — старая роль пользователя
            
        - `newRole` — новая роль пользователя
            
- **`StateChangeListener`**: интерфейс для прослушивания изменений состояний пользователя.
    
    ```java
    public interface StateChangeListener {
        void onStateChange(Long userId, UserContext oldState, UserContext newState);
    }
    ```
    
    - `onStateChange(Long userId, UserContext oldState, UserContext newState)` — вызывается при изменении состояния пользователя. Параметры:
        
        - `userId` — идентификатор пользователя
            
        - `oldState` — предыдущее состояние пользователя (представлено объектом `UserContext`)
            
        - `newState` — новое состояние пользователя (представлено объектом `UserContext`)
            

### Пример использования `UserContext`

```java
manager.setNextStep(userId, DefaultUserContext.builder()
            .addState(Set.of(UserState.AWAITING_VOICE,UserState.AWAITING_DOCUMENT))
            .addActionData(Set.of("voice_wait","doc_wait"))
        .build());
```

### Состояния (`UserState`):
На данный момент библиотека поддерживает только следующие состояния:

- **AWAITING_TEXT** — Ожидание текстового ввода.
- **AWAITING_VOICE** — Ожидание голосового сообщения.
- **AWAITING_DOCUMENT** — Ожидание документа.
- **AWAITING_CALLBACK** — Ожидание callback-запроса.
- **AWAITING_PHOTO** — Ожидание фотографии.
- **AWAITING_MEDIA** — Ожидание других медиафайлов (например, видео, аудио).
- **AWAITING_LOCATION** - Ожидание геометки.
 
