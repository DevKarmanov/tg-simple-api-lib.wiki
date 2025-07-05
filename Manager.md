# 🧠 Менеджер состояний `StateManager`

Компонент `StateManager` управляет текущим состоянием пользователя и позволяет реализовать многошаговые сценарии взаимодействия.

### Методы:

- `setNextStep(Long userId, UserContext context)` — задает состояние пользователю. `UserContext` содержит:
    
    - `UserState` — тип ожидаемых взаимодействий (например, текст, фото, callback)
        
    - список допустимых `actionName` — какие действия разрешены в этом состоянии
        
- `addUserRole(Long userId, String role)` — добавляет роль для пользователя (например, "admin")

- `removeUserRole(Long userId, String role)` — забирает роль у пользователя

- `setDefaultStartActionName(String actionName)` — задает стартовое действие по умолчанию, которое вызывается при первом сообщении пользователя или сбросе состояния
    

